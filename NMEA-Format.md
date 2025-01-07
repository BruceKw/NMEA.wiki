# NMEA 란?
해양 전자 장비 간의 데이터 통신을 위한 표준 프로토콜
* 주로 자이로컴퍼스, GPS, 나침반, 관성항법장치에 사용
*  ASCII크로 직렬 방식의 통신 사용
## 문장 구조
* **시작 문자**: $
* **talker ID**: 장비의 종류(두글자)
* **문장 ID**: 데이터 종류(세글자)
* **데이터 필드**: 특정 정보를 쉼표(,)로 구별
* **체크썸**: *로 시작하는 체크섬 값, 데이터 무결성 검증
* **< CR >< LF >**: 개행문자, 특정 툴을 이용해서 보는게 아니라면 보이지 않음

* [예시]
![image](https://github.com/user-attachments/assets/7a4ddc5a-26e0-432d-810e-c7ae6cf0b00d)

***


## GNRMC
- $GNRMC
## GNGGA
- Golbal Positioning System Fix Data
- 주로 시간(그리니치 표준시, hhmmss.ms), 위도, 경도, 고도 확인
- $GNGGA,시간,위도,경도,위치 정확도,위성 수,고도 정확도,고도, 고도 오차,DGPS 보정 정보,체크섬
## GNGSA
- $GNGSA
## GPGSV
- $GPGSV
## GLGSV
- $GLGSV
## GAGSV
- $GAGSV
## GBGSV
- $GBGSV
## GNGLL
- $GNGLL