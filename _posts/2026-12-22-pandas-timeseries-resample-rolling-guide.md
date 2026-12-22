---
layout: single
title: "pandas 시계열 resample·rolling"
excerpt: "pandas to_datetime·resample·rolling으로 일별 데이터를 주별·월별로 집계하고 이동평균·전일 대비 증감·시간대 변환을 정리했습니다."
classes: wide
toc: true
date: 2026-12-22 09:14:29 +0900
categories: [Python]
tags: [파이썬, 데이터 분석, 트러블슈팅]
---

> **한눈에 보기**
> 1. 날짜 문자열은 `df["date"] = pd.to_datetime(df["date"])` 뒤 `df.set_index("date")`로 `DatetimeIndex`를 만들어야 `resample()`과 시간 기반 `rolling()`이 동작합니다.
> 2. 주·월·분기·연 합계는 `df.resample("W").sum()`, `"ME"`, `"QE"`, `"YE"`를 씁니다. pandas 3에서는 옛 별칭 `"M"`·`"Q"`·`"Y"`가 오류를 냅니다.
> 3. 빠진 날짜를 확인·보정할 때는 `df.resample("D").asfreq()`로 NaN을 만든 뒤 `ffill()`·`bfill()`·`interpolate()`를 적용합니다.
> 4. 이동평균은 `s.rolling("7D").mean()`, 전일 대비 증감·변화율은 하루 간격으로 펼친 뒤 `s.diff()`·`s.pct_change()`로 구합니다.

```text
시계열 도구 선택 기준

  주기별 합계·평균(집계)        →  resample("W").sum()
  날짜 축만 하루 단위로 펼치기  →  asfreq("D")  (값은 NaN)
  이동평균·이동합·최댓값        →  rolling("7D").mean() / rolling(3).sum()
  전일 대비 증감·변화율         →  diff() / pct_change()
```

안녕하세요! 오늘은 pandas로 **일별 매출·방문자 데이터를 주별·월별로 집계하고 이동평균·전일 대비 변화율을 구하는 시계열 처리**를 정리해 보겠습니다.

pandas에서 `resample()`이나 `rolling()`을 처음 쓰면 꼭 마주치는 일이 있습니다. 날짜가 문자열로 들어 있어서 `TypeError: Only valid with DatetimeIndex...`가 나거나, `resample("M")`을 쓰면 pandas 3에서 `Invalid frequency: M` 오류가 나거나, `rolling(3)`의 첫 두 값이 NaN이라 당황하거나, 빠진 날짜를 건너뛴 채 "전일 대비"를 계산해서 엉뚱한 값이 나오는 경우입니다.

결측치를 채우는 기본기는 [pandas 결측치 확인·삭제·채우기](/python/pandas-missing-values-dropna-fillna/) 글에서, 그룹별 집계와 피벗은 [pandas groupby와 pivot_table](/python/pandas-groupby-pivot-table-guide/) 글에서 다뤘습니다. 이번 글은 **시간 축을 다루는 시계열 전용 기능**에 집중합니다. SQL의 이동평균과 비교해 보고 싶다면 [SQL ROW_NUMBER와 윈도우 함수](/database/sql-window-functions-row-number-guide/) 글도 함께 보시면 좋습니다.

중간중간 나오는 출력은 모두 실제로 실행한 결과를 그대로 옮겼고, 예제 데이터는 가상의 일별 매출·방문자 기록입니다.

## 이 글의 실습 환경

- 파이썬 3.12.16, **pandas 3.1.2**, NumPy 2.5.5 (리눅스)
- 설치: `pip install pandas`

pandas 3.0(2026-01-21)에서 이 글과 관련된 변경이 있었습니다. `resample()`의 옛 주기 별칭 `M`·`Q`·`Y`와 `H`·`T`·`S`가 제거되어 각각 `ME`·`QE`·`YE`와 `h`·`min`·`s`를 써야 하고, `resample(kind=...)` 인수와 `pct_change()`의 `fill_method`(None 외) 인수가 제거되었습니다. 4장과 6장에서 실제 오류 화면을 확인합니다.

## 1장. 예제 데이터: 일별 매출·방문자 표

2026년 11월 2일부터 12월 2일까지의 가상 매출 기록 22건입니다. 31일 중 9일은 기록이 빠져 있습니다(현장 수집 장애를 가정한 가상 데이터).

```python
import pandas as pd

raw = pd.DataFrame({
    "date": ["2026-11-02", "2026-11-03", "2026-11-05", "2026-11-06",
             "2026-11-09", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14",
             "2026-11-16", "2026-11-17", "2026-11-18", "2026-11-20", "2026-11-21",
             "2026-11-23", "2026-11-24", "2026-11-26", "2026-11-27", "2026-11-28",
             "2026-11-30", "2026-12-01", "2026-12-02"],
    "sales": [120000, 150000, 90000, 210000,
              300000, 180000, 260000, 410000, 520000,
              240000, 160000, 195000, 280000, 460000,
              210000, 145000, 230000, 350000, 490000,
              190000, 175000, 205000],
    "visitors": [420, 510, 340, 680,
                 890, 610, 810, 1200, 1450,
                 760, 540, 650, 880, 1320,
                 700, 500, 740, 1050, 1400,
                 620, 590, 670],
})
print(raw)
```

```text
          date   sales  visitors
0   2026-11-02  120000       420
1   2026-11-03  150000       510
2   2026-11-05   90000       340
3   2026-11-06  210000       680
4   2026-11-09  300000       890
5   2026-11-10  180000       610
6   2026-11-12  260000       810
7   2026-11-13  410000      1200
8   2026-11-14  520000      1450
9   2026-11-16  240000       760
10  2026-11-17  160000       540
11  2026-11-18  195000       650
12  2026-11-20  280000       880
13  2026-11-21  460000      1320
14  2026-11-23  210000       700
15  2026-11-24  145000       500
16  2026-11-26  230000       740
17  2026-11-27  350000      1050
18  2026-11-28  490000      1400
19  2026-11-30  190000       620
20  2026-12-01  175000       590
21  2026-12-02  205000       670
```

`date` 열이 pandas 3에서 `str`, `sales`·`visitors`가 `int64`입니다. 문자열로 적은 날짜를 그대로 쓸 수는 없으니 자료형을 확인하는 습관을 들입니다.

```python
print(raw.dtypes)
```

```text
date          str
sales       int64
visitors    int64
dtype: object
```

## 2장. pd.to_datetime()과 set_index(): DatetimeIndex 만들기

`resample()`과 시간 기반 `rolling()`은 인덱스가 `DatetimeIndex`(또는 `PeriodIndex`·`TimedeltaIndex`)이거나, DataFrame 열을 `on=`으로 지정해야 동작합니다. `pd.to_datetime()`으로 날짜 열을 변환하고 `set_index()`로 인덱스로 올립니다.

```python
df = raw.copy()
df["date"] = pd.to_datetime(df["date"])
df = df.set_index("date")
print(df.head(3))
print(df.index.dtype)
print(df.dtypes)
```

```text
             sales  visitors
date                        
2026-11-02  120000       420
2026-11-03  150000       510
2026-11-05   90000       340
datetime64[us]
sales       int64
visitors    int64
dtype: object
```

`date`가 `datetime64[us]`로 바뀌었고, 인덱스가 `DatetimeIndex`가 되어 `df.head(3)`의 첫 열이 날짜 인덱스로 나옵니다. pandas 2.x의 나노초(`datetime64[ns]`)와 단위 표시가 다를 수 있지만 사용법은 같습니다.

### 문자열 인덱스에서 생기는 TypeError

`pd.to_datetime()`을 빼먹고 문자열 `date`를 그대로 인덱스로 쓰거나, `on="date"`에 문자열 열을 넘기면 다음 오류가 납니다.

```python
string_df = raw.set_index("date")
print("문자열 인덱스:", type(string_df.index).__name__, string_df.index.dtype)
for label, fn in [
    ("set_index 후 resample", lambda: string_df.resample("W").sum()),
    ("on= 옵션 resample", lambda: raw.resample("W", on="date").sum()),
]:
    try:
        fn()
    except TypeError as e:
        print(f"{label} -> TypeError: {e}")
```

```text
문자열 인덱스: Index str
set_index 후 resample -> TypeError: Only valid with DatetimeIndex, TimedeltaIndex or PeriodIndex, but got an instance of 'Index'
on= 옵션 resample -> TypeError: Only valid with DatetimeIndex, TimedeltaIndex or PeriodIndex, but got an instance of 'Index'
```

두 경우 모두 같은 `TypeError`입니다. `on=`을 쓰더라도 그 열은 먼저 `pd.to_datetime()`으로 변환해야 합니다.

```python
on_df = raw.copy()
on_df["date"] = pd.to_datetime(on_df["date"])
w_on = on_df.resample("W", on="date").agg({"sales": "sum", "visitors": "sum"})
print(w_on)
print("set_index 결과와 동일:",
      w_on.equals(df.resample("W").agg({"sales": "sum", "visitors": "sum"})))
```

```text
              sales  visitors
date                         
2026-11-08   570000      1950
2026-11-15  1670000      4960
2026-11-22  1335000      4150
2026-11-29  1425000      4390
2026-12-06   570000      1880
set_index 결과와 동일: True
```

`set_index` 후 `df.resample("W")`와 `df.resample("W", on="date")` 결과가 `True`로 같습니다. 인덱스로 만들어 여러 시계열 연산을 이어서 쓸 거라면 `set_index`, 한 번 집계하고 원래 표 모양을 유지할 거라면 `on=`이 편합니다.

### to_datetime()에서 자주 나는 오류

날짜 문자열에 없는 날짜나 다른 구분자가 섞이면 오류가 납니다. `format`으로 형식을 명시하거나, 잘못된 날짜를 `NaT`로 바꾸려면 `errors="coerce"`를 씁니다.

```python
for values, kwargs in [
    (["2026-11-31"], {}),
    (["2026/11/02"], {"format": "%Y-%m-%d"}),
]:
    try:
        pd.to_datetime(values, **kwargs)
    except ValueError as e:
        print(type(e).__name__, ":", str(e).splitlines()[0])
print(pd.to_datetime(["2026-11-31", "2026-11-02"], format="%Y-%m-%d", errors="coerce"))
print(pd.to_datetime(["2026/11/02"], format="%Y/%m/%d"))
```

```text
DateParseError : day is out of range for month: 2026-11-31
ValueError : time data "2026/11/02" doesn't match format "%Y-%m-%d". You might want to try:
DatetimeIndex(['NaT', '2026-11-02'], dtype='datetime64[us]', freq=None)
DatetimeIndex(['2026-11-02'], dtype='datetime64[us]', freq=None)
```

`2026-11-31`은 11월에 없는 날짜라 `DateParseError: day is out of range for month`가 납니다. `2026/11/02`에 `format="%Y-%m-%d"`를 줬을 때는 형식 불일치 오류가 나고, 형식을 맞추면 정상 변환됩니다. `errors="coerce"`를 주면 잘못된 값만 `NaT`가 되므로 변환 실패 건수를 세는 데 쓸 수 있습니다. 정규식 없이 알아서 파싱하고 싶을 때는 `format="mixed"`(오류 메시지에서 안내)나 `format="ISO8601"`도 선택지입니다.

### 기록이 빠진 날짜 확인하기

전체 날짜 범위는 `pd.date_range()`로 만들고, 원래 인덱스와의 차이로 빠진 날짜를 찾습니다.

```python
full_index = pd.date_range(df.index.min(), df.index.max(), freq="D")
print(full_index[0].date(), "~", full_index[-1].date(),
      "| 전체:", len(full_index), "일")
print("기록 없는 날짜:", len(full_index.difference(df.index)), "일")
print(full_index.difference(df.index).strftime("%m-%d").tolist())
```

```text
2026-11-02 ~ 2026-12-02 | 전체: 31 일
기록 없는 날짜: 9 일
['11-04', '11-07', '11-08', '11-11', '11-15', '11-19', '11-22', '11-25', '11-29']
```

31일 중 9일이 비어 있습니다. 이 9일이 뒤에서 빈 날짜 채우기와 "전일 대비" 계산의 함정이 됩니다.

## 3장. resample()로 주별·월별·분기별·연별 집계

`resample("W").sum()`은 시간 구간을 그룹으로 묶어 합계를 냅니다(resample 문서 표현대로 "시간 기준 groupby + 집계"). `agg()`에 이름 붙은 집계(`매출=("sales", "sum")`)를 넘기면 컬럼 이름을 깔끔하게 정할 수 있습니다.

```python
weekly = df.resample("W").agg(
    매출=("sales", "sum"),
    방문자=("visitors", "sum"),
    영업일=("sales", "count"),
)
print(weekly)
print("주별 매출 합 = 원본 합:", weekly["매출"].sum() == df["sales"].sum())
```

```text
                 매출   방문자  영업일
date                          
2026-11-08   570000  1950    4
2026-11-15  1670000  4960    5
2026-11-22  1335000  4150    5
2026-11-29  1425000  4390    5
2026-12-06   570000  1880    3
주별 매출 합 = 원본 합: True
```

주별 매출은 570,000 → 1,670,000 → 1,335,000 → 1,425,000 → 570,000원입니다. 마지막 `2026-12-06` 행은 11월 30일~12월 2일 3일치만 들어 있는 부분 주(週)입니다. `영업일` 컬럼(`count`)이 3인지 보면 부분 주인지 바로 알 수 있습니다. 주별 매출 합은 원본 22건 합계와 `True`로 같습니다.

월 단위는 `ME`(Month End)를 씁니다.

```python
monthly = df.resample("ME").agg(
    매출=("sales", "sum"),
    방문자=("visitors", "sum"),
    영업일=("sales", "count"),
)
print(monthly)
```

```text
                 매출    방문자  영업일
date                           
2026-11-30  5190000  16070   20
2026-12-31   380000   1260    2
```

11월은 20일치 5,190,000원, 12월은 2일치 380,000원입니다. 12월 역시 진행 중인 부분 월이라 실제 월간 성과와 비교할 때는 일수나 영업일 수를 함께 봐야 합니다.

분기·연 단위는 `QE`, `YE`입니다. 2025년 1월 1일~2026년 12월 31일(730일)의 상수 시계열로 라벨과 구간 수를 확인해 보겠습니다.

```python
long_index = pd.date_range("2025-01-01", "2026-12-31", freq="D")
long = pd.Series(1000, index=long_index)
for rule in ["ME", "QE", "YE"]:
    r = long.resample(rule).sum()
    print(rule, f"{len(r)}개", r.index[0].date(), "~", r.index[-1].date(),
          "| 합계:", r.sum())
print("QE 라벨:", long.resample("QE").sum().index.strftime("%Y-%m-%d").tolist())
```

```text
ME 24개 2025-01-31 ~ 2026-12-31 | 합계: 730000
QE 8개 2025-03-31 ~ 2026-12-31 | 합계: 730000
YE 2개 2025-12-31 ~ 2026-12-31 | 합계: 730000
QE 라벨: ['2025-03-31', '2025-06-30', '2025-09-30', '2025-12-31', '2026-03-31', '2026-06-30', '2026-09-30', '2026-12-31']
```

`ME`는 24개(월말), `QE`는 8개(분기말), `YE`는 2개(연말) 구간으로 나뉘고, 세 경우 모두 합계는 원본과 같은 730,000입니다. `QE` 라벨이 3월 31일·6월 30일·9월 30일·12월 31일처럼 분기 마지막 날인 점을 확인하세요.

### 자주 쓰는 주기 별칭과 pandas 3 변경

| 주기 | 별칭 | 기본 label/closed | 결과 라벨 예 |
|---|---|---|---|
| 하루 | `"D"` | left/left | 2026-11-02 |
| 주(일요일 마감) | `"W"` | right/right | 2026-11-08 |
| 월말 | `"ME"` | right/right | 2026-11-30 |
| 분기말 | `"QE"` | right/right | 2026-12-31 |
| 연말 | `"YE"` | right/right | 2026-12-31 |
| 월초·분기초·연초 | `"MS"`·`"QS"`·`"YS"` | left/left | 2026-12-01 |
| 시간·분·초 | `"h"`·`"min"`·`"s"` | left/left | — |

`W` 뒤에 `-MON`처럼 요일을 붙이면 그 요일에 주가 끝나도록 바꿀 수 있습니다(`"W-MON"`). `W`는 일요일 마감이 기본입니다.

pandas 3에서 옛 별칭 `M`·`Q`·`Y`는 오류를 냅니다.

```python
for rule in ["M", "Q", "Y"]:
    try:
        long.resample(rule).sum()
    except ValueError as e:
        print(rule, "->", e)
```

```text
M -> Invalid frequency: M. Failed to parse with error message: ValueError("'M' is no longer supported for offsets. Please use 'ME' instead.")
Q -> Invalid frequency: Q. Failed to parse with error message: ValueError("'Q' is no longer supported for offsets. Please use 'QE' instead.")
Y -> Invalid frequency: Y. Failed to parse with error message: ValueError("'Y' is no longer supported for offsets. Please use 'YE' instead.")
```

오류 메시지가 `'M' is no longer supported for offsets. Please use 'ME' instead.`처럼 새 별칭을 알려 줍니다. `H`·`T`·`S`도 각각 `h`·`min`·`s`로 바뀌었습니다(예: `"H"`를 쓰면 `Invalid frequency: H ... Did you mean h?`).

### label과 closed: 주 경계가 어디에 걸리는지

`W`(일요일 마감)의 기본은 `label="right"`, `closed="right"`입니다. 즉 구간 `(지난 일요일, 이번 일요일]`을 이번 일요일 라벨로 묶습니다. 11월 2일(월)~8일(일) 일주일 값을 0~6으로 넣어 확인해 봅시다.

```python
week = pd.Series(range(7), index=pd.date_range("2026-11-02", periods=7, freq="D"))
print("원본 날짜:", week.index.strftime("%m-%d(%a)").tolist())
print("기본 W:")
print(week.resample("W").sum())
print("label=left, closed=left:")
print(week.resample("W", label="left", closed="left").sum())
```

```text
원본 날짜: ['11-02(Mon)', '11-03(Tue)', '11-04(Wed)', '11-05(Thu)', '11-06(Fri)', '11-07(Sat)', '11-08(Sun)']
기본 W:
2026-11-08    21
Freq: W-SUN, dtype: int64
label=left, closed=left:
2026-11-01    15
2026-11-08     6
Freq: W-SUN, dtype: int64
```

기본 `W`는 월~일 전체(0+1+…+6=21)를 11월 8일(일요일) 라벨로 묶습니다. 반면 `label="left", closed="left"`는 구간 `[지난 일요일, 이번 일요일)`이 되어 11월 2일~7일(0~5=15)은 11월 1일 라벨, 11월 8일(일요일 6)은 다음 구간인 11월 8일 라벨로 밀립니다. `W`·`ME`·`QE`·`YE`는 기본이 right/right이고, `D`·`B`·`h` 등 나머지는 left/left입니다. 주별 합계가 하루 밀려 보이면 이 두 값을 의심해 보세요.

## 4장. asfreq()와 resample() 차이, 빠진 날짜 보정

`asfreq()`는 **집계 없이 날짜 축만 바꿔 다시 색인(reindex)**합니다. `resample()`은 구간별로 묶어 합계·평균 같은 **집계**를 합니다. 하루 단위로 펼치면 결과가 비슷해 보이지만, 빠진 날짜에 들어가는 값이 다릅니다.

```python
window = slice("2026-11-02", "2026-11-10")
print("asfreq('D'):")
print(df["sales"].asfreq("D").loc[window])
print("resample('D').sum():")
print(df["sales"].resample("D").sum().loc[window])
print("resample('D').asfreq()와 asfreq('D') 동일:",
      df["sales"].resample("D").asfreq().equals(df["sales"].asfreq("D")))
```

```text
asfreq('D'):
date
2026-11-02    120000.0
2026-11-03    150000.0
2026-11-04         NaN
2026-11-05     90000.0
2026-11-06    210000.0
2026-11-07         NaN
2026-11-08         NaN
2026-11-09    300000.0
2026-11-10    180000.0
Freq: D, Name: sales, dtype: float64
resample('D').sum():
date
2026-11-02    120000
2026-11-03    150000
2026-11-04         0
2026-11-05     90000
2026-11-06    210000
2026-11-07         0
2026-11-08         0
2026-11-09    300000
2026-11-10    180000
Freq: D, Name: sales, dtype: int64
resample('D').asfreq()와 asfreq('D') 동일: True
```

`asfreq("D")`는 빠진 11월 4·7·8일에 `NaN`을 넣습니다. `resample("D").sum()`은 빠진 날짜를 0으로 채웁니다(빈 그룹의 합이 0이기 때문). 빠진 날짜를 NaN으로 두고 싶다면 `resample("D").asfreq()`를 쓰면 되고, 결과는 `asfreq("D")`와 `True`로 같습니다. 평균 `mean()`이나 최댓값 `max()`는 빈 그룹에서 NaN이 나옵니다.

`asfreq()`는 `fill_value`로 바로 채울 수도 있지만, 인덱스에 같은 시각이 중복되면 오류를 내고, `resample()`은 중복된 값을 합쳐 줍니다.

```python
print(df["sales"].asfreq("D", fill_value=0).loc[window])
dups = pd.Series([10, 20, 30], index=pd.to_datetime(["2026-11-02", "2026-11-02", "2026-11-03"]))
try:
    dups.asfreq("D")
except ValueError as e:
    print("중복 인덱스 asfreq ->", type(e).__name__, ":", e)
print("중복 인덱스 resample 합:")
print(dups.resample("D").sum())
```

```text
date
2026-11-02    120000
2026-11-03    150000
2026-11-04         0
2026-11-05     90000
2026-11-06    210000
2026-11-07         0
2026-11-08         0
2026-11-09    300000
2026-11-10    180000
Freq: D, Name: sales, dtype: int64
중복 인덱스 asfreq -> ValueError : cannot reindex on an axis with duplicate labels
중복 인덱스 resample 합:
2026-11-02    30
2026-11-03    30
Freq: D, dtype: int64
```

`asfreq("D", fill_value=0)`은 빠진 날짜를 0으로 채웁니다. 같은 날짜 11월 2일이 두 번 있는 인덱스에서는 `asfreq`가 `ValueError: cannot reindex on an axis with duplicate labels`로 실패하지만, `resample("D").sum()`은 같은 날짜 값을 더해 30, 30으로 집계합니다. 원자료에 같은 시각이 여러 건 있으면 `asfreq`가 아니라 `resample`을 써야 하는 이유입니다.

### ffill·bfill·interpolate로 빈 날짜 보정

`resample("D").asfreq()`로 만든 일별 시계열에서 빠진 날짜를 채우는 세 가지 방법을 비교합니다. 아래는 11월 2일~10일 구간입니다.

```python
daily = df["sales"].resample("D").asfreq()
filled = pd.DataFrame({
    "원본": daily,
    "ffill": daily.ffill(),
    "bfill": daily.bfill(),
    "보간": daily.interpolate(),
})
print(filled.loc[window].round(1))
```

```text
                  원본     ffill     bfill        보간
date                                              
2026-11-02  120000.0  120000.0  120000.0  120000.0
2026-11-03  150000.0  150000.0  150000.0  150000.0
2026-11-04       NaN  150000.0   90000.0  120000.0
2026-11-05   90000.0   90000.0   90000.0   90000.0
2026-11-06  210000.0  210000.0  210000.0  210000.0
2026-11-07       NaN  210000.0  300000.0  240000.0
2026-11-08       NaN  210000.0  300000.0  270000.0
2026-11-09  300000.0  300000.0  300000.0  300000.0
2026-11-10  180000.0  180000.0  180000.0  180000.0
```

11월 4일은 앞 값 150,000(`ffill`)과 뒤 값 90,000(`bfill`) 사이를 선형 보간해 120,000이 됩니다. 11월 7·8일 이틀 연속 빈칸은 `ffill`이 210,000을 유지하고, `bfill`은 다음 값 300,000을 당겨오며, 보간은 이틀 사이를 나눠 240,000·270,000으로 채웁니다. 결측치 처리 원칙(앞 값 유지 vs 보간)은 [pandas 결측치 확인·삭제·채우기](/python/pandas-missing-values-dropna-fillna/) 글의 기준을 그대로 적용하면 됩니다.

연속으로 빠진 날짜를 며칠까지만 채우고 싶으면 `limit`을 줍니다.

```python
print(daily.ffill(limit=1).loc["2026-11-05":"2026-11-09"])
```

```text
date
2026-11-05     90000.0
2026-11-06    210000.0
2026-11-07    210000.0
2026-11-08         NaN
2026-11-09    300000.0
Freq: D, Name: sales, dtype: float64
```

`ffill(limit=1)`은 11월 7일만 직전 값 210,000으로 채우고, 이틀째인 11월 8일은 NaN으로 남깁니다. 장기 공백까지 같은 값으로 채우면 추세가 왜곡되니, 공백 길이에 따라 `limit`을 두는 것이 안전합니다.

## 5장. rolling() 이동평균·이동합·최댓값

`rolling()`은 지정한 크기의 창(window)을 옆으로 밀며 합계·평균·최댓값 등을 계산합니다. 창은 **행 개수**(정수, 예: `3`)나 **시간 길이**(문자열, 예: `"7D"`)로 지정합니다.

### 정수 창: min_periods 기본값은 창 크기

`rolling(3)`은 기본 `min_periods`가 창 크기 3입니다. 값이 3개 모이기 전까지는 NaN을 돌려줍니다.

```python
sparse = df["sales"]
print("rolling(3).sum():")
print(sparse.rolling(3).sum().head(6))
print("rolling(3, min_periods=1).sum():")
print(sparse.rolling(3, min_periods=1).sum().head(6))
print("rolling(3, min_periods=1).max():")
print(sparse.rolling(3, min_periods=1).max().head(6))
```

```text
rolling(3).sum():
date
2026-11-02         NaN
2026-11-03         NaN
2026-11-05    360000.0
2026-11-06    450000.0
2026-11-09    600000.0
2026-11-10    690000.0
Name: sales, dtype: float64
rolling(3, min_periods=1).sum():
date
2026-11-02    120000.0
2026-11-03    270000.0
2026-11-05    360000.0
2026-11-06    450000.0
2026-11-09    600000.0
2026-11-10    690000.0
Name: sales, dtype: float64
rolling(3, min_periods=1).max():
date
2026-11-02    120000.0
2026-11-03    150000.0
2026-11-05    150000.0
2026-11-06    210000.0
2026-11-09    300000.0
2026-11-10    300000.0
Name: sales, dtype: float64
```

`rolling(3).sum()`은 첫 두 행(11월 2·3일)이 NaN이고 11월 5일부터 값이 나옵니다. `min_periods=1`을 주면 첫 행부터 있는 값만으로 계산합니다. `max()`도 같은 방식으로 3개 값 중 최댓값을 냅니다(11월 5일 90,000·150,000·360,000 중 150,000).

### 행 개수 창 vs 시간 창: sparse 데이터에서 차이

기록이 빠진 원본 그대로 `rolling(3)`과 `rolling("7D")`, `rolling("2D")`를 비교해 보겠습니다.

```python
cmp = pd.DataFrame({
    "rolling(3)": sparse.rolling(3, min_periods=1).sum(),
    "rolling('2D')": sparse.rolling("2D").sum(),
    "rolling('7D')": sparse.rolling("7D").sum(),
})
print(cmp.loc["2026-11-05":"2026-11-14"])
```

```text
            rolling(3)  rolling('2D')  rolling('7D')
date                                                
2026-11-05    360000.0        90000.0       360000.0
2026-11-06    450000.0       300000.0       570000.0
2026-11-09    600000.0       300000.0       750000.0
2026-11-10    690000.0       480000.0       780000.0
2026-11-12    740000.0       260000.0       950000.0
2026-11-13    850000.0       670000.0      1150000.0
2026-11-14   1190000.0       930000.0      1670000.0
```

11월 9일 행을 보면 `rolling(3)`은 직전 3개 **행**(11-05, 11-06, 11-09 = 90,000+210,000+300,000=600,000)을 더합니다. `rolling("7D")`는 11월 9일에서 7일 전(11-02)을 뺀 구간 `(11-02, 11-09]`의 기록(11-03·11-05·11-06·11-09 = 750,000)을 더합니다. `rolling("2D")`는 직전 하루와 당일만 보므로 11월 8일 기록이 없어 11월 9일은 300,000 하나뿐입니다. 같은 "3"이라도 "3행"과 "3일"은 다르고, 날짜가 비면 격차가 커집니다.

평균으로 비교하면 차이가 더 잘 보입니다.

```python
ma = pd.DataFrame({
    "sales": sparse,
    "3행_mean": sparse.rolling(3, min_periods=1).mean(),
    "7D_mean": sparse.rolling("7D").mean(),
})
print(ma.loc["2026-11-05":"2026-11-14"].round(0))
```

```text
             sales   3행_mean   7D_mean
date                                  
2026-11-05   90000  120000.0  120000.0
2026-11-06  210000  150000.0  142500.0
2026-11-09  300000  200000.0  187500.0
2026-11-10  180000  230000.0  195000.0
2026-11-12  260000  246667.0  237500.0
2026-11-13  410000  283333.0  287500.0
2026-11-14  520000  396667.0  334000.0
```

11월 9일 3행 평균은 200,000원, 7일 평균은 187,500원입니다. 11월 14일은 3행 396,667원 vs 7일 334,000원으로 벌어집니다. 시간 창 `"7D"`의 `min_periods` 기본값은 1이라 첫 행부터 값이 나옵니다(문서 기준: 시간 기반 창은 1, 고정 창은 창 크기).

### 정렬과 시간 창의 제약

`rolling(3)`은 행 순서를 그대로 따라갑니다. 인덱스가 뒤섞인 표에서 시간 창 `rolling("3D")`은 `ValueError: index values must be monotonic`으로 거부합니다.

```python
shuffled = df.iloc[[0, 3, 1, 2]]
print("순서:", shuffled.index.strftime("%m-%d").tolist())
print("그대로 rolling(3):")
print(shuffled["sales"].rolling(3, min_periods=1).sum())
print("sort_index() 후 rolling(3):")
print(shuffled["sales"].sort_index().rolling(3, min_periods=1).sum())
try:
    shuffled["sales"].rolling("3D").sum()
except ValueError as e:
    print("rolling('3D') -> ValueError:", e)
```

```text
순서: ['11-02', '11-06', '11-03', '11-05']
그대로 rolling(3):
date
2026-11-02    120000.0
2026-11-06    330000.0
2026-11-03    480000.0
2026-11-05    450000.0
Name: sales, dtype: float64
sort_index() 후 rolling(3):
date
2026-11-02    120000.0
2026-11-03    270000.0
2026-11-05    360000.0
2026-11-06    450000.0
Name: sales, dtype: float64
rolling('3D') -> ValueError: index values must be monotonic
```

같은 데이터라도 순서가 뒤섞이면(11-02, 11-06, 11-03, 11-05) `rolling(3)`이 행 순서대로 330,000·480,000처럼 엉뚱한 값을 냅니다. `sort_index()`로 날짜순 정렬한 뒤 계산하면 270,000·360,000·450,000으로 정상입니다. 시간 창 `rolling("3D")`은 정렬되지 않은 인덱스를 아예 받지 않고 `ValueError`를 냅니다. 시간 창에는 `"7D"`, `"30D"`, `"24h"`처럼 고정 길이 주기만 쓸 수 있고, `"ME"`처럼 길이가 달라지는 주기는 `ValueError: <MonthEnd> is a non-fixed frequency`로 거절됩니다.

## 6장. shift()와 pct_change()로 전일 대비 증감·변화율

`shift(1)`은 직전 행의 값을, `diff(1)`은 `현재 - 직전 행`을, `pct_change()`는 `(현재/직전 행 - 1) × 100`을 계산합니다. 여기서 "직전 행"은 **기록이 있는 바로 앞 행**이지 반드시 어제가 아닙니다.

```python
chg = pd.DataFrame({
    "sales": sparse,
    "shift(1)": sparse.shift(1),
    "diff(1)": sparse.diff(1),
    "pct(%)": (sparse.pct_change() * 100).round(1),
})
print(chg.head(9))
```

```text
             sales  shift(1)   diff(1)  pct(%)
date                                          
2026-11-02  120000       NaN       NaN     NaN
2026-11-03  150000  120000.0   30000.0    25.0
2026-11-05   90000  150000.0  -60000.0   -40.0
2026-11-06  210000   90000.0  120000.0   133.3
2026-11-09  300000  210000.0   90000.0    42.9
2026-11-10  180000  300000.0 -120000.0   -40.0
2026-11-12  260000  180000.0   80000.0    44.4
2026-11-13  410000  260000.0  150000.0    57.7
2026-11-14  520000  410000.0  110000.0    26.8
```

11월 5일 행은 직전 기록이 11월 3일이라 `shift(1)`이 150,000이고 변화율은 -40.0%입니다. 실제로는 11월 3일→5일 이틀 사이 변화입니다. 빠진 날짜를 건너뛰고 계산한 것이라 "전일 대비"가 아닙니다.

계산식을 직접 써서 `pct_change()`와 같은지 확인하고, `shift`의 다른 쓰임도 봅니다.

```python
manual = (sparse / sparse.shift(1) - 1) * 100
print("pct_change와 동일:",
      manual.round(1).equals((sparse.pct_change() * 100).round(1)))
print("shift(-1) 다음 기록 미리보기:")
print(sparse.shift(-1).head(3))
print("shift(1, freq='D') 날짜만 하루 밀기:")
print(sparse.shift(1, freq="D").head(3))
```

```text
pct_change와 동일: True
shift(-1) 다음 기록 미리보기:
date
2026-11-02    150000.0
2026-11-03     90000.0
2026-11-05    210000.0
Name: sales, dtype: float64
shift(1, freq='D') 날짜만 하루 밀기:
date
2026-11-03    120000
2026-11-04    150000
2026-11-06     90000
Name: sales, dtype: int64
```

`pct_change()`는 `(s / s.shift(1) - 1) * 100`과 같습니다. `shift(-1)`은 다음 행 값을 현재 행에 미리 붙여 주고(11-03의 다음 기록은 11-05의 90,000), `shift(1, freq="D")`는 값을 그대로 둔 채 인덱스 날짜만 하루 뒤로 밀어 줍니다. pandas 3에서는 `shift(freq=...)`와 `fill_value`를 함께 주면 `ValueError`가 나므로 주의합니다.

### 하루 간격으로 펼친 뒤 계산하기

진짜 일별 변화를 구하려면 `resample("D").asfreq()`로 날짜 축을 먼저 하루 단위로 맞추고, 필요하면 보간·전방 채우기 후 계산합니다. `pct_change()`는 pandas 3에서 `fill_method`에 `None`만 허용하므로, 채우고 싶으면 먼저 `ffill()`을 호출합니다.

```python
daily_ff = daily.ffill()
print((daily_ff.pct_change() * 100).round(1).loc[window])
try:
    daily.pct_change(fill_method="ffill")
except ValueError as e:
    print("ValueError:", e)
```

```text
date
2026-11-02      NaN
2026-11-03     25.0
2026-11-04      0.0
2026-11-05    -40.0
2026-11-06    133.3
2026-11-07      0.0
2026-11-08      0.0
2026-11-09     42.9
2026-11-10    -40.0
Freq: D, Name: sales, dtype: float64
ValueError: fill_method must be None; got fill_method='ffill'.
```

`daily.ffill()` 후 `pct_change()`는 11월 4일·7일·8일이 0.0%(채운 값 그대로)로 나오고, 실제 기록이 바뀐 11월 5일 -40.0%, 11월 9일 42.9%가 제대로 계산됩니다. 원본 `daily.pct_change()`를 그대로 쓰면 11월 4일·5일처럼 빈칸 옆 행이 NaN이 되고, `fill_method="ffill"`을 넘기면 `ValueError: fill_method must be None; got fill_method='ffill'.`로 실패합니다. 빈 날짜를 채우는 순간 "변화 0%"가 생기는 점은 보고서에서 오해를 부를 수 있으니, 채운 날을 표시해 두거나 보간 값을 쓰는 편이 낫습니다.

## 7장. 시간대(timezone): tz_localize와 tz_convert

시간대가 없는(naive) 시각에는 `tz_localize()`로 우선 시간대를 지정하고, 이미 시간대가 있는(aware) 시각은 `tz_convert()`로 다른 시간대로 같은 순간을 옮깁니다. 서울 시간대(`Asia/Seoul`, UTC+9)로 지정했다가 UTC로 변환해 봅니다.

```python
ts = pd.Series([10, 20], index=pd.to_datetime(["2026-11-02 08:00", "2026-11-02 20:00"]))
kst = ts.tz_localize("Asia/Seoul")
utc = kst.tz_convert("UTC")
print("서울:", kst.index.strftime("%Y-%m-%d %H:%M %Z").tolist())
print("UTC:", utc.index.strftime("%Y-%m-%d %H:%M %Z").tolist())
print("다시 서울:", utc.tz_convert("Asia/Seoul").index.strftime("%Y-%m-%d %H:%M %Z").tolist())
print("KST 일별 합:")
print(kst.resample("D").sum())
print("UTC 일별 합:")
print(utc.resample("D").sum())
```

```text
서울: ['2026-11-02 08:00 KST', '2026-11-02 20:00 KST']
UTC: ['2026-11-01 23:00 UTC', '2026-11-02 11:00 UTC']
다시 서울: ['2026-11-02 08:00 KST', '2026-11-02 20:00 KST']
KST 일별 합:
2026-11-02 00:00:00+09:00    30
Freq: D, dtype: int64
UTC 일별 합:
2026-11-01 00:00:00+00:00    10
2026-11-02 00:00:00+00:00    20
Freq: D, dtype: int64
```

`tz_localize("Asia/Seoul")`은 08:00·20:00에 +09:00(KST)을 붙입니다. `tz_convert("UTC")`는 같은 순간을 UTC로 표현하므로 11월 1일 23:00, 11월 2일 11:00이 됩니다. 다시 `tz_convert("Asia/Seoul")`하면 원래 시각으로 돌아옵니다.

중요한 점은 **일별 집계 경계가 시간대에 따라 달라진다**는 것입니다. KST로 일별 합계를 내면 11월 2일 30 하나, UTC로 변환한 뒤 일별 합계를 내면 11월 1일 10과 11월 2일 20으로 나뉩니다. 일별·월별 매출의 "하루"는 업무 기준 시간대(서울)로 먼저 `tz_localize()`한 뒤 `resample()`하고, 저장·서버 로그처럼 여러 시간대가 섞이는 원천은 UTC로 보관한 뒤 보여 줄 때 `tz_convert()`하는 식으로 나누면 헷갈리지 않습니다.

`tz_localize`와 `tz_convert`를 바꿔 쓰거나, naive와 aware를 비교하면 오류가 납니다. 일광절약시간(DST)이 있는 지역은 존재하지 않거나 중복되는 시각도 처리해야 합니다.

```python
for label, fn in [
    ("naive.tz_convert", lambda: ts.tz_convert("UTC")),
    ("aware.tz_localize", lambda: kst.tz_localize("Asia/Seoul")),
]:
    try:
        fn()
    except TypeError as e:
        print(label, "TypeError:", e)
try:
    ts.index[0] < kst.index[0]
except TypeError as e:
    print("naive vs aware 비교 TypeError:", e)
for text in ["2026-11-01 01:30", "2026-03-08 02:30"]:
    try:
        pd.to_datetime(text).tz_localize("America/New_York")
    except ValueError as e:
        print("DST ValueError:", e)
print("ambiguous=True:", pd.to_datetime("2026-11-01 01:30").tz_localize("America/New_York", ambiguous=True))
print("nonexistent='shift_forward':",
      pd.to_datetime("2026-03-08 02:30").tz_localize("America/New_York", nonexistent="shift_forward"))
```

```text
naive.tz_convert TypeError: Cannot convert tz-naive timestamps, use tz_localize to localize
aware.tz_localize TypeError: Already tz-aware, use tz_convert to convert.
naive vs aware 비교 TypeError: Cannot compare tz-naive and tz-aware timestamps
DST ValueError: Cannot infer dst time from 2026-11-01 01:30:00, try using the 'ambiguous' argument
DST ValueError: 2026-03-08 02:30:00 is a nonexistent time due to daylight savings time. Try using the 'nonexistent' argument.
ambiguous=True: 2026-11-01 01:30:00-04:00
nonexistent='shift_forward': 2026-03-08 03:00:00-04:00
```

- naive에 `tz_convert`: `TypeError: Cannot convert tz-naive timestamps, use tz_localize to localize` → 먼저 `tz_localize()`를 씁니다.
- aware에 `tz_localize`: `TypeError: Already tz-aware, use tz_convert to convert.` → `tz_convert()`를 씁니다.
- naive vs aware 비교: `TypeError: Cannot compare tz-naive and tz-aware timestamps`
- 뉴욕 DST 전환(2026-11-01 01:30)은 두 번 존재하는 시각이라 `ambiguous` 인수가 없으면 `ValueError`, 존재하지 않는 시각(2026-03-08 02:30)은 `nonexistent` 인수가 없으면 `ValueError`가 납니다. `ambiguous=True`(또는 False)와 `nonexistent="shift_forward"`로 처리하면 각각 `-04:00`, `03:00:00-04:00`로 해석됩니다. 한국은 DST가 없지만 해외 데이터나 UTC 변환을 다룰 때는 기억해 두면 좋습니다.

문자열에 시간대가 섞여 있으면 `pd.to_datetime(..., utc=True)`로 한 번에 UTC aware 시각으로 파싱한 뒤 `tz_convert("Asia/Seoul")`로 바꿀 수 있습니다.

## 8장. 자주 겪는 오류와 함정

앞에서 본 오류에 `resample(kind=...)`와 고정 길이 주기 제약을 더해 확인합니다.

```python
for label, fn in [
    ("resample(kind=)", lambda: sparse.resample("W", kind="period").sum()),
    ("rolling('ME')", lambda: sparse.rolling("ME").sum()),
]:
    try:
        fn()
    except (TypeError, ValueError) as e:
        print(label, "->", type(e).__name__ + ":", e)
```

```text
resample(kind=) -> TypeError: NDFrame.resample() got an unexpected keyword argument 'kind'
rolling('ME') -> ValueError: <MonthEnd> is a non-fixed frequency
```

`resample(kind="period")`는 pandas 3에서 인수 자체가 제거되어 `TypeError: NDFrame.resample() got an unexpected keyword argument 'kind'`가 납니다. `rolling("ME")`는 `ValueError: <MonthEnd> is a non-fixed frequency`입니다. 시간 창에는 `"7D"`·`"30D"`·`"24h"`처럼 고정 길이 주기만 씁니다.

| 증상·오류 메시지 | 원인 | 해결 |
|---|---|---|
| `TypeError: Only valid with DatetimeIndex...` | 날짜가 문자열 인덱스이거나 `on=` 열이 문자열 | `pd.to_datetime()` 변환 후 `set_index()` 또는 `on=` |
| `Invalid frequency: M ... Please use 'ME' instead.` | pandas 3에서 옛 별칭 제거 | `ME`·`QE`·`YE`, 시간은 `h`·`min`·`s` |
| `TypeError: ... unexpected keyword argument 'kind'` | `resample(kind=)` 제거(pandas 3) | 기간 변환은 `to_period()` 등으로 분리 |
| `ValueError: fill_method must be None; got fill_method='ffill'.` | `pct_change(fill_method=...)` | 먼저 `ffill()` 후 `pct_change()` |
| `ValueError: index values must be monotonic` | 시간 기반 `rolling("3D")`에 뒤섞인 인덱스 | `sort_index()` 먼저 |
| `ValueError: <MonthEnd> is a non-fixed frequency` | `rolling("ME")`처럼 가변 길이 주기 | `"7D"`·`"30D"`처럼 고정 길이 사용 |
| `rolling(3)` 첫 값들이 NaN | 정수 창의 `min_periods` 기본값이 창 크기 | `min_periods=1` |
| `resample("D").sum()`의 빈 날짜가 0 | 합계의 빈 그룹이 0 | 빈칸 표시는 `resample("D").asfreq()` 또는 `mean()` |
| `ValueError: cannot reindex on an axis with duplicate labels` | `asfreq()`에 중복 시각 인덱스 | `resample()`로 집계하거나 중복 제거 |
| `shift`·`diff`·`pct_change`가 며칠 치를 건너뜀 | 직전 "행" 기준 계산 | `resample("D").asfreq()`로 먼저 하루 단위 |
| `TypeError: Already tz-aware...` / `Cannot convert tz-naive...` | aware에 `tz_localize` / naive에 `tz_convert` | 상태에 맞는 메서드 사용 |
| `ValueError: Cannot infer dst time...` / `nonexistent time...` | DST 중복·부재 시각 | `ambiguous`·`nonexistent` 인수 지정 |
| `DateParseError: day is out of range for month` | 달력에 없는 날짜 문자열 | `errors="coerce"`로 `NaT` 처리 또는 데이터 수정 |
| `ValueError: time data "2026/11/02" doesn't match format "%Y-%m-%d"` | 날짜 형식과 `format` 불일치 | `format`을 실제 형식에 맞춤 또는 생략 |
| 주별 합계가 하루 밀림 | `W`의 기본 `label="right"`, `closed="right"` | `label`·`closed` 확인(주 시작 라벨은 left/left) |

## 9장. 실전 예제: 주간 매출 보고서와 일별 추세

지금까지의 기능을 합쳐 주간 매출 보고서를 만듭니다. `resample("W")`로 주별 합계·방문자·영업일을 내고, 객단가·전주 대비 변화율·4주 이동평균을 붙입니다.

```python
report = df.resample("W").agg(
    매출=("sales", "sum"),
    방문자=("visitors", "sum"),
    영업일=("sales", "count"),
)
report["객단가"] = (report["매출"] / report["방문자"]).round(0)
report["전주대비(%)"] = (report["매출"].pct_change() * 100).round(1)
report["4주이동평균"] = report["매출"].rolling(4, min_periods=1).mean().round(0)
print(report)
```

```text
                 매출   방문자  영업일    객단가  전주대비(%)     4주이동평균
date                                                     
2026-11-08   570000  1950    4  292.0      NaN   570000.0
2026-11-15  1670000  4960    5  337.0    193.0  1120000.0
2026-11-22  1335000  4150    5  322.0    -20.1  1191667.0
2026-11-29  1425000  4390    5  325.0      6.7  1250000.0
2026-12-06   570000  1880    3  303.0    -60.0  1250000.0
```

`2026-11-08` 주는 4일치라 4주 이동평균이 570,000이고, `2026-11-15` 주부터 2주·3주·4주 평균이 누적됩니다. 마지막 `2026-12-06` 주는 3일치(영업일 3)라 매출이 570,000으로 떨어지고 전주 대비 -60.0%로 보입니다. 부분 주를 다른 주와 그대로 비교하면 착시가 생기므로, **영업일 컬럼을 함께 보고 부분 주는 빼거나 일평균으로 비교**하는 것이 안전합니다.

일별 추세는 `asfreq`로 하루 축을 만든 뒤 빈 날짜를 전방 채우기하고 7일 이동평균·전일 대비를 붙여 봅니다.

```python
daily_report = pd.DataFrame({"매출": daily.ffill()})
daily_report["7일이동평균"] = daily_report["매출"].rolling("7D").mean().round(0)
daily_report["전일대비"] = daily_report["매출"].diff()
print(daily_report.loc["2026-11-09":"2026-11-15"].round(0))
```

```text
                  매출    7일이동평균      전일대비
date                                    
2026-11-09  300000.0  188571.0   90000.0
2026-11-10  180000.0  192857.0 -120000.0
2026-11-11  180000.0  197143.0       0.0
2026-11-12  260000.0  221429.0   80000.0
2026-11-13  410000.0  250000.0  150000.0
2026-11-14  520000.0  294286.0  110000.0
2026-11-15  520000.0  338571.0       0.0
```

11월 11일·15일은 채운 날이라 매출이 직전 값과 같아 전일 대비 0이 됩니다. 7일 이동평균은 188,571→338,571원으로 올라가는 흐름을 보여 줍니다. 빈 날짜를 채울지, NaN으로 두고 이동평균이 알아서 건너뛰게 할지는 보고서 목적에 따라 고르면 됩니다(`rolling("7D").mean()`은 NaN을 빼고 평균을 냅니다).

### 목적별 한 줄 요약

| 하고 싶은 일 | 코드 |
|---|---|
| 날짜 문자열을 인덱스로 | `df["date"] = pd.to_datetime(df["date"])` 후 `df.set_index("date")` |
| 주·월·분기·연 합계 | `df.resample("W").sum()` / `"ME"` / `"QE"` / `"YE"` |
| 여러 통계를 이름 붙여 집계 | `df.resample("W").agg(매출=("sales", "sum"), 영업일=("sales", "count"))` |
| 빈 날짜를 NaN으로 펼치기 | `df["sales"].asfreq("D")` 또는 `df["sales"].resample("D").asfreq()` |
| 빈 날짜를 앞 값·보간으로 채우기 | `daily.ffill()` / `daily.bfill()` / `daily.interpolate()` / `daily.ffill(limit=1)` |
| 이동평균·이동합·최댓값(날짜 기준) | `s.rolling("7D").mean()` / `.sum()` / `.max()` |
| 이동평균(행 개수 기준, 첫 값부터) | `s.rolling(3, min_periods=1).mean()` |
| 전일 대비 증감·변화율 | `daily.diff()` / `daily.pct_change()` (먼저 `asfreq("D")`) |
| 시간대 지정·변환 | `s.tz_localize("Asia/Seoul")` / `s.tz_convert("UTC")` |

### 마무리 체크리스트

1. 날짜 열은 `pd.to_datetime()` 후 `set_index()`(또는 `on=`)로 `DatetimeIndex`를 만들었는가?
2. 인덱스가 시간순(`sort_index()`)인지, 시간 창 rolling에 쓸 `DatetimeIndex`가 단조 증가인지 확인했는가?
3. pandas 3에서는 주기 별칭이 `ME`·`QE`·`YE`·`h`·`min`·`s`인지 확인했는가?
4. `W`·`ME`·`QE`·`YE`는 기본 label/closed가 right/right임을 알고, 부분 주·부분 월(영업일 수)을 구분했는가?
5. 빠진 날짜를 0(`sum`)으로 볼지 NaN(`asfreq`)으로 볼지 정하고, 채울 때는 방법과 `limit`을 기록했는가?
6. "전일 대비"를 계산하기 전에 하루 단위로 `asfreq("D")`했는가?
7. 시간대가 있는 데이터는 저장(UTC)과 표시·집계(서울) 기준을 나눴는가?

시계열 코드는 실행 환경의 pandas 버전에 따라 별칭과 기본값이 달라지므로, 오류 메시지가 알려 주는 새 이름을 그대로 따라가며 버전을 함께 적어 두는 것이 좋습니다. 오늘 정리한 예제는 모두 pandas 3.1.2에서 실행해 출력을 그대로 옮겼습니다.

```text
시계열 작업 순서

  pd.to_datetime → set_index → resample(집계) → asfreq(빈 날짜) → ffill/interpolate
                                              → rolling(이동평균)
                                              → diff/pct_change(변화율)
```
