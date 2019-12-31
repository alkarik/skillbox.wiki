## post2tag - связи постов с тэгами
|  Имя | Тип  |Комментарий  | Ключ   |   |
|---|---|---|---|---|
| id|INT(11)||PK    |   |
| post_id|INT(11)||FK n->1 [post](https://github.com/alkarik/skillbox/wiki/table:-post)  |   |
| tag_id|INT(11)||FK n->1 [tag](https://github.com/alkarik/skillbox/wiki/table:-tag)   |   |