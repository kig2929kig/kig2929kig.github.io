---
layout: single
title: "pandas 결측치 확인·삭제·채우기"
excerpt: "isna로 결측치를 세고 dropna·fillna·ffill로 처리한 뒤 중복 행과 자료형까지 점검하는 판다스 전처리 순서를 예제 출력과 함께 정리했습니다."
classes: wide
toc: true
date: 2026-12-12 09:06:00 +0900
categories: [Python]
tags: [파이썬, 데이터 분석, 트러블슈팅]
---

> **한눈에 보기**
> 1. **확인**은 `df.isna().sum()`과 `df.isna().mean()`으로 합니다. 개수와 비율을 같이 봐야 지울지 채울지 판단이 됩니다.
> 2. **삭제**는 `df.dropna(subset=["열이름"])`처럼 기준 열을 정해서 합니다. `df.dropna()`만 쓰면 한 칸만 비어도 행이 통째로 사라집니다.
> 3. **채우기**는 `df["열"].fillna(값)`, 앞 값으로 채우기는 `df["열"].ffill()`, 숫자 사이 채우기는 `df["열"].interpolate()`입니다.
> 4. 순서는 **중복 제거 → 자료형 정리 → 결측치 처리**가 안전합니다. 빈 문자열과 숫자 아닌 값이 남아 있으면 `dropna()`가 아무것도 지우지 않기 때문입니다.

```text
전처리 순서 (이 순서를 지키면 나중에 계산이 조용히 틀어지지 않습니다)

  원본 그대로 보관(copy)
        │
        ▼
  ① 빈 문자열 '' → NA 로 통일
        │
        ▼
  ② 중복 행 제거 (duplicated / drop_duplicates)
        │
        ▼
  ③ 자료형 변환 (to_numeric / to_datetime / astype)
        │
        ▼
  ④ 결측치 처리 (dropna 또는 fillna / ffill / interpolate)
        │
        ▼
  ⑤ 결과 검증 (isna().sum() 이 0인지, 행 수가 몇 개 남았는지)
```

안녕하세요! 오늘은 pandas로 데이터를 받았을 때 가장 먼저, 그리고 가장 자주 하게 되는 일인 **결측치(빈칸) 처리**를 정리해 보겠습니다.

엑셀에서 넘어온 표, 공공데이터 CSV, 크롤링한 결과, API 응답 JSON — 어느 쪽이든 데이터에는 빈칸이 섞여 있습니다. 문제는 이 빈칸이 **오류를 내지 않고 조용히 계산을 틀리게 만든다**는 점입니다.

```python
print(df["점수"].mean())    # 85.25
print(df["점수"].count())   # 4
print(len(df))              # 6
```

6명짜리 표인데 `mean()`은 **4명만 더해서 나눈 값**을 돌려줍니다. pandas가 결측치를 자동으로 건너뛰기(skipna) 때문입니다. 이걸 모르고 보고서에 "평균 85.25점(6명)"이라고 적으면 그 순간부터 숫자가 틀린 것입니다. 그래서 결측치는 **지우거나 채우기 전에, 먼저 세어 봐야** 합니다.

이 글은 아래 순서로 진행합니다. 중간중간 나오는 출력 결과는 모두 실제로 실행한 화면을 그대로 옮겼습니다.

## 이 글의 실습 환경

- 파이썬 3.12.16, **pandas 3.1.2** (리눅스)
- 설치: `pip install pandas`

pandas는 2026년 1월 **3.0**이 나오면서 동작이 몇 가지 바뀌었습니다. 이 글에서 꼭 기억해야 할 변화가 두 개 있습니다.

| 바뀐 것 | 내용 | 이 글에서의 영향 |
|---|---|---|
| 문자열 열의 기본 타입 | 예전에는 `object`였는데, 3.0부터 `str` 타입이 기본입니다 | `df.dtypes`에 `str`이 보이면 정상입니다 |
| Copy-on-Write 기본 적용 | 인덱싱 결과는 항상 복사본처럼 동작합니다 | 예전에 통하던 `df[mask]["열"] = 값` 이 **아무것도 바꾸지 않습니다** |

두 번째 항목은 8장에서 실제로 재현해 보겠습니다. pandas 2.x를 쓰고 있다면 출력의 `str`이 `object`로 보일 수 있는데, 결측치 처리 방법 자체는 같습니다.

## 1장. 예제 데이터 만들기

직원 6명 표를 하나 만듭니다. 일부러 여러 종류의 빈칸을 섞었습니다.

```python
import pandas as pd

df = pd.DataFrame({
    "이름": ["김철수", "이영희", "박민수", "최지우", "정하늘", "김철수"],
    "부서": ["개발", "영업", None, "개발", "인사", "개발"],
    "점수": [88, None, 74, 91, None, 88],
    "가입일": ["2024-01-05", "2024-03-11", "", "2025-02-28", "2024-11-30", "2024-01-05"],
})
print(df)
```

```text
    이름   부서    점수         가입일
0  김철수   개발  88.0  2024-01-05
1  이영희   영업   NaN  2024-03-11
2  박민수  NaN  74.0
3  최지우   개발  91.0  2025-02-28
4  정하늘   인사   NaN  2024-11-30
5  김철수   개발  88.0  2024-01-05
```

여기에 이미 함정이 세 개 숨어 있습니다.

- `부서`의 빈칸은 `None`, `점수`의 빈칸은 `None`(숫자 열이라 `NaN`으로 표시), `가입일`의 빈칸은 **빈 문자열 `""`** 입니다.
- 5번 행(김철수)은 0번 행과 **완전히 똑같습니다**. 즉 중복 행입니다.
- `점수`가 `88.0`처럼 소수로 보이는 이유는, 빈칸(`NaN`)이 섞이면 정수 열이 실수 열로 바뀌기 때문입니다.

## 2장. 먼저 확인하기: isna, 개수와 비율

```python
print(df.dtypes)
print(df.isna().sum())
print(df.isna().mean().round(2))
```

```text
이름         str
부서         str
점수     float64
가입일        str
dtype: object
이름     0
부서     1
점수     2
가입일    0
dtype: int64
이름    0.00
부서    0.17
점수    0.33
가입일    0.00
dtype: float64
```

읽는 법은 간단합니다.

- `isna().sum()`은 **개수**입니다. `점수`에 빈칸이 2개, `부서`에 1개 있습니다.
- `isna().mean()`은 **비율**입니다. `True`를 1, `False`를 0으로 보고 평균을 내기 때문에 `2 ÷ 6 = 0.33`이 나옵니다.

판단 기준은 대략 이렇게 잡으면 실무에서 크게 어긋나지 않습니다.

| 결측 비율 | 보통 하는 처리 | 이유 |
|---|---|---|
| 1% 미만 | 그 행을 삭제 | 몇 개 안 되니 버리는 쪽이 깔끔합니다 |
| 1~10% | 중요 열이면 채우기, 아니면 삭제 | 채울 근거(평균·중앙값·직전 값)가 있는지로 갈립니다 |
| 10~50% | 채우되 "채웠다"는 표시를 남기기 | 원래 비어 있던 값과 채운 값이 섞이면 분석이 흐려집니다 |
| 50% 초과 | 열 자체를 버리는 것을 검토 | 남은 정보보다 추측이 많아집니다 |

`info()`로 한 번에 보는 방법도 있습니다. 행 수와 열별 non-null 개수를 같이 보여 줍니다.

```python
df.info()
```

```text
<class 'pandas.DataFrame'>
RangeIndex: 6 entries, 0 to 5
Data columns (total 4 columns):
 #   Column  Non-Null Count  Dtype
---  ------  --------------  -----
 0   이름      6 non-null      str
 1   부서      5 non-null      str
 2   점수      4 non-null      float64
 3   가입일     6 non-null      str
dtypes: float64(1), str(3)
memory usage: 324.0 bytes
```

여기서 **`가입일`이 6 non-null**이라는 부분이 3장의 주제입니다.

## 3장. 빈 문자열은 결측치가 아니다

`가입일`을 보면 2번 행이 눈으로는 비어 있는데 `isna()`는 0개라고 답합니다.

```python
print(df["가입일"].isna().sum())
print(df["가입일"].tolist())
```

```text
0
['2024-01-05', '2024-03-11', '', '2025-02-28', '2024-11-30', '2024-01-05']
```

`None`이나 `NaN`이 아니라 **길이 0인 문자열**이라서 그렇습니다. 이 상태로 `dropna()`를 하면 아무 일도 일어나지 않고, `to_datetime()`을 하면 `NaT`가 되어 뒤늦게 문제가 드러납니다.

가장 먼저 할 일은 빈 문자열을 `NA`로 통일하는 것입니다.

```python
df["가입일"] = df["가입일"].replace("", pd.NA)
print(df["가입일"].dtype)
print(df["가입일"].isna().sum())
```

```text
str
1
```

이제 1개로 제대로 셉니다. 공백만 있는 값(`"   "`)까지 잡으려면 아래처럼 씁니다.

```python
df["가입일"] = df["가입일"].str.strip().replace("", pd.NA)
```

### CSV를 읽을 때는 다릅니다

`read_csv()`는 기본 설정에서 **빈칸을 알아서 NaN으로 읽습니다.** 아래 CSV(`extra.csv`)를 읽어 보면

```text
이름,부서,점수,가입일
김철수,개발,88,2024-01-05
이영희,영업,,2024-03-11
박민수,,74,
```

```python
t = pd.read_csv("extra.csv")
print(t)
print(t.isna().sum().tolist())
```

```text
    이름   부서    점수         가입일
0  김철수   개발  88.0  2024-01-05
1  이영희   영업   NaN  2024-03-11
2  박민수  NaN  74.0         NaN
[0, 1, 1, 1]
```

빈칸이 전부 NaN으로 들어왔습니다. 반대로 **빈칸을 빈 문자열로 살리고 싶다면**(예: "미입력"과 "해당 없음"을 구분해야 할 때) `keep_default_na=False`를 씁니다.

```python
t3 = pd.read_csv("extra.csv", keep_default_na=False)
print(t3.isna().sum().tolist())
```

```text
[0, 0, 0, 0]
```

정리하면 이렇습니다.

- **CSV·엑셀 파일에서 읽은 데이터**는 대부분 자동으로 NaN이 됩니다.
- **이미 메모리에 있는 데이터**(직접 만든 dict, API 응답, 크롤링 결과, 엑셀 셀 서식이 남은 값)는 `""`가 그대로 남아 있을 수 있습니다. 3장 맨 앞의 `replace("", pd.NA)`를 습관처럼 넣으면 안전합니다.

## 4장. 삭제하기: dropna

가장 단순한 방법은 빈칸이 있는 행을 지우는 것입니다.

```python
print(df.dropna())
print(df.dropna(subset=["점수"]))
```

```text
    이름  부서    점수         가입일
0  김철수  개발  88.0  2024-01-05
3  최지우  개발  91.0  2025-02-28
5  김철수  개발  88.0  2024-01-05
    이름   부서    점수         가입일
0  김철수   개발  88.0  2024-01-05
2  박민수  NaN  74.0         NaN
3  최지우   개발  91.0  2025-02-28
5  김철수   개발  88.0  2024-01-05
```

차이가 분명합니다.

- `df.dropna()`는 **한 칸이라도 비면 행을 버립니다.** 6행이 3행이 되었습니다.
- `df.dropna(subset=["점수"])`는 **점수만 보고** 판단합니다. 4행이 남았고, 부서가 비어 있는 박민수 행은 살아 있습니다.

"이 분석에 꼭 필요한 열"을 `subset`에 넣는 것이 핵심입니다. 주요 옵션은 네 가지입니다.

| 옵션 | 뜻 | 예 |
|---|---|---|
| `how="any"` (기본) | 지정한 열 중 **하나라도** 비면 삭제 | 대부분의 경우 |
| `how="all"` | 지정한 열이 **전부** 비어야 삭제 | 빈 줄만 제거할 때 |
| `thresh=n` | 비어 있지 않은 값이 **n개 미만**이면 삭제 | "최소 3개 열은 채워진 행만" |
| `subset=[...]` | 판단 기준 열을 한정 | 거의 항상 같이 씁니다 |

`thresh`는 행 단위 품질 기준을 걸 때 편합니다.

```python
print(df.dropna(thresh=3).shape, df.shape)
print(df.loc[:, df.isna().mean() < 0.5].columns.tolist())
```

```text
(5, 4) (6, 4)
['이름', '부서', '점수', '가입일']
```

`thresh=3`은 "값이 3개 이상 있는 행만 남긴다"는 뜻입니다. 박민수 행은 값이 2개(이름·점수)뿐이라 빠져서 5행이 되었습니다. 두 번째 줄은 **비율 기준으로 열을 고르는** 패턴입니다. 지금은 결측 비율이 모두 0.5 미만이라 4개 열이 전부 남았지만, 실제 데이터에서 "절반 이상 비어 있는 열은 버린다"를 적용할 때 이 한 줄을 씁니다.

열을 통째로 지우는 옵션도 있습니다. `axis=1`은 "행이 아니라 열을 기준으로"라는 뜻입니다.

```python
print(df.dropna(axis=1, how="all").columns.tolist())
```

```text
['이름', '부서', '점수', '가입일']
```

이번 예제에는 전부 비어 있는 열이 없어서 그대로입니다. `axis=1`을 쓸 때 `how="any"`를 함께 쓰면 **한 칸만 비어도 그 열이 사라지니** 꼭 `how="all"`이나 `thresh`를 같이 지정하세요.

### 삭제 전에 꼭 기억할 두 가지

1. **`dropna()`는 원본을 바꾸지 않습니다.** 결과를 반환할 뿐입니다. `df = df.dropna()`처럼 받아야 반영됩니다.
2. **삭제한 행은 되돌릴 수 없습니다.** 실무에서는 `df_clean = df.dropna(...)`처럼 새 이름으로 받고, 원본 `df`는 남겨 두는 편이 안전합니다. 나중에 "몇 행을 버렸는지" 보고해야 할 때 원본이 있어야 합니다.

```python
before = len(df)
df_clean = df.dropna(subset=["점수"])
print(f"{before}행 → {len(df_clean)}행 (삭제 {before - len(df_clean)}행)")
```

```text
6행 → 4행 (삭제 2행)
```

## 5장. 채우기: fillna, ffill, interpolate

행을 버리기 아까울 때는 값을 채웁니다. 채우는 값에 따라 결과가 전혀 달라지므로 **왜 그 값인지 설명할 수 있어야** 합니다.

```python
print(df["점수"].fillna(0).tolist())
print(df["점수"].fillna(df["점수"].mean()).round(2).tolist())
print(df["부서"].fillna("미지정").tolist())
```

```text
[88.0, 0.0, 74.0, 91.0, 0.0, 88.0]
[88.0, 85.25, 74.0, 91.0, 85.25, 88.0]
['개발', '영업', '미지정', '개발', '인사', '개발']
```

- `fillna(0)`: 빈칸을 0으로. **"0점"과 "점수 없음"이 섞이는** 위험이 있습니다. 점수 합계를 내는 용도라면 0이 맞고, 평균을 내는 용도라면 0은 평균을 끌어내립니다.
- `fillna(mean())`: 평균 85.25로 채웁니다. 평균은 이상값(아주 큰 값 하나)에 흔들리기 쉬우니, 그런 데이터에는 `median()`이 낫습니다.
- `fillna("미지정")`: 문자열 열은 이렇게 **새 범주**로 채우는 것이 일반적입니다. 나중에 `value_counts()`로 "미지정이 몇 건인지" 확인할 수 있어서 오히려 정보가 됩니다.

열마다 다른 값으로 한 번에 채우려면 딕셔너리를 넘깁니다.

```python
print(df.fillna({"부서": "미지정", "점수": 0}))
```

```text
    이름   부서    점수         가입일
0  김철수   개발  88.0  2024-01-05
1  이영희   영업   0.0  2024-03-11
2  박민수  미지정  74.0        NaT
3  최지우   개발  91.0  2025-02-28
4  정하늘   인사   0.0  2024-11-30
5  김철수   개발  88.0  2024-01-05
```

### 직전 값으로 채우기: ffill, bfill

시계열 데이터(주가, 센서 값, 재고)는 평균보다 **직전 값**이 자연스럽습니다. 주의할 점은, 예전 코드에서 쓰던 `fillna(method="ffill")`이 **pandas 3에서 완전히 제거**되었다는 것입니다.

```python
df["부서"].fillna(method="ffill")
```

```text
TypeError: NDFrame.fillna() got an unexpected keyword argument 'method'
```

대신 `ffill()`을 씁니다.

```python
print(df["부서"].ffill().tolist())
print(df["부서"].bfill().tolist())
```

```text
['개발', '영업', '영업', '개발', '인사', '개발']
['개발', '영업', '개발', '개발', '인사', '개발']
```

`ffill()`은 위에서 아래로(앞 값으로), `bfill()`은 아래에서 위로(뒤 값으로) 채웁니다. 박민수 행이 각각 `영업`, `개발`로 채워진 것을 보면 차이가 바로 보입니다. 표의 정렬 순서에 따라 결과가 달라지므로, 시계열이면 **날짜로 정렬한 뒤** `ffill()`을 쓰세요.

```python
df = df.sort_values("가입일").ffill()   # 정렬 후 앞 값으로 채우기
```

### 숫자 사이를 계산해서 채우기: interpolate

```python
print(df["점수"].interpolate().round(2).tolist())
```

```text
[88.0, 81.0, 74.0, 91.0, 89.5, 88.0]
```

이영희(1번)의 점수는 88과 74 사이의 **81.0**, 정하늘(4번)은 91과 88 사이의 **89.5**가 되었습니다. 시간에 따라 완만하게 변하는 값(온도, 체중, 잔고)에는 잘 맞고, 순간적으로 튀는 값(하루 판매량)에는 맞지 않습니다.

### 그룹별 평균으로 채우기

같은 부서 안에서 평균을 내서 채우면 더 그럴듯합니다. `transform("mean")`은 그룹 평균을 **원래 행 수만큼** 돌려주기 때문에 `fillna()`와 바로 맞물립니다.

```python
df["점수_보정"] = df["점수"].fillna(df.groupby("부서")["점수"].transform("mean"))
print(df[["부서", "점수", "점수_보정"]])
```

```text
    부서    점수  점수_보정
0   개발  88.0   88.0
1   영업   NaN    NaN
2  NaN  74.0   74.0
3   개발  91.0   91.0
4   인사   NaN    NaN
5   개발  88.0   88.0
```

**영업과 인사는 채워지지 않았습니다.** 그 부서에 속한 행이 1개뿐이고 그 1개가 빈칸이라, 그룹 평균 자체가 NaN이기 때문입니다. 그룹별 채우기는 "그룹 안에 값이 2개 이상 있는지"를 먼저 확인해야 한다는 것을 보여 주는 예입니다.

### 채우는 값의 타입이 다르면 경고가 납니다

숫자 열에 문자열을 채우면 열 전체가 `object`로 바뀌면서 경고가 나옵니다.

```python
import warnings
warnings.simplefilter("always")

결과 = df["점수"].fillna("없음")
print(결과.dtype)
print(결과.tolist())
```

```text
object
[88.0, '없음', 74.0, 91.0, '없음', 88.0]
```

```text
Pandas4Warning: 'str' is not supported as a fill value for float64 dtype.
In a future version, calling fillna with an incompatible value will raise.
Explicitly cast to a common dtype before filling.
```

지금은 `object` 열이 되면서 통과하지만, **다음 버전에서는 오류가 됩니다.** 숫자 열에는 숫자를, 문자열 열에는 문자열을 채우세요. 정수 열의 빈칸을 정수로 유지하고 싶다면 7장의 `Int64`(대문자) 타입을 씁니다.

## 6장. 중복 행 정리: duplicated, drop_duplicates

결측치를 채우기 전에 중복부터 지우는 것이 좋습니다. 같은 행이 두 번 있으면 평균도 두 번 반영되기 때문입니다.

```python
print(df.duplicated().sum())
print(df.drop_duplicates(subset=["이름"], keep="last")[["이름", "부서", "점수"]])
```

```text
1
    이름   부서    점수
1  이영희   영업   NaN
2  박민수  NaN  74.0
3  최지우   개발  91.0
4  정하늘   인사   NaN
5  김철수   개발  88.0
```

- `duplicated()`는 **모든 열이 똑같은 행**을 `True`로 표시합니다. 마지막 6번 행이 0번 행과 같아서 1건이 나왔습니다.
- `drop_duplicates(subset=["이름"])`은 이름만 보고 중복을 판단합니다. 같은 사람이 두 번 등록된 경우(가입 경로만 다르게 들어온 경우 등)에 쓰는 방식이고, `keep="last"`로 **가장 최근 행을 남겼습니다.**

`keep` 옵션은 세 가지입니다.

| 값 | 남기는 행 |
|---|---|
| `"first"` (기본) | 처음 나온 행 |
| `"last"` | 마지막에 나온 행 |
| `False` | 중복인 행을 **전부** 삭제 (한 건도 남기지 않음) |

`keep=False`는 "중복 자체가 문제인 데이터"(예: 같은 계측값이 두 번 기록됨)를 통째로 걸러낼 때 씁니다. 실수로 쓰면 데이터가 절반으로 줄 수 있으니, 실행 전에 `df.duplicated(keep=False).sum()`으로 몇 건인지 먼저 확인하세요.

## 7장. 자료형까지 같이 정리하기

`dropna()`가 안 먹히는 두 번째 이유는 **자료형**입니다. 숫자 열에 `"결측"`, `"-"`, `" 91 "` 같은 값이 섞여 있으면 pandas는 그 열을 문자열로 읽습니다. 문자열 열에서는 `mean()`도 `interpolate()`도 제대로 동작하지 않습니다.

```python
점수 = pd.Series(["88", "결측", "74", " 91 "])
print(pd.to_numeric(점수, errors="coerce").tolist())
print(pd.to_datetime(df["가입일"], errors="coerce").dt.strftime("%Y-%m-%d").tolist())
```

```text
[88.0, nan, 74.0, 91.0]
['2024-01-05', '2024-03-11', nan, '2025-02-28', '2024-11-30', '2024-01-05']
```

`errors="coerce"`는 **변환에 실패한 값을 NaN으로 바꿉니다.** 이 옵션이 없으면 아래처럼 예외가 나면서 멈춥니다.

```text
ValueError: Unable to parse string '결측' at position 1
```

`errors="coerce"`를 쓰면 앞뒤 공백(`" 91 "`)도 자동으로 처리되어 91.0이 됩니다. 다만 **조용히 NaN으로 바뀐 값을 반드시 세어 봐야** 합니다. `to_numeric` 전후의 결측 개수를 비교하면 "몇 건이 변환 실패였는지" 알 수 있습니다.

```python
전 = 점수.isna().sum()
후 = pd.to_numeric(점수, errors="coerce").isna().sum()
print(f"원래 빈칸 {전}건 → 변환 후 {후}건 (실패 {후 - 전}건)")
```

```text
원래 빈칸 0건 → 변환 후 1건 (실패 1건)
```

### 정수 열의 빈칸: astype(int)는 실패합니다

점수가 소수로 보이는 게 싫어서 정수로 바꾸면 오류가 납니다.

```python
try:
    print(df["점수"].astype(int))
except Exception as e:
    print(type(e).__name__ + ":", e)
print(df["점수"].astype("Int64").tolist())
```

```text
IntCastingNaNError: Cannot convert non-finite values (NA or inf) to integer. Replace or remove non-finite values or cast to an integer type that supports these values (e.g. 'Int64')
[88, <NA>, 74, 91, <NA>, 88]
```

빈칸을 **지우지 않고 정수로 유지하는 방법**은 대문자 `"Int64"`(pandas 확장 타입)입니다. 빈칸이 `<NA>`로 남고, 나머지는 소수점 없이 표시됩니다. 소문자 `int64`는 빈칸을 담을 수 없어서 오류가 나는 것입니다.

### 문자열 열의 공백·대소문자 정리

`부서` 값이 `" 개발 "`과 `"개발"`로 섞이면 서로 다른 범주로 집계됩니다. 이때는 `.str` 접근자로 정리합니다.

```python
원본부서 = pd.Series([" 개발 ", "개발", "IT", "it", None])
print(원본부서.str.strip().str.upper().tolist())
```

```text
['개발', '개발', 'IT', 'IT', nan]
```

`str.strip()`으로 앞뒤 공백을 지우고 `str.upper()`로 대문자로 통일했습니다. 이 작업은 `dropna()`보다 **먼저** 해야 합니다. 공백만 있는 값은 NaN이 아니라서 나중에 지워지지 않기 때문입니다.

## 8장. pandas 3에서 조용히 실패하는 코드

예전 pandas에서도 위험했고, 이제는 **아예 동작하지 않는** 패턴입니다. 결측치를 채울 때 가장 많이 걸리는 함정입니다.

```python
빈점수 = df["점수"].isna()
df[빈점수]["점수"] = 0
print(df["점수"].tolist())
```

```text
[88.0, nan, 74.0, 91.0, nan, 88.0]
ChainedAssignmentError: A value is being set on a copy of a DataFrame or Series through chained assignment.
Such chained assignment never works to update the original DataFrame or Series, because the intermediate
object on which we are setting values always behaves as a copy (due to Copy-on-Write).
Try using '.loc[row_indexer, col_indexer] = value' instead, to perform the assignment in a single step.
```

`df[빈점수]`가 **복사본**을 만들고, 그 복사본의 `"점수"`에 0을 넣은 것입니다. 원본 `df`는 그대로입니다. 오류 문구가 알려 주는 대로 `.loc`로 한 번에 지정해야 합니다.

```python
보정본 = df.copy()
보정본.loc[보정본["점수"].isna(), "점수"] = 0
print(보정본["점수"].tolist())
```

```text
[88.0, 0.0, 74.0, 91.0, 0.0, 88.0]
```

`inplace=True`도 같은 이유로 위험합니다. 열 하나를 잘라낸 결과에 `inplace=True`를 붙이면 경고가 나고 아무것도 바뀌지 않습니다.

```python
사본 = df.copy()
사본.loc[:, "점수"].fillna(0, inplace=True)
```

```text
ChainedAssignmentError: A value is being set on a copy of a DataFrame or Series through chained assignment...
```

결론은 하나입니다. **`inplace=True` 대신 결과를 다시 받으세요.**

```python
df["점수"] = df["점수"].fillna(0)   # 이 형태를 습관으로
```

## 9장. 실무용 정리 함수로 묶기

지금까지의 순서를 함수 하나로 묶으면 매번 같은 실수를 피할 수 있습니다.

```python
import pandas as pd

원본 = pd.DataFrame({
    "이름": ["김철수", "이영희", "박민수", "최지우", "정하늘", "김철수"],
    "부서": ["개발", "영업", None, "개발", "인사", "개발"],
    "점수": [88, None, 74, 91, None, 88],
    "가입일": ["2024-01-05", "2024-03-11", "", "2025-02-28", "2024-11-30", "2024-01-05"],
})


def clean(df):
    df = df.copy()
    df = df.replace("", pd.NA)
    df = df.drop_duplicates(subset=["이름", "가입일"])
    df["가입일"] = pd.to_datetime(df["가입일"], errors="coerce")
    df["점수"] = pd.to_numeric(df["점수"], errors="coerce")
    df["부서"] = df["부서"].fillna("미지정")
    df["점수"] = df["점수"].fillna(df["점수"].median())
    return df


정리본 = clean(원본)
print(정리본)
print(정리본.isna().sum().sum())
```

```text
    이름   부서    점수        가입일
0  김철수   개발  88.0 2024-01-05
1  이영희   영업  88.0 2024-03-11
2  박민수  미지정  74.0        NaT
3  최지우   개발  91.0 2025-02-28
4  정하늘   인사  88.0 2024-11-30
1
```

각 줄의 역할은 이렇습니다.

1. `df.copy()` — 원본 보호. 함수 안에서 원본을 건드리지 않습니다.
2. `replace("", pd.NA)` — 빈 문자열을 결측치로 통일.
3. `drop_duplicates(subset=["이름", "가입일"])` — 같은 사람이 같은 날 두 번 들어온 행 제거.
4. `to_datetime(errors="coerce")` — 날짜 형식 통일. 실패는 `NaT`.
5. `to_numeric(errors="coerce")` — 숫자 열 확보.
6. `fillna("미지정")` — 문자열은 새 범주로.
7. `fillna(median())` — 숫자는 중앙값으로. **(88+74+91+88)의 중앙값 = 88.0** 이라서 두 빈칸이 모두 88.0이 되었습니다.

마지막 `isna().sum().sum()`이 **1**인 것은 박민수의 가입일이 `NaT`로 남았기 때문입니다. 날짜는 함부로 채우면 "가입한 적 없는 사람"이 만들어지므로, **비워 두고 따로 처리하는 편이 정직합니다.** 이렇게 "무엇을 채우고 무엇을 남길지"를 함수 안에서 결정해 두면 보고할 때 설명하기 쉬워집니다.

## 자주 겪는 오류 정리

| 증상 | 원인 | 해결 |
|---|---|---|
| `isna().sum()`이 0인데 화면에는 빈칸이 보임 | 빈 문자열 `""` 또는 공백 | `replace("", pd.NA)`, `str.strip()` |
| `dropna()` 후 행이 너무 많이 사라짐 | 기본값이 `how="any"` (한 칸만 비어도 삭제) | `subset=[...]`, `thresh=n` |
| `ValueError: Unable to parse string ...` | 숫자 열에 문자열이 섞임 | `to_numeric(errors="coerce")` |
| `IntCastingNaNError: Cannot convert non-finite values ...` | 빈칸이 있는데 `astype(int)` | `astype("Int64")` 또는 빈칸 처리 후 변환 |
| `TypeError: ... unexpected keyword argument 'method'` | `fillna(method="ffill")` (pandas 3에서 제거) | `ffill()` / `bfill()` |
| `ChainedAssignmentError` + 값이 안 바뀜 | `df[mask]["열"] = 값` | `df.loc[mask, "열"] = 값` |
| `Pandas4Warning: 'str' is not supported as a fill value` | 숫자 열에 문자열을 채움 | 같은 타입으로 채우거나 `astype(object)` |
| 그룹별 채우기가 안 됨 | 그룹 안 값이 전부 빈칸 | 그룹 평균이 NaN인지 확인 후 전체 평균·중앙값으로 |

## 마무리: 순서만 지키면 됩니다

오늘 내용을 한 줄씩 정리하면 이렇습니다.

1. **확인**: `df.isna().sum()`, `df.isna().mean()`으로 개수와 비율을 같이 본다.
2. **통일**: `replace("", pd.NA)`로 빈 문자열을 결측치로 바꾼다. `str.strip()`으로 공백도 정리한다.
3. **중복**: `drop_duplicates()`로 같은 행을 먼저 정리한다.
4. **자료형**: `to_numeric(errors="coerce")`, `to_datetime(errors="coerce")`로 숫자·날짜 열을 확보하고, 변환 실패 건수를 센다.
5. **처리**: 기준 열을 정해 `dropna(subset=[...])`로 지우거나, 근거가 있는 값으로 `fillna`·`ffill`·`interpolate` 한다.
6. **검증**: 마지막에 `isna().sum()`과 행 수를 다시 확인하고, 몇 행을 지웠는지 기록한다.

결측치 처리는 "빈칸을 없애는 일"이 아니라 **"빈칸에 대해 어떤 결정을 했는지 남기는 일"** 입니다. 지운 행 수, 채운 값, 채우지 않고 남긴 열 — 이 세 가지만 기록해 두면 나중에 같은 데이터를 다시 볼 때도, 다른 사람에게 설명할 때도 흔들리지 않습니다.

pandas 기초부터 다시 보고 싶다면 아래 글에서 이어서 볼 수 있습니다.

- [pandas 기초 1: Series와 DataFrame 만들기](https://kig2929kig.github.io/python/pandas1/)
- [pandas 기초 2: 타이타닉 데이터 불러오기와 결측치 확인](https://kig2929kig.github.io/python/pandas2/)
- [openpyxl 엑셀 자동화: 서식·수식·대량 데이터 처리](https://kig2929kig.github.io/python/python-excel-automation/)

정리한 데이터를 엑셀로 내보내는 작업은 openpyxl 글로, 웹 API로 받은 JSON을 다루는 이야기는 FastAPI 글로 이어집니다. 오늘 글이 도움이 되었다면 같은 카테고리의 다른 글도 함께 보세요.
