# BusWatch logo

Minimal logo set for the public repo:

| File | Use |
|---|---|
| `buswatch-logo.svg` | Horizontal logo for light backgrounds (GitHub README light theme) |
| `buswatch-logo-dark.svg` | Horizontal logo for dark backgrounds (GitHub README dark theme) |
| `buswatch-telegram-avatar.png` | 512 x 512 profile photo for the Telegram bot |
| `buswatch-telegram-avatar.svg` | Vector source of the avatar |

## README header

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="logo/buswatch-logo-dark.svg">
  <img src="logo/buswatch-logo.svg" alt="BusWatch" width="360">
</picture>
```

## Notes

- The logo is a lowercase **b** whose bowl is a Telegram speech bubble with a watchful pupil. The orange pupil is the only accent colour.
- Colours: Ink `#15212D`, Signal Orange `#E8500F`.
- Do not stretch, recolour, or retype the wordmark; the full identity kit is kept locally in `design/logo/buswatch-kit/`.
