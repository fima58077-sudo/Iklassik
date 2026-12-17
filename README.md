# iklassik 📱

Неофициальный нативный клиент сайта iklassika.ru для iOS 15+ (SwiftUI, стиль Material You Expressive).

## Как собрать IPA
1. Создай репозиторий на GitHub и залей туда содержимое этой папки.
2. Открой вкладку **Actions** → **Build iklassik IPA** → **Run workflow** (или просто сделай push в main).
3. Когда сборка закончится, скачай артефакт `iklassik-ipa` — внутри `iklassik.ipa`.
4. Установи через TrollStore / Sideloadly / AltStore.

## Структура
- `project.yml` — конфиг XcodeGen (проект генерируется на CI)
- `iklassik/Network` — клиент и разбор HTML сайта
- `iklassik/Theme` — палитра и шрифты
- `iklassik/Views`, `iklassik/Components` — экраны и элементы интерфейса

Если что-то не разбирается (иконки, кнопка «Скачать»), открой **Ещё → Диагностика**, нажми «Копировать» и пришли текст — подправим парсер.
