# Диагностика production-инцидентов

- Инструменты: jps, jcmd, jstat, jmap, VisualVM
- Heap dump: снятие (в т.ч. на проде через -XX:+HeapDumpOnOutOfMemoryError), анализ в MAT
- OOMKilled в Kubernetes vs OutOfMemoryError: связка limits и -Xmx / -XX:MaxRAMPercentage
- Типы OutOfMemoryError и их причины
- Культура постмортемов инцидентов

---

[← Язык Java и JVM](../README.md)
