# 🏠 Homesweethome Notification Wiki

**Homesweethome** 프로젝트의 알림 기능 관련 기술 문서와 성능/구조 개선 사례, 그리고 학습한 개념들을 정리하는 공간입니다.

## 📚 문서 목차

### 🚀 성능 개선 (Performance Improvements)
> 대규모 트래픽 처리와 시스템 효율성을 높이기 위한 개선 기록입니다.

* [\[성능 개선\] 1. 트랜잭션 분리와 캐싱으로 알림 생성 성능 개선](%5B성능-개선%5D-1.-트랜잭션-분리와-캐싱으로-알림-생성-성능-개선)
* [\[성능 개선\] 2. 단체 알림 개선](%5B성능-개선%5D-2.-단체-알림-개선)
* [\[성능 개선\] 3. SSE 1만 동시 연결을 향해](%5B성능-개선%5D-3.-SSE-1만-동시-연결을-향해)

### 🏗 구조 개선 (Refactoring)
> 유지보수성과 확장성을 고려한 아키텍처 개선 기록입니다.

* [\[구조 개선\] 1. 다른 서비스와 결합도 낮추기](%5B구조-개선%5D-1.-다른-서비스와-결합도-낮추기)
* [\[구조 개선\] 2. 컴파일 타임에 알림 이벤트 객체 오류 찾기](%5B구조-개선%5D-2.-컴파일-타임에-알림-이벤트-객체-오류-찾기)
* [\[구조 개선\] 3. SSE 별도의 서버로 분리하기 feat.Redis](%5B구조-개선%5D-3.-SSE-별도의-서버로-분리하기-feat.Redis)
* [\[구조 개선\] 4. 비동기 큐 한계 극복하기 feat.kafka](%5B구조-개선%5D-4.-비동기-큐-한계-극복하기-feat.kafka)

### 📖 개념 정리 (Concepts)
> 개발 과정에서 깊이 있게 탐구한 기술적 개념들입니다.

* [\[개념 정리\] Epoll](%5B개념-정리%5D-Epoll)
* [\[개념 정리\] GenerationType.IDENTITY시 bulk insert가 되지 않는 이유](%5B개념-정리%5D-GenerationType.IDENTITY시-bulk-insert가-되지-않는-이유)
* [\[개념 정리\] Thread 1](%5B개념-정리%5D-Thread-1)
* [\[개념 정리\] Thread 2](%5B개념-정리%5D-Thread-2)
* [\[개념 정리\] Thread 3](%5B개념-정리%5D-Thread-3)
* [[개념 정리] SSE : SSE는 어떻게 연결을 유지할까?](https://github.com/dogyungkim/Homesweethome/wiki/%5B%EA%B0%9C%EB%85%90-%EC%A0%95%EB%A6%AC%5D-SSE-:-SSE는-어떻게-연결을-유지할까%3F)
* [[개념 정리] Spring MVC SseEmitter : 1만 연결하면 스레드가 1만개 필요하다고?](https://github.com/dogyungkim/Homesweethome/wiki/%5B%EA%B0%9C%EB%85%90-%EC%A0%95%EB%A6%AC%5D-Spring-MVC-SseEmitter-:-1만-연결하면-스레드가-1만개-필요하다고%3F)

---
> *지속적으로 업데이트되는 기술 블로그형 위키입니다.*
