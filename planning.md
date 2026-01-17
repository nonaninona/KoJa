# 🚀 Project KoJa : 코틀린 & 자바 Deep Dive
> **"언어는 도구일 뿐, 핵심은 프로그래밍의 본질이다."**

## 1. 프로젝트 개요 (Overview) 👋
**Project KoJa**는 단순한 언어 문법 암기를 넘어, **'대용량 트래픽을 견디는 견고한 소프트웨어'** 를 만들기 위한 엔지니어링 여정입니다.
코틀린(Kotlin)을 주력 언어로 사용하여 핀테크/이커머스 환경의 문제 상황을 해결하고, 그 과정에서 JVM 생태계와 프로그래밍의 핵심 원리(동시성, 메모리, 비동기)를 집요하게 파고듭니다.

## 2. 문제 정의 (Problem Definition) 🤔
### 📍 Current Situation (As-Is)
* **Status:** 대규모 트래픽을 다루는 백엔드 개발자로 입사 후 온보딩 중 👨‍💻
* **Background:**
    * Java 기반의 백엔드 프로젝트 경험 보유.
    * Kotlin Android 경험이 있으나, 서버 사이드 Kotlin의 깊이 부족.
* **Pain Points:**
    * 기능 구현은 가능하지만, **"이게 왜 코틀린스러운(Idiomatic) 코드인가?"** 에 대한 확신 부족.
    * Java와 Kotlin의 문법 차이 이면에 있는 **설계 철학**이나 **JVM 동작 원리** 연결 고리 미흡.
* **Root Causes:**
    * **Time Constraint:** 취업 준비 및 프로젝트 일정 압박으로 인해, "동작 원리(Why)"보다는 "구현(How)"에 집중할 수밖에 없었던 물리적 시간 부족. ⏳
    * **Comfort Zone:** 익숙한 Java 스타일로 코딩해도 기능이 동작하므로, 굳이 언어의 깊은 특성을 파고들 유인이 적었음.

### 🎯 Desired Goal (To-Be)
1.  **Programming Fundamentals:** 언어에 구애받지 않는 프로그래밍 기본기(비동기, 메모리 모델, 동시성 제어) 확립.
2.  **Kotlin Native:** Java 코드를 번역하는 수준을 넘어, Kotlin의 철학이 담긴 우아하고 안전한 코드 작성.
3.  **Deep Dive:** "Why?"라는 질문을 통해 CS 지식과 JVM 생태계까지 지식의 깊이를 확장.

## 3. 학습 전략 (Methodology) 🛠️
이 프로젝트는 **'상황 부여 -> 구현 -> 심층 탐구'** 의 루프(Loop)를 따릅니다.

### 🔄 The Loop: [ Do ➡️ Think ➡️ Dig ]
1.  **Do (Implementation):**
    * 정의된 문제 상황(Scenario)을 해결하는 코드를 작성한다.
    * 기존의 Java 습관을 버리고 가장 **Kotlin스러운 방식**을 고민한다.
2.  **Think (Analysis):**
    * "이 코드가 왜 Java 스타일보다 안전한가?"
    * "유지보수성과 가독성 측면에서 어떤 이점이 있는가?"를 분석한다.
3.  **Dig (Principles):**
    * 추상화된 코드 뒤에 숨겨진 **Low-level 원리**를 파헤친다.
    * *Example:* "불변 객체(`val`)가 멀티스레드 환경에서 왜 락(Lock) 없이 안전한가? -> JVM Heap 메모리 구조와 GC 영향도 분석"

## 4. 미션 시나리오 : 무결성 주문 시스템 (Scenario) 🛒
실무와 유사한 **'고동시성 주문/결제 시스템'** 을 구축하며 문제를 해결합니다.

### 📊 목표 성능 및 트래픽 (Target Performance)
* **DAU:** 100만 명 가정
* **Target TPS:** 평시 300 TPS / **피크(Hot Deal) 5,000 TPS**
* **Latency:** P99 기준 200ms 이내

### 🔑 핵심 API (Core APIs)
| Method | URI | 설명 | Key Challenge |
| :-- | :-- | :-- | :-- |
| `POST` | `/orders` | 주문 생성 | 재고 차감 및 데이터 정합성 보장 |
| `POST` | `/orders/{id}/payment` | 결제 승인 | 외부 API 연동(Latency) 및 트랜잭션 |
| `POST` | `/orders/{id}/cancel` | 주문 취소 | 상태 변경(Immutable 객체 교체) |
| `GET` | `/orders/{id}` | 주문 단건 조회 | Null Safety 및 조회 성능 |
| `GET` | `/users/{id}/orders` | 유저 주문 목록 | 대량 데이터 페이징 |

## 5. 단계별 로드맵 (Roadmap) 🗺️

### 🐣 Step 1. 도메인 모델링과 불변성 (Domain & Immutability)
> **Goal:** "잘못된 코드로 인한 버그를 컴파일 타임에 원천 차단한다."
* **Environment:** Pure Kotlin (No Framework), JUnit5
* **Requirements:**
    * 모든 도메인 객체(`Order`, `User`)의 **완전한 불변성(Immutable)** 보장.
    * `Null` 가능성을 `Optional`이 아닌 Kotlin의 타입 시스템(`?`)으로 제어.
    * 상태 변경 시 `Setter`가 아닌 `copy()`를 통한 새로운 객체 반환.
* **Tech Keywords:** `data class`, `val`, `Sealed Class`, `Elvis Operator(?:)`, `Defensive Copy`, `Call by Value`

### 🐥 Step 2. 동시성 제어 (Concurrency)
> **Goal:** "5,000명이 동시에 주문해도 재고는 정확해야 한다."
* **Environment:** Pure Kotlin + Multi-thread Test
* **Requirements:**
    * 공유 자원(재고)에 대한 경쟁 상태(Race Condition) 해결.
    * `synchronized` 없이 Kotlin의 `Mutex`나 `Atomic` 타입을 활용한 스레드 안전성 확보.
    * 테스트 코드를 통해 동시성 이슈 발생 및 해결 과정 증명.
* **Tech Keywords:** `Mutex`, `Atomic Types`, `CAS(Compare-And-Swap)`, `Race Condition`, `Thread Safety`, `Visibility(volatile)`

### 🦅 Step 3. 비동기 및 논블로킹 (Async & Non-Blocking)
> **Goal:** "외부 결제 지연(Latency)에도 서버 스레드는 멈추지 않는다."
* **Environment:** Spring Boot (WebFlux), R2DBC, Coroutines
* **Requirements:**
    * Blocking I/O(기존 방식)와 Non-Blocking I/O(Coroutines)의 성능/리소스 차이 비교.
    * `suspend` 함수를 활용한 비동기 컨트롤러 및 서비스 구현.
    * 대량의 트래픽을 적은 수의 스레드로 처리하는 구조 설계.
* **Tech Keywords:** `Coroutines(suspend)`, `Flow`, `Structured Concurrency`, `Spring WebFlux`, `R2DBC`, `Context Switching`

---
### 📚 Key Topics
* **🛡️ Safety:** Null Safety, Immutability
* **⚡ Concurrency:** Thread vs Coroutine, Blocking vs Non-Blocking
* **📦 Performance:** Lazy Evaluation, Inline Functions, GC Efficiency
* **🏗️ Architecture:** OOP & FP Harmony, Domain Driven Design