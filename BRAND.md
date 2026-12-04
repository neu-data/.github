# Chisqor brand theme for GitHub

Colours of the Chisqor Consulting logo.

| Token | Hex | Use |
|---|---|---|
| **Chisqor Teal** | `#055F56` | Outer arc, curve, sub-line, badges |
| **Deep Navy** | `#04242F` | Inner arc, chi stroke, wordmark, headings |
| **Chisqor Blue** | `#0B376C` | The cut at the end of the tail, links |
| **Light Teal** | `#5FA39B` | Accents on dark backgrounds, data series |
| **Slate** | `#3D4A50` | Tagline, body text |
| **White** | `#FFFFFF` | Page background |

**Tagline:** *Insight. Impact. Innovation.*
**Website:** [chisqor.com](https://chisqor.com) · **Email:** info@chisqor.com

## Assets

| File | Purpose |
|---|---|
| [`assets/chisqor-logo.png`](assets/chisqor-logo.png) | Full logo with wordmark and tagline |
| [`assets/chisqor-mark.png`](assets/chisqor-mark.png) | Square mark (profile pictures, icons) |
| [`assets/banner.svg`](assets/banner.svg) | Older text banner |

Use the banner at the top of any repository README:

```markdown
<img src="https://raw.githubusercontent.com/neu-data/.github/main/assets/chisqor-logo.png" alt="Chisqor Consulting Ltd" width="100%" />
```

## Badges

```markdown
![Chisqor](https://img.shields.io/badge/Chisqor-Consulting-055F56?style=flat)
![Status](https://img.shields.io/badge/status-active-0B376C?style=flat)
![Client](https://img.shields.io/badge/client-internal-04242F?style=flat)
```

## Figure palette

### R (ggplot2)

```r
chisqor_cols <- c(teal = "#055F56", navy = "#04242F", blue = "#0B376C",
                  teal_light = "#5FA39B", blue_light = "#6C8DB8", grey = "#8A99A3")

scale_colour_chisqor <- function(...) ggplot2::scale_colour_manual(values = unname(chisqor_cols), ...)
scale_fill_chisqor   <- function(...) ggplot2::scale_fill_manual(values = unname(chisqor_cols), ...)
```

### Python (matplotlib)

```python
CHISQOR_COLS = ["#055F56", "#04242F", "#0B376C", "#5FA39B", "#6C8DB8", "#8A99A3"]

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
