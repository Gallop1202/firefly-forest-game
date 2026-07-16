# 萤火森林 · Firefly Forest

**作者 / Author：Gallop1202**

一个以“微光驱散黑暗”为核心主题的 2D 横版探索小游戏。玩家将在逐渐收缩的视野中前行，收集萤火虫补充光芒，寻找星光，避开森林中的蝎子与荆棘，并在集齐 10 颗星光后触碰暗夜之莲，唤醒通往下一关的光。

A 2D side-scrolling exploration game built around the theme of “small lights pushing back the darkness.” Players move through a shrinking field of vision, collect fireflies to restore light, gather starlights, avoid scorpions and thorns, and awaken the Night Lotus after collecting 10 starlights to move on to the next level.

> 微光虽小，也会照见方向。点点微光相聚，黑暗便开始退潮。  
> A small light may still reveal a direction. When scattered lights gather, darkness begins to recede.

---

## 项目简介 / Project Overview

《萤火森林》是一款基于 **HTML5 Canvas、原生 JavaScript 与 Web Audio API** 制作的网页小游戏。项目采用单文件结构，无需安装依赖，也不需要服务器环境，下载后直接用浏览器打开 `index.html` 即可运行。

**Firefly Forest** is a browser-based game built with **HTML5 Canvas, vanilla JavaScript, and the Web Audio API**. It uses a single-file structure, requires no external dependencies, and can be played directly by opening `index.html` in a browser.

游戏围绕“视野、微光、探索、指引”展开：视野会逐渐缩小，玩家需要收集萤火虫维持光芒；当视野极低时，蝴蝶会出现并指引最近的萤火虫；每关需要集齐 10 颗星光，再触碰暗夜之莲完成通关。

The gameplay revolves around vision, light, exploration, and guidance. The player’s visible area gradually shrinks and must be restored by collecting fireflies. When the light becomes critically low, a butterfly appears to guide the player toward the nearest firefly. Each level requires collecting 10 starlights before touching the Night Lotus to clear the stage.

---

## 核心玩法 / Core Gameplay

### 视野系统 / Vision System

玩家拥有一个不断缩小的光圈。随着时间推移，周围环境会逐渐被黑暗吞没。收集萤火虫可以恢复视野范围，让玩家继续探索。

The player has a shrinking circle of vision. Over time, the surrounding environment is swallowed by darkness. Collecting fireflies restores the visible area and allows the player to keep exploring.

### 萤火虫 / Fireflies

萤火虫会发出柔和的黄绿色光芒。玩家触碰萤火虫后，视野范围会增加。

Fireflies emit a soft yellow-green glow. When collected, they increase the player’s vision radius.

### 蝴蝶指引 / Butterfly Guidance

当玩家视野接近消失时，蓝色蝴蝶会出现，并指引玩家走向最近的萤火虫。蝴蝶不是收集物，而是黑暗中的方向提示。

When the player’s vision becomes critically low, a blue butterfly appears and guides the player toward the nearest firefly. The butterfly is not a collectible; it is a subtle guide through the darkness.

### 星光与暗夜之莲 / Starlights and the Night Lotus

每一关需要收集 10 颗星光。集齐后触碰暗夜之莲，莲花会绽放，并释放半透明的银蓝色光芒，照亮整个画面，随后进入结算与下一关。

Each level requires 10 starlights. After all starlights are collected, touching the Night Lotus triggers its bloom animation. A translucent silver-blue light spreads across the scene, illuminating the level before the completion screen appears.

### 藤蔓与摆荡 / Vines and Swinging

普通藤蔓可用于上下攀爬。摆荡藤蔓可以帮助玩家跨越较宽的台阶距离。位于摆荡藤蔓上时，按空格可脱离藤蔓，并在短时间内避免再次自动吸附。

Regular vines can be climbed up and down. Swinging vines help the player cross wider platform gaps. Pressing Space while attached to a swinging vine releases the player and temporarily prevents automatic reattachment.

### 护盾 / Shield

护盾晶石会在一段时间内保护玩家。护盾可以免疫蝎子、荆棘等伤害，也可以抵御一次掉落伤害。掉落保护触发后，护盾会消失，玩家会在附近安全位置重生。

Shield crystals protect the player for a limited time. They grant immunity to hazards such as scorpions and thorns, and can also prevent one falling death. Once fall protection is triggered, the shield disappears and the player respawns at a nearby safe location.

---

## 操作方式 / Controls

| 按键 / Key | 功能 / Action |
|---|---|
| `A / D` | 左右移动 / Move left or right |
| `Space` | 跳跃；双击可二段跳；位于摆荡藤蔓上时按空格可脱离 / Jump; double-tap for a second jump; release from a swinging vine |
| `W / S` | 攀爬藤蔓 / Climb vines |
| `Shift` | 短距离瞬闪 / Short dash |
| `R` | 重新开始本关探索 / Restart the current level |

---

## 游戏特色 / Features

- 单文件网页游戏，打开即玩；  
  Single-file browser game, ready to play instantly.

- 10 个递进式关卡；  
  10 progressively designed levels.

- 中文 / 英文双语界面；  
  Chinese / English bilingual interface.

- 动态视野缩小机制；  
  Dynamic shrinking vision system.

- 萤火虫补光系统；  
  Firefly-based light recovery.

- 蓝色蝴蝶低视野指引；  
  Blue butterfly guidance when vision is low.

- 暗夜之莲通关动画；  
  Night Lotus level-clear animation.

- 摆荡藤蔓与多层台阶地图；  
  Swinging vines and layered platform maps.

- 蝎子、荆棘、掉落等危险机制；  
  Hazards including scorpions, thorns, and falling.

- 护盾保护与掉落保命；  
  Shield protection and fall rescue.

- 原生 Web Audio 生成背景音乐、虫鸣和游戏音效；  
  Background music, insect ambience, and sound effects generated with the Web Audio API.

- 包含片头、主页、游戏说明页、关卡片头和结算页面。  
  Includes an intro cinematic, main menu, instructions page, chapter splash screens, and completion screens.

---

## 如何运行 / How to Run

### 方法一：直接打开 / Option 1: Open Directly

1. 下载项目文件；  
   Download the project files.

2. 双击打开 `index.html`；  
   Double-click `index.html`.

3. 使用浏览器运行游戏。  
   Play the game in your browser.

推荐浏览器 / Recommended browsers:

- Chrome
- Edge
- Firefox
- Safari

### 方法二：使用本地服务器 / Option 2: Use a Local Server

如果浏览器对本地文件权限有限，可以使用本地服务器运行：

If your browser restricts local file access, run the project with a local server:

```bash
python -m http.server 8000
```

然后在浏览器中打开：

Then open this address in your browser:

```text
http://localhost:8000
```

---

## 项目结构 / Project Structure

```text
firefly-forest/
├── index.html
├── README.md
└── .gitignore
```

- `index.html`：游戏主体文件。  
  Main game file.

- `README.md`：项目说明文档。  
  Project documentation.

- `.gitignore`：Git 忽略规则。  
  Git ignore rules.

---

## GitHub Pages 部署 / GitHub Pages Deployment

建议将游戏文件命名为 `index.html` 并放在仓库根目录。上传到 GitHub 后，可以通过 GitHub Pages 发布网页版本。

It is recommended to keep the game file named `index.html` in the repository root. After uploading to GitHub, you can publish the game through GitHub Pages.

部署步骤 / Deployment steps:

1. 进入仓库 `Settings`；  
   Go to the repository `Settings`.

2. 找到 `Pages`；  
   Open the `Pages` section.

3. Source 选择 `Deploy from a branch`；  
   Set Source to `Deploy from a branch`.

4. Branch 选择 `main`；  
   Select the `main` branch.

5. Folder 选择 `/root`；  
   Choose `/root` as the folder.

6. 保存后等待部署完成。  
   Save and wait for deployment to finish.

部署完成后，GitHub 会生成一个可访问的网页链接。

Once deployment is complete, GitHub will provide a public website link.

---

## 技术栈 / Tech Stack

- HTML5
- CSS3
- JavaScript
- Canvas API
- Web Audio API

---

## 开发说明 / Development Notes

本项目不依赖第三方框架或外部资源，所有图形、动画、音效与背景音乐均通过浏览器原生能力生成。

This project does not rely on third-party frameworks or external assets. All visuals, animations, sound effects, and background music are generated with native browser APIs.

主要模块包括：

Main modules include:

- 玩家移动与碰撞检测 / Player movement and collision detection
- 关卡生成 / Level generation
- 视野遮罩 / Vision mask
- 萤火虫与蝴蝶系统 / Firefly and butterfly systems
- 星光收集 / Starlight collection
- 暗夜之莲通关动画 / Night Lotus clear animation
- 敌人与陷阱 / Enemies and hazards
- 背景绘制 / Background rendering
- 音频系统 / Audio system
- 片头、主页、说明页与结算 UI / Intro, menu, instructions, and completion UI

---

## 许可证 / License

可根据你的需求选择许可证。如果希望别人可以自由游玩、学习和修改代码，可以使用 MIT License。

Choose a license based on your needs. If you want others to freely play, study, and modify the code, the MIT License is a good option.

```text
MIT License
```

---

## 作者 / Author

Created by **Gallop1202**
