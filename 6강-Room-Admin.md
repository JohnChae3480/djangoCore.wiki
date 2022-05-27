[6.0]
admin search 를 내가 사용할 일이 있겠냐만은 city 로 검색했을때, 안나오면 username으로 검색한다는건데 여기서 중요한건 foreign key로 db 접근하는 것 처럼 처리해줄 수 있다. 아래 처럼 언더바 두개로 
search_fields = ("city","^host__username")