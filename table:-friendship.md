## friendship - дружба
|  Имя | Тип  |Комментарий  | Ключ   |   |
|---|---|---|---|---|
| id|INT(11)||PK    |   |
| status_id|INT(11)|статус дружбы [friendship_status](https://github.com/alkarik/skillbox/wiki/table:-friendship_status) |FK 1->n|   |
| src_person_id|INT(11)   |пользователь, которого заблокировали|FK n->1|   |
| dst_person_id |INT(11)|пользователь, получивший запрос |FK n->1|   |