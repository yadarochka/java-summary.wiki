## Пакеты Java
**Java-пакеты** реализуют так называемое пространство имен (namespace), позволяющее использовать в проекте файлы с одинаковыми именами.

| Путь к файлу | Имя пакета | Имя класса |
|--------|-------|--------|
|\com\javarush\tasks\Solution.java| com.javarush.tasks | Solution |
|\com\io\FileInputStream.java| com.io | FileInputStream |
|\java\util\ArrayList.java| java.util | ArrayList |

## Папка src

В Java принято все классы одной программы хранить в одной папке (и ее подпапках). Такую папку обычно называют **src** (сокращение от source).

Такая папка называется корнем проекта (source root), и все пути для пакетов считаются от нее.

|Папки|Имя проекта|
|-|-|
|c:\projects\data\my\src\com\javarush\tasks\ |com.javarush.tasks|
|c:\anime\src\yadarochka\kek\lol\rofl\meme|yadarochka.kek.lol.rofl.meme|

В данном случае **anime** и **my** - названия проектов 

## Содержимое файла

Согласно стандарту языка Java, внутри файла с кодом должна быть записана информация об имени класса и имя его пакета.

В файле **...\src\com\project\Service.java** внутри должно быть записано:
```java
package com.project;

public class Service
{

}
```
## Импорт классов
Имя класса + имя пакета формируют так называемое **полное уникальное имя класса**.
|Путь до файла|Имя пакета|Имя класса|Полное уникальное имя|
|-|-|-|-|
| c:\project\src\com\danil\Meme.java|com.danil|Meme|com.danil.Meme|
|с:\Java\jdk-23\lib\java.base\java\util\ArrayList.java|java.util|ArrayList|java.util.ArrayList|

Полное имя класса всегда **уникально** в рамках одного проекта. Чтобы использовать короткое имя класса в своем коде, нужно добавить импорт класса. 

Добавлять такое объявление нужно в самом начале файла, сразу после объявления package.

```java
package com.danil;

import java.util.ArrayList;

public class Meme {

}

```

Импорт всех классов из пакета:
```java
import java.utils.*;
```

Все классы из пакета java.lang импортируются автоматически, поэтому не нужно писать для них import. 

Например: String, Math;

