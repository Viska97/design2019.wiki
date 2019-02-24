# Оформление личной страницы

Личная страница создана с помощью веб-фреймворка [Angular 7](https://angular.io). 
Программный код находится в [репозитории страницы на Github](https://github.com/Viska97/design2019).

## Создание проекта 

`ng new design2019`

## Добавление компонентов Material Design

`npm install --save @angular/material @angular/cdk @angular/animations`

## Импорт компонентов Material Design

* `import {MatButtonModule, MatCheckboxModule} from '@angular/material';`
* `import {MatToolbarModule} from '@angular/material/toolbar';`
* `import {MatExpansionModule} from '@angular/material/expansion';`
* `import {MatCardModule} from '@angular/material/card';`
* `import {MatListModule} from '@angular/material/list';`
* `import {MatSidenavModule} from '@angular/material/sidenav';`
* `import {MatGridListModule} from '@angular/material/grid-list';`
* `import {MatIconModule} from '@angular/material/icon'`

## Настройка темы

* `@import '~@angular/material/theming';`
* `$design2019-primary: mat-palette($mat-deep-purple);`
* `$design2019-accent : mat-palette($mat-amber);`
* `$design2019-warn   : mat-palette($mat-red);`
* `$design2019: mat-light-theme(`
    `$design2019-primary,`
    `$design2019-accent,`
    `$design2019-warn`
`);`

## Создание новых компонентов

`ng generate component lab` 

Будет сгенерирован новый компонент `labcomponent` ,содержащий `html`, `scss` и `ts` файлы.

## Отображение wiki страниц с Github

Для отображения wiki страниц был добавлен модуль [ngx-markdown](https://www.npmjs.com/package/ngx-markdown). Для страницы нужно добавить к разметке компонент `markdown` : `<markdown src="https://raw.githubusercontent.com/wiki/viska97/design2019/referat.md" class="markdown-body"></markdown>`

Для отображения wiki страниц в стиле Github был добавлен модуль [github-markdown-css](https://www.npmjs.com/package/github-markdown-css), содержащий минимальный набор стилей wiki страниц Github.

## Отображение списка лабораторных работ

В Angular список элементов можно отобразить с помощью оператора `*ngFor`

## Сборка и публикация страницы на хостинге Github Pages

Для сборки необходимо выполнить команду `ng build --prod --base-href https://viska97.github.io/design2019/ --output-path docs`. Описание флагов: `--prod` - сборка релиза, `--base-href` - базовая страница, `--output-path docs` - поместить результат сборки в папку docs. После этого необходимо создать новый коммит и выполнить `push` в ветку `master` репозитория. В настройках репозитория должна быть выбрана папка `docs` для публикации страниц.

# Диаграмма классов веб приложения расписания занятий

[UML Class](https://github.com/Viska97/design2019/blob/master/files/uml-classes.txt)<br>
![none](http://www.plantuml.com/plantuml/proxy?idx=0&src=https://raw.githubusercontent.com/Viska97/design2019/master/files/uml-classes.txt)<br>