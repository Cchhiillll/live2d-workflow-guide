# Live2D 完整生产流程

这份文档用于说明：如何从 0 开始制作自己的 Live2D 数字人模型，并最终接入当前项目右侧数字人区域。

---

## 0. 明确目标

建议 v1 目标：

```text
半身 Live2D 数字人
支持眨眼、嘴型、呼吸、头部转动、身体轻微摆动
支持 3-5 个表情
支持 2-3 个动作
能导出 model3.json / moc3
能接入当前项目右侧数字人区域
```

最终交付物建议：

```text
角色名/
  角色名.model3.json
  角色名.moc3
  textures/
  motions/
  expressions/
  physics3.json
  pose3.json
  角色名.png
```

其中必须有：

```text
角色名.model3.json
角色名.moc3
textures/
```

可选但强烈建议有：

```text
motions/
expressions/
physics3.json
pose3.json
角色名.png
```

---

## 1. 角色设计

先定义角色设定：

```text
角色定位：AI 助理 / 项目经理 / 客服 / 分析师
性格：冷静 / 温柔 / 专业 / 活泼
画风：二次元 / 科技感 / 半写实
服装：西装 / 未来感制服 / casual
色彩：黑白灰 / 蓝紫科技 / 暖色亲和
使用场景：聊天、任务查询、统计展示、办事反馈
```

AI 可以辅助生成：

- 人设
- 服装方案
- 立绘参考
- 表情参考
- 姿势参考
- 多套风格探索

---

## 2. 原画与 PSD 分层

Live2D 不是直接拿一张合成图就能高质量动起来，核心是 **分层 PSD**。

原则：

> 凡是要动的东西，都必须单独一层。

### 推荐 PSD 图层

```text
头部
  脸
  左眼
  右眼
  左眼皮
  右眼皮
  左瞳孔
  右瞳孔
  左眉
  右眉
  鼻子
  嘴上唇
  嘴下唇
  口腔
  牙齿 / 舌头

头发
  前发
  左侧发
  右侧发
  后发
  发梢若干

身体
  脖子
  身体
  左肩
  右肩
  左臂
  右臂
  衣服
  领口
  装饰物
```

### PSD 注意事项

- 图层命名清晰，不要使用 `Layer 1` 这类无意义名称。
- 不要大量使用 Photoshop 特效图层。
- 遮挡区域要补全，例如头发后面的脸、衣服后面的身体。
- 左右对称部位尽量分开。
- 建议画布高度 3000px - 6000px。
- 背景不要放进 PSD，背景单独处理。

---

## 3. AI 辅助拆层

如果只有一张角色图，可以用 AI 辅助拆 PSD。

可研究工具：

- See-through  
  https://github.com/shitagaki-lab/see-through

- ComfyUI-See-through  
  https://github.com/jtydhr88/ComfyUI-See-through

- VTuber2D.AI  
  https://vtuber2d.ai/

这些工具可以尝试完成：

```text
单张图
→ 自动拆头发、脸、眼睛、嘴、身体、服装
→ 补全部分遮挡
→ 输出分层 PSD
```

注意：

> AI 拆层只是起点，不等于可上线 Live2D 模型。后面仍然需要人工检查、修图和绑定。

---

## 4. 导入 Live2D Cubism Editor

把 PSD 导入 Live2D Cubism Editor。

开始处理：

```text
PSD 导入
→ 图层整理
→ 部件分类
→ 生成 ArtMesh
→ 建 Deformer 层级
```

推荐 Deformer 结构：

```text
Root
  Body
    Head
      Face
      Eyes
      Brows
      Mouth
      HairFront
      HairSide
    Torso
    Arms
```

---

## 5. 建模绑定

核心参数建议至少做这些：

```text
ParamAngleX        头左右
ParamAngleY        头上下
ParamAngleZ        头倾斜
ParamBodyAngleX    身体左右
ParamBodyAngleY    身体上下
ParamBodyAngleZ    身体倾斜

ParamEyeLOpen      左眼开合
ParamEyeROpen      右眼开合
ParamEyeBallX      眼球左右
ParamEyeBallY      眼球上下

ParamMouthOpenY    嘴巴开合
ParamMouthForm     嘴型变化

ParamBrowLY        左眉上下
ParamBrowRY        右眉上下

ParamBreath        呼吸
```

建议建模顺序：

```text
1. 先做脸部基础变形
2. 做眼睛开合
3. 做嘴巴开合
4. 做头部 X / Y / Z
5. 做身体 X / Y / Z
6. 做头发物理
7. 做衣服 / 配饰物理
8. 做表情
9. 做动作
```

建议不要一上来就做复杂动作，先保证基础驱动稳定。

---

## 6. 表情与动作

### 表情建议

至少准备：

```text
normal
smile
thinking
surprised
serious
```

导出后类似：

```text
expressions/
  smile.exp3.json
  thinking.exp3.json
  serious.exp3.json
```

### 动作建议

至少准备：

```text
idle
greeting
thinking
speaking
```

导出后类似：

```text
motions/
  idle.motion3.json
  greeting.motion3.json
  thinking.motion3.json
```

---

## 7. 物理效果

建议制作：

```text
头发轻微摆动
胸口 / 身体呼吸
衣服配饰轻微摆动
耳饰 / 发饰摆动
```

导出文件：

```text
physics3.json
```

物理效果会明显影响模型是否有“活着”的感觉。

---

## 8. Texture Atlas

导出前需要整理纹理图集。

注意：

- 不要让部件超出纹理边界。
- 透明边缘不要被裁掉。
- 纹理尺寸建议 2048 或 4096。
- 模型太大时要注意网页加载性能。

---

## 9. 导出 Web 可用模型

在 Live2D Cubism Editor 中导出：

```text
File
→ Export for Embedded Use
→ Export as MOC3 file
```

核心导出文件：

```text
.moc3
.model3.json
textures/
```

建议同时导出：

```text
physics3.json
pose3.json
userdata3.json
motions/
expressions/
```

官方文档：

- MOC3 / Motion3 导出说明  
  https://docs.live2d.com/en/cubism-editor-manual/export-moc3-motion3-files/

- Cubism SDK for Web  
  https://docs.live2d.com/en/cubism-sdk-manual/cubism-sdk-for-web/

---

## 10. 本地测试

导出后先用 Cubism Viewer 或项目本地环境测试。

检查项：

```text
模型是否正常加载
纹理是否完整
眨眼是否自然
嘴巴是否能正常开合
头部转动是否破图
身体呼吸是否自然
头发物理是否过度
表情是否正常
动作是否能播放
网页端性能是否稳定
```

不要直接丢到项目里才发现模型本身有问题。

---

## 11. 接入当前项目

假设角色叫：

```text
ChillAvatar
```

模型目录建议放在：

```text
web/public/sentio/characters/custom/ChillAvatar/
```

目录结构：

```text
web/public/sentio/characters/custom/ChillAvatar/
  ChillAvatar.png
  ChillAvatar.model3.json
  ChillAvatar.moc3
  textures/
  motions/
  expressions/
  physics3.json
  pose3.json
```

当前项目加载逻辑要求：

```text
角色 name = ChillAvatar
模型文件 = ChillAvatar.model3.json
```

所以最好统一命名：

```text
文件夹名：ChillAvatar
model3.json：ChillAvatar.model3.json
预览图：ChillAvatar.png
```

然后在项目常量中注册：

```ts
export const SENTIO_CHARACTER_CUSTOM_PATH = "sentio/characters/custom";

export const SENTIO_CHARACTER_CUSTOM_MODELS: string[] = [
  "ChillAvatar"
];
```

右侧数字人设置里就可以选择这个模型。

---

## 12. 质量验收标准

一个合格的 Live2D 模型至少要满足：

```text
能正常加载 model3.json
没有纹理丢失
眨眼自然
嘴型可被语音驱动
头部转动不破脸
身体呼吸自然
头发有轻微物理
表情切换正常
动作播放正常
网页端性能稳定
```

---

## 推荐工作流

最稳路线：

```text
AI 生成角色设定 / 立绘参考
→ 人工或 AI 辅助拆 PSD
→ 人工修 PSD
→ Live2D Cubism Editor 绑定
→ 导出 model3.json / moc3
→ 接入当前项目
→ 右侧数字人设置里切换
```

一句话总结：

> AI 可以帮你做角色设计、原画、拆层和补图；但最终可用的 Live2D 模型，仍然建议通过 Live2D Cubism Editor 绑定并导出。

