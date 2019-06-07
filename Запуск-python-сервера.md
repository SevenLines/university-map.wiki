Попробуем теперь запустить с бэкендом, то есть с той часть которая на python, и общается с базой.

Сначала надо скопировать файлик settings_sample.yaml и переименовать его в settings.yaml

Затем открыть блокнотом settings.yaml или в чем там вы файлы текстовые пишите:

![Imgur](https://i.imgur.com/cqhRPYU.png)

Внутри settings.yaml будет две строчки. 
```
SQLALCHEMY_DATABASE_URI: mssql+pyodbc://sa:123@.\SQL2008/SPR_POLITEX?driver=SQL+Server+Native+Client+10.0
SECRET_KEY: F8Jh4vCzewG2uU7lMfHCZ4m1fv884oQ7
```
Первая это строка подключение к базе данных. Собственно ее надо адаптировать под свои настройки. Она имеет формат
```
mssql+pyodbc://{user}:{password}@{server_instance}/{database_name}?driver={driver_name}
```
список доступных driver_name можно подсмотреть так

![Imgur](https://i.imgur.com/Rn6C7nA.png)

Если вы конектетесь с локальным юзером то строка будет выглядеть так

```
mssql+pyodbc://.\SQL2008/SPR_POLITEX?driver=SQL+Server+Native+Client+10.0
```

если инстанс по умолчанию, то вот так

```
mssql+pyodbc://./SPR_POLITEX?driver=SQL+Server+Native+Client+10.0
```

Если вы находились в папке client, то вы можете подняться на уровень выше, если напишите

```
cd ..
```

![Imgur](https://i.imgur.com/lm5Xvxr.png)

переходим в папку server (кстати для ускорения чтобы не писать все слово server целиком, можно нажать TAB)

```
cd server
```

