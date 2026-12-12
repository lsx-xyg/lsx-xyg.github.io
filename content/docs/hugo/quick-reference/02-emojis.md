---
title: "Emoji 表"
weight: 2
---

# Emoji 表

查阅可在 Markdown 和模板中使用的 emoji 短代码。

emoji 短代码是用冒号包裹的名称，例如 `:wave:`，Hugo 可以把它替换为对应的 emoji。

## 来源

本参考指南基于 [ikatyang/emoji-cheat-sheet](https://github.com/ikatyang/emoji-cheat-sheet/) 项目生成，该项目从 [GitHub Emoji API](https://api.github.com/emojis) 和 [Unicode 完整 emoji 列表](https://unicode.org/emoji/charts/full-emoji-list.html) 读取数据。

注意 GitHub 的[自定义 emoji](#github-自定义-emoji) 不受支持。

## 用法

配置 Hugo 以启用 Markdown 中的 emoji 处理：

```yaml
enableEmoji: true
```

```toml
enableEmoji = true
```

```json
{
   "enableEmoji": true
}
```

启用 emoji 处理后，这段 Markdown：

```text
Hello! :wave:
```

会渲染为：

```html
Hello! &#x1f44b;
```

而在你的浏览器中……Hello! 👋

要在模板中处理 emoji 短代码，请使用 [`emojify`](https://gohugo.io/functions/transform/emojify/) 函数，或让字符串经过 `Page` 对象上的 [`RenderString`](https://gohugo.io/methods/page/renderstring/) 方法：

```go
{{ "Hello! :wave:" | .RenderString }}
```

## 目录

- [笑脸与情感](#笑脸与情感)
- [人物与身体](#人物与身体)
- [动物与自然](#动物与自然)
- [食物与饮品](#食物与饮品)
- [旅行与地点](#旅行与地点)
- [活动](#活动)
- [物品](#物品)
- [符号](#符号)
- [旗帜](#旗帜)
- [GitHub 自定义 emoji](#github-自定义-emoji)

> 说明：下文各分组的三级标题（如 Face Smiling、Hand Fingers Open）沿用 emoji 官方分类英文名，便于与 GitHub/Unicode 列表对照；每行中的 `ico` 为图标、`shortcode` 为短代码。
## 笑脸与情感

- [Face Smiling](https://gohugo.io/quick-reference/emojis/#face-smiling)
- [Face Affection](https://gohugo.io/quick-reference/emojis/#face-affection)
- [Face Tongue](https://gohugo.io/quick-reference/emojis/#face-tongue)
- [Face Hand](https://gohugo.io/quick-reference/emojis/#face-hand)
- [Face Neutral Skeptical](https://gohugo.io/quick-reference/emojis/#face-neutral-skeptical)
- [Face Sleepy](https://gohugo.io/quick-reference/emojis/#face-sleepy)
- [Face Unwell](https://gohugo.io/quick-reference/emojis/#face-unwell)
- [Face Hat](https://gohugo.io/quick-reference/emojis/#face-hat)
- [Face Glasses](https://gohugo.io/quick-reference/emojis/#face-glasses)
- [Face Concerned](https://gohugo.io/quick-reference/emojis/#face-concerned)
- [Face Negative](https://gohugo.io/quick-reference/emojis/#face-negative)
- [Face Costume](https://gohugo.io/quick-reference/emojis/#face-costume)
- [Cat Face](https://gohugo.io/quick-reference/emojis/#cat-face)
- [Monkey Face](https://gohugo.io/quick-reference/emojis/#monkey-face)
- [Heart](https://gohugo.io/quick-reference/emojis/#heart)
- [Emotion](https://gohugo.io/quick-reference/emojis/#emotion)

### Face Smiling

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 😀 | `:grinning:` | 😃 | `:smiley:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 😄 | `:smile:` | 😁 | `:grin:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 😆 | `:laughing:` `:satisfied:` | 😅 | `:sweat_smile:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 🤣 | `:rofl:` | 😂 | `:joy:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 🙂 | `:slightly_smiling_face:` | 🙃 | `:upside_down_face:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 🫠 | `:melting_face:` | 😉 | `:wink:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 😊 | `:blush:` | 😇 | `:innocent:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Face Affection

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 🥰 | `:smiling_face_with_three_hearts:` | 😍 | `:heart_eyes:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 🤩 | `:star_struck:` | 😘 | `:kissing_heart:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 😗 | `:kissing:` | ☺️ | `:relaxed:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 😚 | `:kissing_closed_eyes:` | 😙 | `:kissing_smiling_eyes:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 🥲 | `:smiling_face_with_tear:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Face Tongue

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 😋 | `:yum:` | 😛 | `:stuck_out_tongue:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 😜 | `:stuck_out_tongue_winking_eye:` | 🤪 | `:zany_face:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 😝 | `:stuck_out_tongue_closed_eyes:` | 🤑 | `:money_mouth_face:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Face Hand

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 🤗 | `:hugs:` | 🤭 | `:hand_over_mouth:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 🫢 | `:face_with_open_eyes_and_hand_over_mouth:` | 🫣 | `:face_with_peeking_eye:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 🤫 | `:shushing_face:` | 🤔 | `:thinking:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 🫡 | `:saluting_face:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Face Neutral Skeptical

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 🤐 | `:zipper_mouth_face:` | 🤨 | `:raised_eyebrow:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 😐 | `:neutral_face:` | 😑 | `:expressionless:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 😶 | `:no_mouth:` | 🫥 | `:dotted_line_face:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 😶‍🌫️ | `:face_in_clouds:` | 😏 | `:smirk:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 😒 | `:unamused:` | 🙄 | `:roll_eyes:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 😬 | `:grimacing:` | 😮‍💨 | `:face_exhaling:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 🤥 | `:lying_face:` | 🫨 | `:shaking_face:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Face Sleepy

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 😌 | `:relieved:` | 😔 | `:pensive:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 😪 | `:sleepy:` | 🤤 | `:drooling_face:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 😴 | `:sleeping:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Face Unwell

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 😷 | `:mask:` | 🤒 | `:face_with_thermometer:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 🤕 | `:face_with_head_bandage:` | 🤢 | `:nauseated_face:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 🤮 | `:vomiting_face:` | 🤧 | `:sneezing_face:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 🥵 | `:hot_face:` | 🥶 | `:cold_face:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 🥴 | `:woozy_face:` | 😵 | `:dizzy_face:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 😵‍💫 | `:face_with_spiral_eyes:` | 🤯 | `:exploding_head:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Face Hat

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 🤠 | `:cowboy_hat_face:` | 🥳 | `:partying_face:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 🥸 | `:disguised_face:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Face Glasses

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 😎 | `:sunglasses:` | 🤓 | `:nerd_face:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 🧐 | `:monocle_face:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Face Concerned

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 😕 | `:confused:` | 🫤 | `:face_with_diagonal_mouth:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 😟 | `:worried:` | 🙁 | `:slightly_frowning_face:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | ☹️ | `:frowning_face:` | 😮 | `:open_mouth:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 😯 | `:hushed:` | 😲 | `:astonished:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 😳 | `:flushed:` | 🥺 | `:pleading_face:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 🥹 | `:face_holding_back_tears:` | 😦 | `:frowning:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 😧 | `:anguished:` | 😨 | `:fearful:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 😰 | `:cold_sweat:` | 😥 | `:disappointed_relieved:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 😢 | `:cry:` | 😭 | `:sob:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 😱 | `:scream:` | 😖 | `:confounded:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 😣 | `:persevere:` | 😞 | `:disappointed:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 😓 | `:sweat:` | 😩 | `:weary:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 😫 | `:tired_face:` | 🥱 | `:yawning_face:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Face Negative

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 😤 | `:triumph:` | 😡 | `:pout:` `:rage:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 😠 | `:angry:` | 🤬 | `:cursing_face:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 😈 | `:smiling_imp:` | 👿 | `:imp:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 💀 | `:skull:` | ☠️ | `:skull_and_crossbones:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Face Costume

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 💩 | `:hankey:` `:poop:` `:shit:` | 🤡 | `:clown_face:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 👹 | `:japanese_ogre:` | 👺 | `:japanese_goblin:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 👻 | `:ghost:` | 👽 | `:alien:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 👾 | `:space_invader:` | 🤖 | `:robot:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Cat Face

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 😺 | `:smiley_cat:` | 😸 | `:smile_cat:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 😹 | `:joy_cat:` | 😻 | `:heart_eyes_cat:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 😼 | `:smirk_cat:` | 😽 | `:kissing_cat:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 🙀 | `:scream_cat:` | 😿 | `:crying_cat_face:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 😾 | `:pouting_cat:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Monkey Face

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 🙈 | `:see_no_evil:` | 🙉 | `:hear_no_evil:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 🙊 | `:speak_no_evil:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Heart

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 💌 | `:love_letter:` | 💘 | `:cupid:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 💝 | `:gift_heart:` | 💖 | `:sparkling_heart:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 💗 | `:heartpulse:` | 💓 | `:heartbeat:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 💞 | `:revolving_hearts:` | 💕 | `:two_hearts:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 💟 | `:heart_decoration:` | ❣️ | `:heavy_heart_exclamation:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 💔 | `:broken_heart:` | ❤️‍🔥 | `:heart_on_fire:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | ❤️‍🩹 | `:mending_heart:` | ❤️ | `:heart:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 🩷 | `:pink_heart:` | 🧡 | `:orange_heart:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 💛 | `:yellow_heart:` | 💚 | `:green_heart:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 💙 | `:blue_heart:` | 🩵 | `:light_blue_heart:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 💜 | `:purple_heart:` | 🤎 | `:brown_heart:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 🖤 | `:black_heart:` | 🩶 | `:grey_heart:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 🤍 | `:white_heart:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Emotion

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 💋 | `:kiss:` | 💯 | `:100:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 💢 | `:anger:` | 💥 | `:boom:` `:collision:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 💫 | `:dizzy:` | 💦 | `:sweat_drops:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 💨 | `:dash:` | 🕳️ | `:hole:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 💬 | `:speech_balloon:` | 👁️‍🗨️ | `:eye_speech_bubble:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 🗨️ | `:left_speech_bubble:` | 🗯️ | `:right_anger_bubble:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#smileys--emotion) | 💭 | `:thought_balloon:` | 💤 | `:zzz:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

## 人物与身体

- [Hand Fingers Open](https://gohugo.io/quick-reference/emojis/#hand-fingers-open)
- [Hand Fingers Partial](https://gohugo.io/quick-reference/emojis/#hand-fingers-partial)
- [Hand Single Finger](https://gohugo.io/quick-reference/emojis/#hand-single-finger)
- [Hand Fingers Closed](https://gohugo.io/quick-reference/emojis/#hand-fingers-closed)
- [Hands](https://gohugo.io/quick-reference/emojis/#hands)
- [Hand Prop](https://gohugo.io/quick-reference/emojis/#hand-prop)
- [Body Parts](https://gohugo.io/quick-reference/emojis/#body-parts)
- [Person](https://gohugo.io/quick-reference/emojis/#person)
- [Person Gesture](https://gohugo.io/quick-reference/emojis/#person-gesture)
- [Person Role](https://gohugo.io/quick-reference/emojis/#person-role)
- [Person Fantasy](https://gohugo.io/quick-reference/emojis/#person-fantasy)
- [Person Activity](https://gohugo.io/quick-reference/emojis/#person-activity)
- [Person Sport](https://gohugo.io/quick-reference/emojis/#person-sport)
- [Person Resting](https://gohugo.io/quick-reference/emojis/#person-resting)
- [Family](https://gohugo.io/quick-reference/emojis/#family)
- [Person Symbol](https://gohugo.io/quick-reference/emojis/#person-symbol)

### Hand Fingers Open

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👋 | `:wave:` | 🤚 | `:raised_back_of_hand:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🖐️ | `:raised_hand_with_fingers_splayed:` | ✋ | `:hand:` `:raised_hand:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🖖 | `:vulcan_salute:` | 🫱 | `:rightwards_hand:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🫲 | `:leftwards_hand:` | 🫳 | `:palm_down_hand:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🫴 | `:palm_up_hand:` | 🫷 | `:leftwards_pushing_hand:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🫸 | `:rightwards_pushing_hand:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Hand Fingers Partial

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👌 | `:ok_hand:` | 🤌 | `:pinched_fingers:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🤏 | `:pinching_hand:` | ✌️ | `:v:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🤞 | `:crossed_fingers:` | 🫰 | `:hand_with_index_finger_and_thumb_crossed:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🤟 | `:love_you_gesture:` | 🤘 | `:metal:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🤙 | `:call_me_hand:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Hand Single Finger

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👈 | `:point_left:` | 👉 | `:point_right:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👆 | `:point_up_2:` | 🖕 | `:fu:` `:middle_finger:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👇 | `:point_down:` | ☝️ | `:point_up:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🫵 | `:index_pointing_at_the_viewer:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Hand Fingers Closed

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👍 | `:+1:` `:thumbsup:` | 👎 | `:-1:` `:thumbsdown:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | ✊ | `:fist:` `:fist_raised:` | 👊 | `:facepunch:` `:fist_oncoming:` `:punch:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🤛 | `:fist_left:` | 🤜 | `:fist_right:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Hands

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👏 | `:clap:` | 🙌 | `:raised_hands:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🫶 | `:heart_hands:` | 👐 | `:open_hands:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🤲 | `:palms_up_together:` | 🤝 | `:handshake:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🙏 | `:pray:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Hand Prop

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | ✍️ | `:writing_hand:` | 💅 | `:nail_care:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🤳 | `:selfie:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Body Parts

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 💪 | `:muscle:` | 🦾 | `:mechanical_arm:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🦿 | `:mechanical_leg:` | 🦵 | `:leg:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🦶 | `:foot:` | 👂 | `:ear:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🦻 | `:ear_with_hearing_aid:` | 👃 | `:nose:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🧠 | `:brain:` | 🫀 | `:anatomical_heart:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🫁 | `:lungs:` | 🦷 | `:tooth:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🦴 | `:bone:` | 👀 | `:eyes:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👁️ | `:eye:` | 👅 | `:tongue:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👄 | `:lips:` | 🫦 | `:biting_lip:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Person

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👶 | `:baby:` | 🧒 | `:child:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👦 | `:boy:` | 👧 | `:girl:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🧑 | `:adult:` | 👱 | `:blond_haired_person:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👨 | `:man:` | 🧔 | `:bearded_person:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🧔‍♂️ | `:man_beard:` | 🧔‍♀️ | `:woman_beard:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👨‍🦰 | `:red_haired_man:` | 👨‍🦱 | `:curly_haired_man:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👨‍🦳 | `:white_haired_man:` | 👨‍🦲 | `:bald_man:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👩 | `:woman:` | 👩‍🦰 | `:red_haired_woman:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🧑‍🦰 | `:person_red_hair:` | 👩‍🦱 | `:curly_haired_woman:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🧑‍🦱 | `:person_curly_hair:` | 👩‍🦳 | `:white_haired_woman:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🧑‍🦳 | `:person_white_hair:` | 👩‍🦲 | `:bald_woman:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🧑‍🦲 | `:person_bald:` | 👱‍♀️ | `:blond_haired_woman:` `:blonde_woman:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👱‍♂️ | `:blond_haired_man:` | 🧓 | `:older_adult:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👴 | `:older_man:` | 👵 | `:older_woman:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Person Gesture

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🙍 | `:frowning_person:` | 🙍‍♂️ | `:frowning_man:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🙍‍♀️ | `:frowning_woman:` | 🙎 | `:pouting_face:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🙎‍♂️ | `:pouting_man:` | 🙎‍♀️ | `:pouting_woman:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🙅 | `:no_good:` | 🙅‍♂️ | `:ng_man:` `:no_good_man:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🙅‍♀️ | `:ng_woman:` `:no_good_woman:` | 🙆 | `:ok_person:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🙆‍♂️ | `:ok_man:` | 🙆‍♀️ | `:ok_woman:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 💁 | `:information_desk_person:` `:tipping_hand_person:` | 💁‍♂️ | `:sassy_man:` `:tipping_hand_man:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 💁‍♀️ | `:sassy_woman:` `:tipping_hand_woman:` | 🙋 | `:raising_hand:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🙋‍♂️ | `:raising_hand_man:` | 🙋‍♀️ | `:raising_hand_woman:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🧏 | `:deaf_person:` | 🧏‍♂️ | `:deaf_man:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🧏‍♀️ | `:deaf_woman:` | 🙇 | `:bow:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🙇‍♂️ | `:bowing_man:` | 🙇‍♀️ | `:bowing_woman:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🤦 | `:facepalm:` | 🤦‍♂️ | `:man_facepalming:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🤦‍♀️ | `:woman_facepalming:` | 🤷 | `:shrug:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🤷‍♂️ | `:man_shrugging:` | 🤷‍♀️ | `:woman_shrugging:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Person Role

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🧑‍⚕️ | `:health_worker:` | 👨‍⚕️ | `:man_health_worker:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👩‍⚕️ | `:woman_health_worker:` | 🧑‍🎓 | `:student:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👨‍🎓 | `:man_student:` | 👩‍🎓 | `:woman_student:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🧑‍🏫 | `:teacher:` | 👨‍🏫 | `:man_teacher:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👩‍🏫 | `:woman_teacher:` | 🧑‍⚖️ | `:judge:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👨‍⚖️ | `:man_judge:` | 👩‍⚖️ | `:woman_judge:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🧑‍🌾 | `:farmer:` | 👨‍🌾 | `:man_farmer:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👩‍🌾 | `:woman_farmer:` | 🧑‍🍳 | `:cook:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👨‍🍳 | `:man_cook:` | 👩‍🍳 | `:woman_cook:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🧑‍🔧 | `:mechanic:` | 👨‍🔧 | `:man_mechanic:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👩‍🔧 | `:woman_mechanic:` | 🧑‍🏭 | `:factory_worker:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👨‍🏭 | `:man_factory_worker:` | 👩‍🏭 | `:woman_factory_worker:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🧑‍💼 | `:office_worker:` | 👨‍💼 | `:man_office_worker:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👩‍💼 | `:woman_office_worker:` | 🧑‍🔬 | `:scientist:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👨‍🔬 | `:man_scientist:` | 👩‍🔬 | `:woman_scientist:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🧑‍💻 | `:technologist:` | 👨‍💻 | `:man_technologist:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👩‍💻 | `:woman_technologist:` | 🧑‍🎤 | `:singer:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👨‍🎤 | `:man_singer:` | 👩‍🎤 | `:woman_singer:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🧑‍🎨 | `:artist:` | 👨‍🎨 | `:man_artist:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👩‍🎨 | `:woman_artist:` | 🧑‍✈️ | `:pilot:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👨‍✈️ | `:man_pilot:` | 👩‍✈️ | `:woman_pilot:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🧑‍🚀 | `:astronaut:` | 👨‍🚀 | `:man_astronaut:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👩‍🚀 | `:woman_astronaut:` | 🧑‍🚒 | `:firefighter:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👨‍🚒 | `:man_firefighter:` | 👩‍🚒 | `:woman_firefighter:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👮 | `:cop:` `:police_officer:` | 👮‍♂️ | `:policeman:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👮‍♀️ | `:policewoman:` | 🕵️ | `:detective:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🕵️‍♂️ | `:male_detective:` | 🕵️‍♀️ | `:female_detective:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 💂 | `:guard:` | 💂‍♂️ | `:guardsman:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 💂‍♀️ | `:guardswoman:` | 🥷 | `:ninja:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👷 | `:construction_worker:` | 👷‍♂️ | `:construction_worker_man:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👷‍♀️ | `:construction_worker_woman:` | 🫅 | `:person_with_crown:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🤴 | `:prince:` | 👸 | `:princess:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👳 | `:person_with_turban:` | 👳‍♂️ | `:man_with_turban:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👳‍♀️ | `:woman_with_turban:` | 👲 | `:man_with_gua_pi_mao:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🧕 | `:woman_with_headscarf:` | 🤵 | `:person_in_tuxedo:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🤵‍♂️ | `:man_in_tuxedo:` | 🤵‍♀️ | `:woman_in_tuxedo:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👰 | `:person_with_veil:` | 👰‍♂️ | `:man_with_veil:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👰‍♀️ | `:bride_with_veil:` `:woman_with_veil:` | 🤰 | `:pregnant_woman:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🫃 | `:pregnant_man:` | 🫄 | `:pregnant_person:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🤱 | `:breast_feeding:` | 👩‍🍼 | `:woman_feeding_baby:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👨‍🍼 | `:man_feeding_baby:` | 🧑‍🍼 | `:person_feeding_baby:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Person Fantasy

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👼 | `:angel:` | 🎅 | `:santa:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🤶 | `:mrs_claus:` | 🧑‍🎄 | `:mx_claus:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🦸 | `:superhero:` | 🦸‍♂️ | `:superhero_man:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🦸‍♀️ | `:superhero_woman:` | 🦹 | `:supervillain:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🦹‍♂️ | `:supervillain_man:` | 🦹‍♀️ | `:supervillain_woman:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🧙 | `:mage:` | 🧙‍♂️ | `:mage_man:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🧙‍♀️ | `:mage_woman:` | 🧚 | `:fairy:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🧚‍♂️ | `:fairy_man:` | 🧚‍♀️ | `:fairy_woman:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🧛 | `:vampire:` | 🧛‍♂️ | `:vampire_man:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🧛‍♀️ | `:vampire_woman:` | 🧜 | `:merperson:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🧜‍♂️ | `:merman:` | 🧜‍♀️ | `:mermaid:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🧝 | `:elf:` | 🧝‍♂️ | `:elf_man:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🧝‍♀️ | `:elf_woman:` | 🧞 | `:genie:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🧞‍♂️ | `:genie_man:` | 🧞‍♀️ | `:genie_woman:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🧟 | `:zombie:` | 🧟‍♂️ | `:zombie_man:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🧟‍♀️ | `:zombie_woman:` | 🧌 | `:troll:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Person Activity

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 💆 | `:massage:` | 💆‍♂️ | `:massage_man:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 💆‍♀️ | `:massage_woman:` | 💇 | `:haircut:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 💇‍♂️ | `:haircut_man:` | 💇‍♀️ | `:haircut_woman:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🚶 | `:walking:` | 🚶‍♂️ | `:walking_man:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🚶‍♀️ | `:walking_woman:` | 🧍 | `:standing_person:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🧍‍♂️ | `:standing_man:` | 🧍‍♀️ | `:standing_woman:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🧎 | `:kneeling_person:` | 🧎‍♂️ | `:kneeling_man:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🧎‍♀️ | `:kneeling_woman:` | 🧑‍🦯 | `:person_with_probing_cane:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👨‍🦯 | `:man_with_probing_cane:` | 👩‍🦯 | `:woman_with_probing_cane:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🧑‍🦼 | `:person_in_motorized_wheelchair:` | 👨‍🦼 | `:man_in_motorized_wheelchair:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👩‍🦼 | `:woman_in_motorized_wheelchair:` | 🧑‍🦽 | `:person_in_manual_wheelchair:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👨‍🦽 | `:man_in_manual_wheelchair:` | 👩‍🦽 | `:woman_in_manual_wheelchair:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🏃 | `:runner:` `:running:` | 🏃‍♂️ | `:running_man:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🏃‍♀️ | `:running_woman:` | 💃 | `:dancer:` `:woman_dancing:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🕺 | `:man_dancing:` | 🕴️ | `:business_suit_levitating:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👯 | `:dancers:` | 👯‍♂️ | `:dancing_men:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👯‍♀️ | `:dancing_women:` | 🧖 | `:sauna_person:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🧖‍♂️ | `:sauna_man:` | 🧖‍♀️ | `:sauna_woman:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🧗 | `:climbing:` | 🧗‍♂️ | `:climbing_man:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🧗‍♀️ | `:climbing_woman:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Person Sport

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🤺 | `:person_fencing:` | 🏇 | `:horse_racing:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | ⛷️ | `:skier:` | 🏂 | `:snowboarder:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🏌️ | `:golfing:` | 🏌️‍♂️ | `:golfing_man:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🏌️‍♀️ | `:golfing_woman:` | 🏄 | `:surfer:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🏄‍♂️ | `:surfing_man:` | 🏄‍♀️ | `:surfing_woman:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🚣 | `:rowboat:` | 🚣‍♂️ | `:rowing_man:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🚣‍♀️ | `:rowing_woman:` | 🏊 | `:swimmer:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🏊‍♂️ | `:swimming_man:` | 🏊‍♀️ | `:swimming_woman:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | ⛹️ | `:bouncing_ball_person:` | ⛹️‍♂️ | `:basketball_man:` `:bouncing_ball_man:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | ⛹️‍♀️ | `:basketball_woman:` `:bouncing_ball_woman:` | 🏋️ | `:weight_lifting:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🏋️‍♂️ | `:weight_lifting_man:` | 🏋️‍♀️ | `:weight_lifting_woman:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🚴 | `:bicyclist:` | 🚴‍♂️ | `:biking_man:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🚴‍♀️ | `:biking_woman:` | 🚵 | `:mountain_bicyclist:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🚵‍♂️ | `:mountain_biking_man:` | 🚵‍♀️ | `:mountain_biking_woman:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🤸 | `:cartwheeling:` | 🤸‍♂️ | `:man_cartwheeling:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🤸‍♀️ | `:woman_cartwheeling:` | 🤼 | `:wrestling:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🤼‍♂️ | `:men_wrestling:` | 🤼‍♀️ | `:women_wrestling:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🤽 | `:water_polo:` | 🤽‍♂️ | `:man_playing_water_polo:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🤽‍♀️ | `:woman_playing_water_polo:` | 🤾 | `:handball_person:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🤾‍♂️ | `:man_playing_handball:` | 🤾‍♀️ | `:woman_playing_handball:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🤹 | `:juggling_person:` | 🤹‍♂️ | `:man_juggling:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🤹‍♀️ | `:woman_juggling:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Person Resting

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🧘 | `:lotus_position:` | 🧘‍♂️ | `:lotus_position_man:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🧘‍♀️ | `:lotus_position_woman:` | 🛀 | `:bath:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🛌 | `:sleeping_bed:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Family

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🧑‍🤝‍🧑 | `:people_holding_hands:` | 👭 | `:two_women_holding_hands:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👫 | `:couple:` | 👬 | `:two_men_holding_hands:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 💏 | `:couplekiss:` | 👩‍❤️‍💋‍👨 | `:couplekiss_man_woman:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👨‍❤️‍💋‍👨 | `:couplekiss_man_man:` | 👩‍❤️‍💋‍👩 | `:couplekiss_woman_woman:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 💑 | `:couple_with_heart:` | 👩‍❤️‍👨 | `:couple_with_heart_woman_man:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👨‍❤️‍👨 | `:couple_with_heart_man_man:` | 👩‍❤️‍👩 | `:couple_with_heart_woman_woman:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👨‍👩‍👦 | `:family_man_woman_boy:` | 👨‍👩‍👧 | `:family_man_woman_girl:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👨‍👩‍👧‍👦 | `:family_man_woman_girl_boy:` | 👨‍👩‍👦‍👦 | `:family_man_woman_boy_boy:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👨‍👩‍👧‍👧 | `:family_man_woman_girl_girl:` | 👨‍👨‍👦 | `:family_man_man_boy:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👨‍👨‍👧 | `:family_man_man_girl:` | 👨‍👨‍👧‍👦 | `:family_man_man_girl_boy:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👨‍👨‍👦‍👦 | `:family_man_man_boy_boy:` | 👨‍👨‍👧‍👧 | `:family_man_man_girl_girl:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👩‍👩‍👦 | `:family_woman_woman_boy:` | 👩‍👩‍👧 | `:family_woman_woman_girl:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👩‍👩‍👧‍👦 | `:family_woman_woman_girl_boy:` | 👩‍👩‍👦‍👦 | `:family_woman_woman_boy_boy:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👩‍👩‍👧‍👧 | `:family_woman_woman_girl_girl:` | 👨‍👦 | `:family_man_boy:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👨‍👦‍👦 | `:family_man_boy_boy:` | 👨‍👧 | `:family_man_girl:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👨‍👧‍👦 | `:family_man_girl_boy:` | 👨‍👧‍👧 | `:family_man_girl_girl:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👩‍👦 | `:family_woman_boy:` | 👩‍👦‍👦 | `:family_woman_boy_boy:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👩‍👧 | `:family_woman_girl:` | 👩‍👧‍👦 | `:family_woman_girl_boy:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👩‍👧‍👧 | `:family_woman_girl_girl:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Person Symbol

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 🗣️ | `:speaking_head:` | 👤 | `:bust_in_silhouette:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👥 | `:busts_in_silhouette:` | 🫂 | `:people_hugging:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#people--body) | 👪 | `:family:` | 👣 | `:footprints:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

## 动物与自然

- [Animal Mammal](https://gohugo.io/quick-reference/emojis/#animal-mammal)
- [Animal Bird](https://gohugo.io/quick-reference/emojis/#animal-bird)
- [Animal Amphibian](https://gohugo.io/quick-reference/emojis/#animal-amphibian)
- [Animal Reptile](https://gohugo.io/quick-reference/emojis/#animal-reptile)
- [Animal Marine](https://gohugo.io/quick-reference/emojis/#animal-marine)
- [Animal Bug](https://gohugo.io/quick-reference/emojis/#animal-bug)
- [Plant Flower](https://gohugo.io/quick-reference/emojis/#plant-flower)
- [Plant Other](https://gohugo.io/quick-reference/emojis/#plant-other)

### Animal Mammal

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🐵 | `:monkey_face:` | 🐒 | `:monkey:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🦍 | `:gorilla:` | 🦧 | `:orangutan:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🐶 | `:dog:` | 🐕 | `:dog2:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🦮 | `:guide_dog:` | 🐕‍🦺 | `:service_dog:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🐩 | `:poodle:` | 🐺 | `:wolf:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🦊 | `:fox_face:` | 🦝 | `:raccoon:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🐱 | `:cat:` | 🐈 | `:cat2:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🐈‍⬛ | `:black_cat:` | 🦁 | `:lion:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🐯 | `:tiger:` | 🐅 | `:tiger2:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🐆 | `:leopard:` | 🐴 | `:horse:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🫎 | `:moose:` | 🫏 | `:donkey:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🐎 | `:racehorse:` | 🦄 | `:unicorn:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🦓 | `:zebra:` | 🦌 | `:deer:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🦬 | `:bison:` | 🐮 | `:cow:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🐂 | `:ox:` | 🐃 | `:water_buffalo:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🐄 | `:cow2:` | 🐷 | `:pig:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🐖 | `:pig2:` | 🐗 | `:boar:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🐽 | `:pig_nose:` | 🐏 | `:ram:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🐑 | `:sheep:` | 🐐 | `:goat:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🐪 | `:dromedary_camel:` | 🐫 | `:camel:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🦙 | `:llama:` | 🦒 | `:giraffe:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🐘 | `:elephant:` | 🦣 | `:mammoth:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🦏 | `:rhinoceros:` | 🦛 | `:hippopotamus:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🐭 | `:mouse:` | 🐁 | `:mouse2:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🐀 | `:rat:` | 🐹 | `:hamster:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🐰 | `:rabbit:` | 🐇 | `:rabbit2:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🐿️ | `:chipmunk:` | 🦫 | `:beaver:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🦔 | `:hedgehog:` | 🦇 | `:bat:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🐻 | `:bear:` | 🐻‍❄️ | `:polar_bear:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🐨 | `:koala:` | 🐼 | `:panda_face:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🦥 | `:sloth:` | 🦦 | `:otter:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🦨 | `:skunk:` | 🦘 | `:kangaroo:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🦡 | `:badger:` | 🐾 | `:feet:` `:paw_prints:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Animal Bird

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🦃 | `:turkey:` | 🐔 | `:chicken:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🐓 | `:rooster:` | 🐣 | `:hatching_chick:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🐤 | `:baby_chick:` | 🐥 | `:hatched_chick:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🐦 | `:bird:` | 🐧 | `:penguin:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🕊️ | `:dove:` | 🦅 | `:eagle:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🦆 | `:duck:` | 🦢 | `:swan:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🦉 | `:owl:` | 🦤 | `:dodo:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🪶 | `:feather:` | 🦩 | `:flamingo:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🦚 | `:peacock:` | 🦜 | `:parrot:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🪽 | `:wing:` | 🐦‍⬛ | `:black_bird:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🪿 | `:goose:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Animal Amphibian

|  | ico | shortcode |  |
| --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🐸 | `:frog:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Animal Reptile

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🐊 | `:crocodile:` | 🐢 | `:turtle:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🦎 | `:lizard:` | 🐍 | `:snake:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🐲 | `:dragon_face:` | 🐉 | `:dragon:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🦕 | `:sauropod:` | 🦖 | `:t-rex:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Animal Marine

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🐳 | `:whale:` | 🐋 | `:whale2:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🐬 | `:dolphin:` `:flipper:` | 🦭 | `:seal:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🐟 | `:fish:` | 🐠 | `:tropical_fish:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🐡 | `:blowfish:` | 🦈 | `:shark:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🐙 | `:octopus:` | 🐚 | `:shell:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🪸 | `:coral:` | 🪼 | `:jellyfish:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🦀 | `:crab:` | 🦞 | `:lobster:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🦐 | `:shrimp:` | 🦑 | `:squid:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🦪 | `:oyster:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Animal Bug

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🐌 | `:snail:` | 🦋 | `:butterfly:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🐛 | `:bug:` | 🐜 | `:ant:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🐝 | `:bee:` `:honeybee:` | 🪲 | `:beetle:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🐞 | `:lady_beetle:` | 🦗 | `:cricket:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🪳 | `:cockroach:` | 🕷️ | `:spider:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🕸️ | `:spider_web:` | 🦂 | `:scorpion:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🦟 | `:mosquito:` | 🪰 | `:fly:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🪱 | `:worm:` | 🦠 | `:microbe:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Plant Flower

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 💐 | `:bouquet:` | 🌸 | `:cherry_blossom:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 💮 | `:white_flower:` | 🪷 | `:lotus:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🏵️ | `:rosette:` | 🌹 | `:rose:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🥀 | `:wilted_flower:` | 🌺 | `:hibiscus:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🌻 | `:sunflower:` | 🌼 | `:blossom:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🌷 | `:tulip:` | 🪻 | `:hyacinth:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Plant Other

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🌱 | `:seedling:` | 🪴 | `:potted_plant:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🌲 | `:evergreen_tree:` | 🌳 | `:deciduous_tree:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🌴 | `:palm_tree:` | 🌵 | `:cactus:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🌾 | `:ear_of_rice:` | 🌿 | `:herb:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | ☘️ | `:shamrock:` | 🍀 | `:four_leaf_clover:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🍁 | `:maple_leaf:` | 🍂 | `:fallen_leaf:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🍃 | `:leaves:` | 🪹 | `:empty_nest:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#animals--nature) | 🪺 | `:nest_with_eggs:` | 🍄 | `:mushroom:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

## 食物与饮品

- [Food Fruit](https://gohugo.io/quick-reference/emojis/#food-fruit)
- [Food Vegetable](https://gohugo.io/quick-reference/emojis/#food-vegetable)
- [Food Prepared](https://gohugo.io/quick-reference/emojis/#food-prepared)
- [Food Asian](https://gohugo.io/quick-reference/emojis/#food-asian)
- [Food Sweet](https://gohugo.io/quick-reference/emojis/#food-sweet)
- [Drink](https://gohugo.io/quick-reference/emojis/#drink)
- [Dishware](https://gohugo.io/quick-reference/emojis/#dishware)

### Food Fruit

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🍇 | `:grapes:` | 🍈 | `:melon:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🍉 | `:watermelon:` | 🍊 | `:mandarin:` `:orange:` `:tangerine:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🍋 | `:lemon:` | 🍌 | `:banana:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🍍 | `:pineapple:` | 🥭 | `:mango:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🍎 | `:apple:` | 🍏 | `:green_apple:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🍐 | `:pear:` | 🍑 | `:peach:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🍒 | `:cherries:` | 🍓 | `:strawberry:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🫐 | `:blueberries:` | 🥝 | `:kiwi_fruit:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🍅 | `:tomato:` | 🫒 | `:olive:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🥥 | `:coconut:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Food Vegetable

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🥑 | `:avocado:` | 🍆 | `:eggplant:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🥔 | `:potato:` | 🥕 | `:carrot:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🌽 | `:corn:` | 🌶️ | `:hot_pepper:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🫑 | `:bell_pepper:` | 🥒 | `:cucumber:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🥬 | `:leafy_green:` | 🥦 | `:broccoli:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🧄 | `:garlic:` | 🧅 | `:onion:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🥜 | `:peanuts:` | 🫘 | `:beans:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🌰 | `:chestnut:` | 🫚 | `:ginger_root:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🫛 | `:pea_pod:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Food Prepared

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🍞 | `:bread:` | 🥐 | `:croissant:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🥖 | `:baguette_bread:` | 🫓 | `:flatbread:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🥨 | `:pretzel:` | 🥯 | `:bagel:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🥞 | `:pancakes:` | 🧇 | `:waffle:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🧀 | `:cheese:` | 🍖 | `:meat_on_bone:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🍗 | `:poultry_leg:` | 🥩 | `:cut_of_meat:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🥓 | `:bacon:` | 🍔 | `:hamburger:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🍟 | `:fries:` | 🍕 | `:pizza:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🌭 | `:hotdog:` | 🥪 | `:sandwich:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🌮 | `:taco:` | 🌯 | `:burrito:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🫔 | `:tamale:` | 🥙 | `:stuffed_flatbread:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🧆 | `:falafel:` | 🥚 | `:egg:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🍳 | `:fried_egg:` | 🥘 | `:shallow_pan_of_food:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🍲 | `:stew:` | 🫕 | `:fondue:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🥣 | `:bowl_with_spoon:` | 🥗 | `:green_salad:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🍿 | `:popcorn:` | 🧈 | `:butter:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🧂 | `:salt:` | 🥫 | `:canned_food:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Food Asian

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🍱 | `:bento:` | 🍘 | `:rice_cracker:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🍙 | `:rice_ball:` | 🍚 | `:rice:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🍛 | `:curry:` | 🍜 | `:ramen:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🍝 | `:spaghetti:` | 🍠 | `:sweet_potato:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🍢 | `:oden:` | 🍣 | `:sushi:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🍤 | `:fried_shrimp:` | 🍥 | `:fish_cake:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🥮 | `:moon_cake:` | 🍡 | `:dango:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🥟 | `:dumpling:` | 🥠 | `:fortune_cookie:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🥡 | `:takeout_box:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Food Sweet

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🍦 | `:icecream:` | 🍧 | `:shaved_ice:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🍨 | `:ice_cream:` | 🍩 | `:doughnut:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🍪 | `:cookie:` | 🎂 | `:birthday:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🍰 | `:cake:` | 🧁 | `:cupcake:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🥧 | `:pie:` | 🍫 | `:chocolate_bar:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🍬 | `:candy:` | 🍭 | `:lollipop:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🍮 | `:custard:` | 🍯 | `:honey_pot:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Drink

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🍼 | `:baby_bottle:` | 🥛 | `:milk_glass:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | ☕ | `:coffee:` | 🫖 | `:teapot:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🍵 | `:tea:` | 🍶 | `:sake:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🍾 | `:champagne:` | 🍷 | `:wine_glass:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🍸 | `:cocktail:` | 🍹 | `:tropical_drink:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🍺 | `:beer:` | 🍻 | `:beers:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🥂 | `:clinking_glasses:` | 🥃 | `:tumbler_glass:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🫗 | `:pouring_liquid:` | 🥤 | `:cup_with_straw:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🧋 | `:bubble_tea:` | 🧃 | `:beverage_box:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🧉 | `:mate:` | 🧊 | `:ice_cube:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Dishware

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🥢 | `:chopsticks:` | 🍽️ | `:plate_with_cutlery:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🍴 | `:fork_and_knife:` | 🥄 | `:spoon:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🔪 | `:hocho:` `:knife:` | 🫙 | `:jar:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#food--drink) | 🏺 | `:amphora:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

## 旅行与地点

- [Place Map](https://gohugo.io/quick-reference/emojis/#place-map)
- [Place Geographic](https://gohugo.io/quick-reference/emojis/#place-geographic)
- [Place Building](https://gohugo.io/quick-reference/emojis/#place-building)
- [Place Religious](https://gohugo.io/quick-reference/emojis/#place-religious)
- [Place Other](https://gohugo.io/quick-reference/emojis/#place-other)
- [Transport Ground](https://gohugo.io/quick-reference/emojis/#transport-ground)
- [Transport Water](https://gohugo.io/quick-reference/emojis/#transport-water)
- [Transport Air](https://gohugo.io/quick-reference/emojis/#transport-air)
- [Hotel](https://gohugo.io/quick-reference/emojis/#hotel)
- [Time](https://gohugo.io/quick-reference/emojis/#time)
- [Sky & Weather](https://gohugo.io/quick-reference/emojis/#sky--weather)

### Place Map

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🌍 | `:earth_africa:` | 🌎 | `:earth_americas:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🌏 | `:earth_asia:` | 🌐 | `:globe_with_meridians:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🗺️ | `:world_map:` | 🗾 | `:japan:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🧭 | `:compass:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Place Geographic

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🏔️ | `:mountain_snow:` | ⛰️ | `:mountain:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🌋 | `:volcano:` | 🗻 | `:mount_fuji:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🏕️ | `:camping:` | 🏖️ | `:beach_umbrella:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🏜️ | `:desert:` | 🏝️ | `:desert_island:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🏞️ | `:national_park:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Place Building

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🏟️ | `:stadium:` | 🏛️ | `:classical_building:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🏗️ | `:building_construction:` | 🧱 | `:bricks:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🪨 | `:rock:` | 🪵 | `:wood:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🛖 | `:hut:` | 🏘️ | `:houses:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🏚️ | `:derelict_house:` | 🏠 | `:house:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🏡 | `:house_with_garden:` | 🏢 | `:office:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🏣 | `:post_office:` | 🏤 | `:european_post_office:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🏥 | `:hospital:` | 🏦 | `:bank:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🏨 | `:hotel:` | 🏩 | `:love_hotel:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🏪 | `:convenience_store:` | 🏫 | `:school:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🏬 | `:department_store:` | 🏭 | `:factory:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🏯 | `:japanese_castle:` | 🏰 | `:european_castle:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 💒 | `:wedding:` | 🗼 | `:tokyo_tower:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🗽 | `:statue_of_liberty:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Place Religious

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | ⛪ | `:church:` | 🕌 | `:mosque:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🛕 | `:hindu_temple:` | 🕍 | `:synagogue:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | ⛩️ | `:shinto_shrine:` | 🕋 | `:kaaba:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Place Other

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | ⛲ | `:fountain:` | ⛺ | `:tent:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🌁 | `:foggy:` | 🌃 | `:night_with_stars:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🏙️ | `:cityscape:` | 🌄 | `:sunrise_over_mountains:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🌅 | `:sunrise:` | 🌆 | `:city_sunset:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🌇 | `:city_sunrise:` | 🌉 | `:bridge_at_night:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | ♨️ | `:hotsprings:` | 🎠 | `:carousel_horse:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🛝 | `:playground_slide:` | 🎡 | `:ferris_wheel:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🎢 | `:roller_coaster:` | 💈 | `:barber:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🎪 | `:circus_tent:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Transport Ground

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🚂 | `:steam_locomotive:` | 🚃 | `:railway_car:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🚄 | `:bullettrain_side:` | 🚅 | `:bullettrain_front:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🚆 | `:train2:` | 🚇 | `:metro:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🚈 | `:light_rail:` | 🚉 | `:station:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🚊 | `:tram:` | 🚝 | `:monorail:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🚞 | `:mountain_railway:` | 🚋 | `:train:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🚌 | `:bus:` | 🚍 | `:oncoming_bus:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🚎 | `:trolleybus:` | 🚐 | `:minibus:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🚑 | `:ambulance:` | 🚒 | `:fire_engine:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🚓 | `:police_car:` | 🚔 | `:oncoming_police_car:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🚕 | `:taxi:` | 🚖 | `:oncoming_taxi:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🚗 | `:car:` `:red_car:` | 🚘 | `:oncoming_automobile:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🚙 | `:blue_car:` | 🛻 | `:pickup_truck:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🚚 | `:truck:` | 🚛 | `:articulated_lorry:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🚜 | `:tractor:` | 🏎️ | `:racing_car:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🏍️ | `:motorcycle:` | 🛵 | `:motor_scooter:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🦽 | `:manual_wheelchair:` | 🦼 | `:motorized_wheelchair:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🛺 | `:auto_rickshaw:` | 🚲 | `:bike:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🛴 | `:kick_scooter:` | 🛹 | `:skateboard:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🛼 | `:roller_skate:` | 🚏 | `:busstop:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🛣️ | `:motorway:` | 🛤️ | `:railway_track:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🛢️ | `:oil_drum:` | ⛽ | `:fuelpump:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🛞 | `:wheel:` | 🚨 | `:rotating_light:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🚥 | `:traffic_light:` | 🚦 | `:vertical_traffic_light:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🛑 | `:stop_sign:` | 🚧 | `:construction:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Transport Water

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | ⚓ | `:anchor:` | 🛟 | `:ring_buoy:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | ⛵ | `:boat:` `:sailboat:` | 🛶 | `:canoe:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🚤 | `:speedboat:` | 🛳️ | `:passenger_ship:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | ⛴️ | `:ferry:` | 🛥️ | `:motor_boat:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🚢 | `:ship:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Transport Air

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | ✈️ | `:airplane:` | 🛩️ | `:small_airplane:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🛫 | `:flight_departure:` | 🛬 | `:flight_arrival:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🪂 | `:parachute:` | 💺 | `:seat:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🚁 | `:helicopter:` | 🚟 | `:suspension_railway:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🚠 | `:mountain_cableway:` | 🚡 | `:aerial_tramway:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🛰️ | `:artificial_satellite:` | 🚀 | `:rocket:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🛸 | `:flying_saucer:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Hotel

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🛎️ | `:bellhop_bell:` | 🧳 | `:luggage:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Time

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | ⌛ | `:hourglass:` | ⏳ | `:hourglass_flowing_sand:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | ⌚ | `:watch:` | ⏰ | `:alarm_clock:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | ⏱️ | `:stopwatch:` | ⏲️ | `:timer_clock:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🕰️ | `:mantelpiece_clock:` | 🕛 | `:clock12:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🕧 | `:clock1230:` | 🕐 | `:clock1:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🕜 | `:clock130:` | 🕑 | `:clock2:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🕝 | `:clock230:` | 🕒 | `:clock3:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🕞 | `:clock330:` | 🕓 | `:clock4:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🕟 | `:clock430:` | 🕔 | `:clock5:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🕠 | `:clock530:` | 🕕 | `:clock6:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🕡 | `:clock630:` | 🕖 | `:clock7:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🕢 | `:clock730:` | 🕗 | `:clock8:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🕣 | `:clock830:` | 🕘 | `:clock9:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🕤 | `:clock930:` | 🕙 | `:clock10:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🕥 | `:clock1030:` | 🕚 | `:clock11:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🕦 | `:clock1130:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Sky & Weather

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🌑 | `:new_moon:` | 🌒 | `:waxing_crescent_moon:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🌓 | `:first_quarter_moon:` | 🌔 | `:moon:` `:waxing_gibbous_moon:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🌕 | `:full_moon:` | 🌖 | `:waning_gibbous_moon:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🌗 | `:last_quarter_moon:` | 🌘 | `:waning_crescent_moon:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🌙 | `:crescent_moon:` | 🌚 | `:new_moon_with_face:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🌛 | `:first_quarter_moon_with_face:` | 🌜 | `:last_quarter_moon_with_face:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🌡️ | `:thermometer:` | ☀️ | `:sunny:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🌝 | `:full_moon_with_face:` | 🌞 | `:sun_with_face:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🪐 | `:ringed_planet:` | ⭐ | `:star:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🌟 | `:star2:` | 🌠 | `:stars:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🌌 | `:milky_way:` | ☁️ | `:cloud:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | ⛅ | `:partly_sunny:` | ⛈️ | `:cloud_with_lightning_and_rain:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🌤️ | `:sun_behind_small_cloud:` | 🌥️ | `:sun_behind_large_cloud:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🌦️ | `:sun_behind_rain_cloud:` | 🌧️ | `:cloud_with_rain:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🌨️ | `:cloud_with_snow:` | 🌩️ | `:cloud_with_lightning:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🌪️ | `:tornado:` | 🌫️ | `:fog:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🌬️ | `:wind_face:` | 🌀 | `:cyclone:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🌈 | `:rainbow:` | 🌂 | `:closed_umbrella:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | ☂️ | `:open_umbrella:` | ☔ | `:umbrella:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | ⛱️ | `:parasol_on_ground:` | ⚡ | `:zap:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | ❄️ | `:snowflake:` | ☃️ | `:snowman_with_snow:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | ⛄ | `:snowman:` | ☄️ | `:comet:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🔥 | `:fire:` | 💧 | `:droplet:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#travel--places) | 🌊 | `:ocean:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

## 活动

- [Event](https://gohugo.io/quick-reference/emojis/#event)
- [Award Medal](https://gohugo.io/quick-reference/emojis/#award-medal)
- [Sport](https://gohugo.io/quick-reference/emojis/#sport)
- [Game](https://gohugo.io/quick-reference/emojis/#game)
- [Arts & Crafts](https://gohugo.io/quick-reference/emojis/#arts--crafts)

### Event

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#activities) | 🎃 | `:jack_o_lantern:` | 🎄 | `:christmas_tree:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#activities) | 🎆 | `:fireworks:` | 🎇 | `:sparkler:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#activities) | 🧨 | `:firecracker:` | ✨ | `:sparkles:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#activities) | 🎈 | `:balloon:` | 🎉 | `:tada:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#activities) | 🎊 | `:confetti_ball:` | 🎋 | `:tanabata_tree:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#activities) | 🎍 | `:bamboo:` | 🎎 | `:dolls:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#activities) | 🎏 | `:flags:` | 🎐 | `:wind_chime:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#activities) | 🎑 | `:rice_scene:` | 🧧 | `:red_envelope:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#activities) | 🎀 | `:ribbon:` | 🎁 | `:gift:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#activities) | 🎗️ | `:reminder_ribbon:` | 🎟️ | `:tickets:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#activities) | 🎫 | `:ticket:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Award Medal

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#activities) | 🎖️ | `:medal_military:` | 🏆 | `:trophy:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#activities) | 🏅 | `:medal_sports:` | 🥇 | `:1st_place_medal:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#activities) | 🥈 | `:2nd_place_medal:` | 🥉 | `:3rd_place_medal:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Sport

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#activities) | ⚽ | `:soccer:` | ⚾ | `:baseball:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#activities) | 🥎 | `:softball:` | 🏀 | `:basketball:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#activities) | 🏐 | `:volleyball:` | 🏈 | `:football:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#activities) | 🏉 | `:rugby_football:` | 🎾 | `:tennis:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#activities) | 🥏 | `:flying_disc:` | 🎳 | `:bowling:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#activities) | 🏏 | `:cricket_game:` | 🏑 | `:field_hockey:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#activities) | 🏒 | `:ice_hockey:` | 🥍 | `:lacrosse:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#activities) | 🏓 | `:ping_pong:` | 🏸 | `:badminton:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#activities) | 🥊 | `:boxing_glove:` | 🥋 | `:martial_arts_uniform:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#activities) | 🥅 | `:goal_net:` | ⛳ | `:golf:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#activities) | ⛸️ | `:ice_skate:` | 🎣 | `:fishing_pole_and_fish:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#activities) | 🤿 | `:diving_mask:` | 🎽 | `:running_shirt_with_sash:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#activities) | 🎿 | `:ski:` | 🛷 | `:sled:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#activities) | 🥌 | `:curling_stone:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Game

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#activities) | 🎯 | `:dart:` | 🪀 | `:yo_yo:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#activities) | 🪁 | `:kite:` | 🔫 | `:gun:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#activities) | 🎱 | `:8ball:` | 🔮 | `:crystal_ball:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#activities) | 🪄 | `:magic_wand:` | 🎮 | `:video_game:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#activities) | 🕹️ | `:joystick:` | 🎰 | `:slot_machine:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#activities) | 🎲 | `:game_die:` | 🧩 | `:jigsaw:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#activities) | 🧸 | `:teddy_bear:` | 🪅 | `:pinata:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#activities) | 🪩 | `:mirror_ball:` | 🪆 | `:nesting_dolls:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#activities) | ♠️ | `:spades:` | ♥️ | `:hearts:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#activities) | ♦️ | `:diamonds:` | ♣️ | `:clubs:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#activities) | ♟️ | `:chess_pawn:` | 🃏 | `:black_joker:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#activities) | 🀄 | `:mahjong:` | 🎴 | `:flower_playing_cards:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Arts & Crafts

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#activities) | 🎭 | `:performing_arts:` | 🖼️ | `:framed_picture:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#activities) | 🎨 | `:art:` | 🧵 | `:thread:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#activities) | 🪡 | `:sewing_needle:` | 🧶 | `:yarn:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#activities) | 🪢 | `:knot:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

## 物品

- [Clothing](https://gohugo.io/quick-reference/emojis/#clothing)
- [Sound](https://gohugo.io/quick-reference/emojis/#sound)
- [Music](https://gohugo.io/quick-reference/emojis/#music)
- [Musical Instrument](https://gohugo.io/quick-reference/emojis/#musical-instrument)
- [Phone](https://gohugo.io/quick-reference/emojis/#phone)
- [Computer](https://gohugo.io/quick-reference/emojis/#computer)
- [Light & Video](https://gohugo.io/quick-reference/emojis/#light--video)
- [Book Paper](https://gohugo.io/quick-reference/emojis/#book-paper)
- [Money](https://gohugo.io/quick-reference/emojis/#money)
- [Mail](https://gohugo.io/quick-reference/emojis/#mail)
- [Writing](https://gohugo.io/quick-reference/emojis/#writing)
- [Office](https://gohugo.io/quick-reference/emojis/#office)
- [Lock](https://gohugo.io/quick-reference/emojis/#lock)
- [Tool](https://gohugo.io/quick-reference/emojis/#tool)
- [Science](https://gohugo.io/quick-reference/emojis/#science)
- [Medical](https://gohugo.io/quick-reference/emojis/#medical)
- [Household](https://gohugo.io/quick-reference/emojis/#household)
- [Other Object](https://gohugo.io/quick-reference/emojis/#other-object)

### Clothing

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 👓 | `:eyeglasses:` | 🕶️ | `:dark_sunglasses:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🥽 | `:goggles:` | 🥼 | `:lab_coat:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🦺 | `:safety_vest:` | 👔 | `:necktie:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 👕 | `:shirt:` `:tshirt:` | 👖 | `:jeans:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🧣 | `:scarf:` | 🧤 | `:gloves:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🧥 | `:coat:` | 🧦 | `:socks:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 👗 | `:dress:` | 👘 | `:kimono:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🥻 | `:sari:` | 🩱 | `:one_piece_swimsuit:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🩲 | `:swim_brief:` | 🩳 | `:shorts:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 👙 | `:bikini:` | 👚 | `:womans_clothes:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🪭 | `:folding_hand_fan:` | 👛 | `:purse:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 👜 | `:handbag:` | 👝 | `:pouch:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🛍️ | `:shopping:` | 🎒 | `:school_satchel:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🩴 | `:thong_sandal:` | 👞 | `:mans_shoe:` `:shoe:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 👟 | `:athletic_shoe:` | 🥾 | `:hiking_boot:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🥿 | `:flat_shoe:` | 👠 | `:high_heel:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 👡 | `:sandal:` | 🩰 | `:ballet_shoes:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 👢 | `:boot:` | 🪮 | `:hair_pick:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 👑 | `:crown:` | 👒 | `:womans_hat:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🎩 | `:tophat:` | 🎓 | `:mortar_board:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🧢 | `:billed_cap:` | 🪖 | `:military_helmet:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | ⛑️ | `:rescue_worker_helmet:` | 📿 | `:prayer_beads:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 💄 | `:lipstick:` | 💍 | `:ring:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 💎 | `:gem:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Sound

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🔇 | `:mute:` | 🔈 | `:speaker:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🔉 | `:sound:` | 🔊 | `:loud_sound:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 📢 | `:loudspeaker:` | 📣 | `:mega:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 📯 | `:postal_horn:` | 🔔 | `:bell:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🔕 | `:no_bell:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Music

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🎼 | `:musical_score:` | 🎵 | `:musical_note:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🎶 | `:notes:` | 🎙️ | `:studio_microphone:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🎚️ | `:level_slider:` | 🎛️ | `:control_knobs:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🎤 | `:microphone:` | 🎧 | `:headphones:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 📻 | `:radio:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Musical Instrument

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🎷 | `:saxophone:` | 🎺 | `:trumpet:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🪗 | `:accordion:` | 🎸 | `:guitar:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🎹 | `:musical_keyboard:` | 🎻 | `:violin:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🪕 | `:banjo:` | 🥁 | `:drum:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🪘 | `:long_drum:` | 🪇 | `:maracas:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🪈 | `:flute:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Phone

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 📱 | `:iphone:` | 📲 | `:calling:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | ☎️ | `:phone:` `:telephone:` | 📞 | `:telephone_receiver:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 📟 | `:pager:` | 📠 | `:fax:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Computer

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🔋 | `:battery:` | 🪫 | `:low_battery:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🔌 | `:electric_plug:` | 💻 | `:computer:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🖥️ | `:desktop_computer:` | 🖨️ | `:printer:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | ⌨️ | `:keyboard:` | 🖱️ | `:computer_mouse:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🖲️ | `:trackball:` | 💽 | `:minidisc:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 💾 | `:floppy_disk:` | 💿 | `:cd:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 📀 | `:dvd:` | 🧮 | `:abacus:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Light & Video

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🎥 | `:movie_camera:` | 🎞️ | `:film_strip:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 📽️ | `:film_projector:` | 🎬 | `:clapper:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 📺 | `:tv:` | 📷 | `:camera:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 📸 | `:camera_flash:` | 📹 | `:video_camera:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 📼 | `:vhs:` | 🔍 | `:mag:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🔎 | `:mag_right:` | 🕯️ | `:candle:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 💡 | `:bulb:` | 🔦 | `:flashlight:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🏮 | `:izakaya_lantern:` `:lantern:` | 🪔 | `:diya_lamp:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Book Paper

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 📔 | `:notebook_with_decorative_cover:` | 📕 | `:closed_book:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 📖 | `:book:` `:open_book:` | 📗 | `:green_book:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 📘 | `:blue_book:` | 📙 | `:orange_book:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 📚 | `:books:` | 📓 | `:notebook:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 📒 | `:ledger:` | 📃 | `:page_with_curl:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 📜 | `:scroll:` | 📄 | `:page_facing_up:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 📰 | `:newspaper:` | 🗞️ | `:newspaper_roll:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 📑 | `:bookmark_tabs:` | 🔖 | `:bookmark:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🏷️ | `:label:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Money

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🪙 | `:coin:` | 💰 | `:moneybag:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 💴 | `:yen:` | 💵 | `:dollar:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 💶 | `:euro:` | 💷 | `:pound:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 💸 | `:money_with_wings:` | 💳 | `:credit_card:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🧾 | `:receipt:` | 💹 | `:chart:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Mail

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | ✉️ | `:envelope:` | 📧 | `:e-mail:` `:email:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 📨 | `:incoming_envelope:` | 📩 | `:envelope_with_arrow:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 📤 | `:outbox_tray:` | 📥 | `:inbox_tray:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 📦 | `:package:` | 📫 | `:mailbox:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 📪 | `:mailbox_closed:` | 📬 | `:mailbox_with_mail:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 📭 | `:mailbox_with_no_mail:` | 📮 | `:postbox:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🗳️ | `:ballot_box:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Writing

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | ✏️ | `:pencil2:` | ✒️ | `:black_nib:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🖋️ | `:fountain_pen:` | 🖊️ | `:pen:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🖌️ | `:paintbrush:` | 🖍️ | `:crayon:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 📝 | `:memo:` `:pencil:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Office

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 💼 | `:briefcase:` | 📁 | `:file_folder:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 📂 | `:open_file_folder:` | 🗂️ | `:card_index_dividers:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 📅 | `:date:` | 📆 | `:calendar:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🗒️ | `:spiral_notepad:` | 🗓️ | `:spiral_calendar:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 📇 | `:card_index:` | 📈 | `:chart_with_upwards_trend:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 📉 | `:chart_with_downwards_trend:` | 📊 | `:bar_chart:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 📋 | `:clipboard:` | 📌 | `:pushpin:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 📍 | `:round_pushpin:` | 📎 | `:paperclip:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🖇️ | `:paperclips:` | 📏 | `:straight_ruler:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 📐 | `:triangular_ruler:` | ✂️ | `:scissors:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🗃️ | `:card_file_box:` | 🗄️ | `:file_cabinet:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🗑️ | `:wastebasket:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Lock

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🔒 | `:lock:` | 🔓 | `:unlock:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🔏 | `:lock_with_ink_pen:` | 🔐 | `:closed_lock_with_key:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🔑 | `:key:` | 🗝️ | `:old_key:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Tool

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🔨 | `:hammer:` | 🪓 | `:axe:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | ⛏️ | `:pick:` | ⚒️ | `:hammer_and_pick:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🛠️ | `:hammer_and_wrench:` | 🗡️ | `:dagger:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | ⚔️ | `:crossed_swords:` | 💣 | `:bomb:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🪃 | `:boomerang:` | 🏹 | `:bow_and_arrow:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🛡️ | `:shield:` | 🪚 | `:carpentry_saw:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🔧 | `:wrench:` | 🪛 | `:screwdriver:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🔩 | `:nut_and_bolt:` | ⚙️ | `:gear:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🗜️ | `:clamp:` | ⚖️ | `:balance_scale:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🦯 | `:probing_cane:` | 🔗 | `:link:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | ⛓️ | `:chains:` | 🪝 | `:hook:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🧰 | `:toolbox:` | 🧲 | `:magnet:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🪜 | `:ladder:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Science

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | ⚗️ | `:alembic:` | 🧪 | `:test_tube:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🧫 | `:petri_dish:` | 🧬 | `:dna:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🔬 | `:microscope:` | 🔭 | `:telescope:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 📡 | `:satellite:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Medical

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 💉 | `:syringe:` | 🩸 | `:drop_of_blood:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 💊 | `:pill:` | 🩹 | `:adhesive_bandage:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🩼 | `:crutch:` | 🩺 | `:stethoscope:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🩻 | `:x_ray:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Household

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🚪 | `:door:` | 🛗 | `:elevator:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🪞 | `:mirror:` | 🪟 | `:window:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🛏️ | `:bed:` | 🛋️ | `:couch_and_lamp:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🪑 | `:chair:` | 🚽 | `:toilet:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🪠 | `:plunger:` | 🚿 | `:shower:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🛁 | `:bathtub:` | 🪤 | `:mouse_trap:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🪒 | `:razor:` | 🧴 | `:lotion_bottle:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🧷 | `:safety_pin:` | 🧹 | `:broom:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🧺 | `:basket:` | 🧻 | `:roll_of_paper:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🪣 | `:bucket:` | 🧼 | `:soap:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🫧 | `:bubbles:` | 🪥 | `:toothbrush:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🧽 | `:sponge:` | 🧯 | `:fire_extinguisher:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🛒 | `:shopping_cart:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Other Object

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🚬 | `:smoking:` | ⚰️ | `:coffin:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🪦 | `:headstone:` | ⚱️ | `:funeral_urn:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🧿 | `:nazar_amulet:` | 🪬 | `:hamsa:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🗿 | `:moyai:` | 🪧 | `:placard:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#objects) | 🪪 | `:identification_card:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

## 符号

- [Transport Sign](https://gohugo.io/quick-reference/emojis/#transport-sign)
- [Warning](https://gohugo.io/quick-reference/emojis/#warning)
- [Arrow](https://gohugo.io/quick-reference/emojis/#arrow)
- [Religion](https://gohugo.io/quick-reference/emojis/#religion)
- [Zodiac](https://gohugo.io/quick-reference/emojis/#zodiac)
- [Av Symbol](https://gohugo.io/quick-reference/emojis/#av-symbol)
- [Gender](https://gohugo.io/quick-reference/emojis/#gender)
- [Math](https://gohugo.io/quick-reference/emojis/#math)
- [Punctuation](https://gohugo.io/quick-reference/emojis/#punctuation)
- [Currency](https://gohugo.io/quick-reference/emojis/#currency)
- [Other Symbol](https://gohugo.io/quick-reference/emojis/#other-symbol)
- [Keycap](https://gohugo.io/quick-reference/emojis/#keycap)
- [Alphanum](https://gohugo.io/quick-reference/emojis/#alphanum)
- [Geometric](https://gohugo.io/quick-reference/emojis/#geometric)

### Transport Sign

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🏧 | `:atm:` | 🚮 | `:put_litter_in_its_place:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🚰 | `:potable_water:` | ♿ | `:wheelchair:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🚹 | `:mens:` | 🚺 | `:womens:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🚻 | `:restroom:` | 🚼 | `:baby_symbol:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🚾 | `:wc:` | 🛂 | `:passport_control:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🛃 | `:customs:` | 🛄 | `:baggage_claim:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🛅 | `:left_luggage:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Warning

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | ⚠️ | `:warning:` | 🚸 | `:children_crossing:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | ⛔ | `:no_entry:` | 🚫 | `:no_entry_sign:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🚳 | `:no_bicycles:` | 🚭 | `:no_smoking:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🚯 | `:do_not_litter:` | 🚱 | `:non-potable_water:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🚷 | `:no_pedestrians:` | 📵 | `:no_mobile_phones:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🔞 | `:underage:` | ☢️ | `:radioactive:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | ☣️ | `:biohazard:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Arrow

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | ⬆️ | `:arrow_up:` | ↗️ | `:arrow_upper_right:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | ➡️ | `:arrow_right:` | ↘️ | `:arrow_lower_right:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | ⬇️ | `:arrow_down:` | ↙️ | `:arrow_lower_left:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | ⬅️ | `:arrow_left:` | ↖️ | `:arrow_upper_left:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | ↕️ | `:arrow_up_down:` | ↔️ | `:left_right_arrow:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | ↩️ | `:leftwards_arrow_with_hook:` | ↪️ | `:arrow_right_hook:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | ⤴️ | `:arrow_heading_up:` | ⤵️ | `:arrow_heading_down:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🔃 | `:arrows_clockwise:` | 🔄 | `:arrows_counterclockwise:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🔙 | `:back:` | 🔚 | `:end:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🔛 | `:on:` | 🔜 | `:soon:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🔝 | `:top:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Religion

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🛐 | `:place_of_worship:` | ⚛️ | `:atom_symbol:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🕉️ | `:om:` | ✡️ | `:star_of_david:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | ☸️ | `:wheel_of_dharma:` | ☯️ | `:yin_yang:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | ✝️ | `:latin_cross:` | ☦️ | `:orthodox_cross:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | ☪️ | `:star_and_crescent:` | ☮️ | `:peace_symbol:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🕎 | `:menorah:` | 🔯 | `:six_pointed_star:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🪯 | `:khanda:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Zodiac

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | ♈ | `:aries:` | ♉ | `:taurus:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | ♊ | `:gemini:` | ♋ | `:cancer:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | ♌ | `:leo:` | ♍ | `:virgo:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | ♎ | `:libra:` | ♏ | `:scorpius:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | ♐ | `:sagittarius:` | ♑ | `:capricorn:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | ♒ | `:aquarius:` | ♓ | `:pisces:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | ⛎ | `:ophiuchus:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Av Symbol

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🔀 | `:twisted_rightwards_arrows:` | 🔁 | `:repeat:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🔂 | `:repeat_one:` | ▶️ | `:arrow_forward:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | ⏩ | `:fast_forward:` | ⏭️ | `:next_track_button:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | ⏯️ | `:play_or_pause_button:` | ◀️ | `:arrow_backward:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | ⏪ | `:rewind:` | ⏮️ | `:previous_track_button:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🔼 | `:arrow_up_small:` | ⏫ | `:arrow_double_up:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🔽 | `:arrow_down_small:` | ⏬ | `:arrow_double_down:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | ⏸️ | `:pause_button:` | ⏹️ | `:stop_button:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | ⏺️ | `:record_button:` | ⏏️ | `:eject_button:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🎦 | `:cinema:` | 🔅 | `:low_brightness:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🔆 | `:high_brightness:` | 📶 | `:signal_strength:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🛜 | `:wireless:` | 📳 | `:vibration_mode:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 📴 | `:mobile_phone_off:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Gender

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | ♀️ | `:female_sign:` | ♂️ | `:male_sign:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | ⚧️ | `:transgender_symbol:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Math

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | ✖️ | `:heavy_multiplication_x:` | ➕ | `:heavy_plus_sign:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | ➖ | `:heavy_minus_sign:` | ➗ | `:heavy_division_sign:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🟰 | `:heavy_equals_sign:` | ♾️ | `:infinity:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Punctuation

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | ‼️ | `:bangbang:` | ⁉️ | `:interrobang:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | ❓ | `:question:` | ❔ | `:grey_question:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | ❕ | `:grey_exclamation:` | ❗ | `:exclamation:` `:heavy_exclamation_mark:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 〰️ | `:wavy_dash:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Currency

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 💱 | `:currency_exchange:` | 💲 | `:heavy_dollar_sign:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Other Symbol

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | ⚕️ | `:medical_symbol:` | ♻️ | `:recycle:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | ⚜️ | `:fleur_de_lis:` | 🔱 | `:trident:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 📛 | `:name_badge:` | 🔰 | `:beginner:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | ⭕ | `:o:` | ✅ | `:white_check_mark:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | ☑️ | `:ballot_box_with_check:` | ✔️ | `:heavy_check_mark:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | ❌ | `:x:` | ❎ | `:negative_squared_cross_mark:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | ➰ | `:curly_loop:` | ➿ | `:loop:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 〽️ | `:part_alternation_mark:` | ✳️ | `:eight_spoked_asterisk:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | ✴️ | `:eight_pointed_black_star:` | ❇️ | `:sparkle:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | ©️ | `:copyright:` | ®️ | `:registered:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | ™️ | `:tm:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Keycap

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | #️⃣ | `:hash:` | \*️⃣ | `:asterisk:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 0️⃣ | `:zero:` | 1️⃣ | `:one:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 2️⃣ | `:two:` | 3️⃣ | `:three:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 4️⃣ | `:four:` | 5️⃣ | `:five:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 6️⃣ | `:six:` | 7️⃣ | `:seven:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 8️⃣ | `:eight:` | 9️⃣ | `:nine:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🔟 | `:keycap_ten:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Alphanum

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🔠 | `:capital_abcd:` | 🔡 | `:abcd:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🔢 | `:1234:` | 🔣 | `:symbols:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🔤 | `:abc:` | 🅰️ | `:a:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🆎 | `:ab:` | 🅱️ | `:b:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🆑 | `:cl:` | 🆒 | `:cool:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🆓 | `:free:` | ℹ️ | `:information_source:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🆔 | `:id:` | Ⓜ️ | `:m:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🆕 | `:new:` | 🆖 | `:ng:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🅾️ | `:o2:` | 🆗 | `:ok:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🅿️ | `:parking:` | 🆘 | `:sos:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🆙 | `:up:` | 🆚 | `:vs:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🈁 | `:koko:` | 🈂️ | `:sa:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🈷️ | `:u6708:` | 🈶 | `:u6709:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🈯 | `:u6307:` | 🉐 | `:ideograph_advantage:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🈹 | `:u5272:` | 🈚 | `:u7121:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🈲 | `:u7981:` | 🉑 | `:accept:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🈸 | `:u7533:` | 🈴 | `:u5408:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🈳 | `:u7a7a:` | ㊗️ | `:congratulations:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | ㊙️ | `:secret:` | 🈺 | `:u55b6:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🈵 | `:u6e80:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Geometric

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🔴 | `:red_circle:` | 🟠 | `:orange_circle:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🟡 | `:yellow_circle:` | 🟢 | `:green_circle:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🔵 | `:large_blue_circle:` | 🟣 | `:purple_circle:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🟤 | `:brown_circle:` | ⚫ | `:black_circle:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | ⚪ | `:white_circle:` | 🟥 | `:red_square:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🟧 | `:orange_square:` | 🟨 | `:yellow_square:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🟩 | `:green_square:` | 🟦 | `:blue_square:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🟪 | `:purple_square:` | 🟫 | `:brown_square:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | ⬛ | `:black_large_square:` | ⬜ | `:white_large_square:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | ◼️ | `:black_medium_square:` | ◻️ | `:white_medium_square:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | ◾ | `:black_medium_small_square:` | ◽ | `:white_medium_small_square:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | ▪️ | `:black_small_square:` | ▫️ | `:white_small_square:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🔶 | `:large_orange_diamond:` | 🔷 | `:large_blue_diamond:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🔸 | `:small_orange_diamond:` | 🔹 | `:small_blue_diamond:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🔺 | `:small_red_triangle:` | 🔻 | `:small_red_triangle_down:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 💠 | `:diamond_shape_with_a_dot_inside:` | 🔘 | `:radio_button:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#symbols) | 🔳 | `:white_square_button:` | 🔲 | `:black_square_button:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

## 旗帜

- [Flag](https://gohugo.io/quick-reference/emojis/#flag)
- [Country Flag](https://gohugo.io/quick-reference/emojis/#country-flag)
- [Subdivision Flag](https://gohugo.io/quick-reference/emojis/#subdivision-flag)

### Flag

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🏁 | `:checkered_flag:` | 🚩 | `:triangular_flag_on_post:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🎌 | `:crossed_flags:` | 🏴 | `:black_flag:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🏳️ | `:white_flag:` | 🏳️‍🌈 | `:rainbow_flag:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🏳️‍⚧️ | `:transgender_flag:` | 🏴‍☠️ | `:pirate_flag:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Country Flag

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇦🇨 | `:ascension_island:` | 🇦🇩 | `:andorra:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇦🇪 | `:united_arab_emirates:` | 🇦🇫 | `:afghanistan:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇦🇬 | `:antigua_barbuda:` | 🇦🇮 | `:anguilla:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇦🇱 | `:albania:` | 🇦🇲 | `:armenia:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇦🇴 | `:angola:` | 🇦🇶 | `:antarctica:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇦🇷 | `:argentina:` | 🇦🇸 | `:american_samoa:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇦🇹 | `:austria:` | 🇦🇺 | `:australia:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇦🇼 | `:aruba:` | 🇦🇽 | `:aland_islands:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇦🇿 | `:azerbaijan:` | 🇧🇦 | `:bosnia_herzegovina:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇧🇧 | `:barbados:` | 🇧🇩 | `:bangladesh:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇧🇪 | `:belgium:` | 🇧🇫 | `:burkina_faso:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇧🇬 | `:bulgaria:` | 🇧🇭 | `:bahrain:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇧🇮 | `:burundi:` | 🇧🇯 | `:benin:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇧🇱 | `:st_barthelemy:` | 🇧🇲 | `:bermuda:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇧🇳 | `:brunei:` | 🇧🇴 | `:bolivia:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇧🇶 | `:caribbean_netherlands:` | 🇧🇷 | `:brazil:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇧🇸 | `:bahamas:` | 🇧🇹 | `:bhutan:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇧🇻 | `:bouvet_island:` | 🇧🇼 | `:botswana:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇧🇾 | `:belarus:` | 🇧🇿 | `:belize:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇨🇦 | `:canada:` | 🇨🇨 | `:cocos_islands:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇨🇩 | `:congo_kinshasa:` | 🇨🇫 | `:central_african_republic:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇨🇬 | `:congo_brazzaville:` | 🇨🇭 | `:switzerland:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇨🇮 | `:cote_divoire:` | 🇨🇰 | `:cook_islands:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇨🇱 | `:chile:` | 🇨🇲 | `:cameroon:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇨🇳 | `:cn:` | 🇨🇴 | `:colombia:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇨🇵 | `:clipperton_island:` | 🇨🇷 | `:costa_rica:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇨🇺 | `:cuba:` | 🇨🇻 | `:cape_verde:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇨🇼 | `:curacao:` | 🇨🇽 | `:christmas_island:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇨🇾 | `:cyprus:` | 🇨🇿 | `:czech_republic:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇩🇪 | `:de:` | 🇩🇬 | `:diego_garcia:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇩🇯 | `:djibouti:` | 🇩🇰 | `:denmark:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇩🇲 | `:dominica:` | 🇩🇴 | `:dominican_republic:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇩🇿 | `:algeria:` | 🇪🇦 | `:ceuta_melilla:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇪🇨 | `:ecuador:` | 🇪🇪 | `:estonia:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇪🇬 | `:egypt:` | 🇪🇭 | `:western_sahara:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇪🇷 | `:eritrea:` | 🇪🇸 | `:es:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇪🇹 | `:ethiopia:` | 🇪🇺 | `:eu:` `:european_union:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇫🇮 | `:finland:` | 🇫🇯 | `:fiji:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇫🇰 | `:falkland_islands:` | 🇫🇲 | `:micronesia:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇫🇴 | `:faroe_islands:` | 🇫🇷 | `:fr:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇬🇦 | `:gabon:` | 🇬🇧 | `:gb:` `:uk:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇬🇩 | `:grenada:` | 🇬🇪 | `:georgia:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇬🇫 | `:french_guiana:` | 🇬🇬 | `:guernsey:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇬🇭 | `:ghana:` | 🇬🇮 | `:gibraltar:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇬🇱 | `:greenland:` | 🇬🇲 | `:gambia:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇬🇳 | `:guinea:` | 🇬🇵 | `:guadeloupe:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇬🇶 | `:equatorial_guinea:` | 🇬🇷 | `:greece:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇬🇸 | `:south_georgia_south_sandwich_islands:` | 🇬🇹 | `:guatemala:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇬🇺 | `:guam:` | 🇬🇼 | `:guinea_bissau:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇬🇾 | `:guyana:` | 🇭🇰 | `:hong_kong:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇭🇲 | `:heard_mcdonald_islands:` | 🇭🇳 | `:honduras:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇭🇷 | `:croatia:` | 🇭🇹 | `:haiti:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇭🇺 | `:hungary:` | 🇮🇨 | `:canary_islands:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇮🇩 | `:indonesia:` | 🇮🇪 | `:ireland:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇮🇱 | `:israel:` | 🇮🇲 | `:isle_of_man:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇮🇳 | `:india:` | 🇮🇴 | `:british_indian_ocean_territory:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇮🇶 | `:iraq:` | 🇮🇷 | `:iran:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇮🇸 | `:iceland:` | 🇮🇹 | `:it:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇯🇪 | `:jersey:` | 🇯🇲 | `:jamaica:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇯🇴 | `:jordan:` | 🇯🇵 | `:jp:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇰🇪 | `:kenya:` | 🇰🇬 | `:kyrgyzstan:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇰🇭 | `:cambodia:` | 🇰🇮 | `:kiribati:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇰🇲 | `:comoros:` | 🇰🇳 | `:st_kitts_nevis:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇰🇵 | `:north_korea:` | 🇰🇷 | `:kr:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇰🇼 | `:kuwait:` | 🇰🇾 | `:cayman_islands:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇰🇿 | `:kazakhstan:` | 🇱🇦 | `:laos:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇱🇧 | `:lebanon:` | 🇱🇨 | `:st_lucia:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇱🇮 | `:liechtenstein:` | 🇱🇰 | `:sri_lanka:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇱🇷 | `:liberia:` | 🇱🇸 | `:lesotho:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇱🇹 | `:lithuania:` | 🇱🇺 | `:luxembourg:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇱🇻 | `:latvia:` | 🇱🇾 | `:libya:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇲🇦 | `:morocco:` | 🇲🇨 | `:monaco:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇲🇩 | `:moldova:` | 🇲🇪 | `:montenegro:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇲🇫 | `:st_martin:` | 🇲🇬 | `:madagascar:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇲🇭 | `:marshall_islands:` | 🇲🇰 | `:macedonia:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇲🇱 | `:mali:` | 🇲🇲 | `:myanmar:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇲🇳 | `:mongolia:` | 🇲🇴 | `:macau:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇲🇵 | `:northern_mariana_islands:` | 🇲🇶 | `:martinique:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇲🇷 | `:mauritania:` | 🇲🇸 | `:montserrat:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇲🇹 | `:malta:` | 🇲🇺 | `:mauritius:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇲🇻 | `:maldives:` | 🇲🇼 | `:malawi:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇲🇽 | `:mexico:` | 🇲🇾 | `:malaysia:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇲🇿 | `:mozambique:` | 🇳🇦 | `:namibia:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇳🇨 | `:new_caledonia:` | 🇳🇪 | `:niger:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇳🇫 | `:norfolk_island:` | 🇳🇬 | `:nigeria:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇳🇮 | `:nicaragua:` | 🇳🇱 | `:netherlands:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇳🇴 | `:norway:` | 🇳🇵 | `:nepal:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇳🇷 | `:nauru:` | 🇳🇺 | `:niue:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇳🇿 | `:new_zealand:` | 🇴🇲 | `:oman:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇵🇦 | `:panama:` | 🇵🇪 | `:peru:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇵🇫 | `:french_polynesia:` | 🇵🇬 | `:papua_new_guinea:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇵🇭 | `:philippines:` | 🇵🇰 | `:pakistan:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇵🇱 | `:poland:` | 🇵🇲 | `:st_pierre_miquelon:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇵🇳 | `:pitcairn_islands:` | 🇵🇷 | `:puerto_rico:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇵🇸 | `:palestinian_territories:` | 🇵🇹 | `:portugal:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇵🇼 | `:palau:` | 🇵🇾 | `:paraguay:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇶🇦 | `:qatar:` | 🇷🇪 | `:reunion:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇷🇴 | `:romania:` | 🇷🇸 | `:serbia:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇷🇺 | `:ru:` | 🇷🇼 | `:rwanda:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇸🇦 | `:saudi_arabia:` | 🇸🇧 | `:solomon_islands:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇸🇨 | `:seychelles:` | 🇸🇩 | `:sudan:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇸🇪 | `:sweden:` | 🇸🇬 | `:singapore:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇸🇭 | `:st_helena:` | 🇸🇮 | `:slovenia:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇸🇯 | `:svalbard_jan_mayen:` | 🇸🇰 | `:slovakia:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇸🇱 | `:sierra_leone:` | 🇸🇲 | `:san_marino:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇸🇳 | `:senegal:` | 🇸🇴 | `:somalia:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇸🇷 | `:suriname:` | 🇸🇸 | `:south_sudan:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇸🇹 | `:sao_tome_principe:` | 🇸🇻 | `:el_salvador:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇸🇽 | `:sint_maarten:` | 🇸🇾 | `:syria:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇸🇿 | `:swaziland:` | 🇹🇦 | `:tristan_da_cunha:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇹🇨 | `:turks_caicos_islands:` | 🇹🇩 | `:chad:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇹🇫 | `:french_southern_territories:` | 🇹🇬 | `:togo:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇹🇭 | `:thailand:` | 🇹🇯 | `:tajikistan:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇹🇰 | `:tokelau:` | 🇹🇱 | `:timor_leste:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇹🇲 | `:turkmenistan:` | 🇹🇳 | `:tunisia:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇹🇴 | `:tonga:` | 🇹🇷 | `:tr:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇹🇹 | `:trinidad_tobago:` | 🇹🇻 | `:tuvalu:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇹🇼 | `:taiwan:` | 🇹🇿 | `:tanzania:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇺🇦 | `:ukraine:` | 🇺🇬 | `:uganda:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇺🇲 | `:us_outlying_islands:` | 🇺🇳 | `:united_nations:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇺🇸 | `:us:` | 🇺🇾 | `:uruguay:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇺🇿 | `:uzbekistan:` | 🇻🇦 | `:vatican_city:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇻🇨 | `:st_vincent_grenadines:` | 🇻🇪 | `:venezuela:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇻🇬 | `:british_virgin_islands:` | 🇻🇮 | `:us_virgin_islands:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇻🇳 | `:vietnam:` | 🇻🇺 | `:vanuatu:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇼🇫 | `:wallis_futuna:` | 🇼🇸 | `:samoa:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇽🇰 | `:kosovo:` | 🇾🇪 | `:yemen:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇾🇹 | `:mayotte:` | 🇿🇦 | `:south_africa:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🇿🇲 | `:zambia:` | 🇿🇼 | `:zimbabwe:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

### Subdivision Flag

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🏴󠁧󠁢󠁥󠁮󠁧󠁿 | `:england:` | 🏴󠁧󠁢󠁳󠁣󠁴󠁿 | `:scotland:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#flags) | 🏴󠁧󠁢󠁷󠁬󠁳󠁿 | `:wales:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |

## GitHub 自定义 emoji

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](https://gohugo.io/quick-reference/emojis/#github-custom-emoji) | :accessibility: | `:accessibility:` | :atom: | `:atom:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#github-custom-emoji) | :basecamp: | `:basecamp:` | :basecampy: | `:basecampy:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#github-custom-emoji) | :bowtie: | `:bowtie:` | :copilot: | `:copilot:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#github-custom-emoji) | :dependabot: | `:dependabot:` | :electron: | `:electron:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#github-custom-emoji) | :feelsgood: | `:feelsgood:` | :finnadie: | `:finnadie:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#github-custom-emoji) | :fishsticks: | `:fishsticks:` | :goberserk: | `:goberserk:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#github-custom-emoji) | :godmode: | `:godmode:` | :hurtrealbad: | `:hurtrealbad:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#github-custom-emoji) | :neckbeard: | `:neckbeard:` | :octocat: | `:octocat:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#github-custom-emoji) | :rage1: | `:rage1:` | :rage2: | `:rage2:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#github-custom-emoji) | :rage3: | `:rage3:` | :rage4: | `:rage4:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#github-custom-emoji) | :shipit: | `:shipit:` | :suspect: | `:suspect:` | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
| [top](https://gohugo.io/quick-reference/emojis/#github-custom-emoji) | :trollface: | `:trollface:` |  |  | [top](https://gohugo.io/quick-reference/emojis/#table-of-contents) |
