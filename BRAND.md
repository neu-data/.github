# Chisqor brand theme for GitHub

Colours are sampled from the Chisqor Consulting logo. The logo itself is being redesigned and will be added to `assets/` when it is ready.

| Token | Hex | Use |
|---|---|---|
| **Chisqor Purple** | `#2E1A5E` | Primary colour: wordmark, headings, badges |
| **Chisqor Lime** | `#B8D432` | Accent: highlights, dividers |
| **Soft Purple** | `#5A4A80` | Secondary text, links, data series |
| **Olive** | `#8FAA1E` | Lime that stays readable on white |
| **Mist** | `#F1EEF6` | Light backgrounds, banner gradient |
| **White** | `#FFFFFF` | Page background |

**Tagline:** *Insight. Impact. Innovation.*
**Website:** [chisqor.com](https://chisqor.com) · **Email:** info@chisqor.com

## Assets

| File | Purpose |
|---|---|
| [`assets/banner.svg`](assets/banner.svg) | README header banner (1280 × 320) |

Use the banner at the top of any repository README:

```markdown
<img src="https://raw.githubusercontent.com/neu-data/.github/main/assets/banner.svg" alt="Chisqor Consulting Ltd" width="100%" />
```

## Badges

```markdown
![Chisqor](https://img.shields.io/badge/Chisqor-Consulting-2E1A5E?style=flat)
![Status](https://img.shields.io/badge/status-active-5A4A80?style=flat)
![Client](https://img.shields.io/badge/client-internal-8FAA1E?style=flat)
```

## Figure palette

### R (ggplot2)

```r
chisqor_cols <- c(purple = "#2E1A5E", lime = "#8FAA1E", purple_soft = "#5A4A80",
                  lime_light = "#B8D432", lavender = "#9C8FC0", grey = "#8A8F99")

scale_colour_chisqor <- function(...) ggplot2::scale_colour_manual(values = unname(chisqor_cols), ...)
scale_fill_chisqor   <- function(...) ggplot2::scale_fill_manual(values = unname(chisqor_cols), ...)
```

### Python (matplotlib)

```python
CHISQOR_COLS = ["#2E1A5E", "#8FAA1E", "#5A4A80", "#B8D432", "#9C8FC0", "#8A8F99"]

import matplotlib as mpl
mpl.rcParams["axes.prop_cycle"] = mpl.cycler(color=CHISQOR_COLS)
```

## Issue labels

Suggested labels (Settings → Repository defaults → Labels for the whole organisation):

| Label | Colour |
|---|---|
| `type: bug` | `#B60205` |
| `type: request` | `#055F56` |
| `type: data-quality` | `#0B376C` |
| `type: docs` | `#5FA39B` |
| `status: triage` | `#04242F` |
| `status: in progress` | `#6C8DB8` |
| `status: blocked` | `#8A99A3` |
| `priority: high` | `#D93F0B` |
