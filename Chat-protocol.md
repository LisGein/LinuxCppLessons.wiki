Описание протокола для чата.
### registration
### message
Отправка сообщения от клиента серверу.
* type="msg"
* id={id клиента, полученное при регистрации}
* text={текст сообщения}
* date={дата отправки в формате  Qt::ISODate см.[QDateTime](http://doc.qt.io/qt-4.8/qdatetime.html#toString-2)}

### private message
### userpic
### server message
Доставка сообщения клиенту.