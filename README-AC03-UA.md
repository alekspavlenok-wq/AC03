# AC03 2.0

База Folia 26.3 build 31. У F3 бренд AC03. Для запуску потрібна Java 27.

Paperclip JAR знаходиться у folia-server/build/libs/folia-paperclip-26.3.local-SNAPSHOT.jar.
Скопіюй його як server.jar у нову папку сервера. Туди ж скопіюй ops/start-server-memory-balanced.bat і ops/get-safe-heap.ps1. Запускай BAT із Java 27 у PATH.

AC03.yml створюється при першому зверненні до конфігурації. Якщо файл ще не з'явився після запуску, створи його вручну за прикладом. Зміни застосовуються після перезапуску.

```yaml
performance:
  entity-ai-tick-interval: 1
  hopper-check-interval: 0
  hopper-transfer-amount: 0
  projectile-despawn-ticks: 0
gameplay:
  disable-mob-spawning-outside-radius: 0
```

- AI: 1 зберігає звичайну частоту, 2–4 рідше оновлює сприйняття та цілі мобів. Навігація й рух продовжують тикати.
- Hopper check: 0 використовує Spigot, додатне число задає затримку після невдалої перевірки у тиках.
- Hopper amount: 0 використовує Spigot, 1–64 задає кількість предметів за перенесення. Це змінює механіку сортувальників.
- Projectile: 0 використовує правила Folia. Додатне число обмежує час життя стріл і тризубів у тиках під час стандартного відліку despawn.
- Radius: 0 вимикає обмеження. Додатне число задає максимальну відстань у блоках для природного спавну.
- Потоки регіонів і chunk I/O налаштовуються у config/paper-global.yml. Використовуй threaded-regions.threads, chunk-system.worker-threads та chunk-system.io-threads.

Нові значення змінюють ігрову поведінку. Починай зі стандартних значень і вимірюй MSPT та профіль Spark на копії світу. Збірка пройшла компіляцію, запуск сервера й навантаження ще не перевірені. Окремого профілювання та перебудови блокувань у цій версії не виконано.
