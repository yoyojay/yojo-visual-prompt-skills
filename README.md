# YOJO 图片视觉提示词 Skill 库｜YJ-VISUAL Series

> 一组面向图像生成模型的编号化视觉提示词 Skill，每个 Skill 都附带样图、使用示例与可直接调用的 `SKILL.md`。

🔗 **更多 AI 创作工具与完整 Skill 库，请访问 [yojo.yingmind.com](https://yojo.yingmind.com)。**

---

## 这是什么

本仓库是 **小宙的AI创业学堂｜YOJO AIcademy** 的图片视觉提示词 Skill 系列，由 **小宙老师** 整理。所有 Skill 统一编号为 `YJ-VISUAL-xxx`，可直接安装到 WorkBuddy、Claude Code、Codex 等支持 `SKILL.md` 的 Agent 平台。

每个 Skill 都遵循 **PIE** 结构：

- **P**rompt：视觉风格与生成目标的一句话定义
- **I**nstruction：执行规则、画幅、色彩、品牌签名等硬约束
- **E**xample：典型使用场景与样图参考

---

## 编号规则

```
YJ-VISUAL-001-photo-paper-sculpture-poster
│    │        │   │
│    │        │   └── 技能短名（英文 slug）
│    │        └────── 三位序号，按发布顺序递增
│    └─────────────── 系列名：图片视觉提示词
└──────────────────── YOJO 品牌前缀
```

---

## 技能清单

| 编号 | 技能 | 说明 | 样图 |
|------|------|------|------|
| **YJ-VISUAL-001** | [摄影 × 纸雕海报](skills/YJ-VISUAL-001-photo-paper-sculpture-poster/) | 单张 3:4 垂直海报，上半部保留摄影，下半部重构为手工层叠纸雕拼贴 | [![YJ-VISUAL-001](skills/YJ-VISUAL-001-photo-paper-sculpture-poster/assets/preview.jpg)](skills/YJ-VISUAL-001-photo-paper-sculpture-poster/) |

---

## 使用方法

### 安装单个 Skill

把下面这段话发给支持 Skills 的 AI Agent：

```text
请安装这个 Skill：https://github.com/yoyojay/yojo-visual-prompt-skills/tree/main/skills/YJ-VISUAL-001-photo-paper-sculpture-poster
```

### 使用示例

```text
用 YJ-VISUAL-001，把我这张海边电车的照片做成摄影 × 纸雕海报。
```

```text
用 YJ-VISUAL-001，把这组旅行照片每张都转成 3:4 的纸雕海报。
```

---

## 目录结构

```
yojo-visual-prompt-skills/
├── README.md                              # 本文件
├── pie-catalog.json                       # Skill PIE 同步清单
└── skills/
    └── YJ-VISUAL-001-photo-paper-sculpture-poster/
        ├── SKILL.md                       # 技能主体
        └── assets/
            └── preview.jpg                # 样图
```

---

## 关于作者

- **作者**：小宙老师
- **品牌**：小宙的AI创业学堂｜YOJO AIcademy
- **愿景**：把可复用的视觉创作方法封装成 Agent 可直接调用的技能资产。

---

## 获取更多

- 🌐 门户网址：[yojo.yingmind.com](https://yojo.yingmind.com)
- 📦 影视 Skill 库：[yojo-film-skills](https://github.com/yoyojay/yojo-film-skills)
- 🏛️ 建筑 Skill 库：[YOJO-Architect-Distillation](https://github.com/yoyojay/YOJO-Architect-Distillation)

---

*本仓库技能统一以 **YOJO** 品牌整理提供，采用 MIT 协议开源。*
