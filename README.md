<div align="center">

<img src="media/logo.png" width="170" alt="Brushwork logo: a red brush stroke">

# Brushwork

*Paint the model, not the texture.*

A 3D hand-painting app for Windows. Open a model and paint colour, depth, gloss and metal straight onto it, the way you'd paint in a 2D art program. Layers, masks, generators and gradient maps are all there when you need them, and Claude or ChatGPT can paint with you. Free.

<a href="https://github.com/Vyrzou/Brushwork/releases/download/v0.3.4/Brushwork-0.3.4-Windows.zip"><img src="media/get-windows.svg" width="250" height="56" alt="Download for Windows"></a>

Windows 10 and 11 &nbsp;·&nbsp; Works with a mouse or a pen tablet

</div>

<img src="media/paint.jpg" alt="Brushwork with a hand-painted mossy stone cube, colours and brushes on the left and layers on the right">

## Take a look

| | |
|---|---|
| ![A layer whose mask uses the Curvature generator](media/generators.jpg)<br>**Generators.** Edges, cavities, dirt, rust and wear worked out from the model's own shape. | ![The filter window open on its Generators tab](media/filters.jpg)<br>**Filters.** About 70 of them, all non-destructive. Change or remove any of them later. |
| ![A gradient map layer with its colour stops](media/gradient-maps.jpg)<br>**Gradient maps.** Recolour everything under them. Bring in Photoshop .GRD files too. | ![Brush settings with a canvas texture on the brush](media/brushes.jpg)<br>**Brushes.** Pen pressure, wet paint, smudge, blur and paper or canvas texture on every dab. |
| ![The model and its flat texture side by side](media/texture-view.jpg)<br>**Texture view.** The model and its flat texture side by side. Paint on either one. | ![The AI control page in Settings](media/ai-control.jpg)<br>**AI control.** Let Claude or ChatGPT build layers, paint strokes and export for you. |

<sub>The cube in these pictures was hand-painted stroke by stroke in Brushwork, layer by layer: block-in, cracks, moss and highlights.</sub>

## Download and install

1. [**Download Brushwork for Windows**](https://github.com/Vyrzou/Brushwork/releases/download/v0.3.4/Brushwork-0.3.4-Windows.zip).
2. Right-click the zip, choose **Extract All**, and put the folder wherever you like.
3. Open **Brushwork.exe**. If Windows shows **"Windows protected your PC"**, click **More info**, then **Run anyway**. You see this because Brushwork isn't code-signed: a signing certificate costs money every year.

There's nothing to install and you don't need admin rights. Brushwork updates itself in **Settings → Updates and uninstall**, and you can uninstall it there or from the installed apps list in Windows.

**You need:** Windows 10 or 11 (64-bit) and a graphics card that runs WebGL 2, which almost every PC from the last ten years has. A pen tablet is optional.

Older versions are on the [Releases page](https://github.com/Vyrzou/Brushwork/releases).

## What it does

### Paint
- **Paint, erase, smudge and blur** with pen pressure on size and strength. Hold **Shift** to blend and **Ctrl** to erase as you go.
- **Pieces.** Click a piece of the model and it takes your colour, as matte, metal or gem. Shadows, dark creases, bright edges and metal shine are painted for you, and you can adjust them at any time.
- **Ready-made brushes** for sketching, inking, blending, oil and watercolour. Make your own in the brush maker, with any of the built-in tips or your own pictures. Star your favourites to keep them on top.
- **Round, square and triangle brushes** one click away, and **erasers** from kneaded and soft to hard block, plus your own.
- **Brush texture.** Paper, canvas, noise or your own picture breaks up every dab. It sits on the model in 3D, so there are no seams.
- **Colour, depth, gloss and metal** are painted together or one at a time, and the view shows the bumps, shine and bare metal as you paint.
- **Mirror** across X, Y or Z, across any vertex, or around the model's origin.
- **Selections:** rectangle, ellipse, lasso, polygon and magic wand. Right-click to cancel one you're drawing.
- **Fill bucket, gradient fill, colour picker and stencils.** Strokes that cross a UV seam blend across it cleanly.

### Layers and masks
- **Layers and folders** with 23 blend modes, opacity, lock, and texture sets: one for each material on the model.
- **Masks.** Paint them by hand, or stack generators on them: curvature, cavity, position, facing, noise, edge wear, dirt, drips, patterns and anchor points.
- **Anchor points.** Make a layer an anchor and other masks follow it, so painting a scratch also paints its rust.
- **One-colour layers.** Turn what you painted into one colour and change it whenever you like. Your own colours stay underneath.
- **Fill layers and smart masks** for quick worn edges, dirt in creases, dust on top and more.
- **Gradient maps** recolour everything under them. Use the built-in ones, import Photoshop .GRD files, or save your own.

### Filters and patterns
- **About 70 non-destructive filters:** colour, blur and detail, stylize, gradients and transforms. Copy them between layers or bake them into the paint.
- **A pattern library** with 33 patterns, from checker and plaid to hexes, cells, canvas and paper grain, plus your own pictures.
- **Save your own** generators, brushes, tips, patterns and gradients. They're kept inside your `.brushwork` projects, so a project brings them along to another PC.

### Files
- **Opens** OBJ, FBX, glTF and GLB models, and Substance Painter textures.
- **Exports** PNG maps named for Roblox SurfaceAppearance, Unreal Engine 5 or Substance Painter, or every map: colour, normal, roughness, metalness, height and AO. Include the 3D model if you like, in a tidy folder or in folders you choose.
- **Unreal Engine 5** gets the model and its textures together, with a DirectX normal map and AO, roughness and metal packed into one ORM texture.

### Paint with Claude or ChatGPT
Brushwork has a built-in [MCP](https://modelcontextprotocol.io) server, so an AI app can make textures in it while you watch. Ask it for "worn stone with moss on top" or "paint this sword like a hand-painted RPG prop", and it builds the layers the way you would.

- **What it can do:** open models and projects, add layers, fills and gradient maps, stack generators and filters on masks, paint real brush strokes on the model or the texture, use ready-made materials, take screenshots to check its work, and export the maps.
- **Ready-made materials:** painted wood, worn metal, gold, stone, leather, fabric, ice, stylized skin, grime and edge highlights, each a folder of normal layers you can keep painting on.
- **Set it up** in **Settings → AI control**. It has a one-line command for Claude Code, a config for Claude Desktop, and the steps for ChatGPT.
- **ChatGPT** runs on OpenAI's servers and can't reach your PC directly, so it needs a tunnel such as Cloudflare's free `cloudflared`. The AI control page explains it.
- **Private by default:** Brushwork only listens on your own PC, and only answers apps that know your key.

### Make it yours
- **Two workspaces:** Paint, and Texture with the flat texture beside the model. Panels can be docked anywhere.
- **Themes** and your own colours, saved as presets or as files to share.
- **Docks you can move and resize**, so you see as many brushes as you like.
- **Every key can be changed**, and so can every pen or mouse drag, including your tablet's side buttons.
- **Sun direction and shadows** in the view, to check how the paint holds up in different light.

### Keyboard shortcuts

| Key | Action |
|---|---|
| B / E / S / R | Paint / erase / smudge / blur |
| U | Colour pieces |
| G | Fill bucket |
| I | Pick a colour |
| L / Q / W | Lasso / rectangle / magic wand select |
| [ / ] | Smaller / bigger brush |
| X | Swap the two colours |
| M | Symmetry X |
| Alt + Q | Paint the part under the cursor |
| Delete | Clear the layer's paint |
| Ctrl + F | Filters |
| F | Frame the model |
| T | Switch between Paint and Texture |
| Tab | Hide everything but the view |
| Ctrl + Z / Ctrl + Y | Undo / redo |
| Shift + / | Every shortcut, ready to change |

**With a pen** (using the side button): Alt for brush size, Ctrl to zoom, Shift to move the view, Ctrl + Shift to turn the sun. Alt + tip turns the view.

## Help

<details>
<summary><b>The model opens but I can't paint on it</b></summary>

The model needs UVs. Unwrap it in Blender (or any 3D app) first, then open it again.
</details>

<details>
<summary><b>My pen's side buttons do the wrong thing</b></summary>

Open **Shortcuts** (Shift + /) and choose what each modifier plus pen drag does. Brushwork expects the lower side button to act as a right click, which is the default for most tablets, including XP-Pen and Wacom.
</details>

<details>
<summary><b>Claude or ChatGPT says it can't reach Brushwork</b></summary>

Brushwork has to be open, with **Settings → AI control → Let AI apps control Brushwork** turned on. If you pressed **New key**, set the app up again with the new key. ChatGPT also needs its tunnel running.
</details>

<details>
<summary><b>The textures look wrong in Roblox, Blender or Unity</b></summary>

Leave **DirectX normal map** off when exporting. Only Unreal wants it on.
</details>

<details>
<summary><b>Clicking a part doesn't switch to its texture set</b></summary>

That's on purpose, so you can't switch by accident while painting. Press **Alt + Q** over the part, or turn on **Clicking a part also switches to it** under Texture Sets.
</details>

<details>
<summary><b>Where are my settings, and how do I start fresh?</b></summary>

Your settings, brushes, patterns and gradients are in `%APPDATA%\Brushwork`. Delete that folder for a clean start. Projects are saved wherever you choose.
</details>

## Privacy

Brushwork works offline. It doesn't need an account, and it sends nothing anywhere by itself. If you connect Claude or ChatGPT, that app sees what it works on (layers, screenshots of the view) and sends it to its own service, as it does with anything else you give it. AI control only answers apps on your own PC that know your key; a tunnel you start yourself is the only way in from outside.

## Licence

Copyright (c) 2026 Vyrzou. All rights reserved. Brushwork is free to download and use, but it isn't open source: please don't copy, modify or redistribute it. See [LICENSE](LICENSE).

3D drawing by [three.js](https://threejs.org), used under the MIT licence.
