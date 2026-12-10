# taiga — The Taiga Design System for Shiny, Quarto & HTML

**One design system. Two distinct voices. Three delivery targets.** **taiga** is an R package containing the CSS tokens, styleguides, WCAG contrast audits, and host-safe delivery helpers powering six production applications—so you can build one interactive front end and ship it as a **Shiny app**, a **Quarto document**, and a **standalone offline HTML file**.

---

## Two Design Languages: Lumen vs. Neue

Choose the visual voice that fits your reader, session type, and information density (or ask `taiga_choose_framework()`):

| Framework | Voice & Sweet Spot | Production Applications | Guides |
|---|---|---|---|
| **Lumen** | Cinematic, high-contrast, glass-driven — built for stories, studios, and executive showcases | QuantSkill · lumenJourney · DirectoR · RockShiny | [Styleguide](inst/guides/lumen/STYLEGUIDE.md) · [Requirements](inst/guides/lumen/REQUIREMENTS.md) |
| **Neue** | Minimalist, high-density enterprise — built for analysts, command palettes, and daily workbenches | teal_neue · BlockR | [Styleguide](inst/guides/neue/STYLEGUIDE.md) · [Requirements](inst/guides/neue/REQUIREMENTS.md) |

### Lumen — Cinematic Storytelling & Studios

| | |
|---|---|
| [![QuantSkill](inst/guides/img/thumb/QuantSkill-01-landing.jpg)](inst/guides/img/full/QuantSkill-01-landing.jpg)<br>**QuantSkill** — Editorial landing & interactive modules | [![lumenJourney](inst/guides/img/thumb/lumenJourney-03-journey.jpg)](inst/guides/img/full/lumenJourney-03-journey.jpg)<br>**lumenJourney** — Scroll-driven clinical trial story |
| [![DirectoR](inst/guides/img/thumb/DirectoR-04-story.jpg)](inst/guides/img/full/DirectoR-04-story.jpg)<br>**DirectoR** — Studio dark film workbench | [![RockShiny](inst/guides/img/thumb/RockShiny-01-highway.jpg)](inst/guides/img/full/RockShiny-01-highway.jpg)<br>**RockShiny** — 60 fps canvas note highway & karaoke |

> **Promo film:** [![DirectoR teaser](inst/guides/img/thumb/DirectoR-teaser-poster.jpg)](inst/guides/img/full/DirectoR-teaser-poster.jpg) — 30 s, 1080p60 ([`DirectoR/media/DirectoR_teaser_30s.mp4`](../DirectoR/media/DirectoR_teaser_30s.mp4)). *Click any thumbnail to expand.*

### Neue — High-Density Enterprise Workbenches

| | |
|---|---|
| [![teal_neue](inst/guides/img/thumb/teal_neue-01-home.jpg)](inst/guides/img/full/teal_neue-01-home.jpg)<br>**teal_neue** — High-density clinical analysis & command bar | [![BlockR](inst/guides/img/thumb/BlockR-01-canvas-template.jpg)](inst/guides/img/full/BlockR-01-canvas-template.jpg)<br>**BlockR** — Visual data pipeline canvas & dark inspector |

---

## Architecture

![How the Taiga design system works](docs/images/architecture.svg)

---

## One Front End, Three Delivery Formats

Every Taiga app follows the [Delivery Model](inst/guides/DELIVERY_MODEL.md) (DLV-01 to DLV-32): wrap namespaced CSS, ASCII-safe JS, and an inline JSON payload in `taiga_fragment()`, then ship that exact same UI to **Shiny**, **Quarto**, and **Standalone Offline HTML**.

| Shiny App | Quarto Report | Standalone Offline HTML |
|---|---|---|
| [![Shiny format](inst/guides/img/thumb/format-ls-shiny.jpg)](inst/guides/img/full/format-ls-shiny.jpg) | [![Quarto format](inst/guides/img/thumb/format-ls-quarto.jpg)](inst/guides/img/full/format-ls-quarto.jpg) | [![HTML format](inst/guides/img/thumb/format-ls-html.jpg)](inst/guides/img/full/format-ls-html.jpg) |

---

## Quick Start

```r
# Install from source (Imports: htmltools, jsonlite; Suggests: shiny, bslib, knitr, rmarkdown, testthat)
install.packages("taiga-design-system", repos = NULL, type = "source")   # or devtools::install("taiga-design-system")
library(taiga)

# 1. Pick a framework & inspect guides / tokens
taiga_choose_framework(reader = "analysts", session = "self-directed", density = "high")   # "neue"
taiga_guide("lumen-styleguide")
taiga_tokens("neue", "dark")[c("--tn-panel", "--tn-ink", "--tn-accent")]

# 2. Apply tokens in Shiny or bslib & run WCAG contrast checks
shiny::fluidPage(taiga_dependency("lumen"), shiny::div(class = "lm", `data-theme` = "dark", "..."))
bslib::page_fillable(theme = taiga_bs_theme("lumen", "studio"), "...")
taiga_contrast_audit("lumen", "paper")
taiga_contrast("#ffffff", "#0e8f83")       # 3.98: AA for large text & UI

# 3. Package one front end for all three hosts
ex <- taiga_example()
data <- list(title = "Hello, Taiga", items = c("Shiny", "Quarto", "HTML"))
taiga_export_html(taiga_fragment("hello", css = ex$css, js = ex$js, data = data, framework = "lumen"), "hello.html")
taiga_export_quarto(taiga_fragment("hello", mode = "quarto", css = ex$css, js = ex$js, data = data, framework = "lumen"), "hello-quarto")
shiny::runApp(taiga_shiny_app(taiga_fragment("hello", mode = "shiny", css = ex$css, js = ex$js, data = data, framework = "lumen")))
```

---

## API at a Glance

| Area | Key Functions |
|---|---|
| **Guides & Discovery** | `taiga_guides()`, `taiga_guide()`, `taiga_frameworks()`, `taiga_apps()`, `taiga_choose_framework()` |
| **Tokens & Themes** | `taiga_css()`, `taiga_themes()`, `taiga_tokens()`, `taiga_css_vars()`, `taiga_dependency()`, `taiga_bs_theme()`, `taiga_extracted()` |
| **WCAG Contrast** | `taiga_luminance()`, `taiga_contrast()`, `taiga_wcag()`, `taiga_contrast_audit()` |
| **Triple Delivery** | `taiga_fragment()`, `taiga_json_script()`, `taiga_check_assets()`, `taiga_export_html()`, `taiga_export_quarto()`, `taiga_shiny_app()`, `taiga_capabilities()` |

---

## Development & Deep-Dive Docs

- **[Package Layout, Checks & Workspace Tooling](docs/DEVELOPMENT.md)** — `bash tools/check.sh` (R and `--webr` modes), `.Rbuildignore` verification, and the full token-extraction/screenshot pipeline.
- **[Delivery Model Specification](inst/guides/DELIVERY_MODEL.md)** · **[Verification Audit](VERIFICATION.md)** · `vignette("taiga")`.
