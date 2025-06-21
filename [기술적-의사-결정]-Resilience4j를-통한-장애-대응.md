# 🔍 도입 이유
- Slack 메시지 발송 실패에 대한 실패 대응 로직이 없었고, 시스템의 안정성과 장애 대응을 위해 Resilience4j를 사용함

<br>

# ✅ 장점
- CircuitBreaker, Retry, RateLimiter 등 다양한 기능 지원
- Spring Boot와의 연동이 뛰어남
- actuator 및 metrics로 실시간 모니터링 가능

<br>
    
# ❌ 단점
- 정책 간 우선순위 또는 중첩 설정에 대한 이해 필요
- 잘못 설정 시 오히려 장애 회복이 지연될 수 있음

<br>
    
# ⚡결정 이유
- Slack 메시지 실패 시 fallback 처리 및 재시도 로직을 통해 데이터 유실을 방지하고자 함. 실제 장애 복구 시에도 정상적으로 메시지가 재전송됨을 확인했음.
    
<br>

# 🔨 향후 개선 방향
- 향후 사용자 트래픽 기준으로 RateLimiter 동적 조정, Kafka 기반의 비동기 fallback 확장 고려