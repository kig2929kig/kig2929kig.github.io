---
layout: single
title: "하노이 탑 알고리즘: 재귀 원리와 파이썬 구현"
excerpt: "하노이 탑의 규칙과 2^n-1 이동 횟수가 나오는 이유, 재귀로 푸는 코드를 정리했습니다. 직접 풀어보는 콘솔 게임까지 담았습니다."
classes: wide
toc: true
categories: ["CS & 자료구조"]
tags: [자료구조, 알고리즘, 파이썬]
description: "하노이 탑의 규칙과 2^n-1 이동 횟수가 나오는 이유, 재귀로 푸는 코드를 정리했습니다. 직접 풀어보는 콘솔 게임까지 담았습니다."
redirect_from: ["/data structure/datastructure2/"]
---

하노이 탑은 재귀 함수의 교과서적인 예제입니다. 그런데 막상 코드를 보면 "왜 이렇게 짧은 코드가 답이 되지?" 싶습니다. 이 글에서는 규칙부터 이동 횟수, 재귀 해법, 직접 풀어보는 콘솔 게임 순서로 정리합니다.

## 규칙

> 퍼즐의 일종으로 3개의 기둥에 꽂을 수 있는 크기가 다른 원판들이 있습니다. 한 번에 한 개의 원판만 옮길 수 있고, 가장 위에 있는 원판만 이동할 수 있습니다. 또한, 큰 원판이 작은 원판 위에 있어서는 안 됩니다.

세 가지 규칙으로 요약됩니다.

1. 한 번에 원판 하나만 옮긴다.
2. 맨 위의 원판만 집을 수 있다.
3. 큰 원판을 작은 원판 위에 올릴 수 없다.

처음에는 A 기둥에 큰 것부터 작은 것 순서로 쌓여 있고, 목표는 **모든 원판을 C 기둥으로 옮기는 것**입니다.

## 이동 횟수: 2ⁿ - 1

원판이 n개일 때 필요한 최소 이동 횟수는 **2ⁿ - 1** 번입니다. 이 수를 **메르센 수**라고 부릅니다. 2의 거듭제곱에서 1이 모자란 수입니다.

| 원판 수 | 최소 이동 횟수 | 1초에 1번 옮긴다면 |
|---|---|---|
| 1 | 1 | 1초 |
| 3 | 7 | 7초 |
| 5 | 31 | 31초 |
| 10 | 1,023 | 약 17분 |
| 20 | 1,048,575 | 약 12일 |
| 30 | 1,073,741,823 | 약 34년 |
| 64 | 18,446,744,073,709,551,615 | 약 5,845억 년 |

64개짜리 전설이 바로 여기서 나옵니다.

> 한 번의 실수 없이 64개의 원판을 옮기는 데 2⁶⁴ - 1 = 18,446,744,073,709,551,615번을 움직여야 하고, 1초당 한 번 원판을 움직일 때 **584,554,049,253년**이 걸립니다.

우주의 나이가 약 138억 년이니, 그 40배가 넘는 시간입니다. 물론 실제로는 이 시간을 기다릴 필요가 없습니다. 하노이 탑은 프랑스 수학자 **에두아르 뤼카**가 클라우스 교수라는 필명으로 1883년에 발표한 퍼즐이고, 64개 이야기는 수도사의 전설을 붙인 것입니다.

[참조: 위키백과 - 하노이의 탑](https://ko.wikipedia.org/wiki/%ED%95%98%EB%85%B8%EC%9D%B4%EC%9D%98_%ED%83%91)

## 왜 재귀가 답인가

핵심 아이디어는 하나입니다. **"원판 n개를 옮기려면, n-1개를 먼저 다른 기둥으로 치워야 한다."**

1. 위쪽 n-1개를 A → B(보조 기둥)로 옮긴다.
2. 가장 큰 원판 하나를 A → C로 옮긴다.
3. B에 있는 n-1개를 C로 옮긴다.

1번과 3번은 "n-1개를 옮기는 문제"이므로 같은 방법을 다시 쓰면 됩니다. 원판이 1개가 될 때까지 쪼개지면, 그때는 그냥 옮기면 됩니다.

이 구조 때문에 이동 횟수도 자연스럽게 `T(n) = 2T(n-1) + 1`이 되고, 이를 풀면 `2ⁿ - 1`입니다.

[![하노이 탑의 3단계 분해: n-1개를 보조로, 가장 큰 원반을 목적지로, n-1개를 목적지로](/assets/images/diagrams/hanoi-recursion-steps.png)](/assets/images/diagrams/hanoi-recursion-steps.png)

*원반 n개를 옮기는 일은 'n-1개 옮기기 두 번 + 가장 큰 원반 한 번'으로 쪼개진다.*

## 재귀 해법 코드

```python
def hanoi(n, src="A", dst="C", via="B", moves=None):
    """n개를 src에서 dst로 옮기는 최소 이동 순서를 리스트로 돌려준다."""
    if moves is None:
        moves = []
    if n == 0:
        return moves
    hanoi(n - 1, src, via, dst, moves)   # ① n-1개를 보조 기둥으로
    moves.append((src, dst))             # ② 가장 큰 원판을 목적지로
    hanoi(n - 1, via, dst, src, moves)   # ③ 보조 기둥의 n-1개를 목적지로
    return moves


moves = hanoi(3)
print(len(moves), "번")          # 7 번
for i, (a, b) in enumerate(moves, 1):
    print(f"{i:2d}. {a} -> {b}")
```

```text
 1. A -> C
 2. A -> B
 3. C -> B
 4. A -> C
 5. B -> A
 6. B -> C
 7. A -> C
```

함수는 딱 세 줄짜리 본체로 끝납니다. `n == 0`이면 아무것도 하지 않고 돌아오는 것이 **종료 조건(기저 조건)** 입니다. 이 조건이 없으면 재귀가 끝나지 않고 `RecursionError`가 납니다.

> 💡 파이썬의 기본 재귀 한도는 1000번 정도입니다. 원판이 많아지면 `sys.setrecursionlimit()`으로 늘릴 수 있지만, 애초에 2ⁿ번 움직여야 하므로 원판 30개만 되어도 실행이 끝나지 않습니다. 재귀 깊이보다 **연산 횟수**가 먼저 한계입니다.

## 직접 풀어보는 콘솔 게임

재귀 해법을 이해하기 전에 손으로 풀어 보면 규칙이 몸에 붙습니다. 아래는 원판 5개짜리 게임입니다. `AB`처럼 **옮길 기둥 두 글자**를 입력합니다.

```python
import copy
import sys

TOTAL_DISKS = 5

COMPLETE_TOWER = list(range(TOTAL_DISKS, 0, -1))

def main() :
  towers = {'A':copy.copy(COMPLETE_TOWER), "B": [], "C": []}

  while True :
    displayTowers(towers)
    fromTower, toTower = askForPlayerMove(towers)

    disk = towers[fromTower].pop()
    towers[toTower].append(disk)

    if COMPLETE_TOWER in (towers['B'], towers['C']) :
      displayTowers(towers)
      print("You have solved the puzzle! Well done!")
      sys.exit(0)

def askForPlayerMove(towers) :
  while True :
    print("Enter the letters of 'from' and 'to' towers, or QUIT.")
    response = input("> ").upper().strip()

    if response == 'QUIT' :
      print("Thanks for playing!")
      sys.exit()

    if response not in ('AB', 'AC', 'BA', 'BC', 'CA', 'CB') :
      print("Enter one of AB, AC, BA, CA, or CB.")
      continue

    fromTower, toTower = response[0], response[1]

    if len(towers[fromTower]) == 0 :
      print("You selected a tower with no disk.")
      continue
    elif len(towers[toTower]) == 0:
      return fromTower, toTower
    elif towers[toTower][-1] < towers[fromTower][-1] :
      print("Can\'t put larger disks on top of smaller ones.")
      continue
    else :
      return fromTower, toTower

def displayTowers(towers) :

  for level in range(TOTAL_DISKS, 0, -1):
    for tower in (towers['A'], towers['B'], towers['C']) :
      if level > len(tower) :
        displayDisk(0)
      else :
        displayDisk(tower[level-1])
    print()
  emptySpace = ' ' * (TOTAL_DISKS)
  print('{0} A{0}{0} B{0}{0} C\n'.format(emptySpace))
def displayDisk(width) :
  emptySpace = ' ' * (TOTAL_DISKS - width)

  if width == 0 :
    print(emptySpace + '||' + emptySpace, end='')
  else :
    disk = '@' * width
    numLabel = str(width).rjust(2, '_')
    print(emptySpace + disk + numLabel + disk + emptySpace, end='')

if __name__ == "__main__" :
  main()
```

### 코드가 하는 일

| 함수 | 역할 |
|---|---|
| `main()` | 기둥 상태(`towers` 딕셔너리)를 들고 게임 루프를 돈다. 완성되면 종료 |
| `askForPlayerMove()` | 입력 검증. 잘못된 입력·빈 기둥·큰 원판 위에 놓기를 모두 걸러 낸다 |
| `displayTowers()` | 맨 위 층부터 3개 기둥을 나란히 그린다 |
| `displayDisk()` | 원판 하나를 `@` 문자로, 폭에 맞춰 그린다 |

기둥은 **리스트**로 표현하고, 맨 위 원판이 리스트의 **마지막 원소**입니다. 그래서 옮기기는 `pop()`과 `append()` 두 줄이면 끝납니다.

### 입력 검증의 순서가 중요하다

`askForPlayerMove()`는 세 가지를 차례로 확인합니다.

1. 기둥 이름이 `AB`, `AC` … 중 하나인가
2. 출발 기둥에 원판이 있는가
3. 목적지 기둥의 맨 위 원판이 더 큰가 (`towers[toTower][-1] < towers[fromTower][-1]`이면 규칙 위반)

3번을 먼저 하면 **빈 기둥에서 `[-1]`을 꺼내다 `IndexError`** 가 납니다. 순서를 지키는 것이 핵심입니다.

## 자주 하는 실수

- **종료 조건을 빠뜨린다** → `RecursionError`. `if n == 0: return`이 반드시 필요합니다.
- **이동 순서를 반대로 적는다** → 두 번째 재귀 호출에서 `src`와 `dst`를 바꿔야 합니다. `hanoi(n-1, via, dst, src)`처럼 인자 순서를 확인하세요.
- **`input()` 결과를 정리하지 않는다** → `"ab"`나 `" AB "`가 들어오면 목록 비교에서 걸러집니다. `.upper().strip()`을 습관처럼 붙이세요.
- **리스트를 그대로 복사한다** → `towers = {"A": COMPLETE_TOWER}`처럼 쓰면 게임을 하면서 **원본 리스트까지 바뀝니다**. `copy.copy()`가 필요한 이유입니다.
- **원판 개수를 늘리고 기다린다** → 30개만 되어도 사실상 끝나지 않습니다. 재귀 해법은 "정답을 출력하는" 용도이고, 사람이 풀 때는 5개 정도가 적당합니다.

## 마무리

하노이 탑은 "문제를 같은 모양의 더 작은 문제로 쪼갠다"는 재귀의 본질을 가장 짧은 코드로 보여 줍니다. 코드는 세 줄인데 그 안에 2ⁿ이라는 무서운 증가율이 숨어 있다는 점이 재미있습니다.

직접 풀어 보시려면 `TOTAL_DISKS = 5`를 3으로 줄여서 시작하는 것을 권합니다. 3개는 7번, 4개는 15번, 5개는 31번이면 풀 수 있습니다.
