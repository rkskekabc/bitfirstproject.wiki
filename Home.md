## Member  

API 목록		| url		| 예상일정		| 예상소요시간	| 개발일정		| 개발시간		| 작업결과서
 ---- | ---- | ---- | ---- | ---- | ---- | ---- 
아이디 존재 여부 | /api/member/checkid |  |  |  |  | 
이메일 존재 여부 | /api/member/checkemail |  |  |  |  |  
회원가입 처리 | /api/member |  |  |  |  |  
회원정보 수정 | /api/member/{no} |  |  |  |  |  
로그인 처리 요청 | /api/member/login |  |  |  |  |  
로그아웃 요청 | /api/member/logout |  |  |  |  |  
  
## Option  
  
API 목록		| url		| 예상일정		| 예상소요시간	| 개발일정		| 개발시간		| 작업결과서
 ---- | ---- | ---- | ---- | ---- | ---- | ---- 
상위옵션 가져오기 | /api/option/parent |  |  |  |  |  
상위옵션 입력 | /api/option/parent |  |  |  |  |  
상위옵션 변경 | /api/option/parent/{no} |  |  |  |  |  
상위옵션 삭제 | /api/option/parent/{no} |  |  |  |  |  
하위옵션 가져오기 | /api/option/child |  |  |  |  |  
상위옵션에 달린 하위옵션 가져오기 | /api/option/child/parent/{optionParentNo} |  |  |  |  |  
하위옵션 입력 | /api/option/child |  |  |  |  |  
하위옵션 변경 | /api/option/child/{no} |  |  |  |  |  
하위옵션 삭제 | /api/option/child/{no} |  |  |  |  |  
  
## Category  
  
API 목록		| url		| 예상일정		| 예상소요시간	| 개발일정		| 개발시간		| 작업결과서
 ---- | ---- | ---- | ---- | ---- | ---- | ---- 
카테고리목록 | /api/category |  |  |  |  |  
특정 카테고리 선택 | /api/category/{no} |  |  |  |  |  
카테고리등록 | /api/category |  |  |  |  |  
카테고리수정 | /api/category/{no} |  |  |  |  |  
카테고리삭제 | /api/category/{no} |  |  |  |  |  
  
## Product  

API 목록		| url		| 예상일정		| 예상소요시간	| 개발일정		| 개발시간		| 작업결과서
 ---- | ---- | ---- | ---- | ---- | ---- | ---- 
상품목록 | /api/product |  |  |  |  |  
상품상세보기 | /api/product/{no} |  |  |  |  |  
상품등록 | /api/product |  |  |  |  |  
상품수정 | /api/product/{no} |  |  |  |  |   
상품삭제 | /api/product/{no} |  |  |  |  |   
  
## OptionDetail  

API 목록		| url		| 예상일정		| 예상소요시간	| 개발일정		| 개발시간		| 작업결과서
 ---- | ---- | ---- | ---- | ---- | ---- | ---- 
상세옵션목록 | /api/optiondetail |  |  |  |  |  
상세옵션선택 | /api/optiondetail/{no} |  |  |  |  |  
상세옵션입력 | /api/optiondetail |  |  |  |  |  
상세옵션수정 | /api/optiondetail/{no} |  |  |  |  |  
상세옵션삭제 | /api/optiondetail/{no} |  |  |  |  |  
  
## Cart  

API 목록		| url		| 예상일정		| 예상소요시간	| 개발일정		| 개발시간		| 작업결과서
 ---- | ---- | ---- | ---- | ---- | ---- | ---- 
장바구니목록 | /api/cart/{memberNo} |  |  |  |  |  
장바구니등록 | /api/cart |  |  |  |  |  
장바구니수정 | /api/cart |  |  |  |  |  
장바구니에서 제거 | /api/cart |  |  |  |  |  
장바구니 비우기 | /api/cart/{memberNo} |  |  |  |  |  
  
## Order  
  
API 목록		| url		| 예상일정		| 예상소요시간	| 개발일정		| 개발시간		| 작업결과서
 ---- | ---- | ---- | ---- | ---- | ---- | ---- 
주문내역 목록 | /api/order |  |  |  |  |  
주문내역 | /api/order/{no} |  |  |  |  |  
주문(장바구니) | /api/order/cart/{memberNo} |  |  |  |  |  
주문(상품) | /api/order/productorder |  |  |  |  |  
