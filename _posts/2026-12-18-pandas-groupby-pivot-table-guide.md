---
layout: single
title: "pandas groupby와 pivot_table"
excerpt: "pandas groupby agg, pivot_table로 합계·비중을 구하고 NaN 그룹·멀티인덱스 컬럼 대처법과 차이를 정리했습니다."
classes: wide
toc: true
date: 2026-12-18 09:09:57 +0900
categories: [Python]
tags: [파이썬, 데이터 분석, 트러블슈팅]
---

> **한눈에 보기**
> 1. 그룹별 합계는 `df.groupby("부서")["금액"].sum()`, 여러 통계를 한 번에 낼 때는 `df.groupby("부서").agg(총매출=("금액", "sum"), 건수=("금액", "count"))`를 씁니다.
> 2. 결과를 인덱스가 아닌 일반 열로 받으려면 `groupby(..., as_index=False)` 또는 결과에 `.reset_index()`를 붙입니다.
> 3. 원본 행 수를 유지한 채 그룹 평균·합계·비중을 새 열로 붙일 때는 `df.groupby("부서")["금액"].transform("mean")`을 씁니다.
> 4. 교차표는 `df.pivot_table(index="부서", columns="월", values="금액", aggfunc="sum", fill_value=0, margins=True)`로 만듭니다. 그룹 키에 NaN이 있으면 기본값에서는 그 그룹이 빠지므로 `dropna=False` 여부를 꼭 확인합니다.

```text
그룹 집계 도구 선택 기준

  그룹당 한 줄 요약          →  groupby().sum() / agg()
  원본 행마다 값 붙이기      →  groupby().transform()
  가로×세로 교차표           →  pivot_table() / groupby().unstack()
```

안녕하세요! 오늘은 pandas로 보고서용 집계표를 만들 때 가장 자주 쓰는 **`groupby()` 집계와 `pivot_table()`(피벗 테이블)**을 정리해 보겠습니다.

엑셀 피벗 테이블과 똑같은 일을 파이썬에서는 `groupby()`와 `pivot_table()`로 합니다. 그런데 막상 코드를 짜 보면 결과가 시리즈(Series)로 나와서 표에 못 붙이겠다거나, 그룹별 합계를 다 더했는데 원본 합계와 40,000원이 안 맞는다거나, 분명히 있을 것 같은 컬럼 이름에서 `KeyError`가 나는 일이 생깁니다.

빈칸을 지우거나 채우는 방법은 앞선 [pandas 결측치 확인·삭제·채우기](/python/pandas-missing-values-dropna-fillna/) 글에서 다뤘으니, 이번 글은 **그룹별 합계·평균·비중 계산, 교차표 만들기, 그리고 실무에서 자주 밟는 함정 다섯 가지**에 집중하겠습니다. 중간중간 나오는 출력 결과는 모두 실제로 실행한 화면을 그대로 옮겼습니다.

## 이 글의 실습 환경

- 파이썬 3.12.16, **pandas 3.1.2**, NumPy 2.5.5 (리눅스)
- 설치: `pip install pandas`

pandas 3.0(2026-01-21)에서 이 글과 관련된 기본값이 하나 바뀌었습니다. `groupby()`와 `pivot_table()`의 `observed` 옵션 기본값이 `True`가 되었습니다(범주형 그룹 전용 옵션이라 일반 문자열 열에는 영향이 없습니다). 9장 3번에서 실제 동작을 확인합니다. 문자열 열의 dtype이 `str`로 표시되는 것도 pandas 3.x의 정상 동작입니다(2.x라면 `object`로 보일 수 있습니다).

## 1장. 예제 데이터: 11건 매출 표 만들기

11월과 12월의 매출 주문 11건을 하나의 표로 만듭니다. 부서는 개발·영업·인사 세 곳이고, **부서가 비어 있는 주문 1건(index 10)을 일부러 섞어 두었습니다.** 이 한 줄이 이 글의 여러 장에서 함정의 주인공이 됩니다.

```python
import pandas as pd

sales = pd.DataFrame({
    "주문일": ["2026-11-03", "2026-11-03", "2026-11-12", "2026-11-25",
             "2026-12-02", "2026-12-05", "2026-12-11", "2026-12-15",
             "2026-12-16", "2026-12-16", "2026-11-28"],
    "부서": ["개발", "영업", "개발", "영업", "영업", "개발",
           "영업", "개발", "영업", "인사", None],
    "금액": [120000, 80000, 60000, 55000, 90000, 150000,
           70000, 95000, 60000, 50000, 40000],
    "수량": [2, 1, 1, 2, 3, 2, 1, 1, 2, 1, 1],
})
sales["주문일"] = pd.to_datetime(sales["주문일"])
sales["월"] = sales["주문일"].dt.month
print(sales)
```

```text
          주문일   부서      금액  수량   월
0  2026-11-03   개발  120000   2  11
1  2026-11-03   영업   80000   1  11
2  2026-11-12   개발   60000   1  11
3  2026-11-25   영업   55000   2  11
4  2026-12-02   영업   90000   3  12
5  2026-12-05   개발  150000   2  12
6  2026-12-11   영업   70000   1  12
7  2026-12-15   개발   95000   1  12
8  2026-12-16   영업   60000   2  12
9  2026-12-16   인사   50000   1  12
10 2026-11-28  NaN   40000   1  11
```

컬럼은 `주문일`, `부서`, `금액`, `수량`, 그리고 `주문일`에서 뽑은 `월`입니다. 자료형을 확인해 둡니다.

```python
print(sales.dtypes)
```

```text
주문일    datetime64[us]
부서                str
금액              int64
수량              int64
월               int32
dtype: object
```

`부서`는 pandas 3의 문자열 dtype인 `str`, `월`은 `int32`입니다. 표의 전체 매출 합계는 870,000원입니다. 이 숫자를 기억해 두세요. 나중에 그룹별 합계와 비교할 기준값입니다.

## 2장. groupby() 기본: 그룹 키는 인덱스로, NaN 그룹은 기본 제외

`groupby("부서")["금액"].sum()`은 부서별로 행을 나눈 뒤 금액을 더합니다. 결과는 **부서를 인덱스로 가진 Series**로 돌아옵니다.

```python
by_dept = sales.groupby("부서")["금액"].sum()
print(by_dept)
print("그룹 합계:", by_dept.sum())
print("원본 합계:", sales["금액"].sum())
```

```text
부서
개발    425000
영업    355000
인사     50000
Name: 금액, dtype: int64
그룹 합계: 830000
원본 합계: 870000
```

개발 425,000원, 영업 355,000원, 인사 50,000원입니다. 그런데 세 값을 다 더하면 830,000원이고, 1장의 전체 합계 870,000원과 **40,000원이 다릅니다.** 차이의 정체는 부서가 NaN인 index 10의 주문(40,000원)입니다. `groupby()`의 `dropna` 기본값이 `True`라서 그룹 키가 NaN인 행은 집계에서 아예 빠집니다. `dropna=False`를 주면 NaN도 하나의 그룹으로 남습니다.

```python
print(sales.groupby("부서", dropna=False)["금액"].sum())
print(sales.groupby("부서").size())
print(sales.groupby("부서", dropna=False).size())
```

```text
부서
개발     425000
영업     355000
인사      50000
NaN     40000
Name: 금액, dtype: int64
부서
개발    4
영업    5
인사    1
dtype: int64
부서
개발     4
영업     5
인사     1
NaN    1
dtype: int64
```

`dropna=False`로 만든 결과에는 `NaN 40000` 그룹이 생겨 합계가 870,000원으로 원본과 맞습니다. `size()`는 각 그룹의 행 수를 세는데, 기본값에서는 `NaN` 그룹의 1건이 빠지고 `dropna=False`에서는 1건으로 잡히는 것을 볼 수 있습니다. (`size()`는 행 수, `count()`는 값이 있는 행 수입니다.)

`groupby()`의 주요 옵션 기본값을 정리하면 다음과 같습니다.

| 옵션 | 기본값 | 의미 |
|---|---|---|
| `as_index` | `True` | 그룹 키를 결과의 인덱스로 사용 |
| `sort` | `True` | 그룹 키를 정렬(False면 데이터에 나온 순서 유지) |
| `dropna` | `True` | 그룹 키가 NaN인 그룹 제외 |
| `observed` | `True` (3.0부터) | 범주형(Categorical) 그룹은 실제로 관측된 범주만 표시 |

### as_index=False와 reset_index()는 무엇이 다를까

그룹 키를 인덱스가 아니라 일반 열로 받고 싶을 때 두 가지 방법을 씁니다. `groupby(..., as_index=False)`로 처음부터 열로 받거나, 기본 결과에 `.reset_index()`를 붙이는 방법입니다. 결과 표는 같습니다.

```python
a = sales.groupby("부서", as_index=False)["금액"].sum()
b = sales.groupby("부서")["금액"].sum().reset_index()
print(a)
print("두 결과 동일:", a.equals(b))
```

```text
   부서      금액
0  개발  425000
1  영업  355000
2  인사   50000
두 결과 동일: True
```

두 결과는 `equals()`로 비교해도 `True`로 동일합니다. 그룹 키가 두 개(`부서`, `월`)일 때도 마찬가지입니다.

```python
by_month = sales.groupby(["부서", "월"], as_index=False)["금액"].sum()
print(by_month)
print("reset_index 결과와 동일:",
      by_month.equals(sales.groupby(["부서", "월"])["금액"].sum().reset_index()))
```

```text
   부서   월      금액
0  개발  11  180000
1  개발  12  245000
2  영업  11  135000
3  영업  12  220000
4  인사  12   50000
reset_index 결과와 동일: True
```

그렇다면 어느 쪽을 써야 할까요? 결과물은 같지만 쓰임새가 다릅니다.

| 상황 | 추천하는 방법 |
|---|---|
| 집계 결과를 바로 CSV·엑셀 표로 저장하거나 다른 표와 합칠 때 | `as_index=False`로 한 번에 열로 받기 |
| 인덱스로 그룹을 골라내기(`.loc["개발"]`), `unstack()`으로 펼치기, 인덱스 기준 정렬·필터 | 기본(`as_index=True`)으로 결과를 받고 필요할 때 `.reset_index()` |
| 원본 행 수를 유지하는 변환(`transform`) | 어느 쪽이든 결과는 원본 인덱스 그대로 (아래 참고) |

주의할 점이 두 가지 있습니다.

첫째, `as_index=False`를 쓴다고 NaN 그룹이 자동으로 살아나는 것은 아닙니다. `dropna=False`를 함께 줘야 합니다.

```python
print(sales.groupby("부서", as_index=False, dropna=False)["금액"].sum())
```

```text
    부서      금액
0   개발  425000
1   영업  355000
2   인사   50000
3  NaN   40000
```

둘째, `as_index`는 `transform()`에는 영향을 주지 않습니다. pandas 공식 문서에도 변환(transformation)은 그룹 키를 결과에 포함하지 않으므로 `as_index`와 `sort`가 효과가 없다고 적혀 있습니다. 아래처럼 `as_index=False`를 줘도 결과는 원본 인덱스(0, 1, 2, …)를 그대로 가진 Series입니다.

```python
print(sales.groupby("부서", as_index=False)["금액"].transform("mean").head())
```

```text
0    106250.0
1     71000.0
2    106250.0
3     71000.0
4     71000.0
Name: 금액, dtype: float64
```

## 3장. agg() 명명된 집계: 열 이름을 직접 정하기

`sum()` 하나만 쓰면 통계가 하나뿐입니다. 부서별로 총매출, 평균금액, 주문건수, 총수량을 한 번에 내고 싶을 때는 `agg()`에 **`새열이름=("대상열", "함수")`** 형태의 명명된 집계(named aggregation)를 넘깁니다. 결과 컬럼 이름을 내가 정할 수 있어서 이후 코드가 깔끔해집니다.

```python
by_dept_stats = sales.groupby("부서").agg(
    총매출=("금액", "sum"),
    평균금액=("금액", "mean"),
    주문건수=("금액", "count"),
    총수량=("수량", "sum"),
)
print(by_dept_stats)
print(by_dept_stats.columns.tolist())
```

```text
       총매출      평균금액  주문건수  총수량
부서                             
개발  425000  106250.0     4    6
영업  355000   71000.0     5    9
인사   50000   50000.0     1    1
['총매출', '평균금액', '주문건수', '총수량']
```

`columns.tolist()` 결과가 `['총매출', '평균금액', '주문건수', '총수량']`처럼 1단으로 평탄합니다. dict와 리스트를 쓰는 방식(4장)과 달리 컬럼이 2단으로 겹치지 않습니다. 평균금액은 개발 425,000 ÷ 4 = 106,250원, 영업 355,000 ÷ 5 = 71,000원처럼 그룹 합계를 행 수로 나눈 값입니다(인사는 1건이라 50,000원).

그룹 키가 두 개일 때도 `as_index=False`와 함께 쓰면 깔끔한 표가 나옵니다.

```python
print(sales.groupby(["부서", "월"], as_index=False).agg(
    총매출=("금액", "sum"),
    주문건수=("금액", "count"),
))
```

```text
   부서   월     총매출  주문건수
0  개발  11  180000     2
1  개발  12  245000     2
2  영업  11  135000     2
3  영업  12  220000     3
4  인사  12   50000     1
```

`agg()`에 문자열로 쓸 수 있는 대표 함수는 다음과 같습니다.

| 함수 | 의미 |
|---|---|
| `sum` | 합계 |
| `mean` | 평균 |
| `count` | 결측치를 제외한 값의 개수 |
| `min`, `max` | 최솟값, 최댓값 |
| `median` | 중앙값 |
| `std` | 표준편차(기본 표본표준편차) |
| `nunique` | 고유값 개수 |
| `first`, `last` | 그룹의 첫 값, 마지막 값 |

한 열에 함수를 하나씩만 쓸 때는 `agg(총매출=("금액", "sum"), 총수량=("수량", "sum"))`처럼 named aggregation이 가장 읽기 좋습니다.

## 4장. 다중 열·다중 함수 집계와 멀티인덱스 컬럼 평탄화

`agg()`에 `{"열": ["함수1", "함수2"]}` 형태의 dict를 넘기면 여러 열에 여러 함수를 한 번에 적용할 수 있습니다. 다만 이때 결과 컬럼은 **2단 멀티인덱스(MultiIndex)** 가 됩니다.

```python
multi = sales.groupby("부서").agg({"금액": ["sum", "mean"], "수량": ["sum", "max"]})
print(multi)
print(multi.columns.tolist())
```

```text
        금액            수량    
       sum      mean sum max
부서                          
개발  425000  106250.0   6   2
영업  355000   71000.0   9   3
인사   50000   50000.0   1   1
[('금액', 'sum'), ('금액', 'mean'), ('수량', 'sum'), ('수량', 'max')]
```

출력 위쪽의 두 줄(금액/수량, sum/mean/sum/max)이 컬럼의 두 단입니다. `columns.tolist()`가 `[('금액', 'sum'), ('금액', 'mean'), ...]`처럼 튜플로 나오는 것이 증거입니다. 이 상태에서 값을 꺼낼 때는 첫 번째 단(대상 열)으로 DataFrame을 꺼내거나, 튜플 전체로 Series를 꺼냅니다.

```python
print(multi["금액"])
print(multi[("금액", "sum")])
```

```text
       sum      mean
부서                  
개발  425000  106250.0
영업  355000   71000.0
인사   50000   50000.0
부서
개발    425000
영업    355000
인사     50000
Name: (금액, sum), dtype: int64
```

`multi["금액"]`은 sum·mean 두 컬럼을 가진 DataFrame이고, `multi[("금액", "sum")]`은 이름이 `(금액, sum)`인 Series입니다. 이 2단 컬럼은 보기에도 복잡하고 CSV로 저장하면 헤더가 두 줄로 나뉘어 불편합니다. 그래서 실무에서는 집계 직후 **컬럼을 1단으로 평탄화**해 둡니다.

```python
flat = multi.copy()
flat.columns = [f"{col}_{func}" for col, func in flat.columns]
print(flat)
print(flat.reset_index())
```

```text
    금액_sum   금액_mean  수량_sum  수량_max
부서                                  
개발  425000  106250.0       6       2
영업  355000   71000.0       9       3
인사   50000   50000.0       1       1
   부서  금액_sum   금액_mean  수량_sum  수량_max
0  개발  425000  106250.0       6       2
1  영업  355000   71000.0       9       3
2  인사   50000   50000.0       1       1
```

`[f"{col}_{func}" for col, func in flat.columns]`로 컬럼 튜플을 `금액_sum`, `금액_mean` 같은 문자열로 바꿨습니다. 이제 `flat.reset_index()`로 부서까지 일반 열로 만들면 바로 보고서 표나 CSV로 내보낼 수 있는 모양이 됩니다.

한 가지 더 주의할 점이 있습니다. 어떤 열에는 함수 리스트를 주고 다른 열에는 함수 하나만 줘도, **리스트가 하나라도 섞이면 전체 컬럼이 2단으로 바뀝니다.**

```python
mixed = sales.groupby("부서").agg({"금액": ["sum", "mean"], "수량": "sum"})
print(mixed.columns.tolist())
mixed.columns = [f"{col}_{func}" for col, func in mixed.columns]
print(mixed)
```

```text
[('금액', 'sum'), ('금액', 'mean'), ('수량', 'sum')]
    금액_sum   금액_mean  수량_sum
부서                          
개발  425000  106250.0       6
영업  355000   71000.0       9
인사   50000   50000.0       1
```

`수량`은 `"sum"` 하나만 줬는데도 컬럼이 `('수량', 'sum')` 튜플로 바뀌었습니다. 이 경우에도 같은 평탄화 코드가 그대로 동작합니다. 반대로 함수를 하나씩만 쓸 거라면 3장처럼 named aggregation을 쓰는 편이 처음부터 평탄한 컬럼을 얻는 길입니다.

평탄화를 빠뜨리면 어떤 오류가 나는지는 9장 1번에서 실제로 확인합니다.

## 5장. transform(): 원본 행 수를 유지한 채 그룹 통계 붙이기

`sum()`이나 `agg()`는 그룹당 한 줄을 돌려줍니다. 그런데 보고서에는 **주문 한 줄마다 "이 주문이 속한 부서의 평균 금액"이나 "부서 매출에서 이 주문이 차지하는 비중"** 을 붙이고 싶을 때가 많습니다. 이때 쓰는 것이 `groupby().transform()`입니다.

먼저 transform을 쓰지 않고 그룹 평균을 원본 표에 붙이면 어떻게 되는지 보겠습니다. `groupby("부서")["금액"].mean()`은 부서를 인덱스로 가진 **3행짜리 Series**입니다.

```python
means = sales.groupby("부서")["금액"].mean()
print(means)
print("행 수:", len(means))

wrong = sales.copy()
wrong["부서평균"] = wrong.groupby("부서")["금액"].mean()
print(wrong[["부서", "금액", "부서평균"]].head(4))
print("NaN 개수:", wrong["부서평균"].isna().sum())
```

```text
부서
개발    106250.0
영업     71000.0
인사     50000.0
Name: 금액, dtype: float64
행 수: 3
   부서      금액  부서평균
0  개발  120000   NaN
1  영업   80000   NaN
2  개발   60000   NaN
3  영업   55000   NaN
NaN 개수: 11
```

3행짜리 Series를 11행짜리 `sales`에 직접 대입하면, pandas는 **인덱스 이름을 기준으로 정렬(aligned)** 해서 붙입니다. `sales`의 인덱스는 0~10이고 Series의 인덱스는 개발·영업·인사라서 겹치는 라벨이 하나도 없습니다. 그 결과 오류도 없이 **11개 값이 전부 NaN**이 됩니다. 조용히 틀리는 전형적인 패턴입니다.

`transform("mean")`은 각 행에 그 행이 속한 그룹의 평균을 채워 **원본과 같은 11행**으로 돌려줍니다.

```python
ok = sales.copy()
ok["부서평균"] = ok.groupby("부서")["금액"].transform("mean")
ok["부서합계"] = ok.groupby("부서")["금액"].transform("sum")
ok["부서내비중"] = (ok["금액"] / ok["부서합계"]).round(3)
print(ok[["부서", "금액", "부서평균", "부서합계", "부서내비중"]])
print("행 수:", len(ok))
```

```text
     부서      금액      부서평균      부서합계  부서내비중
0    개발  120000  106250.0  425000.0  0.282
1    영업   80000   71000.0  355000.0  0.225
2    개발   60000  106250.0  425000.0  0.141
3    영업   55000   71000.0  355000.0  0.155
4    영업   90000   71000.0  355000.0  0.254
5    개발  150000  106250.0  425000.0  0.353
6    영업   70000   71000.0  355000.0  0.197
7    개발   95000  106250.0  425000.0  0.224
8    영업   60000   71000.0  355000.0  0.169
9    인사   50000   50000.0   50000.0  1.000
10  NaN   40000       NaN       NaN    NaN
행 수: 11
```

이제 각 주문 옆에 부서 평균(`부서평균`), 부서 합계(`부서합계`), 부서 내 비중(`부서내비중`)이 붙었습니다. 예를 들어 첫 행은 개발 120,000 ÷ 개발 합계 425,000 = 0.282(28.2%)입니다. `transform("sum")`으로 구한 부서 합계로 나눈 비중은 같은 부서 안에서 더하면 1(100%)이 됩니다.

그런데 10번 행(부서 NaN)은 `부서평균`, `부서합계`, `부서내비중`이 모두 NaN입니다. 기본값 `dropna=True`로는 NaN 그룹이 빠지기 때문에 그 행에 붙일 그룹 통계가 없기 때문입니다. `dropna=False`를 주면 NaN 부서도 하나의 그룹으로 계산됩니다.

```python
ok2 = sales.copy()
g = ok2.groupby("부서", dropna=False)["금액"]
ok2["부서평균"] = g.transform("mean")
ok2["부서합계"] = g.transform("sum")
ok2["부서내비중"] = (ok2["금액"] / ok2["부서합계"]).round(3)
print(ok2[["부서", "금액", "부서평균", "부서합계", "부서내비중"]].tail(3))
print("비중 합계:", (ok2["금액"] / ok2["부서합계"]).sum())
print("transform 합계의 합:", ok2["부서합계"].sum())
```

```text
     부서     금액     부서평균    부서합계  부서내비중
8    영업  60000  71000.0  355000  0.169
9    인사  50000  50000.0   50000  1.000
10  NaN  40000  40000.0   40000  1.000
비중 합계: 4.0
transform 합계의 합: 3565000
```

10번 행의 부서평균·부서합계는 40,000원, 비중은 1.000으로 채워졌습니다. 비중 합계가 4.0인 것은 그룹이 개발·영업·인사·NaN 그룹까지 4개라서 그렇습니다(각 그룹 비중의 합이 1씩, 총 4).

여기서 또 하나 기억할 점! `transform("sum")` 결과에 `.sum()`을 하면 전체 매출이 아니라 **그룹 합계를 행 수만큼 반복해서 더한 값**이 나옵니다. 위 출력처럼 3,565,000원이 나와 원본 합계 870,000원과 전혀 다릅니다. 전체 합계는 `groupby().sum().sum()` 또는 `df["금액"].sum()`으로 구해야 합니다. `transform` 결과는 "행마다 비교용"으로만 쓰고, 합계를 다시 집계할 때는 쓰지 마세요.

`agg`와 `transform`의 차이를 표로 정리하면 다음과 같습니다.

| 구분 | `groupby().agg()` / `.sum()` | `groupby().transform()` |
|---|---|---|
| 결과 행 수 | 그룹당 1행 | 원본과 같은 행 수 |
| 인덱스 | 그룹 키(또는 `as_index=False`면 0부터) | 원본 인덱스 그대로 |
| `as_index` | 영향 있음 | 영향 없음 |
| 주 용도 | 보고서 요약표 | 그룹 평균·합계·비중을 원본 행에 붙이기 |

## 6장. dropna=False: NaN 그룹 누락으로 합계가 안 맞는 문제

2장에서 본 830,000원과 870,000원의 차이는 실무에서 정말 자주 놓치는 함정입니다. 데이터의 그룹 키 열에 빈칸이 하나라도 있으면 그 행들은 기본 집계에서 조용히 빠지고, 오류 메시지도 나지 않습니다. 합계가 안 맞는 원인을 찾을 때는 먼저 이 검산을 해 보세요.

```python
grouped = sales.groupby("부서", dropna=False)["금액"].sum()
print("그룹 합계 == 원본 합계:", grouped.sum() == sales["금액"].sum())
print(sales.groupby("부서", dropna=False).agg(총매출=("금액", "sum"), 건수=("금액", "count")))
print(sales.assign(부서=sales["부서"].fillna("미지정")).groupby("부서")["금액"].sum())
```

```text
그룹 합계 == 원본 합계: True
        총매출  건수
부서             
개발   425000   4
영업   355000   5
인사    50000   1
NaN   40000   1
부서
개발     425000
미지정     40000
영업     355000
인사      50000
Name: 금액, dtype: int64
```

`dropna=False`를 주면 부서가 NaN인 행(40,000원, 1건)도 하나의 그룹으로 잡혀 그룹 합계가 원본 합계와 같아집니다. 보고서에 NaN이라는 이름으로 보여 주기 싫다면, 그룹화 전에 `fillna("미지정")`처럼 이름을 붙이는 방법도 깔끔합니다. `sales.assign(부서=sales["부서"].fillna("미지정")).groupby("부서")["금액"].sum()`의 결과에는 `미지정 40000` 그룹이 정상적으로 들어갑니다.

정리하면 이렇게 씁니다.

1. 집계 후 `그룹합계.sum() == 원본["금액"].sum()`으로 **합계 검산**을 먼저 해 본다.
2. NaN 그룹을 버리면 안 되는 데이터라면 `dropna=False`를 준다.
3. 보고서 표에는 NaN 라벨 대신 `fillna("미지정")`처럼 이름을 붙여 그룹화한다.
4. `transform()`에도 같은 옵션을 줄 수 있다(5장 참고).

참고로 `pivot_table()`도 `dropna` 기본값이 `True`라서 NaN 그룹이 빠집니다. 7장에서 `dropna=False`를 줬을 때 합계가 어떻게 달라지는지 확인합니다.

## 7장. pivot_table(): 엑셀 피벗 테이블을 코드로 만들기

이제 부서를 행, 월을 열로 놓고 금액 합계를 교차표로 만드는 `pivot_table()`을 보겠습니다. 기본 문법은 `pivot_table(index=행기준, columns=열기준, values=집계할 열, aggfunc=집계함수)`입니다.

**가장 먼저 주의할 점은 `aggfunc`의 기본값이 `"sum"`이 아니라 `"mean"`(평균)** 이라는 것입니다. 아래처럼 `aggfunc`를 생략하면 합계가 아니라 부서·월별 평균이 나옵니다.

```python
print(sales.pivot_table(index="부서", columns="월", values="금액"))
```

```text
월        11             12
부서                        
개발  90000.0  122500.000000
영업  67500.0   73333.333333
인사      NaN   50000.000000
```

개발 12월 평균 122,500원은 (150,000 + 95,000) ÷ 2, 영업 12월 평균 73,333.33원은 (90,000 + 70,000 + 60,000) ÷ 3입니다. 합계를 원하면 반드시 `aggfunc="sum"`을 적어야 합니다.

이제 자주 쓰는 옵션 `fill_value=0`과 `margins=True`를 함께 써 보겠습니다. `fill_value=0`은 비어 있는 조합(인사 11월)을 0으로 채우고, `margins=True`는 행·열 합계를 추가합니다. 합계 라벨 이름은 `margins_name`으로 지정할 수 있습니다(기본값 `"All"`).

```python
pt0 = sales.pivot_table(
    index="부서", columns="월", values="금액",
    aggfunc="sum", fill_value=0,
)
ptm = sales.pivot_table(
    index="부서", columns="월", values="금액",
    aggfunc="sum", fill_value=0, margins=True, margins_name="합계",
)
print(ptm)
```

```text
월       11      12      합계
부서                        
개발  180000  245000  425000
영업  135000  220000  355000
인사       0   50000   50000
합계  315000  515000  830000
```

인사 11월이 0으로 채워졌고, 오른쪽 `합계` 열과 아래쪽 `합계` 행이 추가되었습니다. 이때 전체 합계 830,000원은 7장 앞에서 말한 대로 **부서가 NaN인 40,000원이 빠진 값**입니다. `pivot_table()`에 `dropna=False`를 주면 NaN 부서 그룹도 포함됩니다.

```python
pt_nan = sales.pivot_table(
    index="부서", columns="월", values="금액",
    aggfunc="sum", fill_value=0, margins=True, dropna=False,
)
print(pt_nan)
```

```text
월        11      12     All
부서                         
개발   180000  245000  425000
영업   135000  220000  355000
인사        0   50000   50000
NaN   40000       0   40000
All  355000  515000  870000
```

이번에는 NaN 행(40,000원)이 들어가고 전체 합계가 870,000원으로 원본과 맞습니다. 이 호출에서는 `margins_name`을 지정하지 않아 기본값 `All`이 행·열 라벨로 쓰였습니다.

`values`에 여러 열을 리스트로 넘기면 컬럼이 2단으로 늘어납니다.

```python
pt_multi = sales.pivot_table(
    index="부서", columns="월", values=["금액", "수량"],
    aggfunc="sum", fill_value=0,
)
print(pt_multi)
print(pt_multi.columns.tolist())
```

```text
        금액         수량   
월       11      12 11 12
부서                      
개발  180000  245000  3  3
영업  135000  220000  3  6
인사       0   50000  0  1
[('금액', 11), ('금액', 12), ('수량', 11), ('수량', 12)]
```

컬럼이 `('금액', 11)`, `('금액', 12)`, `('수량', 11)`, `('수량', 12)` 구조가 됩니다. 셀 값은 금액 11월/12월과 수량 11월/12월이 각각 맞게 들어갔습니다(수량 합계는 개발이 두 달 모두 3개, 영업이 11월 3개·12월 6개, 인사가 11월 0개·12월 1개).

`pivot_table()` 옵션을 한눈에 정리하면 다음과 같습니다.

| 옵션 | 기본값 | 의미 |
|---|---|---|
| `index` | 없음 | 행에 놓을 그룹 키(리스트 가능) |
| `columns` | 없음 | 열에 놓을 그룹 키 |
| `values` | 없음 | 집계할 값 열(여러 개 가능) |
| `aggfunc` | `"mean"` | 집계 함수. 합계는 `"sum"`을 꼭 명시 |
| `fill_value` | `None` | 비어 있는 셀을 채울 값(예: 0) |
| `margins` | `False` | 행·열 합계 추가 |
| `margins_name` | `"All"` | 합계 행·열의 이름 |
| `dropna` | `True` | 인덱스·컬럼 키의 NA 그룹 제외, margins 전 NA 포함 행 제외 |
| `observed` | `True` (3.0부터) | 범주형 그룹은 관측된 범주만 표시 |

`margins=True`는 `aggfunc`를 그대로 사용해 합계를 냅니다. `aggfunc="sum"`일 때는 합계가 맞지만, `aggfunc="mean"`인 채로 `margins=True`를 주면 합계가 아니라 평균의 평균 같은 값이 나와 의미가 달라지니 주의하세요.

## 8장. pivot_table vs groupby + unstack(): 무엇이 다를까

`pivot_table()`과 같은 모양의 표는 `groupby(["부서", "월"])["금액"].sum().unstack(fill_value=0)`으로도 만들 수 있습니다. `unstack()`은 인덱스의 안쪽 단계(월)를 컬럼으로 펼칩니다.

```python
unstacked = sales.groupby(["부서", "월"])["금액"].sum().unstack(fill_value=0)
print(unstacked)
print("pivot_table과 동일:", unstacked.equals(pt0))
```

```text
월       11      12
부서                
개발  180000  245000
영업  135000  220000
인사       0   50000
pivot_table과 동일: True
```

출력 표가 7장의 `pt0`(`pivot_table` with `aggfunc="sum", fill_value=0`)과 `equals()` 비교에서 `True`로 완전히 같습니다. 컬럼 이름은 `월`, 인덱스 이름은 `부서`로 유지됩니다.

`margins`도 직접 계산하면 같게 만들 수 있습니다. 행 방향 합계(`sum(axis=1)`)를 `합계` 열에, 열 방향 합계(`sum(axis=0)`)를 `합계` 행에 넣습니다.

```python
un_tot = unstacked.copy()
un_tot["합계"] = un_tot.sum(axis=1)
un_tot.loc["합계"] = un_tot.sum(axis=0)
print(un_tot)
print("pivot_table과 동일:", un_tot.equals(ptm))
```

```text
월       11      12      합계
부서                        
개발  180000  245000  425000
영업  135000  220000  355000
인사       0   50000   50000
합계  315000  515000  830000
pivot_table과 동일: True
```

두 결과는 `pivot_table(..., margins=True, margins_name="합계")`와 `True`로 같습니다. 반대로 피벗 표를 긴 표(long format)로 되돌리려면 `.stack()`을 씁니다.

```python
print(pt0.stack())
```

```text
부서  월 
개발  11    180000
    12    245000
영업  11    135000
    12    220000
인사  11         0
    12     50000
dtype: int64
```

두 방법의 차이를 정리하면 다음과 같습니다.

| 항목 | `pivot_table()` | `groupby().unstack()` |
|---|---|---|
| 목적 | 교차표를 한 번에 만들기 | 그룹 집계를 가로로 펼치기 |
| 기본 집계 | `aggfunc="mean"` (합계는 명시) | 직접 `.sum()`·`.agg()` 지정 |
| 빈 조합 채우기 | `fill_value=0` | `unstack(fill_value=0)` |
| 합계 행·열 | `margins=True`로 자동 | 직접 합계 행·열 계산 |
| 여러 함수 | `aggfunc=["sum","mean"]` → 2단 컬럼 | `.agg(["sum","mean"]).unstack()` → 2단 컬럼 |
| NaN 그룹 | `dropna=False`로 포함 | `groupby(..., dropna=False)` |
| 필터·named agg 등 체이닝 | 제한적 | 자유로움 |

교차표 하나만 필요하면 `pivot_table()`이 짧고 편합니다. 그룹화 전에 필터링하거나 named aggregation을 섞어야 한다면 `groupby()`로 집계한 뒤 `.unstack()`하는 쪽이 유연합니다. 결과 숫자는 같으니 편한 쪽을 고르면 됩니다.

## 9장. 자주 겪는 오류·함정 5종

### 1. 멀티인덱스 컬럼에서 KeyError

4장에서 본 2단 컬럼은 그냥 평평한 컬럼처럼 접근하면 `KeyError`가 납니다. 실제로 시도하면 다음과 같은 메시지가 나옵니다.

```python
for key in ["sum", "금액_sum"]:
    try:
        multi[key]
    except KeyError as e:
        print(f"multi[{key}] -> KeyError: {e}")
try:
    flat["금액"]
except KeyError as e:
    print(f"flat['금액'] -> KeyError: {e}")
```

```text
multi[sum] -> KeyError: 'sum'
multi[금액_sum] -> KeyError: '금액_sum'
flat['금액'] -> KeyError: '금액'
```

`multi`는 컬럼이 `(대상 열, 함수)` 튜플이라 `multi["sum"]`도 `multi["금액_sum"]`도 존재하지 않습니다. 평탄화한 `flat`에서는 반대로 `flat["금액"]`이 없습니다. `pivot_table`에 `aggfunc=["sum", "mean"]`을 준 경우도 같습니다. 이때는 **함수가 컬럼의 첫 번째 단**이 됩니다.

```python
pt_agg = sales.pivot_table(
    index="부서", columns="월", values="금액",
    aggfunc=["sum", "mean"], fill_value=0,
)
print(pt_agg.columns.tolist())
print(pt_agg["sum"])
try:
    pt_agg["금액"]
except KeyError as e:
    print(f"pt_agg['금액'] -> KeyError: {e}")

pt_flat = pt_agg.copy()
pt_flat.columns = [f"{func}_{month}월" for func, month in pt_flat.columns]
print(pt_flat)
print(pt_flat.columns.tolist())
```

```text
[('sum', 11), ('sum', 12), ('mean', 11), ('mean', 12)]
월       11      12
부서                
개발  180000  245000
영업  135000  220000
인사       0   50000
pt_agg['금액'] -> KeyError: '금액'
    sum_11월  sum_12월  mean_11월       mean_12월
부서                                           
개발   180000   245000   90000.0  122500.000000
영업   135000   220000   67500.0   73333.333333
인사        0    50000       0.0   50000.000000
['sum_11월', 'sum_12월', 'mean_11월', 'mean_12월']
```

`pt_agg.columns.tolist()`가 `[('sum', 11), ('sum', 12), ('mean', 11), ('mean', 12)]`입니다. 그래서 `pt_agg["금액"]`은 `KeyError: '금액'`가 나고, `pt_agg["sum"]`처럼 함수 이름으로 접근해야 월별 합계 표가 나옵니다. 컬럼을 `f"{func}_{month}월"`로 펼친 `pt_flat`을 쓰면 `sum_11월`, `mean_12월` 같은 1단 컬럼으로 깔끔하게 접근할 수 있습니다.

**해결**: 멀티인덱스 컬럼은 튜플로 접근(`multi[("금액","sum")]`, `pt_agg["sum"]`)하거나, 집계 직후 컬럼을 1단으로 평탄화한다.

### 2. NaN 그룹이 조용히 빠져 합계가 안 맞음

기본값 `dropna=True`에서는 `groupby()`와 `pivot_table()` 모두 그룹 키가 NaN인 행을 제외합니다. 이 예제에서는 40,000원(1건)이 빠져 그룹 합계가 830,000원이 되고 원본 합계 870,000원과 달라집니다. 오류가 나지 않아서 눈치채기 어렵습니다.

**해결**: `dropna=False`로 NaN 그룹을 포함하거나, 그룹화 전에 `fillna("미지정")`으로 이름을 붙인다. 집계 후 `그룹합계.sum() == 원본합계` 검산을 습관화한다. `as_index=False`만으로는 해결되지 않는다.

### 3. 범주형(Categorical) 그룹과 observed 옵션

엑셀 보고서처럼 "실적이 0인 팀까지 행으로 보여 주고 싶다"고 `pd.Categorical`로 범주 목록을 지정하면, 존재하지 않는 범주(`총무`)가 결과에서 빠지는 일이 있습니다. pandas 3.0부터 `observed` 기본값이 `True`라서 **실제로 데이터에 있는 범주만** 표시됩니다.

```python
sales_cat = sales.assign(
    부서_cat=pd.Categorical(sales["부서"], categories=["개발", "영업", "인사", "총무"])
)
print(sales_cat.groupby("부서_cat")["금액"].sum())
print(sales_cat.groupby("부서_cat", observed=False)["금액"].sum())
print(sales_cat.groupby("부서_cat", observed=False)["금액"].agg(["sum", "count", "mean"]))
```

```text
부서_cat
개발    425000
영업    355000
인사     50000
Name: 금액, dtype: int64
부서_cat
개발    425000
영업    355000
인사     50000
총무         0
Name: 금액, dtype: int64
           sum  count      mean
부서_cat                         
개발      425000      4  106250.0
영업      355000      5   71000.0
인사       50000      1   50000.0
총무           0      0       NaN
```

기본값(`observed=True`)에서는 개발·영업·인사만 나옵니다. `observed=False`를 주면 범주 목록에 있던 `총무`가 0으로 추가되고, `agg(["sum","count","mean"])`에서는 총무의 합계 0, 건수 0, 평균 NaN이 나옵니다. `pivot_table()`도 같은 옵션이 있습니다.

```python
print(sales_cat.pivot_table(
    index="부서_cat", columns="월", values="금액",
    aggfunc="sum", fill_value=0, observed=False,
))
```

```text
월           11      12
부서_cat                
개발      180000  245000
영업      135000  220000
인사           0   50000
총무           0       0
```

`pivot_table(..., observed=False)`에서는 총무 행이 0, 0으로 들어갑니다. 실측 pandas 3.1.2에서는 `observed=False`에 대한 경고는 표시되지 않았습니다. pandas 2.x에서 `observed` 관련 경고를 봤던 코드라면 3.x에서는 기본값이 아예 `True`로 바뀐 것이니, 빈 범주를 보여 줘야 할 때만 `observed=False`를 명시하면 됩니다.

**해결**: 빈 범주까지 표에 보여 줄 때만 `observed=False`, 불필요한 빈 범주는 기본값(`True`)으로 둔다.

### 4. aggfunc를 리스트로 주면 컬럼이 2단 구조

`agg({"금액": ["sum", "mean"]})`처럼 함수 리스트를 쓰거나 `pivot_table(..., aggfunc=["sum", "mean"])`처럼 `aggfunc`를 리스트로 주면 컬럼이 2단 멀티인덱스가 됩니다. 4장과 9장 1번에서 본 것처럼 `columns.tolist()`가 튜플 목록으로 나오고, 평평한 이름으로 접근하면 `KeyError`가 납니다. CSV로 저장하면 헤더가 두 줄로 쪼개져 다른 프로그램에서 읽기 어려워집니다.

**해결**: groupby에서는 named aggregation(`총매출=("금액","sum")`)을 쓰거나 dict+list 결과를 `f"{col}_{func}"`로 평탄화한다. pivot_table에서는 `aggfunc=["sum","mean"]` 결과를 `f"{func}_{month}월"`처럼 평탄화하거나 `pt_agg["sum"]`처럼 함수 이름으로 접근한다. `values`에 리스트를 준 경우도 2단 컬럼이 된다.

### 5. transform 반환 길이 불일치

`transform()`은 그룹마다 **같은 길이(같은 인덱스)의 Series나 스칼라**를 돌려줘야 합니다. 그런데 pandas 3.1.2 실측에서는 다른 길이의 Series를 돌려줘도 예외가 나지 않고, 인덱스가 겹치지 않는 행이 NaN으로 채워지는 경우가 있었습니다. 아래 첫 코드처럼 `x.iloc[:2]`로 앞의 두 행만 돌려주면 결과는 11행짜리로 보이지만 **6개가 NaN**입니다.

```python
short = sales.groupby("부서")["금액"].transform(lambda x: x.iloc[:2])
print(short)
print("길이:", len(short), "/ NaN 개수:", short.isna().sum())

for fn in [lambda x: [1, 2], lambda x: x.to_frame()]:
    try:
        sales.groupby("부서")["금액"].transform(fn)
    except ValueError as e:
        print("ValueError:", e)

try:
    sales.groupby("부서")["금액"].transform(["mean", "sum"])
except NotImplementedError as e:
    print("NotImplementedError:", e)
```

```text
0     120000.0
1      80000.0
2      60000.0
3      55000.0
4          NaN
5          NaN
6          NaN
7          NaN
8          NaN
9      50000.0
10         NaN
Name: 금액, dtype: float64
길이: 11 / NaN 개수: 6
ValueError: Length of values (2) does not match length of index (4)
ValueError: Cannot construct a Series from a DataFrame. To select a single column, use df.iloc[:, 0].
NotImplementedError: Passing a list to SeriesGroupBy.transform is not yet supported and is intended to be implemented in a future release. See https://github.com/pandas-dev/pandas/issues/58318.
```

리스트나 NumPy 배열을 길이가 다른 채로 돌려주면 `ValueError: Length of values (2) does not match length of index (4)`가 나고, DataFrame을 돌려주면 `ValueError: Cannot construct a Series from a DataFrame...`가 납니다. `SeriesGroupBy.transform`에 함수 리스트를 주는 것은 pandas 3.1.2에서 아직 지원되지 않아 `NotImplementedError`가 납니다(`df.groupby("부서")[["금액"]].transform(["mean","sum"])`처럼 DataFrameGroupBy로 열을 리스트로 선택하면 동작합니다).

**해결**: `transform("mean")`, `transform("sum")`, `transform("cumsum")` 같은 내장 문자열 함수나 스칼라를 돌려주는 함수를 쓴다. 커스텀 함수는 그룹과 같은 길이의 Series를 그대로 돌려주거나 스칼라를 반환한다. 결과를 붙이기 전에 `len(result) == len(sales)`와 `result.isna().sum()`을 확인한다. 그룹당 한 줄이면 된다면 `agg()`나 `apply()`를 쓴다.

### 오류·증상 한눈에 찾기

| 증상·메시지 | 원인 | 해결 |
|---|---|---|
| `KeyError: 'sum'`, `KeyError: '금액_sum'` | dict+list 집계로 2단 컬럼이 됨 | 튜플 접근 `multi[("금액","sum")]` 또는 컬럼 평탄화 |
| `KeyError: '금액'` (pivot_table) | `aggfunc=["sum","mean"]`라 컬럼 첫 단이 함수 | `pt_agg["sum"]` 또는 함수명 기준 평탄화 |
| 그룹 합계가 원본 합계와 다름 | NaN 그룹이 기본 `dropna=True`로 제외 | `dropna=False` 또는 그룹화 전 `fillna("미지정")` |
| 특정 범주(총무) 행이 안 보임 | 범주형 그룹 + `observed=True` 기본값 | `observed=False` 명시 |
| CSV 헤더가 두 줄로 나옴 | 2단 멀티인덱스 컬럼 그대로 저장 | 컬럼 1단 평탄화 후 저장 |
| `ValueError: Length of values ... does not match length of index ...` | `transform` 함수가 다른 길이의 리스트·배열 반환 | 같은 길이 Series 또는 스칼라 반환, `agg()` 사용 |
| `ValueError: Cannot construct a Series from a DataFrame...` | `transform` 함수가 DataFrame 반환 | `x.iloc[:, 0]`이나 Series 반환 |
| `NotImplementedError: Passing a list to SeriesGroupBy.transform...` | SeriesGroupBy.transform에 함수 리스트 전달 | 내장 함수 하나만 전달, DataFrameGroupBy로 선택 |
| `transform` 결과가 조용히 NaN | 다른 인덱스의 Series 반환 | 길이·NaN 개수 확인, 그룹과 같은 인덱스 반환 |
| `df["컬럼"] = df.groupby(...)["값"].mean()` 후 전부 NaN | 그룹 결과(3행)를 인덱스 정렬로 원본(11행)에 대입 | `transform("mean")` 사용 |

## 10장. 마무리: 목적별 선택표와 체크리스트

하려는 일에 따라 어떤 도구를 쓸지 정리하면 이렇습니다.

| 하고 싶은 일 | 코드 한 줄 |
|---|---|
| 그룹별 합계 한 줄 | `df.groupby("키")["값"].sum()` |
| 그룹별 여러 통계를 예쁜 이름으로 | `df.groupby("키").agg(총합=("값","sum"), 건수=("값","count"))` |
| NaN 그룹까지 포함 | `df.groupby("키", dropna=False)["값"].sum()` |
| 결과를 인덱스 없는 일반 표로 | `df.groupby("키", as_index=False)["값"].sum()` 또는 `.reset_index()` |
| 원본 행에 그룹 평균·합계·비중 붙이기 | `df.groupby("키")["값"].transform("mean")` |
| 부서×월 교차표 | `df.pivot_table(index="부서", columns="월", values="금액", aggfunc="sum", fill_value=0, margins=True, margins_name="합계")` |
| 그룹 집계를 가로로 펼치기 | `df.groupby(["부서","월"])["금액"].sum().unstack(fill_value=0)` |

발행 전에 스스로 확인할 체크리스트도 정리해 둡니다.

- [ ] `groupby()` 결과 합계가 원본 합계와 같은가? (NaN 그룹 누락 확인)
- [ ] NaN 그룹을 `dropna=False`로 남길지, `fillna("미지정")`으로 이름을 붙일지 정했나?
- [ ] 다중 함수 집계 후 컬럼이 MultiIndex인지 확인하고 평탄화했나?
- [ ] `pivot_table()`에서 `aggfunc="sum"`을 명시했나? (기본값은 `mean`)
- [ ] 범주형 그룹은 `observed=True/False`가 의도대로인가?
- [ ] `transform()` 결과의 길이와 NaN 개수를 원본과 비교했나?
- [ ] 그룹 합계를 다시 `.sum()`해서 전체 합계로 착각하지 않았나? (`transform("sum").sum()`은 중복 합산)

보고서를 엑셀로 내보내야 한다면 [openpyxl로 엑셀 보고서 자동화하기](/python/python-excel-automation/) 글의 서식·시트 저장 방법과 함께 쓰면 좋고, SQL 쪽에서 같은 집계를 윈도우 함수로 붙이고 싶다면 [SQL ROW_NUMBER와 윈도우 함수](/database/sql-window-functions-row-number-guide/) 글이 비교가 됩니다.

오늘 정리한 핵심은 세 가지입니다.

1. 그룹당 한 줄 요약은 `groupby().agg()`(이름 붙이기) 또는 `.sum()`, 원본 행에 통계를 붙이는 것은 `groupby().transform()`.
2. 그룹 키에 NaN이 있으면 기본 집계에서 빠지므로 `dropna=False` 또는 `fillna("미지정")`을 선택하고, **그룹 합계와 원본 합계를 꼭 검산**한다.
3. 가로×세로 표는 `pivot_table(index, columns, values, aggfunc="sum")`로 만들고, 2단 멀티인덱스 컬럼은 튜플로 접근하거나 1단으로 평탄화한다.

이 글의 모든 코드와 출력은 파이썬 3.12.16, pandas 3.1.2에서 실제로 실행한 결과입니다. 공식 문서(`pandas.DataFrame.groupby`, `pandas.pivot_table`, `SeriesGroupBy.transform`, What's new in 3.0.0)의 기본값과 옵션 설명도 함께 확인했습니다.
