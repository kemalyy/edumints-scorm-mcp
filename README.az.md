# edumints SCORM MCP

[![License: MIT](https://img.shields.io/github/license/kemalyy/edumints-scorm-mcp)](LICENSE)
[![Release](https://img.shields.io/github/v/release/kemalyy/edumints-scorm-mcp)](https://github.com/kemalyy/edumints-scorm-mcp/releases)
[![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-blue)](pyproject.toml)
[![MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP-6E56CF)](https://modelcontextprotocol.io)

## Canlı demolar

Dörd tam kurs — dörd səviyyə, dörd vizual kimlik — tamamilə bu server ilə qurulub və canlı
yerləşdirmədən təqdim olunur. **Başlatmaq üçün istənilən ekran görüntüsünə klik edin.**

| [Be a Password Hero!](https://scorm.edumints.com/demo/password-hero) | [Spot the Phish](https://scorm.edumints.com/demo/spot-the-phish) | [The Ad Hominem Argument](https://scorm.edumints.com/demo/ad-hominem) | [Grafik Dedektifi](https://scorm.edumints.com/demo/grafik-dedektifi) |
|:---:|:---:|:---:|:---:|
| [![Password Hero demosu](docs/assets/demo-password-hero.png)](https://scorm.edumints.com/demo/password-hero) | [![Spot the Phish demosu](docs/assets/demo-spot-the-phish.png)](https://scorm.edumints.com/demo/spot-the-phish) | [![Ad Hominem demosu](docs/assets/demo-ad-hominem.png)](https://scorm.edumints.com/demo/ad-hominem) | [![Grafik Dedektifi demosu](docs/assets/demo-grafik-dedektifi.png)](https://scorm.edumints.com/demo/grafik-dedektifi) |
| 9–13 yaş · internet təhlükəsizliyi · `style-playful` + fərdi brend | Korporativ adaptasiya · e-poçt təhlükəsizliyi · `style-minimal` + korporativ brend | Magistratura · arqumentasiya nəzəriyyəsi · `style-premium` | Türk dili · data savadlılığı · kəşfə əsaslanan (5E) · dəlilə bağlı qiymətləndirmə |

Hər demo: povest xətti, realistik artefakt-maket SVG-ləri, bayraq-tapma simulyasiyaları,
əvvəl/sonra müqayisələri, zaman xəttləri, keys oyunu və adaptiv rəy — altında sual səviyyəli
SCORM hesabatı ilə.

> **İnteraktiv, SCORM-uyğun e-təhsil kursları yığan bir MCP server.**
> Sən (və ya Claude kimi bir süni intellekt müştərisi) **müəllifsən**; bu server isə **yığıcıdır**.
> Kursu strukturlaşdırılmış spesifikasiya kimi təsvir et — server doğrulayır, render edir və istənilən
> LMS-də (Moodle, SCORM Cloud, …) işləyən **müstəqil SCORM zip** kimi paketləyir.

**🌐 Dillər:** [English](README.md) · [Türkçe](README.tr.md) · [Español](README.es.md) · [Русский](README.ru.md) · [简体中文](README.zh-CN.md) · [Azərbaycanca](README.az.md) · [Қазақша](README.kk.md) · [Кыргызча](README.ky.md)

Açıq mənbə, **[edumints.com](https://edumints.com)** platforması tərəfindən hazırlanıb. **Öz
kompüterində və ya öz serverində host etmək** üçün nəzərdə tutulub və **töhfəyə açıqdır**.

---

## İdeya (fərqli bir yanaşma)

E-təhsilin çoxu ağır masaüstü alətlərlə əllə qurulur. Burada **süni intellekt müştərisi kursu təsvir
edir** (məqsədlər, ekranlar, testlər, budaqlanma, media) — [Model Context Protocol](https://modelcontextprotocol.io)
vasitəsilə — server isə çətin hissəni görür: doğrulama, premium tema, əlçatan HTML render, SCORM
runtime körpüsü və paketləmə. Nəticə standartlara uyğun SCORM paketidir — provayder asılılığı yoxdur.

**Müəllif = MCP müştərisi · Yığıcı = bu server.**

![Daxili slayd-səhnə pleyeri tərəfindən render edilən bir quiz ekranı](docs/assets/screenshot-player.png)

## İmkanlar

- **Kompozisiya sistemi** — hər yeni kurs (`composition: "auto"`) bütün 31 ekran növündə şüurlu fokus nöqtəsi,
  vurğu iyerarxiyası (E1–E5) və üçdə bir qaydasına, Z/F göz axınına uyğun simmetrik/asimmetrik düzən alır;
  server kurs yaradılarkən vacib qərarları soruşur. Mövcud kurslar dəyişmir.
- **31 ekran növü** — başlıq, məzmun, çoxseçimli, doğru/yanlış, boşluq doldurma, sürüklə-burax,
  hotspot, budaqlanan ssenari, akkordeon, tablar, kartlar, uyğunlaşdırma, sıralama, zaman xətti,
  lottie, **bələdçili proqram simulyasiyası**, video, xülasə, **qərar ssenarisi**, **term yarışı**,
  **qaçış otağı**, **etiketli diaqram**, **məlumat qrafiki**, **şəkil müqayisəsi**,
  **nəticə təhlili**, **sorğu / düşüncə**, **kompozisiyalı oyun**, **adaptiv təcrübə**.
- **Kompozisiyalı oyun mühərriki** — **`game`** ekranı mexanika primitivlərini (xal/can/taymer/ipucu) +
  bəyanedici `when hadisə if şərt then hərəkət` qaydalarını + budaqlanan node-ları birləşdirir;
  **`adaptive_practice`** ekranı bacarığı (Elo və ya Bayesian Knowledge Tracing) qiymətləndirib
  çətinliyi öyrənənə kalibrləyir. Opsional **xAPI** telemetriya (cmi5: qismən — launch aşkarlanması), **anti-slop keyfiyyət qapısı**
  (`lint_course`) və oyun əlçatanlığı (WCAG 2.2.1). Hamısı deterministik — serverdə LLM yoxdur. Bax:
  `docs/GAME-ECD.md`, `docs/GAME-ADAPTIVE.md`.
- **Slayd-səhnə pleyeri** — istənilən ekrana miqyaslanan sabit 16:9 səhnə, pleyer paneli
  (oynat/axtar/altyazı/menyu/təkrar) və səsləndirmə ilə sinxron **zaman xətti üzrə görünmə**.
  Bölmələrə görə qruplaşdırılmış menyu. Tənzimlənən səhnə ölçüsü; tam responsiv/mobil; daxili SVG
  ikonlar (emoji yoxdur).
- **Məntiq və oyunlaşdırma** — dəyişənlər/vəziyyət, şərti görünmə, budaqlanma, xal və taymer HUD-u.
- **Qiymətləndirmə** — məqsədə uyğun suallar, doğru/yanlış üçün geribildirim, SCORM-a yazılan bal.
- **Media** — MCP-lərarası daxiletmə (audio/şəkil/video öz MCP-lərindən gətir → `add_asset`), ffmpeg
  emalı, **proqramatik motion-graphic/data-vizualizasiya videosu** (HyperFrames) və sürətli
  səsləndirmə üçün daxili **Türk dili TTS** (Piper, oflayn).
- **Tema və əlçatanlıq** — açıq/neytral/yüksək kontrast presetlər, brend tokenləri, WCAG-yönümlü,
  `prefers-reduced-motion` dəstəyi.
- **SCORM 1.2 və 2004**, deterministik paketləmə, xərc məhdudiyyətləri, opt-in/tənbəl ağır funksiyalar
  (kurs istifadə etmirsə yüklənmir).

## Sürətli başlanğıc (öz host-unda)

### Docker (tövsiyə olunur)
```bash
git clone https://github.com/kemalyy/edumints-scorm-mcp.git
cd edumints-scorm-mcp
docker build -t edumints-scorm-mcp .
docker run -p 8000:8000 -v "$PWD/data:/data" edumints-scorm-mcp
# MCP ünvanı: http://localhost:8000/mcp   ·   sağlamlıq: http://localhost:8000/health
```
İmiclər bütün opsional funksiyalar üçün hər şeyi əhatə edir (ffmpeg, video üçün Node + HyperFrames,
TTS üçün Piper + Türk səsi).

### Lokal (Python)
```bash
python -m venv .venv && source .venv/bin/activate
pip install ".[tts]"          # ".[tts]" oflayn Türk TTS-ni (Piper) əlavə edir; lazım deyilsə çıxar
python server.py              # MCP-ni HTTP üzərindən təqdim edir
```
Video yaratmaq üçün həmçinin Node 22+ və HyperFrames (`npm i -g hyperframes`) + ffmpeg quraşdır.

### Konfiqurasiya
`.env.example`-i kopyala və tənzimlə (data qovluğu, kvotalar, baza URL, TTL). Bütün seçimlər fayldadır.
Lokal işə salmaq üçün heç bir məxfi məlumat lazım deyil.

## Süni intellekt müştərisini qoşmaq

İstənilən MCP müştərisini `http://<host>:8000/mcp` ünvanına yönləndir:
- **Claude** (masaüstü/veb/Code) — konnektor / MCP server kimi əlavə et.
- **Antigravity** və digər MCP müştəriləri — eyni ünvan (HTTP/Streamable).

Sonra istə: *“X mövzusunda testli və xülasəli 6 dəqiqəlik interaktiv kurs yarat.”* Müştəri aşağıdakı
alətləri çağırır; sən yüklənə bilən SCORM zip alırsan.

> **Müəlliflik skill-i** ilə birlikdə işləyir (bu serverlə keyfiyyətli kurs yaratmağı süni intellekt
> müştərisinə öyrədən Claude Agent Skill): https://github.com/kemalyy/edumints-scorm-skill

## Nümunə

Kurs tək bir `build_from_spec` çağırışı ilə yaradılır (bu, qısaldılmış `examples/small.json` faylıdır):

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

Tam işlək spesifikasiyalar [`examples/`](examples/) qovluğundadır (oyunlar, budaqlanma, mövzulu və çoxdilli kurslar).

## Əsas alətlər (MCP)

| Alət | Məqsəd |
|---|---|
| `build_from_spec` | Bir JSON spesifikasiya → doğrulanmış layihə + paketlənmiş SCORM zip (əsas yol) |
| `create_project` / `add_screen` / `update_screen` / … | Detallı, addım-addım redaktə |
| `set_theme` / `set_tracking` | Tema + tamamlama/qiymətləndirmə qaydaları |
| `add_asset` | Audio/şəkil/video daxiletmə (data-URI və ya https, SSRF-qorumalı) |
| `synthesize_speech` | Daxili Türk səsləndirməsi (Piper, oflayn) → audio resurs |
| `make_video_from_image_audio` / `render_motion_video` / `render_screen_video` | Video (ffmpeg / HyperFrames) |
| `preview` / `validate_package` / `build_package` | Önizləmə, doğrulama, SCORM zip yüklə |

## Arxitektura

```
MCP müştərisi (müəllif)  ──►  scorm-mcp (yığıcı)
                              ├─ core/        modellər (Pydantic), paketləmə, saxlama
                              ├─ components/  HTML render + runtime mühərriki + video kompilyatoru
                              ├─ auth/        API-açar + OAuth, SSRF qorumaları
                              ├─ themes/      dizayn tokenləri / presetlər
                              ├─ runtime/     daxili SCORM runtime (scorm-again, MIT)
                              └─ server.py    FastMCP alətləri (HTTP)
```
Nəticə: müstəqil `index.html` + `imsmanifest.xml` + resurslar + SCORM runtime, zip-lənmiş.

## Töhfə

Issue və PR-lar xoş qarşılanır. Kod kiçik, fokuslanmış modulları, additiv dəyişiklikləri və geriyə
uyğunluğu üstün tutur. [CONTRIBUTING.md](CONTRIBUTING.md) sənədinə baxın.

## Testlər

Testləri `pytest` ilə işə salın.

## Lisenziyalar

- Bu layihə: **MIT** — bax [LICENSE](LICENSE).
- Daxil edilmiş üçüncü tərəf komponentləri (scorm-again, lottie-web): bax [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

**edumints.com** tərəfindən hazırlanıb. SCORM ADL-in ticarət nişanıdır; qeyd olunan digər məhsul adları
müvafiq sahiblərinin ticarət nişanlarıdır (yalnız nominativ istifadə).


<!-- synced: d398775 -->
