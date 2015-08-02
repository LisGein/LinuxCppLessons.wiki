Описание протокола для чата.
### registration
Регистрация с целью получить user_id. Нужна при каждом коннекте, пока не будем сохранять пользователей на сервере.
* type = register
* name = {nickname}
* addressee = " - "

### registration response
Ответ сервера на попытку регистрации/отключения. 
* type = "msg"
* name = "info message"
* msg ="nickname connected/disconnect"
* addressee = " - "

### message
Отправка сообщения в общий чат.
* type="msg"
* name = {nickname}
* text={текст сообщения}
* addressee = " - "

### private message
Отправка приватного сообщения.
* type="private"
* name = {nickname}
* text={текст сообщения}
* addressee = {addressee nickname}

### online_users
Изменение списка онлайн пользователей происходит при отключении/подключении пользователя
* type= "online_users"
* name = "info message"
* "list" = {
           nickname
           , nickname
           ...
           }