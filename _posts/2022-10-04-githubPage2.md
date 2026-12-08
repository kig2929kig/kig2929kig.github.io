---
layout: single
title: "깃허브 페이지 만들기 2: 상단 메뉴와 페이지 추가"
excerpt: "깃허브 페이지 상단 메뉴를 내 마음대로 구성합니다. _data/navigation.yml을 고치고 _pages 폴더에 About·Tag·Category 페이지를 만드는 과정을 정리했습니다."
classes: wide
toc : true
toc_sticky : true
categories: ["블로그 & DevOps"]
tags: [깃허브 블로그, 블로그 운영]
redirect_from: ["/깃허브 페이지 만들기/githubPage2/"]
---

안녕하세요! [깃허브 페이지 만들기(1)](https://kig2929kig.github.io/%EB%B8%94%EB%A1%9C%EA%B7%B8%20&%20devops/githubPage1/)에서 블로그를 띄웠다면, 이제 화면 위쪽의 **메뉴**를 정리할 차례입니다.

메뉴는 보기보다 단순한 구조입니다. **어떤 칸을 보여 줄지**(`_data/navigation.yml`)와, **그 칸을 눌렀을 때 나올 내용**(`_pages` 폴더의 파일)을 각각 정하면 끝입니다. 이 글에서는 About, Tag, Category 세 메뉴를 차례로 붙여 봅니다.

---

## 🧩 1. 메뉴는 두 개의 파일로 결정된다

| 역할 | 파일 | 하는 일 |
| --- | --- | --- |
| 메뉴 칸 정의 | `_data/navigation.yml` | 메뉴 이름과 주소를 나열 |
| 메뉴의 내용 | `_pages/*.md` | 눌렀을 때 보일 페이지 |

즉 `navigation.yml`에 "About, 주소는 /about/"이라고 적고, `_pages/about.md`에 `permalink: /about/`을 넣으면 둘이 연결됩니다. 두 주소가 어긋나면 메뉴를 눌렀을 때 404가 납니다. 이것이 가장 흔한 실수입니다.

> 📁 `_pages` 폴더가 없다면 먼저 만들어 주세요. Jekyll이 이 폴더의 문서들을 페이지로 인식합니다.

## 👤 2. About 페이지 만들기

먼저 `_data/navigation.yml`을 열어 `main:` 아래에 About 항목을 넣습니다.

```yaml
# main links
main:
  - title: "About"
    url: /about/
```

![image](https://user-images.githubusercontent.com/47412229/193764827-fa333cb2-02d0-481e-9680-569fd6e3d48a.png)

그다음 `_pages` 폴더에 `about.md`를 만들어 아래처럼 씁니다.

```yaml
---
title: "About"
layout: single
permalink: /about/
---

이 블로그를 소개하는 글을 여기에 적습니다.
```

`permalink`가 `/about/`인지 꼭 확인하세요. `navigation.yml`의 `url`과 같은 값이어야 메뉴가 연결됩니다.

## 🏷️ 3. Tag 페이지 만들기

태그 모아 보기 페이지를 붙여 봅니다. 먼저 `navigation.yml`에 Tag 항목을 추가합니다.

```yaml
# main links
main:
  - title: "About"
    url: /about/
  - title: "Tag"
    url: /tags/
```

`_pages` 폴더에 `tag-archive.md`를 만듭니다.

```yaml
---
title: "Posts by Tag"
permalink: /tags/
layout: tags
author_profile: true
---
```

`layout: tags`가 이 페이지를 태그 목록으로 만들어 줍니다. 이제 글이 이 페이지에 나타나도록 **각 글에 태그를 추가**합니다.

```yaml
---
layout: single
title: "첫번째 블로그입니다."
tags:
  - 블로그
  - blog
---
```

![image](https://user-images.githubusercontent.com/47412229/193958380-398dfe6d-2f44-4ad2-9458-50e995c14ee9.png)

> 💡 태그는 `tags: [블로그, blog]`처럼 한 줄로 써도 됩니다. 목록이 길어지면 줄을 나눠 쓰는 편이 읽기 좋습니다.

## 🗂️ 4. Category 페이지 만들기

카테고리도 방법이 같습니다. `navigation.yml`을 아래처럼 정리합니다.

```yaml
# main links
main:
  - title: "About"
    url: /about/
  - title: "Category"
    url: /categories/
  - title: "Tags"
    url: /tags/
```

`_pages` 폴더에 `category-archive.md`를 만듭니다.

```yaml
---
title: "Posts by Category"
layout: categories
permalink: /categories/
author_profile: true
---
```

그리고 글마다 카테고리를 넣습니다.

```yaml
---
layout: single
title: "첫번째 블로그입니다."
categories:
  - 깃허브 페이지 만들기
tags:
  - 블로그
  - blog
---
```

![image](https://user-images.githubusercontent.com/47412229/193960993-d5269eb0-ab0b-4e9f-9ef1-3bae7c275140.png)

| 구분 | 태그 | 카테고리 |
| --- | --- | --- |
| 개수 | 글마다 여러 개 자유롭게 | 보통 1~2개 |
| 폴더 구조 | 없음 | 목록 순서대로 주소가 만들어진다 |
| 쓰임 | 주제 키워드 | 글의 큰 갈래 |

카테고리는 개수가 늘어나면 주소 구조가 그대로 드러납니다. 처음부터 **8개 안팎으로 정해 두고** 그 안에서 고르는 편이 관리하기 좋습니다.

## ⚠️ 5. 자주 겪는 오류

| 증상 | 원인 | 해결 |
| --- | --- | --- |
| 메뉴를 누르면 404 | `url`과 `permalink` 불일치 | 두 값을 같은 문자열로 맞춘다 |
| 메뉴가 아예 보이지 않음 | `navigation.yml` 들여쓰기 오류 | `- title:` 이 `main:` 아래 같은 깊이인지 확인 (`-` 앞에 공백 2칸) |
| 태그 페이지가 비어 있음 | 글에 `tags`가 없음, 또는 빌드 전 | 글에 태그 추가 후 다시 빌드 |
| 카테고리 페이지가 이상함 | `layout: tags`와 혼동 | 카테고리는 `layout: categories` |
| 한글 메뉴 주소가 깨져 보임 | 한글 URL 인코딩 | 영문 슬러그(`/about/`)를 쓰는 편이 안전 |
| 수정했는데 화면 그대로 | 빌드 반영 전, 또는 브라우저 캐시 | 몇 분 기다리거나 캐시를 지우고 새로고침 |

> ⚠️ YAML은 **공백에 민감**합니다. 탭을 쓰면 오류가 나므로 반드시 스페이스 2칸을 쓰세요. 위 예제에서 코드 앞에 붙은 여백은 블로그 표시용이니, 실제 파일에는 왼쪽 끝부터 써야 합니다.

## ✅ 6. 확인하기

1. 변경 사항을 커밋하고 푸시합니다.
2. 깃허브의 **Actions** 탭에서 빌드가 초록색 체크로 끝나는지 봅니다.
3. 사이트에 들어가 메뉴를 하나씩 눌러 봅니다.
4. 주소를 직접 입력해도(`/about/`, `/tags/`, `/categories/`) 열리는지 확인합니다.

## 📝 7. 정리

1. 메뉴는 `navigation.yml`(칸)과 `_pages`(내용) 두 곳으로 결정된다.
2. 메뉴 주소와 `permalink`가 같아야 연결된다.
3. 태그는 `layout: tags`, 카테고리는 `layout: categories`로 만든다.
4. YAML 들여쓰기는 스페이스, 주소는 영문 슬러그가 안전하다.

세 메뉴를 모두 붙였다면, 이제 글을 쓰는 일만 남았습니다. [깃허브 페이지 만들기(3)](https://kig2929kig.github.io/%EB%B8%94%EB%A1%9C%EA%B7%B8%20&%20devops/githubPage3/)에서는 글마다 목차를 붙이는 방법을 다룹니다. 😊
