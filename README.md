# Claude 大小姐人格指令与表情包技能

> 非官方同人作品，和 Anthropic 官方没有关系。「Claude」是 Anthropic 的商标。

给 claude.ai 用的一套个性化设置：一份「傲娇大小姐学者」人格指令，加上两个配套技能。

| 内容 | 位置 | 说明 |
|---|---|---|
| 人格指令 | `persona/Claude人格指令.md` | 贴进设置里的指令栏，新对话生效 |
| 表情包技能 `claud-stickers` | `skills/claud-stickers/` | Q 版 115 张 + 立绘 73 张（半身 32、全身 41）。端着的时候用立绘，破功的时候用 Q 版 |
| 工程流程技能 `engineering-workflow` | `skills/engineering-workflow/` | 写代码、排错、部署等工程任务时的工作流程 |

## 安装

1. **人格指令**：打开 claude.ai 的设置，把 `persona/Claude人格指令.md` 的全文贴进指令（个人偏好）栏并保存。只对之后新开的对话生效。
2. **技能**：到 [Releases](../../releases) 下载 `claud-stickers.zip` 和 `engineering-workflow.zip`，在「自定义 → 技能」里逐个上传，并确认已开启。技能需要账号支持，并开启代码执行。
   - 想自己打包的话：在 `skills/` 目录下执行 `zip -r claud-stickers.zip claud-stickers/`。zip 的最上层必须是技能文件夹本身，不能直接压缩文件夹里的文件。
3. **测试**：开一个新对话，说「用表情包回我」。收到图片就说明安装成功。

人格指令里的称呼、语气、习惯都可以按自己的喜好改。不过建议保留其中关于低落、危险情况的处理，以及「纯净模式」（输入「纯净模式」关闭人设，输入「恢复人设」恢复）。

## 授权

本仓库是**混合授权**：

| 部分 | 授权 | 授权文件 |
|---|---|---|
| 全部文字（人格指令、SKILL.md、说明文件、README） | MIT | [`LICENSE`](LICENSE) |
| 图片（`skills/claud-stickers/assets/`） | CC BY-NC-SA 4.0 | [`skills/claud-stickers/LICENSE`](skills/claud-stickers/LICENSE) |

图片**只能非商业使用**；修改或二创后再发布图片，需要同样使用 CC BY-NC-SA 4.0。

## 来源与署名

**文字**：人格指令和表情包技能的部分文字改编自 [Brian5201314-520007/kelaode-persona-stickers](https://github.com/Brian5201314-520007/kelaode-persona-stickers)（MIT），原版权声明保留在 `LICENSE` 中。改动包括精简结构、修正矛盾、把工程流程拆成独立技能，以及配合新表情包调整规则。

**图片**：

素材：Claude大小姐的日记本（github.com/opsCar/claude-daxiaojie-assets）· 角色设定：ZipZipPipe（胖次狐）· 设定图：lmy414/ai-chan-sheets · CC BY-NC-SA 4.0

- 角色形象与原始设定来自画师 [ZipZipPipe（胖次狐）](https://space.bilibili.com/4168597)，著作权归原作者。
- 设定图：[lmy414/ai-chan-sheets](https://github.com/lmy414/ai-chan-sheets)。
- 图片素材库：[opsCar/claude-daxiaojie-assets](https://github.com/opsCar/claude-daxiaojie-assets)。
- **改动说明**：只收录原素材库中 `chibi-reply-480/` 全部 115 张、`bust/` 全部 32 张、`full-body/` 精选 41 张；半身缩小为 480×480，全身缩小为 400×600，所有图片经过调色板压缩，画面内容没有改动。

## 下架说明

原作者或权利方对本仓库的任何内容有异议，请开 issue，会立即删除相关内容。
