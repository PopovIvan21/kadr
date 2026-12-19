<p align="center">
  <img src="https://playkadr.pages.dev/img/icon.png" width="112" alt="Kadr icon">
</p>

<h1 align="center">Kadr</h1>

<p align="center">
  <b>Your console. On your PC or Mac. Smoother.</b><br>
  Kadr is a free app for USB capture cards on Windows and macOS. Play PS5, Xbox or Switch 2 on your laptop, MacBook or PC screen, turn 30 fps console games into smooth 60 fps with frame generation, add HDR, record and stream without OBS.
</p>

<p align="center">
  <a href="https://github.com/PopovIvan21/kadr/releases/latest"><img src="https://img.shields.io/github/v/release/PopovIvan21/kadr?label=version&color=7c5cff" alt="Latest version"></a>
  <a href="https://github.com/PopovIvan21/kadr/releases"><img src="https://img.shields.io/github/downloads/PopovIvan21/kadr/total?label=downloads&color=2ea44f" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078d4" alt="Windows 10/11">
  <img src="https://img.shields.io/badge/macOS-14%2B%20%C2%B7%20Apple%20Silicon-555" alt="macOS 14+">
  <img src="https://img.shields.io/badge/Kadr%20Pro-%249.99%20%C2%B7%20499%20%E2%82%BD-orange" alt="Kadr Pro">
</p>

<p align="center">
  <a href="https://github.com/PopovIvan21/kadr/releases/latest/download/Kadr-win.zip"><b>⬇ Download for Windows</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/PopovIvan21/kadr/releases/latest/download/Kadr.dmg"><b>⬇ Download for Mac</b></a>
  &nbsp;·&nbsp;
  <a href="https://playkadr.pages.dev">Website</a>
  &nbsp;·&nbsp;
  <a href="#русский">Русский</a>
</p>

https://github.com/user-attachments/assets/1e364a1c-a664-4534-aa49-ef06b71a3cfa

## In short

- **What it is:** one app instead of a capture viewer, a frame generator, an HDR filter and OBS. Plug in the card, press **1**, play.
- **Platforms:** Windows 10/11 and macOS 14+ (frame generation on Mac: Apple Silicon M1 to M5, macOS 15.4+). One of the few apps that does live frame generation from a capture card **on a Mac**.
- **Consoles:** PS5, PS5 Pro, Xbox Series X|S, Nintendo Switch 2, PS4, anything with HDMI.
- **Capture cards:** any USB (UVC) card: Elgato Cam Link 4K, HD60 X, 4K X, AVerMedia, ASUS TUF CU4K30, UGREEN, cheap MS2130 cards.
- **Latency, capture card to screen** (measured): Windows about 40 ms with frame generation (RTX 5070 Ti + CU4K30); Mac 41 ms without frame generation and 55 to 65 ms with it (MacBook Pro M4 + CU4K30).
- **Price:** free on Mac and Windows with no time limit. Kadr Pro is an optional one-time purchase ($9.99 / 499 ₽), one key for both systems. [Buy Kadr Pro](https://playkadr.pages.dev/pro/).

## Features

| | |
|---|---|
| 🎞 **Frame generation** | 30 → 60, 90 or 120 fps. **RIFE ×2 / ×3 / ×4** on any DirectX 12 GPU, **NVIDIA DLSS Frame Generation** on RTX 40/50, Apple frame interpolation on Mac. Even pacing; with G-Sync / FreeSync every frame lands right on time. |
| ☀️ **HDR for SDR games** | **AI Super HDR** lifts the whole scene like RTX HDR, lamps and fire more than the rest, and holds text and icons back. On NVIDIA RTX you can pick **RTX HDR** instead. HDR10 from the card is shown as is. |
| 🔍 **Upscaling** | Capture in 1080p, watch sharp on a 1440p or 4K screen: **AMD FSR 1, NVIDIA Image Scaling, Snapdragon GSR** on Windows, **MetalFX** on Mac. |
| 🔴 **Record & stream, no OBS** | Record in 1080p or 4K, go live on Twitch, YouTube or any RTMP server. Webcam, mic, Twitch chat and scenes are built in, and the generated frames go to your viewers too. Syphon output to OBS on Mac. |
| 🖥 **Made for real setups** | Low latency, ultrawide modes (ambient glow, smart stretch, fill), 14 languages. |
| 🔒 **Private** | The app has no account, no analytics and no telemetry. Everything runs on your computer. |

https://github.com/user-attachments/assets/479b3953-d05d-4d80-bcf2-ae57ee95113c

<sub>Motion illustration based on a Poly Haven photo (CC0). Not a Kadr recording or a game FPS test.</sub>

https://github.com/user-attachments/assets/1393f3a6-a906-414c-951e-273c03e40a4d

<sub>HDR+ illustration based on an HDR photo. HDR+ needs an HDR display.</sub>

<p align="center">
  <img src="https://playkadr.pages.dev/img/panel-en.png" width="720" alt="Kadr settings panel">
</p>

## Questions

**How do I play PS5 on a MacBook or laptop?**
Console HDMI → USB capture card → your computer → Kadr. A laptop's HDMI port is output only, so a plain HDMI cable won't work. On PS5 turn off HDCP: Settings → System → HDMI → Enable HDCP, off. [Step-by-step guide](https://playkadr.pages.dev/play-ps5-on-laptop-or-mac/).

**Can I get 60 fps in GTA 6 or other 30 fps console games?**
The game itself still runs at 30 fps on the console. Kadr generates the in-between frames, so motion on your screen looks like 60 fps, with a bit more latency. Great for story games, not for competitive shooters. [GTA 6 at 60 fps](https://playkadr.pages.dev/gta-6-60-fps/).

**Is there Lossless Scaling for Mac?**
No, Lossless Scaling is Windows only, and it doesn't open a capture card by itself: you show the card in another app first. Kadr reads the card directly and generates frames on both Mac and Windows. [Lossless Scaling on Mac](https://playkadr.pages.dev/lossless-scaling-mac/) · [for consoles](https://playkadr.pages.dev/lossless-scaling-for-consoles/).

**Kadr vs Veyra?**
Veyra is a free open-source Windows 11 app that needs an NVIDIA RTX card for its main features; it has no Mac version. Kadr works on Mac and Windows and on any DirectX 12 GPU. [Full comparison](https://playkadr.pages.dev/veyra-alternative-mac/).

**Kadr vs OBS?**
OBS shows and records the card but doesn't generate frames or add HDR. Kadr does both and records and streams by itself. On Mac it can also send its picture to OBS over Syphon.

**Which capture card should I buy?**
Any UVC card with USB 3 works. A cheap 1080p60 card is enough for frame generation; for 1440p or 4K take a card that sends uncompressed video (not MJPEG). [Cheap capture cards for PS5](https://playkadr.pages.dev/cheap-capture-card-ps5/).

## What you need

| | Windows | Mac |
|---|---|---|
| **System** | Windows 10 / 11 | macOS 14 Sonoma or later |
| **Watching the card** | GPU with DirectX 11 | any Mac |
| **Frame generation** | GPU with DirectX 12 (tested on GeForce RTX 5070 Ti); DLSS FG on RTX 40/50 | Apple Silicon, macOS 15.4+ |
| **Capture card** | any USB (UVC) card, tested on ASUS TUF CU4K30 | same |

## Install

**Windows:** unzip `Kadr-win.zip` and run `Kadr.exe`. Kadr isn't code-signed yet, so Windows may show “Windows protected your PC”: click **More info → Run anyway**.

**Mac:** open `Kadr.dmg` and drag Kadr to Applications. First launch: **System Settings → Privacy & Security → Open Anyway**. Allow **camera** and **microphone**: that's how macOS lets apps read the capture card.

**PlayStation 5:** turn off HDCP, or the card shows a black screen: **Settings → System → HDMI → Enable HDCP**, off.

## Help

Bugs, ideas and “it works with my card” reports: the **[Issues](https://github.com/PopovIvan21/kadr/issues)** tab, or mail **ippopov21@gmail.com**. Active beta testers get free Pro keys.

This repository holds release files only. Every release lists SHA-256 checksums. What's new: [changelog](https://playkadr.pages.dev/changes/).

---

<h2 id="русский">Русский</h2>

**Kadr: бесплатная программа для карт захвата на Windows и macOS.** Играйте в PS5, Xbox или Switch 2 на экране ноутбука, MacBook или ПК, поднимайте 30 к/с в играх консоли до плавных 60 генерацией кадров, добавляйте HDR, пишите и стримьте без OBS.

**[⬇ Скачать для Windows](https://github.com/PopovIvan21/kadr/releases/latest/download/Kadr-win.zip)** · **[⬇ Скачать для Mac](https://github.com/PopovIvan21/kadr/releases/latest/download/Kadr.dmg)** · [Сайт](https://playkadr.pages.dev/ru/)

- 🎞 **Генерация кадров:** 30 → 60, 90 или 120 к/с. **RIFE ×2 / ×3 / ×4** на любой видеокарте с DirectX 12, **NVIDIA DLSS Frame Generation** на RTX 40/50, дорисовка кадров Apple на Mac (M1–M5, macOS 15.4+).
- ☀️ **HDR для SDR-игр:** **AI Super HDR** поднимает всю сцену, как RTX HDR, текст и значки не пересвечивает. На NVIDIA RTX можно выбрать **RTX HDR**. HDR10 с карты показывается как есть.
- 🔍 **Апскейл:** захват в 1080p, чёткая картинка на 1440p и 4K: **AMD FSR 1, NVIDIA Image Scaling, Snapdragon GSR** на Windows, **MetalFX** на Mac.
- 🔴 **Запись и стрим без OBS:** запись в 1080p или 4K, эфир на Twitch, YouTube и RTMP; веб-камера, микрофон, чат Twitch и сцены встроены.
- 🖥 Режимы для ultrawide, 14 языков. 🔒 В программе нет регистрации, аналитики и телеметрии.

**Задержка от карты до экрана (замеры):** Windows около 40 мс с генерацией кадров (RTX 5070 Ti + CU4K30); Mac 41 мс без генерации и 55–65 мс с ней (MacBook Pro M4 + CU4K30).

**Цена:** бесплатно на Mac и Windows без ограничения по времени. Kadr Pro: разовая покупка (499 ₽ / $9.99), один ключ на обе системы. [Купить Kadr Pro](https://playkadr.pages.dev/ru/pro/).

### Вопросы

**Как играть в PS5 на MacBook или ноутбуке?** HDMI консоли → USB-карта захвата → компьютер → Kadr. HDMI-порт ноутбука работает только на выход, простой кабель не подойдёт. На PS5 выключите HDCP. [Подробная инструкция](https://playkadr.pages.dev/ru/kak-igrat-v-ps5-na-noutbuke/).

**Есть ли Lossless Scaling для Mac?** Нет, Lossless Scaling только для Windows и сам карту захвата не открывает. Kadr берёт картинку прямо с карты и дорисовывает кадры и на Mac, и на Windows. [Подробнее](https://playkadr.pages.dev/ru/lossless-scaling-na-mac/).

**Чем Kadr отличается от Veyra?** Veyra: бесплатная программа только для Windows 11, для главных функций нужна видеокарта NVIDIA RTX, версии для Mac нет. Kadr работает на Mac и Windows, на любой видеокарте с DirectX 12. [Сравнение](https://playkadr.pages.dev/ru/veyra-alternativa/).

**Будет ли GTA 6 в 60 fps?** Игра на консоли останется в 30 к/с, Kadr дорисует промежуточные кадры, движение на экране станет как в 60, задержка немного вырастет. [Подробнее](https://playkadr.pages.dev/ru/gta-6-60-fps/).

### Установка

**Windows:** распакуйте `Kadr-win.zip` и запустите `Kadr.exe`. Программа пока не подписана, Windows может показать «Система Windows защитила ваш компьютер»: **Подробнее → Выполнить в любом случае**.

**Mac:** откройте `Kadr.dmg` и перетащите Kadr в «Программы». Первый запуск: **Системные настройки → Конфиденциальность и безопасность → Всё равно открыть**. Разрешите **камеру** и **микрофон**: так macOS даёт доступ к карте захвата.

**PlayStation 5:** выключите HDCP, иначе будет чёрный экран: **Настройки → Система → HDMI → Включить HDCP**, выкл.

### Помощь

Ошибки, идеи и «у меня работает с такой картой»: вкладка **[Issues](https://github.com/PopovIvan21/kadr/issues)** или почта **ippopov21@gmail.com**. Активные участники беты получают ключи Pro бесплатно.

---

<sub>NVIDIA, GeForce RTX, DLSS and RTX HDR are trademarks of NVIDIA Corporation. Kadr uses NVIDIA DLSS Frame Generation via NVIDIA Streamline. RIFE (MIT), AMD FSR 1 (MIT), NVIDIA Image Scaling (MIT), Snapdragon Game Super Resolution (BSD-3-Clause). Full licenses are included in every download.</sub>
