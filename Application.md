- Application 개발 관련 기록

<br>

## Blog Post

- [Spring Boot Multi DataSource Setup for DB Replication(MySQL)](https://beaniejoy.tistory.com/109)

<br>

## 좋아요 기능 개발

### 프로세스

1. 모든 작업 one transaction에 해결 

```
1. 좋아요 버튼 클릭시 `prayer_likes` 신규 저장
2. `prayer_lapses`의 `like_count` 필드에 +1 update
```
위 방식은 구현방식은 아주 간단해서 좋다.  
하지만 치명적인 단점 존재
- 사용자들이 좋아요 누를 때마다 개별건 마다 prayer_lapses 데이터에 lock을 걸어야 한다.
- 이렇게 되면 동시성에 대한 성능이 떨어지게 된다.  
(만약 팔로우가 많은 유저의 게시글에 대해서 한꺼번에 많은 사람들이 좋아요를 누른다면?? 대기열마냥 차례차례 기다려야한다.)

2. 배치로 진행 (요걸로 진행해보기)

```
1. 좋아요 버튼 클릭시 `prayer_likes` 신규 저장
2. `prayer_like_events` 신규 저장  
3. 배치로 `prayer_like_events` 데이터 가져와서 prayer_lapses - like_count update
```

위 프로세스의 문제점은 배치 스케줄러의 주기에 따라 좋아요 반영에 대해 지연 발생(완전 실시간 X)

만약 event driven 방식이라면 개선 가능한 것인가?

3. event driven 방식 (X)

```
1. 좋아요 버튼 클릭시 `prayer_likes`신규 저장 (매핑 위해 필요)
2. kafka 통해 like event 전달
3. listener에서 prayer_lapses의 like_count를 bulk로 update (중간 throttling 필요)
  3-1. listener에 오면 prayer_like_events에 우선 저장
  3-2. lastLikeAppliedAt(redis) + throttlingDuration > current_time (millisec 단위로 계산) 조건 체크
    3-2-1. 만약 true면 `prayer_like_events` 값 가져와서 `prayer_lapses` like_count bulk update
    3-2-2. false면 return; (끝)
  3-3. prayer_lapses like_count에 신규 반영 되었으면 lastLikeAppliedAt 현재 시간으로 update(redis)
```
위 방식 고려해볼 것  
throttling_duration 동안 쌓인 event들을 가지고 한꺼번에 prayer_lapses에 반영하기 때문에 lock 걸리는 횟수가 줄어든다.

취약점이 있는데 이벤트가 안들어오면 throttling 걸려 반영되지 못한 prayer_like_events 데이터가 발생할 수도 있다.    
이를 위해 배치를 병행해서 돌린다거나 보조 처리 프로세스가 필요해 보이는데 이것도 좋은 방법인지 모르겠음

### 기도제목 게시글 좋아요 리스트 조회

redis cache 같은 곳에 post id > list(member_id, username, user_id) 데이터 적재 필요  
LIKE, LIKE_CANCEL 이벤트에 따라 최종적으로 해당 list에 insert 혹은 delete를 해야할 필요가 있어 보임

<br>

## 기도 제목 피드 개발

twitter의 simple read 방식 고려  