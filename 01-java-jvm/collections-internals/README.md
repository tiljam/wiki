# Внутренности коллекций

- HashMap до дна: степень двойки, (n-1) & hash, перемешивание хэша
- Триефикация: пороги 8 / 6 / 64
- Resize: удвоение и split-логика Java 8
- ConcurrentHashMap: CAS + блокировка бакета; ловушки computeIfAbsent
- ArrayList vs LinkedList и кэш-локальность CPU
- Fail-fast итераторы и ConcurrentModificationException
- Контракт equals/hashCode и типовые поломки

---

[← Язык Java и JVM](../README.md)
