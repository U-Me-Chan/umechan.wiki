# API

Метод  | Путь              | Описание
-------|-------------------|-----------------------------------
GET    | /board/all        | Получить список всех досок
GET    | /board/:tag[a-z]  | Получить список всех тредов доски tag
GET    | /post/:id[0-9]    | Получить тред id со всеми постами
POST   | /post             | Запостить тред (параметры в body)
DELETE | /post/:id[0-9]    | Удалить пост/тред (параметры в URL)

## GET /board/all

Возвращает список всех досок и ленту последних постов

Параметр     | Тип     | По умолчанию   | Обязателен | Описание
-------------|---------|----------------|------------|---------------
limit        | integer |      20        |      -     | Количество постов в ответе
offset       | integer |       0        |      -     | Смещение относительно первого поста в списке
exclude_tags | array   | ['test','fap'] |      -     | Исключаемые из ленты доски

**Ответ**

```json
{
  "payload": {
    "boards": [
      {
        "id": 1,
        "tag": "b",
        "name": "Бред"
      },
      {
        "id": 5,
        "tag": "cu",
        "name": "Кулинария"
      },
      {
        "id": 9,
        "tag": "fap",
        "name": "Фап"
      },
      {
        "id": 7,
        "tag": "l",
        "name": "Литература"
      },
      {
        "id": 8,
        "tag": "m",
        "name": "Музыка"
      },
      {
        "id": 10,
        "tag": "mod",
        "name": " Модераторская"
      },
      {
        "id": 3,
        "tag": "t",
        "name": "Техника молодёжи"
      },
      {
        "id": 2,
        "tag": "v",
        "name": "Видеоконтент"
      },
      {
        "id": 6,
        "tag": "vg",
        "name": "Видеоигры"
      }
    ],
    "posts": [
      {
        "id": "29033",
        "poster": "Местный шизик",
        "subject": "",
        "message": ">>12760\r\nМмм, приобрести растройство идентичности...\n\n",
        "timestamp": "1665643773",
        "parent_id": "27",
        "tag": "b"
      }
    ]
  },
  "version": "1.0.0",
  "error": null
}
```

## GET /board/:tag

Возвращает данные доски, список её тредов и общее кол-во тредов на доске

Параметр     | Тип     | По умолчанию   | Обязателен | Описание
-------------|---------|----------------|------------|---------------
limit        | integer |        20      |      -     | Количество тредов в ответе
offset       | integer |         0      |      -     | Смещение относительно первого треда в списке

**Ответ**

```json
{
  "payload": {
    "board_data": {
      "id": 1,
      "tag": "b",
      "name": "Бред",
      "threads": [
        {
          "id": 27,
          "poster": "хуй",
          "subject": "хуй",
          "message": "здравствуйте нахуй как дела\n\n**чатик-тред**",
          "truncated_message": "здравствуйте нахуй как дела\n\n**чатик-тред**",
          "timestamp": 1602668285,
          "board_id": 1,
          "parent_id": null,
          "updated_at": 1665643773,
          "estimate": 1,
          "media": {
            "images": [],
            "youtubes": []
          },
          "is_verify": false,
          "replies_count": 373
        }
      ],
      "threads_count": 147
    }
  },
  "version": "1.0.0",
  "error": null
}
```

## GET /post/:id

Возвращает тред с его ответами

**Ответ**
```json
{
  "payload": {
    "thread_data": {
      "id": 28192,
      "poster": "Местный шизик",
      "subject": "Когда бекграунд это фото",
      "message": "\n[![](http://filestore.scheoble.xyz/files/thumb.632c0d031b9fc.jpg)](http://filestore.scheoble.xyz/files/632c0d031b9fc.jpg)",
      "truncated_message": "\n",
      "timestamp": 1663831303,
      "board_id": 1,
      "parent_id": null,
      "updated_at": 1665632964,
      "estimate": 16,
      "media": {
        "images": [
          {
            "link": "http://filestore.scheoble.xyz/files/632c0d031b9fc.jpg",
            "preview": "http://filestore.scheoble.xyz/files/thumb.632c0d031b9fc.jpg"
          }
        ],
        "youtubes": []
      },
      "is_verify": true,
      "replies_count": 1,
      "replies": [
        {
          "id": 28193,
          "poster": "Местный шизик",
          "subject": "",
          "message": ">>28192\n\n[![](http://filestore.scheoble.xyz/files/thumb.632c0d0c960eb.jpg)](http://filestore.scheoble.xyz/files/632c0d0c960eb.jpg)\n[![](http://filestore.scheoble.xyz/files/thumb.632c0d11661c7.jpg)](http://filestore.scheoble.xyz/files/632c0d11661c7.jpg)\n[![](http://filestore.scheoble.xyz/files/thumb.632c0d15cb916.jpg)](http://filestore.scheoble.xyz/files/632c0d15cb916.jpg)",
          "truncated_message": ">>28192\n\n\n\n",
          "timestamp": 1663831318,
          "board_id": 1,
          "parent_id": 28192,
          "updated_at": 1663831318,
          "estimate": 2,
          "media": {
            "images": [
              {
                "link": "http://filestore.scheoble.xyz/files/632c0d0c960eb.jpg",
                "preview": "http://filestore.scheoble.xyz/files/thumb.632c0d0c960eb.jpg"
              },
              {
                "link": "http://filestore.scheoble.xyz/files/632c0d11661c7.jpg",
                "preview": "http://filestore.scheoble.xyz/files/thumb.632c0d11661c7.jpg"
              },
              {
                "link": "http://filestore.scheoble.xyz/files/632c0d15cb916.jpg",
                "preview": "http://filestore.scheoble.xyz/files/thumb.632c0d15cb916.jpg"
              }
            ],
            "youtubes": []
          },
          "is_verify": true
        }
      ]
    }
  },
  "version": "1.0.0",
  "error": null
}
```

## POST /post

Создаёт новый тред/пост, возвращает его идентификатор и пароль для удаления

Параметр     | Тип      | По умолчанию   | Обязателен | Описание
-------------|----------|----------------|------------|---------------
poster       | string   | Anonymous      |      -     | Автор поста или пароль его паспорта
subject      | string   |                |      -     | Тема поста
message      | string   |                |      -     | Текст поста
tag          | string   |                |      +-    | Тег доски, обязателен при создании треда
parent_id    | int      |    null        |      +-    | Идентификатор треда, обязателен для ответа
sage         | boolean  |    false       |      -     | Указывается при ответе в тред, не поднимает тред на доске если == true

**Ответ**

```json
{
  "payload": {
    "post_id": 29035,
    "password": "fba5b7275a3987fa400933c8bfb20c62f0fb13a85ade78cd71a96685445df5d8"
  },
  "version": "1.0.0",
  "error": null
}
```

## DELETE /post/:id

Удаляет пост/тред

Параметр     | Тип      | По умолчанию   | Обязателен | Описание
-------------|----------|----------------|------------|---------------
password     | string   |       -        |      +     | Пароль поста

Ответом будет пустое тело с 204 HTTP кодом в случае успеха

# API v2

Метод  | Путь                   | Описание
-------|------------------------|-----------------------------------
GET    | /v2/board              | Получить список досок
GET    | /v2/board/:tags[a-z\+] | Получить список тредов для доски/досок
GET    | /v2/post/:id[0-9]      | Получить тред с постами
POST   | /v2/post               | Создать новый тред
PUT    | /v2/post/:id[0-9]      | Добавить пост в тред
DELETE | /v2/post/:id[0-9]      | Удаление поста администратором
POST   | /v2/passport           | Создаёт новый верификационный ключ

## GET /v2/board

Возвращает список досок

**Ответ**
```json
{
  "payload": {
    "boards": [
      {
        "id": 1,
        "tag": "b",
        "name": "Бред",
        "threads_count": 147,
        "new_posts_count": 34
      },
      {
        "id": 5,
        "tag": "cu",
        "name": "Кулинария",
        "threads_count": 38,
        "new_posts_count": 1
      },
      {
        "id": 9,
        "tag": "fap",
        "name": "Фап",
        "threads_count": 75,
        "new_posts_count": 10
      },
      {
        "id": 7,
        "tag": "l",
        "name": "Литература",
        "threads_count": 17,
        "new_posts_count": 0
      },
      {
        "id": 8,
        "tag": "m",
        "name": "Музыка",
        "threads_count": 35,
        "new_posts_count": 0
      },
      {
        "id": 10,
        "tag": "mod",
        "name": " Модераторская",
        "threads_count": 57,
        "new_posts_count": 5
      },
      {
        "id": 3,
        "tag": "t",
        "name": "Техника молодёжи",
        "threads_count": 97,
        "new_posts_count": 2
      },
      {
        "id": 11,
        "tag": "test",
        "name": "Тестовая",
        "threads_count": 464,
        "new_posts_count": 7
      },
      {
        "id": 2,
        "tag": "v",
        "name": "Видеоконтент",
        "threads_count": 74,
        "new_posts_count": 0
      },
      {
        "id": 6,
        "tag": "vg",
        "name": "Видеоигры",
        "threads_count": 20,
        "new_posts_count": 0
      }
    ]
  },
  "version": "1.0.0",
  "error": null
}
```

## GET /v2/board/:tags

Возвращает для доски/досок, указанных через символ `+` список тредов с 3 последними ответами

Параметр     | Тип      | По умолчанию   | Обязателен | Описание
-------------|----------|----------------|------------|---------------
limit        | integer  |       20       |      -     | Количество тредов в ответе
offset       | integer  |        0       |      -     | Смещение

**Ответ**
```json
{
  "payload": {
    "count": 204,
    "posts": [
      {
        "id": 27,
        "poster": "хуй",
        "subject": "хуй",
        "message": "здравствуйте нахуй как дела\n\n**чатик-тред**",
        "timestamp": 1602668285,
        "board": {
          "id": 1,
          "tag": "b",
          "name": "Бред",
          "threads_count": 147,
          "new_posts_count": 34
        },
        "parent_id": null,
        "updated_at": 1665643773,
        "estimate": 1,
        "replies": [
          {
            "id": 28596,
            "poster": "Местный шизик",
            "subject": "",
            "message": "ух бля горячая ванна\n[![](http://filestore.scheoble.xyz/files/thumb.633ee61ec0350.jpg)](http://filestore.scheoble.xyz/files/633ee61ec0350.jpg)",
            "timestamp": 1665066526,
            "board": {
              "id": 1,
              "tag": "b",
              "name": "Бред",
              "threads_count": 147,
              "new_posts_count": 34
            },
            "parent_id": 27,
            "updated_at": 1665066526,
            "estimate": 6,
            "replies": [],
            "replies_count": 0,
            "is_verify": true,
            "board_id": 1,
            "media": {
              "images": [
                {
                  "link": "http://filestore.scheoble.xyz/files/633ee61ec0350.jpg",
                  "preview": "http://filestore.scheoble.xyz/files/thumb.633ee61ec0350.jpg"
                }
              ],
              "youtubes": []
            },
            "truncated_message": "ух бля горячая ванна\n",
            "datetime": "2022-10-06 18:10:46"
          },
          {
            "id": 29032,
            "poster": "Местный шизик",
            "subject": "",
            "message": ">>25923\r\nДа пихуй, уже осень\n\n",
            "timestamp": 1665643698,
            "board": {
              "id": 1,
              "tag": "b",
              "name": "Бред",
              "threads_count": 147,
              "new_posts_count": 34
            },
            "parent_id": 27,
            "updated_at": 1665643698,
            "estimate": 2,
            "replies": [],
            "replies_count": 0,
            "is_verify": true,
            "board_id": 1,
            "media": {
              "images": [],
              "youtubes": []
            },
            "truncated_message": ">>25923\r\nДа пихуй, уже осень\n\n",
            "datetime": "2022-10-13 10:10:18"
          },
          {
            "id": 29033,
            "poster": "Местный шизик",
            "subject": "",
            "message": ">>12760\r\nМмм, приобрести растройство идентичности...\n\n",
            "timestamp": 1665643773,
            "board": {
              "id": 1,
              "tag": "b",
              "name": "Бред",
              "threads_count": 147,
              "new_posts_count": 34
            },
            "parent_id": 27,
            "updated_at": 1665643773,
            "estimate": 1,
            "replies": [],
            "replies_count": 0,
            "is_verify": true,
            "board_id": 1,
            "media": {
              "images": [],
              "youtubes": []
            },
            "truncated_message": ">>12760\r\nМмм, приобрести растройство идентичности...\n\n",
            "datetime": "2022-10-13 10:10:33"
          }
        ],
        "replies_count": 373,
        "is_verify": false,
        "board_id": 1,
        "media": {
          "images": [],
          "youtubes": []
        },
        "truncated_message": "здравствуйте нахуй как дела\n\n**чатик-тред**",
        "datetime": "2020-10-14 13:10:05"
      },
      {
        "id": 29031,
        "poster": "Местный шизик",
        "subject": "",
        "message": "Что ты будешь делать в случае ядерной войны?\n\n \n [![](http://filestore.scheoble.xyz/files/thumb.6347b41423501.jpg)](http://filestore.scheoble.xyz/files/6347b41423501.jpg)",
        "timestamp": 1665643540,
        "board": {
          "id": 1,
          "tag": "b",
          "name": "Бред",
          "threads_count": 147,
          "new_posts_count": 34
        },
        "parent_id": null,
        "updated_at": 1665643540,
        "estimate": 9,
        "replies": [],
        "replies_count": 0,
        "is_verify": true,
        "board_id": 1,
        "media": {
          "images": [
            {
              "link": "http://filestore.scheoble.xyz/files/6347b41423501.jpg",
              "preview": "http://filestore.scheoble.xyz/files/thumb.6347b41423501.jpg"
            }
          ],
          "youtubes": []
        },
        "truncated_message": "Что ты будешь делать в случае ядерной войны?\n\n \n ",
        "datetime": "2022-10-13 10:10:40"
      }
    ]
  },
  "version": "1.0.0",
  "error": null
}
```

## GET /v2/post/:id

Возвращает данные треда с ответами

**Ответ**
```json
{
  "payload": {
    "thread_data": {
      "id": 29031,
      "poster": "Местный шизик",
      "subject": "",
      "message": "Что ты будешь делать в случае ядерной войны?\n\n \n [![](http://filestore.scheoble.xyz/files/thumb.6347b41423501.jpg)](http://filestore.scheoble.xyz/files/6347b41423501.jpg)",
      "timestamp": 1665643540,
      "board": {
        "id": 1,
        "tag": "b",
        "name": "Бред",
        "threads_count": 147,
        "new_posts_count": 34
      },
      "parent_id": null,
      "updated_at": 1665643540,
      "estimate": 9,
      "replies": [],
      "replies_count": 0,
      "is_verify": true,
      "board_id": 1,
      "media": {
        "images": [
          {
            "link": "http://filestore.scheoble.xyz/files/6347b41423501.jpg",
            "preview": "http://filestore.scheoble.xyz/files/thumb.6347b41423501.jpg"
          }
        ],
        "youtubes": []
      },
      "truncated_message": "Что ты будешь делать в случае ядерной войны?\n\n \n ",
      "datetime": "2022-10-13 10:10:40"
    }
  },
  "version": "1.0.0",
  "error": null
}
```

## POST /v2/post

Создаёт новый тред

Параметр     | Тип      | По умолчанию   | Обязателен | Описание
-------------|----------|----------------|------------|---------------
tag          | string   |        -       |      +     | Тег доски
message      | string   |        -       |      +     | Текст поста
poster       | string   |    Anonymous   |      -     | Автор или пароль верификации
subject      | string   |        -       |      -     | Тема поста

**Ответ**
```json
{
  "payload": {
    "post_id": 29036,
    "password": "afc5681ec30147ce7fd0e2d03abd10ef9ed339d7bf0772fab77419542a654436"
  },
  "version": "1.0.0",
  "error": null
}
```

## PUT /v2/post/:id

Создаёт новый пост в треде

Параметр     | Тип      | По умолчанию   | Обязателен | Описание
-------------|----------|----------------|------------|---------------
message      | string   |        -       |      +     | Текст поста
poster       | string   |    Anonymous   |      -     | Автор или пароль верификации
subject      | string   |        -       |      -     | Тема поста
sage         | boolean  |        false   |      -     | Если установлен в true, то тред не поднимется


**Ответ**
```json
{
  "payload": {
    "post_id": 29037,
    "password": "ccb03ab789447f7cc5e04c1f2da2f9909a9e27bd24febd8beca66725613ec53c"
  },
  "version": "1.0.0",
  "error": null
}
```

## DELETE /v2/post/:id

Затирает контент поста

Заголовок | Тип    | По умолчанию | Обязателен | Описание
----------|--------|--------------|------------|-----------
key       | string |      -       |      +     | maintenance_key из конфигурации бекенд-приложения
reason    | string | "Не указано" |      -     | Причина удаления поста

Ответом будет пустое тело с кодом HTTP 204


## POST /v2/passport

Создаёт новый верификационный ключ

Параметр     | Тип      | По умолчанию   | Обязателен | Описание
-------------|----------|----------------|------------|---------------
name         | string   |       -        |     +      | Отображаемое имя
key          | string   |       -        |     +      | Пароль


Ответом будет пустое тело с кодом 201 в случае успеха