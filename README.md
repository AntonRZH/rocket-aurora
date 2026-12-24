# ROCKET AURORA

Різдвяний ембієнт для M-VAVE FM-1 на основі [AURORA](https://github.com/andrewdamelio/aurora-fm1) Ендрю Д'Амеліо (GPL-3.0).
Christmas ambient for the M-VAVE FM-1, built on Andrew D'Amelio's AURORA.

![ROCKET AURORA](docs/rocket.png)

**Що нового / What is new**

- **Колядки й пісні.** Одинадцять сцен-пісень: «Щедрик», «Добрий вечір», «Гімн України», «Ніч яка місячна», «Цвіте терен», «Ой у лузі», «Нова радість стала», «Коляд, коляд, колядниця», «Щедрівочка щедрувала», «Ой сивая та й зозуленька», «Подоляночка». Сцена співає свою мелодію: дзвони та хор ведуть мелодію, пади йдуть за акордами пісні (гармонізація по тактах), потім 4–7 тактів машина грає сама, і пісня звучить знову: дзвони з хором, лише хор, дзвони октавою вище. Оригінальні сцени AURORA лишилися після пісень.
- **Восьмикутна зірка.** Посередині неба — зірка з двох квадратів: кожне ребро — осцилограма того, що грає синтезатор, один квадрат золотий, другий жовтогарячий. Зірка світиться з гучністю, а пік-метр спалахує її на кожному піку; вершини іскрять, у воді — відображення.
- **Сталий темп.** BPM (60–187, крок 1) не скидається при зміні сцени; ручка **PRESETS** — темп, SEL утримати + PRESETS — тоніка. Ударні й пісня йдуть від одного годинника шістнадцятих: ноти падають на долі, кожен такт пісні починає такт ударних (у 3/4 — такт на три долі).
- **KICKS.** Перша ручка сторінки DRUMS (ARP): 0 — бочки з патерну; далі від 1 до 32 бочок на такт, рівно розкладених по тридцять других, і що їх більше, то вищий тон.
- **Українською.** Назви сцен і заставка кирилицею (шрифт Terminus, SIL OFL 1.1), власна ідентичність пакета `FM-1_9380125`, тож ROCKET AURORA встановлюється поруч з AURORA, а не замість неї.

Пісні: `carols/carols.txt` (тривалості в шістнадцятих — це кроки ударних) → `python3 tools/gen_carols.py` → `firmware/src/rocket_carols.h`. Шрифти: `python3 tools/gen_uk_font.py`.
Збірка пакета: `.github/workflows/rocket.yml` (кожен пуш у main → реліз `build-N` з `rocket-aurora-1.N.fwsc`).
Сайт проєкту: https://fm1.efc.com.ua/

---

# AURORA

Ambient firmware for the M-VAVE FM-1. It plays by itself and never quite repeats: pads move through chord progressions and keep returning to a motif, bells play phrases of it, and the piece drifts through sections and keys. Underneath are a drone, wind, a huge reverb, and soft drums when you want a pulse. The screen is an aurora over a lake, and each page of controls adds its own light to it.

![AURORA running in the browser](docs/web.png)

**[Play it in your browser](https://andrewdamelio.github.io/aurora-fm1/web/dist/)** (the real firmware, no FM-1 needed) · **[The guide](https://andrewdamelio.github.io/aurora-fm1/docs/help.html)**: every page, knob and button.

