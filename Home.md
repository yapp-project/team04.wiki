Welcome to the team04 wiki!

Android
- [PRND android style guide 룰](https://github.com/PRNDcompany/android-style-guide)을 따름
- margin은 기본 16dp를 기준으로 움직임 (single_margin)
- BaseActivity를 활용해볼까 고민중

각 RnR
- 전체적인 기능
> 1. AlarmManager + FCM Push + NotificationManager
> 2. SharedPreference
> 3. Retrofit2
> 4. Realm DB 라이브러리 활용 고민 중
> 5. 카메라 - 2차 뎁캠 이후
> 6. 가족 연동 기능 - 2차 뎁캠 이후
> 7. 캘린더 - 2차 뎁캠 이후

2차 DevCamp까지의 Agenda

## 스플래시 로그인 Activity
> 1. 기초화면 구현
> 2. 카카오 로그인
> 3. 네이버 로그인

## 메인 Activity
> 1. 기초화면 구현
> 2. Circle Progress bar
> 3. recyclerview + LinePagerIndicatorDecoration

## 추가 화면 Activity
> 1. 기초화면 구현 (식물 리스트 + 식물 상세)
> 2. ViewPager
> 3. RecyclerView

## 상세보기 Activity
> 1. 기초화면 구현

## 마이페이지 Activity
> 1. 미정

## To 기획

1. 우리 회원가입할때 회원들에게 어떤 정보 받나?
> A : 이름, 이메일만 받음 (그러므로 로그인과 회원가입을 동시에 진행해도 상관 없음)

2. 기획에서 언급된 내용 말고 식물의 다른 정보를 가져올 게 있는가? (ex> 식물종 등)
> [해당 api 리스트](http://www.nongsaro.go.kr/portal/ps/psz/psza/contentMain.ps?menuId=PS03954) 에서 **실내정원용 식물**을 다룰 예정  
> 샘플은 [여기](http://api.nongsaro.go.kr/sample/rest/garden/gardenList.jsp) 참고  
> 해당 내용 참고하고 우리가 식물에 대해 더 받아야할 정보가 있는지 확인 필요  

  
=> 해당 내용이 확정된 이후 서버 작업이 가능함!
