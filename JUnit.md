## 1. Основные аннотации JUnit 5

JUnit использует аннотации для определения тестов, подготовки окружения и очистки данных.
Аннотация | Описание
-- | --
@Test | Обозначает метод как тест.
@BeforeEach | Выполняется перед каждым тестом.
@AfterEach | Выполняется после каждого теста.
@BeforeAll | Выполняется один раз перед всеми тестами (должен быть static).
@AfterAll | Выполняется один раз после всех тестов (должен быть static).
@Disabled | Отключает тест.
@DisplayName | Позволяет задать читаемое имя теста.

**Пример:**

```java
import org.junit.jupiter.api.*;

class MyTests {

    @BeforeAll
    static void setup() {
        System.out.println("Перед всеми тестами");
    }

    @BeforeEach
    void init() {
        System.out.println("Перед каждым тестом");
    }

    @Test
    @DisplayName("Проверка сложения")
    void testAddition() {
        Assertions.assertEquals(4, 2 + 2);
    }

    @Test
    @Disabled
    void skippedTest() {
        // Этот тест не будет запущен
    }

    @AfterEach
    void cleanup() {
        System.out.println("После каждого теста");
    }

    @AfterAll
    static void tearDown() {
        System.out.println("После всех тестов");
    }
}

```

## 2. Основные методы Assertions

JUnit использует Assertions для проверки ожидаемого результата.
Метод | Описание
-- | --
assertEquals(expected, actual) | Проверяет, что два значения равны.
assertNotEquals(expected, actual) | Проверяет, что два значения не равны.
assertTrue(condition) | Проверяет, что условие истинно.
assertFalse(condition) | Проверяет, что условие ложно.
assertNull(value) | Проверяет, что значение null.
assertNotNull(value) | Проверяет, что значение не null.
assertThrows(Exception.class, () -> { ... }) | Проверяет, что код выбросил исключение.

**Пример:**

```java
import org.junit.jupiter.api.Assertions;
import org.junit.jupiter.api.Test;

class CalculatorTest {

    @Test
    void testSum() {
        int result = 2 + 3;
        Assertions.assertEquals(5, result, "Сложение работает неправильно");
    }

    @Test
    void testException() {
        Assertions.assertThrows(ArithmeticException.class, () -> {
            int result = 10 / 0; // Должно вызвать исключение
        });
    }
}

```
