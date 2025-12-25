# Pydantic 모델 모듈 분리 및 순환 참조 해결 과정

## 1. 초기 상황: 단일 파일 관리
초기에는 모든 Pydantic 모델이 하나의 파일(`models.py`)에 정의되어 있었음. 클래스들이 동일한 네임스페이스와 파일 내에 존재했기 때문에 상호 참조에 대한 문제가 전혀 없었으며, 개발 및 동작이 원활했다.

## 2. 문제 발생: 모듈 분리에 따른 순환 참조
프로젝트의 복잡도가 증가함에 따라 유지보수성을 높이기 위해 모델을 도메인별로 여러 파일로 분리함. (예: `user.py`, `post.py`)
모듈을 로드 과정의 편의성을 증대하기 위해서 `__init__.py` 에 각 파일을 로드하였음 (예: form .user import *)
이 과정에서 서로 다른 파일에 있는 모델들이 서로를 필드로 참조해야 하는 상황(양방향 의존성)이 발생했고, Python의 고질적인 문제인 **순환 참조(Circular Import)** 에러에 직면함.

## 3. 실패한 시도: `TYPE_CHECKING` 활용
Python에서 통상적으로 순환 참조를 피하기 위해 사용하는 `typing.TYPE_CHECKING`을 적용함.

```python
from typing import TYPE_CHECKING, List
from pydantic import BaseModel

if TYPE_CHECKING:
    from .user import UserRead  # 런타임에는 실행되지 않음

class PostRead(BaseModel):
    user: User
```

* **실패 원인:** `TYPE_CHECKING` 구문은 정적 타입 검사기(MyPy 등)를 위한 것이라 런타임에는 import가 일어나지 않았음.
* **에러 발생:** Pydantic은 **런타임(Runtime)에 필드 타입을 분석하고 검증**해야 하는데, `Item` 클래스 정보를 런타임에 가져올 수 없어 유효성 검사 에러 또는 정의되지 않은 식별자 오류가 발생함.

## 4. 최종 해결: `model_rebuild()` 메서드 활용
Pydantic v2의 지연된 타입 평가 방식인 `model_rebuild()`를 사용하여 문제를 해결함.

1.  `__init__.py` 마지막 부분에서 해당 이슈가 발생할 수 있는 모듈에 대해서 `model_rebuild()`를 호출하여 스키마를 갱신한다.

```python
# _init__.py

from .post import *
from .user import *

__all__ = [....]

PostRead.model_rebuild()
```

이 과정을 통해 모듈 간의 import 순서 꼬임을 방지하면서도, Pydantic이 런타임에 타입을 인지하고 검증할 수 있도록 조치함.