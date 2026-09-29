Для подписки на обновления флагов в проекте необходимо отправить `GET` запрос на `/api/updates`, передав токен проекта в заголовке `Authorization`. Токен можно найти в настройках проекта.

```bash
curl --location 'https://confx.ru/api/updates' \
     --header 'Authorization: Bearer TOKEN'
```

В ответ вы будете получать события о том что флаг обновился в виде Server-Sent Events

```json
{
  "id": "bb5f2e67-080d-4acd-a094-a2b71dd3d397",
  "flag_name": "is_feature_enabled",
  "flag_type": "boolean",
  "payload": {
    "value": true
  }
}
```

JSON Schema события:

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "id": { "type": "string" },
    "flag_name": { "type": "string" },
    "flag_type": { "enum": ["string", "number", "boolean"] },
    "payload": { 
      "anyOf": [
        { "type": "object" },
        { "type": "number" },
        { "type": "string" },
        { "type": "boolean" }
      ]
    }
  },
  "required": ["id", "flag_name", "flag_type", "payload"]
}
```

* `id` — уникальный идентификатор обновления
* `flag_name` — название флага
* `flat_type` — тип флага (`string`, `boolean`, `number`)
* `payload` — значение флага

Уникальный идентификатор обновления представляет собой UUIDv7, что позволяет использовать его для дедупликации обновлений и их сортировки

При отправке запроса вы сразу получите все текущие значения флагов, а новые сообщения будут приходить по мере обновления флагов в личном кабинете