# Лабораторная работа №5. Шаблоны проектирования

## 1. Singleton (одиночка)

* **Класс:** `Config`
* **Фрагмент кода:**
```java
private static Config instance;
private Config() { }
public static Config getInstance() {
    if (instance == null) { instance = new Config(); }
    return instance;
}
```
* **Признак:** закрытый конструктор `private Config()` и статический метод `getInstance()`, который возвращает один и тот же объект.
* **Зачем нужен:** чтобы общие настройки программы (название отделения дороги) существовали в одном экземпляре и были одинаковыми для всех частей программы.

## 2. Factory (фабрика)

* **Классы:** `StationFactory`, `StationType`, `Station`
* **Фрагмент кода:**
```java
public static Station create(StationType type, String name) {
    switch (type) {
        case PASSENGER: return new Station(name, type, 4);
        case FREIGHT:   return new Station(name, type, 8);
        case SORTING:   return new Station(name, type, 20);
```
* **Признак:** статический метод `create(...)`, который по параметру `type` выбирает, какой объект создать (через `switch`).
* **Зачем нужен:** скрывает детали создания станций. Вызывающему коду (например, в `Main`) не нужно знать, сколько путей у станции каждого типа - он просто просит фабрику создать станцию.

## 3. Observer (наблюдатель)

* **Классы:** `StationRegistry` (издатель), `StationListener` (подписчик)
* **Фрагмент кода:**
```java
private final List<StationListener> listeners = new ArrayList<>();
public void subscribe(StationListener listener) { listeners.add(listener); }
// в методе add:
for (StationListener listener : listeners) {
        listener.stationAdded(station);
}
```
* **Признак:** есть список подписчиков `listeners`, метод подписки `subscribe()` и цикл оповещения `for` в методе `add()`.
* **Зачем нужен:** при добавлении новой станции в реестр все подписчики автоматически получают уведомление. В `Main` на это подписан вывод в консоль.

## 4. Strategy (стратегия)

* **Классы:** `TariffStrategy` (интерфейс), `StandardTariff`, `DiscountTariff` (реализации), `TariffCalculator`
* **Фрагмент кода:**
```java
public interface TariffStrategy {
    double cost(int wagons);
}
public class StandardTariff implements TariffStrategy { ... }
public class DiscountTariff implements TariffStrategy { ... }
```
* **Признак:** интерфейс с одним методом и несколько его реализаций. `TariffCalculator` хранит ссылку на `TariffStrategy` и может подменять ее через `setStrategy()`.
* **Зачем нужен:** позволяет менять способ расчета стоимости вагонов (обычный тариф или со скидкой) во время выполнения программы, не меняя код калькулятора.

## Вывод

Замена цепочки `if` в `StationDescriber` на `Map<StationType, String>` разделила выбор описания и его текст: новый тип станции добавляется одной строкой в `Map` и одной веткой в фабрике, без изменения метода `describe`. Это снижает риск сломать уже работающие типы и делает код расширяемым. Существующие тесты не пришлось менять - они проверяют внешнее поведение, а не внутреннюю реализацию, что подтверждает корректность рефакторинга. Шаблон Strategy в `TariffCalculator` устроен аналогично: новая стратегия добавляется отдельным классом, не затрагивая существующий код.