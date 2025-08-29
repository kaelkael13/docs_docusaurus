---
description: Ресурс Section — отдел с каталогами.
---
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Отделы (Sections)

## Получить отделы

<Tabs>
<TabItem value="запрос" label="запрос">
```
URL: {domain}/api/v1/sections
```

Метод: **GET**
</TabItem>

<TabItem value="ответ" label="ответ">
Ответ: 200 OK (application/json)

```javascript
[{
    "id": "1",
    "icon": "icon1",
    "name": "My section"
},
{
    "id": "2",
    "icon": "icon2",
    "name": "Another section"
}]
```
</TabItem>
</Tabs>

## Получить отдел

<Tabs>
<TabItem value="запрос" label="запрос">
```javascript
URL: {domain}/api/v1/sections/{sectionId}
```

Метод: **GET**

Параметры:

* `sectionId` (number) — идентификатор отдела
</TabItem>

<TabItem value="ответ" label="ответ">
Ответ: 200 OK (application/json)

```javascript
[{
    "id": "1",
    "icon": "icon1",
    "name": "My section",
    "privilegeCode": "admin" // право на отдел
}]
```
</TabItem>
</Tabs>

## Создать отдел

<Tabs>
<TabItem value="запрос" label="запрос">
```
URL: {domain}/api/v1/sections
```

Метод: **POST**\
\
Запрос: (application/json)

```javascript
{
    "name": "New section",
    "icon": "new-icon"
}
```

Возможные значения для icon описаны в [документации](http://okcss.dev.oktell.ru/#/elements/icons).
</TabItem>

<TabItem value="ответ" label="ответ">
Ответ: 200 OK (application/json)

```javascript
{
    "id": "2" // идентификатор созданного отдела
}
```
</TabItem>
</Tabs>

## Изменить отдел

<Tabs>
<TabItem value="запрос" label="запрос">
```javascript
URL: {domain}/api/v1/sections/{sectionId}
```

Метод: **PATCH**

Параметры:

* `sectionId` (number) — идентификатор отдела
</TabItem>

<TabItem value="ответ" label="ответ">
Ответ: 200 OK (application/json)

```javascript
{
    "name": "My section1",
    "catalogsPriorities": ["5", "3", "7"] // очередность каталогов в отделе
}
```
</TabItem>
</Tabs>

## Удалить отдел

<Tabs>
<TabItem value="запрос" label="запрос">
```javascript
URL: {domain}/api/v1/sections/{sectionId}
```

Метод: **DELETE**

Параметры:

* `sectionId` (number) — идентификатор отдела
</TabItem>

<TabItem value="ответ" label="ответ">
Ответ: 200 OK
</TabItem>
</Tabs>
