# SmartHome — Akıllı Ev Cihaz Yönetimi

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![OOP](https://img.shields.io/badge/Architecture-OOP-blue?style=flat)

Java ile geliştirilmiş, akıllı ev cihazlarını kalıtım (inheritance) ve çok biçimlilik (polymorphism) kullanarak terminal menüsü üzerinden yöneten nesne yönelimli konsol uygulaması.

## Özellikler

- **Cihaz Hiyerarşisi (`src/devices/`):**
  - `Device` temel sınıfı üzerinden ortak cihaz yönetimi
  - `SmartLamp`: Açma/kapama ve parlaklık seviyesi kontrolü
  - `RobotVacuum`: Pil seviyesi ve çalışma modu yönetimi
- **Terminal Menüsü (`SmartHome.java`):**
  - Yeni lamba ve robot süpürge nesneleri oluşturma
  - Cihaz adıyla arama yapma
  - Cihazları açma, kapatma ve anlık durumlarını listeleme

## Gereksinimler

- JDK (Java Development Kit)

## Derleme ve Çalıştırma

Proje kök dizininde:

```bash
javac -d out src/devices/*.java src/SmartHome.java
java -cp out SmartHome
```
