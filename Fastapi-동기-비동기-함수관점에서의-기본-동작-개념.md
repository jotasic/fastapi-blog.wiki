# Fastapi 기본 동작 구조

## 1. 기본 아키텍처: 메인 스레드와 스레드 풀
- FastAPI 프로세스 내부의 작업 처리
- Dependency도 동일하게 작동함

```mermaid
graph TD
    subgraph Process [FastAPI Process]
        style Process fill:#f9f9f9,stroke:#333,stroke-width:2px
        
        EL[Main Thread <br/> Event Loop]
        style EL fill:#ff9999,stroke:#333,stroke-width:4px,color:black
        
        subgraph ThreadPool [Thread Pool]
            style ThreadPool fill:#e1f5fe,stroke:#333,color:black
            T1[Worker 1]
            T2[Worker 2]
            T3[Worker 3]
        end
        
        EL -- Sync Task Offload --> ThreadPool
        ThreadPool -- Result Report --> EL
    end
```

## 2. Case A: 동기 엔드포인트 (def)
- def로 정의된 엔드포인트는 FastAPI가 자동으로 스레드 풀로 작업을 이양하여 메인 스레드의 차단을 방지한다.
```mermaid
sequenceDiagram
    participant Client as Client
    participant EventLoop as Main Thread (Event Loop)
    participant Pool as Thread Pool
    participant DB as Database

    Client->>EventLoop: GET /sync (def)
    Note over EventLoop: Sync Endpoint Detected
    EventLoop->>Pool: Offload Task (Context Switch)
    
    Note over EventLoop: Main Thread is Free<br/>(Can process other requests)
    
    Pool->>DB: DB Query (Blocking)
    DB-->>Pool: Return Data
    Pool-->>EventLoop: Return Result
    EventLoop-->>Client: Response (200 OK)
```

## 3. Case B: 비동기 엔드포인트 (async def)
- async def는 메인 스레드가 직접 처리하며, await 구간에서 Non-blocking I/O를 수행하여 효율성을 극대화 한다.
```mermaid
sequenceDiagram
    participant Client as Client
    participant EventLoop as Main Thread (Event Loop)
    participant Redis as Redis (Async)

    Client->>EventLoop: GET /async (async def)
    
    EventLoop->>Redis: Request (await)
    Note over EventLoop, Redis: Non-blocking I/O<br/>(Main Thread processes other events)
    
    Redis-->>EventLoop: Response Arrived (Interrupt)
    EventLoop-->>Client: Response (200 OK)
```

## 4. Case C: [문제 상황] 비동기 핸들러 내 동기 호출
- async def 내부에서 별도 처리 없이 동기 함수(Blocking I/O)를 호출하면 메인 스레드가 차단되어 전체 서버가 멈춘다.

```mermaid
sequenceDiagram
    participant ClientA as Client A (Blocker)
    participant ClientB as Client B (Victim)
    participant EventLoop as Main Thread (Event Loop)

    ClientA->>EventLoop: GET /block (async def)
    
    rect rgb(255, 220, 220)
        Note over EventLoop: Executing Sync Code (e.g., time.sleep)
        Note over EventLoop: Event Loop Blocked completely
        
        ClientB->>EventLoop: GET /ping (Light Request)
        Note over EventLoop: Cannot Accept Request
        Note left of ClientB: Pending / Timeout
    end
    
    Note over EventLoop: Task Finished
    EventLoop-->>ClientA: Response
    
    Note over EventLoop: Process Pending Requests
    EventLoop-->>ClientB: Response (Delayed)
```


## 5. 해결책 :run_in_threadpool
async def 내부에서도 동기 함수는 스레드 풀로 보내서 메인 스레드의 Non-blocking 상태를 유지하도록 한다.

```mermaid
sequenceDiagram
    participant Client as Client
    participant EventLoop as Main Thread (Event Loop)
    participant Redis as Redis (Async)
    participant Pool as Thread Pool
    participant DB as DB (Sync)

    Client->>EventLoop: GET /hybrid (async def)
    
    Note over EventLoop: 1. Async Task
    EventLoop->>Redis: await redis.get()
    Redis-->>EventLoop: (Cache Miss)
    
    Note over EventLoop: 2. Sync Task (Offloading)
    EventLoop->>Pool: run_in_threadpool(query)
    Note over EventLoop: Main Thread is Free
    
    Pool->>DB: DB Query (Blocking)
    DB-->>Pool: Return Data
    Pool-->>EventLoop: Return Result (await finished)
    
    EventLoop-->>Client: Response (200 OK)
```

## 6. run_in_threadpool는 막 써도 되는건가?

### 1. 스레드 고갈 (Thread Starvation) - 가장 큰 리스크
- 비동기(Event Loop)는 이론상 수만 개의 연결을 받지만, 스레드 풀은 물리적인 개수 제한이 있다. (Starlette/FastAPI 기본값: 40개)

**상황: 만약 동시 접속자가 100명이 몰려서 DB 쿼리를 요청한다.**

**문제**
- 스레드 풀은 40명까지는 바로 처리한다.
- 나머지 60명은 스레드가 날 때까지 대기열(Queue)에서 기다려야 한다.
- 이때 Redis 같은 비동기 요청은 잘 처리되지만, DB 요청만 갑자기 병목이 생겨 느려진다.
- 해결책: 트래픽이 많다면 스레드 풀 크기를 늘려야 하지만, 무작정 늘리면 메모리가 부족해진다.

```mermaid
graph LR
    %% 1. 요청자 그룹
    subgraph Clients ["요청자들 (100명)"]
        direction TB
        C1(Client 1)
        C2(Client 2)
        C3(...)
        C100(Client 100)
    end

    %% 2. 스레드 풀 그룹
    subgraph ThreadPool ["스레드 풀 (정원 40명)"]
        direction TB
        style ThreadPool fill:#ffcccc,stroke:#333
        T1[Worker 1]
        T2[Worker 2]
        T3[...]
        T40[Worker 40]
    end

    %% 연결
    C1 --> T1
    C2 --> T2
    
    %% 대기 상황 표현
    C100 -.-> |"대기열 (Queue) 진입"| T40
    
    %% 노트 역할을 하는 별도 노드 생성
    Memo["41번째 요청부터는<br/>앞사람이 끝날 때까지 대기!"]
    style Memo fill:#fff5ad,stroke:#d4b400,color:black,stroke-dasharray: 5 5

    %% 노트를 시각적으로 연결 (투명선 또는 점선)
    T40 -.- Memo
```

### 2. 컨텍스트 스위칭 오버헤드 (Context Switching)
- 비동기는 한 스레드 안에서 함수만 왔다 갔다 하므로 전환 비용이 거의 없다. 하지만 run_in_threadpool은 실제로 OS 레벨의 스레드를 사용한다.
- 비용: 작업을 스레드 풀로 보내고(Send), 스레드를 깨우고(Wake up), 다시 결과를 받아오는(Receive) 과정에서 미세한 딜레이가 발생한다.
- 고려점: 0.0001초가 중요한 초저지연 시스템에서는 이 비용조차 아까울 수 있다. (일반적인 웹 서비스에서는 무시할 만한 수준)

### 3. CPU 집약적 작업에는 무용지물 (GIL의 한계)
- run_in_threadpool은 **I/O 작업(DB, 파일 읽기)** 에는 효과적이지만, **CPU를 많이 쓰는 작업(이미지 처리, 복잡한 계산)** 에는 효과가 없다.
- 이유 (GIL): 파이썬은 Global Interpreter Lock 때문에, 스레드를 여러 개 만들어도 한 번에 단 하나의 스레드만 CPU를 쓸 수 있다.
- 결과: 복잡한 계산을 run_in_threadpool로 돌리면, 메인 스레드와 CPU 쟁탈전을 벌이느라 오히려 더 느려질 수 있다.
- 대안: CPU 작업은 run_in_threadpool이 아니라 **run_in_executor + ProcessPoolExecutor (멀티 프로세싱)** 를 써야 한다.

### 4. DB 커넥션 풀과의 불일치 (Connection Pool Limit)
- 상황: 스레드 풀 제한을 100개로 늘렸다고 가정
- 문제: 그런데 SQLAlchemy의 DB 커넥션 풀(pool_size) 설정을 기본값(보통 5~10개)으로 뒀다면?
- 스레드 100개가 동시에 떴지만, DB 연결 통로는 10개뿐이다.
- 90개의 스레드는 DB 연결을 얻기 위해 또다시 기다려야 한다.
- 고려점: 스레드 풀 크기와 DB 커넥션 풀 크기의 밸런스를 맞춰줘야 한다.

### 5. 사용 여부 판단

| 상황 | 사용 권장 여부 | 이유 및 대안 |
| :--- | :---: | :--- |
| **일반적인 DB 조회** <br>(SQLAlchemy Sync, 파일 읽기/쓰기) | **추천** | I/O 작업이므로 스레드 전환 비용 대비 이득이 큼. 개발 생산성과 안정성을 모두 챙길 수 있는 최적의 선택. |
| **외부 API 호출** <br>(`requests` 라이브러리 사용 등) | **사용 가능** <br>(비추천) | 작동은 하지만, `httpx`나 `aiohttp` 같은 **Native Async 라이브러리** 를 쓰는 것이 리소스 효율 면에서 훨씬 유리함. |
| **CPU 집약적 작업** <br>(이미지 리사이징, 암호화, ML 연산) | **사용 금지** | 파이썬의 **GIL(Global Interpreter Lock)** 때문에 스레드를 분리해도 메인 스레드와 CPU 자원을 두고 경쟁하느라 성능이 오히려 저하됨.<br> **대안:** `ProcessPoolExecutor` (멀티 프로세스) 사용. |
| **초대용량 트래픽** <br>(초당 1만 건 이상의 동시 요청) | **주의 필요** | 물리적인 스레드 개수 한계(기본 40개)로 인해 **스레드 고갈(Starvation)** 현상이 발생할 수 있음.<br> **대안:** 스레드 풀 크기 조정(`anyio` 설정) 또는 완전한 비동기(All Async) 아키텍처 전환. |

```mermaid
flowchart TD
    Client[사용자 요청] --> Router{"FastAPI 라우터<br/>(Main Thread)"}

    %% 1. 비동기 (Async) - Redis, 외부 API
    Router -- "1. 가벼운 I/O (await)" --> AsyncZone["비동기 영역<br/>(Event Loop)"]
    style AsyncZone fill:#e6f7ff,stroke:#007bff
    AsyncZone --> Redis[Redis / httpx]
    Redis --> AsyncZone

    %% 2. 스레드 풀 (Sync) - DB
    Router -- "2. 무거운 I/O (Blocking)" --> ThreadZone["스레드 풀<br/>(Thread Pool)"]
    style ThreadZone fill:#fffbe6,stroke:#ffc107
    ThreadZone --> DB["RDB (SQLAlchemy)"]
    DB --> ThreadZone

    %% 3. 프로세스 풀 (Multi-Process) - CPU
    Router -- "3. CPU 연산 (Heavy)" --> ProcessZone["프로세스 풀<br/>(Process Pool)"]
    style ProcessZone fill:#ffcccc,stroke:#dc3545
    ProcessZone --> CPU[이미지 처리 / AI 연산]
    CPU --> ProcessZone

    %% 결과 반환
    AsyncZone ---> Response[응답 반환]
    ThreadZone ---> Response
    ProcessZone ---> Response
```

## 6. 정리
### API 호출 시 흐름

- 동기 API : Main Thread --> Thread Pool --> Main Thread
- 비동기 API : Main Thread
- 비동기 API(run_in_threadpool 사용) : Main Thread --> Thread Pool --> Main Tread
- 비동기 API(ProcessPoolExecutor 사용) : Main Thread --> ProcessPoolExecutor Thread --> ProcessPool --> ProcessPoolExecutor Thread --> Main Thread

```mermaid
graph TD
    subgraph MainProcess ["Main Process"]
        %% 1. 메인 스레드 영역 (가장 중요)
        subgraph MainThread ["Main Thread (Event Loop)"]
            style MainThread fill:#e6f7ff,stroke:#007bff,stroke-width:2px
            
            AsyncWork["Async Zone<br/>(Redis, httpx 등 직접 처리)"]
            Router["FastAPI 라우터<br/>(작업 분배)"]
            
            Router -- "async def" ---> AsyncWork

        end

        %% 2. 스레드 풀
        subgraph ThreadPool ["Thread Pool (Workers)"]
            style ThreadPool fill:#fffbe6,stroke:#ffc107,stroke-width:2px
            WorkerThread["Worker Thread<br/>(동기 DB, 파일 I/O)"]
        end

        ProcessPoolExecutor["ProcessPoolExecutor Thread"]
      
    end

    %% 3. 외부 프로세스 풀
    subgraph ProcessPool ["Process Pool (Sub Processes)"]
        style ProcessPool fill:#ffcccc,stroke:#dc3545,stroke-width:2px
        WorkerProcess["Worker Processes<br/>(CPU 연산)"]
    end
    
    
    %% 연결 관계
    AsyncWork -- "run_in_threadpool" --> WorkerThread
    Router -- "def (Blocking I/O)" --> WorkerThread
    AsyncWork -- "run_in_executor (CPU)" ---> ProcessPoolExecutor


    %% 결과 복귀
    WorkerThread -..-> |결과 보고| MainThread
    ProcessPoolExecutor -..-> |작업요청| WorkerProcess
    WorkerProcess -..-> |작업결과| ProcessPoolExecutor
    ProcessPoolExecutor -..-> |결과 보고| MainThread

    %% MainProcess ~~ WorkerProcess

    MainThread =====> Response[응답]
```

## 7. 기타사항

### 1. 왜 메인 스레드만 Async(비동기) 처리를 하는가?
- 이유: "기다리는 시간"을 "일하는 시간"으로 바꾸기 위해서
- 웹 서버의 작업 대부분은 **I/O 대기(Waiting)** (Redis 응답 대기, DB 응답 대기, 사용자 업로드 대기 등)

### 2. 그럼 스레드 풀은 왜 있는가?
- 이유: "기다릴 수 없는 작업"을 처리하기 위함.
- Async는 "기다리는 시간"에 다른 일을 하는 기술인데, 애초에 기다리는 게 아니라 CPU를 계속 쓰는 작업이나 비동기를 지원하지 않는 코드는 메인 스레드가 직접 하면 안 된다.
  - Blocking I/O (동기 DB, 파일 읽기): 비동기 통신 기능이 없어서, 응답이 올 때까지 CPU를 붙잡고 안 놓아주는 작업들
  - CPU Bound (동영상 인코딩, 복잡한 계산): 1초 동안 쉬지 않고 계산해야 하는 작업

### 3. Async를 쓰면 무엇이 장점인가? (vs Thread)
- 컨텍스트 스위칭(Context Switching) 비용 절감
  - 스레드를 왔다 갔다 하는 건 OS 입장에서 꽤 무거운 작업이지만 Async는 하나의 스레드 안에서 함수만 왔다 갔다 하므로 비용이 거의 없다.
- 메모리 효율

# 다른 프레임 워크와 비교
## 동기 함수만 사용하면 Django와 비슷한거 아닌가?

### 1. 유사한 포인트 - 결국 스레드가 일한다
- Django는 전통적으로 요청 하나당 스레드 하나를 할당하는 Thread-per-Request 모델을 쓴다.
- FastAPI의 동기(def) 엔드포인트도 결국 스레드 풀을 쓰기 때문에, CPU와 메모리를 쓰는 패턴이 똑같아진다.
- Django: Gunicorn 같은 서버가 스레드를 미리 만들어두고 요청을 준다.
- FastAPI (Sync): Uvicorn(이벤트 루프)이 요청을 받아 스레드 풀로 넘긴다.
- 결론: 결국 DB를 다녀오는 동안 스레드 하나가 묶여 있는 건 똑같다.

```mermaid
flowchart TB
    %% 전체 배치는 위에서 아래로 (TB: Top-Bottom)

    %% 1. Django 그룹
    subgraph DjangoGroup [Django / Flask - WSGI]
        direction LR  %% 이 그룹 안에서는 왼쪽에서 오른쪽으로 (Left-Right)
        style DjangoGroup fill:#fffbe6,stroke:#333
        
        Client1[Client] --> Gunicorn[WSGI Server<br/>Gunicorn]
        Gunicorn -- "Thread 할당" --> Worker1[Worker Thread]
        Worker1 -- "Blocking" --> DB1[DB - Sync]
    end

    %% 2. FastAPI 그룹
    subgraph FastAPIGroup [FastAPI - Sync Mode]
        direction LR %% 이 그룹 안에서도 왼쪽에서 오른쪽으로 (Left-Right)
        style FastAPIGroup fill:#e6f7ff,stroke:#333
        
        Client2[Client] --> Uvicorn[ASGI Server<br/>Uvicorn]
        Uvicorn -- "Thread Pool<br/>이양" --> Worker2[Worker Thread]
        Worker2 -- "Blocking" --> DB2[DB - Sync]
    end

    DjangoGroup ~~~ FastAPIGroup
```

### 2. 그럼에도 불구하고 다른 점 (FastAPI의 이점)


| 특징 | Django (DRF) | FastAPI (Sync Mode) |
| :--- | :--- | :--- |
| **기반 기술** | **WSGI** (전통적 동기 표준) | **ASGI** (최신 비동기 표준, Uvicorn 위에서 작동) |
| **동작 방식** | 요청당 스레드/프로세스 할당 (Thread-per-Request) | 동기 함수는 스레드풀, 비동기는 이벤트 루프 (Hybrid) |
| **데이터 검증** | DRF Serializers (기능 강력하나 무거움) | **Pydantic** (Rust 기반 코어, 압도적으로 빠르고 가벼움) |
| **문서화** | `drf-yasg` 등 별도 라이브러리 설정 필요 | **Swagger UI / ReDoc 자동 생성** (기본 내장) |
| **확장성** | Async 전환이 구조적으로 복잡함 (ORM 제약 등) | **Native Async** 지원 (필요한 부분만 `async`로 교체 용이) |
| **프레임워크 성격** | "Batteries Included" (관리자 페이지, 보안 등 풀패키지) | "Micro Framework" (필요한 것만 조립해서 사용) |


### 3. 결론
- FastAPI를 동기(def)로만, 그리고 동기 DB(SQLAlchemy Sync)로만 구성한다면, 서버의 리소스 사용 패턴은 Django와 유사하다.
- 하지만 FastAPI를 선택하는 이유는: 동기 모드로 쓰더라도 Pydantic의 편리함, 자동 문서화, 가벼운 속도 때문에 Django보다 선호되는 경우가 많습니다.
- 결정적 차이 (미래 지향성): Django는 처음부터 끝까지 동기 기반 위에 비동기를 얹은 느낌이라면, FastAPI는 **태생이 비동기(ASGI)** 인데 동기를 잘 감싸주는 형태이다.


# 참고 문헌 (References)

## FastAPI의 동기/비동기 처리 메커니즘
* **내용:** `def` 엔드포인트는 외부 스레드풀(External Threadpool)에서 실행되고, `async def`는 메인 이벤트 루프에서 실행됨을 설명한 FastAPI 공식 문서. 동기 DB를 사용해도 서버가 멈추지 않는 이유가 명시되어 있다.
* **링크:** [FastAPI Docs - Path Operation Configuration](https://fastapi.tiangolo.com/async/#path-operation-configurations)
* **링크:** [dependencies - To async or not to async](https://fastapi.tiangolo.com/tutorial/dependencies/#to-async-or-not-to-async)

## 동시성(Concurrency)과 병렬성(Parallelism)
* **내용:** 비동기 I/O가 왜 빠른지, 그리고 왜 대기 시간(Waiting Time) 관리가 중요한지를 '햄버거 가게'에 비유하여 설명한 글. 처리량(Throughput) 개념을 잡는 데 필수적이다.
* **링크:** [FastAPI Docs - Concurrency and Burgers](https://fastapi.tiangolo.com/async/#concurrency-and-burgers)

## Pydantic의 성능 (vs Django DRF)
* **내용:** FastAPI 속도의 핵심인 Pydantic(v2)이 Rust로 재작성되면서 기존 파이썬 라이브러리 대비 얼마나 압도적인 성능을 내는지 보여주는 벤치마크 및 계획.
* **링크:** [Pydantic Blog - Pydantic V2 Plan](https://docs.pydantic.dev/latest/blog/pydantic-v2/)

## Django의 비동기 지원 한계
* **내용:** Django 또한 비동기를 지원하지만, ORM이나 미들웨어 단계에서 동기-비동기 전환(Context Switching) 시 약간의 성능 저하가 발생할 수 있음을 경고하는 공식 문서.
* **링크:** [Django Docs - Asynchronous Support](https://docs.djangoproject.com/en/5.0/topics/async/)

## Starlette의 ThreadPool 구현 (FastAPI의 기반)
* **내용:** FastAPI의 엔진인 Starlette가 `run_in_threadpool` 함수를 통해 어떻게 블로킹(Blocking) 코드를 비동기 래퍼로 감싸서 처리하는지 기술적인 세부 사항을 다룬다.
* **링크:** [Starlette Docs - Database Support (Async vs Sync)](https://www.starlette.io/database/#async-vs-sync)