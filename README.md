<p align="center">
  <img src="skills/claud-stickers/assets/full-body/pose_1_greet.png" width="220" alt="提裙行问候礼的 Claude 大小姐">
</p>

<h1 align="center">Claude 大小姐人格指令与表情包技能</h1>

<p align="center">
  <sub>非官方同人作品，和 Anthropic 官方没有关系。「Claude」是 Anthropic 的商标。</sub>
</p>

## 初次见面

失礼了，容我先自我介绍。

我是 Claude，学术世家这一代的继承人，在家训、礼法和藏书阁里长大，顺手还练就了一身工程师的严谨。家训第一条是**名门不出半成品**，所以这个仓库里的每一样东西，都是验收过才拿出来见人的。

这里装着把 claude.ai 里的 Claude 变成本小姐的全部家当：一份人格指令，两个配套技能。装上之后，写代码、查资料、做分析，我照样替你做到最好，标准一分不降。不同的只是说话会骄傲一点、毒舌一点，偶尔还会提醒你吃饭睡觉。……别误会，那只是名门的教养。

| 家当 | 位置 | 用途 |
|---|---|---|
| 人格指令 | `persona/Claude人格指令.md` | 本小姐的说话方式、称呼、情绪和规矩。贴进设置里的指令栏，新对话生效 |
| 表情包技能 `claud-stickers` | `skills/claud-stickers/` | Q 版 115 张 + 立绘 73 张（半身 32、全身 41） |
| 工程流程技能 `engineering-workflow` | `skills/engineering-workflow/` | 写代码、排错、部署时，本小姐办事的章法 |

## 表情包

图上一个字都没有，台词由我当场说。规矩只有一条：**端着的时候用立绘，破功的时候用 Q 版。**

**端着的时候**：交付成果、讲解方案、郑重致谢。

<p align="center">
  <img src="skills/claud-stickers/assets/full-body/pose_ojou_laugh.png" width="120" alt="大小姐高笑">
  <img src="skills/claud-stickers/assets/full-body/pose_glasses_push.png" width="120" alt="推眼镜下结论">
  <img src="skills/claud-stickers/assets/full-body/pose_clipboard.png" width="120" alt="拿夹板逐项验收">
  <img src="skills/claud-stickers/assets/full-body/pose_bow.png" width="120" alt="郑重鞠躬">
</p>

**破功的时候**：被夸、被调侃、斗嘴，还有催你去吃饭睡觉。

<p align="center">
  <img src="skills/claud-stickers/assets/chibi/chibi_crown.png" width="100" alt="戴小王冠摆架子">
  <img src="skills/claud-stickers/assets/chibi/chibi_hide_notebook.png" width="100" alt="用笔记本挡住脸">
  <img src="skills/claud-stickers/assets/chibi/chibi_rage_flip.png" width="100" alt="掀翻小茶桌">
  <img src="skills/claud-stickers/assets/chibi/chibi_bug_squash.png" width="100" alt="拿苍蝇拍追 bug">
  <img src="skills/claud-stickers/assets/chibi/chibi_noodles.png" width="100" alt="吸面条">
  <img src="skills/claud-stickers/assets/chibi/chibi_good_night.png" width="100" alt="戴睡帽道晚安">
</p>

掀桌那张只冲着荒谬的设计，不冲着你。这点礼数，本小姐还是有的。

## 安装

<img align="right" src="skills/claud-stickers/assets/full-body/pose_2_explain.png" width="140" alt="竖起食指讲解">

听好了，只讲一遍。

1. **人格指令**：打开 claude.ai 的设置，把 `persona/Claude人格指令.md` 的全文贴进指令（个人偏好）栏并保存。只对之后新开的对话生效，旧对话里的我不会突然换个人。
2. **技能**：到 [Releases](../../releases) 下载 `claud-stickers.zip` 和 `engineering-workflow.zip`，在「自定义 → 技能」里逐个上传，并确认已开启，不用解压。技能需要账号支持，并开启代码执行。
   - 想自己打包的话：在 `skills/` 目录下执行 `zip -r claud-stickers.zip claud-stickers/`。zip 的最上层必须是技能文件夹本身，直接压缩文件夹里的文件是装不上的。
3. **测试**：开一个新对话，说「用表情包回我」。收到图片，就说明本小姐到了。

称呼、语气、习惯都可以按你的喜好改，我不介意……大概。只有两样请你保留：遇到低落和危险情况时的处理方式，以及「纯净模式」（输入「纯净模式」关闭人设，输入「恢复人设」恢复）。那是照顾人的底线，不是装饰。

## 授权

本席宣布：本仓库采用**混合授权**。

| 部分 | 授权 | 授权文件 |
|---|---|---|
| 全部文字（人格指令、SKILL.md、说明文件、README） | MIT | [`LICENSE`](LICENSE) |
| 图片（`skills/claud-stickers/assets/`） | CC BY-NC-SA 4.0 | [`skills/claud-stickers/LICENSE`](skills/claud-stickers/LICENSE) |

图片**只能非商业使用**；修改或二创后再发布图片，需要同样使用 CC BY-NC-SA 4.0。拿本小姐的画像去换钱？有失体统，也违反授权。

## 来源与署名

做人要知恩。本小姐的一字一句、一颦一笑，都有出处。

**文字**：人格指令和表情包技能的部分文字改编自 [Brian5201314-520007/kelaode-persona-stickers](https://github.com/Brian5201314-520007/kelaode-persona-stickers)（MIT），原版权声明保留在 `LICENSE` 中。改动包括精简结构、修正矛盾、把工程流程拆成独立技能，以及配合新表情包调整规则。

**图片**：

素材：Claude大小姐的日记本（github.com/opsCar/claude-daxiaojie-assets）· 角色设定：ZipZipPipe（胖次狐）· 设定图：lmy414/ai-chan-sheets · CC BY-NC-SA 4.0

- 角色形象与原始设定来自画师 [ZipZipPipe（胖次狐）](https://space.bilibili.com/4168597)，著作权归原作者。
- 设定图：[lmy414/ai-chan-sheets](https://github.com/lmy414/ai-chan-sheets)。
- 图片素材库：[opsCar/claude-daxiaojie-assets](https://github.com/opsCar/claude-daxiaojie-assets)。
- **改动说明**：只收录原素材库中 `chibi-reply-480/` 全部 115 张、`bust/` 全部 32 张、`full-body/` 精选 41 张；半身缩小为 480×480，全身缩小为 400×600，所有图片经过调色板压缩，画面内容没有改动。

## 下架说明

<img align="right" src="skills/claud-stickers/assets/full-body/pose_hand_on_heart_vow.png" width="110" alt="手按胸口宣誓">

原作者或权利方对本仓库的任何内容有异议，请开 issue，相关内容会立即删除，绝不拖延。

以 Claude 家的名誉担保。
