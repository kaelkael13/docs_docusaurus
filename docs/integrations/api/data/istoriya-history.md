---
description: Ресурс Histories - хранит историю изменений записей в каталоге.
---
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Истории (Histories)

## Получить историю

<Tabs>
<TabItem value="запрос" label="запрос">
```
URL: {domain}/api/v1/histories?catalogId={catalogId}&recordId={recordId}
```

Метод: **GET**

Параметры:

* `catalogId` (number) — идентификатор каталога
* `recordId` (number, опционально) — если не указать - вернет историю по каталогу - [Активность](../../../manual/structure/catalogs/activity.md)

Параметры для коллекции записей:

* `limit` (number, опционально) - количество историй для получения
* `from` (number, опционально) - аналогично `offset`
* `sortType` (string, опционально) - порядок по: возрастанию(`asc`), убыванию(`desc`, по-умолчанию)
* `userId` (number, опционально) - фильтр по пользователю

Если не указан `recordId` - можно применить фильтры из ["Получить записи"](records.md#poluchit-zapisi).
</TabItem>

<TabItem value="ответ" label="ответ">
Ответ: 200 OK (application/json)

```javascript
[{
    "id": "249108",
    "catalogId": "2",
    "recordId": "1",
    "recordTitle": "Название",
    "actionType": "CREATE",
    "payload": {
        "2": {
            "oldValue": "",
            "newValue": "Счет на участие в выставке"
        }
    },
    "date": "2019-08-02T12:21:55.364Z",
    "user": {
        "id": "1",
        "title": "Admin"
    }
}]
```
</TabItem>
</Tabs>

## Написать комментарий

<Tabs>
<TabItem value="запрос" label="запрос">
```
URL: {domain}/api/v1/histories
```

Метод: **POST**

Запрос: (application/json)

```
{
    "catalogId": "1",
    "recordId": "2",
    "type": "COMMENT",
    "payload": {
        "message": "Тест"
    }
}
```
</TabItem>

<TabItem value="ответ" label="ответ">
Ответ: 200 OK (application/json)

```
{
    "id": "2603083" // id коментария
}
```
</TabItem>
</Tabs>

