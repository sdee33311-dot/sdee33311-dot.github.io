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
</html>```  


# 2. GitHub와 Web Blog 시작하기

HTML과 CSS로 구성된 정적 웹페이지를 실제로 인터넷에 공개하려면 웹 서버(호스팅)가 필요합니다. 이번 장에서는 전 세계 개발자들이 가장 많이 사용하는 플랫폼인 **GitHub**를 알아보고, 가입부터 저장소(Repository) 생성, **GitHub Pages**를 통한 웹페이지 배포까지 한 번에 진행해 봅니다.

---

## 1. GitHub.com이란?

**GitHub.com**은 분산 버전 관리 시스템인 **Git**을 기반으로 소스 코드를 저장하고 협업할 수 있게 해주는 클라우드 플랫폼입니다.

* **코드 저장 및 버전 관리:** 작업한 HTML, CSS, Markdown 파일의 변경 이력을 안전하게 기록하고 언제든 이전 상태로 되돌릴 수 있습니다.
* **협업과 오픈소스 생태계:** 다른 사람의 코드를 참고하거나 함께 수정하며 프로젝트를 발전시킬 수 있습니다.
* **무료 정적 웹 호스팅 (GitHub Pages):** 저장소에 올린 웹 파일을 별도의 서버 구축 비용 없이 웹사이트나 기술 블로그로 바로 서비스할 수 있습니다.

> **왜 GitHub로 웹 블로그를 만들까요?**
> 광고나 플랫폼 제약 없이 나만의 디자인과 구조로 블로그를 운영할 수 있고, 글 작성(Markdown)부터 버전 관리, 배포까지 개발자 친화적인 워크플로우로 관리할 수 있기 때문입니다.

---

## 2. GitHub 가입, Repository 생성, Web Page Deploy

실제로 내 웹페이지를 인터넷에 띄우는 과정은 크게 **3단계**로 이루어집니다.

### ① GitHub 가입하기

1. 브라우저에서 [github.com](https://github.com)에 접속한 뒤 **Sign up**을 클릭합니다.
2. 이메일 주소, 비밀번호, **Username(사용자 이름)**을 입력하고 인증 절차를 완료합니다.
3. **Username 주의사항:** 나중에 기본 블로그 주소가 `https://<Username>.github.io` 형태로 만들어지므로, 깔끔하고 기억하기 쉬운 영문 아이디를 정하는 것이 좋습니다.

### ② Repository(저장소) 생성하기

**Repository(레포지토리)**는 프로젝트 파일들이 담기는 온라인 폴더입니다.

1. 로그인 후 우측 상단의 **`+`** 아이콘을 누르고 **New repository**를 선택합니다.
2. **Repository name**을 입력합니다.
   * **개인 대표 블로그 주소(`https://<Username>.github.io`)로 쓸 경우:** 반드시 `<Username>.github.io`와 똑같은 이름으로 만듭니다. (예: 아이디가 `honggildong`이면 `honggildong.github.io`)
   * **일반 프로젝트 페이지(`https://<Username>.github.io/<저장소명>/`)로 쓸 경우:** 원하는 프로젝트 이름을 입력합니다. (예: `my-web-blog`)
3. 공개 범위는 무료 GitHub Pages 사용을 위해 **Public**으로 선택합니다.
4. **Add a README file**에 체크한 뒤 **Create repository**를 클릭합니다.

### ③ Web Page Deploy(배포)하기

저장소에 첫 웹페이지를 올리고 GitHub Pages 기능을 활성화합니다.

1. 생성된 저장소 화면에서 **Add file > Create new file**을 클릭합니다.
2. 파일 이름을 `index.html`로 입력하고 아래 내용을 작성합니다.

```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>나의 첫 GitHub 웹 블로그</title>
</head>
<body>
  <h1>안녕하세요! GitHub Pages 블로그입니다.</h1>
  <p>첫 번째 웹페이지 배포에 성공했습니다.</p>
</body>```

