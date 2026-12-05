# 조준혁(수정2)
For full documentation visit [mkdocs.org](https://www.mkdocs.org).

## Commands

* `mkdocs new [dir-name]` - Create a new project.
* `mkdocs serve` - Start the live-reloading docs server.
* `mkdocs build` - Build the documentation site.
* `mkdocs -h` - Print help message and exit.

## Project layout

    mkdocs.yml    # The configuration file.
    docs/
        index.md  # The documentation homepage.
        ...       # Other markdown pages, images and other files.

        
# 1. Website와 Webpage

웹사이트를 만들고 GitHub Pages로 서비스하기 전에, 웹이 어떻게 구성되는지 기본 개념부터 짚어봅니다. 웹페이지는 크게 **구조와 내용(HTML)**, **시각적 디자인(CSS)**, 그리고 필요에 따라 **동작(JavaScript)**으로 나뉩니다.

---

## 1. Website란?

**Website(웹사이트)**는 인터넷(WWW, World Wide Web)에서 하나의 도메인이나 주소 아래 묶여 있는 **관련된 Webpage(웹페이지)들의 모음**입니다.

* **Webpage(웹페이지):** 브라우저 화면에 표시되는 개별 문서(예: 소개 페이지, 글 본문, 연락처 페이지)입니다. 보통 하나의 `.html` 파일이나 그에 연결된 리소스로 구성됩니다.
* **Website(웹사이트):** 여러 웹페이지가 링크(하이퍼링크)와 내비게이션으로 연결되어 하나의 완결된 사이트를 이루는 단위입니다.

| 구분 | Webpage (웹페이지) | Website (웹사이트) |
| :--- | :--- | :--- |
| **개념** | 브라우저에 보이는 개별 화면·문서 | 여러 웹페이지가 모인 전체 사이트 |
| **비유** | 책의 한 페이지 | 책 한 권 |
| **예시** | `https://example.com/about.html` | `https://example.com/` 전체 |

> **정적 웹사이트(Static Website):** 서버에서 요청할 때마다 페이지를 새로 생성하지 않고, 미리 만들어진 HTML, CSS, JS, 이미지 파일을 그대로 브라우저에 전달하는 방식입니다. **GitHub Pages**는 대표적인 정적 웹사이트 호스팅 서비스입니다.

---

## 2. Webpage의 언어: HTML

**HTML(HyperText Markup Language)**은 웹페이지의 **뼈대와 구조**를 만드는 마크업 언어입니다. 제목, 문단, 목록, 이미지, 링크, 표 등 각 요소가 어떤 의미를 가지는지 **태그(Tag)**로 표시합니다.

### 기본 구조 예시

```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>나의 첫 웹페이지</title>
</head>
<body>
  <header>
    <h1>환영합니다</h1>
    <p>GitHub Pages 학습용 웹페이지입니다.</p>
  </header>

  <main>
    <h2>학습 내용</h2>
    <ul>
      <li>Website와 Webpage 이해하기</li>
      <li>HTML 구조 작성하기</li>
      <li>CSS 스타일 적용하기</li>
    </ul>
    <a href="[https://docs.github.com/pages](https://docs.github.com/pages)">GitHub Pages 문서 보기</a>
  </main>
</body>
</html>
