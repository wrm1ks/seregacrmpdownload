# Grand Mobile APK — загрузка и проверка

Репозиторий не хранит APK в Git: файл скачивается на runner GitHub Actions и публикуется как временный artifact.

## Запуск

1. Открой вкладку **Actions**.
2. Выбери **Download and inspect Grand Mobile APK**.
3. Нажми **Run workflow** → **Run workflow**.
4. Открой завершившийся запуск и скачай artifact **grand-mobile-apk-analysis**.

Внутри artifact будут:
- `GrandMobile.apk` — файл, полученный по официально указанному в проекте URL;
- `analysis.txt` — список DEX, нативных библиотек и ABI.

Artifact хранится 3 дня. APK не устанавливается и не запускается: workflow только скачивает и проверяет ZIP/APK-структуру и CRC. Если источник недоступен или отдаёт неполный файл, запуск завершится ошибкой.
