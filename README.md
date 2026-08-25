# Spiderverse - Omarchy Theme

Across-the-Spider-Verse-inspired theme for Omarchy: indigo/violet base,
magenta accent, cyan/red glitch-split highlights, and punchier "comic panel
pop" window animations.

## To install:
1. Copy the theme repository URL
2. Click `SUPER + SPACE`
3. Click `Install`
4. Click `Style`
5. Click `Theme`
6. Paste the link and hit enter to submit

### 2nd way to install
```bash
omarchy theme install https://github.com/axelfrache/omarchy-spiderverse-theme
```

## Preview

![theme switcher preview](preview.png)
![lock screen](preview-unlock.png)
![city rails](backgrounds/city-rails.jpg)
![Mexico nights](backgrounds/mexico-nights.jpg)
![particle glitch](backgrounds/particle-glitch.jpg)

## Backgrounds

All three are free-to-use photos from [Unsplash](https://unsplash.com):

- `city-rails.jpg` -- [Aleksandr Popov](https://unsplash.com/photos/a-train-track-in-a-city-at-night-gntKJtW9sfk)
- `mexico-nights.jpg` -- [Eduardo Pastor](https://unsplash.com/photos/a-city-at-night-lit-up-with-neon-lights-gH3hDhmkdFo)
- `particle-glitch.jpg` -- [Jr Korpa](https://unsplash.com/photos/neon-pink-and-purple-light-particles-9XngoIpxcEo)

Released under the [Unsplash License](https://unsplash.com/license) --
free for commercial and personal use, no permission or attribution required.
Credited here anyway.

## Also available

A matching radial app launcher and lock screen live in a separate repo:
[omarchy-spiderverse](https://github.com/axelfrache/omarchy-spiderverse).
`preview-unlock.png` above is an actual screenshot of that lock screen --
install it too if you want your real lock screen to match; without it,
locking just uses this theme's colors on Omarchy's stock lock screen.

## Theme-bound launcher and lock screen (optional)

The launcher and lock screen from
[omarchy-spiderverse](https://github.com/axelfrache/omarchy-spiderverse) are
installed once and stay installed: switch to another theme and you still get
the Spiderverse lock screen and the radial launcher.

This repo also ships them as a *theme payload*, so they follow the theme
instead. Nothing changes for anyone who does not opt in — Omarchy ignores
every file below.

```
lock/              LockView.qml, LockWeb.qml, LockTheme.js, SpidermanLogo.png
launcher/          the Quickshell app and its helper script
profile.toml       what binds them to this theme
```

Opting in takes [omatheme](https://github.com/jorisvilardell/omatheme):

```bash
omatheme install-hook                                   # once
hl.unbind("SUPER + SPACE")                              # in ~/.config/hypr/bindings.lua
o.bind("SUPER + SPACE", "Theme launcher", "omatheme launcher toggle")
```

From then on `omarchy theme set spiderverse` also installs the launcher and
overlays the lock screen, and switching to any other theme puts Omarchy's own
launcher and lock screen back.

Want the theme but not both pieces? Switch either off in
`~/.config/omatheme/config.toml`:

```toml
[themes.spiderverse]
launcher = false
```

The lock overlay is presentational only. `Service.qml` — PAM,
`ext-session-lock-v1`, retry and lockout handling — is never shipped here:
omatheme reclones it from your own Omarchy install on every theme switch, so
it always tracks upstream.
