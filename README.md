# VoiceInk Free

Бесплатная сборка [VoiceInk](https://github.com/Beingpax/VoiceInk) — open-source альтернативы SuperWhisper для macOS. Hotkey-driven voice-to-text dictation с моделью Whisper, работает офлайн.

**Без trial. Без «Buy License». Просто скачай DMG и пользуйся.**

## Установка (1 минута)

1. **Скачай DMG** из [Releases](../../releases/latest):
   `VoiceInk-free-<version>.dmg`

2. **Открой DMG → перетащи `VoiceInk.app` в `/Applications`**

3. **Сними quarantine** (раз DMG не подписан Apple Developer ID):
   ```bash
   xattr -d com.apple.quarantine /Applications/VoiceInk.app
   ```

4. **Запусти VoiceInk** через Launchpad / Spotlight

## Первая настройка (2 минуты)

При первом запуске откроется onboarding:

1. **Microphone permission** — разреши
2. **Accessibility permission** — System Settings → Privacy & Security → Accessibility → включи VoiceInk (без этого hotkey не сможет вставить текст в активное приложение)
3. **Whisper модель** — Settings → AI Models → выбери `large-v3-turbo` (~800 MB, отлично распознаёт русский) → Download (1-2 минуты)
4. **Hotkey** — Settings → Recording Shortcut → выбери удобное (рекомендую правый Shift — push-to-talk)
5. **Language** — Settings → Russian (или Auto-detect)

## Использование

- Открой любое приложение с текстовым полем (Notes, Telegram, браузер, Slack)
- **Зажми hotkey** → говори → **отпусти**
- Текст вставится в активное окно

## Системные требования

- macOS **15.0+** (Sequoia) — с версии 2.0; для macOS 14 бери [релиз v1.76](../../releases/tag/v1.76)
- Apple Silicon (M1/M2/M3/M4) — сборка arm64
- ~1 GB места (app ~80 MB + модель Whisper ~800 MB)

## Откуда это

Сборка из исходников **через `make local`** (специальная цель Makefile разработчика). Этот режим компилируется с флагом `LOCAL_BUILD`, который активирует строку `licenseState = .licensed` в `LicenseViewModel.swift`. Разработчик намеренно включил такую опцию для open-source community.

**Лицензия:** GPL v3 (как у upstream). См. [LICENSE](LICENSE).
**Source code:** https://github.com/Beingpax/VoiceInk
**Build instructions:** [BUILDING.md](BUILDING.md) — собрать самому, если не доверяешь pre-built

## Проблемы

| Симптом | Что проверить |
|---|---|
| App не открывается — «is damaged» | Сними quarantine: `xattr -d com.apple.quarantine /Applications/VoiceInk.app` |
| Hotkey не реагирует | Дай Accessibility permission |
| Распознаёт но текст не вставляется | Accessibility permission снова (после переустановки macOS может сбрасываться) |
| Просит микрофон каждый раз | Удали VoiceInk из System Settings → Privacy → Microphone и добавь заново |
| Плохо распознаёт русский | Settings → Language → принудительно Russian (не Auto) |

## Обновления

DMG обновляется при появлении новых версий upstream. Подписывайся на этот репо для уведомлений (Watch → Releases only).

Альтернатива — собирать локально:
```bash
git clone https://github.com/Beingpax/VoiceInk.git
cd VoiceInk
brew install cmake
make local
cp -R .local-build/Build/Products/Debug/VoiceInk.app /Applications/
```

## Альтернативы которые мы рассматривали

- ❌ **`brew install --cask voiceink`** — устанавливается с 7-дневным trial и «Buy License»
- ❌ **FreeWhisper** — < 500 stars, баги (cursor reset в селекторе)
- ❌ **MacWhisper free** — нет hotkey-dictation, только batch
- ❌ **Buzz** — 19k stars, но batch transcriber, не диктовщик
- ❌ **whisper-writer** — Python, год без обновлений
- ✓ **VoiceInk через `make local`** — нативный Swift, Whisper large-v3-turbo, активная разработка

## Лицензия и Source

GPL v3. Полный исходный код доступен в upstream: https://github.com/Beingpax/VoiceInk

В соответствии с требованиями GPL v3 — мы не модифицируем source, только собираем через `make local` (target предоставленный самим разработчиком для local builds).
