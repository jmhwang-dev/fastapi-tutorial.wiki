Welcome to the fastapi-tutorial wiki!

# command
`uvicorn api:app --port 8000 --reload`
- `file:instance`: FastAPI 인스턴스가 존재하는 파이썬 파일과 FastAPI 인스턴스를 가지고 있는 변수 지정
- `--port PORT`: 접속 포트 번호 지정
- `--reload`: 선택적 인수로, 파일이 변경될 떄마다 애플리케이션을 재시작


# Note
### `Path(..., kwargs)`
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