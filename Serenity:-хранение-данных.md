Внешние данные в Serenity представлены в виде схем и объектов.

### Схемы и объекты

Схема (`storage::Scheme`) - аналог описания таблицы в реляционной базе данных. Схема используется для проверки, преобразования и работы с объектами. В схеме определяются поля (`storage::Field`) объектов.

Объект (`storage::Object`) - аналог строки в реляционных базах данных или документа с документ-ориентированных. Хранимый документ всегда соответствует своей схеме. Объект можно однозначно идентифицировать по номеру, хранящемуся в системном поле `__oid`. Идентификатор объекта - целое 64-битное число больше нуля, уникальное для каждого объекта, включая встроенные типы (`user`, `file`, `image`).

#### Простые типы полей:
* `Type::Data` - произвольный набор данных (можно представлять, как произвольный JSON-документ)
* `Type::Integer` - 64-битное знаковое целое число 
* `Type::Float` - 64-битное число с плавающей точкой
* `Type::Boolean` - логическое значение (true/false)
* `Type::Text` - текстовая строка
* `Type::Bytes` - байтовая бинарная строка
* `Type::Password` - специальный подвид `Bytes` для хранения и проверки паролей. Важно: пароли хранятся, как бинарная, а не текстовая строка
* `Type::Extra` - вложенный документ, определяемый схемой. Схема для `Extra` может содержать все описанные выше типы полей, включая другие `Extra`, но не может содержать поля "сложных" типов, описанных ниже.

#### Сложные типы полей:
* `Type::File` - загруженный файл. Метаданные и содержимое файла хранятся раздельно. Метаданные хранятся в документе системы хранения данных, в то время как содержимое может храниться в файловой системе или на сервере CDN.
* `Type::Image` - файл, хранящий изображение. Поле этого типа может определять несколько фактических полей для хранения автоматически созданных уменьшенных версий изображения.
* `Type::Array` - массив объектов базового типа. Тип определяется аналогично полю `Extra`
* `Type::Object` - Объект другой схемы
* `Type::Set` - Набор объектов другой схемы

#### Модификаторы и трансформация
Флаги модификации (битовые флаги):
* `Flags::Required` - поле, требуемое для существования объекта. Нельзя создать объект без такого поля, или удалить значение этого поля
* `Flags::Protected` - поле, недоступное для вывода пользователю через систему ресурсов
* `Flags::ReadOnly` - поле с таким флагом невозможно изменить через систему ресурсов
* `Flags::Reference` - для полей типа `Object` и `Set`: указывает, что поле является ссылкой, а не владельцем объекта
* `Flags::Unique` - для простых полей и `Array`: значения в поле (или массиве) не должны повторяться
* `Flags::AutoNamed` - для `Text`: автоматически назначает полю имя в формате UUID, если не задано иного
* `Flags::AutoCTime` - для `Integer`: автоматически назначает полю значение текущего времени в момент создания (в формате микросекунд Unix-эпохи)
* `Flags::AutoMTime` - для `Integer`: автоматически обновляет значение поля на текущее время в момент обновления (в формате микросекунд Unix-эпохи)
* `Flags::AutoUser` - для `Object<users>`: автоматически устанавливает значение поля в текущего авторизованного пользователя
* `Flags::Indexed` - для `Text`, `Integer`, `Boolean`, `Float` - создать индекс по полю для возможности выборки и упорядочивания по нему
* `Flags::Admin` - поле доступно только пользователю с административными правами

Режимы трансформации для `Text`:
* `Transform::Text` - UTF-8 текст
* `Transform::Identifier` - Имя переменной, начинается с `[a-zA-Z_]` и может содержать `[a-zA-Z0-9_\-.@]`
* `Transform::Alias` - Аналогично `Identifier`, но автоматически добавляет флаг `Flags::Indexed`
* `Transform::Url` - URL с поддержкой IDN, автоматически проводит упрощающие преобразования и декодирует Punicode
* `Transform::Email` - Email с поддержкой IDN, автоматически проводит упрощающие преобразования и декодирует Punicode
* `Transform::Number` - Текстовое поле из десятичных чисел
* `Transform::Hexadecimial` - Текстовое поле из шестнадцатиричных чисел
* `Transform::Base64` - Текстовое поле, закодированное как Base64

Значение по умолчанию:
* Значение по умолчанию можно задать в виде фиксированного значения [data::Value](https://github.com/SBKarr/stappler/wiki/Common-toolkit:-%D0%9C%D0%BE%D0%B4%D0%B5%D0%BB%D1%8C-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85)
* Либо в виде функции (`Function<data::Value()>`), возвращающей значение 

### Композиция и отношения
Serenity использует отношение "один ко многим" как основное для связи схем данных. Отношения всегда связывают поле типа `Set` с полем типа `Object`, либо не создают внешней связи, только сохраняя ссылки.
Отношение определяется параметром `RemovePolicy`. Все значения, кроме `RemovePolicy::Reference` применяются только к полю `Object`. Для поля типа `Set` объект всегда удаляется из списка при удалении этого объекта.
* `RemovePolicy::Cascade` определяет отношение владения между корневым объектом и списком других объектов. В случае, если объект с соответствующим полем `Set` удаляется, вместе с ним удаляются и все объекты в списке.
* `RemovePolicy::Restrict` запрещает удаление объекта, если в списке есть хоть один объект.
* `RemovePolicy::Null` устанавливает нулевое значение полю `Object` во всех объектах, если объект с полем `Set` удаляется.
* `RemovePolicy::Reference` создаёт ссылку на объект или список объектов. Удаление ссылок не приводит к каким-либо сторонним эффектам. Если объект, на который указывает ссылка, удаляется, значение ссылки устанавливается в NULL (для поля `Object`) или ссылка удаляется из списка (для поля `Set`).

Способ связи определяется параметром `Linkage` поля. Поля с `RemovePolicy::Reference` игнорирует значение `Linkage` и не создаёт связи.
* `Linkage::Auto` - поле автоматически связывается с первым найденным подходящим полем в другой схеме. Поля связываются по принципу "один ко многим".
* `Linkage::Manual` - поле связывается с явно указанным полем в другой схеме

### Примеры использования
```
Scheme * applications = exportScheme(new Scheme("applications"));
Scheme * issues = exportScheme(new Scheme("issues"));
Scheme * articles = exportScheme(new Scheme("articles"));

applications->define({
	Field::Text("name", Transform::Alias, Flags::Required),
	/* Дополнительная информация убрана в поле Extra, чтобы облегчить реляционные запросы */
	Field::Extra("info", Vector<Field>{
		Field::Text("magazineName"),
		Field::Text("webLink", Transform::Url),
		Field::Text("supportEmail", Transform::Email),
		Field::Extra("publisher", Vector<Field>{
			Field::Text("user", Transform::Email),
			Field::Text("password", Transform::Identifier),
			Field::Text("server", Transform::Url),
			Field::Text("from", Transform::Email),
			Field::Text("name"),
			Field::Text("signature"),
			Field::Text("notice"),
		}, Flags::Admin),
	}),
	Field::Extra("legal", Vector<Field>{
		Field::Text("name"),
		Field::Text("privacyPolicyUrl"),
		Field::Text("tosUrl")
	}),
	Field::Set("issues", _issues),
	Field::Set("articles", _articles),
	Field::File("help", MaxFileSize(2_MiB)),
});

issues->define({
	Field::Text("uuid", Transform::Identifier),
	Field::Text("name"),
	Field::Integer("num", Flags::Indexed),
	Field::Integer("ctime", Flags::ReadOnly | Flags::AutoCTime),
	Field::Integer("mtime", Flags::ReadOnly | Flags::AutoMTime),
	Field::File("content", MaxFileSize(200_MiB), Vector<String>{"application/pdf", "application/x-pdf", "application/epub+zip"}),
	/* Пример автоматической генерации изображений */
	Field::Image("cover", MaxImageSize(1080, 1080, ImagePolicy::Resize), Vector<Thumbnail>{
		Thumbnail("thumb", 160, 160),
		Thumbnail("cover512", 512, 512),
		Thumbnail("cover256", 256, 256),
		Thumbnail("cover128", 128, 128),
		Thumbnail("cover64", 64, 64),
	}),
	Field::Boolean("isPaid", data::Value(false)),
/* Объекты из issues автоматическу удаляются вместе с соответствующим объектом applications */
	Field::Object("app", applications, RemovePolicy::Cascade),
	Field::Set("articles", articles),
});

articles->define({
	Field::Text("name", MaxLength(512)),
	Field::Text("category", MaxLength(512)),
	Field::Text("authors", MaxLength(512)),
	Field::Text("keywords", MaxLength(512)),
	Field::Integer("num", Flags::Indexed),
	Field::Image("image", MaxImageSize(1080, 1080, ImagePolicy::Resize), Vector<Thumbnail>{
		Thumbnail("image512", 512, 512),
		Thumbnail("image256", 256, 256),
		Thumbnail("image128", 128, 128),
	}),
	Field::File("content", MaxFileSize(20_MiB)),
	Field::File("annotation", MaxFileSize(256_KiB)),
	Field::Object("issue", _issues, RemovePolicy::Null),
	Field::Object("app", _applications, RemovePolicy::Cascade),
});
```

```
Пример отношения many-to-many с помощью ссылок: просто, но требует
дополнительной обработки процесса удаления книги и автора
Books {
    authors: Set, RemovePolicy::Reference
}

Authors {
    books: Set, RemovePolicy::Reference
}
```

```
Пример отношения many-to-many с помощью промежуточной схемы:
Сложнее, но описывает поведение при удалении: при удалении автора связь удаляется,
удаление книги запрещается, если есть существующие связи с авторами
Books {
    affilations: Set
}

Authors {
    books: Set
}

Affilation {
    book: Object, RemovePolicy::Restrict,
    author: Object, RemovePolicy::Cascade,
}
```