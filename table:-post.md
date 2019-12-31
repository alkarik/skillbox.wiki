## post - посты
|  Имя | Тип  |Комментарий  | Ключ   |   |
|---|---|---|---|---|
| id|INT(11)||PK    |   |
| time|TIMESTAMP|дата и время отправки||   |
| author_id|INT(11)||FK n->1 [person](https://github.com/alkarik/skillbox/wiki/table:-person)|   |
| title |VARCHAR(255)|заголовок||   |
| post_text |VARCHAR(4096)| HTML-текст поста||   |
| is_blocked |BIT(1)|отметка о том, что пост заблокирован||   |