---
layout: single
title: "[Python] openpyxl 엑셀 자동화: 서식·수식·대량 데이터 처리"
classes: wide
toc: true
categories: [Python]
tags: [파이썬 프로젝트, 파이썬, 데이터 분석]
excerpt: "매달 같은 양식의 엑셀 보고서를 손으로 만들고 있다면, openpyxl로 서식·수식·대량 데이터까지 한 번에 자동화해 보세요. 설치부터 실무 예제, 자주 겪는 오류 해결까지 정리했습니다."
---

안녕하세요! 오늘은 파이썬으로 **엑셀 보고서를 자동으로 만드는 방법**, 그중에서도 서식까지 깔끔하게 잡아주는 `openpyxl` 라이브러리를 다뤄보겠습니다.

매달 말일이 되면 같은 일을 반복하시는 분들이 많습니다. 시스템에서 CSV를 내려받고, 엑셀에 붙여넣고, 머리글에 색을 입히고, 열 너비를 하나하나 맞추고, 합계 행을 만들고, 파일명에 날짜를 붙여 저장하고… 데이터는 똑같은데 사람이 손으로 하는 일만 남아 있는 셈입니다. 이런 작업은 파이썬에게 맡기고, 우리는 **숫자를 해석하는 일**에 집중하는 편이 훨씬 낫습니다.

`pandas`의 `to_excel()`도 훌륭하지만, "회사에서 정해진 양식 그대로" 만들어야 하는 실무 보고서라면 셀 병합, 테두리, 조건부 서식, 인쇄 영역 같은 세밀한 제어가 필요합니다. 이때 `openpyxl`이 사실상 표준입니다.

---

[![CSV 원본에서 pandas 집계, openpyxl 서식, 엑셀 보고서 저장까지의 흐름](/assets/images/diagrams/openpyxl-automation-pipeline.png)](/assets/images/diagrams/openpyxl-automation-pipeline.png)

*데이터는 pandas가, 모양은 openpyxl이 맡는다. 이 분업이 자동화의 기본 구조다.*

## 🎯 1. openpyxl은 무엇이고, 언제 쓰면 좋을까?

`openpyxl`은 **`.xlsx` 파일을 읽고 쓰는 순수 파이썬 라이브러리**입니다. 마이크로소프트 엑셀이 설치되어 있지 않아도, 리눅스 서버에서도 동작합니다.

| 하고 싶은 일 | 추천 도구 |
|---|---|
| 대용량 데이터를 빠르게 계산·집계 | `pandas` |
| 정해진 양식에 서식·수식·인쇄 설정까지 | **`openpyxl`** |
| 기존 엑셀 파일의 특정 셀만 수정 | **`openpyxl`** |
| 수식 계산 결과를 파이썬에서 바로 사용 | 엑셀/LibreOffice로 한 번 저장 후 `data_only=True` |

정리하면 **"데이터 가공은 pandas, 보고서 모양은 openpyxl"** 조합이 실무에서 가장 많이 쓰입니다.

### 설치

```bash
pip install openpyxl
```

이 글을 쓰는 시점의 최신 버전은 **3.1.5**이며, 파이썬 3.8 이상에서 동작합니다. 별도로 엑셀이나 COM 자동화(`pywin32`)가 필요 없어서 윈도우든 리눅스든 맥이든 같은 코드가 돌아갑니다.

> ⚠️ `.xls`(엑셀 97-2003 형식)는 openpyxl이 다루지 못합니다. 반드시 `.xlsx`로 변환한 뒤 사용하세요.

---

## 📖 2. 기본기: 워크북 열고, 시트 다루고, 값 읽기

### ① 새 워크북 만들기

```python
from openpyxl import Workbook

wb = Workbook()                 # 기본 시트(Sheet) 하나가 자동 생성됩니다
ws = wb.active                  # 현재 활성 시트
ws.title = "요약"                # 시트 이름 변경

ws["A1"] = "매출 보고서"
ws.append(["지점", "매출", "목표"])   # 리스트를 한 줄씩 추가
ws.append(["강남", 12500000, 12000000])

wb.save("report.xlsx")
```

`ws["A1"] = 값`처럼 좌표로 쓰는 방식과, `ws.append([...])`로 행 단위로 밀어 넣는 방식 두 가지를 기억하면 대부분의 작업이 됩니다.

### ② 기존 파일 읽기

```python
from openpyxl import load_workbook

wb = load_workbook("report.xlsx")          # 기본: 수식 문자열 그대로
ws = wb["요약"]                             # 이름으로 시트 선택

print(ws["A1"].value)        # 셀 하나 읽기
print(ws.max_row, ws.max_column)   # 데이터가 있는 마지막 행/열

for row in ws.iter_rows(min_row=3, values_only=True):
    print(row)               # 튜플 형태로 한 줄씩
```

`values_only=True`는 셀 객체 대신 값만 돌려주므로, 대량 데이터를 훑을 때 훨씬 빠르고 메모리도 적게 씁니다.

### ③ 시트 추가·삭제·순서 변경

```python
ws2 = wb.create_sheet("상세", 1)   # 두 번째 위치에 새 시트 삽입
wb.move_sheet(ws2, offset=-1)      # 한 칸 앞으로 이동

del wb["상세"]                     # 삭제
wb.copy_worksheet(ws)              # 시트 복사 (값·서식 일부 복사)
```

시트 이름에는 `: \ / ? * [ ]` 문자를 쓸 수 없고, 최대 31자까지만 가능합니다. 이 규칙을 어기면 저장 시점에 예외가 납니다.

---

## 🎨 3. 서식 다루기: 보고서다운 모양 만들기

여기서부터가 openpyxl의 진짜 매력입니다. 자주 쓰는 서식 객체는 `openpyxl.styles`에 모여 있습니다.

```python
from openpyxl.styles import Font, PatternFill, Alignment, Border, Side

header_font = Font(name="맑은 고딕", size=11, bold=True, color="FFFFFF")
header_fill = PatternFill("solid", fgColor="1F4E79")
center = Alignment(horizontal="center", vertical="center")

thin = Side(style="thin", color="BFBFBF")
box = Border(left=thin, right=thin, top=thin, bottom=thin)

for cell in ws[1]:                 # 1행 전체
    cell.font = header_font
    cell.fill = header_fill
    cell.alignment = center
    cell.border = box

ws.row_dimensions[1].height = 24   # 행 높이
```

### 열 너비 자동 맞춤

openpyxl에는 엑셀의 "자동 맞춤" 기능이 없습니다. 그래서 실무에서는 **글자 수를 세어 직접 계산**하는 방식을 씁니다. 한글은 영문보다 두 배 넓게 그려지므로 가중치를 주는 것이 핵심입니다.

```python
from openpyxl.utils import get_column_letter

def autofit(ws, min_width=8, max_width=40):
    for idx, col in enumerate(ws.columns, start=1):
        width = min_width
        for cell in col:
            if cell.value is None:
                continue
            text = str(cell.value)
            # 한글 등 동아시아 문자는 폭을 2로 계산
            length = sum(2 if ord(ch) > 0x2E80 else 1 for ch in text)
            width = max(width, length + 2)
        ws.column_dimensions[get_column_letter(idx)].width = min(width, max_width)
```

`col[0].column_letter` 대신 `enumerate`와 `get_column_letter`를 쓰는 이유가 있습니다. 제목 행을 병합(`merge_cells`)한 시트에서는 첫 셀이 일반 셀이 아니라 `MergedCell`이 되어 `column_letter` 속성이 없기 때문입니다. 실제로 이 한 줄 때문에 `AttributeError`가 나는 경우가 많으니, 처음부터 인덱스로 계산하는 습관이 안전합니다.

완벽한 픽셀 단위 일치는 아니지만, 눈으로 볼 때 답답하지 않을 정도로는 충분히 맞습니다.

### 숫자·날짜 표시 형식

값은 숫자로 넣고, **표시 형식**은 `number_format`으로 지정해야 엑셀에서 정렬·계산이 정상 동작합니다.

```python
from datetime import date

ws["B2"] = 12500000
ws["B2"].number_format = "#,##0"          # 12,500,000
ws["C2"] = 0.873
ws["C2"].number_format = "0.0%"           # 87.3%
ws["D2"] = date(2026, 12, 7)
ws["D2"].number_format = "yyyy-mm-dd"
```

`"12,500,000"`처럼 문자열로 넣으면 엑셀은 이걸 **글자**로 인식합니다. SUM도 안 되고, 오른쪽 정렬도 안 됩니다. 꼭 숫자로 넣으세요.

### 틀 고정과 필터

```python
ws.freeze_panes = "A2"          # 1행을 고정
ws.auto_filter.ref = ws.dimensions   # 머리글에 필터 버튼
ws.sheet_view.showGridLines = False  # 회색 격자 숨기기 (보고서용)
```

### 조건부 서식으로 목표 미달 강조하기

```python
from openpyxl.formatting.rule import CellIsRule

red_fill = PatternFill("solid", fgColor="FFC7CE")
red_font = Font(color="9C0006")

ws.conditional_formatting.add(
    f"B2:B{ws.max_row}",
    CellIsRule(operator="lessThan", formula=["12000000"],
               fill=red_fill, font=red_font),
)
```

조건부 서식은 값이 바뀌면 엑셀이 알아서 색을 다시 칠해 주기 때문에, 매달 새로 칠하는 정적 서식보다 유지보수에 유리합니다.

---

## 🧮 4. 수식, 그리고 반드시 알아야 할 함정

수식은 `=`로 시작하는 **문자열**로 넣습니다.

```python
ws["B10"] = "=SUM(B2:B9)"
ws["C10"] = "=AVERAGE(C2:C9)"
ws["D10"] = "=IF(B10>=C10,\"달성\",\"미달\")"
```

여기서 정말 많이들 걸리는 함정이 있습니다.

> **openpyxl은 수식을 계산하지 않습니다.**
> 파일을 열어서 보면 엑셀이 계산해 주지만, 파이썬이 만든 직후의 파일 안에는 **계산 결과가 저장되어 있지 않습니다.**

그래서 아래처럼 다시 읽으면 `None`이 나옵니다.

```python
wb = load_workbook("report.xlsx", data_only=True)
print(wb["요약"]["B10"].value)   # None  ← 엑셀로 한 번 저장하기 전까지는 비어 있음
```

해결 방법은 세 가지입니다.

1. **엑셀(또는 LibreOffice)로 파일을 한 번 열어 저장**한 뒤 `data_only=True`로 읽는다. (가장 확실)
2. 파이썬에서 합계를 **직접 계산해 값으로 넣고**, 수식은 참고용으로만 둔다.
3. 서버에서 자동 계산이 필요하면 LibreOffice의 `--convert-to`로 재저장하는 방식을 쓴다.

실무 자동화에서는 **2번(파이썬이 계산 → 값 저장)** 을 가장 많이 씁니다. 수식은 사람이 파일을 열었을 때 검산할 수 있게 남겨두되, 핵심 숫자는 파이썬이 확정해 두는 방식이 안전합니다.

---

## 🏢 5. 실전 예제: 월별 매출 CSV → 서식 있는 보고서

이제 지금까지 배운 것을 한 번에 묶어 보겠습니다. `sales.csv`(지점별 매출)를 읽어서, **요약 시트 + 상세 시트** 두 장짜리 보고서를 만드는 코드입니다.

```python
import csv
from datetime import date
from openpyxl import Workbook
from openpyxl.styles import Font, PatternFill, Alignment, Border, Side
from openpyxl.formatting.rule import CellIsRule

RAW = "sales.csv"          # 지점,매출,목표 형식

# 1) 원본 데이터 읽기
rows = []
with open(RAW, newline="", encoding="utf-8-sig") as f:
    for r in csv.DictReader(f):
        rows.append({
            "branch": r["지점"],
            "revenue": int(r["매출"]),
            "goal": int(r["목표"]),
        })

total = sum(r["revenue"] for r in rows)
total_goal = sum(r["goal"] for r in rows)
rate = total / total_goal if total_goal else 0

wb = Workbook()
summary = wb.active
summary.title = "요약"

# 2) 제목 영역
summary.merge_cells("A1:D1")
title = summary["A1"]
title.value = f"{date.today():%Y년 %m월} 지점별 매출 보고서"
title.font = Font(size=16, bold=True)
title.alignment = Alignment(horizontal="center", vertical="center")
summary.row_dimensions[1].height = 32

# 3) KPI 블록 (값은 파이썬이 직접 계산)
summary["A3"] = "총매출"
summary["B3"] = total
summary["C3"] = "목표합계"
summary["D3"] = total_goal
summary["A4"] = "달성률"
summary["B4"] = rate

summary["B3"].number_format = "#,##0"
summary["D3"].number_format = "#,##0"
summary["B4"].number_format = "0.0%"

for cell in ("A3", "C3"):
    summary[cell].font = Font(bold=True)

# 4) 상세 표 (헤더)
headers = ["지점", "매출", "목표", "달성률"]
summary.append([])                 # 빈 줄
summary.append(headers)
header_row = summary.max_row

head_font = Font(bold=True, color="FFFFFF")
head_fill = PatternFill("solid", fgColor="1F4E79")
thin = Side(style="thin", color="D9D9D9")
box = Border(left=thin, right=thin, top=thin, bottom=thin)

for cell in summary[header_row]:
    cell.font = head_font
    cell.fill = head_fill
    cell.alignment = Alignment(horizontal="center")
    cell.border = box

# 5) 데이터 + 수식 (달성률은 수식으로 남겨 검산 가능하게)
first_data = header_row + 1
for r in sorted(rows, key=lambda x: x["revenue"], reverse=True):
    summary.append([r["branch"], r["revenue"], r["goal"], None])
    i = summary.max_row
    summary[f"D{i}"] = f"=IFERROR(B{i}/C{i},0)"
    summary[f"B{i}"].number_format = "#,##0"
    summary[f"C{i}"].number_format = "#,##0"
    summary[f"D{i}"].number_format = "0.0%"
    for col in "ABCD":
        summary[f"{col}{i}"].border = box

# 6) 합계 행
summary.append(["합계", total, total_goal, rate])
total_row = summary.max_row
for col in "ABCD":
    c = summary[f"{col}{total_row}"]
    c.font = Font(bold=True)
    c.fill = PatternFill("solid", fgColor="DDEBF7")
    c.border = box
summary[f"B{total_row}"].number_format = "#,##0"
summary[f"C{total_row}"].number_format = "#,##0"
summary[f"D{total_row}"].number_format = "0.0%"

# 7) 목표 미달 지점 강조 (조건부 서식)
summary.conditional_formatting.add(
    f"D{first_data}:D{total_row - 1}",
    CellIsRule(operator="lessThan", formula=["1"],
               fill=PatternFill("solid", fgColor="FFC7CE"),
               font=Font(color="9C0006")),
)

# 8) 열 너비 / 틀 고정 / 인쇄 설정
for letter, width in {"A": 14, "B": 16, "C": 16, "D": 12}.items():
    summary.column_dimensions[letter].width = width
summary.freeze_panes = f"A{first_data}"
summary.auto_filter.ref = f"A{header_row}:D{total_row - 1}"
summary.sheet_view.showGridLines = False
summary.page_setup.orientation = "landscape"
summary.page_setup.fitToWidth = 1
summary.sheet_properties.pageSetUpPr.fitToPage = True

# 9) 상세 시트: 원본 그대로 남겨 감사 추적
detail = wb.create_sheet("상세")
detail.append(["지점", "매출", "목표", "차액"])
for c in detail[1]:
    c.font = head_font
    c.fill = head_fill
for r in rows:
    detail.append([r["branch"], r["revenue"], r["goal"], r["revenue"] - r["goal"]])
detail.freeze_panes = "A2"
for letter, width in {"A": 14, "B": 16, "C": 16, "D": 16}.items():
    detail.column_dimensions[letter].width = width

# 10) 파일 저장
path = f"매출보고서_{date.today():%Y%m%d}.xlsx"
wb.save(path)
print(f"저장 완료: {path} (총매출 {total:,}원, 달성률 {rate:.1%})")
```

몇 가지 포인트만 짚어보겠습니다.

- **`merge_cells`는 병합 전에 값을 넣으면 안 됩니다.** 병합 후 좌상단 셀에 값을 넣어야 합니다.
- `sheet_properties.pageSetUpPr.fitToPage = True`를 켜야 `fitToWidth`가 실제로 적용됩니다. 이걸 빼먹어서 "인쇄하면 옆으로 넘어가요" 하는 경우가 정말 많습니다.
- 데이터를 매출 내림차순으로 정렬해 넣으면, 사람이 봤을 때 "어디가 문제인지"가 바로 보입니다.
- 상세 시트를 별도로 남겨두면 나중에 "이 숫자 어디서 나왔냐"는 질문에 원본을 그대로 보여줄 수 있습니다.

---

## 🧯 6. 자주 겪는 오류와 해결법

### ① `'MergedCell' object attribute 'value' is read-only`

병합된 영역의 **좌상단이 아닌 셀**에 값을 쓰려고 할 때 납니다.

```python
ws.merge_cells("A1:C1")
ws["B1"] = "값"        # ❌ 에러
ws["A1"] = "값"        # ✅ 병합 영역의 첫 셀에만 쓴다
```

### ② `PermissionError: [Errno 13] Permission denied`

거의 항상 **엑셀에서 그 파일을 열어둔 상태**입니다. 엑셀을 닫고 다시 실행하세요. 윈도우에서 백신이 잠깐 잡고 있는 경우도 있습니다.

### ③ `data_only=True`인데 값이 `None`

앞에서 설명한 대로, 파이썬이 만든 파일에는 수식 계산 결과가 저장되지 않습니다. 엑셀/LibreOffice로 한 번 저장하거나, 값을 직접 계산해 넣으세요.

### ④ `ValueError: Invalid character ... found in sheet title`

시트 이름에 `: \ / ? * [ ]`가 들어간 경우입니다. 공백이나 `-`로 바꾸세요. 31자 제한도 함께 확인하세요.

### ⑤ 대용량 파일에서 메모리 폭발

수십만 행을 다룰 때는 일반 모드로 열면 메모리를 크게 씁니다. 읽기만 할 때는 `read_only`, 쓰기만 할 때는 `write_only` 모드를 사용하세요.

```python
# 읽기 전용 (훨씬 가볍다, 수정 불가)
wb = load_workbook("big.xlsx", read_only=True, data_only=True)

# 쓰기 전용 (append만 가능, 저장 후 다시 열어 서식 조정)
from openpyxl import Workbook
wb = Workbook(write_only=True)
ws = wb.create_sheet("data")
for row in generator():
    ws.append(row)
wb.save("big_out.xlsx")
```

`write_only` 워크북은 셀 단위 접근이 안 되므로, 서식을 넣으려면 일반 모드로 다시 열어 작업하는 2단계 방식이 현실적입니다.

### ⑥ 로드 후 저장했더니 차트·이미지·매크로가 사라짐

openpyxl은 파일을 읽고 다시 저장할 때 **자기가 이해하지 못한 요소를 잃을 수 있습니다**. 특히 매크로가 있는 `.xlsm`은 반드시 아래처럼 여세요.

```python
wb = load_workbook("macro.xlsm", keep_vba=True)
```

차트나 복잡한 도형이 들어간 서식 파일은 "원본을 읽어서 일부 셀만 고치는" 용도로만 쓰고, 원본은 백업해 두는 것이 안전합니다.

### ⑦ 이미지를 넣고 싶은데 `ImportError`

`ws.add_image()`는 내부적으로 Pillow를 사용합니다.

```bash
pip install pillow
```

```python
from openpyxl.drawing.image import Image
img = Image("logo.png")
img.width, img.height = 120, 40
ws.add_image(img, "E2")
```

### ⑧ 날짜가 숫자로 보임

`datetime` 객체를 넣고 표시 형식을 지정하지 않으면 `45298` 같은 값으로 보일 수 있습니다. `number_format = "yyyy-mm-dd"`를 꼭 지정하세요.

---

## ✅ 7. 업무 자동화 체크리스트

보고서 자동화를 처음 도입할 때 이 순서대로 하면 시행착오가 줄어듭니다.

1. **원본은 절대 건드리지 않는다.** 원본 데이터는 `raw/` 폴더에 날짜별로 보관하고, 결과물만 새로 만든다.
2. **양식은 템플릿 파일로 고정한다.** `template.xlsx`를 `load_workbook`으로 열어 값만 채우면 서식 코드를 매번 쓰지 않아도 된다.
3. **핵심 숫자는 파이썬이 계산해 값으로 넣는다.** 수식은 검산용으로 남긴다.
4. **파일명에 날짜를 넣는다.** `보고서_202612.xlsx`처럼 덮어쓰기 사고를 막는다.
5. **매달 같은 결과가 나오는지 1회 검증한다.** 사람이 만든 기존 보고서와 총계를 비교해 보는 것이 가장 빠른 검증이다.

템플릿 방식은 특히 유용합니다. 서식이 복잡한 회사 양식이라면, 빈 양식 파일을 만들어 두고 아래처럼 값만 채우는 방식이 유지보수에 훨씬 유리합니다.

```python
from openpyxl import load_workbook

wb = load_workbook("template.xlsx")
ws = wb["요약"]
ws["B3"] = total
ws["B4"] = rate
wb.save(f"보고서_{date.today():%Y%m}.xlsx")
```

---

## 📝 마치며

오늘 다룬 내용을 정리하면 이렇습니다.

- `openpyxl`은 `.xlsx`의 **서식·수식·인쇄 설정**까지 코드로 제어하는 표준 도구입니다.
- 읽기는 `iter_rows(values_only=True)`, 쓰기는 `append()`가 기본입니다.
- 서식은 `Font`, `PatternFill`, `Border`, `Alignment`, `number_format` 다섯 가지만 익혀도 웬만한 보고서가 나옵니다.
- **가장 중요한 함정은 "openpyxl은 수식을 계산하지 않는다"** 는 점입니다. 핵심 숫자는 파이썬이 계산해 값으로 넣으세요.
- 대용량 파일은 `read_only` / `write_only` 모드로 메모리를 아낍니다.

처음에는 "엑셀에서 마우스로 하던 일을 왜 코드로 하지?" 싶으실 수 있습니다. 하지만 한 번 만들어 두면, 매달 반나절씩 쓰던 시간이 **1초**로 줄어듭니다. 그리고 그 코드는 옆자리 동료에게도 그대로 건네줄 수 있습니다.

다음 글에서는 이렇게 만든 엑셀을 **메일로 자동 발송하는 방법**(`smtplib`와 Gmail 앱 비밀번호)을 다뤄보겠습니다. 오늘도 즐거운 자동화 하세요! 😊
