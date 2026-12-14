# edumints SCORM MCP

[![License: MIT](https://img.shields.io/github/license/kemalyy/edumints-scorm-mcp)](LICENSE)
[![Release](https://img.shields.io/github/v/release/kemalyy/edumints-scorm-mcp)](https://github.com/kemalyy/edumints-scorm-mcp/releases)
[![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-blue)](pyproject.toml)
[![MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP-6E56CF)](https://modelcontextprotocol.io)

## Жандуу демолор

Төрт толук курс — төрт деңгээл, төрт визуалдык идентификация — толугу менен ушул сервер менен курулган
жана жандуу деплойдон берилет. **Иштетүү үчүн каалаган скриншотко басыңыз.**

| [Be a Password Hero!](https://scorm.edumints.com/demo/password-hero) | [Spot the Phish](https://scorm.edumints.com/demo/spot-the-phish) | [The Ad Hominem Argument](https://scorm.edumints.com/demo/ad-hominem) | [Grafik Dedektifi](https://scorm.edumints.com/demo/grafik-dedektifi) |
|:---:|:---:|:---:|:---:|
| [![Password Hero демосу](docs/assets/demo-password-hero.png)](https://scorm.edumints.com/demo/password-hero) | [![Spot the Phish демосу](docs/assets/demo-spot-the-phish.png)](https://scorm.edumints.com/demo/spot-the-phish) | [![Ad Hominem демосу](docs/assets/demo-ad-hominem.png)](https://scorm.edumints.com/demo/ad-hominem) | [![Grafik Dedektifi демосу](docs/assets/demo-grafik-dedektifi.png)](https://scorm.edumints.com/demo/grafik-dedektifi) |
| 9–13 жаш · интернет коопсуздугу · `style-playful` + өздүк бренд | Корпоративдик адаптация · электрондук почта коопсуздугу · `style-minimal` + корпоративдик бренд | Магистратура · аргументация теориясы · `style-premium` | Түркчө · маалымат сабаттуулугу · изилдөөгө негизделген (5E) · далилге байланган баалоо |

Ар бир демо: баяндоо сабы, реалисттик артефакт-мокап SVG'лери, желек-табуу симуляциялары,
мурун/кийин салыштыруулары, убакыт сызыктары, кейс-оюн жана адаптивдүү пикир билдирүү — астында
суроо деңгээлиндеги SCORM отчеттуулугу менен.

> **Интерактивдүү, SCORM-шайкеш онлайн окуу курстарын чогултуучу MCP сервери.**
> Сиз (же Claude сыяктуу ЖИ-кардар) — **автор**; бул сервер — **чогултуучу**.
> Курсту структураланган спецификация катары сүрөттөңүз — сервер текшерет, рендерлейт жана каалаган
> LMS-те (Moodle, SCORM Cloud, …) иштеген **өз алдынча SCORM zip** катары таңгактайт.

**🌐 Тилдер:** [English](README.md) · [Türkçe](README.tr.md) · [Español](README.es.md) · [Русский](README.ru.md) · [简体中文](README.zh-CN.md) · [Azərbaycanca](README.az.md) · [Қазақша](README.kk.md) · [Кыргызча](README.ky.md)

Ачык булак, **[edumints.com](https://edumints.com)** платформасы тарабынан иштелип чыккан. **Өз
компьютериңизде же серверыңизде хостинг кылуу** үчүн ылайыкталган жана **салым кошууга ачык**.

---

## Идея (башкача мамиле)

Онлайн окутуунун көбү оор иштел столу куралдары менен кол менен курулат. Бул жерде **ЖИ-кардар курсту
сүрөттөйт** (максаттар, экрандар, тесттер, тармакталуу, медиа) — [Model Context Protocol](https://modelcontextprotocol.io)
аркылуу, ал эми сервер эң кыйынын аткарат: текшерүү, премиум тема, жеткиликтүү HTML рендеринг, SCORM
runtime көпүрөсү жана таңгактоо. Жыйынтыгы — стандарттарга шайкеш SCORM пакети, провайдерге көз
карандысыз.

**Автор = MCP кардары · Чогултуучу = бул сервер.**

![Ичине курулган слайд-сахна ойноткучу тарабынан рендер кылынган викторина экраны](docs/assets/screenshot-player.png)

## Мүмкүнчүлүктөр

- **Композиция системасы** — ар бир жаңы курс (`composition: "auto"`) бардык 31 экран түрүндө аң-сезимдүү
  фокус чекитин, басым иерархиясын (E1–E5) жана үчтөн бир эрежесине, Z/F көз агымына ылайык
  симметриялуу/асимметриялуу жайгашууну алат; сервер курс түзүлүп жатканда маанилүү чечимдерди сурайт.
  Учурдагы курстар өзгөрбөйт.
- **31 экран түрү** — аталыш, мазмун, көп тандоо, туура/туура эмес, бош орунду толтуруу, сүйрөп коюу,
  hotspot, тармакталган сценарий, аккордеон, өтмөктөр, карточкалар, дал келтирүү, иреттөө, убакыт
  сызыгы, lottie, **жетектелген программа симуляциясы**, video, корутунду, **чечим сценарийи**,
  **терминдер жарышы**, **кутулуу бөлмөсү**, **белгиленген диаграмма**, **маалымат графиги**,
  **сүрөттөрдү салыштыруу**, **жыйынтыктарды деталдаштыруу**, **сурамжылоо / рефлексия**,
  **курамдык оюн**, **адаптивдик практика**.
- **Курамдык оюн кыймылдаткычы** — **`game`** экраны механика примитивдерин (упай/жан/таймер/кеңеш) +
  декларативдик `when окуя if шарт then аракет` эрежелерин + тармакталган түйүндөрдү курайт;
  **`adaptive_practice`** экраны компетенцияны (Elo же Bayesian Knowledge Tracing) баалап, татаалдыкты
  окуучуга калибрлейт. Опциялык **xAPI** телеметрия (cmi5: жарым-жартылай — launch аныктоо), **анти-slop сапат дарбазасы** (`lint_course`)
  жана оюн жеткиликтүүлүгү (WCAG 2.2.1). Баары детерминдүү — серверде LLM жок. Караңыз:
  `docs/GAME-ECD.md`, `docs/GAME-ADAPTIVE.md`.
- **Слайд-сахна ойноткучу** — каалаган экранга масштабталган туруктуу 16:9 сахна, ойнотуу панели
  (ойнотуу/издөө/субтитр/меню/кайталоо) жана үндөө менен синхрондуу **убакыт сызыгы боюнча көрсөтүү**.
  Бөлүмдөргө топтоштурулган меню. Жөнгө салынуучу сахна өлчөмү; толук ыкчам/мобилдик; камтылган SVG
  белгичелер (эмодзи жок).
- **Логика жана оюндаштыруу** — өзгөрмөлөр/абал, шарттуу көрүнүү, тармакталуу, упай жана таймер HUD-у.
- **Баалоо** — максатка ылайык суроолор, туура/туура эмес үчүн кайтарым байланыш, SCORM-го жазылган упай.
- **Медиа** — MCP-аралык кабыл алуу (аудио/сүрөт/видеону өз MCP-лериңизден алып келиңиз → `add_asset`),
  ffmpeg иштетүү, **программалык motion-graphic/маалымат визуализациясы видеосу** (HyperFrames) жана
  ылдам үндөө үчүн камтылган **түрк TTS** (Piper, оффлайн).
- **Тема жана жеткиликтүүлүк** — ачык/нейтралдуу/жогорку контраст пресеттер, бренд токендери, WCAG-ге
  багытталган, `prefers-reduced-motion` колдоосу.
- **SCORM 1.2 жана 2004**, детерминделген таңгактоо, чыгым чектөөлөрү, опт-ин/жалкоо оор функциялар
  (курс колдонбосо жүктөлбөйт).

## Тез баштоо (өзүңүз хостинг)

### Docker (сунушталат)
```bash
git clone https://github.com/kemalyy/edumints-scorm-mcp.git
cd edumints-scorm-mcp
docker build -t edumints-scorm-mcp .
docker run -p 8000:8000 -v "$PWD/data:/data" edumints-scorm-mcp
# MCP чекити: http://localhost:8000/mcp   ·   ден соолук: http://localhost:8000/health
```
Образ бардык кошумча функциялар үчүн керектүүнүн баарын камтыйт (ffmpeg, видео үчүн Node + HyperFrames,
TTS үчүн Piper + түрк үнү).

### Жергиликтүү (Python)
```bash
python -m venv .venv && source .venv/bin/activate
pip install ".[tts]"          # ".[tts]" оффлайн түрк TTS-ин (Piper) кошот; керек болбосо алып салыңыз
python server.py              # MCP-ди HTTP аркылуу сунуштайт
```
Видео жаратуу үчүн Node 22+ жана HyperFrames (`npm i -g hyperframes`) + ffmpeg орнотуңуз.

### Конфигурация
`.env.example`-ти көчүрүп ыңгайлаштырыңыз (маалымат папкасы, квоталар, базалык URL, TTL). Бардык
параметрлер файлда. Жергиликтүү иштетүү үчүн купуя маалымат талап кылынбайт.

## ЖИ-кардарды туташтыруу

Каалаган MCP кардарын `http://<хост>:8000/mcp` дарегине багыттаңыз:
- **Claude** (десктоп/веб/Code) — коннектор / MCP сервер катары кошуңуз.
- **Antigravity** жана башка MCP кардарлар — ошол эле чекит (HTTP/Streamable).

Андан соң сураңыз: *«X темасында тести жана корутундусу бар 6 мүнөттүк интерактивдүү курс жаса.»*
Кардар төмөнкү куралдарды чакырат; сиз жүктөп алса боло турган SCORM zip аласыз.

> **Авторлук skill менен** бирге иштейт (ушул сервер менен сапаттуу курс жасоону ЖИ-кардарга үйрөткөн
> Claude Agent Skill): https://github.com/kemalyy/edumints-scorm-skill

## Мисал

Курс бир гана `build_from_spec` чакыруусу менен түзүлөт (бул — `examples/small.json`, кыскартылган):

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

Толук иштеген спецификациялар [`examples/`](examples/) ичинде (оюндар, бутактануу, темалуу жана көп тилдүү курстар).

## Негизги куралдар (MCP)

| Курал | Максаты |
|---|---|
| `build_from_spec` | Бир JSON спецификация → текшерилген долбоор + таңгакталган SCORM zip (негизги жол) |
| `create_project` / `add_screen` / `update_screen` / … | Майда, кадамдык түзөтүү |
| `set_theme` / `set_tracking` | Тема + аяктоо/баалоо эрежелери |
| `add_asset` | Аудио/сүрөт/видео кабыл алуу (data-URI же https, SSRF-корголгон) |
| `synthesize_speech` | Камтылган түрк үндөөсү (Piper, оффлайн) → аудио ресурс |
| `make_video_from_image_audio` / `render_motion_video` / `render_screen_video` | Видео (ffmpeg / HyperFrames) |
| `preview` / `validate_package` / `build_package` | Алдын ала көрүү, текшерүү, SCORM zip жүктөө |

## Архитектура

```
MCP кардары (автор)  ──►  scorm-mcp (чогултуучу)
                          ├─ core/        моделдер (Pydantic), таңгактоо, сактоо
                          ├─ components/  HTML рендерер + runtime кыймылдаткычы + видео компилятору
                          ├─ auth/        API-ачкыч + OAuth, SSRF коргоо
                          ├─ themes/      дизайн токендери / пресеттер
                          ├─ runtime/     камтылган SCORM runtime (scorm-again, MIT)
                          └─ server.py    FastMCP куралдары (HTTP)
```
Жыйынтык: өз алдынча `index.html` + `imsmanifest.xml` + ресурстар + SCORM runtime, zip-телген.

## Салым кошуу

Issue жана PR кубатталат. Код кичине, топтолгон модулдарды, аддитивдүү өзгөрүүлөрдү жана артка
шайкештикти жактырат. [CONTRIBUTING.md](CONTRIBUTING.md) караңыз.

## Тесттер

Тесттерди `pytest` менен иштетиңиз.

## Лицензиялар

- Бул долбоор: **MIT** — [LICENSE](LICENSE) караңыз.
- Камтылган үчүнчү тарап компоненттери (scorm-again, lottie-web): [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

**edumints.com** тарабынан иштелип чыккан. SCORM — ADL соода белгиси; аталган башка продукт аттары
тиешелүү ээлеринин соода белгилери (бир гана номинативдик колдонуу).


<!-- synced: d398775 -->
