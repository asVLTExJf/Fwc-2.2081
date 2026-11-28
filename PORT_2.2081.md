# Порт на GD 2.2081 / Geode 5.11.2

Что изменено относительно оригинала (2.2091 / Geode 6.0.0):

- mod.json: geode 5.11.2, gd 2.2081, node-ids >=1.0.0
- PlayLayer::init: в 2.2081 три аргумента (level, useReplay, dontCreateObjects)
- Пути: asp::fs::Path / toStdPath() заменены на std::filesystem::path
- TextInput: убран setNumericMode (нет в Geode 5, фильтр символов остался),
  unfocus() -> defocus(), isEnabled()/isFocused() заменены на свою проверку
- Добавлен .github/workflows/build.yml (сборка Android32 + Android64)

Как собрать с телефона:
1. Залей содержимое папки в свой репозиторий на github.com
2. Вкладка Actions -> "Build Geode Mod (Android)" -> Run workflow
3. Когда закончится, скачай артефакт "Build Output" (там .geode)
4. Положи .geode в папку geode/mods на телефоне
   (обычно Android/media/com.geode.launcher/game/geode/mods)
