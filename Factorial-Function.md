
```py
def factorial(n: int) -> int:
    if n in [0, 1]: return 1
    if n < 0: raise ValueError("Cannot calculate factorial of a negative number")

    return n * factorial(n - 1)

print(factorial(5)) # 120
```