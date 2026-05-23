# UFC Broadcast Seedance 2.0 Prompt — 工业级案例解析

来源：Seedance 2.0 社区，被公认为接近"AI 视频工业化控制语言"的标杆 Prompt。

## 完整 Prompt

```
15-second ultra-realistic live UFC broadcast video, one continuous shot, no cuts. Use the provided image as the exact first frame. Preserve the man on the left's exact face, likeness, yellow backwards hat, beige overshirt, green shirt, jeans, body proportions, and outfit. Preserve Sean Strickland's likeness, UFC gloves, fight shorts, posture, and realistic fighter build. Important visual goal: This must look like a real live sports television broadcast captured by a professional ringside camera at a UFC event, not a video game, not CGI, not a cinematic action film, and not stylized animation. The image quality, motion, lighting, and physical behavior should feel exactly like authentic UFC broadcast footage. Realism requirements: Real broadcast camera behavior with slight handheld micro-movements from a ringside operator. Real sports-lens optics with natural depth of field, slight focus breathing, mild broadcast sharpness, and subtle compression artifacts. Real arena lighting only, with overhead UFC event lights creating authentic skin shine, sweat highlights, and realistic shadows. Natural human skin texture, pores, facial detail, beard texture, fabric folds, glove texture, denim texture, and canvas texture. Realistic body mechanics and authentic MMA movement. Every strike, recoil, slip, guard adjustment, clinch, and step must obey real human balance and weight transfer. Realistic impact reactions only. No exaggerated snapping, no ragdoll motion, no superhero force. Sweat spray should be subtle and physically believable under arena lights. The crowd, fence, judges, and cameras should feel like a real live event environment, with slight background blur and natural movement. Include subtle TV broadcast imperfections such as mild motion blur from fast movement, slight sensor noise, minor interlacing/compression feel, and realistic live-broadcast color reproduction. Do not let anything look like a game cutscene, Unreal Engine render, 3D animation, or synthetic sports sim footage. Scene: UFC 328 inside a packed arena, Octagon cage, roaring crowd, official UFC broadcast presentation, cage fence visible, judges and camera operators outside the cage, realistic canvas sponsors, overhead truss lighting, and a tense live-event atmosphere. The camera remains inside the Octagon area in one continuous broadcast-style shot, slightly handheld and subtly tracking the fighters. The fight is brutal, intense, and physical, but fully realistic. No gore. No blood spray. No exaggerated injuries. 00:00–00:03 Start from the exact first frame. The man on the left has just landed a heavy punch on Sean Strickland. Strickland recoils realistically from the impact, his head turning slightly and sweat flicking into the air under the lights. The man on the left regains stance naturally, stepping forward with control and balance. Narrator 1, excited professional UFC broadcast voice: "Ohhh! Chris First just cracked Sean Strickland clean!" 00:03–00:07 Sean Strickland quickly resets and answers with a sharp jab and low kick. Chris blocks high, absorbs the kick, and moves forward. Both men circle at close range with gloves up, shoulders tight, eyes locked. The camera subtly pushes in while keeping the live-broadcast feel. Narrator 2: "Strickland fires back, but Chris is pressing him hard here!" 00:07–00:11 Chris throws a compact combination: left hook to the body, right hand upstairs, then closes distance and shoves Strickland into the fence in a rough clinch exchange. The fence flexes slightly. Strickland covers up, staying composed but visibly pressured. Movement stays grounded, fast, and believable. Narrator 1: "This is a brutal exchange! Chris First is making this a real fight!" 00:11–00:15 They separate and immediately trade again. Strickland steps in with a punch, Chris slips just enough and lands a clean counter right. Strickland stumbles backward realistically but stays upright. The crowd erupts. Chris keeps his guard up and advances as the camera holds both men in frame like a real TV operator following the action. Narrator 2: "What a moment at UFC 328! Chris First is going toe-to-toe with Sean Strickland!" Audio and presentation: Include authentic arena crowd noise, cage-side atmosphere, shoe movement on canvas, glove impacts, light fence rattle, and professional live commentary audio. The narrator delivery should sound like real sports commentators calling a UFC fight on live television. Keep the UFC-style lower-third and broadcast presentation visible when natural, but do not let graphics cover the fighters' faces. Negative constraints: No video game look. No CGI look. No plastic skin. No over-dramatic cinematic grading. No slow motion. No jump cuts. No impossible camera moves. No fantasy effects. No exaggerated hit reactions. No extra fighters. No gore. No blood splatter. No cartoonish physics. Overall target: A hyper-authentic, live UFC television broadcast clip that feels indistinguishable from real footage captured during a brutal fight inside the Octagon.
```

## 为什么这是顶级 Prompt

### 1. 它在定义"系统"而非"内容"
不是"两人打架"，而是"模拟一个真实的 UFC 电视直播系统"。

### 2. Broadcast Physics — 广播物理学（核心创新）
- **sports-lens optics**: 体育长焦镜头的光学特征（不是电影级浅景深）
- **focus breathing**: 推焦时焦距微呼吸感
- **compression artifacts**: 电视压缩、码率损失、轻微 interlacing
- **broadcast sharpening**: 广播锐化
- **sensor noise**: 传感器噪点
- **mild motion blur**: 运动拖影

人脑本能识别"电视信号" → 信任画面真实性。

### 3. 反 AI 化（灵魂）
AI 默认倾向：电影化、游戏化、Unreal Engine 化、超现实化。
Prompt 大量重复 "not video game / not CGI / not cinematic / not Unreal Engine" 来压制。

### 4. 动作物理系统
- weight transfer（重量传递）
- recoil（冲击后坐）
- guard adjustment（防守调整）
- clinch（近身缠斗）
- human balance（人体平衡）

逼 AI "不要演戏，要像 UFC 选手"。

### 5. 时间轴控制
00:00–00:03 / 00:03–00:07 / 00:07–00:11 / 00:11–00:15
固定事件顺序、稳定动作逻辑、降低漂移。Seedance 非常吃这个。

### 6. One Continuous Shot
强制时空统一，避免 AI 镜头切换时的变脸/变装/空间错乱。

### 7. 人物精确锁定
从参考图精确继承：face, likeness, hat, overshirt, shirt, jeans, body proportions, outfit。每个细节都列出来。

## Prompt 结构拆解

```
[Identity]        15-second ultra-realistic live UFC broadcast video
[Shot Mode]       one continuous shot, no cuts
[Character Lock]  Preserve [角色] exact face, likeness, [服装], body proportions
[Reality Goal]    must look like real live sports TV broadcast... not game/CGI/cinematic
[Camera Physics]  real broadcast camera behavior, sports-lens optics, focus breathing, compression
[Lighting]        real arena lighting, overhead UFC event lights, skin shine, sweat
[Texture]         natural skin texture, pores, beard, fabric folds, glove/denim/canvas texture
[Physics]         realistic body mechanics, weight transfer, impact reactions
[Environment]     packed arena, Octagon, crowd, judges, cameras, canvas sponsors
[Negative]        not game/CGI/plastic/cinematic/slow-mo/exaggerated
[Timeline]        4 blocks × 3-4 seconds each
[Audio]           crowd noise, cage atmosphere, glove impacts, live commentary
[Final Goal]      hyper-authentic UFC broadcast clip indistinguishable from real footage
```

## 可复用的模式

从 UFC Prompt 提取的通用模式，适用于任何视频类型：

1. **先锁定现实参考源**（"像 ESPN 直播"比"很真实"有效 10 倍）
2. **定义摄影/光学系统**而非只描述画面
3. **加入信号特征**来欺骗人脑的"真实感检测"
4. **时间轴块**控制动作顺序和节奏
5. **大量 Negative Constraints** 压制 AI 默认倾向
6. **一镜到底**比多镜头切换更容易保持一致性
7. **最终一句总结**回扣 Reality Goal
