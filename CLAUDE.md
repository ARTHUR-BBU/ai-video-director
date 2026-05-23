# CLAUDE.md

# AI Video Director — AI视频工业化控制系统

10层控制框架，从"描述内容"到"定义系统"的高阶Prompt工程方法论。

## 核心认知

普通Prompt告诉模型"发生了什么"。工业级Prompt告诉模型"这在什么系统里发生"。

AI视频最大的问题不是"不够好看"，而是"太好看"。AI默认就会搞出cinematic grading、Unreal Engine感、夸张物理。所以Negative Constraints比正面描述更重要。

## 10层控制框架

| 层级 | 控制内容 | 优先级 |
|------|---------|--------|
| 1. Video Identity | 视频本质类型（电影/广告/体育/MV/纪录片...） | ★★★ |
| 2. Reality Goal | "像什么现实系统"（ESPN直播/Netflix/GoPro...） | ★★★ |
| 3. Camera System | 镜头语言（一镜到底/手持/稳定器/无人机...） | ★★★ |
| 4. Lighting System | 光影系统 | ★★☆ |
| 5. Physics System | 物理规则（重量传递、冲击反应、人体平衡） | ★★★ |
| 6. Character Consistency | 人物外观/服装/体型锁定 | ★★★ |
| 7. Timeline Blocks | 时间轴动作块 | ★★★ |
| 8. Audio Design | 声音层 | ★★☆ |
| 9. Negative Constraints | 禁止AI化 | ★★★ |
| 10. Final Visual Goal | 最终视觉目标 | ★★☆ |

**分层优先级原则**：Reality Goal + Camera + Negative Constraints 比动作描述更重要。

## 广播物理学（Broadcast Physics）

加入"电视信号特征"能极大提升真实感——人脑会本能识别"这是电视信号"，从而信任画面：
- focus breathing（推焦呼吸感）
- compression artifacts（广播压缩）
- broadcast sharpening（广播锐化）
- mild motion blur（运动拖影）
- sensor noise（传感器噪点）

## 平台差异

- **Seedance 2.0**：对运动和摄影语言敏感，吃时间轴格式，Prompt控制在500字符以内
- **Kling 3.0**：支持更长文本（~2000字符），对顺序不敏感，人物一致性更好

## 使用流程

8步互动：视频本质→真实感来源→镜头系统→运动逻辑→光影→节奏→声音→生成Prompt。每一步提供选项让用户选，不替用户决定。

## 与其他项目的关系

- **[human-finite-video](https://github.com/ARTHUR-BBU/human-finite-video)** — 哲学层（有限性方法论），本项目的Layer 11
- **[weight-thinking](https://github.com/ARTHUR-BBU/weight-thinking)** — 同源方法论：锚点=边界，权重=倾向
