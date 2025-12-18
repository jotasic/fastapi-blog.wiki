MappedAsDataclass

## created_at, updated_at 에 default 값에 대한 차이 없애기
- 각각 default=lambda: datetime.now(UTC) 설정 시, 각각 호출하므로 값이 미묘하게 달라짐

```python
class TimestampMixin:
    created_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True),
        default=lambda: datetime.now(UTC),
        server_default=func.now(),
    )
    updated_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True),
        default=lambda: datetime.now(UTC),
        onupdate=lambda: datetime.now(UTC),
        server_default=func.now(),
    )
```


### 해결방안1 : default 값을 없애고 db server 기본값을 사용
```diff
class TimestampMixin:
    created_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True),
-       default=lambda: datetime.now(UTC),
        server_default=func.now(),
    )
    updated_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True),
-       default=lambda: datetime.now(UTC),
        onupdate=lambda: datetime.now(UTC),
        server_default=func.now(),
    )
```

### 해결방안2 : 이벤트 리스너를 이용
```python
@event.listens_for(TimestampMixin, "before_insert", propagate=True)
def setup_timestamps(mapper, connection, target):
    print("setup_timestamps ca")
    current = datetime.now(UTC)
    if not target.created_at:
        target.created_at = current
        target.updated_at = current

    if not target.updated_at:
        target.updated_at = target.created_at
```

### 최종 적용 : 해결방안2
- 서버에서 시간을 컨트롤 하기 위해서