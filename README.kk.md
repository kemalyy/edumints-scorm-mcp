# edumints SCORM MCP

[![License: MIT](https://img.shields.io/github/license/kemalyy/edumints-scorm-mcp)](LICENSE)
[![Release](https://img.shields.io/github/v/release/kemalyy/edumints-scorm-mcp)](https://github.com/kemalyy/edumints-scorm-mcp/releases)
[![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-blue)](pyproject.toml)
[![MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP-6E56CF)](https://modelcontextprotocol.io)

## Тірі демолар

Төрт толық курс — төрт деңгей, төрт визуалды бірегейлік — толығымен осы сервермен құрылған және тірі
деплойдан ұсынылады. **Іске қосу үшін кез келген скриншотты басыңыз.**

| [Be a Password Hero!](https://scorm.edumints.com/demo/password-hero) | [Spot the Phish](https://scorm.edumints.com/demo/spot-the-phish) | [The Ad Hominem Argument](https://scorm.edumints.com/demo/ad-hominem) | [Grafik Dedektifi](https://scorm.edumints.com/demo/grafik-dedektifi) |
|:---:|:---:|:---:|:---:|
| [![Password Hero демосы](docs/assets/demo-password-hero.png)](https://scorm.edumints.com/demo/password-hero) | [![Spot the Phish демосы](docs/assets/demo-spot-the-phish.png)](https://scorm.edumints.com/demo/spot-the-phish) | [![Ad Hominem демосы](docs/assets/demo-ad-hominem.png)](https://scorm.edumints.com/demo/ad-hominem) | [![Grafik Dedektifi демосы](docs/assets/demo-grafik-dedektifi.png)](https://scorm.edumints.com/demo/grafik-dedektifi) |
| 9–13 жас · интернеттегі қауіпсіздік · `style-playful` + жеке брендинг | Корпоративтік бейімдеу · электрондық пошта қауіпсіздігі · `style-minimal` + корпоративтік брендинг | Магистратура · дәлелдеу теориясы · `style-premium` | Түрік тілі · деректерді сауаттылық · зерттеуге негізделген (5E) · дәлелге негізделген бағалау |

Әр демо: баяндау желісі, шынайы артефакт-мокап SVG-лері, жалауша-табу симуляциялары, дейін/кейін
салыстырулары, уақыт сызықтары, кейс-ойын және бейімделгіш кері байланыс — астында сұрақ
деңгейіндегі SCORM есептілігімен.

> **Интерактивті, SCORM-үйлесімді электрондық оқыту курстарын құрастыратын MCP сервері.**
> Сіз (немесе Claude сияқты ЖИ-клиент) — **автор**; бұл сервер — **құрастырушы**.
> Курсты құрылымдалған спецификация ретінде сипаттаңыз — сервер тексеріп, рендерлеп, кез келген
> LMS-те (Moodle, SCORM Cloud, …) жұмыс істейтін **дербес SCORM zip** етіп бумалайды.

**🌐 Тілдер:** [English](README.md) · [Türkçe](README.tr.md) · [Español](README.es.md) · [Русский](README.ru.md) · [简体中文](README.zh-CN.md) · [Azərbaycanca](README.az.md) · [Қазақша](README.kk.md) · [Кыргызча](README.ky.md)

Ашық бастапқы код, **[edumints.com](https://edumints.com)** платформасы әзірлеген. **Өз
компьютеріңізде немесе серверіңізде хостинг** үшін жасалған және **үлес қосуға ашық**.

---

## Идея (басқаша тәсіл)

Электрондық оқытудың көбі ауыр үстелдік құралдармен қолмен жасалады. Мұнда **ЖИ-клиент курсты
сипаттайды** (мақсаттар, экрандар, тесттер, тармақталу, медиа) — [Model Context Protocol](https://modelcontextprotocol.io)
арқылы, ал сервер ең қиынын істейді: тексеру, премиум тема, қолжетімді HTML рендеринг, SCORM runtime
көпірі және бумалау. Нәтиже — стандарттарға сай SCORM бумасы, провайдерге тәуелділіксіз.

**Автор = MCP клиенті · Құрастырушы = бұл сервер.**

![Кірістірілген слайд-сахна ойнатқышы render еткен викторина экраны](docs/assets/screenshot-player.png)

## Мүмкіндіктер

- **Композиция жүйесі** — әр жаңа курс (`composition: "auto"`) барлық 31 экран түрінде саналы фокус
  нүктесін, екпін иерархиясын (E1–E5) және үштен бір ережесі мен Z/F көз ағынына сай симметриялы/асимметриялы
  орналасуды алады; сервер курс жасалып жатқанда маңызды шешімдерді сұрайды. Бар курстар өзгермейді.
- **31 экран түрі** — тақырып, мазмұн, көп таңдау, дұрыс/бұрыс, бос орынды толтыру, сүйреп апару,
  hotspot, тармақталатын сценарий, аккордеон, қойындылар, карточкалар, сәйкестендіру, сұрыптау,
  уақыт сызығы, lottie, **басқарылатын бағдарлама симуляциясы**, video, қорытынды,
  **шешім сценарийі**, **термин жарысы**, **қашу бөлмесі**, **таңбаланған диаграмма**,
  **деректер графигі**, **суреттерді салыстыру**, **нәтижелерді егжей-тегжейлі көрсету**,
  **сауалнама / рефлексия**, **құрастырмалы ойын**, **бейімделгіш практика**.
- **Құрастырмалы ойын қозғалтқышы** — **`game`** экраны механика примитивтерін (ұпай/жан/таймер/кеңес) +
  декларативті `when оқиға if шарт then әрекет` ережелерін + тармақталатын түйіндерді құрастырады;
  **`adaptive_practice`** экраны құзыреттілікті (Elo немесе Bayesian Knowledge Tracing) бағалап,
  қиындықты оқушыға бейімдейді. Опционалды **xAPI** телеметриясы (cmi5: ішінара — launch анықтау), **анти-slop сапа қақпасы**
  (`lint_course`) және ойын қолжетімділігі (WCAG 2.2.1). Барлығы детерминді — серверде LLM жоқ. Қараңыз:
  `docs/GAME-ECD.md`, `docs/GAME-ADAPTIVE.md`.
- **Слайд-сахна ойнатқышы** — кез келген экранға масштабталатын тұрақты 16:9 сахна, ойнату панелі
  (ойнату/іздеу/субтитр/мәзір/қайталау) және дыбыстаумен синхронды **уақыт сызығы бойынша көрсету**.
  Бөлімдерге топталған мәзір. Реттелетін сахна өлшемі; толық бейімделгіш/мобильді; ендірілген SVG
  белгішелер (эмодзи жоқ).
- **Логика және ойынтехникасы** — айнымалылар/күй, шартты көріну, тармақталу, ұпай мен таймер HUD-ы.
- **Бағалау** — мақсатқа сай сұрақтар, дұрыс/бұрыс үшін кері байланыс, SCORM-ға жазылатын балл.
- **Медиа** — MCP-аралық қабылдау (аудио/сурет/видеоны өз MCP-леріңізден әкеліңіз → `add_asset`),
  ffmpeg өңдеу, **бағдарламалық motion-graphic/деректер визуализациясы видеосы** (HyperFrames) және
  жылдам дыбыстау үшін ендірілген **түрік TTS** (Piper, офлайн).
- **Тема және қолжетімділік** — ашық/бейтарап/жоғары контраст пресеттер, бренд токендері, WCAG-ге
  бағдарланған, `prefers-reduced-motion` қолдауы.
- **SCORM 1.2 және 2004**, детерминделген бумалау, шығын шектеулері, опт-ин/жалқау ауыр функциялар
  (курс пайдаланбаса жүктелмейді).

## Жылдам бастау (өзіңіз хостинг)

### Docker (ұсынылады)
```bash
git clone https://github.com/kemalyy/edumints-scorm-mcp.git
cd edumints-scorm-mcp
docker build -t edumints-scorm-mcp .
docker run -p 8000:8000 -v "$PWD/data:/data" edumints-scorm-mcp
# MCP нүктесі: http://localhost:8000/mcp   ·   денсаулық: http://localhost:8000/health
```
Имидж барлық қосымша функциялар үшін қажеттінің бәрін қамтиды (ffmpeg, видео үшін Node + HyperFrames,
TTS үшін Piper + түрік даусы).

### Жергілікті (Python)
```bash
python -m venv .venv && source .venv/bin/activate
pip install ".[tts]"          # ".[tts]" офлайн түрік TTS-ін (Piper) қосады; қажет болмаса алып тастаңыз
python server.py              # MCP-ді HTTP арқылы ұсынады
```
Видео жасау үшін Node 22+ және HyperFrames (`npm i -g hyperframes`) + ffmpeg орнатыңыз.

### Конфигурация
`.env.example`-ті көшіріп баптаңыз (деректер қалтасы, квоталар, базалық URL, TTL). Барлық параметрлер
файлда. Жергілікті іске қосу үшін құпия деректер қажет емес.

## ЖИ-клиентті қосу

Кез келген MCP клиентін `http://<хост>:8000/mcp` мекенжайына бағыттаңыз:
- **Claude** (десктоп/веб/Code) — коннектор / MCP сервер ретінде қосыңыз.
- **Antigravity** және басқа MCP клиенттер — сол нүкте (HTTP/Streamable).

Содан кейін сұраңыз: *«X тақырыбында тесті мен қорытындысы бар 6 минуттық интерактивті курс жаса.»*
Клиент төмендегі құралдарды шақырады; сіз жүктеуге болатын SCORM zip аласыз.

> **Авторлық skill-мен** бірге жұмыс істейді (осы сервермен сапалы курс жасауды ЖИ-клиентке үйрететін
> Claude Agent Skill): https://github.com/kemalyy/edumints-scorm-skill

## Мысал

Курс бір ғана `build_from_spec` шақыруымен жасалады (бұл — `examples/small.json`, қысқартылған):

```json
{
  "title": "Intro to SCORM",
  "scorm_version": "1.2",
  "language": "en",
  "tracking": { "completion_rule": "viewed_all_and_passed", "passing_score": 50 },
  "screens": [
    { "type": "title_slide", "id": "t1", "title": "Intro to SCORM", "subtitle": "Core concepts in 5 minutes" },
    { "type": "content_slide", "id": "c1", "title": "What is SCORM?", "body_html": "<p><strong>SCORM</strong> lets e-learning content talk to an LMS.</p>" },
    { "type": "mcq", "id": "q1", "title": "Mini quiz", "prompt_html": "<p>What is SCORM for?</p>",
      "options": [
        { "id": "a", "text_html": "Content–LMS communication", "correct": true },
        { "id": "b", "text_html": "Video editing" }
      ], "points": 10 },
    { "type": "summary", "id": "s1", "title": "Well done", "body_html": "<p>You learned the basics.</p>" }
  ]
}
```

```
build_from_spec(spec) → { project_id, screens: 4, warnings: [] }
build_package(project_id) → downloadable SCORM zip
                              ├─ imsmanifest.xml
                              ├─ index.html          (self-contained player + runtime)
                              └─ assets/
```

Толық жұмыс істейтін спецификациялар [`examples/`](examples/) ішінде (ойындар, тармақталу, тақырыптық және көптілді курстар).

## Негізгі құралдар (MCP)

| Құрал | Мақсаты |
|---|---|
| `build_from_spec` | Бір JSON спецификация → тексерілген жоба + бумаланған SCORM zip (негізгі жол) |
| `create_project` / `add_screen` / `update_screen` / … | Ұсақ, қадамдық өңдеу |
| `set_theme` / `set_tracking` | Тема + аяқтау/бағалау ережелері |
| `add_asset` | Аудио/сурет/видео қабылдау (data-URI немесе https, SSRF-қорғалған) |
| `synthesize_speech` | Ендірілген түрік дыбыстауы (Piper, офлайн) → аудио ресурс |
| `make_video_from_image_audio` / `render_motion_video` / `render_screen_video` | Видео (ffmpeg / HyperFrames) |
| `preview` / `validate_package` / `build_package` | Алдын ала қарау, тексеру, SCORM zip жүктеу |

## Архитектура

```
MCP клиенті (автор)  ──►  scorm-mcp (құрастырушы)
                          ├─ core/        модельдер (Pydantic), бумалау, сақтау
                          ├─ components/  HTML рендерер + runtime қозғалтқышы + видео компиляторы
                          ├─ auth/        API-кілт + OAuth, SSRF қорғаныс
                          ├─ themes/      дизайн токендері / пресеттер
                          ├─ runtime/     ендірілген SCORM runtime (scorm-again, MIT)
                          └─ server.py    FastMCP құралдары (HTTP)
```
Нәтиже: дербес `index.html` + `imsmanifest.xml` + ресурстар + SCORM runtime, zip-телген.

## Үлес қосу

Issue және PR құпталады. Код кіші, шоғырланған модульдерді, аддитивті өзгерістерді және кері
үйлесімділікті ұнатады. [CONTRIBUTING.md](CONTRIBUTING.md) қараңыз.

## Тесттер

Тесттерді `pytest` арқылы орындаңыз.

## Лицензиялар

- Бұл жоба: **MIT** — [LICENSE](LICENSE) қараңыз.
- Қамтылған үшінші тарап компоненттері (scorm-again, lottie-web): [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

**edumints.com** әзірлеген. SCORM — ADL сауда белгісі; аталған басқа өнім атаулары тиісті
иелерінің сауда белгілері (тек номинативті қолдану).


<!-- synced: d398775 -->
