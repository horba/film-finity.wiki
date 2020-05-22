1. Убедитесь что у нас установлен Sql Server Express 2019 и к ней можно подключиться.
2. В appsettings.Development.json в поле FilmFinityMSSQL меняем название сервера на тот что стоит у вас.
![screenshot](https://i.imgur.com/IbMst4d.jpg)
3. Открываем Package Menager Console, выбираем проект Entities и вводим "Update-Database".
![screenshot](https://i.imgur.com/R4aKdIZ.png)
4. Когда консоль выдаст Done, значит все хорошо, база данных создалась на сервере что вы указали и туда засидились тестовые данные. 