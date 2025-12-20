## sqlalchemy 쿼리 결과에 대한 pydantic model 공통 사용에 대한 문제
- 특정 테이블의 데이터를 가져온 후 변환할 스키마 생성 시 고려할 점

### 과정
PostComment 테이블의 select 결과를 위해 공통으로 사용할 PostCommentRead 라는 스키마 정의 후 select 하여 결과 반환

```python
def get_post_comments(*, session: Session, params: PostCommentFilterParams):
    stmt = select(Postcomment).where(Postcomment.is_delete==False)
    db_objs = session.excute(stmt)
    retun list(db_objs.scalars().all())


@router.get("/", response_model=list[PostCommentRead])
async def get_post_comments(session: SessionDep, params: Annotated[PostCommentFilterParams, Query()]):
    db_objs = query.get_post_comments(session=session, params=params)
    return db_objs
```

### 문제점
api 응답 시 n+1 문제 발생

### 원인
쿼리 결과를 PostCommentRead 로 변환 시 post, user 의 값이 없어서 값을 얻기위해 추가 쿼리가 발생

관련 로그 예시
```
==== 원본 쿼리 ====
2025-12-20 19:13:10,681 INFO sqlalchemy.engine.Engine SELECT post_comments.id, post_comments.comment, post_comments.post_id, post_comments.user_id, post_comments.is_delete, post_comments.deleted_at, post_comments.created_at, post_comments.updated_at FROM post_comments
=== PostCommentRead 으로 변환 =====
2025-12-20 19:13:10,685 INFO sqlalchemy.engine.Engine SELECT posts.title AS posts_title 
FROM posts 
WHERE posts.id = %(pk_1)s::INTEGER
SELECT posts.title AS posts_title 
FROM posts 
WHERE posts.id = %(pk_1)s::INTEGER
```

### 스탭 1 - 쿼리시 join을 사용
```python
select(PostComment).options(joinedload(PostComment.post), joinedload(PostComment.user))
```

결과 조인이 잘됨
```
SELECT.....FROM post_comments LEFT OUTER JOIN posts AS posts_1 
ON posts_1.id = post_comments.post_id LEFT OUTER JOIN users AS users_1
ON users_1.id = post_comments.user_id
```


### 스탭 2 - 원하는 컬럼만 가져오기 (실패)
post의 content는 데이터가 크므로 해당 데이터를 제외하고 가져오도록 조치 (load_only) 사용

```python
select(PostComment).options(joinedload(PostComment.post).load_only(Post.short_id))
```

결과 쿼리문은 의도한 대로 되었지만 스키마로 변환시 추가 쿼리 발생

### 스탭 3 - 원하는 컬럼 + 스키마 재 정의  - 성공
쿼리문에 맞춤 스키마를 정의
```python
class PostCommentRead(BasePostComment):
    class Post(BaseModel):
        short_id: str
        model_config = ConfigDict(from_attributes=True)

    id: int
    post_id: int | None = Field()
    user_id: int | None = Field()
    post: None | Post = Field()
    user: None | User = Field()

    model_config = ConfigDict(from_attributes=True)  


select(PostComment).options(joinedload(PostComment.post).load_only(Post.short_id))
```

### 결론
- 쿼리문 최적화를 위해 쿼리문 당 스키마를 만들 수 있지만 생산성 측면에서 고려해야됨
- 쿼리문 & 스키마 둘 중에 한개만 변경되도 n+1 문제가 발생할 수 있으므로 테스트 코드의 중요성이 높음

### 적용 방안
- 공통 read 스키마를 만들고 상속하는 형태로 정의
- 공통 read 스키마에는 nested 구조가 아니도록 설계
- API 응답을 위한 스키마는 API 당 1개를 만들고 공통 쿼리문에 대한 DTO 생성 후 DTO에서 API 응답 스키마로 변환해서 사용할 수 있도록 설계


### 참고 사용 모델 및 스키마


```python
# 스키마

 class Post(BasePost):
     id: int
     short_id: str
     model_config = ConfigDict(from_attributes=True)

  class User(BaseUser):
     id: int
     nickname: str
     model_config = ConfigDict(from_attributes=True)

class PostCommentRead(BasePostComment):
    id: int
    post_id: int | None = Field()
    user_id: int | None = Field()
    post: None | Post = Field()
    user: None | User = Field()

    model_config = ConfigDict(from_attributes=True)


# 모델
class User(SoftDeleteMixin, TimestampMixin, BaseModel):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(Integer, primary_key=True)
    email: Mapped[str] = mapped_column(String(320), unique=True)
    hashed_password: Mapped[str] = mapped_column(String(250))
    nickname: Mapped[str] = mapped_column(String(30))
    is_active: Mapped[bool] = mapped_column(default=True, server_default=true())
    posts: Mapped[list[Post]] = relationship(back_populates="user")
    comments: Mapped[list[PostComment]] = relationship(back_populates="user")


class Post(SoftDeleteMixin, TimestampMixin, BaseModel):
    __tablename__ = "posts"

    id: Mapped[int] = mapped_column(Integer, primary_key=True)
    short_id: Mapped[str] = mapped_column(String(12), unique=True, index=True)
    title: Mapped[str] = mapped_column(String(100))
    content: Mapped[str] = mapped_column(Text())
    user_id: Mapped[int | None] = mapped_column(ForeignKey("users.id", ondelete="SET NULL"), index=True)
    user: Mapped[User] = relationship(back_populates="posts")
    comments: Mapped[list[PostComment]] = relationship(back_populates="post")


class PostComment(SoftDeleteMixin, TimestampMixin, BaseModel):
    __tablename__ = "post_comments"

    id: Mapped[int] = mapped_column(Integer, primary_key=True)
    comment: Mapped[str] = mapped_column(Text())

    post_id: Mapped[int | None] = mapped_column(ForeignKey("posts.id", ondelete="SET NULL"), index=True)
    post: Mapped[Post] = relationship(back_populates="comments")

    user_id: Mapped[int | None] = mapped_column(ForeignKey("users.id", ondelete="SET NULL"), index=True)
    user: Mapped[User] = relationship(back_populates="comments")

```


## 선택적 select 관련 pydantic 모델생성
- select에서 join 시 원하는 데이터만 가져오고 싶어도 스키마로 변환시 스키마의 정의된 값이 select에 없으면 해당 값을 가져오기 위해 n+1 문제가 발생할 수 있다.

### 해결방안 - 전용 모델을 만든다.

#### 방법 nested class 정의 한다.
 - 이름 중복이 발생할 수 있으므로 nested class를 생성해서 정의한다.
  - 장점
    - 해당 스키마의 구조를 한 눈에 볼수 있다.
    - 이름 중복 이슈를 해결할 수 있다.
        -  예를 들어 post에서 가져올 user의 정보와 comment에서 가져와야될 user의 정보가 다를 수 있다.
        - 이럴경우 따로 정의해야되는데, nested class 구조가 아니면 이름 중복을 피하기 위해서 클래스 명이 길어 질 수 있다.
  - 단점 : pydantic 공식문서에는 해당 방법이 없으므로 올바는 방법인지 검증 할 수 없다.
    - 관련 공식문서를 class를 한개씩 정의한 후 합치는 방식 (https://docs.pydantic.dev/latest/concepts/models/#nested-attributes)
```python
from pydantic import BaseModel, ConfigDict


class PostCommentListRead(BaseModel):
    class UserSimpleRead(BaseModel):
        nickname: str
        model_config = ConfigDict(from_attributes=True)

    class PostSimpleRead(BaseModel):
        short_id: str
        model_config = ConfigDict(from_attributes=True)

    id: int
    comment: str
    created_at: datetime

    user: UserSimpleRead
    post: PostSimpleRead
```