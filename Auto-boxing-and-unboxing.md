Autoboxing и Unboxing — это механизмы, которые позволяют автоматически преобразовывать примитивные типы в их объектные обёртки (int → Integer, double → Double и т. д.) и наоборот.

## Как это работает?

### Autoboxing (примитив → объект)
```java
int a = 5;
Integer obj = a; // Автоматически превращается в Integer.valueOf(a)
```
### Unboxing (объект → примитив)
```java
Integer obj = 10;
int b = obj; // Автоматически вызывается obj.intValue()
```

## Зачем это нужно?
### 1. Совместимость с коллекциями (List, Map, Set)
Коллекции не работают с примитивами, так как в Java Generics поддерживают только объекты.
```java
List<int> numbers = new ArrayList<>(); // Ошибка!
List<Integer> numbers = new ArrayList<>();
numbers.add(10); // int автоматически превращается в Integer
```
### 2. Без autoboxing пришлось бы писать new Integer(), а это неудобно:
```java
Integer num = new Integer(10); // Устарело, неэффективно
Integer num = 10; // Компилятор сам создаст Integer.valueOf(10)
```
### 3. Работа с API (методы, принимающие объекты)
```java
void printNumber(Integer num) {
    System.out.println(num);
}
printNumber(5); // int → Integer (autoboxing)
```