---
title: "JDK 28 기능 동결, 구조적 동시성 정식화와 AOT 코드 컴파일 등 JEP 12개 확정"
date: 2026-12-06 06:00:00 +0900
description: "JDK 28이 2026년 12월 3일 Rampdown Phase One에 들어가 기능 목록이 JEP 12개로 굳었습니다. 정식이 된 API, 시작 속도와 GC 개선, 프리뷰·인큐베이터 기능, 지원 종료 예고를 정리합니다."
tags: [Java, OpenJDK]
ai_assisted: true
---

OpenJDK의 JDK 28 프로젝트 페이지에 따르면 JDK 28은 2026년 12월 3일 Rampdown Phase One(RDP1)에 들어갔습니다. 이 단계부터 기능 목록이 고정되어 더는 JEP가 추가되지 않으며, 2027년 3월 9일 정식 출시까지 버그 수정과 안정화만 이어집니다. 확정된 JEP는 12개이고, 구조적 동시성과 PEM API가 오랜 프리뷰를 끝내고 정식 기능이 됩니다.

<div class="summary" markdown="1">
**한눈에 보기**

- JDK 28은 RDP1에 들어가 기능이 동결되었고, 정식 출시는 2027년 3월 9일 예정입니다.
- 구조적 동시성(JEP 543)과 PEM 인코딩 API(JEP 542)가 바뀐 점 없이 정식 기능이 됩니다.
- 학습 실행에서 만든 네이티브 코드를 AOT 캐시에 넣는 AOT 코드 컴파일(JEP 544)이 들어갑니다.
- ZGC는 시작·워밍업 개선(JEP 545)과 선택형 적응형 힙 크기 조정(JEP 546)을, Shenandoah는 세대별 모드 기본값(JEP 535)을 얻습니다.
- 값 객체(JEP 401)는 프리뷰, 간단한 JSON API(JEP 540)는 인큐베이터로 들어오고, macOS/x64 포트는 제거 예정으로 지정됩니다.
</div>

{% include why.html q="JVM에는 JIT 컴파일러가 있는데, 왜 네이티브 코드를 미리 만들어 캐시에 저장할까?" a="JEP 544에 따르면 JIT 컴파일러는 애플리케이션이 도는 동안 자주 쓰이는 메서드를 골라 컴파일하므로, 시작 직후에는 컴파일 작업이 애플리케이션과 CPU를 나눠 씁니다. 코어가 적은 마이크로서비스 환경일수록 이 경쟁 때문에 시작과 워밍업이 늦어집니다. 학습 실행에서 미리 만든 최적화 코드를 캐시에서 바로 꺼내 쓰면 이 시간을 줄일 수 있고, 운영 중 작업 형태가 바뀌면 기존 JIT가 코드를 다시 만들어 최고 성능을 유지합니다." %}

## 1. JDK 28에 확정된 JEP와 일정

JDK 28 프로젝트 페이지에 실린 일정은 다음과 같습니다.

| 단계 | 날짜 |
| --- | --- |
| Rampdown Phase One | 2026-12-03 (진행 중) |
| Rampdown Phase Two | 2027-01-14 |
| Release Candidate | 2027-02-04 |
| 정식 출시(GA) | 2027-03-09 |

확정된 JEP 12개를 상태별로 나누면 다음과 같습니다.

| 상태 | JEP |
| --- | --- |
| 정식 | 542 PEM 인코딩, 543 구조적 동시성 |
| 구현 개선 | 535 Shenandoah 세대별 모드 기본값, 544 AOT 코드 컴파일, 545 ZGC 시작·워밍업, 546 ZGC 적응형 힙 크기 조정 |
| 프리뷰 | 401 값 객체, 539 JVM의 엄격한 필드 초기화, 547 지연 상수(4차) |
| 인큐베이터 | 540 간단한 JSON API, 548 Vector API(13차) |
| 지원 종료 예고 | 541 macOS/x64 포트 |

## 2. 정식이 되는 API와 시작 속도 개선

구조적 동시성은 여러 스레드에서 도는 관련 작업을 하나의 작업 단위로 다뤄 오류 처리와 취소를 단순하게 만드는 API입니다. JEP 543에 따르면 이 API는 JDK 19 인큐베이터로 시작해 JDK 21부터 JDK 27까지 프리뷰를 거듭했습니다. JDK 25에서 `StructuredTaskScope`의 공개 생성자가 정적 팩토리 메서드로 바뀌었고, JDK 27에서 `join()`이 던지는 예외용 타입 매개변수가 더해졌습니다. JDK 28에서는 더 바꾸지 않고 그대로 정식화합니다. PEM API(JEP 542)도 JDK 25부터 세 번의 프리뷰를 거쳐 변경 없이 정식이 되며, 키·인증서·인증서 폐기 목록을 PEM 형식으로 인코딩하고 다시 객체로 디코딩합니다.

AOT 코드 컴파일(JEP 544)은 기존 AOT 캐시에 C1·C2가 만든 네이티브 코드를 함께 저장합니다. 캐시를 만드는 방법은 이전 릴리스와 같고, 별도 옵션 없이 기본으로 AOT 코드가 들어갑니다.

```bash
# 학습 실행: 캐시 생성
java -XX:AOTCacheOutput=app.aot -cp app.jar com.example.App
# 운영 실행: 캐시 사용
java -XX:AOTCache=app.aot -cp app.jar com.example.App
```

JEP 544는 2코어 Linux/x64에서 프레임워크 기반 애플리케이션 다섯 개를 돌린 결과를 싣고 있습니다. AOT 코드 없는 캐시는 시작 시간을 약 50~70% 줄였고, AOT 코드를 넣은 캐시는 약 65~80% 줄였습니다. AOT 코드는 학습과 운영이 같은 CPU 아키텍처·기능, 같은 GC를 쓸 때만 쓰입니다. 조건이 맞지 않으면 HotSpot은 경고를 남기고 AOT 코드 없이 인터프리터와 JIT로 돌아가며, `-XX:AOTMode=required`를 주면 오류를 내고 종료합니다.

## 3. ZGC와 Shenandoah의 메모리 관리 변화

JEP 545는 ZGC가 기본으로 초기 힙을 2MB만 요청하고, 힙을 공격적으로 늘리며, 메모리를 4KB가 아닌 2MB 단위로 관리하도록 바꿉니다. JEP 546은 선택형 적응형 힙 크기 조정 정책을 더합니다. 이 정책을 켜면 최대 힙 기본값이 물리 메모리의 100%에서 약간의 예비분을 뺀 크기가 되고, ZGC가 메모리와 GC CPU 사용의 균형에 맞춰 힙을 늘리거나 줄입니다. 두 JEP는 이 조합이면 `-Xms`, `-Xmx`, `-XX:+AlwaysPreTouch`를 따로 정할 필요가 없다고 밝힙니다.

```bash
java -XX:+UseZGC -XX:+ZAdaptiveHeapSizing -jar app.jar
```

JEP 545의 Spring PetClinic 사례에서는 이 구성이 큰 힙을 미리 잡는 방식보다 시작 시간을 38% 줄였고, 작은 힙으로 시작하는 방식에서 80초 걸리던 워밍업을 10초로 줄였습니다. GC 강도는 `-XX:ZGCIntensity`로 조정하며 기본값은 5입니다. JEP 545는 기본 초기 힙이 2MB가 되면서, 큰 초기 힙에 맞춰 튜닝된 애플리케이션은 워밍업이 느려질 수 있다고 위험 요소로 적고 있습니다.

Shenandoah는 `ShenandoahGCMode` 기본값이 `satb`에서 `generational`로 바뀝니다(JEP 535). `-XX:ShenandoahGCMode=satb`로 비세대별 모드를 계속 쓸 수 있지만 제거 예정 경고가 출력되므로, JVM 출력을 파싱하는 도구는 영향을 받을 수 있습니다.

## 4. 프리뷰·인큐베이터 기능과 macOS/x64 지원 종료 예고

Project Valhalla의 값 객체(JEP 401)가 프리뷰로 들어옵니다. `value` 수식어로 선언한 값 클래스의 인스턴스는 객체 정체성이 없고, `==`가 참조 대신 필드 값을 비교합니다. 프리뷰 기능을 켜면 `Integer`, `LocalDate` 같은 일부 플랫폼 클래스도 값 클래스로 동작하고, 끄면 JDK 27과 똑같이 동작합니다. 사용하려면 `javac --release 28 --enable-preview`로 컴파일하고 `java --enable-preview`로 실행합니다. JVM 쪽 기반인 엄격한 필드 초기화(JEP 539)도 함께 프리뷰로 들어갑니다.

간단한 JSON API(JEP 540)는 `jdk.incubator.json` 모듈로 처음 인큐베이팅됩니다. `Json.parse`가 `JsonValue` 트리를 돌려주며, 파싱은 RFC 8259를 엄격히 따라 후행 쉼표·주석·중복 키를 허용하지 않습니다. 지연 상수(JEP 547)는 바뀐 점 없이 네 번째 프리뷰를 이어 가고, Vector API(JEP 548)는 16비트 부동소수점 `Vector<Float16>` 지원을 더해 13번째 인큐베이터로 남습니다.

macOS/x64 포트는 제거 예정으로 지정됩니다(JEP 541). Oracle 엔지니어들은 JDK 27부터 이 포트 유지보수를 멈췄고, JDK 28부터는 macOS/x64 빌드를 구성하면 `--enable-deprecated-ports` 옵션 없이는 오류가 납니다.

## 참고 자료

- [OpenJDK, JDK 28 프로젝트 페이지 (2026-12-03 갱신)](https://openjdk.org/projects/jdk/28/)
- [JEP 543: Structured Concurrency](https://openjdk.org/jeps/543)
- [JEP 542: PEM Encodings of Cryptographic Objects](https://openjdk.org/jeps/542)
- [JEP 544: Ahead-of-Time Code Compilation](https://openjdk.org/jeps/544)
- [JEP 545: Faster Startup and Warmup with ZGC](https://openjdk.org/jeps/545)
- [JEP 546: Adaptive Heap Sizing for ZGC](https://openjdk.org/jeps/546)
- [JEP 535: Shenandoah GC: Generational Mode by Default](https://openjdk.org/jeps/535)
- [JEP 401: Value Objects (Preview)](https://openjdk.org/jeps/401)
- [JEP 540: Simple JSON API (Incubator)](https://openjdk.org/jeps/540)
- [JEP 541: Deprecate the macOS/x64 Port for Removal](https://openjdk.org/jeps/541)
- [JEP 547: Lazy Constants (Fourth Preview)](https://openjdk.org/jeps/547)
- [JEP 548: Vector API (Thirteenth Incubator)](https://openjdk.org/jeps/548)
- [Inside Java Newscast #118, "Everything Great in JDK 28" (2026-12-05)](https://inside.java/newscast/118/)
