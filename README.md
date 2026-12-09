# ip-xingxiang

一个 Codex 技能，覆盖从人物原型、品牌 IP 提案到中文文章配图的三个工作流。可单独使用任意一种，也可将确认后的个人原型接入品牌提案。

| 你手上的素材 | 可以交付 | 调用示例 |
| --- | --- | --- |
| 已获授权的人像照片 | 卡通原型、头像、表情与动作素材 | 使用 $ip-xingxiang，把这张照片做成卡通头像。先让我选风格，确认原型后再扩展六个表情。 |
| 已确定的角色母图 | 场景主视觉、灵感板、二维与三维三视图、节日场景、周边展示 | 使用 $ip-xingxiang，以这张角色图为母图做品牌全案，先做第一张横版主视觉。 |
| 中文文章或一个观点 | 段落配图规划、小黑手绘正文插画 | 使用 $ip-xingxiang，为下面的文章规划四张小黑配图，先给出插入位置和每张图的核心动作。 |

在 Codex 中启用插件 ip-xingxiang，附上素材并发送上表示例。实际出图需要可用的图像生成工具。手动安装技能时，将 skills/ip-xingxiang 整个目录复制到用户技能目录，保留 modules 子目录。插件入口位于 .codex-plugin/plugin.json。

## 来源

个人角色资产流程来自 [DoraRabbitYan/personal-ip-image-pack](https://github.com/DoraRabbitYan/personal-ip-image-pack)，品牌全案来自用户提供的 ip-quanan-skill，小黑插画来自 [Ian 的 ian-xiaohei-illustrations](https://github.com/helloianneo/ian-xiaohei-illustrations)。上游授权与素材使用说明按各模块分别适用。

## 仓库用途

生成ip形象以及对应动画和视频。本技能提供角色设定、视觉素材与配图，供后续动画和视频制作使用。
