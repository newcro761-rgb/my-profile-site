# 뉴크로 프로필 웹사이트 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 뉴크로(화력발전 터빈 엔지니어)의 개인 프로필을 소개하는 반응형 단일 페이지 정적 웹사이트를 구축한다.

**Architecture:** 순수 HTML/CSS/JavaScript + Tailwind CSS CDN. 빌드 도구 없이 `index.html`을 브라우저에서 직접 열어 확인 가능한 정적 사이트. `style.css`는 Tailwind로 표현하기 어려운 커스텀 애니메이션만 담당하고, `script.js`는 네비게이션 인터랙션을 담당한다.

**Tech Stack:** HTML5, Tailwind CSS (CDN, `https://cdn.tailwindcss.com`), Vanilla JavaScript (ES6+)

## Global Constraints

- Tailwind CSS는 CDN 스크립트 태그로만 로드한다 (빌드 단계 없음).
- 다크 테마: 배경은 `slate-900`/`slate-950` 계열, 텍스트는 화이트/`slate-400`.
- 포인트 컬러: 오렌지/앰버 계열 (`orange-500`, `amber-400`).
- 외부 이미지/폰트 CDN 의존 없이 SVG 아이콘과 시스템 폰트만 사용한다 (오프라인에서도 레이아웃이 깨지지 않도록).
- 연락처 이메일은 `newcro761@gmail.com`으로 고정, `mailto:` 링크로 연결한다.
- 프로젝트 섹션 카드 내용은 예시(플레이스홀더) 데이터이며, 터빈 LOGIC/발전소 운영 로직과 관련된 주제로 구성한다.
- 시맨틱 태그(`<nav>`, `<section>`, `<footer>`)와 반응형 브레이크포인트(`sm/md/lg`)를 사용한다.

---

### Task 1: `index.html` 기본 구조 + 네비게이션 + 히어로 섹션

**Files:**
- Create: `index.html`

**Interfaces:**
- Produces: `<nav id="navbar">`, 앵커 타깃 `#about`, `#skills`, `#projects`, `#contact` — Task 2, 3에서 네비게이션 링크가 참조.
- Produces: 모바일 메뉴 버튼 `id="menu-toggle"`, 모바일 메뉴 컨테이너 `id="mobile-menu"` — Task 3의 `script.js`가 참조.

- [ ] **Step 1: `index.html` 뼈대와 `<head>` 작성**

```html
<!DOCTYPE html>
<html lang="ko" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>뉴크로 | 화력발전 터빈 엔지니어</title>
  <meta name="description" content="화력발전 터빈 엔지니어 뉴크로의 프로필 페이지. 터빈 LOGIC과 발전소 운영 로직에 대한 관심을 소개합니다." />
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            accent: {
              50: '#fff7ed',
              400: '#fbbf24',
              500: '#f97316',
              600: '#ea580c',
            },
          },
        },
      },
    };
  </script>
  <link rel="stylesheet" href="style.css" />
</head>
<body class="bg-slate-950 text-white antialiased">
</body>
</html>
```

- [ ] **Step 2: 네비게이션 바 작성 (`<body>` 내부 최상단)**

```html
<nav id="navbar" class="fixed top-0 left-0 right-0 z-50 transition-colors duration-300">
  <div class="max-w-6xl mx-auto px-6 py-4 flex items-center justify-between">
    <a href="#home" class="text-xl font-bold tracking-tight">
      뉴크로<span class="text-accent-500">.</span>
    </a>

    <div class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-300">
      <a href="#about" class="nav-link hover:text-accent-400 transition-colors">소개</a>
      <a href="#skills" class="nav-link hover:text-accent-400 transition-colors">기술 스택</a>
      <a href="#projects" class="nav-link hover:text-accent-400 transition-colors">프로젝트</a>
      <a href="#contact" class="nav-link hover:text-accent-400 transition-colors">연락처</a>
    </div>

    <button id="menu-toggle" class="md:hidden text-slate-200" aria-label="메뉴 열기" aria-expanded="false">
      <svg id="menu-icon-open" xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
        <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
      </svg>
      <svg id="menu-icon-close" xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 hidden" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
        <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
      </svg>
    </button>
  </div>

  <div id="mobile-menu" class="hidden md:hidden bg-slate-900/95 backdrop-blur border-t border-slate-800">
    <div class="px-6 py-4 flex flex-col gap-4 text-sm font-medium text-slate-300">
      <a href="#about" class="nav-link hover:text-accent-400 transition-colors">소개</a>
      <a href="#skills" class="nav-link hover:text-accent-400 transition-colors">기술 스택</a>
      <a href="#projects" class="nav-link hover:text-accent-400 transition-colors">프로젝트</a>
      <a href="#contact" class="nav-link hover:text-accent-400 transition-colors">연락처</a>
    </div>
  </div>
</nav>
```

- [ ] **Step 3: 히어로 섹션 작성 (네비게이션 바로 다음)**

```html
<section id="home" class="min-h-screen flex items-center justify-center relative overflow-hidden px-6">
  <div class="absolute inset-0 bg-[radial-gradient(circle_at_50%_20%,rgba(249,115,22,0.15),transparent_60%)]"></div>

  <div class="relative max-w-4xl mx-auto text-center fade-in">
    <p class="text-accent-400 font-mono text-sm tracking-widest uppercase mb-4">Power Plant Turbine Engineer</p>
    <h1 class="text-5xl sm:text-6xl md:text-7xl font-extrabold tracking-tight mb-6">
      안녕하세요, <span class="bg-gradient-to-r from-accent-500 to-accent-400 bg-clip-text text-transparent">뉴크로</span>입니다
    </h1>
    <p class="text-lg md:text-xl text-slate-400 max-w-2xl mx-auto mb-10">
      화력발전 터빈 엔지니어로 일하며, 터빈 LOGIC과 발전소 운영 로직을 탐구합니다.
    </p>
    <div class="flex flex-col sm:flex-row items-center justify-center gap-4">
      <a href="#projects" class="px-8 py-3 rounded-full bg-accent-500 hover:bg-accent-600 text-white font-semibold transition-colors">
        프로젝트 보기
      </a>
      <a href="#contact" class="px-8 py-3 rounded-full border border-slate-700 hover:border-accent-400 text-slate-200 font-semibold transition-colors">
        연락하기
      </a>
    </div>
  </div>
</section>
```

- [ ] **Step 4: 브라우저에서 열어 렌더링 확인**

`open index.html` (또는 파일 더블클릭)로 열어 네비게이션과 히어로 섹션이 다크 테마 + 오렌지 포인트 컬러로 정상 렌더링되는지 눈으로 확인한다. `style.css`, `script.js`는 아직 없으므로 404 콘솔 에러가 나는 것은 정상 — Task 4에서 생성한다.

- [ ] **Step 5: Commit 생략 (git 저장소 아님)**

이 프로젝트는 git 저장소로 초기화되어 있지 않으므로 커밋 단계는 생략한다. 사용자가 원할 경우 별도로 `git init`을 요청할 수 있다.

---

### Task 2: 소개 / 기술 스택 / 프로젝트 / 연락처 섹션 + 푸터

**Files:**
- Modify: `index.html` (히어로 섹션 다음에 이어서 추가)

**Interfaces:**
- Consumes: Task 1의 `<body>` 구조, `bg-slate-950`/`accent-*` 컬러 토큰.
- Produces: `#about`, `#skills`, `#projects`, `#contact` 섹션 — Task 1의 네비게이션 앵커가 이미 참조 중이므로 id 이름이 정확히 일치해야 한다.
- Produces: `.reveal` 클래스가 붙은 요소들 — Task 4의 IntersectionObserver가 이 클래스를 대상으로 애니메이션을 적용.

- [ ] **Step 1: 소개(About) 섹션 작성 (히어로 섹션 `</section>` 바로 다음)**

```html
<section id="about" class="py-24 px-6">
  <div class="max-w-5xl mx-auto">
    <div class="mb-12 reveal">
      <p class="text-accent-400 font-mono text-sm tracking-widest uppercase mb-2">About</p>
      <h2 class="text-3xl md:text-4xl font-bold">소개</h2>
    </div>

    <div class="grid md:grid-cols-3 gap-8">
      <div class="md:col-span-2 reveal">
        <p class="text-slate-300 leading-relaxed text-lg mb-4">
          화력발전 터빈 엔지니어로써 일하고 있습니다. 발전소 현장에서 터빈의 안정적인 운전을 책임지며,
          특히 <span class="text-accent-400 font-semibold">터빈 LOGIC</span>과
          <span class="text-accent-400 font-semibold">발전소 운영 로직</span>을 깊이 있게 이해하고
          개선하는 데 큰 관심을 가지고 있습니다.
        </p>
        <p class="text-slate-400 leading-relaxed">
          제어 로직의 동작 원리를 분석하고 문서화하며, 이를 더 쉽게 시각화하고 공유할 수 있는 방법을
          고민하는 과정에서 웹 기술을 함께 익히고 있습니다.
        </p>
      </div>

      <div class="flex flex-col gap-4 reveal">
        <div class="p-5 rounded-xl bg-slate-900 border border-slate-800">
          <p class="text-2xl font-bold text-accent-400">Turbine</p>
          <p class="text-slate-400 text-sm mt-1">화력발전 터빈 운전 및 제어</p>
        </div>
        <div class="p-5 rounded-xl bg-slate-900 border border-slate-800">
          <p class="text-2xl font-bold text-accent-400">LOGIC</p>
          <p class="text-slate-400 text-sm mt-1">터빈 및 운영 로직 분석</p>
        </div>
      </div>
    </div>
  </div>
</section>
```

- [ ] **Step 2: 기술 스택 섹션 작성 (소개 섹션 다음)**

```html
<section id="skills" class="py-24 px-6 bg-slate-900/40">
  <div class="max-w-5xl mx-auto">
    <div class="mb-12 reveal">
      <p class="text-accent-400 font-mono text-sm tracking-widest uppercase mb-2">Skills</p>
      <h2 class="text-3xl md:text-4xl font-bold">기술 스택</h2>
    </div>

    <div class="grid grid-cols-1 sm:grid-cols-3 gap-6">
      <div class="reveal p-8 rounded-2xl bg-slate-900 border border-slate-800 hover:border-accent-500/50 transition-colors text-center">
        <div class="w-14 h-14 mx-auto mb-4 rounded-xl bg-accent-500/10 flex items-center justify-center text-accent-400">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-7 w-7" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.5">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 4l1.5 16L12 22l6.5-2L20 4H4z" />
            <path stroke-linecap="round" stroke-linejoin="round" d="M7 8h10l-.5 5.5L12 15l-3.5-1.5L8 11" />
          </svg>
        </div>
        <p class="font-semibold text-lg">HTML</p>
        <p class="text-slate-500 text-sm mt-1">시맨틱 마크업</p>
      </div>

      <div class="reveal p-8 rounded-2xl bg-slate-900 border border-slate-800 hover:border-accent-500/50 transition-colors text-center">
        <div class="w-14 h-14 mx-auto mb-4 rounded-xl bg-accent-500/10 flex items-center justify-center text-accent-400">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-7 w-7" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.5">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 4l1.5 16L12 22l6.5-2L20 4H4z" />
            <path stroke-linecap="round" stroke-linejoin="round" d="M8 8h8M8 12h6M9 16h4" />
          </svg>
        </div>
        <p class="font-semibold text-lg">CSS</p>
        <p class="text-slate-500 text-sm mt-1">Tailwind CSS</p>
      </div>

      <div class="reveal p-8 rounded-2xl bg-slate-900 border border-slate-800 hover:border-accent-500/50 transition-colors text-center">
        <div class="w-14 h-14 mx-auto mb-4 rounded-xl bg-accent-500/10 flex items-center justify-center text-accent-400">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-7 w-7" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.5">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 4h12l-1 15-5 2-5-2L6 4z" />
            <path stroke-linecap="round" stroke-linejoin="round" d="M9 9h5l-3 4h3l-.5 3-2.5 1" />
          </svg>
        </div>
        <p class="font-semibold text-lg">JavaScript</p>
        <p class="text-slate-500 text-sm mt-1">인터랙션 구현</p>
      </div>
    </div>
  </div>
</section>
```

- [ ] **Step 3: 프로젝트 섹션 작성 (기술 스택 섹션 다음)**

```html
<section id="projects" class="py-24 px-6">
  <div class="max-w-5xl mx-auto">
    <div class="mb-12 reveal">
      <p class="text-accent-400 font-mono text-sm tracking-widest uppercase mb-2">Projects</p>
      <h2 class="text-3xl md:text-4xl font-bold">프로젝트</h2>
      <p class="text-slate-500 mt-2 text-sm">※ 예시 데이터입니다. 추후 실제 프로젝트로 교체할 수 있습니다.</p>
    </div>

    <div class="grid md:grid-cols-3 gap-6">
      <div class="reveal group p-6 rounded-2xl bg-slate-900 border border-slate-800 hover:border-accent-500/50 hover:-translate-y-1 transition-all duration-300">
        <div class="w-10 h-10 rounded-lg bg-accent-500/10 flex items-center justify-center text-accent-400 mb-4">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.5">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 2v4M12 18v4M4.9 4.9l2.8 2.8M16.3 16.3l2.8 2.8M2 12h4M18 12h4M4.9 19.1l2.8-2.8M16.3 7.7l2.8-2.8" />
          </svg>
        </div>
        <h3 class="text-lg font-bold mb-2">터빈 LOGIC 시뮬레이터</h3>
        <p class="text-slate-400 text-sm leading-relaxed mb-4">
          터빈 기동/정지 시퀀스 로직을 시각화하여 운전원 교육에 활용할 수 있는 웹 기반 시뮬레이터 (예시).
        </p>
        <div class="flex flex-wrap gap-2">
          <span class="text-xs px-2 py-1 rounded-full bg-slate-800 text-slate-300">Turbine Logic</span>
          <span class="text-xs px-2 py-1 rounded-full bg-slate-800 text-slate-300">JavaScript</span>
        </div>
      </div>

      <div class="reveal group p-6 rounded-2xl bg-slate-900 border border-slate-800 hover:border-accent-500/50 hover:-translate-y-1 transition-all duration-300">
        <div class="w-10 h-10 rounded-lg bg-accent-500/10 flex items-center justify-center text-accent-400 mb-4">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.5">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 19V9l8-5 8 5v10M4 19h16M9 19v-6h6v6" />
          </svg>
        </div>
        <h3 class="text-lg font-bold mb-2">발전소 운영 대시보드</h3>
        <p class="text-slate-400 text-sm leading-relaxed mb-4">
          주요 운전 파라미터와 알람 현황을 한눈에 볼 수 있는 발전소 운영 모니터링 대시보드 (예시).
        </p>
        <div class="flex flex-wrap gap-2">
          <span class="text-xs px-2 py-1 rounded-full bg-slate-800 text-slate-300">HTML</span>
          <span class="text-xs px-2 py-1 rounded-full bg-slate-800 text-slate-300">CSS</span>
        </div>
      </div>

      <div class="reveal group p-6 rounded-2xl bg-slate-900 border border-slate-800 hover:border-accent-500/50 hover:-translate-y-1 transition-all duration-300">
        <div class="w-10 h-10 rounded-lg bg-accent-500/10 flex items-center justify-center text-accent-400 mb-4">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.5">
            <path stroke-linecap="round" stroke-linejoin="round" d="M9 3v18M4 8h5M4 16h5M14 3h6v6h-6zM14 15h6v6h-6z" />
          </svg>
        </div>
        <h3 class="text-lg font-bold mb-2">HMI 화면 프로토타입</h3>
        <p class="text-slate-400 text-sm leading-relaxed mb-4">
          현장 HMI 화면 개선안을 웹으로 먼저 프로토타이핑하여 검토하는 프로젝트 (예시).
        </p>
        <div class="flex flex-wrap gap-2">
          <span class="text-xs px-2 py-1 rounded-full bg-slate-800 text-slate-300">UI/UX</span>
          <span class="text-xs px-2 py-1 rounded-full bg-slate-800 text-slate-300">JavaScript</span>
        </div>
      </div>
    </div>
  </div>
</section>
```

- [ ] **Step 4: 연락처 섹션 + 푸터 작성 (프로젝트 섹션 다음, `</body>` 직전)**

```html
<section id="contact" class="py-24 px-6 bg-slate-900/40">
  <div class="max-w-2xl mx-auto text-center reveal">
    <p class="text-accent-400 font-mono text-sm tracking-widest uppercase mb-2">Contact</p>
    <h2 class="text-3xl md:text-4xl font-bold mb-4">연락처</h2>
    <p class="text-slate-400 mb-8">
      터빈 LOGIC, 발전소 운영에 대한 이야기나 협업 제안은 언제든 환영합니다.
    </p>
    <a href="mailto:newcro761@gmail.com"
       class="inline-flex items-center gap-3 px-8 py-4 rounded-full bg-accent-500 hover:bg-accent-600 text-white font-semibold transition-colors">
      <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
        <path stroke-linecap="round" stroke-linejoin="round" d="M3 8l9 6 9-6M4 6h16a1 1 0 011 1v10a1 1 0 01-1 1H4a1 1 0 01-1-1V7a1 1 0 011-1z" />
      </svg>
      newcro761@gmail.com
    </a>
  </div>
</section>

<footer class="py-8 px-6 border-t border-slate-800">
  <div class="max-w-5xl mx-auto flex flex-col sm:flex-row items-center justify-between gap-4 text-sm text-slate-500">
    <p>&copy; 2026 뉴크로. All rights reserved.</p>
    <p>화력발전 터빈 엔지니어</p>
  </div>
</footer>

<script src="script.js"></script>
```

- [ ] **Step 5: 브라우저에서 전체 페이지 스크롤 확인**

`index.html`을 새로고침하여 소개, 기술 스택, 프로젝트, 연락처 섹션이 순서대로 보이는지, `mailto:` 링크가 `newcro761@gmail.com`으로 걸려 있는지 확인한다.

---

### Task 3: `style.css` 커스텀 애니메이션 작성

**Files:**
- Create: `style.css`

**Interfaces:**
- Consumes: Task 1, 2에서 사용한 `.reveal` 클래스, `#navbar` id.
- Produces: `.reveal.visible` 클래스 — Task 4의 `script.js`가 IntersectionObserver 콜백에서 이 클래스를 토글.
- Produces: `#navbar.scrolled` 클래스 — Task 4의 `script.js`가 스크롤 이벤트에서 이 클래스를 토글.

- [ ] **Step 1: `style.css` 작성**

```css
.reveal {
  opacity: 0;
  transform: translateY(24px);
  transition: opacity 0.6s ease-out, transform 0.6s ease-out;
}

.reveal.visible {
  opacity: 1;
  transform: translateY(0);
}

#navbar {
  background-color: transparent;
}

#navbar.scrolled {
  background-color: rgba(2, 6, 23, 0.85);
  backdrop-filter: blur(12px);
  border-bottom: 1px solid rgba(51, 65, 85, 0.5);
}

.nav-link.active {
  color: #fb923c;
}

html {
  scroll-behavior: smooth;
}
```

- [ ] **Step 2: `index.html`의 `<head>`에 이미 `<link rel="stylesheet" href="style.css" />`가 포함되어 있는지 확인**

Task 1 Step 1에서 이미 추가했으므로 별도 작업 불필요. 파일 존재만 확인한다: `ls style.css`

- [ ] **Step 3: 브라우저 새로고침 후 콘솔에서 `style.css` 404 에러가 사라졌는지 확인**

개발자 도구 Network 탭에서 `style.css`가 200으로 로드되는지 확인한다.

---

### Task 4: `script.js` 인터랙션 구현

**Files:**
- Create: `script.js`

**Interfaces:**
- Consumes: `#menu-toggle`, `#mobile-menu`, `#menu-icon-open`, `#menu-icon-close` (Task 1), `#navbar` (Task 1), `.reveal` 요소들 (Task 2), `.nav-link` 앵커들 (Task 1), `.reveal.visible` / `#navbar.scrolled` / `.nav-link.active` 클래스 정의 (Task 3).

- [ ] **Step 1: 모바일 메뉴 토글 로직 작성**

```javascript
const menuToggle = document.getElementById('menu-toggle');
const mobileMenu = document.getElementById('mobile-menu');
const menuIconOpen = document.getElementById('menu-icon-open');
const menuIconClose = document.getElementById('menu-icon-close');

menuToggle.addEventListener('click', () => {
  const isOpen = !mobileMenu.classList.contains('hidden');
  mobileMenu.classList.toggle('hidden');
  menuIconOpen.classList.toggle('hidden');
  menuIconClose.classList.toggle('hidden');
  menuToggle.setAttribute('aria-expanded', String(!isOpen));
});

document.querySelectorAll('#mobile-menu a').forEach((link) => {
  link.addEventListener('click', () => {
    mobileMenu.classList.add('hidden');
    menuIconOpen.classList.remove('hidden');
    menuIconClose.classList.add('hidden');
    menuToggle.setAttribute('aria-expanded', 'false');
  });
});
```

- [ ] **Step 2: 브라우저 뷰포트를 모바일 크기로 줄여 햄버거 메뉴 클릭 시 열림/닫힘, 아이콘 전환이 되는지 확인**

- [ ] **Step 3: 네비게이션 바 스크롤 스타일 전환 로직 작성 (`script.js`에 이어서 추가)**

```javascript
const navbar = document.getElementById('navbar');

window.addEventListener('scroll', () => {
  if (window.scrollY > 20) {
    navbar.classList.add('scrolled');
  } else {
    navbar.classList.remove('scrolled');
  }
});
```

- [ ] **Step 4: 페이지를 아래로 스크롤하여 네비게이션 바 배경이 반투명 blur로 바뀌는지 확인**

- [ ] **Step 5: 스크롤 리빌(reveal) 애니메이션 로직 작성 (`script.js`에 이어서 추가)**

```javascript
const revealElements = document.querySelectorAll('.reveal');

const revealObserver = new IntersectionObserver(
  (entries) => {
    entries.forEach((entry) => {
      if (entry.isIntersecting) {
        entry.target.classList.add('visible');
        revealObserver.unobserve(entry.target);
      }
    });
  },
  { threshold: 0.15 }
);

revealElements.forEach((el) => revealObserver.observe(el));
```

- [ ] **Step 6: 페이지를 새로고침 후 아래로 스크롤하며 각 섹션이 페이드인되는지 확인**

- [ ] **Step 7: 활성 섹션에 따른 네비게이션 링크 하이라이트 로직 작성 (`script.js`에 이어서 추가)**

```javascript
const sections = document.querySelectorAll('section[id]');
const navLinks = document.querySelectorAll('.nav-link');

const sectionObserver = new IntersectionObserver(
  (entries) => {
    entries.forEach((entry) => {
      if (entry.isIntersecting) {
        const id = entry.target.getAttribute('id');
        navLinks.forEach((link) => {
          link.classList.toggle('active', link.getAttribute('href') === `#${id}`);
        });
      }
    });
  },
  { threshold: 0.5 }
);

sections.forEach((section) => sectionObserver.observe(section));
```

- [ ] **Step 8: 페이지를 스크롤하며 현재 섹션에 해당하는 네비게이션 링크가 오렌지색으로 활성화되는지 확인**

- [ ] **Step 9: 전체 페이지 최종 점검**

브라우저 개발자 도구 Console 탭에서 에러가 없는지 확인하고, 데스크톱/모바일 두 가지 뷰포트 크기에서 전체 스크롤 및 모든 인터랙션(네비 스크롤 이동, 모바일 메뉴, 스크롤 애니메이션, 활성 링크 표시, mailto 링크)이 정상 동작하는지 최종 확인한다.

- [ ] **Step 10: Commit 생략 (git 저장소 아님)**

이 프로젝트는 git 저장소로 초기화되어 있지 않으므로 커밋 단계는 생략한다.

---

## Self-Review 결과

- **Spec coverage**: 명세서의 네비게이션/히어로/소개/기술스택/프로젝트/연락처/푸터/인터랙션(스무스스크롤·모바일메뉴·스크롤애니메이션·활성링크) 항목이 Task 1~4에 모두 매핑됨.
- **Placeholder scan**: "TBD"/"추후 구현" 등 미완성 표현 없음. 프로젝트 카드가 예시 데이터임은 명세서와 일치하며 화면에도 안내 문구로 명시됨.
- **Type/ID consistency**: `#navbar`, `#menu-toggle`, `#mobile-menu`, `#menu-icon-open`, `#menu-icon-close`, `.nav-link`, `.reveal`, `#about`/`#skills`/`#projects`/`#contact` id가 Task 1~4 전체에서 동일하게 사용됨.
