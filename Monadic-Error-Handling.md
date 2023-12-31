```py
from returns.maybe import Maybe, Some, Nothing
from returns.pointfree import bind

def risky_operation(x: int) -> Maybe[int]:
    if x < 0: return Nothing
    return Some(x * 2)

def increment(x: int) -> int:
    return Some(x + 1)

risky_result = risky_operation(-1)
incremented_result = bind(increment)(risky_result)

print(incremented_result.value_or(None)) # None

risky_result = risky_operation(1)
incremented_result = bind(increment)(risky_result)

print(incremented_result.value_or(None)) # 3
```