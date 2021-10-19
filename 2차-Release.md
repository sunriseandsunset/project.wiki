# 2차 Release :couple: :sunny:
* :pushpin: 리뷰작성 - post, /api/reivews, {'title':title , 'content':content}, review_write
* :pushpin: 리뷰목록조회 - get, /api/reivews, reivew_list
* :pushpin: 로그인- post,/login {'id':id,'password':password} ,login
* :pushpin: 즐겨찾기(하트) - post , /heart {'place':place} #명소이름 넘겨주기 ,heart 
* :pushpin: 즐겨찾기 된 것 보여주기 (빨간하트로) -get ,/heart , show_heart
* :pushpin: 카카오맵 카테고리별 장소검색 - get ,/api/facilities, show_facilities


##  :file_folder: 10/9 일 까지 - 2차 release1 

### :paperclip: 10/7일까지 
* 로그인기능  - 중환
* 지도 
* 프론트엔드 
* 일몰 일출 api 해결 
* 2페이지에 지역명소정보출력 (사진포함)(인기순서배제) - 수영
* 3페이지
* 2페이지 명소사진 클릭하면 3페이지로 명소이름 , 위도 ,경도 넘겨주기 - 수영
* 리뷰 레이아웃 (썸네일 카드형식 , 리뷰등록 버튼) 
* 리뷰등록 버튼 누르면 리뷰작성페이지 , 리뷰작성페이지 만들기 - 보람

##  :file_folder: 10/18일 월 점심시간까지 - 2차 release2
로그인 backend
로그인 front 해결
2page 마우스오버시 명소이름 뜨게 (일출일몰위에)
3page 명소마커찍기 
즐겨찾기 - 로그인기능 끝나고 
마이페이지 - 즐겨찾기 목록 조회 
명소 리뷰 썸네일 보이게 서버연결(db연결)
// 일출일몰시간뜰때 형태 바꾸기 (시간인거 알 수 있도록)
도메인 접속 시 지도 안뜨는 문제 

### :paperclip: 10월12일 
* OK_로그인 backend 
* OK_3page html
* OK_3page 마커찍기 - 수영
* OK_2page 명소이름 뜨게 

### :paperclip: 10월 13일
* OK_메인페이지랑 로그인연결 , jwt 연결 - 중환
* 로그인 frontend
* OK_리뷰페이지 서버연결 , s3 - 수영 
* OK_2페이지 명소리스트 부분 - 보람
* 네비게이션 바 include(홈 , 마이페이지 , 사용자정보 (로그인상태표시),리뷰작성) - 보람

### :paperclip: 10월 14-15
* 튜터님과 2차 미팅
* 질문정리
* -지도안보이는거 
* 불러올때 s3 에서 불러올필요 없음 db만 url 가지고 있으면 됨 - 해결
* OK_로그인 - 헤더에 사용자정보 넘겨주기 - 마이페이지 1014 -수영
* 마이페이지 기능 자기가쓴 리뷰목록 조회 , 하트기능 구현 및 목록 조회 , 1015 - 수영 
* OK_s3문제해결 1014 
* 네비게이션 바 1015 - 보람 
* OK_ 슬라이드 해결 1014
* OK_3페이지에 리뷰 3개 보이게 연결 1014 -수영
* 마이페이지 css (보람)

### :paperclip: 10월 16-18
* 파일정리 
* 깃허브 자동배포
* 토큰연결
* 네비게이션바