---
layout: single
title: "[파이썬 문법 #09] 객체지향 프로그래밍(OOP): class, 상속, 매직 메서드, @dataclass"
classes: wide
toc: true
categories: [Python]
tags: [파이썬, Python, 파이썬문법, 객체지향, class, 상속, dataclass, property]
excerpt: "데이터와 그 데이터를 다루는 함수를 한 덩어리로 묶는 것이 객체지향의 출발점입니다. class와 __init__, self의 의미, 상속과 합성의 선택, 매직 메서드, @property, @dataclass까지 실무에 필요한 만큼만 정리했습니다."
---

> 🐍 **파이썬 문법 기초부터 고급까지 (전 12편)**
> [← 8편 파일 입출력과 예외 처리](/python/python-grammar-08-files-exceptions/) · **9편 · 객체지향** · [시리즈 전체 보기](/categories/#python) · [10편 이터레이터와 제너레이터 →](/python/python-grammar-10-iterators-generators/)

안녕하세요! 9편에서는 **객체지향 프로그래밍(OOP)** 을 다룹니다.

지금까지는 데이터(리스트·딕셔너리)와 함수를 따로 배웠습니다. 그런데 프로그램이 커지면 "이 데이터는 이 함수하고만 같이 다녀야 하는데"라는 상황이 생깁니다. 예를 들어 은행 계좌는 `balance`와 `deposit()`, `withdraw()`가 한 몸처럼 움직여야 합니다. **데이터와 그 데이터를 다루는 함수를 하나로 묶은 것**이 객체이고, 그 설계도가 클래스입니다.

이번 편은 ① 클래스의 기본 문법과 `self`, ② 상속보다 중요한 **합성**, ③ 매직 메서드·`@property`·`@dataclass` 같은 실무 도구 순서로 진행합니다. 객체지향은 이론이 많지만, 파이썬에서는 **"관련 있는 데이터와 함수를 묶고, 필요한 만큼만 추상화한다"** 정도로 이해하면 충분합니다.

---

## 1. 클래스가 없을 때의 불편함

계좌 정보를 딕셔너리로 관리해 봅시다.

```python
account = {"owner": "인구", "balance": 1000}

def deposit(account, amount):
    account["balance"] += amount

def withdraw(account, amount):
    if amount > account["balance"]:
        print("잔액 부족")
        return
    account["balance"] -= amount

deposit(account, 500)
withdraw(account, 2000)
print(account)
```

```text
잔액 부족
{'owner': '인구', 'balance': 1500}
```

동작은 하지만 문제가 있습니다.

- `account`를 아무 함수에나 넘길 수 있어, `balance`를 직접 고치는 코드가 생깁니다.
- 계좌가 여러 개가 되면 함수마다 `account`를 첫 인자로 넘겨야 합니다.
- "계좌가 할 수 있는 일"이 코드 곳곳에 흩어져 있습니다.

클래스로 묶으면 이 셋이 한 곳에 모입니다.

```python
class BankAccount:
    def __init__(self, owner, balance=0):
        self.owner = owner
        self.balance = balance

    def deposit(self, amount):
        self.balance += amount
        return self.balance

    def withdraw(self, amount):
        if amount > self.balance:
            raise ValueError("잔액 부족")
        self.balance -= amount
        return self.balance

account = BankAccount("인구", 1000)
account.deposit(500)
print(account.balance)      # 1500
```

---

## 2. 클래스의 기본 구조

```python
class Dog:
    species = "강아지"          # 클래스 속성 (모든 인스턴스 공유)

    def __init__(self, name, age):
        self.name = name        # 인스턴스 속성
        self.age = age

    def bark(self):
        return f"{self.name}: 멍멍!"

    def introduce(self):
        return f"{self.name}, {self.age}살, {self.species}"


dog = Dog("초코", 3)
print(dog.name)             # 초코
print(dog.bark())           # 초코: 멍멍!
print(dog.introduce())      # 초코, 3살, 강아지
print(Dog.species)          # 강아지
```

| 용어 | 설명 |
|---|---|
| 클래스 | 설계도 (`Dog`) |
| 인스턴스 | 설계도로 만든 실제 객체 (`dog`) |
| 속성 | 객체가 가진 데이터 (`name`, `age`) |
| 메서드 | 객체가 할 수 있는 동작 (`bark()`) |
| `__init__` | 인스턴스가 만들어질 때 자동 호출되는 초기화 메서드 |
| `self` | 메서드를 호출한 **그 인스턴스** 자신 |

### `self`는 왜 필요할까

```python
class Counter:
    def __init__(self):
        self.count = 0

    def increase(self):
        self.count += 1

a = Counter()
b = Counter()
a.increase()
a.increase()
b.increase()

print(a.count)      # 2
print(b.count)      # 1
```

`a.increase()`는 내부적으로 `Counter.increase(a)`와 같습니다. `self`에 `a`가 들어가므로, `a`의 `count`만 증가합니다. **`self`를 빠뜨리면** 호출할 때 인자 수가 맞지 않아 `TypeError`가 납니다.

```python
class Broken:
    def hello():            # self 누락
        return "hello"

# Broken().hello()
# TypeError: Broken.hello() takes 0 positional arguments but 1 was given
```

### `__init__`은 생성자가 아니라 초기화 메서드

`__init__`은 객체가 **이미 만들어진 뒤** 속성을 채우는 역할입니다. 객체 생성 자체는 `__new__`가 담당합니다. 실무에서는 `__init__`만 알면 충분합니다.

`__init__`의 반환값은 항상 `None`이어야 합니다. `return`을 쓰면 `TypeError`가 납니다.

```python
class Wrong:
    def __init__(self):
        return "값"     # TypeError: __init__() should return None, not 'str'
```

---

## 3. 클래스 속성 vs 인스턴스 속성

```python
class Dog:
    species = "강아지"       # 클래스 속성

    def __init__(self, name):
        self.name = name     # 인스턴스 속성

a = Dog("초코")
b = Dog("보리")

print(a.species, b.species)     # 강아지 강아지
print(Dog.species)              # 강아지

a.species = "푸들"               # a에만 인스턴스 속성이 생김
print(a.species, b.species)     # 푸들 강아지
print(Dog.species)              # 강아지
```

읽을 때는 인스턴스 → 클래스 순으로 찾고, **대입하면 인스턴스 속성이 새로 생깁니다.** 클래스 속성을 바꾸려면 `Dog.species = ...`처럼 클래스에 대입해야 합니다.

### ⚠️ 가변 클래스 속성의 함정

6편의 가변 기본값과 같은 문제입니다.

```python
class ShoppingCart:
    items = []          # ❌ 모든 인스턴스가 공유

    def add(self, item):
        self.items.append(item)

a = ShoppingCart()
b = ShoppingCart()
a.add("사과")
print(b.items)          # ['사과']  ← b에도 들어감
```

`items`는 클래스에 하나만 존재하고, `self.items.append()`는 그 리스트를 수정할 뿐입니다. 인스턴스마다 따로 가지려면 `__init__`에서 만드세요.

```python
class ShoppingCart:
    def __init__(self):
        self.items = []     # ✅ 인스턴스마다 새 리스트

    def add(self, item):
        self.items.append(item)
```

---

## 4. 매직 메서드(던더 메서드)

`__init__`처럼 앞뒤에 밑줄 두 개가 붙은 메서드를 **매직 메서드** 또는 **던더(dunder) 메서드**라고 합니다. 특정 문법이나 내장 함수가 호출될 때 자동으로 실행됩니다.

| 매직 메서드 | 호출되는 상황 | 예 |
|---|---|---|
| `__init__` | 인스턴스 생성 | `Dog("초코")` |
| `__str__` | `print()`, `str()` | `print(dog)` |
| `__repr__` | `repr()`, 디버거, 리스트 출력 | `repr(dog)` |
| `__eq__` | `==` | `a == b` |
| `__lt__` | `<` | `a < b` |
| `__len__` | `len()` | `len(cart)` |
| `__getitem__` | `obj[key]` | `cart[0]` |
| `__contains__` | `in` | `"사과" in cart` |
| `__iter__` | `for x in obj` | `for x in cart` |
| `__add__` | `+` | `a + b` |
| `__call__` | `obj()` | `dog()` |

### `__str__`와 `__repr__`

```python
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __str__(self):
        return f"({self.x}, {self.y})"

    def __repr__(self):
        return f"Point(x={self.x}, y={self.y})"

p = Point(3, 4)
print(p)              # (3, 4)          ← __str__
print(repr(p))        # Point(x=3, y=4) ← __repr__
print([p])            # [Point(x=3, y=4)] ← 리스트 안에서는 __repr__
```

- `__str__`은 **사용자에게 보여줄** 문자열
- `__repr__`은 **개발자가 볼** 문자열(디버깅용, `eval`로 재현 가능하면 이상적)

`__str__`이 없으면 `print(p)`는 `__repr__`을 씁니다. 둘 다 없으면 `<__main__.Point object at 0x...>`처럼 나옵니다.

### `__eq__`와 `__hash__`

```python
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __eq__(self, other):
        if not isinstance(other, Point):
            return NotImplemented
        return (self.x, self.y) == (other.x, other.y)

print(Point(1, 2) == Point(1, 2))     # True
print(Point(1, 2) == Point(3, 4))     # False
```

`__eq__`를 정의하면 `__hash__`는 자동으로 `None`이 되어 **해시 불가**가 됩니다. 딕셔너리 키나 집합 원소로 쓰려면 `__hash__`도 정의해야 합니다.

```python
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __eq__(self, other):
        return isinstance(other, Point) and (self.x, self.y) == (other.x, other.y)

    def __hash__(self):
        return hash((self.x, self.y))

print(len({Point(1, 2), Point(1, 2)}))     # 1  ← 같은 값이라 하나만
```

`__eq__`에서 `NotImplemented`를 반환하는 것은 "이 타입과는 비교 방법을 모르겠다"는 뜻입니다. 파이썬이 상대방의 `__eq__`를 시도하게 해 줍니다. `False`를 반환하면 비교 자체를 포기하는 것과 같습니다.

### `__len__`, `__getitem__`, `__contains__`

```python
class Playlist:
    def __init__(self, songs):
        self.songs = list(songs)

    def __len__(self):
        return len(self.songs)

    def __getitem__(self, index):
        return self.songs[index]

    def __contains__(self, song):
        return song in self.songs

p = Playlist(["밤편지", "좋은 날"])
print(len(p))                 # 2
print(p[0])                   # 밤편지
print("좋은 날" in p)          # True
```

`__len__`은 **0 이상의 정수**를 반환해야 합니다. 문자열을 반환하면 `TypeError`가 납니다.

---

## 5. 상속: 기존 클래스를 확장하기

```python
class Animal:
    def __init__(self, name):
        self.name = name

    def speak(self):
        return "..."

class Dog(Animal):
    def speak(self):            # 오버라이딩
        return f"{self.name}: 멍멍!"

class Cat(Animal):
    def __init__(self, name, indoor=True):
        super().__init__(name)  # 부모 초기화 호출
        self.indoor = indoor

    def speak(self):
        return f"{self.name}: 야옹!"

dog = Dog("초코")
cat = Cat("나비")
print(dog.speak())      # 초코: 멍멍!
print(cat.speak())      # 나비: 야옹!
print(isinstance(dog, Animal))    # True
print(issubclass(Dog, Animal))    # True
```

`super().__init__(name)`은 부모의 초기화를 실행합니다. **빠뜨리면** 부모가 만든 속성이 없어 나중에 `AttributeError`가 납니다.

### 메서드 오버라이딩과 부모 메서드 호출

```python
class Logger:
    def log(self, message):
        print(f"[LOG] {message}")

class TimestampLogger(Logger):
    def log(self, message):
        from datetime import datetime
        now = datetime.now().strftime("%H:%M:%S")
        super().log(f"{now} {message}")

TimestampLogger().log("시작")
```

```text
[LOG] 23:45:01 시작
```

(시각은 실행 시점에 따라 달라집니다.)

### 다중 상속과 MRO

파이썬은 여러 부모를 가질 수 있습니다. 메서드를 찾는 순서를 **MRO(Method Resolution Order)** 라고 합니다.

```python
class A:
    def hello(self):
        return "A"

class B(A):
    pass

class C(A):
    def hello(self):
        return "C"

class D(B, C):
    pass

print(D().hello())        # C
print([cls.__name__ for cls in D.__mro__])
```

```text
C
['D', 'B', 'C', 'A', 'object']
```

`D`는 `B`를 먼저 보지만 `B`에 `hello`가 없어 `C`로 가고, 거기서 찾습니다. MRO는 **왼쪽 부모 → 오른쪽 부모 → 공통 조상** 순서입니다.

다중 상속은 강력하지만 복잡해지기 쉽습니다. 실무에서는 **믹스인(mixin)** 처럼 작은 기능 조합에 쓰고, 일반적인 경우에는 한 개의 부모만 상속하는 편이 안전합니다.

---

## 6. 상속보다 합성

상속은 "is-a" 관계에만 써야 합니다. "Dog is an Animal"은 맞지만, "Car is an Engine"은 아닙니다. 자동차는 엔진을 **가집니다**(has-a).

```python
# ❌ 상속이 어색한 예
class Engine:
    def start(self):
        return "엔진 시동"

class Car(Engine):      # 자동차는 엔진이 아니다
    pass

# ✅ 합성
class Engine:
    def start(self):
        return "엔진 시동"

class Car:
    def __init__(self):
        self.engine = Engine()      # 엔진을 가진다

    def start(self):
        return f"자동차: {self.engine.start()}"

print(Car().start())     # 자동차: 엔진 시동
```

합성은 부품을 갈아 끼우기 쉽고, 상속의 깊은 사슬에서 생기는 "부모를 고치면 자식이 깨지는" 문제를 줄여 줍니다. **"is-a"가 확실할 때만 상속, 나머지는 합성**이라고 기억하세요.

---

## 7. `@property`: 메서드를 속성처럼

`balance`를 아무나 마이너스로 바꾸지 못하게 하고 싶습니다.

```python
class BankAccount:
    def __init__(self, balance=0):
        self._balance = balance      # _는 "내부용"이라는 관례

    @property
    def balance(self):
        return self._balance

    @balance.setter
    def balance(self, value):
        if value < 0:
            raise ValueError("잔액은 0 이상이어야 합니다")
        self._balance = value

account = BankAccount(1000)
print(account.balance)       # 1000  ← 메서드인데 속성처럼 접근

account.balance = 2000       # setter 호출
print(account.balance)       # 2000

# account.balance = -100     # ValueError: 잔액은 0 이상이어야 합니다
```

`@property`를 쓰면 **읽기/쓰기 로직을 메서드로 유지하면서, 사용하는 쪽은 속성처럼** 다룰 수 있습니다. 나중에 검증 로직을 추가해도 호출부를 바꾸지 않아도 되는 장점이 있습니다.

### 캡슐화와 이름 맹글링

파이썬에는 진짜 `private`가 없습니다. 관례와 이름 변형으로 의도를 표현합니다.

| 표기 | 의미 | 접근 |
|---|---|---|
| `name` | 공개 | 자유롭게 |
| `_name` | 내부용(관례) | 가능하지만 쓰지 말 것 |
| `__name` | 이름 맹글링 | `obj._Class__name`으로만 접근 |

```python
class Secret:
    def __init__(self):
        self.__token = "abc"

s = Secret()
# print(s.__token)        # AttributeError
print(s._Secret__token)    # abc  ← 가능은 하지만 권장하지 않음
```

`__token`은 `_Secret__token`으로 이름이 바뀝니다. 상속에서 우연한 충돌을 막기 위한 장치이지, 보안 장치가 아닙니다.

---

## 8. `@classmethod`와 `@staticmethod`

| 종류 | 첫 인자 | 용도 |
|---|---|---|
| 인스턴스 메서드 | `self` | 인스턴스 데이터 사용 |
| `@classmethod` | `cls` | 클래스 전체에 관련된 동작, 대체 생성자 |
| `@staticmethod` | 없음 | 클래스와 논리적으로만 묶인 유틸리티 |

```python
class Temperature:
    def __init__(self, celsius):
        self.celsius = celsius

    @classmethod
    def from_fahrenheit(cls, f):
        return cls((f - 32) * 5 / 9)      # 대체 생성자

    @staticmethod
    def is_freezing(celsius):
        return celsius <= 0

    def __str__(self):
        return f"{self.celsius:.1f}°C"

t = Temperature.from_fahrenheit(98.6)
print(t)                                    # 37.0°C
print(Temperature.is_freezing(-3))          # True
```

`from_fahrenheit`는 인스턴스 없이 호출할 수 있고, `cls`를 통해 하위 클래스에서도 올바른 클래스가 생성됩니다.

### `__slots__` (알아두면 좋은 최적화)

속성이 수백만 개인 객체를 만들 때는 `__slots__`로 메모리를 줄일 수 있습니다.

```python
class Point:
    __slots__ = ("x", "y")

    def __init__(self, x, y):
        self.x = x
        self.y = y

p = Point(1, 2)
# p.z = 3         # AttributeError: 'Point' object has no attribute 'z'
```

동적으로 속성을 추가할 수 없게 되지만, 메모리를 아끼고 속도가 조금 빨라집니다. 일반적인 코드에서는 필요할 때만 쓰세요.

---

## 9. `@dataclass`: 반복되는 클래스 코드 줄이기

값을 담는 클래스는 `__init__`, `__repr__`, `__eq__`를 반복해서 써야 합니다. `@dataclass`는 이걸 자동으로 만들어 줍니다(3.7+).

```python
from dataclasses import dataclass

@dataclass
class Point:
    x: int
    y: int

p = Point(3, 4)
print(p)                 # Point(x=3, y=4)
print(p.x, p.y)          # 3 4
print(p == Point(3, 4))  # True
```

타입 힌트를 함께 써야 합니다(12편에서 자세히). 필드 순서대로 `__init__`이 만들어집니다.

### 기본값과 `field`

```python
from dataclasses import dataclass, field

@dataclass
class Order:
    item: str
    quantity: int = 1
    tags: list = field(default_factory=list)   # 가변 기본값은 이렇게

order = Order("노트북")
order.tags.append("전자제품")
print(order)     # Order(item='노트북', quantity=1, tags=['전자제품'])
```

`tags: list = []`처럼 직접 쓰면 `ValueError: mutable default <class 'list'> for field tags is not allowed`가 납니다. `field(default_factory=list)`를 쓰세요.

### `frozen`, `order`

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Config:
    host: str
    port: int

c = Config("localhost", 8080)
# c.port = 9090      # FrozenInstanceError

@dataclass(order=True)
class Version:
    major: int
    minor: int

print(Version(1, 2) < Version(1, 10))     # True
```

`frozen=True`는 불변 객체를 만들고, `order=True`는 비교 연산자를 자동 생성합니다. 불변 객체는 해시 가능하므로 딕셔너리 키로도 쓸 수 있습니다.

### `@dataclass` vs 일반 클래스

| 상황 | 선택 |
|---|---|
| 값 묶음, DTO, 설정 | `@dataclass` |
| 복잡한 초기화·검증 | 일반 클래스 |
| 상속이 많은 도메인 모델 | 일반 클래스 또는 `dataclass` 조합 |
| 불변 값 객체 | `@dataclass(frozen=True)` |

---

## 10. 실전 예제: JSON 설정 관리 클래스

8편에서 함수로 만들었던 설정 읽기를 클래스로 묶어 보겠습니다.

```python
import json
from pathlib import Path

class Config:
    def __init__(self, path, defaults=None):
        self.path = Path(path)
        self.defaults = defaults or {}

    def load(self):
        try:
            with self.path.open(encoding="utf-8") as f:
                data = json.load(f)
        except FileNotFoundError:
            data = {}
        except json.JSONDecodeError as e:
            raise ValueError(f"설정 형식 오류: {self.path}") from e

        return {**self.defaults, **data}

    def save(self, data):
        self.path.parent.mkdir(parents=True, exist_ok=True)
        with self.path.open("w", encoding="utf-8") as f:
            json.dump(data, f, ensure_ascii=False, indent=2)

    def get(self, key, default=None):
        return self.load().get(key, default)

config = Config("settings.json", defaults={"theme": "light", "font_size": 14})
print(config.get("theme"))          # light

config.save({"theme": "dark"})
print(config.get("theme"))          # dark
print(config.get("font_size"))      # 14
```

함수 버전보다 "설정 파일"이라는 개념이 코드에 드러나고, `config.get()`처럼 자연스럽게 쓸 수 있습니다. 이게 객체지향의 실용적인 가치입니다.

---

## 11. 자주 하는 실수와 오류 해결

| 오류/증상 | 원인 | 해결 |
|---|---|---|
| `TypeError: method() takes 0 positional arguments but 1 was given` | 메서드에 `self` 누락 | 첫 인자에 `self` |
| `AttributeError: 'X' object has no attribute 'y'` | `__init__`에서 속성 초기화 누락, 오타 | `__init__` 확인 |
| `NameError: name 'self' is not defined` | `self`를 인자 없이 사용 | 메서드 첫 인자에 `self` |
| 모든 인스턴스가 같은 리스트를 공유 | 가변 클래스 속성 | `__init__`에서 생성 |
| `TypeError: __init__() should return None` | `__init__`에서 `return` | `return` 제거 |
| `TypeError: 'X' object is not iterable` | `__iter__` 미정의 | `__iter__` 구현 또는 리스트 반환 |
| `TypeError: 'X' object has no attribute '__len__'` | `len()`에 매직 메서드 없음 | `__len__` 구현 |
| `TypeError: '>' not supported between instances` | 비교 매직 메서드 없음 | `@dataclass(order=True)` 또는 `__lt__` |
| `ValueError: mutable default for field ... is not allowed` | dataclass 가변 기본값 | `field(default_factory=list)` |
| `FrozenInstanceError` | `frozen=True`인데 수정 | 새 객체 생성 |
| `AttributeError: 'X' object has no attribute '_X__y'` | 이름 맹글링 | 속성명 변경 또는 `_y` |
| `super().__init__()` 누락 | 부모 속성 미초기화 | 부모 초기화 호출 |

### `__init__` 철자 주의

```python
class Wrong:
    def __int__(self):        # ❌ __init__이 아님
        self.x = 1

# Wrong().x    # AttributeError
```

`__int__`, `__init_`, `_init_` 모두 조용히 무시됩니다. 오류 메시지가 나오지 않아 찾기 어려우니, 편집기의 자동 완성을 쓰세요.

### 상속에서 `super()`를 빠뜨리면

```python
class Parent:
    def __init__(self, name):
        self.name = name

class Child(Parent):
    def __init__(self, name, age):
        self.age = age          # ❌ super().__init__ 누락

# Child("인구", 46).name       # AttributeError
```

---

## 12. 스스로 점검하기

### 연습 1 — 사각형 클래스

가로·세로를 받아 넓이와 둘레를 계산하는 `Rectangle` 클래스를 만들고, `print()` 했을 때 `Rectangle(3x4)`처럼 보이게 하세요.

**정답**

```python
class Rectangle:
    def __init__(self, width, height):
        self.width = width
        self.height = height

    def area(self):
        return self.width * self.height

    def perimeter(self):
        return 2 * (self.width + self.height)

    def __str__(self):
        return f"Rectangle({self.width}x{self.height})"

r = Rectangle(3, 4)
print(r)              # Rectangle(3x4)
print(r.area())       # 12
print(r.perimeter())  # 14
```

### 연습 2 — 상속으로 확장

`Animal` 클래스를 만들고 `speak()`가 `"..."`를 반환하게 하세요. `Dog`와 `Cat`이 이를 상속해 각자의 소리를 반환하도록 오버라이딩하세요.

**정답**

```python
class Animal:
    def __init__(self, name):
        self.name = name

    def speak(self):
        return "..."

class Dog(Animal):
    def speak(self):
        return f"{self.name}: 멍멍!"

class Cat(Animal):
    def speak(self):
        return f"{self.name}: 야옹!"

for animal in [Dog("초코"), Cat("나비")]:
    print(animal.speak())
```

```text
초코: 멍멍!
나비: 야옹!
```

### 연습 3 — `@dataclass`로 정리

다음 딕셔너리 목록을 `@dataclass`로 표현하고, 나이순으로 정렬해 출력하세요.

```python
people = [
    {"name": "김", "age": 28},
    {"name": "이", "age": 35},
    {"name": "박", "age": 22},
]
```

**정답**

```python
from dataclasses import dataclass

@dataclass
class Person:
    name: str
    age: int

people = [Person("김", 28), Person("이", 35), Person("박", 22)]

for p in sorted(people, key=lambda p: p.age):
    print(p)
```

```text
Person(name='박', age=22)
Person(name='김', age=28)
Person(name='이', age=35)
```

### 연습 4 — 잔액 검증

`BankAccount`에 `deposit()`과 `withdraw()`를 만들고, `@property`로 `balance`를 읽기만 가능하게 하세요. 출금 시 잔액이 부족하면 `ValueError`를 발생시키세요.

**정답**

```python
class BankAccount:
    def __init__(self, balance=0):
        self._balance = balance

    @property
    def balance(self):
        return self._balance

    def deposit(self, amount):
        if amount <= 0:
            raise ValueError("입금액은 양수여야 합니다")
        self._balance += amount

    def withdraw(self, amount):
        if amount > self._balance:
            raise ValueError("잔액 부족")
        self._balance -= amount

account = BankAccount(1000)
account.deposit(500)
account.withdraw(1200)
print(account.balance)      # 300

try:
    account.withdraw(1000)
except ValueError as e:
    print(e)                # 잔액 부족
```

---

## 📝 마치며

9편의 핵심을 정리합니다.

- 클래스는 **데이터와 그 데이터를 다루는 함수를 묶는** 도구입니다. `__init__`에서 인스턴스 속성을 초기화합니다.
- `self`는 메서드를 호출한 인스턴스 자신입니다. 메서드 첫 인자로 반드시 받으세요.
- **가변 클래스 속성은 모든 인스턴스가 공유**합니다. 리스트·딕셔너리는 `__init__`에서 만드세요.
- 매직 메서드로 `print`, `==`, `len()`, `in`, `for` 같은 문법을 내 클래스에 맞게 정의할 수 있습니다.
- `__str__`은 사용자용, `__repr__`은 개발자용 문자열입니다.
- 상속은 "is-a"일 때만, 나머지는 **합성**이 안전합니다. `super().__init__()`을 빠뜨리지 마세요.
- `@property`로 검증 로직을 속성 접근 뒤에 숨길 수 있습니다. 파이썬에는 진짜 `private`가 없고 관례와 이름 맹글링만 있습니다.
- `@classmethod`는 대체 생성자, `@staticmethod`는 클래스에 묶인 유틸리티입니다.
- 값 묶음 클래스는 `@dataclass`로 `__init__`/`__repr__`/`__eq__`를 자동화하세요. 가변 기본값은 `field(default_factory=list)`.

다음 10편에서는 **이터레이터와 제너레이터**를 다룹니다. `for` 문이 내부적으로 `__iter__`와 `__next__`를 어떻게 쓰는지, `yield`로 메모리를 아끼는 방법, 제너레이터 표현식과 컴프리헨션의 차이까지 정리합니다. 9편에서 만든 클래스를 `for`로 순회할 수 있게 만드는 방법도 함께 다룹니다.

> 🐍 **파이썬 문법 기초부터 고급까지 (전 12편)**
> [← 8편 파일 입출력과 예외 처리](/python/python-grammar-08-files-exceptions/) · **9편 · 객체지향** · [시리즈 전체 보기](/categories/#python) · [10편 이터레이터와 제너레이터 →](/python/python-grammar-10-iterators-generators/)

오늘도 즐거운 코딩 하세요! 😊
