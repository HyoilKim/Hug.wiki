1. ## 기능

### 갤러리tab1
* 인스타 글과 그림 show
* 유튜브 영상 show
* 관련 영상
### tab2
* 나의 감정 객관화

## tab3
* 로그인하기(휴대전화 간편 로그인, api 문자인증)
* 마이페이지(나의 감정 일기, 좋아요 목록(글,그림))

## 보류
* 1:1 대화
* 푸쉬알람


## DB 스키마
*  Visual Content table
1. **accounts**
**  id - varchar(255)
**  passwd - varchar(255)
1. id 
2. contentType(img or video or voice)
3. category(healing video, cheer up video, relax img)
4. 제목
5. 설명
6. yotube video url = EFZT7qrWXOc&list=PLFRxKyTKpgV9VD-0E17CvNdKJvcnVkCXA&index=6
7. 이미지 bitMap

* 관련영상 묶어둔 json

