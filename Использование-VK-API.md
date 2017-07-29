## Использование методов VK API
Используйте метод `bot.VK.call(method, args)`, где **method** - необходимый Вам метод(строка), а **args** - аргументы метода(объект)
```JavaScript
bot.VK.call('users.get', {user_ids: 1})
  .then(res => console.log(res));

// Выведет:
// [ { id: 1, first_name: 'Павел', last_name: 'Дуров' } ]
```

## Загрузка файлов
```JavaScript
bot.VK.upload('photo', {data: d}, function(r){
  console.log(r) // photo12345_67890
});
```

- **type** - Типа медиафайла, список приведён ниже
- **data** - Сам медиафайл (Buffer)

### Список типов медиафайлов
- `audio_msg` - Голосовое сообщение (документ)
- `graffiti` - Граффити (документ)
- `photo` - Фото для отправки в сообщения