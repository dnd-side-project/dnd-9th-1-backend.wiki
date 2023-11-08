## ⚙️ 푸시 알림 기능 개발

### ✅ 구현 기능

<img width="215" alt="스크린샷 2023-11-03 오후 2 18 13" src="https://github.com/dnd-side-project/dnd-9th-1-backend/assets/82302520/a88ccb88-2c91-4e4c-a4d1-faaa55aecd0a">

마일스톤에는 사용자가 선택한 **요일과 시간**에 리마인드 알림을 보내주는 기능이 있습니다. 

**비즈니스 규칙**
- 요일은 복수 선택이 가능하다.
- 시간 설정은 30분 단위로 가능하다. (ex. 7:00 -> 7:30 -> 8:00)
- 사용자는 알림을 받을지 여부를 직접 선택 가능하다.

### ✅ 구현 코드
```java
    @Scheduled(cron = "0 */30 * * * *", zone = "Asia/Seoul") // 30분 단위로 스케줄러가 동작합니다.
    public void sendAlarm()
    {
        DayOfWeek dayOfWeek = LocalDate.now().getDayOfWeek(); // 오늘이 어떤 요일인지 알아옵니다.
        LocalTime localTime = LocalTime.now(); // 현재 시간을 구합니다.
        LocalTime now = LocalTime.of(localTime.getHour(), localTime.getMinute(), 0);
         
        // 현재 요일과 시간에 해당하는 목표 리스트를 구해옵니다.
        List<DetailGoalAlarmResponse> detailGoalAlarmList = detailGoalQueryRepository.getMemberIdListDetailGoalAlarmTimeArrived(dayOfWeek, now);        

        // 조회한 목표의 사용자들에게 순차적으로 알림을 전송합니다.
        detailGoalAlarmList.forEach(alarmDto -> 
                        applicationEventPublisher.publishEvent(new AlarmEvent(alarmDto.uid(), alarmDto.detailGoalTitle())));
    }
```