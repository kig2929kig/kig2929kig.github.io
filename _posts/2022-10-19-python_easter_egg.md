---
layout: single
title: 파이썬 이스터 에그(Easter egg)
excerpt: "파이썬에 숨겨진 이스터 에그를 모아 봤습니다. import this로 출력되는 파이썬의 선(The Zen of Python)을 비롯해 인터프리터에서 만날 수 있는 재미있는 장면을 소개합니다."
classes: wide
toc: true
categories: ["잠시,멈춤"]
tags:
  - python
  - 이스터에그
  - Zen of Python
description: "import this로 나오는 '파이썬의 선(The Zen of Python)' 19개 격언을 원문과 함께 하나씩 풀어 봅니다. ROT13으로 숨겨진 소스와 다른 이스터 에그도 소개합니다."
---

이스터 에그(Easter Egg)는 프로그램에 **숨겨 둔 메시지**를 말합니다. 파이썬에는 언어 자체에 들어 있는 유명한 이스터 에그가 있습니다.

## 파이썬의 선(禪) 출력하기

파이썬 인터프리터에서 다음 한 줄을 입력해 보세요.

```python
import this
```

그러면 "파이썬의 선(The Zen of Python)"이라는 글이 출력됩니다. 여기서 **선(禪)** 은 불교의 선을 뜻합니다. 인터넷 검색으로 얻은 설명은 "마음을 가다듬고 정신을 통일하여 깨달음의 경지에 도달하게 하는 불교 수행법"이라고 합니다. 코드 이야기 앞에 갑자기 수행법이라니, 묘한 조합입니다.

## 출력 내용

```text
The Zen of Python, by Tim Peters

Beautiful is better than ugly.
Explicit is better than implicit.
Simple is better than complex.
Complex is better than complicated.
Flat is better than nested.
Sparse is better than dense.
Readability counts.
Special cases aren't special enough to break the rules.
Although practicality beats purity.
Errors should never pass silently.
Unless explicitly silenced.
In the face of ambiguity, refuse the temptation to guess.
There should be one-- and preferably only one --obvious way to do it.
Although that way may not be obvious at first unless you're Dutch.
Now is better than never.
Although never is often better than *right* now.
If the implementation is hard to explain, it's a bad idea.
If the implementation is easy to explain, it may be a good idea.
Namespaces are one honking great idea -- let's do more of those!
```

## 한 줄씩 풀어 보기

번역기를 그대로 돌리면 오히려 뜻이 흐려지는 문장이 많습니다. 하나씩 짚어 보겠습니다.

**1. Beautiful is better than ugly.**
아름다운 코드가 추한 코드보다 낫다. 여기서 아름다움은 장식이 아니라 **읽기 좋음**입니다. 변수 이름, 들여쓰기, 함수 길이가 모두 여기에 포함됩니다.

**2. Explicit is better than implicit.**
명시적인 것이 암묵적인 것보다 낫다. 마법처럼 동작하는 코드보다, 어떻게 동작하는지 드러난 코드가 낫다는 뜻입니다. `from module import *`를 꺼리는 이유이기도 합니다.

**3. Simple is better than complex.**
단순한 것이 복잡한 것보다 낫다.

**4. Complex is better than complicated.**
복잡한(complex) 것이 얽히고설킨(complicated) 것보다 낫다. 원문에서 가장 헷갈리는 문장입니다.

- **complex**: 요소와 단계가 많은 것. 문제가 원래 그런 경우가 많습니다.
- **complicated**: 요소 수와 상관없이 **풀기 어렵게 꼬인** 것.

즉 "어쩔 수 없이 여러 부품이 필요한 건 괜찮지만, 쓸데없이 꼬아 놓지는 마라"는 뜻입니다.

**5. Flat is better than nested.**
평평한 것이 중첩된 것보다 낫다. `if` 안의 `for` 안의 `if` 안의 `try`처럼 들여쓰기가 깊어지면 읽기 어려워집니다. 함수로 쪼개서 평평하게 만드세요.

**6. Sparse is better than dense.**
빽빽한 것보다 듬성듬성한 것이 낫다. 한 줄에 여러 동작을 몰아넣지 말고 줄을 나누라는 뜻입니다.

**7. Readability counts.**
가독성은 중요하다. "돌아가기만 하면 된다"는 태도를 정면으로 반박하는 문장입니다.

**8. Special cases aren't special enough to break the rules.**
특별한 경우도 규칙을 깰 만큼 특별하지 않다. 예외 처리를 이유로 일관성을 깨면, 그 예외가 나중에 더 큰 문제가 됩니다.

**9. Although practicality beats purity.**
다만 실용성은 순수함을 이긴다. 8번의 단서입니다. 원칙이 현실에서 발목을 잡으면 실용적인 쪽을 택하라는 뜻입니다. 8번과 9번이 나란히 있는 것이 이 격언집의 성격을 잘 보여 줍니다. **원칙을 세우되 맹신하지 말 것.**

**10. Errors should never pass silently.**
오류는 절대 조용히 지나가면 안 된다. `except: pass`가 왜 위험한지 이 한 줄에 담겨 있습니다.

**11. Unless explicitly silenced.**
명시적으로 침묵시킨 경우는 예외. 10번의 단서입니다. `except FileNotFoundError:`처럼 **무엇을 왜 무시하는지 코드에 적어 두면** 괜찮다는 뜻입니다.

**12. In the face of ambiguity, refuse the temptation to guess.**
모호할 때는 추측하고 싶은 유혹을 거부하라. "아마 이렇게 하면 되겠지"로 넘어가면 대개 나중에 되돌아옵니다.

**13. There should be one — and preferably only one — obvious way to do it.**
뭔가를 하는 분명한 방법은 하나여야 하고, 가급적 하나뿐이어야 한다. 같은 일을 하는 코드가 프로젝트에 세 가지 스타일로 존재하면 유지보수가 힘들어집니다.

**14. Although that way may not be obvious at first unless you're Dutch.**
다만 그 방법이 처음부터 분명하지는 않을 수 있다 — 네덜란드 사람이 아니라면. 파이썬을 만든 **귀도 반 로섬이 네덜란드 사람**이라서 나온 농담입니다.

**15. Now is better than never.**
지금 하는 것이 안 하는 것보다 낫다.

**16. Although never is often better than *right* now.**
다만 영영 안 하는 것이 **당장** 하는 것보다 나을 때가 많다. 15번의 단서입니다. 급하게 기능을 넣느니 설계를 한 번 더 보는 게 나을 때가 있다는 뜻입니다.

**17. If the implementation is hard to explain, it's a bad idea.**
구현을 설명하기 어렵다면 나쁜 아이디어다. 동료에게 5분 안에 설명이 안 된다면 설계를 다시 보라는 신호입니다.

**18. If the implementation is easy to explain, it may be a good idea.**
설명하기 쉽다면 좋은 아이디어일 수 있다. "좋은 아이디어다"가 아니라 "좋을 수도 있다"라는 점이 재미있습니다. 확신하지 말라는 겸손이 담겨 있습니다.

**19. Namespaces are one honking great idea — let's do more of those!**
네임스페이스는 정말 좋은 아이디어다. 더 많이 쓰자. 이름이 충돌하지 않게 묶어 두는 것(모듈, 패키지, 클래스)이 파이썬 설계의 중심이라는 뜻입니다.

## 20개인데 19개만 있다?

원문을 세어 보면 **19줄**입니다. 그런데 "파이썬에는 20개의 격언이 있는데 하나는 빠져 있다"는 이야기가 널리 퍼져 있습니다. 실제로 이 목록은 20개 중 19개만 공개된 것으로 알려져 있고, 마지막 하나는 공식적으로 확정된 문장이 없습니다. 즉 19줄이 전부입니다. (그래서 "빠진 한 줄 찾기"가 파이썬 커뮤니티의 오랜 떡밥입니다.)

목록을 작성한 **Tim Peters**는 Timsort 하이브리드 정렬 알고리즘을 만들고 파이썬 구현에 크게 기여한 미국 소프트웨어 개발자입니다. [위키백과](https://en.m.wikipedia.org/wiki/Tim_Peters_(software_engineer))

## 숨겨진 소스: ROT13

재미있는 점이 하나 더 있습니다. 선의 원문은 `this` 모듈의 소스에 **그대로 적혀 있지 않습니다.** 카이사르 암호의 일종인 ROT13으로 암호화되어 있고, 모듈을 가져올 때 복호화해서 출력합니다.

```python
import this

print(this.s[:40])   # Gur Mra bs Clguba, ol Gvz Crgref ...  ← 암호문
print(len(this.d))   # 52  ← 복호화 표
```

"아름다운 코드"를 이야기하는 글을, 그 자체로 암호문에 숨겨 둔 장난입니다.

## 다른 이스터 에그들

```python
import antigravity   # 웹 브라우저로 xkcd 만화(353번)가 열린다

from __future__ import braces
# SyntaxError: not a chance
```

마지막 줄은 **문법 오류**가 정상입니다. 파이썬에서 중괄호로 블록을 쓰면 안 된다는 요청에 대한 답이 "not a chance(그럴 리 없어)"입니다. 에러 메시지 자체가 답변인 셈입니다.

## 자주 하는 실수

- **`import this`가 값을 돌려준다고 생각한다** → 돌려주는 값은 없고, 출력이 부수 효과로 일어납니다. 함수처럼 `this()`라고 호출하면 `TypeError`가 납니다.
- **`this`를 변수 이름으로 쓰려 한다** → `import this` 후 `this`는 모듈 객체입니다. 변수로 덮어쓰지 마세요.
- **격언을 규칙으로 외운다** → 8번과 9번, 15번과 16번처럼 서로 반대되는 문장이 일부러 나란히 있습니다. 상황에 따라 판단하라는 뜻입니다.

## 정리

- `import this` 한 줄로 파이썬 설계 철학 19개를 볼 수 있습니다.
- 가장 실용적인 세 문장만 꼽자면 **가독성(7)**, **명시성(2)**, **`except: pass` 금지(10)** 입니다.
- 남는 문장은 직접 코드를 작성하면서 하나씩 체감하는 수밖에 없습니다.
