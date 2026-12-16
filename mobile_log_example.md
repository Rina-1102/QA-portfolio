# Пример разбора лога

Лог придуман для тренировки, приложения `com.example.player` не существует.

```
E AndroidRuntime: FATAL EXCEPTION: main
E AndroidRuntime: Process: com.example.player
E AndroidRuntime: java.lang.NullPointerException
E AndroidRuntime:     at com.example.player.TrackScreen.showCover(TrackScreen.java:42)
```

Как я его читаю:

1. `FATAL EXCEPTION` значит, что приложение упало.
2. `Process` показывает, какое именно.
3. `NullPointerException`: программа обратилась к тому, чего нет.
4. Последняя строка даёт место: экран песни, показ обложки.

Моё предположение: у песни нет обложки, а приложение этого не ждёт. Чтобы проверить, включила бы такую песню ещё раз и посмотрела, повторится ли падение.
