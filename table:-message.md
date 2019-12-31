## message - личные сообщения
|  Имя | Тип  |Комментарий  | Ключ   |   |
|---|---|---|---|---|
| id|INT(11)||PK    |   |
| time|TIMESTAMP|дата и время отправки||   |
| author_id|INT(11)||FK n->1 [person](https://github.com/alkarik/skillbox/wiki/table:-person)|   |
| recipient_id|INT(11)||FK n->1 [person](https://github.com/alkarik/skillbox/wiki/table:-person)|   |
| message_text|VARCHAR(2048)|||   |
| read_status |ENUM|статус прочтения:<br>SENT (не прочитано)<br>READ (прочитано)|
|   |