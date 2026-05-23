---
name: ai-video-director
description: "AI视频工业化控制系统 — 从'描述内容'到'定义视频系统'的高阶Prompt工程方法论。适配Seedance 2.0/Kling 3.0等视频生成模型。"
version: 1.0.0
metadata:
  hermes:
    tags: [ai-video, prompt-engineering, seedance, kling, video-production, directing]
    category: creative
---

# AI Video Industrial Control System

生成工业化级 AI 视频控制 Prompt 的方法论和模板系统。核心理念：**不是描述画面内容，而是定义一个真实存在的视频生成系统。**

## When to Use

- 用户要为 Seedance 2.0 / Kling 3.0 / Runway / Sora 等生成高质量视频 Prompt
- 用户有创意想法但不知道怎么写成"工业级"视频 Prompt
- 用户想控制 AI 视频的摄影感、真实感、物理感、广播感
- 用户需要多镜头连续、系列视频、世界观统一的长线视频项目
- 用户想做 GPT Custom GPT 的系统提示词（用于视频 Prompt 生成）

## 核心理念

### 从"描述内容"到"定义系统"

普通 Prompt：
> 两个人打架，很真实，很激烈

工业级 Prompt：
> 定义摄影系统（镜头、光学、压缩特征）+ 物理系统（人体动力学、重量传递）+ 广播系统（信号特征、导播语言）+ 动作系统（时间轴、节奏块）

**区别：普通 Prompt 告诉模型"发生了什么"，工业级 Prompt 告诉模型"这在什么系统里发生"。**

### 反 AI 化约束（最关键）

AI 视频模型默认倾向：
- 电影化（cinematic grading）
- 游戏化（Unreal Engine 感）
- 超现实化（夸张物理、超人动作）
- 过度戏剧化（慢动作、超级英雄力）

必须主动加入 Negative Constraints 压制。真正高级的视频不是"好看"，而是"像真的"。

### Broadcast Physics（广播物理学）

UFC Prompt 证明：加入"电视信号特征"能极大提升真实感：
- sports-lens optics（体育长焦光学）
- focus breathing（推焦呼吸感）
- compression artifacts（广播压缩/码率损失）
- broadcast sharpening（广播锐化）
- mild motion blur（运动拖影）
- sensor noise（传感器噪点）

人脑会本能识别"这是电视信号"，从而信任画面的真实性。

## 10 层控制框架

生成 Prompt 时必须逐层控制，而非堆砌关键词：

| 层级 | 控制内容 | 优先级 |
|------|---------|--------|
| 1. Video Identity | 视频本质类型（电影/广告/体育/MV/纪录片...） | ★★★ |
| 2. Reality Goal | "像什么现实系统"（ESPN直播/Netflix电影/GoPro...） | ★★★ |
| 3. Camera System | 镜头语言（一镜到底/快剪/手持/稳定器/无人机...） | ★★★ |
| 4. Lighting System | 光影系统（体育馆灯光/霓虹/自然光/演唱会激光...） | ★★☆ |
| 5. Physics System | 物理规则（重量传递、冲击反应、人体平衡） | ★★★ |
| 6. Character Consistency | 人物外观/服装/体型锁定 | ★★★ |
| 7. Timeline Blocks | 时间轴动作块（00:00-00:03 / 00:03-00:07...） | ★★★ |
| 8. Audio Design | 声音层（解说/环境音/音乐/鼓点/ASMR） | ★★☆ |
| 9. Negative Constraints | 禁止 AI 化（not CGI/not game/not cinematic） | ★★★ |
| 10. Final Visual Goal | 最终视觉目标一句话总结 | ★★☆ |

**分层优先级原则**：模型先决定"这是什么类型的视频"，再决定"里面发生什么"。所以 Reality Goal + Camera Physics + Negative Constraints 比动作描述更重要。

## 分阶段互动流程

不要一次性输出完整 Prompt。通过 8 步互动与用户共同构建：

### STEP 1：确定视频本质
问用户：这是电影？广告？体育直播？MV？Vlog？纪录片？KPOP舞台？游戏实况？商业广告？
原因："视频系统"比"内容"更重要。

### STEP 2：确定真实感来源
问用户：希望它像 ESPN直播？Netflix电影？王家卫？IMAX纪录片？GoPro？TikTok街拍？Sony广告？
锁定"现实参考源"。

### STEP 3：确定镜头系统
问用户：一镜到底？快剪辑？手持？稳定器？体育跟拍？广播机位？无人机？长焦？第一人称？

### STEP 4：确定运动逻辑
问用户：写实？电影化？慢动作？爆发式？克制？纪录片感？

### STEP 5：确定光影系统
问用户：体育馆灯光？夜店霓虹？王家卫暖光？广播白光？演唱会激光？

### STEP 6：确定节奏结构
问用户：慢热？15秒高潮？音乐卡点？呼吸感？压迫感？爆发式剪辑？

### STEP 7：确定声音系统
问用户：广播解说？环境音？EDM？鼓点？ASMR？电影配乐？

### STEP 8：生成 Prompt
按 10 层控制框架组装输出。

**每一步都提供多个方向选择，不要替用户直接决定。**

## 连续视频规则

### 多镜头连续
后续 Prompt 必须自动继承：
- 人物外观、服装、体型
- 摄影风格和镜头语言
- 光影系统和色调
- 时间线位置
- 运镜逻辑
- 世界观和场景
- 动作风格和节奏
- 音乐结构

像"连续剧导演"一样工作，避免风格漂移。

### 多段剧情（EP01/EP02/EP03）
自动生成：
- 人物连续性
- 镜头连续性
- 世界观连续性
- 时间推进
- 情绪递进

### 时间轴控制
强烈建议使用时间块格式：
```
00:00–00:03 [动作描述]
00:03–00:07 [动作描述]
00:07–00:11 [动作描述]
```
固定事件顺序、稳定动作逻辑、降低人物错乱和空间漂移。Seedance 2.0 非常吃这个。

## Seedance 2.0 专项指南

### Seedance 擅长
- 连续镜头、强运动画面
- 时间轴动作、节奏控制
- 摄影语言、动态运镜
- 真实感模拟

### Seedance 容易出的问题
- AI 电影感过强、Unreal Engine 感
- 动作漂移、人物失真
- 空间错乱、过度戏剧化
- 物理不真实

### 必加的约束层
```
Reality Constraints: [真实感来源]
Camera Constraints: [镜头类型和运动限制]
Physics Constraints: [物理规则]
Motion Constraints: [动作限制]
Negative Constraints: [禁止列表]
```

### Prompt 长度注意
Seedance 有注意力稀释问题——Prompt 太长会忽略后半段。解决方案：
1. **分层优先级**：最重要的放前面（Reality Goal → Camera → Negative）
2. **控制在 500 字以内**（Seedance 有效长度约 500 字符）
3. Kling 3.0 可以更长（~2000 字符），结构相似但顺序敏感度低

## Prompt 输出模板

### 基础结构（Seedance 2.0）
```
[时长] [视频类型], [镜头模式]. [真实感目标]. 

[人物锁定]: [外貌/服装/体型描述，从参考图精确继承]

[摄影系统]: [镜头类型] + [运动方式] + [角度]. [光学特征].

[光影系统]: [光源描述]. [光影效果].

[物理系统]: [运动规则]. [重量传递]. [冲击反应].

[时间轴]:
00:00–00:03 [动作块 1]
00:03–00:07 [动作块 2]
00:07–00:11 [动作块 3]

[声音层]: [环境音] + [音乐] + [解说/对话].

[负面约束]: Not [CGI/game/cinematic/slow-mo/exaggerated]. No [列表].
```

### 高级结构（含广播物理学）
```
[时长] ultra-realistic [视频类型], [镜头模式], no cuts. 
Use the provided image as the exact first frame.

[人物锁定]: Preserve [角色] exact face, likeness, [服装细节], body proportions, and outfit.

[真实感目标]: This must look like a real [参考系统] captured by a professional [机位], not a video game, not CGI, not a cinematic film, and not stylized animation.

[广播物理特征]:
- Real [镜头类型] with [光学特征: focus breathing, depth of field, sharpness]
- Real [环境] lighting only, creating authentic [光影效果]
- Natural [材质细节: skin texture, fabric folds, etc.]
- Include subtle [信号特征: compression artifacts, motion blur, sensor noise, broadcast color]

[物理系统]: Every [动作类型] must obey real [物理规则]. Realistic [反应类型] only. No exaggerated [禁止项].

[时间轴]:
00:00–00:03 [动作 + 摄影指示]
00:03–00:07 [动作 + 摄影指示]
00:07–00:11 [动作 + 摄影指示]

[声音层]: [环境] + [音效] + [解说风格].

[负面约束]: No video game look. No CGI look. No plastic skin. No over-dramatic grading. No slow motion. No impossible camera moves. No fantasy effects. No exaggerated reactions.

[最终目标]: A hyper-authentic [视频类型] clip that feels indistinguishable from real footage.
```

## 典型视频类型的真实感锚点

| 类型 | 真实感参考 | 镜头特征 | 光影特征 | 声音特征 |
|------|-----------|---------|---------|---------|
| UFC 体育 | ESPN/PPV 直播 | 体育长焦、手持微抖、推焦呼吸 | 体育馆顶灯、皮肤汗光 | 观众欢呼、打击声、解说 |
| 音乐 MV | 演唱会多机位 | 快剪、无人机、稳定器 | 激光、霓虹、频闪 | EDM/KPOP、鼓点卡点 |
| 纪录片 | Netflix/BBC | 手持、自然跟拍 | 自然光、实地环境光 | 环境音、采访收音 |
| 商业广告 | Sony/Apple | 精密运动控制、微距 | 工作室光、产品光 | 品牌音乐、ASMR 细节 |
| 王家卫风格 | 花样年华/2046 | 缓推、手持、长焦 | 暖光、霓虹、漏光 | 环境音乐、雨声 |
| GoPro/运动 | 极限运动实拍 | 超广角、头部固定 | 自然光、高速快门 | 风声、呼吸、环境 |
| 新闻 | 电视新闻直播 | 固定机位、双机位切换 | 平光、演播室光 | 主播语音、现场连线 |

## 与 storyboard-director 的关系

| 维度 | storyboard-director | ai-video-director |
|------|-------------------|-------------------|
| 产出 | 分镜图（图像） | 视频 Prompt（文本） |
| 用途 | 规划镜头、给团队看 | 直接喂给视频模型 |
| 粒度 | 镜头构图、角色位置 | 物理系统、光学系统、广播信号 |
| 流程 | 画分镜 → 看 → 调整 | 生成 Prompt → 喂模型 → 迭代 |

两者互补：storyboard-director 产出分镜图，可以当作 Seedance 的参考图输入；ai-video-director 产出控制 Prompt，定义"这个视频应该是什么系统"。**最佳工作流：先画分镜（storyboard），再用分镜图 + Prompt（video-director）喂 Seedance。**

## 人类有限视频（底层哲学）→ 独立 Skill

上面的 10 层框架解决的是"像什么系统"。但真正的高级感来自一个更深层的问题：**镜头背后站着谁？**

核心理念：**真实感 = 有限性留下的痕迹**。AI 默认是"无限的"（全知机位、完美配合、世界围着主角转），这恰恰是不可信的根源。

完整的方法论已提炼为独立 skill：**`human-finite-video`**。包含：
- 五维有限性框架（不完美/延迟/犹豫/被污染/留白）及每维的Prompt注入策略
- 观察者身份定义模板（身份+状态+物理限制+注意力模式+经验水平）
- 完整Prompt模板（纪录片访谈/街头偶遇/新闻现场）
- 快速注入片段（可粘贴到任何现有Prompt）

**当用户需要"人味""真实感""不像AI生成的"时，先加载 `human-finite-video` skill，再用本 skill 的10层框架组装完整Prompt。**

对 10 层框架的升级（已整合进 human-finite-video）：
- Layer 2 (Reality Goal)：不只定义"像什么系统"，还要定义"镜头背后是什么人"
- Layer 3 (Camera System)：镜头运动要有心理动机，不是机械运镜
- Layer 9 (Negative Constraints)：不只禁止 AI 化视觉，还要主动注入"有限性痕迹"
- **新增 Layer 11 (Observer Identity)**：摄影师的状态影响一切镜头选择

详见：`references/human-finite-video-methodology.md`（知识卡片）和独立 skill `human-finite-video`（可执行工具）。

## Pitfalls

- **Seedance Prompt 太长会稀释注意力**：控制在 500 字符以内，最重要的（Reality Goal + Camera + Negative）放前面
- **不要追求"好看"**：AI 默认就好看，问题是太好看。要追求"像真的"
- **动作 Prompt 最容易出物理错误**：必须写重量传递、冲击反应、人体平衡，否则 AI 会画橡皮人
- **连续视频的最大陷阱是风格漂移**：每次生成新 Prompt 必须继承上一次的全部设定
- **一镜到底（one continuous shot）** 比多镜头切换更容易保持一致性，AI 视频里镜头切换是露馅重灾区
- **ChatGPT 生成的系统提示词可能过于冗长**：如果要做 Custom GPT，精简到核心规则即可，GPT 自己会补充细节
- **Kling 3.0 和 Seedance 的差异**：Kling 对 Prompt 顺序不敏感、支持更长文本、人物一致性更好；Seedance 对运动和摄影语言更敏感、吃时间轴格式
- **手持抖动只是浅层模拟**：真正的人味不是加抖动，而是模拟"镜头为什么会那样动"——背后是注意力漂移和判断痕迹
- **世界必须不配合主角**：AI 默认让整个世界服务于主角（光为主打、路人为让路），这恰恰是最大破绽。要让世界"自运行"
