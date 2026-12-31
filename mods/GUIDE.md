# SoursServer · Minecraft 1.21.1 · NeoForge 21.1.268

| Папка | Где используется |
| --- | --- |
| [common](common) | Сервер и каждый игрок |
| [server](server) | Только сервер |
| [client](client) | Обязательные файлы игрока |
| [recommended](recommended) | Игрок может отключить мод |
| [backup](backup) | Проверенные резервные копии Modrinth |

Для нового мода выберите папку и **Add file → Upload files**. Сохраните изменения в main. Убедитесь, что у вас есть право на публичное распространение. При замене версии удаляйте старый JAR в том же коммите. Добавьте все необходимые зависимости.

Моды с Modrinth хранятся в modrinth.json соответствующей папки. Их удобнее редактировать через раздел «Моды» в панели администратора. Не удаляйте файлы modrinth.json даже из пустой папки. Раздел system описывает встроенные компоненты, которые обновляются вместе с платформой.

Клиент проверяет изменения при подготовке игры. Локальный сервер применяет их до запуска Java, включая штатный перезапуск. Запущенный мир не останавливается автоматически. Доступ на запись в main давайте только доверенным администраторам.

[Biome Sizes](https://www.curseforge.com/minecraft/mc-mods/biomesize/files/7541882) и [Cupboard](https://www.curseforge.com/minecraft/mc-mods/cupboard/files/8889050) создал someaddon. Amplified Nether создан [Stardust Labs](https://modrinth.com/mod/amplified-nether).
