# - Основные понятия
# - Язык Java и JVM
## - Core Java: Типы данных, память и конструкции языка
### - Примитивные и ссылочные типы, модель памяти, передача параметров (Pass-by-Value) и специфика embedded/high-performance
### - Классы-обертки (Autoboxing/Unboxing, кэширование), приведение типов, побитовые операции и точная арифметика (IEEE 754, BigDecimal)
### - Внутреннее устройство строк (String, Compact Strings, String Pool), кодировки (UTF-16) и оптимизация конкатенации
### - Базовый класс Object (equals/hashCode, Cleaner, мониторы), Records, запечатанные классы (Sealed) и эволюция интерфейсов
### - Обобщения (Generics, Type Erasure, PECS) и архитектура загрузки классов (ClassLoader, жизненный цикл, Metaspace)
## - Исключения (Checked vs Unchecked), try-with-resources и влияние обработки ошибок на производительность
## - Модульная система (JPMS), Reflection API и современные механизмы (MethodHandles, VarHandles)
## - Стандартная библиотека и функциональное программирование
### - Collections Framework: внутреннее устройство List, Set, Queue, Map (HashMap, TreeMap, алгоритмическая сложность и коллизии)
### - Функциональные интерфейсы, лямбда-выражения (invokedynamic) и ссылки на методы (Method References)
### - Stream API: промежуточные и терминальные операции, ленивые вычисления, Collectors и параллельные стримы
## - Работа с датой и временем (java.time API), Optional и Pattern Matching (в instanceof и switch)
## - Многопоточность и асинхронность (Concurrency)
### - Базовые потоки (Thread, Runnable, Callable), жизненный цикл, состояния и прерывание (Interruption)
### - Высокоуровневая синхронизация: ReentrantLock, ReadWriteLock, StampedLock и примитивы (Semaphore, CountDownLatch, CyclicBarrier)
### - Атомарные операции (CAS, проблема ABA, LongAdder) и потокобезопасные коллекции (ConcurrentHashMap, CopyOnWriteArrayList, BlockingQueue)
### - Пулы потоков (ExecutorService, ThreadPoolExecutor, ForkJoinPool) и асинхронные вычисления (CompletableFuture)
### - Project Loom: виртуальные потоки (Virtual Threads), их планирование (Carrier Threads) и Structured Concurrency
## - Ввод-вывод (I/O, NIO) и работа с сетью
### - Классический блокирующий I/O: потоки байтов и символов, декораторы и буферизация
### - Неблокирующий NIO и NIO.2: каналы (Channels), буферы (ByteBuffer, Direct Memory), селекторы и мультиплексирование
### - Сериализация (стандартная и внешние форматы) и Foreign Function & Memory API (Project Panama — замена JNI и Unsafe)
## - Внутреннее устройство JVM
### - Области памяти (Runtime Data Areas): JVM Stack, Heap, Metaspace, Code Cache, Off-Heap и структура объекта (Object Header, Compressed OOPs)
### - Сборка мусора (Garbage Collection): GC Roots, поколения, классические (G1, Parallel) и Low-Latency сборщики (ZGC, Shenandoah)
### - Механизм исполнения и JIT-компиляция: интерпретатор, Tiered Compilation (C1/C2, Graal) и оптимизации (Inlining, Escape Analysis, SIMD)
### - Модель памяти Java (Java Memory Model): кэши CPU, Happens-Before, семантика volatile/final/synchronized и барьеры памяти
### - Будущее платформы (Project Valhalla: Value Types) и инструменты диагностики (JFR, JCMD, анализ дампов памяти и потоков)
# - Алгоритмы и структуры данных
# - Системное проектирование и архитектура
# - Безопасность
# - Веб-разработка и Spring Ecosystem
# - Базы данных
# - Инфраструктура и DevOps
# - Асинхронная обработка и messaging (Kafka, RabbitMQ, Artemis и прочее)
# - Тестирование
# - Observability and Monitoring
# - Инструменты разработки
# - AI агенты в разработке
# - Оптимизация бизнес процессов (bpmn и т.д.)
# - Операционный менеджмент