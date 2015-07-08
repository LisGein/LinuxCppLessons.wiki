Описание протокола для чата.
### registration
Регистрация с целью получить user_id. Нужна при каждом коннекте, пока не будем сохранять пользователей на сервере.
* type="register"
* name={Никнейм}

### registration response
Ответ сервера на попытку регистрации. Полученный user_id используем в большинстве сообщений. 
* type="reg_response"
* status={"OK" | "Failed"}
* user_id={новый user_id}

### message
Отправка сообщения от клиента серверу.
* type="msg"
* user_id={user_id}
* id={id клиента, полученное при регистрации}
* text={текст сообщения}
* date={дата отправки в формате  Qt::ISODate см.[QDateTime](http://doc.qt.io/qt-4.8/qdatetime.html#toString-2)}

### private message
### userpic
### server message
Доставка сообщения клиенту.