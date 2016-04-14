Управление памятью в stappler основано на полуавтоматическом подсчёте ссылок (Reference counting). Для удобства используется структура `stappler::Rc<T>` и функция `construct<T>()`. Другая важная часть системы - обёртка `ValueWrapper<T>`.

### ValueWrapper<T>
`ValueWrapper<T>` - обёртка вокруг типа, которая создаёт для него уникальную C++-сигнатуру. Это позволяет языку отличать переменные, имеющие разные семантические значения, но один и тот же тип:

```cpp

// На 64-битной системе uint64_t и size_t - один и тот же системный тип;
using Id = ValueWrapper<uint64_t, class IdClassFlag>;
using Count = ValueWrapper<size_t, class CountClassFlag>;

// ValueWrapper можно использовать для перегрузки функций с разным семантическим значением
bool init(const Id &);
bool init(const Count &);


using WrongId = uint64_t;
using WrongCount = size_t;

bool init(const WrongId &);
bool init(const WrongCount &); // Вызовет ошибку, функция с одной и той же сигнатурой определяется дважды
```
`ValueWrapper` может использоваться для именования параметров и создания функций с произвольным порядком аргументов.

### Init
Для большинства объектов в динамической памяти используется двухступенчатая инициализация. Двухступенчатая инициализация унаследована от cocos2d-x, где, в свою очередь, унаследована из Objective-C. Для создания объекта с помощью `operator new()` распледеляется память и вызывается конструктор объекта. После конструктора вызывается функция `init` с нужными параметрами.

В отличии от cocos2d-x, в stappler функция всегда соответствует шаблону `bool init(Args && ...)`. Это позволяет унифицировать процесс создания объектов. В случае, если объект использует переменные одного типа с разной семантикой, используется `ValueWrapper`.

```cpp
class Path {
public:
	using PathData = ValueWrapper<String, class PathDataTag>;
	using FilePath = ValueWrapper<String, class FilePathTag>;

	bool init();
	bool init(PathData &&); // инициализация из строки с данными
	bool init(FilePath &&); // инициализация из файла
}

auto emptyPath = construct<Path>();
auto pathWithData = construct<Path>(PathData("M275,175 v-150 a150,150 0 0,0 -150,150 z"));
auto pathWithFile = construct<Path>(FilePath("path.svg"));

```
### construct<T>
`construct<T>` - самый простой способ создать объект. construct унифицирует подход с autorelease, принятый в cocos2d-x. Объект создаётся с помощью `operator new()`, после чего вызывается init, соотвествующий входным параметрам.

```cpp
// Тело функции construct<T>
template <class T, class... Args>
inline T *construct(Args&&... args) {
	auto pRet = new T();
	if (pRet->init(std::forward<Args>(args)...)) {
		pRet->autorelease();
		return pRet;
	} else { \
		delete pRet;
		return nullptr;
	}
}
```

### Rc<T>
`Rc<T>` - структура для автоматического управления счётчиком ссылок. Это аналог `std::auto_ptr`, использующий подсчёт сылок из cocos2d-x. Кроме автоматического подсчёта ссылок, `Rc` позволяет управлять временем жизни объектов без использования `autorelease`, что важно при использовании нескольких потоков.

`Rc<T>` может управлять временем жизни объектов, не относящихся к cocos2d-x. В таком случае, эта структура испоьзуется как простой `std::auto_ptr`.

`Rc<T>::create()` - аналог `construct<T>`, который вместо вызова autorelease сразу упаковывае объект внутрь `Rc<T>`. Использование `Rc<T>::create()` предпочтительнее, чем `construct<T>`, но не всегда возможно (например, если требуется совместимость с кодом, расчитывающим на `autorelease`).

`Rc<T>::alloc()` - способ распределить память для объекта, не вызывая `init`. Тоже упаковывает результат внутрь новой ссылки.

```cpp
void makeAndAddNode(cocos2d::Node *parent) {
	auto node = Rc<cocos2d::Node>::create(); // Вернёт Rc<cocos2d::Node>, что аналогично cocos2d::Node *

	if (node) { // Если init вернул false, ссылка будет пустой, проверяем на это
		// В этот момент счётчик ссылок node - 1
		parent->addChild(node); // parent захватил node, теперь уменьшение счётчика ссылок не уничтожит объект
		// В этот момент счётчик ссылок node - 2 или больше
	}
	// При выходе из функции Rc<cocos2d::Node> удалется, что уменьшает счётчик ссылок на объекта внутри на 1
	// Если объект не был захвачен другим, то он будет удалён, когда счётчик достигнет нуля
}

void switchOwner(cocos2d::Node *node, cocos2d::Node *newParent) {
	Rc<cocos2d::Node> nodeRef = node; // Захватываем node, счётчик ссылок увеличивается
	nodeRef->removeFromParent(); // Счётчик ссылок уменьшится, но не упадёт ниже 1 c помощью Rc
	newParent->addChild(nodeRef); // Счётчик ссылок увеличится
	// nodeRef выходит из области видимости и уменьшает счётчик ссылок на 1
}
```