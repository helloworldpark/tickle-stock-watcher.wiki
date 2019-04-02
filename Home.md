# 개요
주식 가격을 지켜보다가 적정 시점이 되면 푸시알림을 보낸다

# 주요 기능
 - [주식 가격 감시](https://github.com/helloworldpark/tickle-stock-watcher/wiki/%EC%A3%BC%EC%8B%9D-%EA%B0%80%EA%B2%A9-%EA%B0%90%EC%8B%9C)
     - 주식 가격 수집 크롤러
 - [시점 판단](https://github.com/helloworldpark/tickle-stock-watcher/wiki/%EC%8B%9C%EC%A0%90-%ED%8C%90%EB%8B%A8)
     - 가격
     - 기술 지표
 - [푸시 알림](https://github.com/helloworldpark/tickle-stock-watcher/wiki/%ED%91%B8%EC%8B%9C-%EC%95%8C%EB%A6%BC)
 - 유저별 커스터마이징
     - 유저별로 감시할 종목을 선정할 수 있다
     - 유저별로 감시할 종목의 시점 판단 기준을 직접 설정할 수 있다

# API
 - 감시할 주식 풀 수정
 - 푸시 알림을 보낼 타이밍
     - 가격: 얼마 이상 / 얼마 이하
     - 기술 지표: 지표가 얼마 이상 / 얼마 이하 / 그 외 복잡한 경우 등등
 - 푸시 알림을 받을 사람 수정 

# 개발 언어
Go 1.12