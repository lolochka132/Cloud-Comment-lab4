# Контракт HTTP API добавления сайта

## Операция и связь с требованиями

`POST /api/sites` создаёт активный сайт для владельца, который вошёл в панель Cloud-Comment. Сайт появляется в списке этого владельца. Панель вызывает операцию при сохранении формы «Создать сайт».

- **US-2, FR-2** — владелец добавляет сайт, указывает адрес, на котором будет работать виджет, и выбирает режим модерации. [Спецификация лабораторной № 2](01-requirements.md#3-пользовательские-сценарии)
- **Панель** — функция `createSite`. [sites.ts](../frontend/admin/src/api/sites.ts)
- **Сервер** — метод `SiteController.createSite` проверяет запрос, `SiteService.createSite` нормализует данные и сохраняет сайт. [SiteController.java](../backend/src/main/java/com/cloudcomment/site/api/SiteController.java#L55) · [SiteService.java](../backend/src/main/java/com/cloudcomment/site/application/SiteService.java#L103)

## Как вызвать

На локальном стенде отправьте `POST http://localhost/api/sites` с заголовком `Content-Type: application/json`. Параметры пути и строки запроса не требуются. Нужны действующая cookie административной сессии, cookie CSRF и заголовок с соответствующим CSRF-токеном.

Клиенту без активной сессии нужно вызвать `GET /api/auth/csrf`, сохранить выданную cookie и взять из JSON поля `headerName` и `token`. Затем он отправляет `POST /api/auth/login` с телом `{"email":"…","password":"…"}`, указанным CSRF-заголовком и сохранённой cookie. Успешный вход устанавливает cookie административной сессии. После входа можно обновить CSRF через тот же GET. Для `POST /api/sites` используйте обе cookie и полученный CSRF-заголовок. В локальной конфигурации заголовок называется `X-CSRF-Token`.

Панель выполняет подготовку автоматически. [AuthController.java](../backend/src/main/java/com/cloudcomment/auth/api/AuthController.java) · [client.ts](../frontend/admin/src/api/client.ts) · [csrf.ts](../frontend/admin/src/api/csrf.ts)

## Тело запроса

| Поле | Тип | Обязательное | Ограничения |
| --- | --- | --- | --- |
| `name` | Строка | Да | До 160 символов. После удаления пробелов по краям должно остаться непустое имя. |
| `domain` | Строка | Да | До 255 символов. Доменное имя, например `example.com`, либо `localhost`. У доменного имени не менее двух частей, последняя состоит из 2–63 латинских букв. Схема, порт, путь, пробелы внутри, параметры, фрагмент и IP-адрес недопустимы. |
| `moderationMode` | Строка из перечисления | Да | `PRE_MODERATION`, `POST_MODERATION` или `DISABLED`. Для проверки перед публикацией используется `PRE_MODERATION`. |
| `allowedOrigins` | Массив строк | Да | От 1 до 20 элементов, каждый до 255 символов. Origin задаётся схемой `http` или `https`, хостом и при необходимости портом до 65535. Хостом может быть доменное имя, `localhost` или IPv4. Путь, включая завершающий `/`, параметры, фрагмент и учётные данные недопустимы. Подходит, например, `https://example.com`. |
| `widgetStyle` | Объект | Нет | Настройки оформления виджета. Пропущенные значения берутся из настроек по умолчанию. |
| `autoModeration` | Объект | Нет | Настройки автоматической модерации. Пропущенные значения берутся из настроек по умолчанию. |

Сервер приводит домен, схему и хост в origins к нижнему регистру, убирает стандартные порты (`80` для HTTP, `443` для HTTPS) и удаляет повторы origins. Для текущего владельца нормализованный домен должен быть свободен. При повторном добавлении того же домена сервер возвращает `409 Conflict` с кодом `BUSINESS_ERROR`. [CreateSiteRequest.java](../backend/src/main/java/com/cloudcomment/site/api/CreateSiteRequest.java) · [SiteInputRules.java](../backend/src/main/java/com/cloudcomment/site/domain/SiteInputRules.java)

В `autoModeration` можно задать логические `enabled`, `holdLinks`, `blockLinks`, строку `strictness` (`OFF`, `RELAXED`, `BALANCED`, `STRICT`), массив `blockedWords` (до 120 строк, каждая до 80 символов) и целое `maxLinks` (0–20). При `enabled: false` сервер сохраняет `strictness: "OFF"`. [AutoModerationSettingsRequest.java](../backend/src/main/java/com/cloudcomment/site/api/AutoModerationSettingsRequest.java)

| Поля `widgetStyle` | Допустимые значения |
| --- | --- |
| `version` | Целое число. Значения меньше 2 приводятся к 2. |
| `theme` | `AUTO`, `LIGHT`, `DARK`. |
| `accentColor` | Строка цвета в формате `#RRGGBB`. |
| `cornerRadius`, `fontScale` | `SMALL`, `MEDIUM`, `LARGE`. |
| `density` | `COMFORTABLE`, `COMPACT`. |
| `contentWidth` | `READABLE`, `WIDE`, `FULL`. |
| `alignment` | `LEFT`, `CENTER`. |
| `fontFamily` | `INHERIT`, `SYSTEM`, `SERIF`, `MONO`. |
| `showHeader`, `showSort` | Логические значения. |
| `headerTitle`, `commentsTitle`, `composerPlaceholder`, `emptyMessage` | Строки длиной до 160 символов без `<`, `>` и управляющих символов. |
| `composerPosition` | `TOP`, `BOTTOM`. |
| `defaultSort` | `PINNED_FIRST`, `NEWEST`, `OLDEST`, `TOP_REACTIONS`. |
| `enabledReactions` | Массив из 0–4 значений `LIKE`, `LOVE`, `LAUGH`, `WOW`. |
| `avatarStyle` | `INITIALS`, `HIDDEN`. |
| `elevation` | `BORDER`, `SHADOW`, `NONE`. |
| `locale` | `RU`, `EN`. |

[WidgetStyleRequest.java](../backend/src/main/java/com/cloudcomment/site/api/WidgetStyleRequest.java) · [WidgetStyle.java](../backend/src/main/java/com/cloudcomment/site/domain/WidgetStyle.java)

## Ответ

При успехе сервер возвращает `201 Created` и JSON-объект созданного сайта.

| Поля | Тип и значение |
| --- | --- |
| `id`, `ownerId` | Строки UUID. Первый идентификатор создаёт сервер, второй берётся из сессии владельца. |
| `name`, `domain`, `moderationMode` | Строки с сохранёнными значениями. |
| `publicKey` | Строка с публичным ключом, созданным сервером. |
| `isActive` | Логическое значение `true` при создании. |
| `allowedOrigins` | Массив нормализованных строк. |
| `widgetStyle`, `autoModeration` | Объекты с сохранённым оформлением и настройками автоматической модерации. |
| `createdAt`, `updatedAt` | Строки времени в формате ISO 8601 (UTC). |

[SiteResponse.java](../backend/src/main/java/com/cloudcomment/site/api/SiteResponse.java)

Если имя пустое, сервер отклоняет запрос до сохранения. Ответ имеет статус `400 Bad Request`, код `error.code = VALIDATION_FAILED`, сообщение `Request validation failed` и элемент `error.fields` с `field = name`. Клиент может определить ошибку по статусу, коду и имени поля. [ApiErrorHandler.java](../backend/src/main/java/com/cloudcomment/shared/web/error/ApiErrorHandler.java#L45)

## Пример 1. Сайт создан

`POST /api/sites`, сессия владельца и CSRF из раздела «Как вызвать».

```json
{
  "name": "Cloud-Comment Lab 3",
  "domain": "Lab3-CC.Example.com",
  "moderationMode": "PRE_MODERATION",
  "allowedOrigins": ["https://Lab3-CC.Example.com:443"]
}
```

Ожидается `201 Created`. Во фрагменте ответа показаны сохранённые значения. `id` создаётся для каждого нового сайта, а `ownerId` зависит от сессии.

```json
{
  "id": "0cfd9e69-9425-4a6d-b299-daf4e26468e2",
  "ownerId": "11111111-1111-4111-8111-111111111111",
  "name": "Cloud-Comment Lab 3",
  "domain": "lab3-cc.example.com",
  "moderationMode": "PRE_MODERATION",
  "isActive": true,
  "allowedOrigins": ["https://lab3-cc.example.com"]
}
```

## Пример 2. Сервер отклонил пустое имя

`POST /api/sites`, та же сессия и CSRF. Для ошибки выбран отдельный домен, чтобы проверить именно валидацию `name`.

```json
{
  "name": "",
  "domain": "lab3-invalid-cc.example.com",
  "moderationMode": "PRE_MODERATION",
  "allowedOrigins": ["https://lab3-invalid-cc.example.com"]
}
```

Ожидается `400 Bad Request`. Сайт не создаётся.

```json
{
  "error": {
    "code": "VALIDATION_FAILED",
    "message": "Request validation failed",
    "status": 400,
    "path": "/api/sites",
    "fields": [
      {
        "field": "name",
        "message": "must not be blank",
        "code": "NotBlank"
      }
    ]
  }
}
```
