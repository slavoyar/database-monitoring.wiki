1. Виды загрузки данных из БД\
Следует обратить внимание, что EF Core не загружает сразу вложенные данные внутри объектов из базы данных.\
К примеру, данные о Workspace внутри User, или Users внутри Workspace.\
Для прогрузки здесь и сейчас требуется использовать Eager Loading.\
Пример - \
userWorkspaces = _authWebApplicationDbContext.Users.Include(x => x.Workspaces)\
Различные виды загрузок -\
https://learn.microsoft.com/en-us/ef/core/querying/related-data/\

2. При создании БД загружаются стандартные роли в БД и УЗ администратора admin@admin

3. Для избежания ошибок методов Identity , UserName пользователя должен быть равен Email пользователя

4. Workspace и User связаны Многие-ко-многим