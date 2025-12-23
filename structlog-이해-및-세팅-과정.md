# Structlog + Standard Loggin 구축

본 문서는 `structlog`의 구조화된 데이터 처리 능력과 Python 표준 `logging` 모듈의 생태계 호환성을 결합한 로깅 채계에 대한 설명

## 1. 아키텍처 개요 (Y자형 합류 구조)

로그가 어디서 발생했느냐에 따라 처리 경로가 다르지만, 결국 하나의 포맷터에서 만나 통일된 형식으로 출력되는 구조

### 로그 처리 흐름도

```mermaid
graph TD
    A["내 코드 (Structlog)"] -->|processors 적용| C("중간 데이터 Dict")
    B["외부 라이브러리 (Uvicorn, SQLAlchemy)"] -->|foreign_pre_chain 적용| C
    
    C --> D{"Formatter 분기"}
    
    D -->|"Local 환경"| E["Console Renderer"]
    D -->|"Prod 환경"| F["JSON Renderer"]
    
    E -->|"보기 편하게"| G["컬러 텍스트 출력"]
    F -->|"수집 형태가 편하게"| H["JSON 로그 출력"]
```


1.  **내 코드 (Structlog Loggers):** `structlog.configure`에 정의된 프로세서를 타고 데이터가 가공된다.
2.  **외부 코드 (Standard Loggers):** `foreign_pre_chain`을 통해 `structlog` 형식(Dict)으로 변환된 후 합류한다.
3.  **최종 출력 (Formatter):** 환경(Local/Prod)에 따라 **Console(Text)** 또는 **JSON**으로 렌더링 된다.

---

## 2. 주요 설정 전략

### 2.1. `foreign_pre_chain` (외부 로그 전처리)
* **역할:** `Uvicorn`, `SQLAlchemy` 등 표준 `logging`을 사용하는 외부 라이브러리의 로그를 `structlog` 포맷으로 변환한다.
* **특징:** `structlog`로 찍은 로그는 이 체인을 타지 않는다. (이미 포맷이 맞으므로 중복 처리 방지)

### 2.2. 예외 처리 (Exception Handling) 위치 변경
* **전략:** `structlog.configure` 단계에서 `format_exc_info`를 적용하지 않고, **가장 마지막 단계인 Formatter**로 위임한다.
* **이유:** 예외 정보를 미리 문자열로 변환해 버리면, JSON 출력 시 구조화된 스택 트레이스(`dict_tracebacks`)를 사용할 수 없기 때문이다.
    * **Local:** 문자열(String) 변환
    * **Prod:** 딕셔너리(Dict) 구조화

### 2.3. `CallSiteParameterAdder` (호출 위치 추적)
* **역할:** 로그가 발생한 **파일명, 함수명, 라인 번호**를 기록한다.
* **이원화 적용:**
    * **Structlog:** 스택 프레임을 직접 조회하여 정보 획득.
    * **Standard Logging:** 이미 생성된 `LogRecord` 객체에서 정보를 복사 (`extract_from_record` 함수 사용).

---

## 3. 최종 설정 코드 (`logging.py`)

이 코드는 **Python 3.14**, **structlog 25.0.0+** 환경에서 테스트 하였음.

```python
import logging.config

import orjson
import structlog

from app.config import settings


def extract_from_record(_, __, event_dict):
    """
    Standard Logging의 LogRecord 객체에서 파일/라인 정보를 추출하여
    structlog event_dict로 복사한다.
    """

    # key값을 그냥 문자로 써도 되지만 더 영확하게 하기 위해서 다음과 같이 structlog의 enum으로 정의함.
    record = event_dict.get("_record")
    if record:
        event_dict[structlog.processors.CallsiteParameter.FILENAME] = record.filename
        event_dict[structlog.processors.CallsiteParameter.FUNC_NAME] = record.funcName
        event_dict[structlog.processors.CallsiteParameter.LINENO] = record.lineno
    return event_dict


def setup_logging() -> None:
    if settings.ENVIRONMENT == "local":
        root_level = "DEBUG"
        sql_level = "INFO"
        uvicorn_level = "INFO"
        format_type = "console"
    else:
        root_level = "INFO"
        sql_level = "WARNING"
        uvicorn_level = "INFO"
        format_type = "json"

    message_key = "message"  # 로그 메세지의 key 값 (기본: event)

    # 1. 공통 타임스탬프 설정 (ISO 포맷)
    timestamper = structlog.processors.TimeStamper(fmt="iso")

    # 2. 외부 라이브러리(Standard Logging)가 structlog 포맷터로 들어오기 전 거치는 전처리
    # structlog.configure(processors=[]) 와 최대한 비슷하게 한다
    foreign_pre_chain = [
        structlog.stdlib.add_log_level,
        structlog.stdlib.add_logger_name,
        structlog.stdlib.ExtraAdder(),
        extract_from_record,  # LogRecord에서 위치 정보 추출
        timestamper,
    ]
    logging.config.dictConfig(
        {
            "version": 1,
            # 설정파일에 없는 로거를 비활성화 시킬지 여부
            "disable_existing_loggers": False,
            "formatters": {
                "console": {
                    "()": structlog.stdlib.ProcessorFormatter,
                    "processors": [
                        structlog.stdlib.ProcessorFormatter.remove_processors_meta,
                        structlog.processors.EventRenamer(message_key),
                        structlog.dev.ConsoleRenderer(colors=True, event_key=message_key),
                    ],
                    "foreign_pre_chain": foreign_pre_chain,
                },
                "json": {
                    "()": structlog.stdlib.ProcessorFormatter,
                    "processors": [
                        structlog.stdlib.ProcessorFormatter.remove_processors_meta,
                        structlog.processors.dict_tracebacks,
                        structlog.processors.EventRenamer(message_key),
                        structlog.processors.JSONRenderer(serializer=orjson.dumps),
                    ],
                    "foreign_pre_chain": foreign_pre_chain,
                },
            },
            "handlers": {
                "default": {
                    "level": "DEBUG",
                    "class": "logging.StreamHandler",
                    "formatter": format_type,
                },
            },
            "loggers": {
                "": {"handlers": ["default"], "level": root_level, "propagate": True},
                "uvicorn": {"handlers": ["default"], "level": uvicorn_level, "propagate": False},
                "uvicorn.error": {"level": uvicorn_level, "propagate": False},
                "uvicorn.access": {"handlers": ["default"], "level": uvicorn_level, "propagate": False},
                "fastapi": {"handlers": ["default"], "level": root_level, "propagate": False},
                "sqlalchemy.engine": {"handlers": ["default"], "level": sql_level, "propagate": False},
            },
        }
    )

    structlog.configure(
        processors=[
            # 비동기 환경(FastAPI)에서 ContextVars(Request ID 등) 병합
            structlog.contextvars.merge_contextvars,
            # 호출 위치 정보 추가 (스택 오염 전 실행)
            # 인자 없이 사용 시 기본값(filename, func_name, lineno 그외) 자동 적용
            structlog.processors.CallsiteParameterAdder(
                [
                    structlog.processors.CallsiteParameter.FILENAME,
                    structlog.processors.CallsiteParameter.FUNC_NAME,
                    structlog.processors.CallsiteParameter.LINENO,
                ]
            ),
            structlog.stdlib.add_log_level,
            structlog.stdlib.add_logger_name,
            structlog.stdlib.PositionalArgumentsFormatter(),
            timestamper,
            structlog.processors.StackInfoRenderer(),
            # 중요: format_exc_info를 여기서 제거함!
            # 이유는 Formatter 단계(console vs json)에서 각각 다르게 처리하기 위함.
            # 마지막에 반드시 필요 (std logging의 Formatter로 넘김)
            structlog.stdlib.ProcessorFormatter.wrap_for_formatter,
        ],
        logger_factory=structlog.stdlib.LoggerFactory(),
        wrapper_class=structlog.stdlib.BoundLogger,
        cache_logger_on_first_use=True,
    )

```

## 4. 사용 가이드

### 4.1. 로그 출력 방법
어떤 방식을 사용해도 **동일한 포맷**으로 출력됩니다.

```python
# 1. Structlog 사용 (권장)
import structlog
logger = structlog.get_logger()

# Key-Value 방식으로 사용
logger.info("사용자 로그인", user_id=123, ip="127.0.0.1")
# 출력: time=... level=info message='사용자 로그인' user_id=123 ip='127.0.0.1' filename=...

# 2. Standard Logging 사용 (호환성)
import logging
logger = logging.getLogger(__name__)

# extra 딕셔너리를 사용하여 데이터 전달
logging.info("기존 라이브러리 스타일", extra={"user_id": 123})
# 출력: time=... level=info message='기존 라이브러리 스타일' user_id=123 filename=...
```

### 4.2. 에러 로깅 (Traceback)
반드시 `logger.exception`을 사용하거나 `exc_info=True`를 포함해야 트레이스백이 기록된다.

```python
try:
    1 / 0
except ZeroDivisionError:
    # Traceback 자동 포함 (가장 권장하는 방식)
    logger.exception("계산 중 에러 발생")
    
    # 또는
    # logger.error("계산 중 에러 발생", exc_info=True)

```

## 5. 결론

1.  ** 일관성 **
    * `structlog` 와 외부 라이브러리(`logging` 사용 시) 로그가 같은 모양으로 출력된다.
2.  ** 환경에 따른 로그 스타일 **
    * **Local:** 개발자가 보기 편한 컬러 텍스트
    * **Prod:** 로그 수집기가 분석하기 편한 JSON
    * 환경 변수 하나로 자동 전환된다.


## 6. 추가 고려사항
1. 프로덕션 환경에서 Uvicorn 로그에도 적용되도록 개선해야됨







# 추가사항
21.2.0 버전 이후로 ConsoleRenderer가 스스로 예외를 처리하므로 `structlog.processors.format_exc_info` 를 같이 쓰지말라고 함

Changed in version 21.2.0: [ConsoleRenderer](https://www.structlog.org/en/stable/api.html#structlog.dev.ConsoleRenderer) 
now handles the exc_info event dict key itself. Do not use the [structlog.processors.format_exc_info](https://www.structlog.org/en/stable/api.html#structlog.processors.format_exc_info) processor together with
[ConsoleRenderer](https://www.structlog.org/en/stable/api.html#structlog.dev.ConsoleRenderer) anymore! It will keep working, but you can’t have customize exception formatting and a warning will be raised if you ask for it.