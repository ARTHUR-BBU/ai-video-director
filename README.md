# AI Video Director / AI视频工业化控制系统

> **不是描述画面内容，而是定义一个视频系统。**

A 10-layer control framework for industrial-grade AI video prompt engineering. Compatible with Seedance 2.0, Kling 3.0, Veo, Sora, Runway, and other video generation models.

---

## 🇨🇳 中文版

### 这是什么？

一套AI视频Prompt的工业化控制系统。核心思路：普通Prompt告诉AI"发生了什么"，工业级Prompt告诉AI"这在什么系统里发生"。

### 10层控制框架

这是本系统的核心。生成任何视频Prompt时，必须逐层控制：

| 层级 | 控制内容 | 优先级 | 说明 |
|------|---------|--------|------|
| **1. Video Identity** | 视频本质类型 | ★★★ | 电影？广告？体育直播？MV？纪录片？决定了整个系统的基调 |
| **2. Reality Goal** | 像什么现实系统 | ★★★ | ESPN直播？Netflix？GoPro？TikTok？锁定"现实参考源"比写"很真实"有效10倍 |
| **3. Camera System** | 镜头语言 | ★★★ | 一镜到底？手持？稳定器？长焦？无人机？第一人称？ |
| **4. Lighting System** | 光影系统 | ★★☆ | 体育馆灯？霓虹？自然光？演唱会激光？ |
| **5. Physics System** | 物理规则 | ★★★ | 重量传递、冲击反应、人体平衡——AI最容易出物理错误 |
| **6. Character Consistency** | 人物锁定 | ★★★ | 外观/服装/体型从参考图精确继承，防止漂移 |
| **7. Timeline Blocks** | 时间轴动作块 | ★★★ | 00:00-00:03干什么，00:03-00:07干什么——Seedance非常吃这个 |
| **8. Audio Design** | 声音层 | ★★☆ | 环境音？解说？音乐？ASMR？ |
| **9. Negative Constraints** | 禁止AI化 | ★★★ | not CGI / not game / not cinematic——比正面描述更重要 |
| **10. Final Visual Goal** | 一句话总结 | ★★☆ | 最终视觉目标，回扣Reality Goal |

**分层优先级原则**：模型先决定"这是什么类型的视频"，再决定"里面发生什么"。所以 Layer 1-3 + Layer 9 比动作描述更重要。

### 核心创新：广播物理学（Broadcast Physics）

在做UFC格斗Prompt时发现的关键窍门——加入"电视信号特征"能极大提升真实感：

- **sports-lens optics**（体育长焦光学）
- **focus breathing**（推焦呼吸感）
- **compression artifacts**（广播压缩/码率损失）
- **broadcast sharpening**（广播锐化）
- **mild motion blur**（运动拖影）
- **sensor noise**（传感器噪点）

原理：人脑会本能识别"这是电视信号"，从而信任画面的真实性。不是让画面更好看，是骗大脑的底层识别机制。

### 反AI化约束（最关键）

AI视频模型默认倾向：
- 电影化（cinematic grading）
- 游戏化（Unreal Engine 感）
- 超现实化（夸张物理、超人动作）
- 过度戏剧化（慢动作、超级英雄力）

必须主动加入 Negative Constraints 压制。**真正高级的视频不是"好看"，而是"像真的"。**

### 平台适配

| 平台 | Prompt长度 | 特点 |
|------|-----------|------|
| **Seedance 2.0** | ≤500字符 | 对运动和摄影语言敏感，吃时间轴格式，注意力会稀释 |
| **Kling 3.0** | ~2000字符 | 对顺序不敏感，人物一致性更好 |
| **Veo / Sora / Runway** | 灵活 | 通用框架适用 |

### 8步互动流程

不要一次性输出完整Prompt，通过8步互动与用户共同构建：

1. **视频本质**：电影？广告？体育直播？MV？纪录片？
2. **真实感来源**：ESPN？Netflix？GoPro？TikTok？王家卫？
3. **镜头系统**：一镜到底？手持？稳定器？长焦？
4. **运动逻辑**：写实？电影化？慢动作？克制？
5. **光影系统**：体育馆灯光？霓虹？自然光？
6. **节奏结构**：慢热？高潮？卡点？呼吸感？
7. **声音系统**：解说？环境音？音乐？ASMR？
8. **生成Prompt**：按10层框架组装

### 连续视频规则

- **多镜头连续**：后续Prompt必须自动继承人物外观、摄影风格、光影系统、世界观
- **时间轴控制**：用时间块格式固定事件顺序、稳定动作逻辑
- **一镜到底**比多镜头切换更容易保持一致性（镜头切换是AI视频的露馅重灾区）

### 典型视频类型的真实感锚点

| 类型 | 真实感参考 | 镜头特征 | 光影特征 | 声音特征 |
|------|-----------|---------|---------|---------|
| UFC体育 | ESPN/PPV直播 | 体育长焦、手持微抖、推焦呼吸 | 体育馆顶灯、皮肤汗光 | 观众欢呼、打击声、解说 |
| 音乐MV | 演唱会多机位 | 快剪、无人机、稳定器 | 激光、霓虹、频闪 | EDM/KPOP、鼓点卡点 |
| 纪录片 | Netflix/BBC | 手持、自然跟拍 | 自然光、实地环境光 | 环境音、采访收音 |
| 商业广告 | Sony/Apple | 精密运动控制、微距 | 工作室光、产品光 | 品牌音乐、ASMR细节 |
| 王家卫风格 | 花样年华/2046 | 缓推、手持、长焦 | 暖光、霓虹、漏光 | 环境音乐、雨声 |
| GoPro/运动 | 极限运动实拍 | 超广角、头部固定 | 自然光、高速快门 | 风声、呼吸、环境 |

### 文件结构

```
├── CLAUDE.md                        — 渐进式披露（本文件）
├── README.md                        — 项目说明（中英双语）
├── methodology.md                   — 完整方法论文档（10层框架详解）
├── references/
│   ├── ufc-broadcast-case-study.md  — UFC广播物理学案例解析
│   └── human-finite-video-methodology.md — 人类有限视频方法论（Layer 11）
├── .github/
│   └── copilot-instructions.md      — Copilot/Codex兼容
└── LICENSE                          — MIT
```

### 关联项目

- **[human-finite-video](https://github.com/ARTHUR-BBU/human-finite-video)** — 哲学层：有限性方法论，本项目的Layer 11（观察者身份定义）
- **[weight-thinking](https://github.com/ARTHUR-BBU/weight-thinking)** — 同源方法论：锚点=边界，权重=倾向

---

## 🇬🇧 English Version

### What Is This?

An industrial control system for AI video prompts. The core idea: a normal prompt tells the model "what happens." An industrial prompt tells the model "what system this happens in."

### The 10-Layer Control Framework

This is the heart of the system. Every video prompt must be controlled layer by layer:

| Layer | Control | Priority | Description |
|-------|---------|----------|-------------|
| **1. Video Identity** | Video type | ★★★ | Film? Ad? Sports broadcast? MV? Documentary? Sets the entire system's tone |
| **2. Reality Goal** | What real system to emulate | ★★★ | ESPN live? Netflix? GoPro? TikTok? Locking a "reality reference" is 10x more effective than writing "realistic" |
| **3. Camera System** | Camera language | ★★★ | One-take? Handheld? Gimbal? Telephoto? Drone? POV? |
| **4. Lighting System** | Lighting setup | ★★☆ | Arena lights? Neon? Natural? Concert lasers? |
| **5. Physics System** | Physical rules | ★★★ | Weight transfer, impact reactions, human balance — AI fails here most |
| **6. Character Consistency** | Character lock | ★★★ | Exact appearance/clothing/body from reference image, prevent drift |
| **7. Timeline Blocks** | Action timeline | ★★★ | 00:00-00:03 do X, 00:03-00:07 do Y — Seedance loves this |
| **8. Audio Design** | Sound layer | ★★☆ | Ambient? Commentary? Music? ASMR? |
| **9. Negative Constraints** | Anti-AI constraints | ★★★ | not CGI / not game / not cinematic — more important than positive descriptions |
| **10. Final Visual Goal** | One-line summary | ★★☆ | Final visual target, echoing Reality Goal |

**Priority principle**: The model first decides "what kind of video this is," then "what happens in it." So Layers 1-3 + Layer 9 matter more than action descriptions.

### Core Innovation: Broadcast Physics

A breakthrough from UFC prompt engineering — adding "TV signal characteristics" dramatically boosts perceived authenticity:

- **sports-lens optics** — telephoto sports lens characteristics
- **focus breathing** — subtle focus shift when zooming
- **compression artifacts** — broadcast compression / bitrate loss
- **broadcast sharpening** — broadcast sharpening
- **mild motion blur** — motion blur from fast movement
- **sensor noise** — visible sensor noise

The principle: the human brain instinctively recognizes "this is a TV signal" and therefore trusts the image. You're not making it prettier — you're hacking the brain's authenticity detection.

### Anti-AI Constraints (Critical)

AI video models default to:
- Cinematic grading
- Unreal Engine look
- Exaggerated physics / superhuman actions
- Over-dramatization (slow motion, superhero force)

You must actively add Negative Constraints to suppress these. **The best AI video isn't "pretty" — it's "believable."**

### Platform Compatibility

| Platform | Prompt Length | Notes |
|----------|--------------|-------|
| **Seedance 2.0** | ≤500 chars | Sensitive to motion/camera language, loves timeline format, attention dilutes with length |
| **Kling 3.0** | ~2000 chars | Order-insensitive, better character consistency |
| **Veo / Sora / Runway** | Flexible | General framework applies |

### 8-Step Interactive Workflow

Don't output the full prompt at once. Build it collaboratively through 8 steps:

1. **Video identity**: Film? Ad? Sports? MV? Documentary?
2. **Reality source**: ESPN? Netflix? GoPro? Wong Kar-wai?
3. **Camera system**: One-take? Handheld? Gimbal? Telephoto?
4. **Motion logic**: Realistic? Cinematic? Slow-mo? Restrained?
5. **Lighting**: Arena? Neon? Natural?
6. **Rhythm**: Slow burn? Climax? Beat-sync? Breathing?
7. **Sound**: Commentary? Ambient? Music? ASMR?
8. **Generate**: Assemble using the 10-layer framework

### Continuous Video Rules

- **Multi-shot sequences**: Subsequent prompts must inherit character appearance, camera style, lighting, world design
- **Timeline control**: Use time blocks to fix event order and stabilize action logic
- **One continuous shot** is easier to keep consistent than multi-angle cuts (cuts are where AI video breaks down most)

### Realism Anchors by Video Type

| Type | Reality Reference | Camera Traits | Lighting Traits | Sound Traits |
|------|------------------|---------------|-----------------|--------------|
| UFC Sports | ESPN/PPV live | Sports telephoto, handheld micro-shake, focus breathing | Arena overhead, skin sweat highlights | Crowd roar, impact sounds, commentary |
| Music MV | Concert multi-cam | Quick cuts, drone, gimbal | Laser, neon, strobe | EDM/KPOP, beat sync |
| Documentary | Netflix/BBC | Handheld, natural follow | Natural light, location ambient | Environment sounds, interview audio |
| Commercial | Sony/Apple | Motion control, macro | Studio light, product light | Brand music, ASMR details |
| Wong Kar-wai Style | In the Mood for Love | Slow push, handheld, telephoto | Warm light, neon, light leaks | Ambient music, rain |
| GoPro/Action | Extreme sports real footage | Ultra-wide, head-mount | Natural light, fast shutter | Wind, breathing, environment |

### Files

```
├── CLAUDE.md                        — Progressive disclosure
├── README.md                        — This file (bilingual)
├── methodology.md                   — Complete methodology (10-layer deep dive)
├── references/
│   ├── ufc-broadcast-case-study.md  — UFC broadcast physics case study
│   └── human-finite-video-methodology.md — Finite video methodology (Layer 11)
├── .github/
│   └── copilot-instructions.md      — Copilot/Codex compatible
└── LICENSE                          — MIT
```

### Related Projects

- **[human-finite-video](https://github.com/ARTHUR-BBU/human-finite-video)** — Philosophical layer: finiteness methodology, this project's Layer 11 (observer identity)
- **[weight-thinking](https://github.com/ARTHUR-BBU/weight-thinking)** — Same philosophical root: anchors = boundaries, weights = tendencies

## License

MIT
