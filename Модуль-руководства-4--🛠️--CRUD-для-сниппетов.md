# Часть 4: 📝 CRUD для сниппетов
# Шаг 4.1: Создание сниппета
## 💡 Что делаем: Добавляем формы и обработчики для сниппетов.

## 📝 Добавьте в app/forms.py:

python
```bash
class SnippetCreateForm(BaseModel):
    title: str
    code: str
    description: Optional[str] = None
```

## 🛠️ Создайте обработчик в app/handlers.py:

python
```bash
from app.forms import SnippetCreateForm
from app.database import Snippet
from app.auth import check_auth_token

@router.post('/snippets')
def create_snippet(
    snippet: SnippetCreateForm,
    auth_token: AuthToken = Depends(check_auth_token),
    db=Depends(connect_db)
):
    new_snippet = Snippet(
        user_id=auth_token.user_id,
        title=snippet.title,
        code=snippet.code,
        description=snippet.description
    )
    db.add(new_snippet)
    db.commit()
    
    return {'id': new_snippet.id, 'message': 'Сниппет создан'}
```

## 🎯 Результат: Возможность создания сниппетов добавлена.

# Шаг 4.2: Лайки и комментарии
## 💡 Что делаем: Добавляем систему лайков для сниппетов.

## 📝 Модель лайка в app/database.py:

python
```bash
class Like(Base):
    __tablename__ = 'likes'
    
    id = Column(Integer, primary_key=True)
    user_id = Column(Integer, ForeignKey('users.id'))
    snippet_id = Column(Integer, ForeignKey('snippets.id'))
    created_at = Column(String(256), default=lambda: datetime.utcnow().isoformat())
```

## 🛠️ Обработчик лайков в app/handlers.py:

python
```bash
@router.post('/snippets/{snippet_id}/like')
def like_snippet(
    snippet_id: int,
    auth_token: AuthToken = Depends(check_auth_token),
    db=Depends(connect_db)
):
    # Проверяем существование сниппета
    snippet = db.query(Snippet).filter(Snippet.id == snippet_id).first()
    if not snippet:
        raise HTTPException(status_code=404, detail='Сниппет не найден')
    
    # Добавляем или удаляем лайк
    existing_like = db.query(Like).filter(
        Like.snippet_id == snippet_id,
        Like.user_id == auth_token.user_id
    ).first()
    
    if existing_like:
        db.delete(existing_like)
        message = 'Лайк удален'
    else:
        new_like = Like(snippet_id=snippet_id, user_id=auth_token.user_id)
        db.add(new_like)
        message = 'Сниппет лайкнут'
    
    db.commit()
    return {'message': message}
```
## 🎯 Результат: Система лайков готова.