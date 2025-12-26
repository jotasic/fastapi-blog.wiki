# 증상
- pytest에서 비동기 fixture를 테스트 함수에서 사용 시 에러 발생
- anyio 사용시에는 잘 되었지만, pytest-asyncio 사용시에는 잘 안되었던 문제

# 원인
## 요약
- 잘못된 문법으로 `pytest-asyncio` 사용 시 event loop에 없는 fixture를 참조하려고 해서 발생한 문제

## 상세
- `pytest-asyncio`가 사용할 비동기 fixture 에 대해서 일반적인 `@pytest.fixture` 데코레이터를 사용한 문제 (`asyncio_mode ="auto"` 일 때는 가능 [참고](https://pytest-asyncio.readthedocs.io/en/latest/concepts.html#strict-mode)
- 테스트 함수는 `@pytest.mark.asyncio` 를 이용해서 이벤트 루프에 등록 되도록 유도 

```python
# 잘못된 fixture 설정
@pytest.fixture(scope="function")
async def async_redis_client():

pytest.mark.asyncio
async def test_login_user_incorrect_password(client: TestClient):

```

## 참고 로그

**에라 발생**
- 이벤트 루프

```shell
tests/test_auth.py 
SETUP    S event_loop_policy
SETUP    S init_test
SETUP    S db_engine
SETUP    S setup_schema (fixtures used: db_engine).   < sync fixture
        SETUP    F session (fixtures used: db_engine) < sync fixture
        SETUP    F async_redis_clientE  < async fixture
        TEARDOWN F session
TEARDOWN S setup_schema
TEARDOWN S db_engine
TEARDOWN S init_test
TEARDOWN S event_loop_policy

ERROR tests/test_auth.py::test_login_user_incorrect_password - pytest.PytestRemovedIn9Warning: 'test_login_user_incorrect_password' requested an async fixture 'async_redis_client', with no plugin or hook that handled it. This is usually an error, as pytest does not natively support it. This wi...
```

---

**정상동작 예시 - anyio 사용 `@pytest.mark.anyio` **
`@pytest.fixture`로 등록하도록 되어 있어서 fixture 를 이벤트 루프에 등록 할 수 있었음  [공식 문서](https://anyio.readthedocs.io/en/stable/testing.html#testing-with-anyio)

```shell
tests/test_auth.py 
SETUP    S event_loop_policy  << pytest-asyncio 도 설치되어 있어서 실행됨(anyio와 별개)
SETUP    S init_test
SETUP    S db_engine
SETUP    S setup_schema (fixtures used: db_engine)
    SETUP    M anyio_backend['asyncio']
        SETUP    F session (fixtures used: db_engine)
        SETUP    F async_redis_client (fixtures used: anyio_backend)
        SETUP    F client (fixtures used: anyio_backend, async_redis_client, session)
        tests/test_auth.py::test_login_user_incorrect_password[asyncio] (fixtures used: anyio_backend, async_redis_client, client, db_engine, event_loop_policy, init_test, request, session, setup_schema).
        TEARDOWN F client
        TEARDOWN F async_redis_client
        TEARDOWN F session
    TEARDOWN M anyio_backend['asyncio']
TEARDOWN S setup_schema
TEARDOWN S db_engine
TEARDOWN S init_test
TEARDOWN S event_loop_policy
```

# 조치 내용
- 테스트 함수의 데코레이터를 `@pytest.mark.asyncio` 로 변경


# 알게된 점

## pytest-async 이벤트 루프
- _fixture : 이벤트 루프 기본값은 session 단위이다. (스코프랑 별개)_ - 확인필요
- 테스트 함수 : 함수가 기본단위이다.
- fixture와 테스트 함수 모두 이벤트 루프를 조절 할 수 있다. (`loop_scope` 설정)
- 만약 테스트 함수와 이벤트 루프 설정때문에 이벤트 루프가 다를 경우 fixture를 쓰는 과정에서 문제가 생길 수도 있다.(특히 I/O 가 필요한 기능)


## anyio 이벤트 루프 범위
 - fixture : 스코프 값과 동일하다. 
 - 테스트 함수 : 함수가 기본단위이다.
 - anyio는 이벤트 루프를 범위 설정을 알아서 잘 해준다. 기본적으로 사용자가 신경 쓰지 않아도 된다 - 상황에 따라 유동적으로 변홤
   - ex1) module 단위의 fixture를 사용하면 같은 fixture를 사용하는 함수들 끼리 이벤트 루프가 같게됨.
   - ex2) 모듈 내 첫 테스트 함수가 module 단위의 fixture를 사용하면 그 이후에 함수들과도 이벤트 루프가 같게됨.


