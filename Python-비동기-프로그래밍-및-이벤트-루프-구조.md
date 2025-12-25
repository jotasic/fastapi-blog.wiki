# Python 비동기 프로그래밍 및 이벤트 루프 구조

## 1. 이벤트 루프란?

이벤트 루프(Event Loop)는 단일 스레드(Single Thread) 내에서 여러 작업을 동시에 처리하는 것처럼 보이게 만드는 동시성(Concurrency) 프로그래밍의 핵심 스케줄러다.

### 핵심 역할
이벤트 루프는 무한 루프(`while True`)를 돌며 다음 과정을 반복 수행한다.
1. **Ready Queue 확인:** 실행 가능한 작업(콜백, 예약된 코루틴 등)이 있는지 확인한다.
2. **작업 실행:** 대기 중인 작업이 있다면 CPU 제어권을 넘겨 실행한다.
3. **I/O 대기 (Selector):** 실행할 작업이 없다면, 운영체제의 커널 기능(`epoll`, `kqueue` 등)을 통해 등록된 I/O 이벤트(네트워크 응답 등)가 발생할 때까지 대기한다. 이때 CPU 점유율은 거의 0에 가깝다.

### 작동 원리 (Selector)
이벤트 루프는 직접 소켓을 감시하는 것이 아니라, 운영체제에게 감시를 위임한다. 이를 **I/O Multiplexing** 이라고 한다.
* 파이썬 코드에서 `await`가 호출되면 해당 소켓(파일 디스크립터)을 OS의 감시 목록(Selector)에 등록한다.
* 이벤트 루프는 OS로부터 "데이터 도착 완료" 신호를 받으면, 해당 작업을 다시 **Ready Queue** 에 넣어 실행을 재개한다.

---

## 2. 제너레이터, 코루틴의 설명 및 차이점

파이썬의 코루틴은 제너레이터에서 발전했으나, 현재는 명확히 구분되는 개념과 용도로 사용된다.

### 제너레이터 (Generator)
* **정의:** 반복(Iteration)을 위한 데이터 생산자다.
* **문법:** `def` 키워드와 `yield` 문을 사용한다.
* **동작:** 호출자(Caller)가 `next()`를 호출할 때마다 값을 산출(`yield`)하고 일시 정지한다.
* **특징:** **수동적(Passive)** 이다. 호출자가 값을 요청해야만 움직인다.

### 코루틴 (Native Coroutine)
* **정의:** 비동기 흐름 제어를 위한 객체다.
* **문법:** `async def`로 정의하고 `await` 문을 사용한다.
* **동작:** 이벤트 루프에 의해 스케줄링되며, I/O 작업 완료 시 이벤트 루프가 이를 깨운다.
* **특징:** **능동적/협력적(Cooperative)** 이다. `Future` 객체 등을 통해 작업 완료 시 스케줄러에게 신호를 보낸다.

### 비교 요약

| 구분 | 제너레이터 | 네이티브 코루틴 |
| :--- | :--- | :--- |
| **키워드** | `def`, `yield` | `async def`, `await` |
| **주 목적** | 데이터 스트림 생성 (Lazy Evaluation) | 비동기 I/O 처리 및 흐름 제어 |
| **제어권** | 호출자가 `next()`로 제어 | 이벤트 루프가 `send()`로 제어 |
| **반환 타입** | `generator` | `coroutine` (Awaitable) |

```python
import asyncio

# 제너레이터
def my_generator():
    yield 1
    yield 2

# 코루틴
async def my_coroutine():
    await asyncio.sleep(1)
    return "Done"
```

---

## 3. 코루틴은 어떻게 이어서 작업을 진행할 수 있는가?

코루틴이 `await`를 만나 실행을 중단했다가, 나중에 정확히 멈춘 지점부터 다시 실행할 수 있는 이유는 **상태 보존(State Preservation)** 때문이다.

### 내부 구조: 프레임 객체 (Frame Object)
코루틴 객체는 내부에 스택 프레임(Stack Frame) 정보를 유지하고 있다. 이 프레임에는 다음 두 가지 핵심 정보가 저장된다.

1. **지역 변수 (Local Variables):** 함수 내에서 선언된 변수들의 값. 힙 메모리에 저장되어 함수가 중단되어도 소멸하지 않는다.
2. **명령어 포인터 (Instruction Pointer, `f_lasti`):** 마지막으로 실행된 바이트코드의 위치(인덱스)다.

### 복구 과정
1. **중단:** `await` 실행 시 현재의 변수 상태와 실행 위치(`f_lasti`)를 갱신하고 제어권을 반환한다.
2. **대기:** 코루틴 객체는 메모리에 그대로 상주한다.
3. **재개:** 이벤트 루프가 다시 코루틴을 호출(`send()`)하면, 저장된 명령어 포인터 다음 위치부터 CPU가 명령어를 실행하고, 저장된 지역 변수를 그대로 로드하여 사용한다.

---

## 4. 파이썬에서 비동기 함수에서 await를 사용시 일어나는 일

`await` 키워드는 **"제어권 양보"** 와 **"콜백 등록"** 의 과정을 수행한다.

### 상세 프로세스
1. **Future 객체 생성:** `await` 뒤에 오는 작업(예: I/O 요청)은 결과가 아직 오지 않았음을 의미하는 `Future` 객체를 생성한다.
2. **콜백 연결:** 현재 실행 중인 코루틴을 일시 정지하고, `Future` 객체에 "작업이 완료되면 나를 다시 실행해달라(`resume`)"는 콜백을 등록한다.
3. **제어권 반환 (Yield):** 코루틴은 실행을 멈추고 이벤트 루프에게 제어권을 넘긴다(Yield).
4. **문맥 전환:** 이벤트 루프는 대기열에 있는 다른 작업(다른 요청 처리 등)을 수행한다.

이 과정 덕분에 I/O 응답을 기다리는 동안 블로킹(Blocking) 없이 다른 작업을 처리할 수 있다.

---

## 5. 자원을 가져오는 일(예: DB 조회)에서 비동기로 처리시 결과값을 받는 구조

비동기 I/O에서 "결과 수신"은 소프트웨어(CPU)의 기다림이 아닌, **하드웨어의 인터럽트(Interrupt)** 와 **운영체제의 알림** 으로 이루어진다.

### 전체 흐름 (Flow)

1. **요청 (Python -> OS):** 파이썬은 소켓에 데이터를 쓰고, OS 커널에게 "이 소켓에 응답이 오면 알려줘"라고 요청(Selector 등록)한 뒤 다른 작업을 하러 떠난다.
2. **대기 (Hardware):** 실제 대기는 랜카드(NIC) 같은 하드웨어 장치가 수행한다. CPU 자원은 소모되지 않는다.
3. **도착 및 인터럽트 (Hardware -> OS):** 외부(DB 서버)에서 데이터가 도착하면 랜카드가 전기적 신호(Hardware Interrupt)를 발생시켜 OS를 깨운다.
4. **알림 (OS -> Event Loop):** OS는 인터럽트를 처리하고, `epoll/kqueue`를 통해 이벤트 루프에게 해당 소켓이 "읽기 가능(Readable)" 상태가 되었음을 알린다.
5. **재개 (Event Loop -> Coroutine):** 이벤트 루프는 해당 소켓과 연결된 `Future`를 완료 상태로 바꾸고, 등록된 콜백(멈췄던 코루틴)을 실행하여 결과를 반환한다.

### 참고: 지연 로딩(Lazy Loading)의 불가능성
SQLAlchemy 등에서 비동기 사용 시 지연 로딩(`user.items` 등)이 불가능한 이유는, 속성 접근(`__getattr__`) 시점에는 `await` 문법을 사용할 수 없기 때문이다. 비동기 세션에 묶인 객체는 반드시 비동기 방식(`await`)으로 통신해야 하므로, 필요한 데이터는 최초 쿼리 시 미리 로딩(Eager Loading)해야 한다.

일반 적으로는 안되도록 하고 있고 아래 방법으로 할 수 있다 [자세한 내용 참고](https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html#preventing-implicit-io-when-using-asyncsession)

```python
# import 생략
class Base(AsyncAttrs, DeclarativeBase):
    pass

class A(Base):
    __tablename__ = "a"
    # ... rest of mapping ...
    bs: Mapped[List[B]] = relationship()


class B(Base):
    __tablename__ = "b"
    # ... rest of mapping ...

a1 = (await session.scalars(select(A))).one()
for b1 in await a1.awaitable_attrs.bs:
    print(b1)

```

---

## 6. 코루틴 전환시 발생하는 비용

코루틴 간의 전환(Switching) 비용은 운영체제 레벨의 스레드 전환(Thread Context Switch)에 비해 매우 저렴하다. 이를 **사용자 수준 문맥 전환(User-level Context Switch)** 이라고 한다.

### 스레드 전환 vs 코루틴 전환

| 구분 | 스레드 문맥 전환 (OS Level) | 코루틴 문맥 전환 (User Level) |
| :--- | :--- | :--- |
| **주체** | 운영체제 커널 (Kernel) | 프로그램 (Application / Python VM) |
| **비용** | **비쌈.** (커널 모드 진입, CPU 레지스터 전체 저장, 캐시 플러시 등 발생) | **매우 저렴.** (함수 호출 수준의 오버헤드, 스택 프레임 교체만 발생) |
| **메모리** | 스레드 당 수 MB | 코루틴 당 수 KB |
| **속도** | 느림 (수 마이크로초) | 빠름 (수 나노초) |

### 결론
코루틴 전환은 커널의 개입 없이 프로세스 내부 메모리에서 단순히 포인터를 이동시키는 작업이므로, 수천, 수만 개의 코루틴을 동시에 실행해도 오버헤드가 매우 적다. 이것이 Node.js나 FastAPI 같은 비동기 프레임워크가 높은 처리량(Throughput)을 낼 수 있는 이유다.

---

## 7. 문서 참고 (References)

* **Python 공식 문서 - asyncio**
    * 파이썬 표준 라이브러리의 비동기 I/O, 이벤트 루프, Future 객체에 대한 공식 명세.
    * URL: https://docs.python.org/3/library/asyncio.html

* **PEP 492 – Coroutines with async and await syntax**
    * 네이티브 코루틴(`async/await`)의 도입 배경, 제너레이터와의 분리, 작동 원리에 대한 제안서.
    * URL: https://peps.python.org/pep-0492/

* **Python 공식 문서 - selectors**
    * I/O 멀티플렉싱을 위한 추상화 계층(`epoll`, `kqueue`, `select` 등)에 대한 설명.
    * URL: https://docs.python.org/3/library/selectors.html

* **SQLAlchemy 2.0 Documentation - AsyncIO Extension**
    * 비동기 세션(`AsyncSession`) 사용 시 지연 로딩의 제약 사항(MissingGreenlet 등) 및 Eager Loading 전략.
    * URL: https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html