`data::Value` - реализация общей модели внешних данных. Модель данных соответствует формату CBOR - <http://cbor.io/> или JSON.

Value может хранить типы:
* `int64_t` - INTEGER
* `double `- DOUBLE
* `bool `- BOOLEAN
* `String `- CHARSTRING
* `Bytes `- BYTESTRING
* `Vector<Value>` - ARRAY
* `Map<String, Value>` - DICTIONARY
* `nullptr`

Value широко использует move-семантику для минимизации расхода памяти. Хорошей практикой будет уменьшить число объектов в памяти, и использовать перемещение, когда это возможно.

Наборы функций:
* Инициализация и установка значения:
```cpp
data::Value dict;
dict.setInteger(42, "value"); // { "value": 42 }
dict.setBool(true, "bool"); // { "bool": true, "value": 42 }

data::Value &val = dict.emplace("emplaced"); // { "bool": true, "emplaced": null, "value": 42 }
val.setString("My String"); // { "bool": true, "emplaced": "My String", "value": 42 }

val.setValue(Value{
    std::make_pair("one", Value(1)),
    std::make_pair("two", Value(2))
}); // { "bool": true, "emplaced": { "one": 1, "two": 2 }, "value": 42 }

val.setValue(Value{Value(1), Value(3), Value("five")}); // { "bool": true, "emplaced": [1, 3, "five"], "value": 42 }
val.addInteger(7); // { "bool": true, "emplaced": [1, 3, "five", 7], "value": 42 }
val.addValue(Value(9.0)); // { "bool": true, "emplaced": [1, 3, "five", 7, 9.0], "value": 42 }

```

* Проверка типа, конвертация и получение значения:
```cpp
dict.isDictionary(); // true
dict.isBool("bool"); // true
dict.isInteger("value"); // true
dict.isArray("emplaced"); // true
auto &arrVal = dict.getArray("emplaced");
arrVal.size(); // 5
arrVal.isString(2) // true (value of "five")

for (auto &it : dict.asDict()) { // it: std::pair<const String, Value> &
    // перечисление всех пар в словаре
}

for (auto &it : arrVal.asArray()) { // it: Value &
    // перечисление всех значений в массиве
    if (it.isBasicType()) { // не словарь и не массив
        std::cout << "\n" << it.asString(); // конвертирует любое значение в строку
    }
}
```

### Преобразование значений
Тип `data::Transform` используется для преобразования значений, переименования и переноса полей внутри объектов. `data::TransformPair` - тип для хранения прямого и обратного преобразования.

### Чтение значений
При чтении данных исходный формат определяется автоматически, чтение выполняется с помощью функций:
* `readFile(filename)` - чтение значения из файла
* `read(String)` - чтение из строки (JSON)
* `read(Bytes)` - чтение из бинарного блока (JSON или CBOR)

Прочитать данные можно так же с помощью потока `data::Stream` или соответствующего буфера `data::StreamBuffer`. `data::Stream` читает входящие данные с помощью стандартного интерфейса `std::ostream`. Данные заполняются по мере загрузки и разбора.

### Создание обёртки для данных
Класс `data::Wrapper` позволяет создать обёртку вокруг словаря данных. Вызовы к обёртке будут транслироваться в словарь, однако изменить тип самого словаря нельзя.
Дополнительно класс предоставляет итераторы для обхода, возможность исключать поля из вывода при обходе и отслеживать изменения объекта.