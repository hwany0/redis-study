# Redis 20 Day 집중 학습

Java/Spring 백엔드 개발자가 운영 관점에서 Redis를 다시 익히는 기록입니다.
매 Day마다 개념을 정리하고, 직접 장애를 재현해 본 뒤 4줄 포스트모템(원인 · 영향 · 대응 · 재발 방지)으로 남깁니다.

- 환경: macOS(Apple Silicon), Docker Desktop, `redis:7.4`
- 애플리케이션 예시: Spring Boot 3 / Lettuce / RedisTemplate / Redisson / Testcontainers

## 진도

| Day | 주제 | 상태 |
|---|---|---|
| 1 | [기초 · 메모리 감각 ①: TTL, KEYS vs SCAN](day01-basics/README.md) | ✅ |
| 2 | 기초 · 메모리 감각 ②: MEMORY USAGE, OBJECT ENCODING, 직렬화 | |
| 3 | Hash · List: HGETALL 위험, HSCAN, 키 분할 | |
| 4 | Set · ZSET: 랭킹, 지연 작업 큐 | |
| 5 | 원자성: MULTI/EXEC, WATCH, Lua | |
| 6 | 분산 락: SET NX PX, 소유자 토큰 해제, Redisson, 펜싱 토큰 | |
| 7 | Testcontainers 통합 테스트 · 동시성 테스트 | |
| 8 | 미니 프로젝트: Rate Limiter, 2FA 임시 코드 저장소 | |
| 9 | Pub/Sub의 한계: 유실, 다중 Pod 알림 누락 | |
| 10 | Redis Streams: Consumer Group, Pending List | |
| 11 | Spring Session Redis 내부 | |
| 12 | 영속성: RDB vs AOF | |
| 13 | 복제와 복제 지연 | |
| 14 | Sentinel 장애조치 | |
| 15 | Lettuce 튜닝 · 장애 격리 | |
| 16 | Cluster · maxmemory-policy | |
| 17 | 보안: ACL · TLS | |
| 18 | 성능 진단: SLOWLOG, Big/Hot Key | |
| 19 | Cache Stampede 대응 | |
| 20 | 운영 체크리스트 · 사전진단 재풀이 | |
