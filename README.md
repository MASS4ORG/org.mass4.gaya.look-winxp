# Windows XP look

Luna-style rounded controls with glossy gradients for the Gaya Studio, with the Luna color theme.

## Screenshots

![Studio with the Windows XP look and Luna colors: scene tree, inspector and asset browser](Brick~/Presentation/screenshot-1.png)
![Build Profiles panel with Luna-style rounded fields and a blue title bar](Brick~/Presentation/screenshot-2.png)

Licensed under MIT. See `package.json` for version and engine compatibility.

## Install

```sh
turian-cli brick add org.mass4.gaya.look-winxp --studio
```

Or enable `org.mass4.gaya.look-winxp` from the Bricks panel's Studio scope.

## Bricks v2

This look is already consumable and declares `bake: none`, so it has no redundant twin. Its test tooling lives under the opaque `Brick~/Tests` role. Pack with `turian-cli brick pack . --out .bricks`.
