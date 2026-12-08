---
layout: single
title: "재귀 함수 원리: 기저 조건과 호출 스택 (파이썬 예제)"
excerpt: "자료구조와 알고리즘의 기본인 재귀 함수를 정리했습니다. 기저 조건과 재귀 호출이라는 두 요소와 팩토리얼·피보나치 같은 예제로 동작 원리를 설명합니다."
classes: wide
categories: ["CS & 자료구조"]
toc: true
tags: [자료구조, 알고리즘, 파이썬]
description: "재귀 함수의 기저 조건과 호출 구조를 수열, 피보나치, 팩토리얼, 하노이 탑 예제로 정리했습니다."
redirect_from: ["/data structure/datastructure/"]
---

## 재귀(recursion)란

> 어떤 것을 정의할 때 자기 자신을 참조하는 것. 함수가 자신의 정의에 의해 정의될 때의 개념.

재귀 함수는 자기 자신을 다시 호출하는 함수입니다. 반복문으로 풀 수 있는 문제도 재귀로 풀 수 있고, 트리나 그래프처럼 구조 자체가 반복되는 문제는 재귀가 훨씬 짧고 명확합니다.

## 재귀 함수의 두 부분

재귀 함수는 반드시 두 가지를 갖습니다.

1. **기저 조건(base case)** — 더 이상 자기 자신을 부르지 않고 답을 돌려주는 조건
2. **재귀 호출(recursive case)** — 더 작은 문제로 줄여서 자기 자신을 다시 부르는 부분

기저 조건이 없으면 함수가 끝나지 않고 호출이 쌓이다가 `RecursionError`로 멈춥니다.

```python
def countdown(n):
    if n == 0:          # 기저 조건
        print("발사!")
        return
    print(n)
    countdown(n - 1)    # 재귀 호출

countdown(3)
```

    3
    2
    1
    발사!

## 1. 수열

초항이 1이고, 공차가 4인 등차수열. 예) 1 5 9 13

```python
def sequence(n):
    if n == 1:
        return 1
    else:
        return sequence(n - 1) + 4

for i in range(1, 5):
    print(sequence(i), end=" ")
```

    1 5 9 13

`sequence(4)`를 부르면 `sequence(3) + 4`, 그 안에서 `sequence(2) + 4`, 다시 `sequence(1)`까지 내려간 뒤, 돌아오면서 4를 더합니다.

## 2. 피보나치 수(Fibonacci numbers)

첫 번째 및 둘째 항이 1이며 그 뒤의 모든 항은 바로 앞 두 항의 합인 수열. 예) 1 1 2 3 5 8 13 21 34

### 2-1. 재귀 함수를 이용한 피보나치 수

```python
def fibo(n):
    if n == 1 or n == 2:
        return 1
    else:
        return fibo(n - 1) + fibo(n - 2)

for i in range(1, 10):
    print(fibo(i), end=" ")
```

    1 1 2 3 5 8 13 21 34

### 2-2. 반복문을 이용한 피보나치 수

```python
def fib(n):
    a, b = 1, 1
    if n == 1 or n == 2:
        return 1

    for i in range(1, n):
        a, b = b, a + b
    return a

for i in range(1, 10):
    print(fib(i), end=" ")
```

    1 1 2 3 5 8 13 21 34

2-1, 2-2 예제의 수열의 항목을 100으로 증가시키면 재귀적 함수의 문제점을 확인할 수 있습니다.

`fibo(35)`쯤만 되어도 눈에 띄게 느려집니다. `fibo(30)`을 계산할 때 `fibo(28)`은 여러 번 다시 계산되기 때문입니다. 같은 계산을 반복하는 것이 재귀의 가장 큰 약점입니다.

## 3. 팩토리얼(factorial)

1! = 1  
2! = 1 x 2  
3! = 1 x 2 x 3  
4! = 1 x 2 x 3 x 4

```python
def factorial(n):
    if n == 1:
        return 1
    else:
        return factorial(n - 1) * n

print(factorial(5))    # 120
```

같은 일을 반복문으로 쓰면 다음과 같습니다.

```python
def fact(n):
    total = 1
    for i in range(1, n + 1):
        total = total * i
    return total

print(fact(5))    # 120
```

## 4. 호출 스택 이해하기

[![factorial(4)의 재귀 호출이 스택에 쌓였다가 반환되며 계산되는 과정](/assets/images/diagrams/recursion-call-stack.png)](/assets/images/diagrams/recursion-call-stack.png)

*내려갈 때는 계산을 미뤄 두고 쌓기만 하다가, 기저 조건에서 만난 값으로 거꾸로 계산한다.*

재귀 함수는 호출할 때마다 스택에 상태가 쌓입니다. `factorial(3)`은 이렇게 진행됩니다.

```
factorial(3)
  -> factorial(2)
       -> factorial(1)  => 1
       <= 1 * 2 = 2
  <= 2 * 3 = 6
```

내려갈 때는 문제를 작게 만들고, 올라올 때 계산 결과를 합칩니다. 그래서 재귀 함수를 읽을 때는 "가장 작은 경우에 무엇을 돌려주는가"부터 확인하면 이해가 빠릅니다.

## 5. 재귀 한도

파이썬은 호출이 너무 깊어지면 `RecursionError: maximum recursion depth exceeded`를 냅니다. 기본 한도는 대략 1000입니다.

```python
import sys

print(sys.getrecursionlimit())    # 1000
sys.setrecursionlimit(5000)       # 늘릴 수는 있지만 권장하지 않음
```

한도를 늘리면 스택 메모리가 부족해져 프로그램이 비정상 종료될 수 있습니다. 깊이가 예상되는 문제라면 반복문으로 바꾸는 편이 안전합니다.

## 6. 메모이제이션으로 느린 재귀 고치기

같은 계산 결과를 저장해 두고 다시 쓰는 방법입니다.

```python
from functools import lru_cache

@lru_cache(maxsize=None)
def fibo(n):
    if n == 1 or n == 2:
        return 1
    return fibo(n - 1) + fibo(n - 2)

print(fibo(100))    # 순식간에 계산
```

`@lru_cache`를 붙이는 것만으로 `fibo(100)`이 바로 계산됩니다. 직접 딕셔너리에 저장해도 됩니다.

```python
memo = {}

def fibo(n):
    if n in memo:
        return memo[n]
    if n <= 2:
        result = 1
    else:
        result = fibo(n - 1) + fibo(n - 2)
    memo[n] = result
    return result
```

## 7. 하노이 탑

재귀가 가장 자연스러운 대표 예제입니다.

```python
def hanoi(n, start, mid, end):
    if n == 1:
        print(f"{start} -> {end}")
        return
    hanoi(n - 1, start, end, mid)
    print(f"{start} -> {end}")
    hanoi(n - 1, mid, start, end)

hanoi(3, "A", "B", "C")
```

원반 `n`개를 옮기는 일은, 위의 `n-1`개를 가운데로 옮기고, 가장 큰 원반을 옮기고, 다시 `n-1`개를 목적지로 옮기는 일로 나뉩니다. 규칙을 그대로 코드로 옮긴 셈입니다.

## 재귀를 쓸까, 반복문을 쓸까

| 상황 | 추천 |
| --- | --- |
| 트리, 그래프 탐색 | 재귀 |
| 하노이 탑, 분할 정복 | 재귀 |
| 단순 누적, 카운트 | 반복문 |
| 깊이가 매우 깊을 수 있음 | 반복문 |
| 같은 계산이 반복됨 | 재귀 + 메모이제이션 |

## 자주 하는 실수

- **기저 조건을 잊는다** — `RecursionError`가 나거나 프로그램이 멈춥니다.
- **기저 조건에 도달하지 못한다** — `n - 1` 대신 `n`을 넘기거나, 0에서 멈춰야 하는데 1까지 내려가면 무한 호출이 됩니다.
- **`print`와 `return`을 섞는다** — 값을 돌려받아야 하는 자리에서 `print()`만 하면 `None`이 쌓입니다.
- **큰 입력에 그대로 쓴다** — 피보나치처럼 같은 계산이 반복되는 문제는 메모이제이션 없이는 실용적이지 않습니다.
- **한도만 늘려 해결하려 한다** — 한도를 늘리는 것은 원인을 가리는 일입니다. 구조를 바꾸는 편이 낫습니다.

## 정리

- 재귀 함수는 기저 조건과 재귀 호출, 두 부분으로 이루어집니다.
- 가장 작은 경우부터 생각하면 읽기 쉬워집니다.
- 깊이와 반복 계산, 두 가지가 재귀의 약점이고, 각각 반복문과 메모이제이션으로 보완합니다.
