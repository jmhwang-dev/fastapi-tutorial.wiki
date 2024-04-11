Welcome to the fastapi-tutorial wiki!

# Command
`uvicorn api:app --port 8000 --reload`
- `file:instance`: FastAPI 인스턴스가 존재하는 파이썬 파일과 FastAPI 인스턴스를 가지고 있는 변수 지정
- `--port PORT`: 접속 포트 번호 지정
- `--reload`: 선택적 인수로, 파일이 변경될 떄마다 애플리케이션을 재시작


# Note
## `Path(..., kwargs)`
> e3e5692332b39cdcb669c15758b7ebc2e9ade2fd
- 경로 매개변수에 사용된 값을 검증하는데 사용.
```python
# ex) /todo/{todo_id} 검증
@todo_router.get('/todo/{todo_id}')
async def get_single_todo(todo_id: int = Path(..., title="The ID of the todo to retrieve.")) -> dict:
    for todo in todo_list:
        if todo.id == todo_id:
            return { "todo": todo }
    return {
        "message": "Todo with supplied ID doesn't exist.."
    }
```

## HTTP 메소드의 종류
- GET: 서버로부터 정보를 조회하기 위해 사용. 데이터를 가져오는 데 사용되며, 데이터를 서버로 전송할 때 URL의 일부로 데이터를 추가하여 전송.
- POST: 서버에 데이터를 전송하여 리소스를 생성하거나 업데이트하기 위해 사용. 데이터는 요청 본문에 포함되어 전송.
- PUT: 지정된 URI에 대한 리소스를 생성하거나 업데이트. POST와 유사하지만, 주로 리소스의 전체 교체에 사용.
- DELETE: 지정된 URI의 리소스를 삭제.
- PATCH: 리소스의 부분적인 업데이트를 수행. PUT이 리소스 전체를 교체하는 반면, PATCH는 일부만 수정할 때 사용.
- HEAD: GET 메소드와 유사하지만, 본문을 제외한 헤더 정보만 가져옴. 웹 서버의 상태나 리소스의 존재 여부를 확인할 때 유용.
- OPTIONS: 대상 리소스에 대해 통신 가능한 HTTP 메소드를 조회. 주로 CORS(Cross-Origin Resource Sharing)에서 사전 요청으로 사용.


### POST & UPDATE
- POST: 새로운 데이터 추가할 때 사용.
- UPDATE: 서버상에 있는 기존 데이터를 변경할 때 사용.

### 알아두면 좋은 점
- 안전한 메소드(Safe Methods): GET, HEAD 같은 메소드는 서버의 리소스를 변경하지 않는다는 것이 보장되어 있어 "안전하다"고 합니다.
- 멱등성(Idempotency): GET, PUT, DELETE, HEAD 같은 메소드는 여러 번 수행해도 같은 결과를 보장합니다. 예를 들어, 동일한 DELETE 요청을 여러 번 수행해도 첫 번째 요청 이후에는 변화가 없습니다.
- 캐시 가능성(Cacheable): HTTP 응답은 특정 조건 하에 캐시될 수 있습니다. GET 요청의 결과를 캐시하여 향후 동일 요청의 처리 속도를 향상시킬 수 있습니다.
HTTP 메소드는 웹 상의 데이터 교환과 API 상호작용의 기초를 이룹니다. 각 메소드의 특성을 이해하고 적절히 사용하는 것이 중요합니다.