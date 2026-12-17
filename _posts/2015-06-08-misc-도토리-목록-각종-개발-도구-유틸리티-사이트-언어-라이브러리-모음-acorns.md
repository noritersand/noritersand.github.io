---
layout: post
date: 2015-06-08 18:47:33 +0900
title: '[misc] 🌰🐿️ 각종 개발 도구, 유틸리티 사이트, 언어, 라이브러리 모음'
categories:
  - misc
tags:
  - note
  - devtool
  - link
  - acorns
---

* Kramdown table of contents
{:toc .toc}


## 개요

쓰니는 다람쥐🐿️처럼 일단 저장하고 보는 습성이 있다고 한다. 

#### 범례

- ⭐: 자주 사용하거나 중요한 것
- ✨: 아직 안써봤지만 좋아보이는 것
- 🧪: 누군가의 사이드 프로젝트라서 언제 사라질 지 모름
- 🚧: 더 이상 관리되지 않는 서비스나 라이브러리 (소스 코드 저장소가 archived나 deprecated 상태라거나...)
- 👎: 써봤는데 별로인 것


## 1. 문서, 메뉴얼, 참고 자료

### 일반

- [MDN Web Docs](https://developer.mozilla.org/): Mozilla Developer Network의 개발자를 위한 기술 문서.
- ⭐[DevDocs](https://devdocs.io/): 개발자용 API 문서 모음 사이트.
- [WikiDocs](https://wikidocs.net): 온라인 책 제작 공유, 프로그래밍 언어별 튜토리얼이 있음.
- [The Concise TypeScript Book](https://gibbok.github.io/typescript-book/): TypeScript의 모든 것을 정리한 문서.
- [ECMA International: ecma-262](https://www.ecma-international.org/publications-and-standards/standards/ecma-262/): 비영리 국제 표준화 기구인 ECMA International의 사이트. 이 문서에서는 ECMAScript의 버전별 명세와 현재 유효한 표준을 볼 수 있다.
- [You might not need jQuery](https://youmightnotneedjquery.com/): jQuery API 대신 쓸 수 있는 JavaScript + CSS 코드를 알려주는 사이트. 예를 들어 `$(el).show()`를 찾으면, `el.style.display = ''`를 알려주는 식이다.
- [standard-readme](https://github.com/RichardLitt/standard-readme/blob/main/spec.md#specification): README 작성 표준
- 🧪[컨퍼런스 비디오](https://conference-view.vercel.app/): 개발 컨퍼런스 발표 영상 모음.

### JavaScript

- ⭐[Can I use](https://caniuse.com/): 웹 API, HTML, CSS 등을 어떤 브라우저에서 지원하는지를 알려주는 사이트.
- [0.30000000000000004.com](https://0.30000000000000004.com/): 부동소수점에 대해 설명하는 문서
- [link anatomy](https://gist.github.com/abernier/3070589): `location` 해부학(?).
- [JS Is Weird](https://jsisweird.com/): JavaScript의 혼돈의 카오스 같은 여러 현상들을 퀴즈 형식으로 설명하는 사이트
- [VanillaJS](http://vanilla-js.com/): JavaScript를 '세상에서 가장 빠르고 가벼운 프레임워크'라고 홍보하는 패러디 사이트. 다운로드 버튼을 누르면 사실상 빈 파일(0바이트)이 받아지고, 벤치마크 페이지에서 jQuery 등 다른 라이브러리와 속도를 비교하며 항상 가장 빠른 걸로 나온다. 개발자식 유우머에 속아서 10년 동안 진짜 프레임워크인 줄 알았던 건 비밀... 😏

### HTTP 표준

- [rfc9110 \| HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)
- [rfc6648 \| Deprecating the "X-" Prefix and Similar Constructs in Application Protocols](https://datatracker.ietf.org/doc/html/rfc6648)
- [The W3C Markup Validation Service](https://validator.w3.org/): W3C에서 운영하는 걸로 보이는 마크업 검사기. 소스 입력 방법으로 URL, 파일, 직접 입력 세 가지를 제공한다. 그런데 이 검사기는 순수 HTML을 대상으로 작성된 검사기라서 React 같은 프론트엔드용 프레임워크 소스를 검사하면 죄 틀렸다고 나온다. 자매품으로 [CSS Validator](https://jigsaw.w3.org/css-validator/)도 있다.

### 보안

- [CVE.org](https://www.cve.org): 공통 취약점 아카이빙 사이트.
- [CVE.report](https://cve.report)
- [DevHub Advisory](https://devhub.checkmarx.com/advisories/): mitre 보다 읽기 좋은 형식으로 설명해주는 사이트인데, 이런 식으로  <https://devhub.checkmarx.com/cve-details/CVE-2016-1000027> 맨 뒤 path만 바꿔서 조회하면 편하다.


## 2. 유닉스/리눅스 Unix/Linux

- [Crontab.guru](https://crontab.guru/): Cron(리눅스/유닉스의 스케줄러) 표현식을 테스트하거나 랜덤으로 만들어주는 사이트. Cron Job의 모니터링 소프트웨어를 파는 [Cronitor](https://cronitor.io/cron-job-monitoring?utm_source=crontabguru&utm_campaign=cronitor_button)에서 운영한다.


## 3. 개발 도구

### 코드 에디터, IDE

- ⭐[Sublime Text](https://www.sublimetext.com/blog/articles/sublime-text-4): Windows 기본 노트패드를 완벽히 대체 가능한 앱. 빠르고 가볍고 멀티 캐럿을 지원한다. 무료 버전은 가끔 저장할 때 팝업이 뜬다.
- [Notepad++](https://notepad-plus-plus.org): 좀 오래됐지만 가볍게 쓰기 좋음. 서브라임으로 열었을 때 앱이 멈춰버릴 정도로 큰 파일도 노트패드++ 에선 잘 열린다.
- ⭐[Notepad4](https://github.com/zufuliu/notepad4): Notepad2를 현대 C++로 다시 작성한 Windows용 경량 텍스트 에디터. Scintilla 기반으로 다양한 언어의 문법 강조, 코드 접기, 자동 완성을 지원한다. 디렉터리를 트리로 여는 기능은 없지만, 전용 파일 탐색기인 matepath가 내장되어있다. (단축키: `ctrl + m`)
- ⭐[Visual Studio Code](https://code.visualstudio.com)
- 👎[Obsidian](https://obsidian.md/): 신개념 텍스트 에디터. 마크다운과 다이어그램을 기본으로 지원하고, 노트끼리 링크로 연결할 수 있다. 작성된 노트 기반으로 자동 생성되는 마인드맵 기능이 있다. 💰 작성한 파일의 클라우드 동기화 기능(Obsidian Sync)은 유료다. 커뮤니티가 활발하긴한데 잔버그가 많다.
- [Zed](https://zed.dev/): 고성능, 경량, 실시간 협업 기능이 특징인 텍스트 에디터.
- [IntelliJ](http://www.jetbrains.com/idea/download/index.html): Java 한정 최강. 단점은 💰 유료
- [WebStorm](http://www.jetbrains.com/webstorm/download/index.html): JS/TS 웹 개발에 최적화된 IDE. 원래는 유료였다가 2024년 10월부터 비상업적 용도에 한해 무료로 풀림. 상업적 용도는 💰 유료

### 터미널

- ✨[Tern](https://stencil.so/tern): Stencil Labs의 Rust 네이티브 터미널 앱. 데몬이 세션을 유지해서 창을 닫거나 재부팅해도 각 패널이 작업 디렉터리와 스크롤백을 그대로 유지한 채 돌아온다. 데스크톱(macOS/Windows/Linux), 모바일(iPhone/iPad/Android), 브라우저에서 같은 세션을 함께 쓸 수 있고, Mermaid/LaTeX/웹 페이지를 터미널 안에 네이티브로 그린다. Git 클라이언트, SQLite 브라우저, Jupyter 노트북 같은 블록을 셸 옆에 띄울 수도 있다. 코딩 에이전트 omp와 함께 쓰도록 만들어졌다. 🗓️ 2026-12-17 기준, 비공개 베타(대기자 명단 신청)

### 온라인 코드 에디터, 스니펫

- [CodePen](https://codepen.io): 온라인 코드 편집기. 웹으로 코드를 작성하고 테스트하거나 남들과 공유할 수 있는 서비스.
- [JSFiddle](https://jsfiddle.net): 온라인 코드 편집기
- [CodeSandbox](https://codesandbox.io): 온라인 코드 편집기. 웹으로 직접 작성 말고도 [CLI 업로드](https://www.npmjs.com/package/codesandbox)를 지원한다.
- [StackBlitz](https://stackblitz.com): 온라인 코드 편집기. 프론트엔드에 특화되어 있다. GitHub 저장소와 연동할 수 있고, Node.js 같은 런타임 환경을 제공한다. public 프로젝트에 한해 무료로 사용 가능.
- [GitHub Gist](https://gist.github.com/): 코드 스니펫 공유용 앱. 사용하려면 GitHub 아이디 필요
- [Pastebin](https://pastebin.com/): 코드 스니펫 공유용 앱
- [Hastebin | Toptal](https://www.toptal.com/developers/hastebin): 코드 스니펫 공유용 앱
- [Snippet.host](https://snippet.host/): 코드 스니펫 공유용 앱
- [Carbon](https://carbon.now.sh/): 코드 스니펫 공유용 앱. 이쪽은 코드를 이미지로 만들어주는 사이트다.

### 정규식 Regular Expressions

- [regular expressions 101](https://regex101.com/): 정규식 테스트 겸 코드 공유 사이트. (근데 왜 101일까)
- [RegExr](https://regexr.com/): 정규식 테스트 사이트
- [REGEXPER](https://regexper.com/): 정규식을 (나름)이쁘게 설명해줌. 요딴식으로 `https://regexper.com/#^M[^iI]*%3F[iI][^iI]*%3F%24` URL에 정규식을 때려넣는게 특징
- [grex-js](https://pemistahl.github.io/grex-js/): 테스트 케이스를 작성하면 정규식을 만들어줌

### 의존성 관리(라이브러리 설치/조회/삭제), SDK Manager

- [Chocolatey](https://chocolatey.org/): Windows OS용 패키지 관리 도구. NuGet 기반으로 만들어졌다 한다. 비슷한 것으로 MS 공식 도구인 [WinGet](https://learn.microsoft.com/en-us/windows/package-manager/winget/)이 있다.
- ⭐[Scoop](https://scoop.sh/): Chocolatey보다 규모와 사용자는 적다. JDK의 버전 관리용으로 쓰고 있음(nvm과 비슷한 용도).
- ⭐[uv](https://docs.astral.sh/uv/): `pip`, `virtualenv`, `pip-tools`를 기능을 하나로 통합한 패키지 및 가상 환경 관리 도구. Rust 기반이고 실행속도가 매우 빠르다.
- [NVM(Node Version Manager)](https://docs.nvm-windows.com/install/installers): Node.js의 설치/버전 관리 도구. 여러 버전의 Node.js를 설치하고 지금 사용하려는 버전으로 손쉽게 전환할 수 있게 해준다. 통칭 nvm
- [SDKMAN](https://sdkman.io/): nvm처럼 여러 버전의 SDK를 설치하고 특정 버전으로 전환하는 기능을 제공하는 SDK 관리 도구다. 지원하는 SDK로 Java, Scala, Groovy, Kotlin, Ceylon, Gradle, Maven 등이 있다. 단점으로, SDKMAN을 실행하려면 bash 환경이 필요하기 때문에 WSL이 아니면 **Windows에서는 쓸 수 없음**.

### 빌드 도구

- [Bazel](https://bazel.build/): 멀티 언어 빌드 도구. Maven, Gradle, Webpack 등과 달리 다양한 언어(Java, C++, Python 등)를 하나의 시스템에서 통합 빌드할 수 있다는 점이 특징이다.

### Java 개발 도구

- [JRebel](https://www.jrebel.com/products/jrebel): Java 애플리케이션을 재시작하지 않고 클래스 변경 사항을 실행 중인 JVM에 즉시 반영해 개발 생산성을 높여주는 HotSwap 도구. 애플리케이션 서버를 재기동하는 시간을 줄여 코드 수정과 테스트를 빠르게 반복할 수 있다. 💰 유료다. Java IDE의 제한적인 HotSwap보다 더 다양한 변경 사항을 실행 중인 애플리케이션에 반영할 수 있고, XML 등의 설정 파일 변경도 즉시 적용할 수 있어 편리하지만 돈을 주고 쓸 정도인지는... 🤔

### JSON

- ⭐[jq](https://jqlang.org/): CLI용 JSON 프로세서. `sed`나 `awk`로 텍스트를 편집하는 것처럼, `jq`로 JSON을 잘라내고 걸러내고 변환할 수 있다. 자체 질의 언어로 중첩된 구조를 탐색하거나 재구성하는 프로그램을 짧게 작성할 수 있고, API 응답을 파이프로 넘겨받아 가공하는 용도로 쓰기 좋다. 런타임 의존성 없는 C 바이너리라 Linux/macOS/Windows 모두 동일하게 쓸 수 있다. 온라인 플레이그라운드(<https://play.jqlang.org>)도 제공한다.
- ✨[JSON Placeholder](https://jsonplaceholder.typicode.com/): JSON 응답을 받아야하는데 백엔드를 만들기 귀찮으면 쓰는 Free Fake JSON API 서버
- [jsoneditoronline.org](https://www.jsoneditoronline.org): JSON 편집 및 뷰어

### YAML

- [mikefarah/yq](https://github.com/mikefarah/yq): jq와 비슷한 문법으로 YAML을 읽고 수정하는 CLI 도구. JSON, XML, TOML, HCL, INI, CSV 등도 다룰 수 있고 형식 간 변환도 된다. Go로 만든 단일 바이너리라 설치가 간편하고, `-i` 옵션으로 파일을 제자리에서 수정할 때 주석과 서식을 최대한 유지한다. ⚠️ 이름이 같은 Python 도구 `kislyuk/yq`(jq 래퍼)가 있으니 주의.

### UI 개발 및 리소스

- ✨[Storybook](https://storybook.js.org/): 프론트엔드 UI 컴포넌트를 개발하고 문서화하기 위한 도구. 애플리케이션의 실제 화면이나 비즈니스 로직과 분리해서 컴포넌트를 독립적으로 확인하고 테스트할 수 있다. 각 컴포넌트의 다양한 상태를 `Story`로 정의해 모아볼 수 있어 UI 컴포넌트 라이브러리나 디자인 시스템을 구축할 때 유용하다. 흔히 '프론트엔드 워크샵'이라고 표현한다.
- [Vitebook](https://vitebook.dev/): UI 컴포넌트를 개발하고 문서화하기 위한 워크샵 도구. Vite를 기반으로 돌아가며, 컴포넌트를 실제 애플리케이션과 분리된 환경에서 독립적으로 확인하고 개발할 수 있다. Storybook과 비슷한 목적을 가지지만 더 가볍고 단순한 구성을 지향한다.


## 4. 프레임워크, 라이브러리

### 프론트엔드 프레임워크

- [Vue](https://vuejs.org/): 프론트엔드 라이브러리
- [React](https://react.dev/): 프론트엔드 라이브러리
- [Preact](https://preactjs.com/): React 경량 대체 라이브러리로 번들 크기가 훨씬 작다. React와 거의 같은 API를 제공하고 JSX 문법을 그대로 쓸 수 있다.
- [React Native](https://reactnative.dev/): React 기반의 크로스 플랫폼 개발 프레임워크. JavaScript 코드 하나로 안드로이드와 iOS에서 작동하는 앱을 빌드할 수 있다.
- [Svelte](https://svelte.dev/): 프론트엔드 프레임워크. 가볍고 단순한 게 특징. 일반적인 프레임워크와 다르게 런타임 대신 컴파일러로 작동한다. 이 말은 빌드 후에 별도로 불러오는 라이브러리가 없어 성능과 로딩 속도에서 이점이 있다는 뜻이다.
- [Flutter](https://flutter.dev/): Google이 만든 UI 툴킷(SDK) 겸 크로스 플랫폼 개발 프레임워크. 지원되는 플랫폼은 Android, iOS, 웹, Windows, macOS, Linux다. 사용언어는 Dart
- [Vite](https://vitejs.dev/): 모던 프론트엔드 프로젝트를 위한 빌드 도구. React, Vue, Svelte와 vanilla JavaScript를 모두 지원한다. 빠른 콜드 스타트, 핫 모듈 교체, 빌드 최적화, 플러그인 시스템 등이 특징이다.
- [Gatsby](https://www.gatsbyjs.com/): React 기반의 정적 사이트 생성(SSG, Static Site Generation) 프레임워크. 오픈 소스다.
- ⭐[Next.js](https://nextjs.org/): React 기반 풀스택 프레임워크. SSR, SSG, CSR을 모두 지원한다. 주로 프론트엔드 개발에 사용된다.
- [React Router](https://reactrouter.com/): React 애플리케이션에서 클라이언트 사이드 라우팅을 구현하기 위해 사용되는 라이브러리. 7.x 버전부터는 Remix 2와 통합된 프레임워크 모드를 지원한다.
- ✨[Remix 3](https://remix.run/): Preact 포크 기반 풀스택 웹 프레임워크. 외부 의존성을 최소화하고, 별도 번들러 설정 없이 런타임이 에셋을 처리한다. Fetch API 기반이라 Node.js, Deno, Bun, 엣지 등에서 동일 코드로 작동한다. 참고로 React 기반인 Remix 2는 [React Router 7의 프레임워크 모드로 통합](https://remix.run/blog/incremental-path-to-react-19)됐고, Remix 2에서 Remix 3로의 마이그레이션 경로는 없다. React Router 문서는 [여기를 보자](https://reactrouter.com/start/framework/installation). ⚠️ 번들러를 직접 구성하는 방식이 아니므로 기존 Vite/webpack 기반 워크플로와 다르다
- [Quasar Framework](https://quasar.dev/): Vue 전용인듯?
- [Vuetify](https://vuetifyjs.com/en/): Vue용 컴포넌트 프레임워크
- ✨[Ionic](https://ionicframework.com/)/[Capacitor](https://capacitorjs.com/): 하이브리드 앱 개발에 사용되는 도구 세트. Ionic은 화면과 디자인을 담당하는 UI 컴포넌트 라이브러리, Capacitor는 엔진 역할을 하는 네이티브 런타임 빌드/배포를 담당한다. 둘 다 [Ionic](https://ionic.io/)에서 만들었다. 웹 코드를 모바일 앱 패키징 형태로 감싸 배포하는 방식인데, 아주 간단하게 설명하면 웹뷰 만드는 도구다. 프로토타입이나 MVP 용도로 Ionic/Capacitor를 쓰고, 앱을 더 고도화하고 싶을 때 Flutter나 Kotlin Multiplatform(KMP)으로 넘어가는 방식이 자주 쓰인다고 함.

### 백엔드 프레임워크

- ✨[Netty](https://netty.io/): Java 네트워크 앱 개발용 NIO(비동기 입출력) 클라이언트-서버 프레임워크
- [Spring](https://spring.io/): Java 백엔드의 대명사 격인 Java 서버 애플리케이션 개발 프레임워크
  - [Spring Modulith](https://spring.io/projects/spring-modulith): 하나의 앱 안에 여러 개의 모듈을 구성하고, 모듈 간 명확한 경계를 유지하도록 도와주는 프레임워크. 잘 구조화된 모놀리틱 시스템을 만들고 싶거나, 나중에 MSA로 전환할 계획일 경우 사용하면 된다.
- [NestJS](https://nestjs.com/): TypeScript 기반의 백엔드 애플리케이션(= API 서버) 구축을 위한 Node.js 프레임워크. 의존성 관리, 모듈화, 서버 사이드 렌더링, 웹소켓 등을 지원한다.
- [Tiles](https://tiles.apache.org/): Java에서 사용하는 템플릿 프레임워크. 지금은 retired 상태라서 업데이트는 없다.
- [SiteMesh](https://struts.apache.org/plugins/sitemesh/): 타일즈와 같은 JSP 템플릿 프레임워크. 오래되긴 마찬가지긴 하지만 가장 최근에 썼었...던가?
- ✨[KeystoneJS](https://keystonejs.com/): Node.js 기반의 오픈 소스 헤드리스 CMS이자 백엔드 프레임워크. TypeScript/JavaScript로 데이터 스키마를 정의하면 데이터베이스와 함께 GraphQL CRUD API와 관리자 UI를 자동으로 생성해준다. 인증/세션, 접근 제어, 관계형 데이터, 마이그레이션, 파일/문서 관리 등을 제공하며, 커스텀 비즈니스 로직이나 GraphQL API 확장도 가능하다. Prisma, PostgreSQL/SQLite, Next.js 등을 기반으로 구성된다. [니콜라스 유튜브 \| KeystoneJS 소개 영상](https://www.youtube.com/watch?v=DlyoFFOcPCg)

### CSS 프레임워크, 스타일링

- [7.css](https://khang-nd.github.io/7.css/): Windows 7 UI를 재현한 CSS 라이브러리.
- [98.css](https://jdan.github.io/98.css/): Windows 98 UI를 재현한 CSS 라이브러리. JavaScript 의존성이 없다.
  - [XP.css](https://botoxparty.github.io/XP.css/): Windows XP UI를 재현한 CSS 라이브러리. 98.css 기반이다.
- [Basscss](https://basscss.com/): 단일 목적 클래스로 구성된 저수준 유틸리티 CSS 툴킷. Tailwind 이전의 원조 격 아토믹 CSS다.
- [Bojler](https://bojler.slicejack.com/): HTML 이메일 제작용 프레임워크. 메일 클라이언트 호환 템플릿과 Sass 기반 빌드를 제공한다.
- [Bootstrap](https://getbootstrap.com/): 가장 널리 쓰이는 범용 컴포넌트 프레임워크. 그리드와 UI 컴포넌트를 클래스로 제공한다.
- [Bulma](https://bulma.io/): Flexbox 기반의 CSS 전용 프레임워크. JavaScript 없이 클래스만으로 쓴다.
- [Chota](https://jenil.github.io/chota/): 3KB 안팎의 초경량 CSS 프레임워크.
- [Foundation Framework](https://get.foundation/): ZURB가 만든 반응형 프론트엔드 프레임워크. Bootstrap과 비슷한 위치다.
- [Materialize CSS](https://materializecss.com/): Material Design을 구현한 CSS 프레임워크. 원본은 2018년 1.0.0 이후 업데이트가 멈췄다.
- [MVP.css](https://andybrewer.github.io/mvp/): 클래스 없이 HTML 요소에 바로 적용되는 미니멀 스타일시트(classless). 프로토타입용.
- [NES.css](https://nostalgic-css.github.io/NES.css/): 패미컴(NES) 스타일의 8비트 픽셀 UI CSS 프레임워크.
- [Open Props](https://open-props.style/): 색상, 간격, 그림자 등을 CSS 변수로 제공하는 디자인 토큰 모음.
- [Pico.css](https://picocss.com/): 시맨틱 HTML에 최소한의 클래스로 스타일을 입히는 미니멀 CSS 프레임워크. classless 버전도 있다.
- [PSone.css](https://micah5.github.io/PSone.css/): 플레이스테이션 1 스타일 UI를 재현한 CSS 라이브러리.
- [StyleX](https://stylexjs.com/): 메타(페북)에서 만듦. 테일윈드 경쟁자라 함. JavaScript 객체 기반으로 사용한다. 조건부 스타일 설정, 컴파일, 타입 안정성(type safe)이 특징이다. React 없이도 쓸 수 있는 것으로 보임. 빌드 시 아토믹 CSS로 컴파일하는 CSS-in-JS 라이브러리다.
- ⭐[System.css](https://sakofchit.github.io/system.css/): 클래식 Mac OS(Apple System OS) UI를 재현한 레트로 CSS 라이브러리.
- [Water.css](https://watercss.kognise.dev/): 링크 하나로 기본 요소를 꾸며주는 classless 스타일시트. 라이트/다크 테마 지원.
- ⭐[Tailwind CSS](https://tailwindcss.com/): 미리 작성된 스타일링 클래스를 제공하는 방식. 유틸리티 기반 프레임워크로 분류됨

### JavaScript 라이브러리

- [🚧Moment.js](https://momentjs.com/): 날짜와 시간을 다루는 라이브러리. 2020년부터 유지보수 모드라 새 프로젝트에는 권장되지 않는다. 대안으로 아래의 Day.js 등이 있다.
- ⭐[Day.js](https://day.js.org/): 날짜와 시간을 다루는 라이브러리. formatter 지원함. MUI X Date Picker가 지원하는 날짜 어댑터 중 하나다(date-fns, Luxon, Moment.js 등도 지원).
- [Lodash](https://lodash.com/): 모듈 시스템을 지원하는 유틸리티 라이브러리. 성능 향상을 위해 쓰인다. 대표적으로 [lodash.debounce](https://lodash.com/docs/4.17.15#debounce)가 있음.
- [babel](https://babel.dev/): 일종의 컴파일러(?). 작성한 JavaScript 코드의 최신 문법과 기능을 구버전의 브라우저나 환경에서 실행될 수 있도록 변환해 준다.
- ⭐[Immer](https://immerjs.github.io/immer/): 불변성을 유지하면서 객체를 쉽게 수정할 수 있게 해주는 라이브러리. React에서 상태값이 객체일 때 활용하기 좋다. 제공된 draft를 직접 변경하는 방식으로 사용하는데, 변경된 부분만 복제하도록 최적화되어 있기 때문에 객체 전체의 깊은 복제용으로는 적합하지 않다.
- [sharp](https://sharp.pixelplumbing.com/): 고성능의 이미지 처리 Node.js 패키지. 이미지 최적화에 주로 사용된다. 제공되는 기능은 이미지 크기 조정, 포맷 변환, 자르기, 회전, 반전, 필터 적용 등.
- [Execa](https://github.com/sindresorhus/execa): Node.js 환경에서 외부 명령어를 실행할 수 있게 도와주는 프로세스 실행 패키지. `child_process` 모듈의 개선된 대안으로, 더 나은 API를 제공하며 명령어 실행 결과를 쉽게 다루고, 비동기 작업과 오류 처리 등을 효율적으로 처리할 수 있다.
- [Puppeteer](https://pptr.dev/): Google에서 개발한 headless 브라우저 제어 Node.js 패키지, Chrome 또는 Chromium 브라우저를 프로그래밍 방식으로 제어할 수 있게 해준다. 브라우저를 자동화하거나 웹 스크래핑, UI 테스트, PDF 생성, 스크린샷 찍기, 성능 측정 등의 작업을 수행할 수 있다. 기본적으로 headless 모드(시각적 화면인 GUI가 없다는 의미)로 작동하지만, head 모드로 실제 브라우저 창을 띄워 작업을 실행할 수도 있다.
- ⭐[Playwright](https://playwright.dev/): Microsoft에서 개발한 오픈 소스 웹 자동화 프레임워크로, Puppeteer의 핵심 개발진이 이적하여 제작한 **직계 후속** 도구다. Chrome/Chromium에 한정되지 않고 Firefox와 WebKit(Safari)을 모두 단일 API로 제어하며, Node.js 외에도 Python, Java, `C#`을 공식 지원한다. 요소 준비 상태를 검증하는 자동 대기(Auto-waiting), 독립 세션 고속 생성(Browser Context), 사용자 행동 녹화(Codegen), 타임라인 기반 디버깅(Trace Viewer) 등 테스트에 특화된 기능을 제공한다.
- [fullPage.js](https://alvarotrigo.com/fullPage/): 어떤 게임의 이벤트 페이지에서 줏어온 거. 전체 화면 스크롤 웹사이트(단일 페이지 웹사이트 또는 단일 페이지 사이트라고도 함)를 만들고 사이트 섹션 내에 가로 방향 슬라이더를 추가하는 간단하고 사용하기 쉽다...는데 사실 뭔지 잘 몲.
- ✨[Dexie.js](https://dexie.org/): 브라우저의 IndexedDB를 다루는 서드 파티 중 가장 인기 있는 라이브러리. Promise 기반 API를 제공한다.
- [pug](https://pugjs.org/api/getting-started.html): Node.js 기반 템플릿 엔진. HTML을 서버 사이드 렌더링할 때 사용한다. 예전 이름은 Jade
- ✨[json-server](https://github.com/typicode/json-server): JSON 파일만으로 API 서버를 제공하고 싶을 때 사용하는 fake API server 라이브러리.
- ⭐[live-server](https://tapiov.net/live-server/): 로컬 전용 웹 서버가 필요할 때 설치하는 패키지. 페이지 새로고침을 자동으로 해주는 live reload 기능을 제공하며 index 파일이 필요 없어서 편하다.
- ⭐[serve](https://github.com/vercel/serve): 빠르고 가벼운 정적 파일 제공용 웹 서버. 프로덕션 환경을 미리 보고 싶을 때 사용한다. (Live reload 기능은 없음)
- ✨[Video.js](https://videojs.org/): HTML5 기반 비디오 플레이어 프레임워크. 모듈형 UI 컴포넌트, 스트리밍 프로토콜 지원, 넓은 확장성, CSS 스킨 시스템이 특징. 오픈 소스 프로젝트다.
- ✨[TanStack Query](https://tanstack.com/query/latest/docs/framework/react/overview): 데이터 페칭, 캐싱, 상태 업데이트를 간단하고 효율적으로 관리할 수 있게 해주는 라이브러리다. 네트워크 요청과 그 결과를 체계적으로 관리해 주는 '데이터 상태 관리' 솔루션이라 설명하기도 함. 예전 이름은 React Query였음. 뮤테이션, 쿼리 키 기반 캐시 무효화, 무한 쿼리, devtools까지 갖춘 풀 패키지라 SWR보다 무겁지만 할 수 있는 게 많다. React 외에 Vue, Svelte, Solid, Angular도 지원한다. 단순 조회와 재검증만 필요하면 SWR, 클라이언트에서 캐시를 세밀하게 제어해야 하면 이쪽을 고르면 된다.

### 리치 텍스트 에디터

- [Tiptap](https://tiptap.dev/): ProseMirror 기반의 headless 리치 텍스트 에디터 프레임워크. 기본 UI 없이 에디터 로직만 제공해서 툴바나 스타일을 자유롭게 만들 수 있고, 굵게/제목/표/멘션 같은 기능을 extension 단위로 골라 붙이는 구조다. React, Vue, Svelte, 바닐라 JS를 지원하며 Y.js 기반 실시간 공동 편집도 된다. 코어는 MIT 오픈소스다. 💰 클라우드 협업, 댓글, 문서 이력, AI 기능, DOCX 변환 등은 유료 플랫폼 기능이다. (🗓️ 2026-09-25 기준, 월 $49부터)
- [Lexical](https://lexical.dev/): Meta가 만든 오픈소스(MIT) 리치 텍스트 에디터 프레임워크. Draft.js의 후속 격으로, 기본 UI 없이 가벼운 코어에 플러그인을 붙여 확장하는 headless 구조라 성능과 확장성이 좋다. 프레임워크에 독립적이지만 React용 바인딩(`@lexical/react`)이 가장 잘 갖춰져 있다.

### React 전용 라이브러리

- [Million](https://million.dev/): React를 빠르게 만들어준다고 함. (무려 70%)
- [Redux](https://www.github.com/reduxjs/redux): 리덕스. 상태(reactive state) 관리 라이브러리. 모든 상태 변화가 중앙에서 관리되기 때문에 예측과 디버깅 등 유지보수에 도움이 된다고 한다. React에서는 복잡한 계층 구조를 가진 컴포넌트들 사이에서 state의 변화를 전달할 때 *props drilling*이라 불리는 번거로운 작업이 필요한데, Redux는 이러한 작업을 간소화할 수 있는 라이브러리다. 그런데 문법이 너무 복잡한 탓인지 인기가 점점 시들해진다고...
- ⭐[zustand](https://zustand-demo.pmnd.rs/): 상태 관리 라이브러리. 리덕스와 마찬가지로 props drilling 문제를 방지하고 상태를 전역으로 관리할 수 있게 해준다. 리덕스보다 코드 작성이 간결하다.
- 🚧[recoiljs](https://recoiljs.org/): 상태 관리 라이브러리... 인데 2023년부터 업데이트가 없다가 2025년 1월에 GitHub 저장소가 archived 됐다.
- [Legend-State](https://legendapp.com/open-source/state/): Fine-grained reactivity가 특징인 프록시 기반의 React 상태 관리 라이브러리. 상태의 특정 부분이 변경될 때 해당 부분을 사용하는 컴포넌트만 리렌더링해서 성능이 좋다. Fine-grained reactivity에 대해선 [이 글](https://yozm.wishket.com/magazine/detail/3294/?data=8YxZrHl21HwdZpRI0O8P3A00cy25KUkklgTYMHWWUWg%3D) 참고.
- [Jotai](https://jotai.org/):  상태 관리 라이브러리
- [React Hook Form](https://react-hook-form.com/): 입력 폼을 쉽게 다루게 해주는 라이브러리. 쓰기 좀 복잡하긴 한데 챗피티가 자꾸 좋다고 들이댐.
- [useHooks](https://usehooks.com/): 훅 모음. React 개발에서 자주 반복되는 기본적인 로직(클립보드 복사, 디바운스, 로컬 스토리지 관리 등)을 커스텀 훅 형태로 모아놓은 라이브러리다. 아래의 react-use에 비해 비교적 간단하고 필수적인 훅 위주로 모아져있다. [usehooks.com](https://usehooks.com/)는 원래 React의 커스텀 훅을 직접 만들어보며 학습할 수 있도록 예시와 개념을 설명하는 튜토리얼 사이트였음.
- [react-use](https://streamich.github.io/react-use/): 훅 모음. 이 패키지도 React 개발에서 자주 반복되는 로직(브라우저 API 연동, 상태 관리, UI 상호작용 등)을 훅 형태로 모아놓은 라이브러리다. useHooks 보다 방대하고 폭 넓은 훅들을 제공한다.
- ⭐[SWR](https://vercel.com/oss/swr): 데이터 페칭과 캐싱을 간편히 처리해주는 Vercel의 React 훅 라이브러리. Next.js App Router에서 서버 컴포넌트로 데이터를 가져오는 경우엔 캐싱과 재검증을 Next가 이미 처리하므로 필요 없다. 다만 라우터 방식과 무관하게 클라이언트에서 데이터를 가져와야 하는 경우, 즉 폴링이나 포커스/재연결 시 자동 재검증이 필요한 화면, 검색어나 필터처럼 클라이언트 상태에 따라 쿼리가 계속 바뀌는 경우, 무한 스크롤(`useSWRInfinite`), 브라우저에서 외부 API를 직접 호출해야 하는 경우엔 여전히 유용하다. **서버 컴포넌트가 없는 Pages Router라면 사실상 필수**. 뮤테이션과 캐시 무효화 등 기능이 더 필요하면 TanStack Query 쪽이 낫고, 가볍게 쓸 거면 SWR이 낫다.
- ✨[Recharts](https://recharts.github.io/): React와 D3 기반의 오픈 소스(MIT) 차트 라이브러리. LineChart, XAxis, Tooltip 같은 선언형 컴포넌트를 조합해 차트를 만들고, 네이티브 SVG를 사용한다. TypeScript 타입을 내장하고 있다.

### Vue 전용 라이브러리

- [Pinia](https://pinia.vuejs.org/): Vue에서 공식으로 지원하는 전역 상태 관리 라이브러리다.

### 번들러

- [webpack](https://webpack.js.org/)
- [Browserify](https://browserify.org/)
- [rollup.js](https://rollupjs.org/)
- [Parcel](https://parceljs.org/)

### UI 컴포넌트 라이브러리

- [AG Grid](https://www.ag-grid.com): 주변 사람이 추천한 💰 유료 그리드
- [Air Datepicker](https://air-datepicker.com/): 프론트엔드용 달력 컴포넌트. vanilla JavaScript 기반이며, 언어 기본값이 러시아어인 걸 보니 러시아산인 모양
- [Ant Design](https://ant.design/): React용 UI 컴포넌트 라이브러리
- [ChakraUI](https://chakra-ui.com/): React 애플리케이션을 위한 간결한 모듈식 UI 컴포넌트 라이브러리
- [daisyUI](https://daisyui.com/): Tailwind CSS의 플러그인으로, 자주 쓰는 클래스를 조합해 만든 컴포넌트 세트를 제공한다. 테일윈드조차 귀찮게 느껴질 때 유용하지만, 복잡한 커스터마이징이 필요한 경우엔 다소 불편할 수 있다.
- [Headless UI](https://headlessui.com/): React와 Vue용 UI 컴포넌트
- [Mantine](https://mantine.dev/): React용 UI 컴포넌트 라이브러리
- [Material UI](https://mui.com/material-ui/): React용 UI 컴포넌트 모음
- [HeroUI](https://www.heroui.com/): React용 UI 컴포넌트 라이브러리. 예전 이름은 NextUI(2025년 1월 변경)
- [Reach UI](https://reach.tech/): React용 접근성 중심 UI 컴포넌트
- [React Bits](https://reactbits.dev/): React 기반 웹/앱에서 쓸 수 있는 애니메이션 + 인터렉티브 UI 컴포넌트 모음
- [Toast UI Grid](https://ui.toast.com/tui-grid): 줄여서 TUI Grid. NHN에서 만들었고 MIT 라이선스의 오픈 소스 그리드. 가볍게 쓰기 좋지만 대응이 ~~조금~~ 많이 느리다.
- [Tom Select](https://tom-select.js.org/): 셀렉트박스. vanilla JavaScript 기반
- ✨[shadcn/ui](https://ui.shadcn.com/): React용 UI 컴포넌트 컬렉션. 소스 코드를 복사해 커스터마이징하는 방식으로, 전통적인 라이브러리와 차이가 있다. Tailwind CSS와 [Radix UI](https://www.radix-ui.com/) 기반으로 만들어졌다. 사실 CSS 프레임워크라기보단 UI 컴포넌트 라이브러리에 가깝다.

### 아이콘 라이브러리

- [@mdi/svg](https://www.npmjs.com/package/@mdi/svg): MDI(Material Design Icons) 프로젝트의 SVG 아이콘을 제공하는 라이브러리. 단독 기능은 필요한 아이콘을 svg로 만들어주는 게 있다. (아마도?)
- [Fontello](https://fontello.com/): 아이콘을 폰트로 구현할 때 씀. 사이트에서 선택한 아이콘만 다운로드할 수 있음.

### Java 라이브러리

- ✨[JSpecify](https://jspecify.dev/): IDE나 프레임워크마다 제각각 작동하던 `null` 관련 어노테이션들을 표준화한 명세이자 라이브러리. 메서드 파라미터나 반환값의 `null` 허용 여부를 `@Nullable`, `@NullMarked`, `@NullUnmarked`, `@NonNull` 어노테이션으로 명시해서, 정적 분석 도구가 NPE 위험을 사전에 감지할 수 있도록 한다(런타임에는 아무런 일도 하지 않음). 메이븐 등으로 별도 설치 가능하며 Spring Framework 7에는 아예 내장되어 있음. 나중에는 Java에 통합될 가능성도 있다 함.


## 5. 백킹 서비스(인프라 구성 요소)와 인프라 자체를 제공하는 서비스, 배포 툴

### PaaS (Platform as a Service)

PaaS 중에 유명한 것들은 대체로 웹 앱 소스를 올리면 대신 빌드와 배포를 해주는 클라우드 서비스들이다.

- [Heroku](https://www.heroku.com/): 애플리케이션 개발과 배포를 위한 PaaS 서비스. 초반에 있었다는 일부 무료 정책(앱 5개까지 무료)은 없어진 모양이다. 다음 목록은 추천 받은 대체제들: [Koyeb](https://www.koyeb.com/), [Fly.io](https://fly.io/), [Northflank](https://northflank.com/)
- [Kubernetes](https://kubernetes.io/): 통칭 K8s, 컨테이너화된 애플리케이션을 관리하고 배포하기 위한 오픈 소스 플랫폼이다. 기존 PaaS 범주와 비슷하지만 다르다고 한다. [공식 문서 링크](https://kubernetes.io/docs/concepts/overview/). "컨테이너화된 애플리케이션을 배포, 관리, 확장할 때 수반되는 다수의 수동 프로세스를 자동화하는 오픈 소스 컨테이너 오케스트레이션 플랫폼"이라 소개된다.
- [cloudtype](https://cloudtype.io/): 최스님이 알려줌. 안써봄
- [smolsite](https://smolsite.zip): 스몰사이트, ZIP으로 압축해서 업로드하면 무료로 호스팅 해줌
- [Vercel](https://vercel.com/): 프론트엔드용 클라우드 플랫폼. Next.js의 개발사이기도 하다. 정적 사이트와 Jamstack 아키텍처에 최적화되어 있다고 한다.
- ✨[Netlify](https://www.netlify.com/): 정적 웹사이트 및 프론트엔드 애플리케이션을 빠르고 쉽게 배포할 수 있는 클라우드 기반 플랫폼. 웹 앱 배포 및 관리를 위한 다양한 기능을 제공한다. 주요 특징으로 자동 빌드 및 배포, 서버리스, 글로벌 CDN, 커스텀 도메인, 무료 SSL 인증서 등이 있다. 뭔지 모르겠지만 JAMstack(?) 아키텍처와 잘 맞는다고 함. 💰 무료 사용 중엔 월 100GB의 트래픽 제한이 있다.
- ✨[Cloudflare Developer Platform](https://www.cloudflare.com/ko-kr/developer-platform/): Cloudflare의 엣지 기반 웹 애플리케이션 개발 플랫폼. V8 아이솔레이트 기반 서버리스 런타임 Workers가 중심이라 콜드 스타트가 거의 없다. 정적 호스팅(Pages), S3 호환 오브젝트 스토리지(R2, 이그레스 요금 없음), 키-값 저장소(KV), 상태 저장 객체(Durable Objects), 메시지 큐(Queues), 벡터 DB(Vectorize)를 조합해 쓴다. DB인 D1은 SQLite 기반으로 30일 내 시점 복구(Time Travel)와 읽기 복제본을 지원하며, Durable Objects의 내장 스토리지도 SQLite다. 💰 무료 플랜 있음. Workers 하루 10만 요청 무료, 유료는 월 최소 $5(🗓️ 2026-09-20)

ℹ️ 콜드 스타트(cold start): 서버리스에서 요청을 처리할 실행 환경이 아직 없는 상태에서, 새로 환경을 띄우느라 첫 요청이 느려지는 현상이다.

### IaaS (Infrastructure as a Service)

인프라만 제공하는 클라우드 서비스.

- [AWS](https://aws.amazon.com/): 아마존의 the AWS. 💰 무료 플랜 있음
- [Google Cloud Platform (GCP)](https://cloud.google.com/?hl=ko)
- [Azure](https://azure.microsoft.com/)
- [Oracle Cloud Infrastructure (OCI)](https://www.oracle.com/kr/cloud/): 오라클 OCI. 💰 얘네도 무료 제공량이 있음
- [Pulumi](https://www.pulumi.com/): TypeScript/JavaScript, Python, Go, C#, Java 같은 범용 언어 코드로 클라우드 인프라를 관리하는 IaC 서비스. 개인 용도는 무료(🗓️ 2023-09-13)

ℹ️ IaC(Infrastructure as Code): 코드를 사용하여 수동 프로세스가 아닌 자동으로 인프라를 정의하고 관리하는 방법론의 일종

### BaaS (Backend as a Service)

BaaS란 백엔드의 전반적인 기능을 제공하는 서비스를 의미함.

- [Firebase](https://firebase.google.com/): Google의 BaaS 플랫폼.
- ⭐[Supabase](https://supabase.com/): PostgreSQL을 중심으로 전반적인 백엔드를 제공하는 BaaS 플랫폼. 인증, 데이터베이스, 파일 저장소, 서버리스 기능 등을 제공한다. 💰 무료 플랜 있음
- [PocketBase](https://pocketbase.io/): 오픈 소스 백엔드 서비스. 실시간 데이터베이스, 인증, 파일 저장소, 어드민 대시보드를 파일 하나로 만들어준다. 다른 서비스와 다르게 클라우드가 아니라 서버를 직접 구축하는 방식이다.
- ⭐[Neon](https://neon.com/): PostgreSQL을 기반으로 한 서버리스 데이터베이스 플랫폼이다. Compute 자동 확장과 Scale to Zero를 제공해 사용량에 따라 데이터베이스 컴퓨팅 자원을 탄력적으로 운영할 수 있어 'serverless'를 표방한다. 이 외에 Supabase에 비해 데이터베이스 자체에 집중하는 편이며, DB 브랜칭, Neon Auth 등을 제공한다. 최근(🗓️ 2026-08-26)에는 Auth 등 백엔드 영역으로 서비스를 확장하며 Supabase와 겹치는 영역도 점차 넓어지고 있다. 💰 무료 제공량이 넉넉한 편

### Web Server/WAS

- [Apache HTTP Server](https://www.apachelounge.com/download): the 웹 서버. 검색으론 다운로드 링크 찾기 힘듬.
- [nginx](https://nginx.org/): the 웹 서버
- ✨[copyparty](https://github.com/9001/copyparty): Python만 있으면 실행 가능한 파일 서버. 의존하는 라이브러리는 하나도 없으면서, HTTP, 웹 브라우저 접속, WebDAV, FTP, TFTP, SMB/CIFS, zeroconf, 미디어 인덱싱, 검색, 썸네일 생성, 압축 다운로드까지 뭐 안되는 게 없다. 업/다운로드는 조각별 해시와 병렬 연결 기반으로 작동한다.
- [Samba](https://www.samba.org/): Linux/Unix 계열 OS에서 Windows 파일 공유 프로토콜(SMB, Server Message Block)을 쓸 수 있게 해주는 오픈소스 서버. 서버에 설치하면 Windows 탐색기에서 `\\서버주소\공유폴더`로 바로 접속할 수 있고, 프린터 공유도 된다. Synology 같은 NAS의 Windows 파일 공유도 Samba 기반이다. Windows Server 없이 Active Directory 도메인 컨트롤러 역할도 할 수 있다.

### CDN

- [cdnjs](https://cdnjs.com): Cloudflare가 호스팅하는 무료 오픈 소스 CDN
- [JSDELIVR](https://www.jsdelivr.com): 역시 무료 CDN. npm과 GitHub에 최적화되어 있다고 한다.
- [UNPKG](https://unpkg.com/): npm으로 배포된 패키지를 불러올 수 있는 CDN. `unpkg.com/react@16.7.0/umd/react.production.min.js` 요런식으로 씀

### 호스팅, 터널링

- [ngrok](https://ngrok.com/): 로컬 구동 서버(localhost)를 외부에서 접속할 수 있게 해주는 로컬 터널링 도구. HTTPS 프로토콜도 지원한다. Windows에선 Chocolatey로 설치하고, 별도로 발급 받은 토큰을 `ngrok config add-authtoken MY_TOKEN` 명령으로 등록한 뒤 `ngrok http http://localhost:8080` 명령으로 로컬 서버와 연결하는 식으로 구동한다. expo는 터널링 옵션을 위해 ngrok을 내장하고 있기도 하다.
- ✨[Hostinger](https://www.hostinger.com/): 리투아니아의 웹 호스팅 서비스 업체. 웹사이트 호스팅, 도메인 등록, 바이브 코딩(Horizons 같은 AI 웹사이트/앱 빌더), VPS 호스팅, 비즈니스 이메일, 이메일 마케팅, AI 에이전트 구축 서비스를 제공한다. 가격이 저렴한 게 특징이고 초보자나 소규모 프로젝트에 적합한 서비스. 🧐 Hermes Agent가 사전 구성된 관리형 상품인 'Managed Hermes Agent'가 있는데, 설치가 간편하고 Hostinger가 서버 운영을 대신 해준다. 💰 무료 플랜은 없음.

### 도메인 등록(Registrar), 가격 비교

- ⭐[TLD-List](https://tld-list.com/): 3,500개가 넘는 도메인 확장자(TLD)의 가격을 등록 대행사별로 비교해주는 사이트. 첫해 등록가뿐 아니라 갱신가, 이전가, 3년 총비용 기준 최저가, 쓸 수 있는 프로모션 코드까지 보여줘서 첫해만 싸고 갱신가가 비싼 확장자를 걸러내기 좋다. 도메인 등록 가능 여부도 조회할 수 있다.
- [Cloudflare Registrar](https://www.cloudflare.com/products/registrar/): Cloudflare의 도메인 등록 서비스. 등록/갱신/이전 가격에 마진을 붙이지 않고 레지스트리와 ICANN 원가로만 받는 게 특징이라 장기 보유 시 갱신비가 가장 저렴한 편이다. WHOIS 개인정보 가림, DNSSEC, 도메인 잠금이 무료로 기본 제공된다. 430개 이상의 TLD를 지원하지만 DNS는 Cloudflare 네임서버를 써야 한다.
- [Porkbun](https://porkbun.com/): 미국의 도메인 등록 대행사. 갱신가가 저렴한 편이고 WHOIS 개인정보 가림, SSL 인증서, URL/이메일 포워딩, DNS 관리가 무료로 포함된다. 인증 없이 전체 TLD 가격표를 조회할 수 있는 공개 API도 있다. 경매, 만료 도메인 처분 같은 도메인 거래 기능과 간단한 웹 호스팅도 제공한다.
- [Namecheap](https://www.namecheap.com/): 가장 널리 쓰이는 해외 도메인 등록 대행사 중 하나. 첫해가 저렴하고 WHOIS 개인정보 가림이 무료이며, 대시보드가 초보자도 쓰기 쉬운 편이다. 호스팅, 이메일, SSL 인증서도 함께 판다.
- ⭐[Spaceship](https://www.spaceship.com/): Namecheap 창업자가 만든 도메인 등록 대행사. 프로모션 코드를 적용한 첫해 등록가가 매우 싸서 가격 비교 사이트 최저가에 자주 오르고, 갱신가도 최저가 축에 속한다.
- [가비아](https://domain.gabia.com/): 국내 도메인 점유율 1위 업체. `.kr`, `.한국` 같은 국내 도메인을 등록하거나 한국어 고객 지원, 세금계산서 발행이 필요할 때 쓸 만하다. `.com` 같은 범용 도메인은 해외 업체보다 비싼 편.

### 프로세스 매니저

- [PM2](https://pm2.io/): Node.js 앱을 운영하는데 자주 쓰이는 프로세스 매니저. 자동 재시작, 로드 밸런싱, 모니터링, 로그 관리, 무중단 배포(Zero downtime deployment) 등의 기능을 제공한다.

### 메시지 브로커(메시지 큐 시스템)

- [Apache Kafka](https://kafka.apache.org/): 카프카. LinkedIn에서 Scala와 Java로 개발해 아파치 소프트웨어 재단에 기증한 오픈 소스 분산 스트리밍 플랫폼. '메시지 브로커 프로젝트' 혹은 '분산 환경에서 사용되는 데이터 스트리밍 플랫폼'으로 소개된다. 여러 데이터베이스의 동기화 작업이나, 비동기로 메시지를 주고 받을 때 사용한다(데이터 입출력도 여기에 해당함). 브로커 서버 클러스터를 띄우고, 애플리케이션은 클라이언트 라이브러리로 메시지를 보내고 받는 방식이다.
- [RabbitMQ](https://www.rabbitmq.com/): MQTT, AMQP를 구현한 오픈 소스 메시지 브로커. Erlang으로 만들어졌다(얼랭?). 사용자 요청의 비동기 처리, 앱 간 메시지 교환, 분산 시스템에서의 메시지 브로커링 등에 활용된다.

### 메일 서버

- [Postfix](https://www.postfix.org/): 리눅스 기반 환경에서 메일 서버를 구축할 때 사용되는 오픈 소스 소프트웨어


## 6. 데이터베이스

### DBMS

- ⭐[SQLite](https://www.sqlite.org/index.html): 오픈 소스 RDBMS. 매우 가벼워서 보통 서버가 아닌 소프트웨어에 내장시키는 임베디드용으로 쓰인다. ACID 특성을 준수하는 기능과 트랜잭션을 지원한다. 시스템이 매우 안정적이라 프로시저 같은 추가 기능이 필요한 게 아니라면 서버용으로 써도 된다고 하는 사람도 있다. 에스큐엘라이트 혹은 시퀄라이트라고 읽는다. 경량 DB라서 SQL 표준 기능이 일부 빠져있거나 제한적으로 제공한다. 예를 들어 외래키는 기본적으로 비활성화되어 있고 사용 제한이 있다. 그리고 프로시저는 미지원, 트리거는 부분적으로 지원한다(FOR EACH ROW만 가능). 윈도우 함수는 3.25.0(2018년)부터 지원한다. 동시성 제어와 격리 수준도 다른 DBMS만큼 세밀하지 않아 여러 사용자의 동시 쓰기 시 충돌 가능성이 있다. 따라서 SQLite를 서버에서 사용한다면 읽기 전용으로만 설계하고, 쓰기는 다른 수단을 마련할 것. 그리고 기본적으로 체크섬을 수행하지 않기 때문에, 디스크 손상으로 인한 데이터 무결성을 보장하지 않는다는 점은 주의해야 한다.
- ⭐[PostgreSQL](https://www.postgresql.org/): 오픈 소스 RDBMS. SQL 표준을 높은 수준으로 준수하며 ACID와 트랜잭션을 지원한다. JSON이나 XML 같은 데이터 타입을 그대로 저장할 수 있고, 플러그인과 확장 모듈을 통해 사용자 정의 함수나, 데이터 타입, 인덱스 방식 등을 추가할 수 있다는 점이 기존 RDBMS들과 다르다. 예를 들어 [PGMQ](https://pgmq.github.io/pgmq/latest/) 확장을 설치하면 데이터베이스와 메시지 큐를 복잡한 구성 없이 단일 트랜잭션으로 묶을 수 있다.
- ⭐[Redis](https://redis.io/): 인메모리 데이터베이스 중 가장 인지도 높음. 메모리에 데이터를 저장해서 속도가 빠른게 특징이며 디스크 백업 기능도 제공함.
- [SwayDB](https://swaydb.io/?language=java): 레디스같은 인메모리 데이터베이스. 레디스처럼 서버용은 아니고 임베디드로 쓰이는 모양?

### DBMS Tool

- [DBeaver](https://dbeaver.io): 벤더 안가리는 도구. 이클립스와 같은 프레임워크로 추정.
- [QueryBox](http://www.querybox.com): 벤더 가리지 않고 접속할 수 있는 국산 앱. 💰 기업용은 유료.
- [Flyway](https://flywaydb.org/): 데이터베이스 스키마의 버전 관리(마이그레이션) 도구. 버전을 붙인 SQL 스크립트를 순서대로 적용하고 적용 이력을 관리한다. 데이터 자체를 특정 시점으로 복원하는 도구는 아니며, 마이그레이션 되돌리기(undo)는 💰 유료 에디션 기능이다. 개발과 테스트를 위한 데이터베이스 구축에 매우 쓸만한 오픈 소스 도구.
- ⭐[DataGrip](https://www.jetbrains.com/datagrip/): JetBrains의 데이터베이스 전용 IDE. IntelliJ IDEA Ultimate에도 같은 데이터베이스 도구가 플러그인으로 들어 있다. 성능은 돈 값 한다.

### ERD

- [dbdiagram.io](https://dbdiagram.io/): 데이터베이스 ERD 전용. 웹 버전만 있긴 하지만 쓸만함. 별도의 스키마 문법을 사용하는 건 안좋음.
- ⭐[erd-editor](https://github.com/dineug/erd-editor): VSCode에서 사용하기 좋은 무료 ERD 에디터. IntelliJ와 웹 버전도 지원한다. DBML을 지원한다.


## 7. 테스트, 품질 관리

### 미분류

- [postman](https://www.getpostman.com): HTTP Request/Response 테스트
- [Selenium](https://www.selenium.dev/): 동적 웹 앱(페이지 로딩 후 JavaScript 등에 의해 동적으로 구성이 변경되는 사이트) 테스트 혹은 크롤링에 사용되는 도구다.

### 유닛 테스트 프레임워크

- [JUnit](https://junit.org): Java 테스팅 프레임워크. JUnit Platform + JUnit Jupiter + JUnit Vintage 세 개를 합친 JUnit 5 버전이 나왔음. 2025년 9월에는 Java 17 이상을 요구하는 JUnit 6가 나왔다.
- [AssertJ Core](https://assertj.github.io/doc/): 테스트용 Java 라이브러리. Spring boot starter 라이브러리에 포함돼 있다. (사실 JUnit도 같이 있음) 들리는 말로는 요게 더 좋다고 함.
- [Mocha](https://mochajs.org/): 오래된 JavaScript 테스팅 프레임워크. 이하 모카
- [Chai](https://www.chaijs.com/): JavaScript용 Assertion 라이브러리. 가독성 좋고 유연한 문법을 제공한다. 보통 모카와 같이 쓴다.
- [Jest](https://jestjs.io/): React 프로젝트에서 많이 사용하는 테스팅 프레임워크. Facebook에서 개발했다. 지금은 OpenJS 재단에서 관리하는 모양.
- ⭐[Vitest](https://vitest.dev/): Vite 생태계의 테스팅 프레임워크. Vite와의 쉬운 통합, 빠른 실행 속도가 특징. ESM을 지원한다.


## 8. 인프라 모니터링, 성능 분석

### APM (Application Performance Management), 프로파일링

통칭 모니터링 도구 모음. 얘네들은 웬만하면 상용이다.

- [Datadog](https://www.datadoghq.com): 데이터독. 인프라 모니터링. APM 기능도 있지만 시스템 성능 지표 분석 기능이 주력이다. 설치형이 아니라 데이터는 저쪽에서 관리하며, 비싸다.
- [VisualVM](https://visualvm.github.io): 프로파일링 도구. Java 앱용. VM의 환경, CPU와 메모리의 사용량, 클래스와 스레드의 점유율, CPU/메모리/JDBC 프로파일링 등의 기능을 제공한다. 오픈 소스
- [Eclipse Memory Analyzer](https://www.eclipse.org/mat/downloads.php): 프로파일링 도구. Java 앱용. VisualVM보다 기능이 조금 더 많고 도움말이 잘 되어 있어서 쓰기 편함. UI는 이클립스 기반임. 오픈 소스
- [XRebel](https://www.jrebel.com/products/xrebel): Java 애플리케이션의 요청 처리 과정을 추적해 병목과 호출 관계를 분석할 수 있는 애플리케이션 성능 분석 도구. 웹 요청부터 내부 메서드 호출, 데이터베이스 쿼리 등의 흐름을 요청 단위로 시각화해 보여준다. IntelliJ Profiler 같은 일반적인 프로파일러보다 웹 요청 단위의 tracing이 매우 강력하지만 💰 유료다.
- [JProfiler](https://www.ej-technologies.com/products/jprofiler/overview.html): 프로파일링 도구. 10일 무료. IDE와 연동할 수 있음. 상용
- [YourKit Java Profiler](https://www.yourkit.com/java/profiler/features): 프로파일링 도구. 이것도 IDE 연동 쌉가능. 단, Java 1.7 미만의 환경은 지원하지 않는다. 💰 상용
- [Jennifer](https://jennifersoft.com/ko/product/java): APM. Java/PHP/닷넷 앱 모니터링. 상용
- [WhaTap](https://www.whatap.io/ko): APM. 앱/서버/DB/URL/컨테이너/인프라 모니터링. 상용이며 한국기업이라 한국어판을 제공한다.
- ⭐[Pinpoint](https://pinpoint-apm.gitbook.io/pinpoint/): 오픈 소스 APM. 네이버에서 만들었다 함
- [Scouter](https://github.com/scouter-project/scouter): 오픈 소스 APM. LG CNS랑 관련이 있나 봄. 이거 만든 사람들이 WhaTap 만들었다고 하던디...?

### 데이터 시각화

- [Grafana](https://grafana.com/): 메트릭/로그 시각화 도구. 오픈 소스다. 메트릭이란 주기적으로 발생하는 타임스탬프를 포함한 수치 데이터라고 한다.
- [Kibana](https://www.elastic.co/kr/kibana/): Elastic Stack의 일부인 데이터 시각화 및 분석 도구. 모니터링과 APM 기능도 제공됨.


## 9. 보안, 인증

- ✨[Let's Encrypt](https://letsencrypt.org/): 비영리 단체인 [ISRG, Internet Security Research Group](https://www.abetterinternet.org/)에서 제공하는 TLS(SSL) 인증서 무료 발급 사이트. 
  - ✨[certbot](https://certbot.eff.org/): *Let's Encrypt*에서 발급하는 TLS 인증서를 쉽게 관리하게 도와주는 오픈 소스 소프트웨어. [EFF(Electronic Frontier Foundation)](https://www.eff.org/)에서 만들었고 인증서 자동 갱신 같은 작업을 지원한다.
- [HashiCorp Vault](https://www.vaultproject.io/): 비밀번호 관리, 암호화 키 관리, 접근 제어 등을 통합 제공하는 소프트웨어. 2023년에 라이선스가 BSL로 바뀌어 지금은 오픈 소스가 아니라 소스 공개(source-available) 방식이다. 오픈 소스 포크로 OpenBao가 있다. 암호화 키를 관리하는 용도로 쓴다. 클라우드, 온프레미스 모두 지원한다. 엔터프라이즈 버전은 전용 서버가 제공되지만 무료 버전은 직접 설치해야 한다.
- ✨[Bitwarden](https://bitwarden.com/): 비밀번호/인증정보 관리 서비스. 암호화된 저장소(Vault)에 인증정보를 저장하고, 브라우저 확장이나 앱을 통해 로그인할 때 자동으로 입력한다. 로그인 비밀번호, 패스키, OTP 등을 관리하는 Password Manager와 API key, 데이터베이스 비밀번호 등을 관리하는 Secrets Manager로 나뉜다. 오픈소스라 서버에 직접 설치해 운영할 수도 있다.


## 10. 프로그래밍 언어 Programming Language

- ✨[Rust](https://www.rust-lang.org/): 가비지 컬렉션(GC)을 사용하지 않는 메모리 안전성(memory safe)을 추구하는 언어. 마찬가지로 GC가 없지만 memory unsafe한 C와 C++의 대체제로 꼽힌다. [Mozilla Research](https://research.mozilla.org/)에서 개발을 시작했고, 지금은 2021년에 설립된 Rust Foundation이 관리한다. 성능이 중요한 네이티브 앱, 웹 서버, CLI 도구, 임베디드 시스템이나 OS 수준의 코드를 개발할 때 적합하다.
- [Elixir](https://elixir-lang.org/): BEAM(Erlang의 가상머신) 위에서 실행되는 함수형 프로그래밍 언어. 동시성과 분산 처리에 강하며, 프로세스 간의 격리(한 프로세스의 실패가 시스템 전체에 영향을 주지 않음)를 통한 안정성이 특징이다. Erlang이 Java라면 Elixir는 Kotlin에 비견된다. 디스코드는 실시간 메시징 처리를 Elixir로 구현했다고 함. 비결은 Erlang VM이 관리하는 Erlang 프로세스(OS의 프로세스나 스레드와 다른 개념)와 concurrency 지원 기능 덕분이라나...
- [Erlang](https://www.erlang.org/): 1980년대에 통신 시스템 구축을 위해 만들어진 언어(그래서 Erlang/OTP, Open Telecom Platform이라 함). 짧은 지연시간, 견고함, 내결함성, 분산 시스템 지원 등이 특징이다. Java와 유사하게 다른 언어가 컴파일하는 가상머신(Erlang의 VM, BEAM이라 부른다)에서 작동한다. 
- [Ada](https://ada-lang.io/): GC를 사용하지 않는 메모리 안전성을 추구하는 언어. 항공, 방위, 우주 산업처럼 높은 수준의 안전성과 정확성이 요구되는 시스템에서 쓰인다고 한다.
- [Zig](https://ziglang.org/): GC를 사용하지 않는 시스템 프로그래밍 언어. C를 대체하는 것이 목표다. Rust나 Ada처럼 메모리 안전성을 보장하지는 않지만, 디버그 빌드에서 경계 검사 같은 런타임 안전 검사를 제공한다. 셋 중 가장 최신 언어다(Ada의 표준화는 1983년, Rust는 2010년 공개 후 2015년 1.0 출시, Zig는 2015년에 개발 시작).
- [Scala](https://www.scala-lang.org/): 객체 지향 프로그래밍과 함수형 프로그래밍을 결합한 개발 언어. 왜인지 모르겠지만 개발자 설문조사 언어별 평균연봉 항목에서 늘 상위권을 차지한다. JVM에서 실행되며 Java 라이브러리를 그대로 가져다 쓸 수 있다.
- [Kotlin](https://kotlinlang.org/): JVM에서 실행되는 Java와 상호 운용 가능한 언어. 안드로이드 개발에 주로 쓰인다. 네이티브, JavaScript(?)까지 지원한다고 하며 기존의 Java 코드를 호환해줘서 그대로 사용할 수 있다고 한다.
- [Apache Groovy](https://groovy-lang.org/): JVM에서 작동하는 동적 타입 프로그래밍 언어(? 그게 뭔데). Java, Python, Ruby 등의 언어에서 영향을 받았다 한다. 
- ✨[Go](https://golang.org): 한 때 세계에서 가장 돈을 많이 버는 프로그래밍 언어로 집계되기도 한 개발 속도와 실행 속도 둘 다 빠른 획기적인 언어라고 함. 언어 자체가 경량이라 늘 쓰던것만 쓴다는 소소한 단점이 있지만, 그만큼 빠르고 쉽게 익힐 수 있다. 간단한 API 서버나 백엔드 애플리케이션 개발에 적합하다.
- [Dart](https://dart.dev/): Google이 멀티 플랫폼 작동을 목적으로 만든 언어. 문법은 C와 비슷. Java처럼 DVM(Dart VM) 상에서 작동하거나 네이티브 컴파일을 따로 한다.
- ⭐[TypeScript](https://www.typescriptlang.org/): JavaScript의 슈퍼셋(superset)으로, 이름처럼 정적 데이터 타입이 추가되어 컴파일 에러 검출이 가능한 게 대표적인 특징이다. 컴파일 타임이 존재하며 JavaScript 코드로 변환된다.
- [Mojo](https://mojolang.org/): Swift와 LLVM을 만든 Chris Lattner가 세운 Modular에서 개발한 언어로, Python 문법을 바탕으로 하면서 C 수준의 성능과 저수준 제어를 내세운다. GPU와 AI 가속기용 코드를 작성하는 시스템 언어를 지향한다. Python 코드를 그대로 실행할 만큼 호환되지는 않고 Python 모듈을 불러와 함께 쓰는 방식이다. 2026년 7월 Qualcomm이 Modular를 인수했고, 같은 해 8월 소스 호환성을 보장하는 1.0이 나온 뒤 컴파일러까지 Apache 2.0으로 전부 공개되었다(🗓️ 2026-12-11 기준 최신 v1.2.0).
- [Jsonnet](https://jsonnet.org/): 환경 설정용 언어(A configuration language). 오직 JSON 데이터를 만들기 위한 언어로, 기존 JSON에선 불가능하던 변수 참조, 조건 분기, 함수, import 등의 기능을 사용할 수 있다.

### 언어 변환 및 분석

- [Figstack](https://www.figstack.com/): 코드를 다른 언어로 번역, 영어로 해설, documentation comments 만들기, 시간 복잡도 계산, 작성한 코드 기반 자연어로 질문까지. 아직은 쪼끔 느린게 흠.
- [OneLang.io](https://ide.onelang.io/): 개발 언어 병렬 번역기


## 11. 런타임 환경 Runtime Environments

- [Node.js](https://nodejs.org/): 서버 사이드 JavaScript 런타임
- [Deno](https://deno.com/): Node.js를 만든 Ryan Dahl이 2018년에 공개한 JavaScript/TypeScript 런타임이다. Rust와 V8로 만들었고, 파일과 네트워크 접근을 기본으로 막는 보안 모델, TypeScript 바로 실행, 포매터와 테스트 러너 같은 도구 내장이 특징이다. 2024년 Deno 2부터 npm 패키지도 쓸 수 있다. ⚠️ 2026년 10월 팀 전체가 Cloudflare에 합류하면서, 런타임은 1년간 유지보수만 한 뒤 개발을 종료한다고 발표했다(🗓️ 2026-12-11).
- [Bun](https://bun.com/): Jarred Sumner가 만든 JavaScript/TypeScript 런타임으로, Node.js보다 빠른 속도를 내세운다. 엔진은 Safari의 JavaScriptCore를 쓰고, 패키지 매니저, 번들러, 테스트 러너를 하나로 묶었으며 Node.js 대체제를 지향한다. 2025년 12월 Anthropic에 인수되어 Claude Code를 받치는 인프라가 되었고, 원래 Zig로 작성했지만 2026년 8월 1.4 버전에서 Rust로 다시 작성했다(🗓️ 2026-12-11).


## 12. 크로스 플랫폼 개발

- ✨[Electron](https://electronjs.org/): 크로스 플랫폼 데스크탑 앱 개발 프레임워크. 오픈 소스고 JavaScript 기반이다. VSCode, Atom(2022년 단종), Notion desktop 등이 이걸로 만들어짐. 
- [Tauri](https://tauri.app/): 크로스 플랫폼 앱 개발 프레임워크(안드로이드나 iOS도 되는 모양). 일렉트론의 경쟁 모델이다. OS의 네이티브 웹 런타임을 활용하며 백엔드는 Rust, 프론트엔드는 JavaScript 기반이다. React나 Vue 등의 대부분의 프론트엔드용 프레임워크를 지원한다. 일렉트론보다 가볍고 빠르며, 더 나은 보안을 장점으로 내세운다.


## 13. 디자인, 다이어그램

### 다이어그램, UML

- [Balsamiq](https://balsamiq.com/wireframes/): 와이어프레임 전용 드로잉 앱. 좋지만 💰 무료 플랜이 없는 게 단점
- [Draw.io](http://www.draw.io)
- [Gliffy](http://www.gliffy.com)
- [StarUML](https://staruml.io/)
- ✨[chart.xkcd](https://timqian.com/chart.xkcd/): JavaScript로 만드는 차트. 결과물은 svg로 나옴. 발로 그린 것 같은 모양새가 특징
- [eraser](https://www.eraser.io/pricing): 마크다운 노트와 드로잉 앱을 합체시킨 신박한 물건. 엔지니어링 팀을 위한 화이트보드라 소개된다. 키보드로 플로우 차트 그리기 수월하다. Diagram as Code, 코멘트 기능 지원. 💰 무료 플랜 있음
- ⭐[Excalidraw](https://excalidraw.com/): 웹 전용 드로잉 앱. eraser에 비해 가볍게 쓰기 좋다. 기본 기능은 무료로 사용 가능하고 워크스페이스나 자동 클라우드 동기화 같은 건 💰 유료
- [Mermaid](https://mermaid.js.org/): 간단한 텍스트 구문을 이용해 다이어그램을 생성해주는 JavaScript 기반 라이브러리. 이런걸 Diagram as Code라고 한다. 플로우 차트, 간트 차트, 클래스 다이어그램, Git 그래프, 시퀀스 다이어그램, ERD 등을 지원한다. 더 자세한 내용은 [여기](https://mermaid.js.org/intro/)서 확인.
- ⭐[tree.nathanfriend.com](https://tree.nathanfriend.com/): 트리 구조의 텍스트 기반 다이어그램을 생성해주는 사이트. 입력한 값은 URL의 쿼리 스트링에 포함되기 때문에 공유가 쉽다.

### 마인드맵

- [XMind](http://www.xmind.net)
- [FreeMind](http://freemind.sourceforge.net/wiki/index.php/Main_Page)

### 와이어프레임, 기획

- [MockFlow](https://www.mockflow.com/)
- [Moqups](https://moqups.com/)
- [Cacoo](https://nulab.com/cacoo/)
- [Wireframe.cc](https://wireframe.cc/)
- [Axure](https://www.axure.com/): 기획안/와이어프레임 작성에 사용하는 앱. 💰 무료 플랜은 없다. 가격은 월 25달러(🗓️ 2024-07-11)

### 디자인 리소스

- [Awesome list of free CSS Generator - DEV Community](https://dev.to/jon_snow789/awesome-list-of-free-css-generator-293k): CSS 코드 생성기 모음
- [component.gallery](https://component.gallery/): CSS 프레임워크와 디자인 시스템 같은 것을 모아놓은 사이트
- ✨[Figma](https://www.figma.com): UI 디자인 툴. 💰 기본은 무료고 비공개 프로젝트를 여러 명에게 공유할 땐 유료
- [Fluent Icons](https://fluenticons.co/): 마소의 오픈 소스 아이콘(Fluent UI System Icons)을 검색해서 받을 수 있는 사이트. 사이트 자체는 마소가 만든건 아님. SVG 혹은 PNG로 받을 수 있다.
- [Framer](https://www.framer.com/): 노코드 웹사이트 빌더. 코드 없이 웹사이트 만드는 게 주요 기능인데, 최소 기능 제품(MVP)이나 개념 증명(POC)에 활용하기 좋다. 제품의 마케팅이나 소개 페이지, 간단한 포트폴리오 등을 빠르게 만드는 데도 좋다.
- [loading.io](https://loading.io/): 로딩 이미지, 패턴, 텍스트 등을 받을 수 있는 사이트. 무료버전인 경우 색 정도밖에 못바꿈.
- [ThemeForest](https://themeforest.net/): 언어, 엔진, 프레임워크 별 테마(HTML과 CSS 묶음. 필요하면 JS까지) 파는 사이트
- [미리캔버스](https://www.miricanvas.com/): 자칭 디자인 플랫폼. 템플릿 활용할 수 있는 간편한 디자인 도구를 제공하며 맞춤 디자인 의뢰도 가능함.


## 14. 네트워크, 보안

### SSH/텔넷/FTP 클라이언트

- [WinSCP](https://winscp.net/eng/download.php)
- [PuTTY](http://www.chiark.greenend.org.uk/~sgtatham/putty)
- [Xshell](http://www.netsarang.co.kr/download/main.html): 💰 유료 라이선스.
- [bitvise](https://www.bitvise.com/ssh-client-download): 서버 딱 하나에 붙는 용도로는 좋다. 여러 서버에 붙으려면 매번 프로필들을 불러와야 해서 불편.
- [MobaXterm](https://mobaxterm.mobatek.net/download.html): 무료 앱 중에서 여러 서버 동시 접속 기능은 그나마...

### VPN

- [OpenVPN GUI](https://github.com/OpenVPN/openvpn-gui): OpenVPN 커뮤니티 버전의 클라이언트 앱. 공식 앱의 이름은 OpenVPN Connect이며 OpenVPN GUI와는 다르다. VPN 설정과 같은 네트워크에서도 앱에 따라 차이가 있을 수 있다. 예를 들어 OpenVPN Connect로 특정 VPN에 붙었더니 인터넷 먹통 현상이 발생했는데, OpenVPN GUI에선 같은 문제가 발생하지 않음.
- [Surfshark](https://surfshark.com): 접속 국가 변조용 💰 유료 VPN

### 트래픽 캡처

- [Fiddler](http://www.telerik.com/fiddler): 네트워크 디버깅 도구. 파폭은 SSL 인증서 때문에 빡칠 수 있다. Windows용 Fiddler Classic은 무료, 크로스 플랫폼판인 Fiddler Everywhere는 💰 유료
- [Wireshark](https://www.wireshark.org/download.html): 패킷 추적 도구.

### IP 확인

- <https://icanhazip.com>: 내 공인 IP만 텍스트로 응답하는 사이트.
- <https://whatismyipaddress.com>: 접속한 PC의 IP 관련 정보를 보여주는 사이트. 예전에 bot이 있었는데 사라짐.
- <https://ipinfo.io>: 접속한 PC의 IP 관련 정보를 보여주는 사이트


## 15. 버전 관리

### Git 클라이언트

- ⭐[Sublime Merge](https://www.sublimemerge.com): Git GUI 클라이언트. 속도가 CLI 수준으로 빠르고 키보드 단축키 지원이 훌륭한 편. 커밋 그래프도 나쁘지 않다. 평가 기간 제한을 강제하지 않아 무료로 계속 쓸 수는 있지만 공식적으로는 평가판이다. 💰 다크 테마와 커스텀 테마 선택은 라이선스 구매가 필요하다. (3년 업데이트가 포함된 영구 라이선스)
- ⭐[Fork](https://fork.dev): Git GUI 클라이언트. 가볍고 그래프가 보기 좋은게 특징. 💰 유료 앱이며 무료 평가판을 제공한다.
- ⭐[Lazygit](https://github.com/jesseduffield/lazygit): Go로 만든 Git TUI(Terminal UI) 앱. 커밋 그래프와 interactive rebase를 지원하며, 줄 단위 스테이징, 체리픽, 이전 커밋 amend, worktree, undo 같은 작업을 단축키로 처리할 수 있다. Windows/macOS/Linux를 모두 지원하고, 릴리즈도 거의 매달 나올 만큼 활발함.
- [gitui](https://github.com/gitui-org/gitui): 레트로 갬성 Mdir 스타일의 TUI 앱. Rust로 만들었고 비동기 git API 덕분에 대형 저장소에서도 처리 속도가 빠르며 메모리를 적게 쓴다. Windows/macOS/Linux 모두 지원함.
- [GitKraken](https://www.gitkraken.com): Git GUI 클라이언트. 편의성은 탑이지만 💰 사설 서버나 비공개 저장소는 유료버전만 가능한 게 단점.
- [SourceGit](https://github.com/sourcegit-scm/sourcegit): 오픈소스 Git GUI 클라이언트. Windows/macOS/Linux를 지원하고 커밋 그래프, interactive rebase, worktree, 이미지 diff, 다크 테마까지 무료로 쓸 수 있다. 한국어 UI를 지원하며 OpenAI 호환 API로 커밋 메시지를 생성하는 기능도 있다. MSYS Git은 지원하지 않아 Windows에서는 Git for Windows가 필요하다.
- [GitHub Desktop](https://github.com/apps/desktop): GitHub 공식 GUI 클라이언트. 단점으로 커밋 그래프 기능을 제공하지 않으며, Windows와 macOS만 지원한다. Linux는 비공식 포크인 커뮤니티 버전밖에 없다.
- [GitButler](https://gitbutler.com): 데스크톱 앱과 `but` CLI를 제공하는 Git 클라이언트. 병렬 브랜치, 스택 브랜치, 무제한 undo가 특징이고 커밋 편집을 드래그 앤 드롭으로 처리한다. AI 에이전트 친화적인 CLI가 강점. 현재는 Fair Source 라이선스이고, 각 버전은 공개 2년 후부터 오픈소스(MIT)로 전환된다. 뭔가 UI가 이질적이라서 좀 별루...

### 보조 도구

- ⭐[gitignore.io](https://www.toptal.com/developers/gitignore): 사용하는 프레임워크, 라이브러리, 런타임을 입력하면 그에 맞는 `.gitignore` 파일을 만들어주는 사이트


## 16. 코드 하이라이팅

- [prismjs](https://prismjs.com/): 코드 하이라이팅 JS 라이브러리. HTML로 작성된 페이지는 어디든 적용할 수 있음. 다운로드할 때 원하는 언어/환경을 선택할 수 있는데, [작성자가 쓰는 조합](https://prismjs.com/download#themes=prism-tomorrow&languages=markup+css+clike+javascript+autohotkey+bash+csv+dart+docker+erlang+git+http+java+javadoc+javadoclike+jsdoc+kotlin+log+markup-templating+nginx+powershell+sass+sql+typescript+yaml&plugins=unescaped-markup+normalize-whitespace)
- [Code Beautify](https://codebeautify.org/code-highlighter): 인라인 코드 하이라이터. 입력한 텍스트에 CSS를 적용해 HTML로 만들어주는 사이트. 코드 블록을 지원하지 않는 메일이나 게시판에서 사용하기 좋다.
- [Color Scripter](https://colorscripter.com): 인라인 코드 하이라이터.
- [hilite.me](http://hilite.me/): 인라인 코드 하이라이터


## 17. 생산성, 관리

### 일정, TODO

- ⭐[Workflowy](https://workflowy.com/): 온라인 할 일 관리 도구
- ✨[ClickUp](https://app.clickup.com/): 온라인 프로젝트 관리 도구. 💰 무료 플랜도 쓸만하고 간트 차트를 제공한다.
- [Calendly](https://calendly.com): 일정 예약 + 스케줄링 자동화 도구. 메일로 일정 맞추는 신박한 기능도 있다.
- [Linear](https://linear.app/): 소프트웨어 개발팀용 이슈 트래커/프로젝트 관리 도구
- [Markwhen: Project planning example](https://markwhen.com/): 코드로 프로젝트 일정 표를 만드는 사이트

### 워크플로 자동화

- [n8n](https://n8n.io/): 오픈 소스 워크플로 자동화 도구. API 호출, 데이터 통합, 스케줄링 등을 통해 애플리케이션 간 워크플로를 자동화. 노코드/로우코드 방식으로 직관적인 워크플로 설계 가능. n8n은 nodemation을 줄인말이고, node-based automation tool이란 뜻이다.
- [Make](https://www.make.com/en/integromat-evolves-to-make): 옛날 이름은 Integromat
- [Zapier](https://zapier.com/)
- [Node-RED](https://nodered.org/)

### 메일 서비스

ℹ️ 메일 시스템은 발신을 담당하는 SMTP 서버, 수신을 담당하는 POP3 혹은 IMAP 서버, 웹 상의 UI를 제공하는 웹메일로 나뉘는데, 이 세 가지를 모두 제공하면 ESP(Email Service Provider, 이메일 서비스 제공자)라고 부른다.

- [stibee](https://www.stibee.com/): 메일 마케팅 서비스. 읽기 쉬운 메일 작성 지원
- [Mailgun](https://www.mailgun.com/): 클라우드 기반 메일 인프라 서비스. 웹 API를 통해서 메일을 발송할 수 있다. 하루 100건은 무료
- [SendGrid](https://sendgrid.com/en-us): 클라우드 기반 SMTP 서비스
- [Resend](https://resend.com/): 개발자 친화적인 이메일 발송 플랫폼. 기존 SendGrid, Mailgun 같은 서비스를 대체하는 현대적인 이메일 API 서비스. Node.js, Python, Go, Rust 등 다양한 언어용 SDK와 깔끔한 REST API/SMTP를 제공해 연동이 쉽다. 💰 무료 플랜은 월 3000개, 하루 100개까지 발송 가능

#### 임시 메일

- [Guerrilla Mail](https://www.guerrillamail.com/): 일회용 메일 서버. 60분 동안만 유효한 메일 주소를 제공.
- [sharklasers.com](https://www.sharklasers.com): 일회용 메일 서버. 이건 꽤 오래감.
- [Firefox Relay](https://relay.firefox.com): 파폭 계정으로 사용한 메일에 별칭을 만들 수 있고, 해당 별칭으로 메일이 오면 파폭이 포워딩 해줌. fㅔ이크 메일을 진짜처럼 쓸 수 있게 해주는 것.
- [InstAddr](https://m.kuku.lu/)
- AdGuard
- Temp Mail

### 결제

- [stripe](https://stripe.com): 결제 대행 웹 앱. 해외판 PG사라고 생각하면 된다. 노션과 험블번들에서 쓰더라.
- [PortOne](https://portone.io/korea/ko): 30분이면 된다는 통합 결제 서비스. 이 서비스는 PG의 PG에 가깝다(?).
- 🚧[i'mport](https://www.iamport.kr): 아임포트. 결제/본인인증 중계 서비스. 지금은 위의 PortOne으로 이름이 바뀌어서 이 주소는 열리지 않는다. 예를 들면 쇼핑몰과 PG사(혹은 신용조회회사)의 중간에 위치한다고 보면 됨.


## 18. AI

### 챗봇, LLM

- [ChatGPT](https://chat.openai.com/): OpenAI의 LLM 챗봇
- [Claude](https://claude.ai/): Anthropic의 LLM 챗봇. 발음은 '클로드'
- [Gemini](https://gemini.google.com/): Google의 LLM 챗봇
- [NotebookLM](https://notebooklm.google.com/): 젬미니 기반의 메모 및 리서치 도구. 일반적인 챗봇이 인터넷이나 미리 학습한 데이터를 기반으로 답변하는 것과 다르게, 사용자가 직접 업로드한 자료(PDF, 텍스트, 웹사이트 등) 내에서만 데이터를 찾아 답변하는 게 특징이다.
- [Grok](https://grok.com/): xAI의 LLM 챗봇
- ✨[Jev](https://typesafe.ai/): TypeSafe AI의 System One 모델. LLM의 지식은 유지하되 텍스트 생성을 버리고, 상태와 함께 선택지가 정해진 질문(Choice, Score, Noul)을 보내면 판단과 확률, 신뢰도만 내놓는다. 토큰을 하나씩 생성하지 않고 답을 한 번에 내기 때문에 기존 최고 성능 모델보다 40~200배 빠르고(응답 70~500ms) 약 444배 저렴하다고 한다. 분류, 라우팅, 점수 매기기처럼 코드 안의 판단 로직용으로 적합하다. 💰 입력 토큰 종량제($0.042/MTok), 출력 토큰은 무료. 🗓️ 2026-09-24 기준, 누구나 가입 가능하다고 공지했지만 실제로는 가입이 안 된다.

### 로컬 실행용 오픈 웨이트 모델

ℹ️ 모델 파일을 한 번 내려받으면 인터넷 없이 내 PC에서 돌릴 수 있는 모델들. 실행하려면 Ollama나 LM Studio 같은 실행 앱이 따로 필요하다.

- [Gemma 4](https://deepmind.google/models/gemma/gemma-4/): Google DeepMind의 오픈 웨이트 AI 모델. Gemini 3와 같은 기술로 만들었으며, 폰에서도 도는 E2B/E4B부터 PC용 26B MoE, 31B까지 여러 크기로 제공한다. 전 모델이 이미지와 영상을 입력으로 받고, 함수 호출과 JSON 출력을 기본 지원해 에이전트 용도로도 쓸 수 있다. Apache 2.0 라이선스라 상업적으로도 자유롭게 쓸 수 있다. 🗓️ 2026-04-02 공개.
- [Qwen](https://qwen.ai/): 알리바바의 오픈 웨이트 AI 모델 시리즈. Hugging Face와 Ollama에서 가장 많이 내려받는 오픈 모델 계열 중 하나로, 1B 미만 초소형부터 대형까지 크기가 다양해 PC 사양에 맞춰 고르기 좋다. 최신 Qwen 4는 100만 토큰 컨텍스트와 이미지 입력을 지원하고 코딩과 에이전트 작업에 강하다. 최신 모델은 Apache 2.0 라이선스다. 🗓️ 2026-12-05 기준, Qwen 4는 35B-A3B 모델(양자화 버전 약 36GB) 하나만 공개됐다.
- [gpt-oss(Open Source Software)](https://openai.com/index/introducing-gpt-oss): OpenAI의 오픈 웨이트 AI 모델. 20B와 120B 두 가지 크기가 있으며, 20B는 메모리 16GB 정도의 PC에서도 돌아간다. 추론 강도(low/medium/high) 조절, 함수 호출, 구조화된 출력을 지원하고 추론 과정을 전부 볼 수 있다. 텍스트 전용이라 이미지 입력은 안 된다. Apache 2.0 라이선스. 🗓️ 2025-08 공개.

### 코딩 에이전트

- [Cursor](https://www.cursor.com/): Anysphere의 에이전트 기반 코드 에디터. 일렉트론 + 모나코 에디터 기반이라 VSCode와 인터페이스가 매우 유사하다.
- [Devin Desktop](https://devin.ai/): Cognition의 에이전트 기반 코드 에디터. 이쪽도 VSCode와 모양이 유사하다. 원래는 Windsurf(Codeium 개발)였는데 인수되면서 이름이 바뀌었다.
- ⭐[Claude Code](https://claude.com/ko/product/claude-code): Anthropic의 CLI 기반 에이전트 서비스. 별도의 GUI 툴 없이 로컬 터미널 환경에서 실행된다. 💰 유료 플랜 전용
- [Codex](https://openai.com/codex/): OpenAI의 ChatGPT 기반 AI 코딩 에이전트 서비스. IDE의 플러그인이나 CLI 형태로 사용할 수 있다.
- ✨[omp(oh-my-pi)](https://omp.sh/): Stencil Labs의 오픈 소스 CLI 코딩 에이전트. Mario Zechner의 코딩 에이전트 Pi를 포크해 코딩 작업 중심으로 확장했고, 검색/셸/AST 처리 같은 무거운 작업은 Rust 네이티브 코어가 맡는다. LSP와 DAP를 내장해서 정의 찾기나 디버거 같은 IDE 기능을 에이전트가 직접 쓴다. 60개 이상의 모델 제공자를 지원하며 macOS/Linux/Windows에서 실행된다.
- [Junie](https://www.jetbrains.com/junie/): JetBrains의 코딩 에이전트
- [v0](https://v0.app/): Vercel의 프론트엔드에 특화된 UI 생성 플랫폼. 자연어로 만들고 싶은 웹 화면이나 컴포넌트를 설명하면 React, Next.js, Tailwind CSS, Shadcn UI 등을 활용하여 실제로 작동하는 웹 코드를 즉시 생성해 준다. 웹 기반이라 그런건지, 좀 느리고 프로젝트의 커밋과 파일을 잘 인식하지 못한다. 🗓️ 2026-08-29 기준, 체감상 Mini 모델은 성능이 너무 떨어지고 Pro는 겨우 Claude Sonnet 5 쓰면서 크레딧 소모가 너무 빠르다. (디자인 작업 바이브 코딩은 원래 그런건지...? 🤔)
- [MagicPath AI](https://www.magicpath.ai/): 자연어 기반 프롬프트로 실제 작동하는 프로덕션 레벨의 프론트엔드 코드를 생성하는 AI 도구. 완성된 컴포넌트를 브라우저에서 확인하는 건 무료, 💰 코드 생성부터는 유료다. 
- [Stitch](https://stitch.withgoogle.com/)
- [Readdy](https://readdy.ai/)

### 코딩 모델 구독

- [OpenCode Go](https://opencode.ai/v2/docs/console/go/): 여러 코딩용 AI 모델을 API 키 하나로 이용하는 구독 서비스. OpenCode뿐 아니라 요청 형식과 세션 식별 요건을 충족하는 다른 코딩 에이전트에서도 사용할 수 있다. 모델별로 5시간, 주간, 월간 사용량 제한이 있다. 💰 월 구독형이며 사용량이 더 많은 Go Plus와 팀용 Go Teams도 제공한다. 🗓️ 2026-10-29 기준.
- [Command Code GOAT](https://commandcode.ai/docs/plans/goat): Command Code의 코딩 모델 구독 플랜. 여러 오픈 모델과 상용 모델을 CLI에서 골라 쓰거나, OpenAI/Anthropic 호환 API로 다른 에이전트에 연결할 수 있다. 모델마다 제공 크레딧이 다르며 5시간, 주간, 월간 사용량 제한이 있다. 💰 월 구독형이며 한도 초과 시 사용할 크레딧을 별도로 구매할 수 있다. 🗓️ 2026-10-29 기준.

### 자율 실행형 에이전트

- [OpenClaw](https://openclaw.ai/): 로컬 환경에서 돌아가는 오픈 소스 자율 AI 에이전트. 단순 대화형 챗봇이 아니라 사용자 OS를 직접 제어할 수 있는 권한을 가지고 있어서, 텔레그램/슬랙/디스코드 같은 메신저로 원격에서 명령을 내려 로컬 작업을 수행하게 할 수 있다. 앤트로픽과의 상표권 문제로 Clawdbot -> Moltbot을 거쳐 지금 이름으로 정착함.
- ⭐[Hermes Agent](https://hermes-agent.nousresearch.com/): Nous Research의 자율형 오픈 소스 AI 에이전트. 작업 경험을 바탕으로 스스로 스킬을 만들고 개선하며, 기억을 축적하는 학습 루프를 내장하고 있음. CLI, Docker, 백엔드 서버 환경 등에서 독립적으로 실행할 수 있고, 메신저 봇이나 API 서버 형태로도 활용할 수 있음. 💰 에이전트 자체는 무료지만, 연결하는 모델이나 외부 서비스에 따라 API 사용료나 구독 비용이 별도로 발생함.
- [Hermit](https://hermit-ai.com/): 파일 중심(File-first)의 자율형 AI 애플리케이션 런타임. Git 저장소 안에서 에이전트의 역할, 데이터, 워크플로 등을 파일로 관리하며, Hermes와 비슷하게 자신의 프롬프트/스킬/워크플로를 개선하는 학습 루프를 내장하고 있음. 자율 에이전트이면서 파일과 Git을 기반으로 지속적으로 진화하는 애플리케이션 시스템을 만드는 데 초점을 둔 프로젝트.
- [Claude Cowork](https://claude.com/product/cowork): Claude Code의 에이전틱 아키텍처를 코딩 밖 업무로 확장한 서비스. 작업 목표만 지정하면 로컬 파일과 외부 도구를 다루며 여러 단계 작업을 자율 수행함. 클라우드 세션(베타)이라 데스크톱을 닫아도 계속되고 웹/데스크톱/모바일을 오가며 이어 쓸 수 있음. Skills, Plugins, Connectors를 활용하며 서브에이전트 병렬 처리가 강점. 💰 유료 플랜 전용 🗓️ 2026-09, [Cowork 브랜드는 사라지고 일반 채팅에 통합되는 중](https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork).

### 에이전트 개발 환경(ADE) / 오케스트레이션

#### ADE (Agentic Development Environment)

- ✨[Orca](https://www.onorca.dev/): 여러 AI 코딩 에이전트의 CLI를 실행/관리하는 오픈 소스 ADE. 여러 에이전트를 각각 독립된 Git worktree에서 병렬로 실행하고, 작업 상태와 코드 diff 등을 한곳에서 관리할 수 있다. ⚠️ 에이전트들을 대신 오케스트레이션하거나, 사용량 소진을 감지하고 자동 전환하는 에이전트 라우터는 아니다. 그리고 Orca 자체는 GUI 툴이지만 에이전트는 CLI로 실행하기 때문에 CLI에 익숙하지 않으면 영 그렇다.
- [Google Antigravity](https://antigravity.google/): Google의 에이전틱 개발 플랫폼. 여러 로컬 에이전트를 병렬로 관리하는 데스크톱 앱(웹 앱도 있음)을 중심으로 CLI, 에이전틱 IDE, IDE 확장 프로그램, Python SDK를 함께 제공한다. 에이전트가 백그라운드에서 서브에이전트를 띄우고 브라우저를 직접 조작하며, 예약 작업으로 반복 작업을 자동화한다. Orca와 달리 외부 코딩 에이전트를 연결해 관리하기보다는 Gemini 모델 중심의 자체 에이전트를 쓴다. 💰 무료 플랜은 매주 갱신되는 기본 할당량과 일부 Gemini 모델만 제공한다. Google AI Pro/Ultra 구독 시 할당량이 늘고 상위 Gemini 모델과 Claude 모델을 쓸 수 있으며, 조직은 Google Cloud(Gemini Enterprise)로 이용한다. (🗓️ 2026-12-09 기준)
- [JetBrains Air](https://www.jetbrains.com/air/): JetBrains의 에이전틱 개발 환경(ADE). 여러 코딩 에이전트를 실행하고 결과를 리뷰하는 작업 공간으로, IDE 2026.3부터 기본 포함되며 웹(Air Teams)과 CLI로도 쓸 수 있다. Junie, Claude Code, Codex, Copilot 등을 골라 쓰고 나머지는 ACP로 연결한다. 세션마다 Git worktree를 따로 두어 병렬로 돌리고, IDE의 diff와 검사 도구로 변경을 리뷰한다. IDE에서는 Junie 플러그인과 AI Assistant의 자리를 이어받았다. 💰 로컬 세션은 기존 공급사 구독이나 API 키로 쓸 수 있어 JetBrains AI 구독이 필수는 아니다. JetBrains AI 크레딧을 쓰면 공개 API 요율로 차감되고, 클라우드 실행에는 JetBrains AI 구독이 필요하다. (🗓️ 2026-12-17 기준, Junie Lite 모델은 2026-12-31까지 무료)

#### 에이전트 오케스트레이션

- 🚧[claude-code-mux](https://github.com/9j/claude-code-mux): 다중 AI 모델의 통합 관리와 모델 자동 변환을 Rust로 구현한 고성능 라우팅 프록시. 사용자용 AI 서비스 엔드 포인트와 AI 모델 사이에서, 실시간으로 상황에 맞게 모델을 선택해주는 일종의 게이트웨이이자 미들웨어 역할을 한다. 비용 최적화와 서비스 안정성 향상 목적으로 사용한다. 🚧 2026년 2월 18일부터 archived 상태다.

### ADK (Agent Development Kit)

ℹ️ ADK: AI 에이전트를 조립하고 관리하는 개발 프레임워크

#### Framework/Harness 레이어

이 목록은 추상화 레벨이 높은 순에서 낮은 순으로 나열함. (추상화 레벨 높을 수록 실행 세부사항을 많이 숨김)

- [Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk/): Claude Code를 실제로 돌리는 엔진(agent loop, 툴 관리, 컨텍스트 관리)을 Python/TypeScript 라이브러리로 그대로 꺼내 쓸 수 있게 만든 SDK. 파일 읽기/쓰기, bash 실행, MCP 확장 같은 도구들이 기본 내장되어 있고, 개발자가 시스템 프롬프트/툴셋/권한 범위를 코드로 직접 짜서 용도별 에이전트를 만드는 방식. 예전 이름은 'Claude Code SDK'. ℹ️ 공식적으론 Anthropic 모델만 쓸 수 있다고 하는데... API 게이트웨이를 중간에 붙여서 저렴한 모델로 바꿔치기하는 꼼수(budget mode)가 있다. 
- [CrewAI](https://docs.crewai.com/): 에이전트에게 역할, 목표, 배경 이야기를 하나씩 정해줘서 여러 에이전트가 한 팀처럼 나눠서 일하게 만드는 프레임워크. "너는 리서처, 너는 작가"처럼 배역을 나눠주는 방식이라 구조가 직관적이고 배우기 쉬움. 주요 사용자층은 소프트웨어 개발자, 자동화 시스템 개발자, 빠르게 뭔가 만들어보고 싶은 팀
- [Microsoft AutoGen/AG2](https://microsoft.github.io/autogen/): Microsoft의 ADK. 단, AG2는 AutoGen 원작자들이 2024년에 갈라져 나와 만든 커뮤니티 포크라서 Microsoft 제품은 아니다. 여러 에이전트끼리 서로 대화하면서 문제를 풀게 하는 프레임워크. 에이전트들끼리 알아서 얘기하다가 필요하면 사람이 중간에 끼어들 수도 있게 유연하게 짜여 있음. 주요 사용자층은 AI 연구자, 시스템 아키텍트, 백엔드 개발자
- [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/): OpenAI의 ADK. 에이전트 간 작업 넘기기(handoff)와 도구 호출을 최소한의 코드로 구현할 수 있게 해줘서 간결함. 주요 사용자층은 OpenAI API 기반 앱 개발자, 빠른 프로토타이핑이 필요한 개발자다. 예전 이름은 🦗Swarm.
- [Google ADK](https://adk.dev/): Google이 만든 에이전트 개발 도구. 단일 에이전트부터 계층적으로 얽힌 멀티 에이전트 시스템까지 구축, 디버깅, 배포를 종합적으로 지원함. 스트리밍과 멀티모달 처리에 특히 강함. 주요 사용자층은 Google Cloud/Vertex AI 기반 엔지니어, 멀티모달 AI 개발자
- [LangGraph](https://docs.langchain.com/oss/python/langgraph/): LangChain 기반으로, 에이전트의 상태와 흐름을 '그래프(노드와 화살표)' 형태로 정밀하게 제어할 수 있는 프레임워크. 조건부 분기나 복잡한 프로덕션 워크플로를 짤 때 유용함. 주요 사용자층은 백엔드 개발자, AI 엔지니어, 엔터프라이즈 솔루션 개발자

#### Runtime 레이어

- ✨[Cloudflare Agents SDK](https://developers.cloudflare.com/agents/): Cloudflare의 서버 인프라(Workers + Durable Objects) 위에서 AI 에이전트를 실행할 수 있게 해주는 SDK. 상태 저장, 실시간 연결(WebSocket), 스케줄링 등을 쉽게 구현할 수 있게 해줌. 단, 에이전트가 어떻게 생각하고 행동할지는 SDK가 정해주지 않음. Framework/harness 계열 ADK와 함께 사용할 수 있는 하부 인프라 역할이라 보면 됨. 💰 SDK 자체는 무료인데, Cloudflare 인프라 사용량에 따라 과금될 수 있음.

### AI 모델용 API 게이트웨이

공통적으로 비용과 가용성을 고려해 요청을 적절한 provider로 라우팅하거나, 요청 실패 시 다른 provider로 전환하는 routing/fallback 기능을 제공한다.

- ✨[OpenRouter](https://openrouter.ai/): 여러 AI 모델의 API를 하나로 묶어 제공하는 AI 모델용 API 게이트웨이. 하나의 API와 사용법으로 Claude, GPT, Gemini, Llama 등 다양한 모델을 사용할 수 있으며, 요청에 따라 적절한 모델을 자동으로 선택하는 Auto Router도 제공한다. 💰 게이트웨이 API는 유료임
- [LiteLLM](https://www.litellm.ai/): 오픈 소스 AI 게이트웨이. 직접 서버를 띄워서 사용하는 방식이라, 모델 추론 비용에 별도의 게이트웨이 비용이 추가(markup)되지 않는다.
- [Portkey](https://portkey.ai/): AI API의 운영 및 관리에 초점을 둔 AI 게이트웨이 플랫폼. 캐싱, 가드레일, 사용량 및 비용 관리 등의 기능을 제공하며, 게이트웨이 자체는 오픈 소스로도 제공한다. 💰 프리미엄 버전의 게이트웨이 너낌

### AI 개발 도구

#### 프롬프트/스킬

- [Taste Skill](https://www.tasteskill.dev/): 코딩 에이전트가 흔하고 촌스러운(generic slop) UI 대신 감각적이고 고품질의 프론트엔드 디자인을 생성하도록 지시어(prompt) 및 규칙을 제공한다. (🤔 요즘 엄청 인기던데, 다들 이거 쓰면 오히려 이게 '전형적이고 흔한' 스타일 되는 거 아님?)
- [Hallmark](https://www.usehallmark.com/): AI가 생성하는 진부하고 전형적인 디자인 스타일을 회피하도록 하는 AI 코딩 에이전트용 규칙 및 지침 패키지
- ✨[Karpathy Skills](https://github.com/multica-ai/andrej-karpathy-skills): Andrej Karpathy가 지적한 LLM 코딩의 고질병(멋대로 가정하기, 과한 추상화, 요청과 무관한 수정)을 막는 `CLAUDE.md` 지침 파일. 코딩 전에 생각하기, 단순함 우선, 필요한 부분만 수정, 검증 가능한 목표 기반 실행의 4가지 원칙으로 구성된다.
- [Superpowers](https://github.com/obra/superpowers): 코딩 에이전트용 스킬 모음이자 개발 방법론. 바로 코드부터 짜지 않고 브레인스토밍으로 요구사항을 정리한 뒤, 설계 승인, 구현 계획 작성, 서브에이전트 기반 구현, TDD, 코드 리뷰, 브랜치 마무리 순서로 진행하게 한다. 스킬이 상황에 맞춰 자동으로 실행되어 따로 호출할 필요가 없다. Claude Code 공식 플러그인 마켓플레이스에 있고 Codex, Cursor, Gemini CLI 등 여러 에이전트를 지원한다.
  - ✨[Verification Before Completion](https://github.com/obra/superpowers/blob/main/skills/verification-before-completion/SKILL.md): 에이전트가 작업 완료나 테스트 통과를 주장하기 전에 검증 명령을 직접 실행하고 결과를 확인하도록 강제하는 스킬. 추측성 표현이나 서브에이전트의 성공 보고를 그대로 믿는 것을 경고 신호로 본다. Superpowers에 포함된 스킬로, Superpowers를 이미 설치했다면 별도로 설치하지 않아도 된다.
- ✨[Attention Span](https://github.com/alexgreensh/attention-span): Claude Code용 ADHD 친화적 출력 스타일(output style) 모음. 코딩 능력은 그대로 두고 답변 방식만 바꿔서, 결론부터 짧게 말하고 훑어보기 쉽게 만든다. Attention-kind, Spartan, Rundown 세 가지 스타일이 있고, 자체 벤치마크 기준 출력량이 평균 43% 정도 줄어든다고 한다.
- ✨[Anti Slop](https://github.com/dmmulroy/anti-slop): AI가 흔히 만드는 근거 없는 TypeScript/JavaScript 패턴(`unknown` 남용, 연쇄 타입 단언, 모듈 모킹 등)을 막는 Oxlint 규칙 모음. 소스를 저장소에 복사(vendoring)해 고쳐 쓰는 방식이며, 함께 제공하는 에이전트 스킬이 복사와 lint 설정을 대신 해준다.
  - [anti-slop-py](https://github.com/infoslack/anti-slop-py): Anti Slop을 Python으로 옮긴 lint 규칙 모음. Ruff 설정, mypy strict 옵션, Flake8 플러그인 세 도구에 규칙을 나눠 담았다. `dict[str, Any]`, 설명 없는 `cast`, `mock.patch` 등을 막으며, Pydantic/FastAPI 전용 규칙 그룹도 있다.

#### 코드/프로젝트 분석

- ⭐[Repomix](https://repomix.com/): 코드베이스를 분석해서 XML이나 마크다운 파일 하나로 묶어주는 Node.js 패키지로, AI가 읽기 좋은 구조로 만들어준다. 에이전트를 쓰지 않거나, 비공개 저장소일 때 유용하다. 웹 버전도 제공한다. `.gitignore` 설정이 있으면 알아서 제외해준다. 로컬에서도 사용할 수 있는데, AI한테 요약 파일 만들어줄거면 마크다운보다 XML이 좋다. AI 토큰 아끼고 싶으면 이런 옵션들 쓰면 되는데: `repomix  --remove-empty-lines --remove-comments --no-file-summary --compress --include 포함하길원하는파일을앤트패턴으로`, 압축 옵션인 `--compress`는 Java 어노테이션도 지워버리니 주의해서 사용해야 함. `repomix.config.json`로 구체적인 설정을 추가하거나 `.repomixignore`로 무시할 파일을 지정할 수 있다.
- [Design Extractor](https://www.design-extractor.com/): 웹사이트 디자인 파쿠리 서비스. URL을 입력하면 색상 팔레트, 타이포그래피, 여백, CSS 변수, Tailwind 토큰, shadcn/ui 테마 등을 분석해 `DESIGN.md` 문서로 정리해준다.
- [designlang](https://www.designlang.app/): 웹사이트 디자인 파쿠리 서비스 2. 로컬 설치형 CLI 툴이고 🎁 오픈 소스다.
- [getdesign.md](https://getdesign.md/): AI 코딩 에이전트에 적용할 디자인 시스템 라이브러리. 유명 브랜드의 색상같은 주요 스타일과 타이포그래피, 컴포넌트 명세 등을 마크다운 파일로 정리해 제공한다. 💰 일부 브랜드와 심화 기능은 유료다. ℹ️Figma에서 동일한 기능을 무료로 제공한다는 정보가 있음.
- ✨[REA](https://rea.tools/): 코딩 에이전트에 리버스 엔지니어링 도구를 붙여주는 오픈 소스 MCP 서버. 에이전트 자체가 아니라, 설치하면 MCP 연결과 조사용 스킬이 함께 등록되고 Codex, Claude Code 같은 에이전트가 이를 호출해 소스 코드가 없는 실행 파일, JavaScript/Electron 앱, Android APK, .NET 어셈블리, 웹사이트 등을 분석한 뒤 기능을 설명하거나 재구현한다. 네이티브 바이너리를 깊이 분석하려면 Hopper, Ghidra, IDA 중 하나가 따로 필요하다. 같은 분석을 CLI로도 실행할 수 있다.

#### 웹 데이터 수집/정제

에이전트와 MCP로 연결해 웹 정보를 정제하고 불필요한 토큰 사용을 줄일 수 있게 해주는 서비스들이다.

- ✨[Firecrawl](https://firecrawl.dev): 웹사이트의 구조와 데이터를 마크다운이나 JSON 형태로 만들어주는 API 기반 웹 스크래핑/크롤링 서비스. JavaScript 기반 동적 페이지 렌더링, 프록시 로테이션, 안티봇 대응 등을 지원한다. 💰 무료 플랜 있음
- [Crawl4AI](https://docs.crawl4ai.com/): 오픈 소스 LLM용 웹 크롤러/스크래퍼. 🔧 로컬에 설치해 사용하는 방식이라 요금 부담은 없지만, 프록시/안티봇 대응 등의 부가 기능은 직접 구성해야 하는 것이 단점
- [Apify](https://apify.com/): 웹 스크래핑, 데이터 추출, 브라우저 자동화 등을 제공하는 웹 데이터 플랫폼. 💰 무료 플랜 있음
- [Tavily](https://tavily.com/): AI 에이전트용 웹 검색/콘텐츠 추출/크롤링 API. 💰 무료 플랜 있음
- [Jina Reader](https://jina.ai/reader/): URL을 입력하면 웹페이지를 LLM 친화적인 Markdown으로 변환해주는 웹 콘텐츠 추출 API.
- [ZenRows](https://www.zenrows.com/): 동적/차단된 웹사이트에서도 데이터를 가져올 수 있는 API 기반 웹 스크래핑 서비스. 💰 무료 플랜 있음

#### GitHub 코드 탐색

- [GitMCP](https://gitmcp.io/): GitHub 저장소의 전체 코드베이스를 MCP 서버(AI-accessible documentation hubs)로 만들어준다. Gitingest가 만드는 파일은 용량이 매우 커서 LLM에 그대로 제출하면 토큰을 많이 잡아먹는데, 만약 LLM 토큰을 아끼고 싶다면 이쪽이 좋다. GitHub 저장소 URL에서 `hub.com`을 `mcp.io`로만 바꿔주면 결과가 나온다.
- [Gitingest](https://gitingest.com/): Git 저장소의 전체 코드베이스를 LLM에 최적화된(prompt-friendly text) 마크다운 파일 하나로 만들어주는 사이트. GitHub 저장소 URL에서 `hub`만 `ingest`로 바꿔주면 바로 결과를 받아볼 수 있다.
- [DeepWiki](https://deepwiki.com/): Git 저장소를 분석해서 사람이 읽기 위한 개요 문서를 만들어준다. 이 문서는 해당 코드베이스가 어떻게 작동하는지, 구조가 어떤지를 다이어그램과 함께 설명한다. 추가 질문을 답변해주는 AI 채팅도 지원함. 비공개 저장소는 Devin 계정과 연결해야 하는데, 💰 유료인지 아닌지는 안해봐서 몰?루

#### 기타

- [Teachable Machine](https://teachablemachine.withgoogle.com/): Google 티처블 머신. 초등학생도 사용할 수 있는 웹 기반 머신 러닝 도구다. 이미지, 오디오, 자세(pose) 인식 모델을 만들 수 있다.
- [FUTUREPEDIA](https://www.futurepedia.io/): AI 관련 도구 모음 사이트
- [GPTForge](https://gptforge.net/): GPT를 활용한 웹앱, 툴, 앱 등을 모아놓은 사이트. 누가 따로 모으는 게 아니라 만든 사람들이 껴달라고 신청하는 것 같다.
- [Tabnine](https://www.tabnine.com/): 코파일럿 같은 코드 어시스턴트. 특징으로는 내 코드에서 모델을 학습한다는 것. 개인의 코딩 패턴, 팀 전체의 코딩 스타일 등을 학습하고 여기에 맞춰 코드를 추천해 준다고 한다. 로컬 기반 학습이라 데이터 유출 문제에서도 안심등심.
- [Hugging Face](https://huggingface.co/): AI 모델, 데이터셋, 머신러닝 코드를 공유하고 활용할 수 있는 AI 플랫폼이다. 다양한 오픈 소스 AI 모델을 검색/다운로드하거나 API를 통해 사용할 수 있고, 모델 학습과 평가에 필요한 데이터셋도 제공한다.


## 19. 모바일

- [browser-deeplink](https://github.com/hampusohlsson/browser-deeplink): 브라우저에서 앱 실행
- [Samsung DeX](https://www.samsung.com/us/apps/dex/): 삼성 갤럭시 기기를 모니터에 연결해 데스크톱과 유사한 멀티 윈도우 환경으로 확장해주는 갤럭시 전용 기능. 연결하면 모니터엔 데스크톱 워크스페이스가, 기기 화면엔 트랙패드/키보드가 뜨는 화면 확장 방식이라 단순 미러링과는 다르다. 2017년 갤럭시 S8에 처음 탑재됐고, USB-C 케이블이나 Miracast 기반 무선으로 연결한다. Windows/macOS용 DeX PC 앱은 One UI 7부터 단종됐지만, 기기 자체에서 진입하는 DeX 모드는 계속 지원된다. 한때 지원하던 "Linux on DeX"는 안드로이드 10부터 중단됐다.
- [Shotluma](https://shotluma.com/): iOS 앱스토어용 스크린샷 세트를 만드는 브라우저 기반 오픈소스 에디터. 앱 설명과 원본 스크린샷을 넣으면 AI 에이전트가 세트 전체를 디자인하는데, 이미지 한 장으로 뭉개지 않고 텍스트, 그라데이션, 도형, 기기 프레임을 편집 가능한 레이어로 배치하므로 생성 후 손으로 고치기 쉽다. AI 기능은 사용자의 AI 제공자 API 키로 작동하며 AI 없이 수동 편집만 해도 된다. 구글 플레이 규격은 아직 미지원이라 수동으로 비율 조정 필요함.


## 20. 기타 유틸리티

### 미분류

- ✨[mockaroo](https://www.mockaroo.com/): mock 데이터(더미 데이터, 가짜 데이터) 만들어주는 사이트
- 🚧[Small Dev tools](https://smalldev.tools/): 인코딩/디코딩, formatter, 테스트 데이터 생성 등 개발에 필요한 웹 도구 모음.
- [Itty bitty](https://itty.bitty.site): 간단한 서식의 글을 작성하고 URL로 공유하는 사이트. 데이터베이스를 사용하지 않고 URL에 작성한 글 내용이 모두 담겨있는 게 특징. 설명서는 [여기에](https://github.com/alcor/itty-bitty/wiki/).
- [TypeForm](https://www.typeform.com): 설문 조사용 웹사이트. 여태 봤던것 중 가장 깔끔. 💰 유료일듯?
- [Chatbase](https://www.chatbase.co/): 웹사이트에 위젯처럼 간단히 추가할 수 있는 AI 챗봇.
- [ON24](https://www.on24.com/): 웨비나(Webinar, 웹 세미나) 서비스 사이트. Why Slack에서 쓰길래 줍줍
- [Mozilla Monitor](https://monitor.mozilla.org): 예전 이름은 Firefox Monitor. 다른 사이트 가입할 때 사용한 내 계정 정보가 털렸는지 안털렸는지 알려줌
- [evanw: Source Map Visualization](https://evanw.github.io/source-map-visualization/): JavaScript 소스 맵 시각화 도구
- [sokra: source-map-visualization](https://sokra.github.io/source-map-visualization/): JavaScript 소스 맵 시각화 도구
- [Meta Tags](https://metatags.io/): 메타 태그 만들어주는 사이트.
- ⭐[Emmet](https://emmet.io/): 예전 이름은 Zen Coding. 마크업이나 CSS 코드를 짧은 문법을 통해 자동으로 확장해주는 코드 단축 도구. 웬만한 편집기나 IDE에는 기본으로 포함되어 있다.
- [Advent of Code](https://adventofcode.com/): 매년 일정 시간마다 하나씩 공개되는 프로그래밍 퍼즐 사이트. 모든 언어로 풀 수 있음. ~~UI에서해커냄새가난다~~

### CLI HTTP 클라이언트

- ✨[xh](https://github.com/ducaale/xh): Rust로 만든 HTTPie 클론. `key:=value` 같은 문법으로 JSON 요청 바디를 간결하게 작성할 수 있어 따옴표 이스케이프 부담이 적고, 기본 출력이 pretty-print JSON이라서 사람이 읽기 쉬운 형태다. HTTP 요청과 응답을 빠르게 확인하기 좋은 유틸리티. 단일 바이너리로 배포되어 설치와 실행이 가볍다.
- ✨[hurl](https://hurl.dev/): `.hurl` 파일에 HTTP 요청과 응답 검증(assert)을 선언해두고 반복 실행하는 도구. curl 명령을 Hurl 형식으로 변환할 수 있어서(`hurlfmt --in curl`), 자주 쓰는 curl 명령을 API 테스트 파일로 저장해두기 좋다. 문서화되지 않은 특이한 현상(quirk)이나 코드 변경으로 기존 기능이 망가지는 것(regression)을 가볍게 확인하는 스모크 테스트 용도로 활용하기 좋다.

ℹ️ 스모크 테스트: 모든 경우를 꼼꼼하게 검증하는 것이 아니라 "기본적인 것부터 살아 있나?"를 확인하는 테스트

### 문서화

- [GitBook](https://www.gitbook.com/): 마크다운으로 웹 문서 만드는 사이트. 웹에서 직접 에디트도 가능하지만 도저히 쓸 물건이 아니라서(다국어 입력하다 보면 먹통됨) 마크다운이나 노션으로 작성한 후 복붙해야 됨. 문서 버전 관리보단 완성된 결과물의 출판용으로 적합한 서비스.
- ✨[Mintlify Wiki](https://www.mintlify.com/wiki): Markdown으로 작성한 문서를 기반으로 검색, 탐색, 버전 관리 등을 지원하는 웹 문서 사이트를 만들어주는 서비스. 개발 문서, API 문서, 지식 베이스 등을 깔끔한 웹사이트 형태로 게시할 수 있다.

### 시스템 유틸리티

- ⭐[Microsoft PowerToys](https://learn.microsoft.com/en-us/windows/powertoys/install): Windows 고급 사용자를 위한 유틸리티 모음. Color Picker, 항상 위, 마우스 찾기, PowerToys Run(Windows판 Spotlight) 같은 기능을 추가해 준다. 그 중 가장 쩌는건 **PowerRename**(이제 파일명 바꾼다고 코딩 안해도 됨 🥹) 
- [Caffeine](https://www.zhornsoftware.co.uk/caffeine/index.html): ~~월급루팡의 필수품~~ 일정시간마다 입력을 발생시켜 절전이나 수면모드로 진입하지 않게 하는 앱. 개발사는 Zhorn Software
- [RunCat](https://runcat-dev.github.io/RunCat365/): CPU 사용량이 높을 수록 다리가 빨라지는 고양이. 트레이에 거주함. ⚠️ PC 구리면 이것 띄워두는 것도 부담이다
- ⭐[SoundSwitch](https://soundswitch.aaflalo.me): 오디오 장치가 둘 이상일 때 출력 선택을 단축키로 변경할 수 있음
- ⭐[Meld](https://meldmerge.org/): GUI diff 앱. Linux(GNOME)용으로 만들어졌고 Windows 빌드도 공식 제공한다. 파일 비교 후 머지까지 할 수 있고 3-way merge도 가능. macOS는 지원하지 않는다.
- [WinMerge](https://winmerge.org/): Windows용 오픈소스 diff/머지 앱. 파일과 디렉터리를 비교하고 머지할 수 있으며 3-way 비교도 지원한다. 텍스트뿐 아니라 이미지, CSV/TSV(표 형식) 비교도 가능하고, 7-Zip을 이용한 압축 파일 비교와 패치 파일 생성도 된다. 탐색기 우클릭 메뉴에 통합되며 Git 등의 외부 diff 도구로도 쓸 수 있다. Windows 네이티브 앱이라 GTK 기반인 Meld보다 빠르고 지원하는 기능이 많다.
- ⭐[Everything](https://www.voidtools.com/ko-kr/): Windows용 파일 검색 유틸리티. 파일 100만 개 색인이 1분 정도면 끝나는 미친 성능을 자랑한다. ~~마소는대체뭐하냐~~ 설정에서 `탐색기에 우클릭 메뉴 추가` 체크하고 사용할 것. 검색 연산자도 제공하는데, 예를 들어 파일이나 디렉터리가 `A`이고 `B`라는 내용을 포함하는 파일을 찾으려면 `A content:B`라고 쓴다. 더 많은 내용은 [여기](https://www.voidtools.com/ko-kr/support/everything/search_syntax/ "Search Syntax") 참고. ⚠️ 설치하면 기본적으로 백그라운드에 계속 떠있는데 PC가 구리면 이것도 은근 부담되니 설정에서 끄는 게 좋음
- [FFmpeg](https://ffmpeg.org/): CLI 방식의 동영상 변환/편집 도구. [니콜라스 유튜브 \| FFmpeg 소개 영상](https://www.youtube.com/watch?v=z2iodiQW0fg)
- [CPU-Z](https://www.cpuid.com/softwares/cpu-z.html): 설치된 컴퓨터의 하드웨어 스펙 조회 유틸리티. 칩셋, 캐시, 메인보드, 메모리, 그래픽카드의 모델명과 스펙이 표시됨.
- [HWMonitor](https://www.cpuid.com/softwares/hwmonitor.html): 하드웨어 모니터링 유틸리티. 쿨링 팬 속도, 사용 전압, 온도 등을 실시간으로 보여 줌.
- [OCCT](https://www.ocbase.com/download): 오버클럭 테스트용으로 사용하는 과부하 앱인데, 벤치마킹, 모니터링, 안정성 테스트, 시스템 정보 확인 등의 기능도 제공한다.
- [한국표준과학연구원: 표준시각 맞추기](https://www.kriss.re.kr/menu.es?mid=a10305020000): 한국표준과학연구원에서 제공하는 현재 시간 및 세계 시간 확인/동기화 유틸리티. 설치형이고 앱 이름은 UTCk, 현재(🗓️ 2023-08-09) 버전은 3.1
- [Revo Uninstaller](https://www.revouninstaller.com/): 앱을 삭제할 때 레지스트리 같은 일종의 찌꺼기(?)도 완전히 삭제해 준다는 언인스톨러. 상용인 Pro 버전이 따로 있음.
- ⭐[구라제거기](https://teus.me): 악성 코드 제거 도구

### 매크로, 키 매핑

- [autohotkey](https://www.autohotkey.com): 스크립트로 작성하는 매크로 프로그램
- [joytokey](https://joytokey.net/en): 게임패드-키보드(와 마우스) 매핑 앱
- [REWASD](https://www.rewasd.com/map-xbox-elite): 게임패드-키보드(와 마우스) 매핑 앱. 💰 매크로와 터보 기능은 유료다.

### 미디어 플레이어

- [VLC media player](https://www.videolan.org/vlc/): 기본 기능에 충실한 미디어 플레이어

### 미디어 편집

#### 오디오

- [Audacity](https://www.audacityteam.org/download/): 간단한 음원 편집기...였는데 뭔가 기능이 덕지덕지 붙으면서 이제 안간단해졌음.
- [Ocenaudio](https://www.ocenaudio.com/): 간단한 음원 편집기
- [fre:ac](https://www.freac.org/): 무료 오디오 포맷 컨버터. `freaccmd -e fdkaac -d .\results .\bgms\*.mp3` 이런 식으로  CLI로 실행함.

#### 비디오

- [DaVinci Resolve](https://www.blackmagicdesign.com/products/davinciresolve): Blackmagic Design의 전문가용 동영상 편집기. 컷 편집, 색 보정, VFX(Fusion), 오디오 후반 작업(Fairlight)을 앱 하나에서 처리한다. 컬러 페이지의 Power Window와 트래커로 움직이는 대상을 따라가며 블러나 모자이크를 걸 수 있다. 기능이 많고 무거워서 간단한 컷 편집에는 과할 수 있다. 💰 무료 버전 있음(8비트, UHD 60fps까지). 유료 Studio 버전은 일회성 구매이며 Magic Mask 같은 AI 기능과 더 높은 해상도/비트 심도를 지원한다.
- [OpenCut](https://opencut.app/): 오픈 소스 영상 편집기. React 기반의 웹 애플리케이션이며 소스를 받아 로컬 서버를 띄워 사용하는 방식이다.
- ✨[Shotcut](https://shotcut.org/): 오픈 소스 크로스 플랫폼(Windows, macOS, Linux) 동영상 편집기. FFmpeg 기반이라 대부분의 포맷을 별도 변환 없이 타임라인에 바로 올려 편집할 수 있다. 자르기, 붙이기, 리플 삭제 같은 기본 편집 외에 Mosaic, Blur, Mask: Simple Shape 필터와 Motion Tracker를 조합해 움직이는 대상에 모자이크를 따라 붙일 수 있다.

#### 사진

- ⭐[paint.net](https://www.getpaint.net): 이미지 편집기. 좋음
- [PDF2JPG](https://pdf2jpg.net): PDF를 JPG로 변환
- [Segment Anything](https://segment-anything.com/): AI로 만든 자동 누끼(?) 앱이라는데 아직 안 써봄. 일단 GitHub 설명을 보면 Python으로 실행하는 모양

### 원격 연결

- ⭐[RustDesk](https://rustdesk.com/): TeamViewer나 AnyDesk 같은 원격 데스크톱 프로그램을 대체하는 오픈 소스 원격 제어 소프트웨어. 기본적으로 공용 서버를 사용하지만, 안정성과 보안성 확보를 위해 전용 서버를 직접 구축할 수 있다.
- [RealVNC](https://www.realvnc.com/): VNC(RFB 프로토콜) 기반의 원격 데스크톱 제어 앱. VNC를 처음 개발한 팀이 만든 원조 구현체이며, 다른 VNC 구현체(TigerVNC, TightVNC 등)의 뷰어/서버와도 대체로 호환된다. 승인 기반 접속 요구, AES 암호화, 액티브 디렉터리 연동 등 보안 기능을 상용 패키지로 제공한다. 💰 개인 무료 플랜이 있지만 기기 대수와 기능이 제한적이고, 팀/엔터프라이즈용은 유료다.


## 21. 브라우저, 플러그인

### 브라우저

- [Firefox](https://www.firefox.com/en-US/): 불여시 브라우저. 개발자용 불여시는 [여기로](https://www.firefox.com/en-US/channel/desktop/developer/). `about:config`에서 `browser.uidensity`를 1로 해볼 것
- [DuckDuckGo browser](https://duckduckgo.com/app)
- [Brave](https://brave.com/): 프라이버시와 성능에 중점을 둔 크로미움 기반 브라우저
- [Ladybird](https://ladybird.org/): 다른 브라우저의 코드를 사용하지 않는 독립적인 웹 브라우저 겸 엔진. 아직(🗓️ 2026-12-03) 개발 중...
- [Nyxt](https://nyxt.atlas.engineer/): 해커용 브라우저(?). 고급 사용자를 위한 브라우저로, 키보드 탐색, 점프 헤딩, 쉬운 탭 관리, 명령 퍼지 검색, 내장 REPL, 스마트 북마크 검색, 사용자 정의 가능한 자동 완성, 클립보드 기록, 트리 기반의 방문 페이지 기록 등의 기능을 제공한다고 함. 🗓️ 2026-08-24 기준 Windows는 아직 미지원.
- [Chromium](https://www.chromium.org/): Google의 오픈 소스 웹 브라우저 프로젝트. Chrome의 기반 코드이며 요즘(🗓️ 2023-09-13) 점유율 높은 브라우저들은 대부분 Chromium 코드베이스를 사용한다.

### Firefox 플러그인

- Mate Translate
- PocketTube
- Save webP as PNG or JPEG
- uBlacklist
- uBlock Origin

### Chrome 플러그인

- [Backspace to go Back](https://chromewebstore.google.com/detail/backspace-to-go-back/nlffgllnjjkheddehpolbanogdeaogbc)
- Mate Translate
- Chrome Remote Desktop

여기에 개발용 Chrome이면:

- CSSViewer
- JSON Formatter
- Page Ruler
- OpenWAX
- Wappalyzer
- Authenticator(QR 인증 툴)


## 22. 통계, 분석

- [Worldometer](https://www.worldometers.info): 전 세계의 각종 정보 실시간 카운터. 인구 증감, 남은 석유량 등
- [statcounter](https://gs.statcounter.com): 전 세계 대상 브라우저, OS 점유율 등의 통계자료 조회 사이트
- [A/B Testing Significance Calculator](https://neilpatel.com/ab-testing-calculator): A/B 테스트 통계적 유의성 계산기. 신뢰도를 계산해주는 사이트인가보다. [통계의 신뢰구간과 신뢰도](https://m.blog.naver.com/PostView.nhn?blogId=baboedition&logNo=220916281966&proxyReferer=https%3A%2F%2Fwww.google.com%2F)
- [built with: trends](https://trends.builtwith.com/): 웹/인터넷 기술 사용 트렌드와 통계 보기. 여기는 원래 특정 사이트가 뭘로 만들어진건지를 분석해주는 사이트임.


## 23. 문서 작성

- [WPS Office](https://www.wps.com): 💰 무료 플랜에선 기본 기능과 1GB 클라우드 사용 가능
- [LibreOffice](http://ko.libreoffice.org/download)

### 프레젠테이션 Presentation

- [Prezi(web)](http://prezi.com)
- [Reveal.js](https://revealjs.com/): HTML로 만드는 PPT
- [Slideshare(web)](http://www.slideshare.net)


## 24. 기타 서비스

- [stream](https://getstream.io/): 채팅 관련 오픈 소스 같은데 뭔지 잘 몲
- [Sanity](https://www.sanity.io/): CMS(Content Management System)라는데 이게 뭘까
- [Apache Tika](https://tika.apache.org/): 파일 콘텐츠를 분석해주는 Java 라이브러리
- [Chosic](https://www.chosic.com/): 비슷한 노래 찾기 등 노래 관련 탐색 서비스 제공하는 사이트
- [Namelix](https://namelix.com/): 키워드와 선호하는 네이밍 스타일을 선택하면 브랜드 이름을 만들어주는 서비스
- [DuckDuckGo HTML](https://html.duckduckgo.com/html/): DuckDuckGo의 JavaScript와 이미지 등을 거의 사용하지 않는 경량 HTML 검색 인터페이스. 브라우저나 자동화 도구에서 단순한 HTML 형태로 검색 결과를 가져올 때 유용함. curl 같은 CLI HTTP 클라이언트로도 접근할 수 있어 자동화나 텍스트 기반 환경에서 활용하기 좋다.
- [DuckDuckGo Lite](https://lite.duckduckgo.com/lite/): DuckDuckGo의 초경량 검색 인터페이스. HTML 버전보다 더 단순한 페이지 구조로 제공되어 저사양 환경이나 텍스트 기반 브라우징에 적합함.
- [크레페 CREPE](https://crepe.cm/ko): 그림, 글, 수공예, 디자인, 점술, 사운드 등 창작 커미션을 중개하는 국내 플랫폼. 커미션주가 작업 유형과 가격을 "타입"으로 등록하면 신청자가 골라 신청하는 구조임. 대금을 플랫폼이 보관했다가 작업물 전달 후 정산하는 에스크로 방식이고, 포트폴리오, 후기, 슬롯 관리, 분쟁 중재 기능을 제공함. 💰 신청자 결제 수수료는 없고 커미션주 수익금에서 10%를 공제하는 방식
