# K2 Radio Kiosk — Hermitage FM

**Пакет:** `com.al.k2hermitage` · **minSdk 21 / targetSdk 34** · **Собрано:** 2026-11-19 (v1), 2026-12-30 (v1.1)

> **AI-generated / Сгенерировано ИИ** — приложение написано, собрано и проверено
> ИИ-агентом (Hermes Agent, LLM **Qwen3.8-27B-Uncensored-Q4_K_M**) на реальном
> телевизоре. Ручных правок кода не было.
> **Стенд проверки:** Xiaomi MiTV-MZTU1 (торговое имя: «55" Телевизор Xiaomi TV A 55 2026 4K Ultra HD»), Android TV 14.
> / *AI-generated — the app was written, built and verified by an AI agent
> (Hermes Agent, LLM **Qwen3.8-27B-Uncensored-Q4_K_M**) on a real TV; no manual code
> edits. Tested on: Xiaomi MiTV-MZTU1 (trade name: 55" Xiaomi TV A 55 2026 4K Ultra HD),
> Android TV 14.*

## Русский

Одноэкранное «киоск»-приложение для Android TV: название станции и одна большая
кнопка play/pause — чтобы радио включалось одним нажатием на пульте.

**Станция:** Hermitage FM, стрим
`https://hermitage.hostingradio.ru/hermitage128.mp3` (MP3, 128 кбит/с).

### Поведение
- автозапуск воспроизведения при открытии приложения;
- пауза **не** рвёт сеть (`MediaPlayer.pause()`) — возобновление мгновенное;
- автопереподключение при обрыве: до 8 попыток с интервалом 1.5 с;
- audio focus: если поверх запустилось другое аудио/видео — станция ставится на
  паузу; при возврате в приложение — возобновляется;
- нюанс Xiaomi TV: после потери фокуса и повторного запроса колбэк
  `AUDIOFOCUS_GAIN` может **не** доставиться — поэтому при возвращении в экран
  приложение принудительно запускает воспроизведение в `onResume`
  (проверено на железе 2026-11-19).

### UI и пульт
- тёмная тема, название станции (40 sp), статус: «Соединение…» / «В эфире» /
  «Пауза» / «Переподключение…» / «Ошибка — нажмите ещё раз» (интерфейс на русском);
- круглая кнопка 160 dp, подсветка акцентным цветом при фокусе;
- пульт: OK/ENTER на кнопке — play/pause.

### Примечания по стриму (проверено 2026-11-19)
- `hermitage.hostingradio.ru` резолвится в несколько CDN-краёв (round-robin);
  скорость зависит от выбранного края. Если «тормозит» — достаточно
  переподключиться (закрыть/открыть приложение);
- сервер станции режет TCP-сессию примерно раз в 5 минут — приложение
  переподключается незаметно.

### Установка
```bash
adb push dist/hermitage-v1.apk /data/local/tmp/hermitage.apk
adb shell pm install -r /data/local/tmp/hermitage.apk
```

### Сборка
Тулчейн: build-tools r34 (aapt, d8, zipalign, apksigner) + `android.jar` API 34,
JDK 17. Цепочка:
`aapt package → javac → d8 (classes.dex в корень APK) → zipalign → apksigner`.
Кейстр: `build/ks.jks` (store/key password: `android`, alias: `k2`) — одна
подпись позволяет обновлять приложение без переустановки.
`resources.arsc` упаковывается без сжатия (требование API 30+).
Готовый APK: `dist/hermitage-v1.apk` (подписан, выровнен, `apksigner verify` — чисто).

### История версий
- **v1.1 (2026-12-30):** иконка приложения — официальный логотип «Радио Эрмитаж
  90,1 FM» (квартальный PNG для всех плотностей mipmap mdpi–xxxhdpi). Функциональность
  не изменилась; подпись та же, обновление ставится поверх v1 без переустановки.
- **v1 (2026-11-19):** первый релиз.

---

## English

A single-screen "kiosk" player for Android TV: the station name and one big
play/pause button, so the radio starts with a single remote press.

**Station:** Hermitage FM, stream
`https://hermitage.hostingradio.ru/hermitage128.mp3` (MP3, 128 kbps).

### Behaviour
- starts playing automatically when launched;
- pause does **not** drop the network connection (`MediaPlayer.pause()`) —
  resuming is instant;
- auto-reconnect on stream drop: up to 8 retries, 1.5 s apart;
- audio focus: if another audio/video app takes focus, the station pauses; it
  resumes when this app comes back to the front;
- Xiaomi TV quirk: after losing audio focus and re-requesting it, the
  `AUDIOFOCUS_GAIN` callback may **not** be redelivered — so `onResume`
  force-starts playback when returning to the app (verified on device,
  2026-11-19).

### UI & remote
- dark theme; station title (40 sp); status line: "Соединение…" / "В эфире" /
  "Пауза" / "Переподключение…" / "Ошибка — нажмите ещё раз" (UI is in Russian);
- 160 dp round button, accent highlight on focus;
- remote: OK/ENTER on the button toggles play/pause.

### Stream notes (verified 2026-11-19)
- `hermitage.hostingradio.ru` resolves to several CDN edges (round-robin);
  throughput depends on the edge picked. If it lags, just restart the app;
- the station's server cuts TCP sessions roughly every 5 minutes — the app
  reconnects seamlessly.

### Install
```bash
adb push dist/hermitage-v1.apk /data/local/tmp/hermitage.apk
adb shell pm install -r /data/local/tmp/hermitage.apk
```

### Build
Toolchain: build-tools r34 (aapt, d8, zipalign, apksigner) + `android.jar`
API 34, JDK 17. Pipeline:
`aapt package → javac → d8 (classes.dex at APK root) → zipalign → apksigner`.
Keystore: `build/ks.jks` (store/key password: `android`, alias: `k2`) — one
signing key lets you update the app without reinstalling.
`resources.arsc` is stored uncompressed (required for API 30+).
Prebuilt APK: `dist/hermitage-v1.apk` (signed, aligned, `apksigner verify` clean).

### Version history
- **v1.1 (2026-12-30):** app icon — the official «Радио Эрмитаж 90,1 FM» logo
  (square PNGs for all mipmap densities mdpi–xxxhdpi). No functional changes;
  same signing key, so the update installs over v1 without a reinstall.
- **v1 (2026-11-19):** first release.
