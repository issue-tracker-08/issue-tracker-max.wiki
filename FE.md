# 컴포넌트 구조 설계

> https://www.figma.com/file/q6PM19inLAgy5wtybv6Zk8/Untitled?type=whiteboard&node-id=0-1&t=o0Ir89dEDbEsg4hS-0

# 코딩 컨벤션
1. event handler function naming: `on` `COMPONENT` `EVENT` ex. onDropdownClick
2. Props: 
- 1개일 때 onDropdownClick={onDropdownClick}
- 2개 이상일 땐 ... spread로 ex. `{...{onDropdownClick, dropdownList}}`
3. [Styled Component Transient props](https://styled-components.com/docs/api#transient-props)
4. theme에서 사용하는 property 명시 ex. ${({ theme: { opacity } }) => opacity.hover};

# 디렉터리 구조 (업데이트 예정)
```
📦 
.github
ISSUE_TEMPLATE
issue-tracker-issue-template.md
pull_request_template.md
├─ README.md
└─ fe
   ├─ .eslintrc.cjs
   ├─ .gitignore
   ├─ .prettierrc.json
   ├─ .vscode
   │  └─ settings.json
   ├─ README.md
   ├─ index.html
   ├─ package-lock.json
   ├─ package.json
   ├─ public
   │  ├─ favicon.png
   │  └─ mockServiceWorker.js
   ├─ src
   │  ├─ App.tsx
   │  ├─ api
   │  │  └─ index.ts
   │  ├─ assets
   │  │  └─ icon
   │  │     ├─ Rectangle 16.svg
   │  │     ├─ alertCircle.svg
   │  │     ├─ archive.svg
   │  │     ├─ calendar.svg
   │  │     ├─ checkBoxActive.svg
   │  │     ├─ checkBoxInitial.svg
   │  │     ├─ checkOffCircle.svg
   │  │     ├─ checkOnCircle.svg
   │  │     ├─ chevronDown.svg
   │  │     ├─ edit.svg
   │  │     ├─ label.svg
   │  │     ├─ logo.svg
   │  │     ├─ milestone.svg
   │  │     ├─ moon.svg
   │  │     ├─ paperclip.svg
   │  │     ├─ plus.svg
   │  │     ├─ refreshCcw.svg
   │  │     ├─ search.svg
   │  │     ├─ smile.svg
   │  │     ├─ sun.svg
   │  │     ├─ trash.svg
   │  │     ├─ userImageLarge.svg
   │  │     ├─ userImageSmall.svg
   │  │     └─ xSquare.svg
   │  ├─ components
   │  │  ├─ Dropdown
   │  │  │  ├─ DropdownIndicator.tsx
   │  │  │  ├─ DropdownItem.tsx
   │  │  │  ├─ DropdownPanel.tsx
   │  │  │  └─ types.ts
   │  │  ├─ FilterBar.tsx
   │  │  ├─ Header.tsx
   │  │  ├─ Issues
   │  │  │  └─ IssueItem.tsx
   │  │  ├─ Table
   │  │  │  ├─ Table.tsx
   │  │  │  ├─ TableBody.tsx
   │  │  │  ├─ TableBodyIssues.tsx
   │  │  │  ├─ TableHeader.tsx
   │  │  │  ├─ TableHeaderIssues.tsx
   │  │  │  └─ index.ts
   │  │  └─ common
   │  │     ├─ Button
   │  │     │  ├─ BaseButton.tsx
   │  │     │  ├─ Button.tsx
   │  │     │  ├─ ContainerButton.tsx
   │  │     │  ├─ GhostButton.tsx
   │  │     │  ├─ OutlineButton.tsx
   │  │     │  ├─ constants.ts
   │  │     │  └─ index.tsx
   │  │     ├─ Input
   │  │     │  ├─ InputCheckbox.tsx
   │  │     │  └─ InputRadio.tsx
   │  │     ├─ Logo.tsx
   │  │     ├─ TabBar.tsx
   │  │     ├─ TextInput.tsx
   │  │     └─ ToggleSwitch.tsx
   │  ├─ hooks
   │  │  └─ useInput.tsx
   │  ├─ main.tsx
   │  ├─ mocks
   │  │  ├─ browser.ts
   │  │  └─ handlers.ts
   │  ├─ pages
   │  │  ├─ AuthPage.tsx
   │  │  ├─ LoginPage.tsx
   │  │  ├─ MainPage
   │  │  │  ├─ IssuesPage.tsx
   │  │  │  └─ MainPage.tsx
   │  │  └─ SignupPage.tsx
   │  ├─ styles
   │  │  ├─ GlobalStyle.tsx
   │  │  └─ designSystem.ts
   │  ├─ utils
   │  │  └─ style.ts
   │  └─ vite-env.d.ts
   ├─ tsconfig.json
   ├─ tsconfig.node.json
   └─ vite.config.ts
```