<h1>Fault Injetion</h1>
<ul>
<li>각 애플리케이션 Pod는 1개의 AZ당 2대씩 배치</li>
</ul>
<h3>1. 1번째 AZ-C 장애  (Network, EBS, ASG)</h3>
<ul>
<li>
<p>2c private·data 서브넷 네트워크 차단,</p>
</li>
<li>
<p>2c PVC EBS(Redis·Vault·Prometheus-0·Loki-0) I/O 멈춤,</p>
</li>
<li>
<p>2c ASG 증설 막기</p>
</li>
<li>
<p>chat·ai RDS failover</p>
</li>
<li>
<p>RDS Failover 30초 소요 잘 넘어가는거 확인 완료</p>
</li>
</ul>
<h3>문제들 정리</h3>
<h4>로그인 불가</h4>
<ul>
<li>로그를 통한 확인</li>
</ul>
<pre><code class="language-yaml">io.lettuce.core.RedisCommandTimeoutException:  // Redis timeout?
Command timed out after 1 second(s)

2026-11-23 16:57:37.5922026-11-23T16:57:37.589+09:00 ERROR 1 --- [mulo] 
[io-8080-exec-36] c.k.t.m.g.e.GlobalExceptionHandler       : 처리되지 않은 예외

2026-11-23 16:56:14.441	at org.apache.catalina.valves.ErrorReportValve.invoke(
ErrorReportValve.java:86) ~[tomcat-embed-core-11.0.24.jar!/:na]

2026-11-23 16:56:14.441	at 
org.springframework.security.web.access.ExceptionTranslationFilter.doFilter
(ExceptionTranslationFilter.java:120) ~[spring-security-web-7.1.1.jar!/:7.1.1]

2026-11-23 16:56:14.441	at org.springframework.security
.web.access.ExceptionTranslationFilter.doFilter(ExceptionTranslationFilter
.java:126) ~[spring-security-web-7.1.1.jar!/:7.1.1]

2026-11-23 16:56:14.441	at 
io.lettuce.core.internal.ExceptionFactory.createTimeoutException
(ExceptionFactory.java:63) 
~[lettuce-core-7.5.2.RELEASE.jar!/:7.5.2.RELEASE/5728917]
</code></pre>
<ul>
<li>RedisTimeout 예외가 가장 먼저보였다</li>
<li>로그인하는데 Redis Timeout?</li>
<li>로그인 과정에 Redis가 개입했다는 사실 확인 코드 파보자</li>
</ul>
<pre><code class="language-java">if (authorization != null &amp;&amp; authorization.startsWith(BEARER_PREFIX)) {
            JwtTokenProvider.AccessTokenDetails tokenDetails;
            try {
                tokenDetails = jwtTokenProvider.extractAccessTokenDetails(
                        authorization.substring(BEARER_PREFIX.length()));
            } catch (JwtException exception) {
                securityErrorWriter.write(response, ErrorCode.UNAUTHORIZED);
                return;
            }

            boolean revoked;
            try {
                revoked = tokenDetails.sessionId() == null
                        ? sessionRevocationStore.areLegacyUserTokensRevoked(tokenDetails.userId())
                        : sessionRevocationStore.isSessionRevoked(tokenDetails.sessionId());
            } catch (RuntimeException exception) {
                securityErrorWriter.write(response, ErrorCode.INTERNAL_SERVER_ERROR);
                return;
            }
            
            
            
    @Override
    public boolean isSessionRevoked(String sessionId) {
        return commands().exists(sessionKey(sessionId)) &gt; 0;
    }
</code></pre>
<p>로그인한 요청 → SecurityConfig:108의 필터 → JwtAuthenticationFilter:62에서 Redis에 EXISTS mulo:security:revoked-session:&lt;세션ID&gt; 조회 → Redis가 응답하지 않으면 1초 timeout → :64에서 500 응답하는 것으로 설정되어있었음</p>
<p>그렇다면 로그인을 하기 위해선 Redis Pod가 죽으면 안된다는 결론이 나옴</p>
<p>그렇다면 이것을 해결하기 위해</p>
<p>Sentinel 구성을 생각해야함 센티넬을 하면서 2가지 조건이 필요함</p>
<p>조건 1: master가 누구인지 알아내기</p>
<ul>
<li>Redis에 INFO replication이라고 물으면 role:master 또는 role:slave라고 답합니다.</li>
<li>프록시가 이 답을 직접 확인해서 role:master인 쪽으로만 보내야 합니다.</li>
</ul>
<p>조건 2: Pub/Sub 연결을 끊지 않고 통과시키기</p>
<ul>
<li>채팅과 알림은 Redis에 &quot;이 채널 메시지 오면 알려 줘&quot;라며 연결을 계속 열어 둡니다(SUBSCRIBE).</li>
<li>프록시가 이 긴 연결을 그대로 이어 줘야 합니다.</li>
</ul>
<p><a href="https://app.notion.com/p/11-23-Fault-Injection-421a4d6a830980a694f0f65525a04744?pvs=21">11/23~ Fault Injection 추가 공부</a></p>
<p>HA proxy 설정 후</p>
<h3>1-2. 2번째 AZ-C 장애 (Network, EBS, ASG)</h3>
<p>2026-11-24 2c AZ 장애 훈련(FIS) 문제 확인.</p>
<ol>
<li><strong>장애 후 Pod가 한 AZ에 몰린 채 남음</strong>: 장애 중 2c 노드가 분산 계산에서 빠져 backend·frontend·Envoy가 모두 2a로 옮겨졌고, 2c가 복구된 뒤에도 그대로 남았습니다(현재 backend 4, frontend 4, Envoy 4개가 2a 워커 1대에 있음). <code>topologySpreadConstraints</code>는 배치할 때만 적용되기 때문입니다. 이 상태에서 2a가 죽으면 서비스 전체가 멈춥니다.</li>
<li><strong>죽은 Pod로 요청이 계속 감</strong>: Gateway에 BackendTrafficPolicy가 없어, 노드가 NotReady로 바뀌어 엔드포인트에서 빠지기까지(1~2분) Envoy가 응답 없는 2c Pod로 요청을 보냈습니다.</li>
<li>ALB 상태 검사</li>
</ol>
<h3>1-3. 3번째 AZ-C 장애 (Network, EBS, ASG)</h3>
<h3>장애 직후 약 50초 멈춤<strong>원인 추정</strong></h3>
<p>멈춘 구간이 끝난 때가 2c 노드가 NotReady로 바뀐 10:42:08과 같다. Envoy Service가 <code>externalTrafficPolicy: Cluster</code>라서, ALB가 살아 있는 2a 노드로 보낸 요청도 kube-proxy가 2c의 Envoy Pod로 넘길 수 있다.</p>
<p><strong>다음 조치:</strong> <code>externalTrafficPolicy: Local</code>로 바꿔 각 노드가 자기 노드의 Envoy로만 보내게 한다. 그러면 ALB 상태 검사(약 20초)만으로 2c를 뺄 수 있다. Envoy가 없는 노드는 ALB에서 unhealthy가 되므로 general 노드마다 Envoy가 있는지 함께 확인한다.</p>
<h3>2-1. 1번째 AZ-B 장애 (RDS Faliover, Network, EBS, ASG)</h3>
<ul>
<li>FIS 시작 시간 11:54:36</li>
</ul>

구간 (FIS 시작 기준) | 요청 | 실패 | p95 | 상태
-- | -- | -- | -- | --
0 ~ 90초 | 6,972 | 1,762 | 5,003ms | 전면 장애
90 ~ 245초 | 28,558 | 743 | 1,629ms | 느림·간헐 실패
245 ~ 614초 (장애 계속) | 139,319 | 31 | 116ms | 정상
장애 종료 후 | 96,325 | 49 | 70ms | 정상


<ul>
<li>
<p>RDS Faliover 완료 시간</p>
<ul>
<li>11:54:56 – 11:55:53</li>
<li>RDS failover. ai 11:55:28, api 11:55:36, chat 11:55:53 완료</li>
<li>Failover 시간은 30~55초, 평균 약 42초안에 Failover 된다는 것 확인</li>
</ul>
</li>
<li>
<p>DB 정상 처리 구간</p>
<ul>
<li>
<p>BE api 11:57:34.340 부터 정상 처리 되기 시작</p>
</li>
<li>
<p>출처</p>
<ul>
<li>Loki</li>
</ul>
<pre><code class="language-java">2026-11-24 11:57:34.668info2026-11-24T11:57:34.665+09:00  
INFO 1 --- [mulo] [           main] 
o.s.d.j.r.query.QueryEnhancerFactories   : 
Hibernate is in classpath; If applicable, HQL parser will be used.

2026-11-24 11:57:34.584info2026-11-24T11:57:34.584+09:00  
INFO 1 --- [mulo] [           main] 
o.s.d.j.r.query.QueryEnhancerFactories   : 
Hibernate is in classpath; If applicable, HQL parser will be used.

2026-11-24 11:57:34.362info2026-11-24T11:57:34.362+09:00  
INFO 1 --- [mulo] [io-8080-exec-50] 
c.k.t.mulo.upload.service.UploadService  : 
Upload lookup result: uploadId=39218, userId=5568, result=FOUND

2026-11-24 11:57:34.340
info2026-11-24T11:57:34.340+09:00  
INFO 1 --- [mulo] [io-8080-exec-50] 
c.k.t.mulo.upload.service.UploadService  : 
Upload lookup diagnostic: uploadId=39218, userId=5568, 
cutoff=2026-11-24T10:57:34.339965122, 
clockZone=Asia/Seoul, jvmTimezone=Asia/Seoul
</code></pre>
</li>
</ul>
</li>
<li>
<p>정상 오류 인지 구간 파악</p>
<ul>
<li>
<p>11:54:56 – 11:55:53 문제가 있어야함 (알고 있는 부분 Failover 되는 시간)</p>
</li>
<li>
<p>11:55:53 이후: readiness 10초를 감안하면 11:56:03부터 정상 처리가 되어야 함</p>
</li>
<li>
<p>실제</p>
<ul>
<li>11:56:00 무렵부터 일부만 처리됨 (backend 1 ~ 4개)</li>
<li>11:58:40에야 정상 (380 RPS, p95 500ms 이하)</li>
<li>기대보다 약 2분 37초 늦어짐</li>
</ul>
</li>
</ul>
</li>
<li>
<p>그렇다면 11:56:03 ~ 11:57:34</p>
<ul>
<li>정상 처리가 왜 안됐는지 파악이 필요함</li>
</ul>
</li>
<li>
<p>11:55:54 | liveness 실패로 정상 Pod 4개를 강제 종료</p>
</li>
<li>
<p>출처: kubelet 이벤트</p>
<pre><code class="language-java">11:55:54 Killing Container backend failed liveness probe, 
will be restarted (×4: fw62j, l7fvd, l927k, wv6nj)
</code></pre>
</li>
<li>
<p>마지막 DB failover 완료(11:55:53) 바로 다음에 원래 처리하던 Pod 4개가 서비스에서 빠짐</p>
</li>
<li>
<p>현재 Backend timeout 최대 60s까지 liveness를 체크하는데,</p>
<ul>
<li>DB Failover 이후 11:55:53 이후 처리가 되긴 했으나,</li>
</ul>
</li>
<li>
<p>다시 정리해보자</p>
<ul>
<li>
<p>RDS Failover 완료 시간 11:54:56 – 11:55:53 동안 이루어졌다.</p>
</li>
<li>
<p>근데 11:55:54 즉, Failover 직후에 backend Pod가 재시작하게 됨</p>
</li>
<li>
<p>Failover가 끝났는데도 liveness probe가 실패했다.</p>
</li>
<li>
<p>DB 연결 풀이 여전히 막혀 있었다. Connection is not available, request timed out after 5000ms가 11:55:30 ~ 11:56:00에 2,193건</p>
</li>
<li>
<p>DNS 조회가 아직 실패하고 있었다. Failed to resolve 'redis.redis.svc.cluster.local'가 11:55:26 ~ 11:56:01 (출처: Loki)</p>
</li>
<li>
<p>JDBC URL에 connectTimeout·socketTimeout이 없어서, 옛 primary로 열린 연결이 응답 없이 매달려 풀이 늦게 회복됐다.</p>
</li>
<li>
<p>기동 중 DB 주소를 찾지 못해 종료</p>
<pre><code class="language-java">Caused by: java.net.UnknownHostException: 
mulo-v3-prod-api...: Temporary failure in name resolution 
(11:55:45 / 11:55:55 / 11:56:00, 출처: Loki)
</code></pre>
</li>
</ul>
</li>
</ul>
<p>TimeTable</p>
<pre><code class="language-java">11:54:06  KEDA가 backend 5 → 8개로 늘림 
					└ 새 Pod 3개가 기동 중(약 40초 소요)에 11:54:46 장애 발생
			
11:54:36  FIS 시작 → 2b 차단, DB 응답 없음 → 요청 전부 timeout
          └ 풀의 기존 연결(옛 primary)이 응답 없이 매달림 (socketTimeout 없음)
11:54:56  RDS failover 시작
11:55:04  liveness 첫 실패 (/actuator/health가 DB 대기로 5초 초과, 역산)
11:55:20  CoreDNS(2b) 응답 없음 → DNS 조회 실패 → 기동 중 Pod 종료(exit 1)
          └ 새 primary로 새 연결도 못 만듦 → 연결 풀 막힘 (Connection is not available 2,193건)
          └ kube-proxy는 CoreDNS 하나를 랜덤으로 골라 질의하는데.. CoreDNS(2b) 2개의 Pod 존재
          └ 2/3 질의 대답 X 그대로 실패처리

11:55:53  RDS failover 완료 (3개 모두 2c)
11:55:54  liveness 60초 누적 실패 → 정상 Pod 4개 강제 재시작
          └ 같은 시각 BE Pod 기동 완료 → 처리 가능한 Pod 1개
11:56:01  DNS 실패 로그 끝 
					└ 2b kubelet apiServer 상태 보고 x → 
					└ Controller-manager 2b NotReady 상태로 변경
				
11:56:05  남은 Pod 1~4개로 처리 재개 → 연결 풀 부족, 처리 속도 저하 및 실패 증가
11:56:39  강제 재시작 대상 4개, Graceful Shutdown 45초 초과로 SIGKILL(137) → 
11:56:46  재기동 시작

11:58:06  재시작한 4개 기동 완료 (83초, 평소 2배) → 8개 모두 기동
11:58:40  정상화
12:00:59  2b의 CoreDNS 2개가 축출돼 2c에 다시 생성 (2a 1개, 2c 2개로 치우침)
12:04:50  FIS 종료, 2b 복귀
</code></pre>
<ul>
<li>조치
<ul>
<li>CoreDNS descheduler를 통한 분산배치</li>
</ul>
</li>
</ul>
<h3>2-2. 2번째 AZ-B 장애 (RDS Faliover, Network, EBS, ASG)</h3>
<ul>
<li>
<p>해결된 문제</p>
<ul>
<li>Backend Pod 재시작 8건 → 0건</li>
<li>DNS 조회 실패 15건 → 2건</li>
</ul>
</li>
<li>
<p>결과</p>
<ul>
<li>장애 복구 시간 4분 → <strong>16분</strong></li>
<li>FIS시 실패율 1.5% → <strong>18.5%</strong></li>
<li>FIS 종료 후 실패율 0.05% → <strong>34.0%</strong></li>
</ul>
</li>
<li>
<p>RDS Failover 완료 시간</p>
<ul>
<li>15:48:29 ~ 15:49:24</li>
<li>ai 15:48:59, api 15:49:02, chat 15:49:24 완료</li>
<li>Failover 시간 30 ~ 50초 (1차와 비슷)</li>
<li>출처: RDS → Events</li>
</ul>
</li>
<li>
<p>정상 오류 인지 구간 파악</p>
<ul>
<li>15:48:29 ~ 15:49:24: 문제가 있어야 하는 구간 (Failover 시간)</li>
<li>15:49:24 이후: backend가 재시작하지 않으니 바로 정상 처리 가능해야함</li>
</ul>
</li>
<li>
<p>실제</p>
<ul>
<li>15:49 ~ 16:04 동안 계속 실패 (30초마다 약 580건이 5초 timeout)</li>
<li>FIS가 끝난 15:58:28 이후에도 실패가 계속됨</li>
<li>16:04:17에야 정상화</li>
<li>기대보다 약 14분 50초 늦어짐</li>
</ul>
</li>
<li>
<p>그렇다면 이번엔 15:49:24 ~ 16:04:17</p>
<ul>
<li>DB는 살아 있는데 왜 처리를 못 했는지 파악이 필요함</li>
</ul>
</li>
<li>
<p>주요 쿼리 (약 5000줄 조금씩 달라짐 waiting)</p>
</li>
</ul>
<pre><code class="language-java">HikariPool-1 - Connection is not available, request timed out after 5000ms
(total=3, active=3, idle=0, waiting=24) 
</code></pre>
<ul>
<li>
<p>위와 같은 로그가 15분 동안 나타났다.</p>
</li>
<li>
<p>1차때는 waiting이 같은 경우는 있어도 길어봐야 한 두번이였지만, 15분동안 지속됐다는 것은 커넥션자체를 잡고 애플리케이션에서 놓아주지 않았다는 뜻</p>
<ul>
<li>애플리케이션과 DB가 연결을 시도할때 TCP 연결을 기본적으로 시행한다.</li>
</ul>
</li>
<li>
<p>즉, Timeout없이 내내 커넥션을 풀지 않았고, 15분동안 다른 에러 요청 또한 나오지 않았다.</p>
</li>
<li>
<p>그리고 15분 50초 뒤 연결이 해제되고 정상 처리 되기 시작했다.</p>
</li>
</ul>
<pre><code class="language-java">16:04:17 JDBC exception executing SQL [Communications link failure]
Caused by: java.net.SocketException: Connection timed out
</code></pre>
<ul>
<li>executing SQL
<ul>
<li>“SQL을 실행하는 중에 실패했다&quot;는 뜻으로, 새로 연결하다 난 에러가 아니라, 이미 들고 있던 선으로 질문하고 기다리던 중 끊긴 것</li>
</ul>
</li>
<li>Connection timed out
<ul>
<li>앱이 아니라 OS가 &quot;이 선은 죽었다&quot;고 포기할 때 나는 에러, 앱이 정한 timeout이었다면 Read timed out이라고 찍힌다. <code>하지만 Read timed out은 로그 분석 결과 0건</code></li>
</ul>
</li>
<li>이를 바탕으로 추정한다면
<ul>
<li>OS단에서 TCP 연결을 끊었구나라고 추정할 수 있다.</li>
<li>그럼 OS Parameter를 확인해본다</li>
</ul>
</li>
</ul>
<pre><code class="language-java">sysctl net.ipv4.tcp_retries2
결과 : net.ipv4.tcp_retries2 = 15
- tcp_retries2
  - 보낸 패킷에 응답(ACK)이 없을 때 OS가 재전송을 몇 번 하고 포기할지 정하는 값
  - 재전송 간격이 0.2초 → 0.4초 → 0.8초 … 처럼 두 배씩 늘어나고, 최대 120초까지 늘어남
  - 15회면 이론상 약 15분 25초 뒤 포기 (리눅스 기본값)
</code></pre>
<ul>
<li>
<p>net.ipv4.tcp_retries2</p>
<ul>
<li>확립된 TCP 연결에서 응답이 없을 때, 연결을 강제 종료(abort)하기 전까지의 최대 재전송 횟수</li>
</ul>
</li>
<li>
<p>이론상 가능하다는 판단 그렇다면 2가지 방법을 고려</p>
<ul>
<li>
<p>OS단에서 net.ipv4.tcp_retries2 수정</p>
<ul>
<li>이것은 노드 자체의 설정을 건드리는 것</li>
<li>현재 우리는 DB 자체 커넥션을 잡고 있는 시간이 문제인건데</li>
<li>이거랑 아무 관련이 없는 노드의 모든 연결에 관여하게 돼, 영향이 어디까지 갈지 분석과 디버깅이 더 어려워질 수 있다.</li>
</ul>
</li>
<li>
<p>애플리케이션 커넥션 설정 자체에서 응답을 받지 못하면 timeout 설정</p>
<ul>
<li>아무래도 애플리케이션과 DB의 관계에 대한 얘기기 때문에 이것으로 결정</li>
</ul>
</li>
</ul>
</li>
<li>
<p>그렇다면 Connection Time out, Socket Timeout 뭘 추가해야하는가?</p>
<ul>
<li>
<p>Connection Timeout</p>
<ul>
<li>커넥션을 구성하는데 소요되는 시간의 임계치</li>
<li>그렇다면 이거 짧으면 무조건 좋은거 아닌가요? 구성하는데 짧으면 짧을수록 빨리 데이터 전송을시작할 수 있잖아요!
<ul>
<li>timeout은 연결 속도를 정하는 값이 아니라 &quot;이 시간 안에 안 되면 포기&quot;하는 한계값이다.</li>
<li>짧게하면 DB가 정상이여도 연결을 시도하자마자 포기하는 문제가 생긴다.</li>
</ul>
</li>
<li>그렇다면 적정 시간은 어떻게 정하나요?</li>
</ul>
<ol>
<li>정상 연결이 실패하지 않을 만큼 길게
<ul>
<li>평소 연결 시간: 같은 VPC 안이라 수 ms</li>
<li>패킷 유실 대비: 리눅스는 응답이 없으면 1초 → 3초 시점에 연결 요청을 재전송한다. 이걸 한두 번 기다려 줘야 패킷 하나 유실로 실패하지 않는다. (tcp_retries)</li>
<li>failover 직후: 모든 서버가 새 primary로 한꺼번에 재연결해서 응답이 수백 ms ~ 1초대로 느려질 수 있다. → 최소 2초 이상</li>
</ul>
</li>
<li>죽은 주소에 오래 매달리지 않을 만큼 짧게
<ul>
<li>설정하지 않으면 OS 기본값(tcp_syn_retries=6)으로 약 127초까지 기다린다.</li>
<li>failover가 끝나 새 주소로 바뀌면 바로 다시 시도할 수 있도록, failover 시간(30~55초)보다 충분히 짧아야 한다.</li>
<li>→ 30초 이하</li>
</ul>
</li>
</ol>
<ul>
<li>2초 이상 30초 이하 중 결정해야한다.</li>
<li>결정: 5초 (connectTimeout=5000)
<ul>
<li>재전송 2번(1초, 3초)까지 기다릴 수 있다.</li>
<li>failover 중 옛 주소로 가더라도 5초마다 포기하고 다시 시도하므로, 주소가 바뀐 뒤 늦어도 5초 안에 새 primary로 붙는다.</li>
</ul>
</li>
<li>이것 또한 검증이 필요하다 그렇기에 3번째 존 장애에서 검증하도록 한다.</li>
</ul>
</li>
<li>
<p>Socket Timeout</p>
<ul>
<li>
<p>이미 맺어진 커넥션에서 쿼리를 보낸 뒤 응답을 기다리는 시간의 임계치</p>
</li>
<li>
<p>정확히는 쿼리 전체 시간이 아니라, DB에서 아무 데이터도 오지 않는 시간이다.</p>
<ul>
<li>응답이 조금씩이라도 오고 있으면 30초가 넘어도 끊지 않는다.</li>
</ul>
</li>
<li>
<p>지금은 OS가 포기할 때까지(tcp_retries2=15, 약 15분) 기다린다.</p>
<ul>
<li>2차 장애에서 실측 15분 50초 → 장애가 16분이었던 직접 원인</li>
</ul>
</li>
<li>
<p>이것도 짧으면 무조건 좋은 거 아닌가요?</p>
<ul>
<li>아니다. Connection Timeout과 마찬가지로 &quot;이 시간 안에 응답이 없으면 포기&quot;하는 한계값이다.</li>
<li>짧게 하면 정상적으로 오래 걸리는 쿼리도 중간에 끊긴다.
<ul>
<li>무거운 조회, 집계 쿼리(월간 리포트, 인기 장소 캐시 등)</li>
<li>다른 트랜잭션의 잠금(lock)을 기다리는 쿼리</li>
</ul>
</li>
<li>끊어도 DB 서버에서는 그 쿼리가 계속 실행된다. 앱이 연결만 버리는 것이라, 쿼리 취소가 아니다. → 짧게 잡으면 DB에는 쿼리가 계속 돌고 앱은 실패하는, 더 안 좋은 상황이 된다.</li>
</ul>
</li>
<li>
<p>그렇다면 적정 시간은 어떻게 정하나요?</p>
<ol>
<li>
<p>가장 오래 걸리는 정상 쿼리보다 길게</p>
<ul>
<li>부하 테스트 API p99는 약 1초</li>
</ul>
</li>
<li>
<p>사용자 요청이 끊기기 전에 앱이 먼저 포기하도록</p>
<ul>
<li>Envoy 요청 timeout이 55초다. 이보다 길면, 사용자는 이미 실패 응답을 받았는데 앱은 계속 기다린다.</li>
</ul>
</li>
</ol>
<ul>
<li>결정: 30초 (socketTimeout=30000)
<ul>
<li>정상 쿼리(약 1초)보다 충분히 길고, Envoy timeout(55초)보다 짧다.</li>
<li>2b 장애 때 매달린 연결이 15분 50초 → 30초 안에 풀린다.</li>
</ul>
</li>
<li>검증 방법
<ul>
<li>3차 2b 장애 훈련에서 매달린 연결이 30초 안에 끊기는지 확인한다.</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
</ul>
<p><a href="https://waspro.tistory.com/406">https://waspro.tistory.com/406</a></p>
<p><a href="https://like-while.tistory.com/69">https://like-while.tistory.com/69</a></p>
</li>
</ul>
<h3>2-3. 3번째 AZ-B 장애 (RDS Failover, Network, EBS, ASG)</h3>
<p>FIS 시작 시간 10:27:23</p>
<ul>
<li>2차 장애 대응과 달라진 점
<ul>
<li>JDBC URL에 connectTimeout=5000&amp;socketTimeout=30000 추가</li>
<li>응답 없는 DB 연결을 OS가 아니라 애플리케이션이 30초 안에 끊게 함</li>
</ul>
</li>
<li>해결된 문제
<ul>
<li>장애 복구 시간 16분 → 약 2분</li>
<li>FIS 중 실패율 18.5% → 0.82%</li>
<li>FIS 종료 후 실패율 34.0% → 0.04%</li>
<li>커넥션 풀 막힘 15분 50초 → 약 2분</li>
</ul>
</li>
<li>RDS Failover 완료 시간
<ul>
<li>10:27:42 ~ 10:29:26</li>
<li>chat 10:28:21, api 10:28:34, ai 10:29:26 완료</li>
<li>Failover 시간 39 ~ 40초 (1, 2차와 비슷)</li>
<li>출처: RDS → Events</li>
</ul>
</li>
<li>정상 오류 인지 구간 파악
<ul>
<li>10:27:36 ~ 10:28:34 문제가 있어야 하는 구간 (2b 차단 ~ chat·api,ai Failover 완료)</li>
<li>10:28:34 이후: socketTimeout이 매달린 연결을 끊어 주니 곧바로 정상 처리가 가능해야 함 (조건)</li>
</ul>
</li>
</ul>
<h2>Fault Injection 결과</h2>
<ul>
<li>DB Failover 완료 이후</li>
<li>요청 18만 4,095건 중 48건 실패, 실패율 0.026%</li>
<li>48건 모두 완료 후 1분 안에 발생, 그 뒤로는 0건</li>
<li>응답 속도
<ul>
<li>p50 50, p95 170ms</li>
<li>약 1분 동안 p99가 1.4 ~ 2.9초로 튀는 요청이 일부 존재</li>
<li>전체 Failover 완료 1분 뒤부터 p95 72~80ms, p99 약 190ms로 안정</li>
</ul>
</li>
<li>SLO 99.9% 기준 Error Budget
<ul>
<li>Failover 이후 구간 실패율 0.026%로 기준 0.1% 안에 들어옴</li>
<li>FIS 10분 전체로 보면 실패율 0.82%라 이 구간만 놓고는 기준을 넘음
<ul>
<li>이를 해결하기 위해선
<ul>
<li>Multi-AZ DB 클러스터</li>
<li>RDS Proxy 도입</li>
<li>= 비용 증가이기 때문에 고려하지 현재 서비스 상황에서 고려하지 않음</li>
</ul>
</li>
</ul>
</li>
<li>한 달 기준 Error Budget 43분 12초 중 이번 장애(약 2분)가 약 4.6% 사용
<ul>
<li>같은 AZ 장애가 한 달에 20번 넘게 나야 예산을 다 쓸 수 있음</li>
<li>재해에도 Error Budget을 지키는 구성 완료</li>
</ul>
</li>
</ul>
</li>
</ul>
<!-- notionvc: 19dd2348-ab56-404b-91ea-016dbb4d0b54 --># Fault Injetion

- 각 애플리케이션 Pod는 1개의 AZ당 2대씩 배치

### 1. 1번째 AZ-C 장애  (Network, EBS, ASG)

- 2c private·data 서브넷 네트워크 차단,
- 2c PVC EBS(Redis·Vault·Prometheus-0·Loki-0) I/O 멈춤,
- 2c ASG 증설 막기
- chat·ai RDS failover

- RDS Failover 30초 소요 잘 넘어가는거 확인 완료

### 문제들 정리

#### 로그인 불가

- 로그를 통한 확인

```yaml
io.lettuce.core.RedisCommandTimeoutException:  // Redis timeout?
Command timed out after 1 second(s)

2026-11-23 16:57:37.5922026-11-23T16:57:37.589+09:00 ERROR 1 --- [mulo] 
[io-8080-exec-36] c.k.t.m.g.e.GlobalExceptionHandler       : 처리되지 않은 예외

2026-11-23 16:56:14.441	at org.apache.catalina.valves.ErrorReportValve.invoke(
ErrorReportValve.java:86) ~[tomcat-embed-core-11.0.24.jar!/:na]

2026-11-23 16:56:14.441	at 
org.springframework.security.web.access.ExceptionTranslationFilter.doFilter
(ExceptionTranslationFilter.java:120) ~[spring-security-web-7.1.1.jar!/:7.1.1]

2026-11-23 16:56:14.441	at org.springframework.security
.web.access.ExceptionTranslationFilter.doFilter(ExceptionTranslationFilter
.java:126) ~[spring-security-web-7.1.1.jar!/:7.1.1]

2026-11-23 16:56:14.441	at 
io.lettuce.core.internal.ExceptionFactory.createTimeoutException
(ExceptionFactory.java:63) 
~[lettuce-core-7.5.2.RELEASE.jar!/:7.5.2.RELEASE/5728917]
```

- RedisTimeout 예외가 가장 먼저보였다
- 로그인하는데 Redis Timeout?
- 로그인 과정에 Redis가 개입했다는 사실 확인 코드 파보자

```java
if (authorization != null && authorization.startsWith(BEARER_PREFIX)) {
            JwtTokenProvider.AccessTokenDetails tokenDetails;
            try {
                tokenDetails = jwtTokenProvider.extractAccessTokenDetails(
                        authorization.substring(BEARER_PREFIX.length()));
            } catch (JwtException exception) {
                securityErrorWriter.write(response, ErrorCode.UNAUTHORIZED);
                return;
            }

            boolean revoked;
            try {
                revoked = tokenDetails.sessionId() == null
                        ? sessionRevocationStore.areLegacyUserTokensRevoked(tokenDetails.userId())
                        : sessionRevocationStore.isSessionRevoked(tokenDetails.sessionId());
            } catch (RuntimeException exception) {
                securityErrorWriter.write(response, ErrorCode.INTERNAL_SERVER_ERROR);
                return;
            }
            
            
            
    @Override
    public boolean isSessionRevoked(String sessionId) {
        return commands().exists(sessionKey(sessionId)) > 0;
    }
```

로그인한 요청 → SecurityConfig:108의 필터 → JwtAuthenticationFilter:62에서 Redis에 EXISTS mulo:security:revoked-session:<세션ID> 조회 → Redis가 응답하지 않으면 1초 timeout → :64에서 500 응답하는 것으로 설정되어있었음

그렇다면 로그인을 하기 위해선 Redis Pod가 죽으면 안된다는 결론이 나옴

그렇다면 이것을 해결하기 위해 

Sentinel 구성을 생각해야함 센티넬을 하면서 2가지 조건이 필요함

조건 1: master가 누구인지 알아내기

- Redis에 INFO replication이라고 물으면 role:master 또는 role:slave라고 답합니다.
- 프록시가 이 답을 직접 확인해서 role:master인 쪽으로만 보내야 합니다.

조건 2: Pub/Sub 연결을 끊지 않고 통과시키기

- 채팅과 알림은 Redis에 "이 채널 메시지 오면 알려 줘"라며 연결을 계속 열어 둡니다(SUBSCRIBE).
- 프록시가 이 긴 연결을 그대로 이어 줘야 합니다.

[11/23~ Fault Injection 추가 공부](https://app.notion.com/p/11-23-Fault-Injection-421a4d6a830980a694f0f65525a04744?pvs=21) 

HA proxy 설정 후

### 1-2. 2번째 AZ-C 장애 (Network, EBS, ASG)

2026-11-24 2c AZ 장애 훈련(FIS) 문제 확인.

1. **장애 후 Pod가 한 AZ에 몰린 채 남음**: 장애 중 2c 노드가 분산 계산에서 빠져 backend·frontend·Envoy가 모두 2a로 옮겨졌고, 2c가 복구된 뒤에도 그대로 남았습니다(현재 backend 4, frontend 4, Envoy 4개가 2a 워커 1대에 있음). `topologySpreadConstraints`는 배치할 때만 적용되기 때문입니다. 이 상태에서 2a가 죽으면 서비스 전체가 멈춥니다.
2. **죽은 Pod로 요청이 계속 감**: Gateway에 BackendTrafficPolicy가 없어, 노드가 NotReady로 바뀌어 엔드포인트에서 빠지기까지(1~2분) Envoy가 응답 없는 2c Pod로 요청을 보냈습니다.
3. ALB 상태 검사

### 1-3. 3번째 AZ-C 장애 (Network, EBS, ASG)

### 장애 직후 약 50초 멈춤**원인 추정**

멈춘 구간이 끝난 때가 2c 노드가 NotReady로 바뀐 10:42:08과 같다. Envoy Service가 `externalTrafficPolicy: Cluster`라서, ALB가 살아 있는 2a 노드로 보낸 요청도 kube-proxy가 2c의 Envoy Pod로 넘길 수 있다. 

**다음 조치:** `externalTrafficPolicy: Local`로 바꿔 각 노드가 자기 노드의 Envoy로만 보내게 한다. 그러면 ALB 상태 검사(약 20초)만으로 2c를 뺄 수 있다. Envoy가 없는 노드는 ALB에서 unhealthy가 되므로 general 노드마다 Envoy가 있는지 함께 확인한다.

### 2-1. 1번째 AZ-B 장애 (RDS Faliover, Network, EBS, ASG)

- FIS 시작 시간 11:54:36

| 구간 (FIS 시작 기준) | 요청 | 실패 | p95 | 상태 |
| --- | --- | --- | --- | --- |
| 0 ~ 90초 | 6,972 | 1,762 | 5,003ms | 전면 장애 |
| 90 ~ 245초 | 28,558 | 743 | 1,629ms | 느림·간헐 실패 |
| 245 ~ 614초 (장애 계속) | 139,319 | 31 | 116ms | 정상 |
| 장애 종료 후 | 96,325 | 49 | 70ms | 정상 |
- RDS Faliover 완료 시간
    - 11:54:56 – 11:55:53
    - RDS failover. ai 11:55:28, api 11:55:36, chat 11:55:53 완료
    - Failover 시간은 30~55초, 평균 약 42초안에 Failover 된다는 것 확인
    

- DB 정상 처리 구간
    - BE api 11:57:34.340 부터 정상 처리 되기 시작
    - 출처
        - Loki
        
        ```java
        2026-11-24 11:57:34.668info2026-11-24T11:57:34.665+09:00  
        INFO 1 --- [mulo] [           main] 
        o.s.d.j.r.query.QueryEnhancerFactories   : 
        Hibernate is in classpath; If applicable, HQL parser will be used.
        
        2026-11-24 11:57:34.584info2026-11-24T11:57:34.584+09:00  
        INFO 1 --- [mulo] [           main] 
        o.s.d.j.r.query.QueryEnhancerFactories   : 
        Hibernate is in classpath; If applicable, HQL parser will be used.
        
        2026-11-24 11:57:34.362info2026-11-24T11:57:34.362+09:00  
        INFO 1 --- [mulo] [io-8080-exec-50] 
        c.k.t.mulo.upload.service.UploadService  : 
        Upload lookup result: uploadId=39218, userId=5568, result=FOUND
        
        2026-11-24 11:57:34.340
        info2026-11-24T11:57:34.340+09:00  
        INFO 1 --- [mulo] [io-8080-exec-50] 
        c.k.t.mulo.upload.service.UploadService  : 
        Upload lookup diagnostic: uploadId=39218, userId=5568, 
        cutoff=2026-11-24T10:57:34.339965122, 
        clockZone=Asia/Seoul, jvmTimezone=Asia/Seoul
        ```
        

- 정상 오류 인지 구간 파악
    - 11:54:56 – 11:55:53 문제가 있어야함 (알고 있는 부분 Failover 되는 시간)
    
    - 11:55:53 이후: readiness 10초를 감안하면 11:56:03부터 정상 처리가 되어야 함
    - 실제
        - 11:56:00 무렵부터 일부만 처리됨 (backend 1 ~ 4개)
        - 11:58:40에야 정상 (380 RPS, p95 500ms 이하)
        - 기대보다 약 2분 37초 늦어짐

- 그렇다면 11:56:03 ~ 11:57:34
    - 정상 처리가 왜 안됐는지 파악이 필요함

- 11:55:54 | liveness 실패로 정상 Pod 4개를 강제 종료
- 출처: kubelet 이벤트
    
    ```java
    11:55:54 Killing Container backend failed liveness probe, 
    will be restarted (×4: fw62j, l7fvd, l927k, wv6nj)
    ```
    
- 마지막 DB failover 완료(11:55:53) 바로 다음에 원래 처리하던 Pod 4개가 서비스에서 빠짐
- 현재 Backend timeout 최대 60s까지 liveness를 체크하는데,
    - DB Failover 이후 11:55:53 이후 처리가 되긴 했으나,

- 다시 정리해보자
    - RDS Failover 완료 시간 11:54:56 – 11:55:53 동안 이루어졌다.
    - 근데 11:55:54 즉, Failover 직후에 backend Pod가 재시작하게 됨
    - Failover가 끝났는데도 liveness probe가 실패했다.
    - DB 연결 풀이 여전히 막혀 있었다. Connection is not available, request timed out after 5000ms가 11:55:30 ~ 11:56:00에 2,193건
    - DNS 조회가 아직 실패하고 있었다. Failed to resolve 'redis.redis.svc.cluster.local'가 11:55:26 ~ 11:56:01 (출처: Loki)
    - JDBC URL에 connectTimeout·socketTimeout이 없어서, 옛 primary로 열린 연결이 응답 없이 매달려 풀이 늦게 회복됐다.
    - 기동 중 DB 주소를 찾지 못해 종료
        
        ```java
        Caused by: java.net.UnknownHostException: 
        mulo-v3-prod-api...: Temporary failure in name resolution 
        (11:55:45 / 11:55:55 / 11:56:00, 출처: Loki)
        ```
        

TimeTable

```java
11:54:06  KEDA가 backend 5 → 8개로 늘림 
					└ 새 Pod 3개가 기동 중(약 40초 소요)에 11:54:46 장애 발생
			
11:54:36  FIS 시작 → 2b 차단, DB 응답 없음 → 요청 전부 timeout
          └ 풀의 기존 연결(옛 primary)이 응답 없이 매달림 (socketTimeout 없음)
11:54:56  RDS failover 시작
11:55:04  liveness 첫 실패 (/actuator/health가 DB 대기로 5초 초과, 역산)
11:55:20  CoreDNS(2b) 응답 없음 → DNS 조회 실패 → 기동 중 Pod 종료(exit 1)
          └ 새 primary로 새 연결도 못 만듦 → 연결 풀 막힘 (Connection is not available 2,193건)
          └ kube-proxy는 CoreDNS 하나를 랜덤으로 골라 질의하는데.. CoreDNS(2b) 2개의 Pod 존재
          └ 2/3 질의 대답 X 그대로 실패처리

11:55:53  RDS failover 완료 (3개 모두 2c)
11:55:54  liveness 60초 누적 실패 → 정상 Pod 4개 강제 재시작
          └ 같은 시각 BE Pod 기동 완료 → 처리 가능한 Pod 1개
11:56:01  DNS 실패 로그 끝 
					└ 2b kubelet apiServer 상태 보고 x → 
					└ Controller-manager 2b NotReady 상태로 변경
				
11:56:05  남은 Pod 1~4개로 처리 재개 → 연결 풀 부족, 처리 속도 저하 및 실패 증가
11:56:39  강제 재시작 대상 4개, Graceful Shutdown 45초 초과로 SIGKILL(137) → 
11:56:46  재기동 시작

11:58:06  재시작한 4개 기동 완료 (83초, 평소 2배) → 8개 모두 기동
11:58:40  정상화
12:00:59  2b의 CoreDNS 2개가 축출돼 2c에 다시 생성 (2a 1개, 2c 2개로 치우침)
12:04:50  FIS 종료, 2b 복귀
```

- 조치
    - CoreDNS descheduler를 통한 분산배치

### 2-2. 2번째 AZ-B 장애 (RDS Faliover, Network, EBS, ASG)

- 해결된 문제
    - Backend Pod 재시작 8건 → 0건
    - DNS 조회 실패 15건 → 2건

- 결과
    - 장애 복구 시간 4분 → **16분**
    - FIS시 실패율 1.5% → **18.5%**
    - FIS 종료 후 실패율 0.05% → **34.0%**

- RDS Failover 완료 시간
    - 15:48:29 ~ 15:49:24
    - ai 15:48:59, api 15:49:02, chat 15:49:24 완료
    - Failover 시간 30 ~ 50초 (1차와 비슷)
    - 출처: RDS → Events

- 정상 오류 인지 구간 파악
    - 15:48:29 ~ 15:49:24: 문제가 있어야 하는 구간 (Failover 시간)
    - 15:49:24 이후: backend가 재시작하지 않으니 바로 정상 처리 가능해야함

- 실제
    - 15:49 ~ 16:04 동안 계속 실패 (30초마다 약 580건이 5초 timeout)
    - FIS가 끝난 15:58:28 이후에도 실패가 계속됨
    - 16:04:17에야 정상화
    - 기대보다 약 14분 50초 늦어짐
    
- 그렇다면 이번엔 15:49:24 ~ 16:04:17
    - DB는 살아 있는데 왜 처리를 못 했는지 파악이 필요함
- 주요 쿼리 (약 5000줄 조금씩 달라짐 waiting)

```java
HikariPool-1 - Connection is not available, request timed out after 5000ms
(total=3, active=3, idle=0, waiting=24) 
```

- 위와 같은 로그가 15분 동안 나타났다.
- 1차때는 waiting이 같은 경우는 있어도 길어봐야 한 두번이였지만, 15분동안 지속됐다는 것은 커넥션자체를 잡고 애플리케이션에서 놓아주지 않았다는 뜻
    - 애플리케이션과 DB가 연결을 시도할때 TCP 연결을 기본적으로 시행한다.

- 즉, Timeout없이 내내 커넥션을 풀지 않았고, 15분동안 다른 에러 요청 또한 나오지 않았다.
- 그리고 15분 50초 뒤 연결이 해제되고 정상 처리 되기 시작했다.

```java
16:04:17 JDBC exception executing SQL [Communications link failure]
Caused by: java.net.SocketException: Connection timed out
```

- executing SQL
    - “SQL을 실행하는 중에 실패했다"는 뜻으로, 새로 연결하다 난 에러가 아니라, 이미 들고 있던 선으로 질문하고 기다리던 중 끊긴 것
- Connection timed out
    - 앱이 아니라 OS가 "이 선은 죽었다"고 포기할 때 나는 에러, 앱이 정한 timeout이었다면 Read timed out이라고 찍힌다. `하지만 Read timed out은 로그 분석 결과 0건`
- 이를 바탕으로 추정한다면
    - OS단에서 TCP 연결을 끊었구나라고 추정할 수 있다.
    - 그럼 OS Parameter를 확인해본다

```java
sysctl net.ipv4.tcp_retries2
결과 : net.ipv4.tcp_retries2 = 15
- tcp_retries2
  - 보낸 패킷에 응답(ACK)이 없을 때 OS가 재전송을 몇 번 하고 포기할지 정하는 값
  - 재전송 간격이 0.2초 → 0.4초 → 0.8초 … 처럼 두 배씩 늘어나고, 최대 120초까지 늘어남
  - 15회면 이론상 약 15분 25초 뒤 포기 (리눅스 기본값)
```

- net.ipv4.tcp_retries2
    - 확립된 TCP 연결에서 응답이 없을 때, 연결을 강제 종료(abort)하기 전까지의 최대 재전송 횟수
- 이론상 가능하다는 판단 그렇다면 2가지 방법을 고려
    - OS단에서 net.ipv4.tcp_retries2 수정
        - 이것은 노드 자체의 설정을 건드리는 것
        - 현재 우리는 DB 자체 커넥션을 잡고 있는 시간이 문제인건데
        - 이거랑 아무 관련이 없는 노드의 모든 연결에 관여하게 돼, 영향이 어디까지 갈지 분석과 디버깅이 더 어려워질 수 있다.
    
    - 애플리케이션 커넥션 설정 자체에서 응답을 받지 못하면 timeout 설정
        - 아무래도 애플리케이션과 DB의 관계에 대한 얘기기 때문에 이것으로 결정

- 그렇다면 Connection Time out, Socket Timeout 뭘 추가해야하는가?
    - Connection Timeout
        - 커넥션을 구성하는데 소요되는 시간의 임계치
        - 그렇다면 이거 짧으면 무조건 좋은거 아닌가요? 구성하는데 짧으면 짧을수록 빨리 데이터 전송을시작할 수 있잖아요!
            - timeout은 연결 속도를 정하는 값이 아니라 "이 시간 안에 안 되면 포기"하는 한계값이다.
            - 짧게하면 DB가 정상이여도 연결을 시도하자마자 포기하는 문제가 생긴다.
        - 그렇다면 적정 시간은 어떻게 정하나요?
        1.  정상 연결이 실패하지 않을 만큼 길게
            - 평소 연결 시간: 같은 VPC 안이라 수 ms
            - 패킷 유실 대비: 리눅스는 응답이 없으면 1초 → 3초 시점에 연결 요청을 재전송한다. 이걸 한두 번 기다려 줘야 패킷 하나 유실로 실패하지 않는다. (tcp_retries)
            - failover 직후: 모든 서버가 새 primary로 한꺼번에 재연결해서 응답이 수백 ms ~ 1초대로 느려질 수 있다. → 최소 2초 이상
        2. 죽은 주소에 오래 매달리지 않을 만큼 짧게
            - 설정하지 않으면 OS 기본값(tcp_syn_retries=6)으로 약 127초까지 기다린다.
            - failover가 끝나 새 주소로 바뀌면 바로 다시 시도할 수 있도록, failover 시간(30~55초)보다 충분히 짧아야 한다.
            - → 30초 이하
        - 2초 이상 30초 이하 중 결정해야한다.
        - 결정: 5초 (connectTimeout=5000)
            - 재전송 2번(1초, 3초)까지 기다릴 수 있다.
            - failover 중 옛 주소로 가더라도 5초마다 포기하고 다시 시도하므로, 주소가 바뀐 뒤 늦어도 5초 안에 새 primary로 붙는다.
        - 이것 또한 검증이 필요하다 그렇기에 3번째 존 장애에서 검증하도록 한다.
    
    - Socket Timeout
        - 이미 맺어진 커넥션에서 쿼리를 보낸 뒤 응답을 기다리는 시간의 임계치
        - 정확히는 쿼리 전체 시간이 아니라, DB에서 아무 데이터도 오지 않는 시간이다.
            - 응답이 조금씩이라도 오고 있으면 30초가 넘어도 끊지 않는다.
        - 지금은 OS가 포기할 때까지(tcp_retries2=15, 약 15분) 기다린다.
            - 2차 장애에서 실측 15분 50초 → 장애가 16분이었던 직접 원인
        - 이것도 짧으면 무조건 좋은 거 아닌가요?
            - 아니다. Connection Timeout과 마찬가지로 "이 시간 안에 응답이 없으면 포기"하는 한계값이다.
            - 짧게 하면 정상적으로 오래 걸리는 쿼리도 중간에 끊긴다.
                - 무거운 조회, 집계 쿼리(월간 리포트, 인기 장소 캐시 등)
                - 다른 트랜잭션의 잠금(lock)을 기다리는 쿼리
            - 끊어도 DB 서버에서는 그 쿼리가 계속 실행된다. 앱이 연결만 버리는 것이라, 쿼리 취소가 아니다. → 짧게 잡으면 DB에는 쿼리가 계속 돌고 앱은 실패하는, 더 안 좋은 상황이 된다.
        
        - 그렇다면 적정 시간은 어떻게 정하나요?
            1. 가장 오래 걸리는 정상 쿼리보다 길게
                - 부하 테스트 API p99는 약 1초
            
            1.  사용자 요청이 끊기기 전에 앱이 먼저 포기하도록
                - Envoy 요청 timeout이 55초다. 이보다 길면, 사용자는 이미 실패 응답을 받았는데 앱은 계속 기다린다.
            - 결정: 30초 (socketTimeout=30000)
                - 정상 쿼리(약 1초)보다 충분히 길고, Envoy timeout(55초)보다 짧다.
                - 2b 장애 때 매달린 연결이 15분 50초 → 30초 안에 풀린다.
            - 검증 방법
                - 3차 2b 장애 훈련에서 매달린 연결이 30초 안에 끊기는지 확인한다.
    
    https://waspro.tistory.com/406
    
    https://like-while.tistory.com/69
    

### 2-3. 3번째 AZ-B 장애 (RDS Failover, Network, EBS, ASG)

FIS 시작 시간 10:27:23

- 2차 장애 대응과 달라진 점
    - JDBC URL에 connectTimeout=5000&socketTimeout=30000 추가
    - 응답 없는 DB 연결을 OS가 아니라 애플리케이션이 30초 안에 끊게 함
- 해결된 문제
    - 장애 복구 시간 16분 → 약 2분
    - FIS 중 실패율 18.5% → 0.82%
    - FIS 종료 후 실패율 34.0% → 0.04%
    - 커넥션 풀 막힘 15분 50초 → 약 2분
- RDS Failover 완료 시간
    - 10:27:42 ~ 10:29:26
    - chat 10:28:21, api 10:28:34, ai 10:29:26 완료
    - Failover 시간 39 ~ 40초 (1, 2차와 비슷)
    - 출처: RDS → Events
- 정상 오류 인지 구간 파악
    - 10:27:36 ~ 10:28:34 문제가 있어야 하는 구간 (2b 차단 ~ chat·api,ai Failover 완료)
    - 10:28:34 이후: socketTimeout이 매달린 연결을 끊어 주니 곧바로 정상 처리가 가능해야 함 (조건)

## Fault Injection 결과

- DB Failover 완료 이후
- 요청 18만 4,095건 중 48건 실패, 실패율 0.026%
- 48건 모두 완료 후 1분 안에 발생, 그 뒤로는 0건
- 응답 속도
    - p50 50, p95 170ms
    - 약 1분 동안 p99가 1.4 ~ 2.9초로 튀는 요청이 일부 존재
    - 전체 Failover 완료 1분 뒤부터 p95 72~80ms, p99 약 190ms로 안정
- SLO 99.9% 기준 Error Budget
    - Failover 이후 구간 실패율 0.026%로 기준 0.1% 안에 들어옴
    - FIS 10분 전체로 보면 실패율 0.82%라 이 구간만 놓고는 기준을 넘음
        - 이를 해결하기 위해선
            - Multi-AZ DB 클러스터
            - RDS Proxy 도입
            - = 비용 증가이기 때문에 고려하지 현재 서비스 상황에서 고려하지 않음
    - 한 달 기준 Error Budget 43분 12초 중 이번 장애(약 2분)가 약 4.6% 사용
        - 같은 AZ 장애가 한 달에 20번 넘게 나야 예산을 다 쓸 수 있음
        - 재해에도 Error Budget을 지키는 구성 완료