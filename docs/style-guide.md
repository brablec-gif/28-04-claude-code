# Style Guide

> Vygenerováno ze Style Tokens v6.1

---

## Barvy

### Primární paleta

| Token | Hodnota | Název |
|-------|---------|-------|
| `--modrá--10` | `#f0f4fe` | |
| `--modrá--20` | `#d5dffd` | |
| `--modrá--30` | `#b4c5fc` | |
| `--modrá--40` | `#89a6f9` | **Odvážná modrá** |
| `--modrá--50` | `#728cd4` | |
| `--modrá--60` | `#5a6ea5` | |
| `--modrá--70` | `#42517a` | |
| `--modrá--80` | `#2e3856` | |
| `--modrá--90` | `#1e2539` | |
| `--modrá--100` | `#141824` | **Hloubavá modrá** |

### Šedá paleta

| Token | Hodnota |
|-------|---------|
| `--šedá--10` | `#f6f3ed` | **Zadumaná šedá** |
| `--šedá--20` | `#e2dfd9` |
| `--šedá--30` | `#c9c6c2` |
| `--šedá--40` | `#aaa8a4` |
| `--šedá--50` | `#908e8a` |
| `--šedá--60` | `#706f6d` |
| `--šedá--70` | `#535250` |
| `--šedá--80` | `#3a3937` |
| `--šedá--90` | `#262624` |
| `--šedá--100` | `#161515` |

### Akcent

| Token | Hodnota |
|-------|---------|
| `--pronikavá-žlutá` | `#fde12d` |

### Barvy pozadí (podle oblasti)

| Oblast | Barva |
|--------|-------|
| Body | `#e2dfd9` (`--šedá--20`) |
| Nav | `#89a6f9` (`--odvážná-modrá`) |
| `section.section-form` | `#141824` (`--hloubavá-modrá`) |
| Světlé sekce | `#f6f3ed` |
| Tmavé sekce | `#1e2539` |
| Akcentové sekce | `#fde12d` |

### Barvy textu

`#333333`, `#141824`, `#f6f3ed`, `#89a6f9`, `#000000`, `#393b6a`

---

## Typografie

### Fonty

| Font | Použití |
|------|---------|
| **Reckless** | Nadpisy H1, tělo textu (serif, expresivní) |
| **Acumin Pro Wide** | Nadpisy H2/H3, navigace (sans-serif, bold) |
| Arial / Helvetica | Fallback sans-serif |

Základní velikost: `14px`

### Nadpisy

| Tag | Velikost | Váha | Barva | Font | Další |
|-----|----------|------|-------|------|-------|
| H1 | 24px | 300 | `#141824` | Reckless | lh: 32px |
| H2 | 48px | 900 | `#141824` | Acumin Pro Wide | uppercase, lh: 48px |
| H2 (světlý) | 32px | 900 | `#f6f3ed` | Acumin Pro Wide | uppercase, lh: 36px |
| H3 | 32px | 900 | `#141824` | Acumin Pro Wide | uppercase, lh: 35.2px |

### Tělo textu

| Element | Velikost | Váha | Barva | Font | Další |
|---------|----------|------|-------|------|-------|
| P | 18px | 400 | `#f6f3ed` | Reckless | lh: 28.8px |
| Nav link | 14px | 700 | `#141824` | Acumin Pro Wide | uppercase, spacing: -0.14px, lh: 24px |

---

## Tlačítka

| Varianta | Velikost | Váha | Text | Pozadí | Border | Radius | Padding |
|----------|----------|------|------|--------|--------|--------|---------|
| BTN-1 (tmavé) | 14px | 500 | `#ffffff` | `#050505` | 2px `#ffffff` | 2px | 8px 27px |
| BTN-2 (žluté) | 14px | 500 | `#000000` | `#fde12d` | 2px `#fde12d` | 2px | 8px 27px |
| BTN-3 (pill žluté) | 16px | 700 | `#141824` | `#fde12d` | 2px `#141824` | 555px | 16px 48px |

---

## Spacing

Číselná škála (raw hodnoty pro custom properties):

`8` · `16` · `24` · `32` · `48` · `64`

---

## Pohyb a animace

### Keyframes

```css
@keyframes spin {
  0%   { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}
```

### Přechody

| Element | Vlastnost | Trvání | Easing |
|---------|-----------|--------|--------|
| `.homepage-slider-slide` | transform | 0.5s | `cubic-bezier(0.77, 0, 0.175, 1)` |
| `.image-klient` | opacity | 0.2s | `cubic-bezier(0.77, 0, 0.175, 1)` |

### ⚠️ A11y — `prefers-reduced-motion`

`reduced-motion` **není deklarován**. Uživatelé s vestibulární citlivostí si nemohou vypnout animace. Doporučeno přidat:

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

---

## Assety

| Typ | URL |
|-----|-----|
| Logo | `https://cdn.prod.website-files.com/67bdbb77fab734deb4a05a81/67c02f4c248816f40872217d_logo_alt_hloubava_modra.svg` |
| Favicon | `https://cdn.prod.website-files.com/67bdbb77fab734deb4a05a81/67c02f03c619f4ee88af29d3_hookandtell_favicon_32x32.png` |

---

## Skripty

`app.js` · `webfont.js` · `recordConsoleEvents.js` · `api.js` · `jquery-3.5.1.min` · `webflow.schunk`
