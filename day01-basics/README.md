# Day 1 · 기초 & 메모리 감각 ① (2026-12-29)

## 핵심 정리
- **Redis는 명령을 한 번에 하나씩 처리한다.** 오래 걸리는 명령 하나가 다른 모든 요청을 기다리게 한다.
- **TTL 반환값**: `-1` = 키는 있으나 만료 없음(영구 키), `-2` = 키 없음.
- **`SET`으로 덮어쓰면 기존 TTL이 사라진다.** 유지하려면 `KEEPTTL`, 아니면 덮어쓸 때마다 TTL을 다시 지정.
- **`KEYS`는 패턴과 무관하게 전체 키를 훑는다.** 결과가 0건이어도 느리다.
- **`SCAN`은 나눠서 훑는다.** 커서가 `0`이 돌아올 때까지 반복해야 전체를 본 것. COUNT는 힌트이고, 같은 키가 중복으로 나올 수 있다(스캔 내내 존재한 키는 누락되지 않음).

## 실습 기록

### TTL
```
SET otp:u1 123456 EX 180   → TTL 180 근처
SET otp:u1 654321          → TTL -1  (EX 없이 덮어써서 TTL 사라짐)
SET otp:u1 222222 KEEPTTL  → TTL 유지(153)
TTL nokey                  → -2 (키 없음)
```
실무 함정: 2FA 코드 재발급 시 `opsForValue().set(key, code)`처럼 TTL 없이 덮어쓰면 **영원히 유효한 인증 코드**가 된다.

### 키 채우기
```
redis-benchmark -t set -n 1000000 -r 1000000 -q
DBSIZE → 632162
```
요청 100만 번 중 랜덤 키가 겹쳐 덮어쓴 결과. 서로 다른 키 비율은 이론상 1 − 1/e ≈ 63.2%와 일치. **유실이 아니라 도구의 동작.**

### KEYS vs SCAN
| | 결과 | 관찰 |
|---|---|---|
| `KEYS 'nomatch*'` | 0건 | SLOWLOG 실행 시간 **34,870µs(약 35ms)**, `--latency` max **24ms**로 튐 |
| `redis-cli --scan --pattern 'nomatch*'` | 0건 | 전체 시간은 더 길지만 `--latency` max 변화 없음 |

## 포스트모템: KEYS 한 번으로 전체 요청 지연
- **원인**: `KEYS 'nomatch*'`가 결과 0건인데도 키 63만 개를 전부 비교하느라 약 35ms 동안 단일 스레드를 점유했다.
- **영향**: 그동안 다른 요청이 모두 대기했다(PING 최대 24ms). 세션 저장소였다면 모든 Pod의 로그인 체크가 멈추고, 키가 수백만 개면 수백 ms 이상 지연과 타임아웃으로 이어진다.
- **대응**: 커서가 0이 될 때까지 반복하는 SCAN으로 교체(`redis-cli --scan`, Spring `RedisTemplate#scan`).
- **재발 방지**: 앱 계정 ACL에서 `-@dangerous`로 KEYS 차단, 코드 리뷰·CI에서 `keys(` 호출 금지, SLOWLOG 모니터링.

## Spring에서 SCAN
```java
public Set<String> findKeys(StringRedisTemplate template, String pattern) {
    var options = ScanOptions.scanOptions().match(pattern).count(1000).build();
    Set<String> result = new HashSet<>();                  // 중복 반환 대비
    try (Cursor<String> cursor = template.scan(options)) {  // 커서 0까지 반복
        cursor.forEachRemaining(result::add);
    }
    return result;
}
```

## 사전진단 (시작 전 답 → 피드백)
Day 20에 다시 풀어 비교한다.

| 문항 | 시작 전 이해 | 바로잡은 점 |
|---|---|---|
| 1. KEYS 대신 SCAN | 단일 스레드라 대기 발생. SCAN은 누락 가능 | 누락이 아니라 **중복**이 주의점. 커서 0까지 반복 |
| 2. SET NX PX 5000 락, 작업 6초 | 5초에 락이 풀려 다른 요청이 데이터를 오염 | PX 덕분에 영구 대기는 없음. 진짜 위험은 **남의 락을 DEL로 지우는 것** → 소유자 토큰 확인 Lua 해제 |
| 3. Cache Stampede | 모름 | 인기 키 만료 순간 동시 miss가 DB로 몰리는 현상. 싱글플라이트, TTL 지터, 조기 갱신 (Day 19) |
| 4. 대용량 Hash 위험 | 크니까 메모리 문제 | 본질은 **시간**: HGETALL·큰 키 삭제/만료가 단일 스레드를 막음 → HSCAN, UNLINK, lazyfree |
| 5. maxmemory / allkeys-lru | 미설정 시 OOM. lru는 모름 | 미설정이면 컨테이너 OOMKilled로 전체 유실. allkeys-lru는 오래 안 쓴 세션을 **조용히 삭제**. 세션 저장소는 보통 noeviction + 메모리 알람 |

## 남은 의문
- 단일 스레드 막힘을 숫자로는 봤지만 체감은 아직 약함 → Day 3(큰 Hash), Day 18(큰 키 삭제)에서 다시 확인
