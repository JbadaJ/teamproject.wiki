
주제:여행일기장

함수설명:

int SelectMenu(); //메뉴를 선택하는 함수
int GetPoint(data *d, int po); //글 한개 작성 시 포인트를 지급
int ManagePoint(); //포인트를 관라히는 함수
int DeletePost(data *d); //글을 삭제하는 함수
int CreatPost(data *d); //글을 추가하는 함수
void listPost(data* d[],int count); //등록된 글 목록 출력
void listDetail(data d[]); //세부사항 출력
int readPost(data d[]); //하나의 글 출력 함수
int UpdatePost(data* d); //정보 수정하는 함수
void Viewpoint(data *d);//포인트를 확인하는 함수