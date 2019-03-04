# Создание SPA приложения

SPA приложение [расписания занятий МГТУ Станкин](https://viska97.github.io/stankin-schedule/) размещено на хостинге Github Pages. Приложение создано с помощью веб-фреймворка [Angular 7](https://angular.io). 
Программный код находится в [репозитории приложения на Github](https://github.com/Viska97/design2019).

## Замысел приложения

Веб приложение должно помочь студентам МГТУ Станкин быстро получить список занятий на текущий день. 
Список занятий будет отображен в виде таблицы. Список занятий меняется в зависимости от выбранной группы, подгруппы и даты. Данные о занятиях и группах приложение должно динамически загружать через REST API.

## Создание SPA приложения

* Для создания Http запросов был использован стандартный HTTP клиент Angular `HttpClientModule`. HTTP запросы были вынесены в отдельный сервис `app.service.ts`. Пример запроса: `this.http.get<IStudyResponse>(requestUrl)`
* В коде компонента `schedule-daily.component` после выполнения запроса происходит подписка на результат запроса и обновление списка занятий (observer pattern): `this.appService.getSchedule(this.classId,this.subclassId,formattedDate).subscribe(data => this.studies = data.results)`
* Для отображения списка занятий используется компонент `mat-table` из библиотеки `@angular/material`

## Описание SPA приложения

* Приложение отображает расписание на выбранный день
* При загрузке приложения автоматически загружается список групп
* Имеется возможность выбрать группу, подгруппу и дату из выпадающих списков и виджета выбора даты
* При выборе любого из параметров, приложение загружает и отображает список занятий, соотвествующий выбранным параметрам
* Выбранная группа и подгруппа сохраняются в локальном хранилище

Внешний вид [приложения](https://viska97.github.io/stankin-schedule/):

![none](https://raw.githubusercontent.com/Viska97/design2019/master/files/spa-screenshot.png)

# Диаграмма последовательности веб приложения расписания занятий

[UML Sequence](https://github.com/Viska97/design2019/blob/master/files/uml-sequence.txt)<br>
![none](http://www.plantuml.com/plantuml/proxy?idx=0&src=https://raw.githubusercontent.com/Viska97/design2019/master/files/uml-sequence.txt)<br>