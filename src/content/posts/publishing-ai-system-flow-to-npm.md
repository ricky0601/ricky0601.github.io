---
title: "내가 만든 로컬 도구를 npm에 올리기까지: ai-system-flow 배포기"
description: "웹 프로젝트의 로컬 변경사항을 시각화하는 ai-system-flow를 사례로, npm 패키지의 개념부터 CLI 포장, GitHub Actions 배포, 게시된 버전 확인까지 살펴봅니다."
publishedAt: 2026-12-10
category: "Development"
tags:
  - npm
  - CLI
  - GitHub Actions
draft: false
---

웹 프로젝트를 수정하다 보면 한 파일에서 바꾼 코드가 전체 흐름의 어디에 놓이는지 궁금할 때가 있다. 그때 내가 보고 싶은 건 이미 배포한 버전이 아니라, 지금 작업 중인 코드였다. 수정하면서도 그 흐름을 확인하고, 나중에는 포트폴리오에서 프로젝트 구조를 설명할 때도 쓸 수 있으면 좋겠다고 생각했다.

처음에는 파일 목록을 보여주는 방식을 생각했다. 하지만 그러면 파일이 어떻게 이어지는지는 여전히 내가 직접 읽어야 했다. 그래서 폴더 안의 코드를 읽고 관계를 정리하는 일은 AI 에이전트에 맡기고, 사람이 따라갈 수 있는 형태로 보여주는 쪽에 집중했다. 그렇게 만든 도구가 [`ai-system-flow`](https://www.npmjs.com/package/ai-system-flow)다.

## 배포한 사이트 대신, 지금 작업 중인 폴더 보기

`0.2.0`에서는 Codex와 Claude Code 중 하나를 골라 프로젝트를 분석할 수 있다. 분석 기준은 배포된 사이트나 Git에 커밋된 버전이 아니라 로컬 프로젝트 폴더다. 분석 범위에 들어가는 파일이라면 아직 커밋하지 않은 변경도 볼 수 있다. 결과는 브라우저의 로컬 웹뷰에서 열고, 흐름의 연결마다 에이전트가 근거로 제시한 소스 줄을 확인할 수 있다.

![작업 중인 프로젝트 폴더에서 코드를 읽고, Codex 또는 Claude Code로 분석한 뒤, 로컬 웹뷰에 흐름을 표시하는 과정](/images/ai-system-flow/local-analysis.svg)

*동작을 설명하기 위해 만든 개념도. 실제 실행 화면은 아니다.*

여기서 **로컬인 것은 분석 대상과 결과를 보는 화면**이다. 분석에 쓰이는 파일 내용은 선택한 에이전트 서비스로 전송되므로, 외부 서비스에 보내면 안 되는 코드나 설정은 분석 범위에서 제외해야 한다.

내 컴퓨터에서 동작하는 것과 다른 사람이 자기 프로젝트에서 실행할 수 있는 것은 다른 문제였다. 저장소를 내려받아 실행 방법부터 알아내는 대신, 명령 하나로 실행할 수 있게 하고 싶었다. 그래서 이 도구를 npm 패키지로 배포했다.

## npm 패키지와 npm 레지스트리는 다르다

**패키지**는 다른 환경에 전달할 코드와 `package.json` 같은 메타데이터를 묶은 것이다. 라이브러리뿐 아니라 터미널에서 실행하는 CLI도 패키지가 될 수 있다. **레지스트리**는 그 패키지를 이름과 버전으로 찾아 내려받을 수 있게 해 주는 저장소다. 그리고 `npm` 명령은 패키지를 포장하거나 레지스트리에 올릴 때 쓰는 도구다.

![로컬 프로젝트에서 npm pack으로 배포 파일을 확인하고, npm publish로 레지스트리에 올린 뒤, 사용자가 npx로 실행하는 과정](/images/ai-system-flow/npm-publish-flow.svg)

GitHub의 저장소는 소스와 개발 이력을 보여준다. 반면 `npx`로 `ai-system-flow@0.2.0`을 처음 실행할 때 받는 것은 저장소 전체가 아니라 npm 레지스트리에 게시된 해당 버전의 패키지다.

## 1. 명령과 배포할 파일을 정한다

다음은 [`v0.2.0`의 `package.json`](https://github.com/ricky0601/ai-system-flow/blob/v0.2.0/package.json)에서 배포와 실행에 필요한 필드만 뽑은 것이다.

```json
{
  "name": "ai-system-flow",
  "version": "0.2.0",
  "type": "module",
  "bin": {
    "ai-system-flow": "bin/ai-system-flow.js"
  },
  "files": ["bin", "src", "web", "NOTICE"],
  "engines": {
    "node": ">=20"
  }
}
```

- `name`과 `version`은 레지스트리에서 패키지를 찾는 기준이다.
- `bin`은 사용자가 입력하는 명령과 실제 실행 파일을 연결한다. 이 패키지에서 `ai-system-flow`를 실행하면 `bin/ai-system-flow.js`가 진입점이 된다.
- `files`는 배포할 파일과 디렉터리의 범위를 정한다. `package.json`이나 README처럼 npm이 기본적으로 포함하는 파일도 있으므로, 이 목록이 최종 결과와 정확히 같지는 않다.

이 패키지에는 CLI 코드뿐 아니라 `web` 폴더도 들어간다. 터미널에서 명령이 시작되더라도 웹뷰에 필요한 HTML, CSS, JavaScript가 빠지면 결과 화면을 쓸 수 없기 때문이다. `bin`과 `files`를 같이 보는 이유다.

## 2. 올리기 전에 실제로 무엇이 묶이는지 확인한다

아래 명령은 **패키지 소스 디렉터리**에서 실행한다. 레지스트리에 게시하지 않고 배포 묶음에 들어갈 파일을 확인할 수 있다.

```bash
npm pack --dry-run
```

이 단계에서는 `bin`이 가리키는 파일, 실행에 필요한 코드, 웹뷰 리소스가 있는지 본다. 반대로 프로젝트별 설정, 로컬 분석 결과, 비밀값이 든 파일처럼 공개하면 안 되는 내용이 포함되지 않았는지도 확인한다.

글을 작성하면서 이미 게시된 `0.2.0` 패키지의 파일 목록도 확인했다. 아래는 그중 일부다.

```text
ai-system-flow-0.2.0.tgz
├── bin/ai-system-flow.js
├── web/app.css
├── web/app.js
├── web/index.html
└── package.json
```

## 3. npm 레지스트리에 게시한다

직접 게시한다면 npm 계정으로 로그인하고, 게시 권한과 2단계 인증 등 레지스트리의 보안 요구사항을 충족한 뒤 `npm publish`를 실행한다. 이 글의 예시처럼 스코프가 없는 이름의 패키지는 공개 패키지다. 게시 전에는 이름과 공개할 파일을 다시 확인해야 한다. 같은 이름으로 이미 게시한 버전은 덮어쓸 수 없기 때문에, 수정본은 새 버전으로 올린다.

`ai-system-flow`의 [`v0.2.0` 배포 설정](https://github.com/ricky0601/ai-system-flow/blob/v0.2.0/.github/workflows/publish.yaml)은 로컬에서 직접 게시하는 대신 GitHub Actions를 사용한다.

1. `v0.2.0`처럼 `v`로 시작하는 태그가 푸시되면 워크플로가 시작된다.
2. 태그가 `package.json`의 버전과 일치하는지 확인하고 `npm test`를 실행한다.
3. 앞 단계가 통과하면 `npm publish`를 실행한다.

인증은 npm의 **Trusted Publishing**을 사용한다. npm에서 배포를 허용할 저장소와 워크플로를 등록해 두면, GitHub Actions가 OIDC로 자신을 증명한다. 이 방식에서는 워크플로에 장기 npm 토큰을 저장할 필요가 없다. 직접 구성하려면 [npm의 Trusted Publishing 문서](https://docs.npmjs.com/trusted-publishers/)에서 사전 설정과 환경 요구사항을 확인하는 편이 좋다.

## 4. 게시된 버전을 사용자 입장에서 확인한다

`npm view`는 레지스트리에 해당 버전이 있는지 확인하고, `npx`는 게시된 패키지의 명령이 실제로 시작되는지 확인하는 데 쓸 수 있다. 패키지 소스 디렉터리 바깥에서 버전을 지정해 실행하면 로컬 소스가 아니라 배포본을 확인할 수 있다.

```bash
npm view ai-system-flow@0.2.0 version
npx ai-system-flow@0.2.0 --version
```

`--version`은 CLI 진입점을 확인하는 간단한 검사다. 실제로 분석을 해 보고 싶다면 Node.js 20 이상과 선택할 에이전트의 CLI를 준비한 뒤, 분석할 프로젝트 폴더에서 다음 순서로 실행한다.

```bash
npx ai-system-flow@0.2.0 init
npx ai-system-flow@0.2.0 agent login
npx ai-system-flow@0.2.0 start
```

기본값은 Codex다. Claude Code를 쓰려면 `init`이 생성한 `ai-system-flow.config.json`에서 `"agent": "claude"`로 바꾼 뒤 로그인한다. 이 버전의 실행 방법은 [`v0.2.0` README](https://github.com/ricky0601/ai-system-flow/blob/v0.2.0/README.md)에서 확인할 수 있다.

## 내 컴퓨터에서 되던 일을 다른 사람도 할 수 있게

`npm publish`는 한 줄이지만, 그 전에 **어떤 명령을 제공할지**, **그 명령이 동작하려면 어떤 파일을 함께 보내야 하는지**를 정해야 했다. 배포 후에는 내 소스 폴더가 아닌 곳에서 게시된 버전을 실행해 보는 것까지가 한 사이클이다.

`ai-system-flow`에는 선택할 수 있는 에이전트를 더 붙이는 중이다. 그래도 사용자가 처음 마주하는 흐름은 그대로 두고 싶다. 자기 프로젝트에서 명령을 실행하고, 지금 작업 중인 코드가 어떻게 이어지는지 바로 확인하는 것이다.
