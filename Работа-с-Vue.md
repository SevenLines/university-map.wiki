Допустим нам надо привязать реакцию на клик по аудитории. Так как у нас все разбито на независимые компоненты будем работать в файле **client\src\components\Auditory.vue**

![Imgur](https://i.imgur.com/NptQRHV.png)

далее внутри класса Auditory надо определить сам метод

```javascript
@Component
export default class Auditory extends Vue {
        // ...

        // метода вызываемый по клику на аудиторию
        onAuditoryClick() {
            // так как мы в этом файлике ничего не заем о внешних компонентах
            // мы просто вызываем событие на шине событий
            // шина событий это просто отдельный экземпляр Vue который общий для всех файлов
            // короче если что-то отправить в него из одного файла, то оно автоматически может быть 
            // перехвачено в других файлах
            EventBus.$emit("auditoryClicked", {
                id: this.id, // это текстовый идентификатор аудитории
                auditory: this.auditory // а это уже непосредственно аудитория
            });
        }

        // ...
}
```

кстати сама аудитория, которая this.auditory расcчитывается по this.audId в свойстве 

```javascript
get auditory(): AuditoryItem | null {
    return this.auditories[this.audId];
}
```

а this.audId рассчитывается по свойству this.regexMatch который уже в свою очердь расчитывается по this.id

Вся прелесть Vue что достаточно определить как что по чему рассчитывается, а фреймвор уже запустит сам пересчет как какое-то из свойств изменится.

Теперь идем на основу интерфейса которая описана в **client\src\App.vue**

Там в методе create мы подключаем обработчик события к шине EventBus

```javascript
created() {
    this.fetchAuditories();
    this.fetchTeachers();
    this.updateAuditoryOccupationDate({date: new Date()});
    
    // отключаем все события на всякий пожарный
    EventBus.$off("auditoryClicked");
    // слушаем событие auditoryClicked, подключаем к нему обработчик onAuditoryClicked
    EventBus.$on("auditoryClicked", this.onAuditoryClicked)
}
```

ну и логично добавить собственно сам обработчик метода 

```javascript
// метода который будет вызываться по событию auditoryClicked
// так как тут используется TypeScript то надо указывать тип,
// чтобы не мучаться с типами можно просто указывать any
onAuditoryClicked(data: any) {
    // чтобы вывести в консоли содержимое data
    console.log(data)
    if (data.auditory) {
        // вывод алерта
        alert(`Hello auditory ${data.id} with database id=${data.auditory.id} and name=${data.auditory.title}`);
    }
}
```