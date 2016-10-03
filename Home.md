Welcome to the helloMVC wiki!


Model, View, Controller

모델과 뷰 컨트롤러에 이동에 대해 이해하였음.
첫 페이지에서 아이디를 등록후 -> 아이디가 이미 존재하면 error페이지로 이동, 없는 아이디면 아이디가 등록됨.
아이디 등록 후 로그인 페이지로 이동 -> 비밀번호와 아이디가 일치하면 로그인 성공
                                  -> 아이디가 없거나 비밀번호와 일치 안하면 error페이지로이동.

등록 페이지에서 등록을 할떄 doRegister 컨트롤러와 Customer, CustomerService에 addCustomer 메소드를 이용.

로그인 페이지에서 아이디와 비밀번호 일치 확인 CustomerService에서 loginUser 메소드 이용.

