---
description: Ресурс Users - хранит данные о пользователях системы.
---
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Сотрудники (Users)

## Получить пользователей

<Tabs>
<TabItem value="запрос" label="запрос">
```
URL: {domain}/api/v1/users
```

Метод: **GET**
</TabItem>

<TabItem value="ответ" label="ответ">
Ответ: 200 OK (application/json)

```javascript
[
    {
        "id": "1",
        "title": "Администратор"
    },
    {
        "id": "2",
        "title": "Руководитель"
    },
    {
        "id": "3",
        "title": "Сотрудник"
    }
]
```
</TabItem>
</Tabs>
