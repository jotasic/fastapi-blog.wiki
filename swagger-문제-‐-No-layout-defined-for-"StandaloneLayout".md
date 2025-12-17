## 문제점
swagger 버전별 및 기능별로 구분해서 여러개의 swagger를 띄우기 위해서 urls 옵션을 사용했지만 안됨
urls 옵션을 사용하기 위해서는 StandaloneLayout"을 사용해야되는데, layout 옵션으로 지정 시 `No layout defined for "StandaloneLayout` 이라는 메시지가 나옴

관련 링크 : [클릭](https://stackoverflow.com/questions/49249007/no-layout-defined-for-standalonelayout-error-while-loading-swagger-ui-through)

## 원인
fastapi에서 지원하는 swwager ui를 만드는 get_swagger_ui_html에는 StandaloneLayout를 사용하기위한 js 누락 및 presets 옵션이 잘 못 되었기 때문에 아래와 같이 수정 시 정상적으로 StandaloneLayout 작동함

자바스크립트 부분 
- 기존 함수 문제점 : swagger_js_url 인자로 자바스크립트 파일을 바꿀 수 있지만 2개 이상의 자바스크립트 파일을 넣을 수 없음
  - swagger-ui-standalone-preset.js 파일이 추가로 필요함

```diff
<script src="{swagger_js_url}"></script>
+<script src="https://cdn.jsdelivr.net/npm/swagger-ui-dist@5/swagger-ui-standalone-preset.js"></script>
```

presets 부분
```diff
    presets: [
        SwaggerUIBundle.presets.apis,
-       SwaggerUIBundle.SwaggerUIStandalonePreset
+       SwaggerUIStandalonePreset
        ],
    })"""

```           

[fastapi 코드](https://github.com/fastapi/fastapi/blob/0.124.4/fastapi/openapi/docs.py)

[작동 코드 예시](https://github.com/sunnyagarwal008/setup-swagger-ui-in-one-page/blob/master/swagger-ui.html)

## 적용 과정

### 1. get_swagger_ui_html 의 결과 값 수정
js, presets 부분만 replace를 통해 수정 진행

단점
 - 코드에 대한 의미를 알 수 없음
 - get_swagger_ui_html의 html 구조 변경시 에러 발생 가능성 높음

```python
import re

from fastapi.openapi.docs import get_swagger_ui_html


response = get_swagger_ui_html(
        openapi_url="",
        title=app.title + " - Swagger UI",
        swagger_ui_parameters={
            "urls": [
                {"name": "v1", "url": "/v1/openapi.json"},
                {"name": "v2", "url": "/v2/openapi.json"},
            ],
            "layout": "StandaloneLayout",
        },
    )

# HTML을 문자열로 변환
html_content = response.body.decode("utf-8")

# 정규식으로 Script 태그 주입
html_content = re.sub(
    # 패턴: src에 'swagger-ui-bundle.js'가 포함된 script 태그 전체를 찾음
    r'(<script src="[^"]*swagger-ui-bundle\.js"></script>)',

    # 교체: 찾은 내용(\1) 뒤에 preset 스크립트 추가 (줄바꿈 \n 포함)
    r'\1\n<script src="https://cdn.jsdelivr.net/npm/swagger-ui-dist@5/swagger-ui-standalone-preset.js"></script>',

    html_content
)

# 정규식으로 presets 설정 교체 (사용자 요청 사항)
html_content = re.sub(
    r'presets\s*:\s*\[(.*?)\]',
    r'presets: [\nSwaggerUIBundle.presets.apis,\nSwaggerUIBundle.SwaggerUIStandalonePreset\n]',
    html_content,
    flags=re.DOTALL
)

# 3. 수정된 HTML 반환
HTMLResponse(content=html_content)
   
```

## 2. get_swagger_ui_html 와 비슷한 역할을 하는 커스텀 함수 작성

jinja2 를 이용해서 템플릿 형식으로 만들고 원하는 값을 자유롭게 세팅 할 수 있도록 수정

단점 : 해당 함수를 재 사용하지 않으므로 불필요하게 복잡한 구현이 됨

```python
def get_custom_swagger_ui_html(
    *,
    openapi_url: str,
    title: str,
    swagger_js_urls: list[str] | None = None,
    swagger_css_urls: list[str] | None = None,
    swagger_favicon_url: str = "https://fastapi.tiangolo.com/img/favicon.png",
    oauth2_redirect_url: str | None = None,
    init_oauth: dict[str, Any] | None = None,
    swagger_ui_parameters: dict = None,
) -> HTMLResponse:
    # 1. Default 값 설정 (Mutable Default 방지)
    # Standalone Preset을 기본 JS 목록에 포함시켰습니다.
    if swagger_js_urls is None:
        swagger_js_urls = [
            "https://cdn.jsdelivr.net/npm/swagger-ui-dist@5/swagger-ui-bundle.js",
            "https://cdn.jsdelivr.net/npm/swagger-ui-dist@5/swagger-ui-standalone-preset.js",
        ]

    if swagger_css_urls is None:
        swagger_css_urls = [
            "https://cdn.jsdelivr.net/npm/swagger-ui-dist@5/swagger-ui.css",
        ]

    # https://swagger.io/docs/open-source-tools/swagger-ui/usage/configuration/
    current_swagger_ui_parameters = swagger_ui_default_parameters.copy()
    if swagger_ui_parameters:
        current_swagger_ui_parameters.update(swagger_ui_parameters)
    current_swagger_ui_parameters["url"] = openapi_url
    if oauth2_redirect_url:
        current_swagger_ui_parameters["oauth2RedirectUrl"] = f"window.location.origin + '{oauth2_redirect_url}'"
    current_swagger_ui_parameters.setdefault("presets", ["SwaggerUIBundle.presets.apis", "SwaggerUIStandalonePreset"])

    html_template = textwrap.dedent("""
    <!DOCTYPE html>
    <html>
    <head>
        {% for url in swagger_css_urls %}
        <link type="text/css" rel="stylesheet" href="{{ url }}">
        {% endfor %}
        <link rel="shortcut icon" href="{{ swagger_favicon_url }}">
        <title>{{ title }}</title>
    </head>
    <body>
        <div id="swagger-ui"></div>
        {% for url in swagger_js_urls %}
        <script src="{{ url }}"></script>
        {% endfor %}
        <script>
            const config = {{ swagger_params | tojson(4) }};
            {% if 'presets' in swagger_params %}
            config["presets"] = [{{ swagger_params["presets"] | join(", ") }}];
            {% endif %}
            const ui = SwaggerUIBundle(config)
            {% if init_oauth %}
            ui.initOAuth({{ init_oauth | tojson(4) }});
            {% endif %}
        </script>
    </body>
    </html>
    """).strip()

    template = Template(html_template)
    final_html = template.render(
        title=title,
        swagger_js_urls=swagger_js_urls,
        swagger_css_urls=swagger_css_urls,
        swagger_favicon_url=swagger_favicon_url,
        swagger_params=current_swagger_ui_parameters,
        init_oauth=jsonable_encoder(init_oauth) if init_oauth else None,
    )

    return HTMLResponse(content=final_html)

```

## 3. 절충안 get_swagger_ui_html 와 비슷한 역할을 하되, 유동적으로 변경이 필요한 옵션만 인자로 받도록 수정

2번의 단점인 복잡함은 없애고 실제로 빈번하게 변경이 필요한 옵션값만 받아서 변경하는 방식으로 수정

js, css, favicon, presets 와 같이 변함이 아주 적을 내용에 대해서는 하드코딩
그 외 get_swagger_ui_html에서 인자로 받는 부분은 유지

```python
import textwrap
from typing import Any

from fastapi.openapi.docs import swagger_ui_default_parameters
from jinja2 import Template
from starlette.responses import HTMLResponse


def get_custom_swagger_ui_html(
    *,
    openapi_url: str,
    title: str,
    oauth2_redirect_url: str | None = None,
    init_oauth: dict[str, Any] | None = None,
    swagger_ui_parameters: dict = None,
) -> HTMLResponse:
    current_swagger_ui_parameters = swagger_ui_default_parameters.copy()
    if swagger_ui_parameters:
        current_swagger_ui_parameters.update(swagger_ui_parameters)

    current_swagger_ui_parameters["url"] = openapi_url

    if oauth2_redirect_url:
        current_swagger_ui_parameters["oauth2RedirectUrl"] = f"window.location.origin + '{oauth2_redirect_url}'"

    html_template = textwrap.dedent("""
    <!DOCTYPE html>
    <html>
    <head>
        <link type="text/css" rel="stylesheet" href="https://cdn.jsdelivr.net/npm/swagger-ui-dist@5/swagger-ui.css">
        <link rel="shortcut icon" href="https://fastapi.tiangolo.com/img/favicon.png">
        <title>{{ title }}</title>
    </head>
    <body>
        <div id="swagger-ui"></div>
        <script src=" "https://cdn.jsdelivr.net/npm/swagger-ui-dist@5/swagger-ui-bundle.js"></script>
        <script src="https://cdn.jsdelivr.net/npm/swagger-ui-dist@5/swagger-ui-standalone-preset.js"></script>
        <script>
            const config = {{ swagger_params | tojson(4) }};
            config.presets = [SwaggerUIBundle.presets.apis, SwaggerUIStandalonePreset]

            const ui = SwaggerUIBundle(config)
            {% if init_oauth %}
            ui.initOAuth({{ init_oauth | tojson(4) }});
            {% endif %}
        </script>
    </body>
    </html>
    """).strip()

    template = Template(html_template)
    final_html = template.render(
        title=title,
        swagger_params=current_swagger_ui_parameters,
        init_oauth=init_oauth,
    )

    return HTMLResponse(content=final_html)

```


## 참고
- https://fastapi.tiangolo.com/how-to/configure-swagger-ui/#javascript-only-settings
- https://fastapi.tiangolo.com/how-to/custom-docs-ui-assets/#disable-the-automatic-docs