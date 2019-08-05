## Memo
> - TDD 방식으로 개발 계획
> - 모든 테스트 케이스를 만들고 개발하려 했으나, 테스트 코드 생각과 작성에 익숙하지 않아 진행이 많이 더뎌지고 있어서 Member부분의 테스트 코드만 작성한 후 개발 시작하였습니다.
> - Product 개발 도중, 비교적 간단하게 설계했던 Option 부분의 설계가 잘못되었다는 것을 깨닫고 ERD의 대대적인 수정을 하였습니다. 이 때 아주 많은 시간이 소요되었습니다.
> - ERD를 크게 바꾸면서, 물론 처음 설계를 잘못한 점도 있겠지만, '어차피 추후에 큰 문제가 발견될 것이라면 차라리 개발을 진행하면서 데이터베이스를 설계하는 것이 낫지 않을까' 라는 생각이 들었습니다.
> - 생각한 모든 API를 만든 후, 각각의 테스트 케이스를 작성하였습니다. 
> - 확실히 Member 부분의 테스트케이스는 이미 만들어져 있었기 때문에 개발할 때의 속도는 더 빨랐습니다. 하지만 맨 처음 Member의 테스트 케이스 제작 시간 + 개발 시간으로 따져보면 총 시간은 오히려 다른 부분의 API를 만들 때보다 더 오래 걸렸습니다.
> - 만약 테스트 케이스를 생각하는 속도가 더욱 빨라진다면, TDD방식으로 개발하는 것이 확실히 더 좋을 것 같다는 생각이 들었습니다.
<br/><br/>

## Member  

API 목록		| url		| 예상일정		| 예상소요시간	| 개발일정		| 개발시간		| 작업결과서
 ---- | ---- | ---- | ---- | ---- | ---- | ---- 
아이디 존재 여부 | /api/member/checkid | 7/15 | 1h | 7/15, 7/16 | 2h |[링크](https://github.com/rkskekabc/bitfirstproject/blob/master/api%EB%AC%B8%EC%84%9C/Member/%EC%9E%91%EC%97%85%EA%B2%B0%EA%B3%BC-%EC%95%84%EC%9D%B4%EB%94%94%20%EC%A1%B4%EC%9E%AC%EC%97%AC%EB%B6%80.md)
이메일 존재 여부 | /api/member/checkemail | 7/15 | 1h | 7/15, 7/16 | 2h |[링크](https://github.com/rkskekabc/bitfirstproject/blob/master/api%EB%AC%B8%EC%84%9C/Member/%EC%9E%91%EC%97%85%EA%B2%B0%EA%B3%BC-%EC%9D%B4%EB%A9%94%EC%9D%BC%20%EC%A1%B4%EC%9E%AC%EC%97%AC%EB%B6%80.md)
회원가입 처리 | /api/member | 7/15 | 1h | 7/15 | 1h |[링크](https://github.com/rkskekabc/bitfirstproject/blob/master/api%EB%AC%B8%EC%84%9C/Member/%EC%9E%91%EC%97%85%EA%B2%B0%EA%B3%BC-%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85%EC%B2%98%EB%A6%AC.md)
회원정보 수정 | /api/member/{no} | 7/15 | 1h | 7/15 | 1h |[링크](https://github.com/rkskekabc/bitfirstproject/blob/master/api%EB%AC%B8%EC%84%9C/Member/%EC%9E%91%EC%97%85%EA%B2%B0%EA%B3%BC-%ED%9A%8C%EC%9B%90%EC%A0%95%EB%B3%B4%EC%88%98%EC%A0%95.md)
로그인 처리 요청 | /api/member/login | 7/15 | 1h | 7/15 | 1h |[링크](https://github.com/rkskekabc/bitfirstproject/blob/master/api%EB%AC%B8%EC%84%9C/Member/%EC%9E%91%EC%97%85%EA%B2%B0%EA%B3%BC-%EB%A1%9C%EA%B7%B8%EC%9D%B8%EC%9A%94%EC%B2%AD.md)
로그아웃 요청 | /api/member/logout | 7/15 | 1h | 7/15 | 1h |[링크](https://github.com/rkskekabc/bitfirstproject/blob/master/api%EB%AC%B8%EC%84%9C/Member/%EC%9E%91%EC%97%85%EA%B2%B0%EA%B3%BC-%EB%A1%9C%EA%B7%B8%EC%95%84%EC%9B%83%EC%9A%94%EC%B2%AD.md)
  
## Option  
  
API 목록		| url		| 예상일정		| 예상소요시간	| 개발일정		| 개발시간		| 작업결과서
 ---- | ---- | ---- | ---- | ---- | ---- | ---- 
상위옵션 가져오기 | /api/option/parent | 7/17 | 30m | 7/20 | 30m |[링크](https://github.com/rkskekabc/bitfirstproject/blob/master/api%EB%AC%B8%EC%84%9C/ProductOption/%EC%9E%91%EC%97%85%EA%B2%B0%EA%B3%BC-%EC%83%81%EC%9C%84%EC%98%B5%EC%85%98%EA%B0%80%EC%A0%B8%EC%98%A4%EA%B8%B0.md)
상위옵션 입력 | /api/option/parent | 7/17 | 30m | 7/17, 7/20 | 30m |[링크](https://github.com/rkskekabc/bitfirstproject/blob/master/api%EB%AC%B8%EC%84%9C/ProductOption/%EC%9E%91%EC%97%85%EA%B2%B0%EA%B3%BC-%EC%83%81%EC%9C%84%EC%98%B5%EC%85%98%EC%9E%85%EB%A0%A5.md)
상위옵션 변경 | /api/option/parent/{no} | 7/17 | 30m | 7/17, 7/20 | 30m |[링크](https://github.com/rkskekabc/bitfirstproject/blob/master/api%EB%AC%B8%EC%84%9C/ProductOption/%EC%9E%91%EC%97%85%EA%B2%B0%EA%B3%BC-%EC%83%81%EC%9C%84%EC%98%B5%EC%85%98%EB%B3%80%EA%B2%BD.md)
상위옵션 삭제 | /api/option/parent/{no} | 7/17 | 30m | 7/17, 7/20 | 30m |[링크](https://github.com/rkskekabc/bitfirstproject/blob/master/api%EB%AC%B8%EC%84%9C/ProductOption/%EC%9E%91%EC%97%85%EA%B2%B0%EA%B3%BC-%EC%83%81%EC%9C%84%EC%98%B5%EC%85%98%EC%82%AD%EC%A0%9C.md)
하위옵션 가져오기 | /api/option/child | 7/17 | 30m | 7/17, 7/20 | 30m |[링크](https://github.com/rkskekabc/bitfirstproject/blob/master/api%EB%AC%B8%EC%84%9C/ProductOption/%EC%9E%91%EC%97%85%EA%B2%B0%EA%B3%BC-%ED%95%98%EC%9C%84%EC%98%B5%EC%85%98%20%EA%B0%80%EC%A0%B8%EC%98%A4%EA%B8%B0.md)
상위옵션에 달린<br/> 하위옵션 가져오기 | /api/option/child/<br/>parent/{optionParentNo} | 7/17 | 30m | 7/17, 7/20 | 30m |[링크](https://github.com/rkskekabc/bitfirstproject/blob/master/api%EB%AC%B8%EC%84%9C/ProductOption/%EC%9E%91%EC%97%85%EA%B2%B0%EA%B3%BC-%EC%83%81%EC%9C%84%EC%98%B5%EC%85%98%EC%97%90%20%EB%8B%AC%EB%A6%B0%20%ED%95%98%EC%9C%84%EC%98%B5%EC%85%98%20%EA%B0%80%EC%A0%B8%EC%98%A4%EA%B8%B0.md)
하위옵션 입력 | /api/option/child | 7/17 | 30m | 7/17, 7/20 | 30m |[링크](https://github.com/rkskekabc/bitfirstproject/blob/master/api%EB%AC%B8%EC%84%9C/ProductOption/%EC%9E%91%EC%97%85%EA%B2%B0%EA%B3%BC-%ED%95%98%EC%9C%84%EC%98%B5%EC%85%98%EC%9E%85%EB%A0%A5.md)
하위옵션 변경 | /api/option/child/{no} | 7/17 | 30m | 7/17, 7/20 | 30m |[링크](https://github.com/rkskekabc/bitfirstproject/blob/master/api%EB%AC%B8%EC%84%9C/ProductOption/%EC%9E%91%EC%97%85%EA%B2%B0%EA%B3%BC-%ED%95%98%EC%9C%84%EC%98%B5%EC%85%98%EB%B3%80%EA%B2%BD.md)
하위옵션 삭제 | /api/option/child/{no} | 7/17 | 30m | 7/17, 7/20 | 30m |[링크](https://github.com/rkskekabc/bitfirstproject/blob/master/api%EB%AC%B8%EC%84%9C/ProductOption/%EC%9E%91%EC%97%85%EA%B2%B0%EA%B3%BC-%ED%95%98%EC%9C%84%EC%98%B5%EC%85%98%EC%82%AD%EC%A0%9C.md)
  
## Category  
  
API 목록		| url		| 예상일정		| 예상소요시간	| 개발일정		| 개발시간		| 작업결과서
 ---- | ---- | ---- | ---- | ---- | ---- | ---- 
카테고리목록 | /api/category | 7/16 | 30m | 7/16, 7/20 | 1h |[링크](https://github.com/rkskekabc/bitfirstproject/blob/master/api%EB%AC%B8%EC%84%9C/Category/%EC%9E%91%EC%97%85%EA%B2%B0%EA%B3%BC-%EC%B9%B4%ED%85%8C%EA%B3%A0%EB%A6%AC%EB%AA%A9%EB%A1%9D.md)
특정 카테고리 선택 | /api/category/{no} | 7/16 | 30m | 7/16, 7/20 | 1h |[링크](https://github.com/rkskekabc/bitfirstproject/blob/master/api%EB%AC%B8%EC%84%9C/Category/%EC%9E%91%EC%97%85%EA%B2%B0%EA%B3%BC-%ED%8A%B9%EC%A0%95%20%EC%B9%B4%ED%85%8C%EA%B3%A0%EB%A6%AC%20%EC%84%A0%ED%83%9D.md)
카테고리등록 | /api/category | 7/16 | 30m | 7/16, 7/20 | 1h |[링크](https://github.com/rkskekabc/bitfirstproject/blob/master/api%EB%AC%B8%EC%84%9C/Category/%EC%9E%91%EC%97%85%EA%B2%B0%EA%B3%BC-%EC%B9%B4%ED%85%8C%EA%B3%A0%EB%A6%AC%EB%93%B1%EB%A1%9D.md)
카테고리수정 | /api/category/{no} | 7/16 | 30m | 7/16, 7/20 | 1h |[링크](https://github.com/rkskekabc/bitfirstproject/blob/master/api%EB%AC%B8%EC%84%9C/Category/%EC%9E%91%EC%97%85%EA%B2%B0%EA%B3%BC-%EC%B9%B4%ED%85%8C%EA%B3%A0%EB%A6%AC%EC%88%98%EC%A0%95.md)
카테고리삭제 | /api/category/{no} | 7/16 | 30m | 7/16, 7/20 | 1h |[링크](https://github.com/rkskekabc/bitfirstproject/blob/master/api%EB%AC%B8%EC%84%9C/Category/%EC%9E%91%EC%97%85%EA%B2%B0%EA%B3%BC-%EC%B9%B4%ED%85%8C%EA%B3%A0%EB%A6%AC%EC%82%AD%EC%A0%9C.md)
  
## Product  

API 목록		| url		| 예상일정		| 예상소요시간	| 개발일정		| 개발시간		| 작업결과서
 ---- | ---- | ---- | ---- | ---- | ---- | ---- 
상품목록 | /api/product | 7/17 | 30m | 7/17, 7/20 | 30m |[링크](https://github.com/rkskekabc/bitfirstproject/blob/master/api%EB%AC%B8%EC%84%9C/Product/%EC%9E%91%EC%97%85%EA%B2%B0%EA%B3%BC-%EC%83%81%ED%92%88%EB%AA%A9%EB%A1%9D.md)
상품상세보기 | /api/product/{no} | 7/17 | 30m | 7/17, 7/20 | 30m |[링크](https://github.com/rkskekabc/bitfirstproject/blob/master/api%EB%AC%B8%EC%84%9C/Product/%EC%9E%91%EC%97%85%EA%B2%B0%EA%B3%BC-%EC%83%81%ED%92%88%EC%83%81%EC%84%B8%EB%B3%B4%EA%B8%B0.md)
상품등록 | /api/product | 7/17 | 30m | 7/17, 7/20 | 30m |[링크](https://github.com/rkskekabc/bitfirstproject/blob/master/api%EB%AC%B8%EC%84%9C/Product/%EC%9E%91%EC%97%85%EA%B2%B0%EA%B3%BC-%EC%83%81%ED%92%88%EB%93%B1%EB%A1%9D.md)
상품수정 | /api/product/{no} | 7/17 | 30m | 7/17, 7/20 | 30m |[링크](https://github.com/rkskekabc/bitfirstproject/blob/master/api%EB%AC%B8%EC%84%9C/Product/%EC%9E%91%EC%97%85%EA%B2%B0%EA%B3%BC-%EC%83%81%ED%92%88%EC%88%98%EC%A0%95.md)
상품삭제 | /api/product/{no} | 7/17 | 30m | 7/17, 7/20 | 30m |[링크](https://github.com/rkskekabc/bitfirstproject/blob/master/api%EB%AC%B8%EC%84%9C/Product/%EC%9E%91%EC%97%85%EA%B2%B0%EA%B3%BC-%EC%83%81%ED%92%88%EC%82%AD%EC%A0%9C.md)
  
## OptionDetail  

API 목록		| url		| 예상일정		| 예상소요시간	| 개발일정		| 개발시간		| 작업결과서
 ---- | ---- | ---- | ---- | ---- | ---- | ---- 
상세옵션목록 | /api/optiondetail | 7/29 | 30m | 7/29, 7/30 | 30m |[링크](https://github.com/rkskekabc/bitfirstproject/blob/master/api%EB%AC%B8%EC%84%9C/OptionDetail/%EC%9E%91%EC%97%85%EA%B2%B0%EA%B3%BC-%EC%83%81%EC%84%B8%EC%98%B5%EC%85%98%EB%AA%A9%EB%A1%9D.md)
상세옵션선택 | /api/optiondetail/{no} | 7/29 | 30m | 7/29, 7/30 | 30m |[링크](https://github.com/rkskekabc/bitfirstproject/blob/master/api%EB%AC%B8%EC%84%9C/OptionDetail/%EC%9E%91%EC%97%85%EA%B2%B0%EA%B3%BC-%EC%83%81%EC%84%B8%EC%98%B5%EC%85%98%EC%84%A0%ED%83%9D.md)
상세옵션입력 | /api/optiondetail | 7/29 | 30m | 7/29, 7/30 | 30m |[링크](https://github.com/rkskekabc/bitfirstproject/blob/master/api%EB%AC%B8%EC%84%9C/OptionDetail/%EC%9E%91%EC%97%85%EA%B2%B0%EA%B3%BC-%EC%83%81%EC%84%B8%EC%98%B5%EC%85%98%EC%9E%85%EB%A0%A5.md)
상세옵션수정 | /api/optiondetail/{no} | 7/29 | 30m | 7/29, 7/30 | 30m |[링크](https://github.com/rkskekabc/bitfirstproject/blob/master/api%EB%AC%B8%EC%84%9C/OptionDetail/%EC%9E%91%EC%97%85%EA%B2%B0%EA%B3%BC-%EC%83%81%EC%84%B8%EC%98%B5%EC%85%98%EC%88%98%EC%A0%95.md)
상세옵션삭제 | /api/optiondetail/{no} | 7/29 | 30m | 7/29, 7/30 | 30m |[링크](https://github.com/rkskekabc/bitfirstproject/blob/master/api%EB%AC%B8%EC%84%9C/OptionDetail/%EC%9E%91%EC%97%85%EA%B2%B0%EA%B3%BC-%EC%83%81%EC%84%B8%EC%98%B5%EC%85%98%EC%82%AD%EC%A0%9C.md)
  
## Cart  

API 목록		| url		| 예상일정		| 예상소요시간	| 개발일정		| 개발시간		| 작업결과서
 ---- | ---- | ---- | ---- | ---- | ---- | ---- 
장바구니목록 | /api/cart/{memberNo} | 7/20 ~ 7/23 | 1h | 7/20, 7/23, 7/31 | 2h |[링크](https://github.com/rkskekabc/bitfirstproject/blob/master/api%EB%AC%B8%EC%84%9C/Cart/%EC%9E%91%EC%97%85%EA%B2%B0%EA%B3%BC-%EC%9E%A5%EB%B0%94%EA%B5%AC%EB%8B%88%EB%AA%A9%EB%A1%9D.md)
장바구니등록 | /api/cart | 7/20 ~ 7/23 | 1h | 7/20, 7/23, 7/31 | 2h |[링크](https://github.com/rkskekabc/bitfirstproject/blob/master/api%EB%AC%B8%EC%84%9C/Cart/%EC%9E%91%EC%97%85%EA%B2%B0%EA%B3%BC-%EC%9E%A5%EB%B0%94%EA%B5%AC%EB%8B%88%EB%93%B1%EB%A1%9D.md)
장바구니수정 | /api/cart | 7/20 ~ 7/23 | 1h | 7/20, 7/23, 7/31 | 2h |[링크](https://github.com/rkskekabc/bitfirstproject/blob/master/api%EB%AC%B8%EC%84%9C/Cart/%EC%9E%91%EC%97%85%EA%B2%B0%EA%B3%BC-%EC%9E%A5%EB%B0%94%EA%B5%AC%EB%8B%88%EC%88%98%EC%A0%95.md)
장바구니에서 제거 | /api/cart | 7/20 ~ 7/23 | 1h | 7/20, 7/23, 7/31 | 2h |[링크](https://github.com/rkskekabc/bitfirstproject/blob/master/api%EB%AC%B8%EC%84%9C/Cart/%EC%9E%91%EC%97%85%EA%B2%B0%EA%B3%BC-%EC%9E%A5%EB%B0%94%EA%B5%AC%EB%8B%88%EC%97%90%EC%84%9C%20%EC%A0%9C%EA%B1%B0.md)
장바구니 비우기 | /api/cart/{memberNo} | 7/20 ~ 7/23 | 1h | 7/20, 7/23, 7/31 | 2h |[링크](https://github.com/rkskekabc/bitfirstproject/blob/master/api%EB%AC%B8%EC%84%9C/Cart/%EC%9E%91%EC%97%85%EA%B2%B0%EA%B3%BC-%EC%9E%A5%EB%B0%94%EA%B5%AC%EB%8B%88%EB%B9%84%EC%9A%B0%EA%B8%B0.md)
  
## Order  
  
API 목록		| url		| 예상일정		| 예상소요시간	| 개발일정		| 개발시간		| 작업결과서
 ---- | ---- | ---- | ---- | ---- | ---- | ---- 
주문내역 목록 | /api/order | 7/23 ~ 7/25 | 1h | 7/23 ~ 7/31 | 2h |[링크](https://github.com/rkskekabc/bitfirstproject/blob/master/api%EB%AC%B8%EC%84%9C/Order/%EC%9E%91%EC%97%85%EA%B2%B0%EA%B3%BC-%EC%A3%BC%EB%AC%B8%EB%82%B4%EC%97%AD%EB%AA%A9%EB%A1%9D.md)
주문내역 | /api/order/{no} | 7/23 ~ 7/25 | 1h | 7/23 ~ 7/31 | 2h |[링크](https://github.com/rkskekabc/bitfirstproject/blob/master/api%EB%AC%B8%EC%84%9C/Order/%EC%9E%91%EC%97%85%EA%B2%B0%EA%B3%BC-%EC%A3%BC%EB%AC%B8%EB%82%B4%EC%97%AD.md)
주문(장바구니) | /api/order/cart/{memberNo} | 7/23 ~ 7/25 | 1h | 7/23 ~ 7/31 | 2h |[링크](https://github.com/rkskekabc/bitfirstproject/blob/master/api%EB%AC%B8%EC%84%9C/Order/%EC%9E%91%EC%97%85%EA%B2%B0%EA%B3%BC-%EC%A3%BC%EB%AC%B8(%EC%9E%A5%EB%B0%94%EA%B5%AC%EB%8B%88).md)
주문(상품) | /api/order/productorder | 7/23 ~ 7/25 | 1h | 7/23 ~ 7/31 | 2h |[링크](https://github.com/rkskekabc/bitfirstproject/blob/master/api%EB%AC%B8%EC%84%9C/Order/%EC%9E%91%EC%97%85%EA%B2%B0%EA%B3%BC-%EC%A3%BC%EB%AC%B8(%EC%83%81%ED%92%88).md)
