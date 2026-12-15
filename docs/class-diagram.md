# Диаграмма классов (вариант 2: Singleton + Observer)

```mermaid
classDiagram
    class Config {
        -static Config instance
        -String divisionName
        -Config()
        +static Config getInstance()
        +String getDivisionName()
    }
    note for Config "Singleton: закрытый конструктор + getInstance()"

    class StationRegistry {
        -List~Station~ stations
        -List~StationListener~ listeners
        +void subscribe(StationListener listener)
        +void add(Station station)
        +List~Station~ getStations()
    }
    class StationListener {
        <<interface>>
        +void stationAdded(Station station)
    }
    class Station
    class Main

    StationRegistry o-- StationListener : "Подписчики (наблюдатели)"
    StationRegistry ..> Station : "хранит"
    Main ..> StationRegistry : "создает и подписывается"
    note for StationRegistry "Издатель (Subject)"
    note for StationListener "Подписчик (Observer)"
``` 