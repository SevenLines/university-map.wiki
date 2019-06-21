Рано или поздно вам надоест работать в visual studio code, и тогда лучше выбрать более универсальный инструмент для работы с python и javascript проектами. Наиболее популярное решение это pycharm (причем именно professional версия).

Идем и скачиваем ее [https://www.jetbrains.com/pycharm/download/#section=windows](https://www.jetbrains.com/pycharm/download/#section=windows)

![Imgur](https://i.imgur.com/ddlXimp.png)

устанавливаем и запускаем

![Imgur](https://i.imgur.com/CU9zQf7.png)

![Imgur](https://i.imgur.com/xxPrDsN.png)

![Imgur](https://i.imgur.com/JyTjcEa.png)

![Imgur](https://i.imgur.com/GPlZ7e1.png)

![Imgur](https://i.imgur.com/6HsHFfM.png)

![Imgur](https://i.imgur.com/iDmF3SG.png)

идем в настройки

![Imgur](https://i.imgur.com/Q6XbKK9.png)

заходим в настройки python для проекта. В правом верхнем углу там будут указан путь к питону. 

![Imgur](https://i.imgur.com/O659xcx.png)

Если там вдруг ничего не указано, кликаем на колесико справа и жмем Add

![Imgur](https://i.imgur.com/5y4dDeO.png)

далее выбираем conda environment

![Imgur](https://i.imgur.com/Si92O3N.png)

он создаст изолированную среду под ваш проект. Это немного более хитрый способ работы с питон проектами. Ждем пока все установится

![Imgur](https://i.imgur.com/k5i6FTh.png)

и тыкаем Ok.

Так как Pycharm создал изолированную среду, надо снова установить все пакеты. Для этого открываем терминал (консоль) прям из pycharm:

![Imgur](https://i.imgur.com/tRdSYHb.png)

```
conda install --file server\requirements.txt
```