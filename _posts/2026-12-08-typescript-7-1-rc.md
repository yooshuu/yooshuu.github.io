---
title: "TypeScript 7.1 RC, 새 API와 콘텐츠 매퍼를 갖추고 최대 2.2배 빨라진 타입 검사"
date: 2026-12-08 06:00:00 +0900
description: "TypeScript 7.1이 2026년 12월 4일 릴리스 후보(RC)가 되었습니다. 새 언어 기능, 도구용 API와 콘텐츠 매퍼, 성능·메모리 개선, 주의할 동작 변화를 정리합니다."
tags: [TypeScript, JavaScript]
ai_assisted: true
---

Microsoft TypeScript 팀은 2026년 12월 4일 TypeScript 7.1 RC를 발표했습니다. RC는 기능이 모두 들어간 상태이며, 팀은 2주 안에 정식 버전을 내놓을 예정이라고 밝혔습니다. 10월 베타에서 소개한 새 API와 콘텐츠 매퍼가 다듬어졌고, 타입 검사 시간과 메모리 사용량도 TypeScript 7.0보다 크게 줄었습니다.

<div class="summary" markdown="1">
**한눈에 보기**

- TypeScript 7.1은 RC 단계이며, `npm install -D typescript@rc`로 설치합니다. 정식 출시는 2주 안으로 예정되어 있습니다.
- 앰비언트 모듈 선언의 import 속성, 소스 단계 import, 안정화된 `--target es2026`이 들어갑니다.
- 도구 제작용 API가 `typescript/sync`, `typescript/async` 등 진입점으로 나뉘고, `.vue` 같은 파일을 검사하는 콘텐츠 매퍼가 추가됩니다.
- 공개된 벤치마크에서 타입 검사 시간은 16.9~54.2%, 메모리 사용량은 26.6~49.2% 줄었습니다.
- 분배 조건부 타입 검사가 엄격해져 기존 코드에서 새 오류가 날 수 있습니다.
</div>

{% include why.html q="TypeScript는 왜 콘텐츠 매퍼라는 새 확장 지점을 만들었을까?" a="TypeScript 팀에 따르면 많은 개발자가 Vue, Svelte, Astro처럼 전용 파일 형식으로 컴포넌트를 작성하지만, TypeScript에는 이런 파일을 일관되게 다룰 API가 부족했습니다. 이런 형식을 위한 명령줄 타입 검사기는 TypeScript와 전혀 다른 API에 연결되어 있어 Volar를 제대로 쓰기 어려웠습니다. 콘텐츠 매퍼는 이런 파일을 가상의 TypeScript 코드로 바꾸고 원래 위치로 되짚는 매핑을 함께 넘기므로, TypeScript가 더 정확한 오류 메시지와 위치를 보여 줄 수 있습니다." %}

## 1. 새로 쓸 수 있는 언어 기능

TypeScript 7.1은 앰비언트 모듈 선언에서 import 속성을 지원합니다. 와일드카드 모듈을 속성별로 선언하면, 그 속성이 붙은 import는 디스크의 실제 파일과 대조하지 않고 선언된 타입을 받습니다.

```ts
declare module "*" with { type: "css" } {
    const content: CSSStyleSheet;
    export default content;
}
```

같은 방식으로 `type: "text"`는 `string`, `type: "bytes"`는 `Uint8Array`로 선언할 수 있습니다. 속성이 빠진 import는 오류가 됩니다. 이 선언들은 TypeScript 기본 라이브러리에 들어 있지 않으며, 팀은 라이브러리가 배포 패키지에 이 선언을 넣지 말라고 권합니다.

소스 단계 import는 ECMAScript 제안 단계의 문법으로, 모듈의 의존성을 불러오기 전 단계의 소스 객체를 돌려줍니다. 기본 import 형태의 `import source`와 동적 형태의 `import.source()`가 있고, 결과 타입은 `AbstractModuleSource`입니다. WebAssembly 파일이라면 이 객체가 `WebAssembly.Module`이므로 `WebAssembly.instantiate`에 그대로 넘길 수 있습니다.

```ts
import source SuperFastThing from "./super-fast-thing.wasm";
```

소스 import는 정체성을 유지해 같은 소스끼리 비교하면 같다고 판단되며, `Map`이나 `Set`의 키로도 쓸 수 있습니다. 이 문법을 쓰려면 `--module`을 `esnext`, `nodenext`, `preserve` 중 하나로 두고 `esnext` lib이나 target을 함께 지정해야 합니다.

`es2026`은 안정된 `--target`과 `--lib` 값이 되었습니다. `Math.sumPrecise()`, `Iterator.concat()`, `Error.isError()`, `Array.fromAsync()`, `Map`의 `getOrInsert()` 등이 이 lib에 포함됩니다. 아직 제안 단계인 `Promise.allKeyed`, `Iterator.zip`, `Iterator.prototype.chunks` 등은 `--lib esnext`에 추가되었습니다.

## 2. 도구 제작용 API와 콘텐츠 매퍼

TypeScript 7.1의 API는 용도별 진입점으로 나뉩니다.

| 진입점 | 역할 |
| --- | --- |
| `typescript/sync` | 동기 클라이언트 |
| `typescript/async` | Promise 기반 클라이언트 |
| `typescript/fs` | 요청 단위 파일 시스템 |
| `typescript/ast` | AST 타입과 `SyntaxKind` 같은 열거형 |
| `typescript/ast/factory` | 노드 생성·불변 갱신 함수 |
| `typescript/wasm` | 실험적 WebAssembly 진입점 |

`API`와 `Program` 객체는 `Disposable`을 구현하므로 `using` 선언으로 정리할 수 있습니다. `api.createSnapshot`으로 스냅샷을 만들고 `snapshot.update()`로 다음 스냅샷을 파생하며, 프로그램 `id`는 갱신 뒤에도 유지됩니다. 이 API로 일괄 컴파일을 할 때는 `tsc`와 달리 `tsconfig.json`을 읽지 않고 `--project`도 지원하지 않습니다.

콘텐츠 매퍼는 `tsconfig.json`의 `contentMappers`에 `package`, `extensions`, `options`를 적어 등록합니다. 명령줄에서는 `tsc --runExternalCode`를 붙여야 실행되고, VS Code에서는 작업 영역 신뢰와 권한이 필요하며 `js/ts.contentMappers.enabled`로 끌 수 있습니다. Astro, CSS Modules, Ember, MDX, Svelte, Vue용 프로토타입이 나와 있습니다. RC에는 `--disableDynamicImportExtensionRewriting` 플래그도 더해졌습니다. 이 플래그는 `--rewriteRelativeImportExtensions`를 켰을 때 동적 `import()`와 `require()`의 확장자를 바꾸는 런타임 도우미를 끄며, 콘텐츠 매퍼의 `outputExtensions`와 `include` 글롭을 함께 쓸 때 생기는 오류를 피하기 위한 것입니다.

## 3. 타입 검사 성능과 WebAssembly 패키지

TypeScript 팀은 약 70건의 최적화 PR이 들어갔다고 밝혔습니다. 벤치마크는 타입 검사 스레드 기본값 4개와 `--noEmit` 조건에서 측정했습니다.

| 코드베이스 | TS 7 | TS 7.1 RC | 시간 감소 | 메모리 감소 |
| --- | --- | --- | --- | --- |
| bluesky | 3.97초 | 3.3초 | 16.9% | 28.0% |
| mui-docs | 19.1초 | 8.77초 | 54.2% | 49.2% |
| sentry | 17.5초 | 12.8초 | 26.6% | 27.7% |
| t3code-server | 23초 | 16.9초 | 26.5% | 29.0% |
| vscode | 19.4초 | 14.9초 | 23.0% | 26.6% |

실험 단계인 `@typescript/typescript-wasip1-wasm` 패키지도 공개되었습니다. 이 패키지의 `lib/tsc.wasm`은 라이브러리로 쓰거나 wasmtime, wasmer, wazero 같은 런타임에서 WASI 명령으로 실행할 수 있으며, Playground와 웹용 VS Code의 실험적 지원에도 쓰입니다.

## 4. 업그레이드 전에 확인할 동작 변화

분배 조건부 타입의 각 분기에서 타입 매개변수가 더 좁은 새 타입으로 취급됩니다. 이 때문에 제약 조건을 어기는 코드에서 새 오류가 납니다.

```ts
type Show<A extends number, B extends A> = `${B} extends ${A}`;

type Issue<A extends number, B extends A> =
    A extends B ?
        never :
        Show<A, B>;
```

위 코드는 이제 "Type 'B' does not satisfy the constraint 'A'" 오류를 냅니다. TypeScript 팀은 불필요한 제약 조건을 지우거나 조건 검사를 더해 고치라고 안내합니다. DOM 타입 생성 방식이 바뀌어 `lib.d.ts`가 달라진 점도 타입 검사 결과에 영향을 줄 수 있습니다.

## 참고 자료

- [TypeScript 블로그, Announcing TypeScript 7.1 RC (2026-12-04)](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-rc/)
- [TypeScript 블로그, Announcing TypeScript 7.1 Beta (2026-10-20)](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-beta/)
