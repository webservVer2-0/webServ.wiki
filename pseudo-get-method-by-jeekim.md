현낌님은 보시오.



`MethodGetReady(s_client_type*& client)`
`{`
  `if (캐시파일)`
  `{`
		`SetMimeType();`
		`SetStage(GET_FIN);`
    `kevent 등록`

    `return ;`
  `}`
  `else // 일반파일`
  `{`
    `if (auto_index == off && default file 없을때)`
    `{`
      `SetErrorCode(FORBID);`
      `SetStage(GET_FIN);`

      `return ;`
    `}`
    `아니면 파일 읽는다.`
    `MethodGetSetEntity(); // response entity를 위한 entity length 설정, entity 메모리 할당`
    `SetStage(GET_START);`
    `client->CreateWork();`
    `ChangeEvents(client fd, EVFILT_READ, EV_DISABLE, 0, 0, client);`
    `ChangeEvents(file fd, EVFILT_READ, EV_ADD, 0, 0, work);`

    `return ;`
  `}`
`}`

`ClientGet(struct kevent* event)`
`{`
	`client = event->udata;`
	`if (location auto_index == on)`
	`{`
		`MakeAutoindexPage();`
		`SetMimeType();`
		`SetStage(GET_FIN);`
		`ChangeEvents(client fd, read filter, disable, 0, client);`
		`ChangeEvents(client fd, write filter, enable, 0, client);`
		
		`return ;`
	`}`
	`if (converted uri에 "/delete"에 있으면)`
	`{`
    `MakeDeletePage();`
		`SetMimeType();`
		`SetStage(GET_FIN);`
    `kevent 등록`
    `return ;`
  `}`
  `if (converted uri에 "/delete"에 있으면)`
  `{`
    `SetErrorCode(MOV_PERMAN);`
    `SetStage(GET_FIN);`
    `kevent 등록`
    `return ;`
  `}`

  `MethodGetReady(client);`
`}`

`WorkGet(struct kevent* event)`
`{`
  `work = event->udata;`
  `client = work->GetClientPtr();`

  `read_ret = read();`
  `if (read() 다 안 읽었거나 read() error || 지금 read()에서 끝까지 읽었는지 안읽었는지 모르니까 반환값 있으면)`
  `{`
    `읽은것들 다 vector에 넣`
    `if (vector에 다 안들어갔으면)`
      `return ; // 다시 read();`
  `}`
  `read() == 0 인데 read() error이면 에러 처리`
  `정상적으로 vector에 다 들어왔으면`
  `read() 정상이니 SetErrorCode(OK);`
  `SetMimeType();`

  `vector에 있는거 다 response entity에 넣어줌`
  `if (response entity len > chunk size)`
  `{`
    `SetStage(GET_CHUNK);`
  `}`
  `else`
  `{`
    `ChangeEvents(file fd, read filter, delete, 0, 0, NULL);`
    `SetStage(GET_FIN);`
    `work->ChangeClientEvent(write filter, enable, 0, 0, client);`
  `}`
  `close();`

  `return ;`
`}`



***
read logic cf
# 

1. chunk를 위한 버퍼는 response의 entity 사용
2. read()하면 일단 버퍼에 넣
3. read() == -1일때 바로 sys_error 처리하지말고 다시 read()하게.
4. read() == 0 일때까지 반복문 돌면서 계속 read()
5. filesize()랑 vector size() 다르면 에러 처리
아니면 정상적으로 흘러가게



적어놓은거나 그 외 부분에서 궁금한 점 있을시 댓글로 남겨주세요~

저희 get 아무쪼록 잘 부탁드립니다 🙇🏻🙇🏻