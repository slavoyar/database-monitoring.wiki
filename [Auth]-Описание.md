Термины :\
Workspace = Рабочее пространство\
Users = Пользователи\
Admins = Администраторы

Для управления пользователями используется Identity Server

Дополнительная информация по моделям и методам описана в Swagger

***

Микросервис позволяет осуществить

* ### [Получение токетов][token]
  * JWT токет для авторизации
  * Токет для обновления

* ### [Управление списками пользователей][users]
  * Создание
  * Редактирование
  * Удаление
  * Получение всего списка или отдельного объекта (email)

* ### [Управление списками администраторов][admins]
  * Создание
  * Редактирование
  * Удаление
  * Получение всего списка или отдельного объекта (email)
  * Добавление роли пользователю  
  * Добавление в рабочее пространство
  * Удаление из рабочего пространства

* ### [Управление списками рабочих пространств][workspace]
  * Создание
  * Редактирование
  * Удаление
  * Получение всего списка

[token]: https://github.com/slavoyar/database-monitoring/wiki/%5BAuth%5D%5BControllers%5D-%D0%A2%D0%BE%D0%BA%D0%B5%D1%82%D1%8B
[users]: https://github.com/slavoyar/database-monitoring/wiki/%5BAuth%5D%5BControllers%5D-%D0%9F%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D1%82%D0%B5%D0%BB%D0%B8
[admins]: https://github.com/slavoyar/database-monitoring/wiki/%5BAuth%5D%5BControllers%5D-%D0%90%D0%B4%D0%BC%D0%B8%D0%BD%D0%B8%D1%81%D1%82%D1%80%D0%B0%D1%82%D0%BE%D1%80%D1%8B
[workspace]: https://github.com/slavoyar/database-monitoring/wiki/%5BAuth%5D%5BControllers%5D-%D0%A0%D0%B0%D0%B1%D0%BE%D1%87%D0%B5%D0%B5-%D0%9F%D1%80%D0%BE%D1%81%D1%82%D1%80%D0%B0%D0%BD%D1%81%D1%82%D0%B2%D0%BE