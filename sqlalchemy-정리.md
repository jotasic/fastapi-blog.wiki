MappedAsDataclass

## created_at, updated_at default 값의 불일성 해결
- default=lambda: datetime.now(UTC) 설정 시, 각각 호출하므로 값이 일치하지 않음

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

<img width="545" height="138" alt="image" src="https://github.com/user-attachments/assets/ada2942d-9f36-4b57-a838-1c136cc29b34" />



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

### 결론
해결방안2 적용
1. **서버 측 시간 제어**: 데이터베이스(DB)마다 다를 수 있는 시간 설정에 의존하지 않고, 애플리케이션 서버에서 일관된 시간 생성을 보장하기 위해 이 방식을 채택함.
2. **시간 일치성 확보**: created_at과 updated_at 사이의 미세한 오차(ms 단위) 자체는 비즈니스 로직상 치명적이지 않을 수 있으나, 필드 정의 순서나 실행 시점에 따라 updated_at이 created_at보다 과거로 기록되는 논리적 모순을 방지하기 위해 단일 시점의 타임스탬프를 주입함.
3. **유연한 아키텍처**: 향후 서버 기본값 생성 방식이 더 유리하다고 판단될 경우, 모델 전체를 수정할 필요 없이 해당 이벤트 리스너만 제거하거나 교체하여 손쉽게 전략을 변경할 수 있도록 설계함.

