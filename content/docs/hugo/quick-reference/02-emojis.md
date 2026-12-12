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

要在模板中处理 emoji 短代码，请使用 [`emojify`](/docs/hugo/functions/transform/emojify/) 函数，或让字符串经过 `Page` 对象上的 [`RenderString`](/docs/hugo/methods/page/renderstring/) 方法：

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

- [Face Smiling](/docs/hugo/quick-reference/02-emojis/#face-smiling)
- [Face Affection](/docs/hugo/quick-reference/02-emojis/#face-affection)
- [Face Tongue](/docs/hugo/quick-reference/02-emojis/#face-tongue)
- [Face Hand](/docs/hugo/quick-reference/02-emojis/#face-hand)
- [Face Neutral Skeptical](/docs/hugo/quick-reference/02-emojis/#face-neutral-skeptical)
- [Face Sleepy](/docs/hugo/quick-reference/02-emojis/#face-sleepy)
- [Face Unwell](/docs/hugo/quick-reference/02-emojis/#face-unwell)
- [Face Hat](/docs/hugo/quick-reference/02-emojis/#face-hat)
- [Face Glasses](/docs/hugo/quick-reference/02-emojis/#face-glasses)
- [Face Concerned](/docs/hugo/quick-reference/02-emojis/#face-concerned)
- [Face Negative](/docs/hugo/quick-reference/02-emojis/#face-negative)
- [Face Costume](/docs/hugo/quick-reference/02-emojis/#face-costume)
- [Cat Face](/docs/hugo/quick-reference/02-emojis/#cat-face)
- [Monkey Face](/docs/hugo/quick-reference/02-emojis/#monkey-face)
- [Heart](/docs/hugo/quick-reference/02-emojis/#heart)
- [Emotion](/docs/hugo/quick-reference/02-emojis/#emotion)

### Face Smiling

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 😀 | `:grinning:` | 😃 | `:smiley:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 😄 | `:smile:` | 😁 | `:grin:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 😆 | `:laughing:` `:satisfied:` | 😅 | `:sweat_smile:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 🤣 | `:rofl:` | 😂 | `:joy:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 🙂 | `:slightly_smiling_face:` | 🙃 | `:upside_down_face:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 🫠 | `:melting_face:` | 😉 | `:wink:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 😊 | `:blush:` | 😇 | `:innocent:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Face Affection

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 🥰 | `:smiling_face_with_three_hearts:` | 😍 | `:heart_eyes:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 🤩 | `:star_struck:` | 😘 | `:kissing_heart:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 😗 | `:kissing:` | ☺️ | `:relaxed:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 😚 | `:kissing_closed_eyes:` | 😙 | `:kissing_smiling_eyes:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 🥲 | `:smiling_face_with_tear:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Face Tongue

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 😋 | `:yum:` | 😛 | `:stuck_out_tongue:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 😜 | `:stuck_out_tongue_winking_eye:` | 🤪 | `:zany_face:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 😝 | `:stuck_out_tongue_closed_eyes:` | 🤑 | `:money_mouth_face:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Face Hand

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 🤗 | `:hugs:` | 🤭 | `:hand_over_mouth:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 🫢 | `:face_with_open_eyes_and_hand_over_mouth:` | 🫣 | `:face_with_peeking_eye:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 🤫 | `:shushing_face:` | 🤔 | `:thinking:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 🫡 | `:saluting_face:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Face Neutral Skeptical

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 🤐 | `:zipper_mouth_face:` | 🤨 | `:raised_eyebrow:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 😐 | `:neutral_face:` | 😑 | `:expressionless:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 😶 | `:no_mouth:` | 🫥 | `:dotted_line_face:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 😶‍🌫️ | `:face_in_clouds:` | 😏 | `:smirk:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 😒 | `:unamused:` | 🙄 | `:roll_eyes:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 😬 | `:grimacing:` | 😮‍💨 | `:face_exhaling:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 🤥 | `:lying_face:` | 🫨 | `:shaking_face:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Face Sleepy

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 😌 | `:relieved:` | 😔 | `:pensive:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 😪 | `:sleepy:` | 🤤 | `:drooling_face:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 😴 | `:sleeping:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Face Unwell

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 😷 | `:mask:` | 🤒 | `:face_with_thermometer:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 🤕 | `:face_with_head_bandage:` | 🤢 | `:nauseated_face:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 🤮 | `:vomiting_face:` | 🤧 | `:sneezing_face:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 🥵 | `:hot_face:` | 🥶 | `:cold_face:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 🥴 | `:woozy_face:` | 😵 | `:dizzy_face:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 😵‍💫 | `:face_with_spiral_eyes:` | 🤯 | `:exploding_head:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Face Hat

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 🤠 | `:cowboy_hat_face:` | 🥳 | `:partying_face:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 🥸 | `:disguised_face:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Face Glasses

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 😎 | `:sunglasses:` | 🤓 | `:nerd_face:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 🧐 | `:monocle_face:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Face Concerned

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 😕 | `:confused:` | 🫤 | `:face_with_diagonal_mouth:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 😟 | `:worried:` | 🙁 | `:slightly_frowning_face:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | ☹️ | `:frowning_face:` | 😮 | `:open_mouth:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 😯 | `:hushed:` | 😲 | `:astonished:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 😳 | `:flushed:` | 🥺 | `:pleading_face:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 🥹 | `:face_holding_back_tears:` | 😦 | `:frowning:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 😧 | `:anguished:` | 😨 | `:fearful:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 😰 | `:cold_sweat:` | 😥 | `:disappointed_relieved:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 😢 | `:cry:` | 😭 | `:sob:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 😱 | `:scream:` | 😖 | `:confounded:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 😣 | `:persevere:` | 😞 | `:disappointed:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 😓 | `:sweat:` | 😩 | `:weary:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 😫 | `:tired_face:` | 🥱 | `:yawning_face:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Face Negative

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 😤 | `:triumph:` | 😡 | `:pout:` `:rage:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 😠 | `:angry:` | 🤬 | `:cursing_face:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 😈 | `:smiling_imp:` | 👿 | `:imp:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 💀 | `:skull:` | ☠️ | `:skull_and_crossbones:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Face Costume

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 💩 | `:hankey:` `:poop:` `:shit:` | 🤡 | `:clown_face:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 👹 | `:japanese_ogre:` | 👺 | `:japanese_goblin:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 👻 | `:ghost:` | 👽 | `:alien:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 👾 | `:space_invader:` | 🤖 | `:robot:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Cat Face

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 😺 | `:smiley_cat:` | 😸 | `:smile_cat:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 😹 | `:joy_cat:` | 😻 | `:heart_eyes_cat:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 😼 | `:smirk_cat:` | 😽 | `:kissing_cat:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 🙀 | `:scream_cat:` | 😿 | `:crying_cat_face:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 😾 | `:pouting_cat:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Monkey Face

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 🙈 | `:see_no_evil:` | 🙉 | `:hear_no_evil:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 🙊 | `:speak_no_evil:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Heart

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 💌 | `:love_letter:` | 💘 | `:cupid:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 💝 | `:gift_heart:` | 💖 | `:sparkling_heart:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 💗 | `:heartpulse:` | 💓 | `:heartbeat:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 💞 | `:revolving_hearts:` | 💕 | `:two_hearts:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 💟 | `:heart_decoration:` | ❣️ | `:heavy_heart_exclamation:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 💔 | `:broken_heart:` | ❤️‍🔥 | `:heart_on_fire:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | ❤️‍🩹 | `:mending_heart:` | ❤️ | `:heart:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 🩷 | `:pink_heart:` | 🧡 | `:orange_heart:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 💛 | `:yellow_heart:` | 💚 | `:green_heart:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 💙 | `:blue_heart:` | 🩵 | `:light_blue_heart:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 💜 | `:purple_heart:` | 🤎 | `:brown_heart:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 🖤 | `:black_heart:` | 🩶 | `:grey_heart:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 🤍 | `:white_heart:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Emotion

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 💋 | `:kiss:` | 💯 | `:100:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 💢 | `:anger:` | 💥 | `:boom:` `:collision:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 💫 | `:dizzy:` | 💦 | `:sweat_drops:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 💨 | `:dash:` | 🕳️ | `:hole:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 💬 | `:speech_balloon:` | 👁️‍🗨️ | `:eye_speech_bubble:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 🗨️ | `:left_speech_bubble:` | 🗯️ | `:right_anger_bubble:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#smileys--emotion) | 💭 | `:thought_balloon:` | 💤 | `:zzz:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

## 人物与身体

- [Hand Fingers Open](/docs/hugo/quick-reference/02-emojis/#hand-fingers-open)
- [Hand Fingers Partial](/docs/hugo/quick-reference/02-emojis/#hand-fingers-partial)
- [Hand Single Finger](/docs/hugo/quick-reference/02-emojis/#hand-single-finger)
- [Hand Fingers Closed](/docs/hugo/quick-reference/02-emojis/#hand-fingers-closed)
- [Hands](/docs/hugo/quick-reference/02-emojis/#hands)
- [Hand Prop](/docs/hugo/quick-reference/02-emojis/#hand-prop)
- [Body Parts](/docs/hugo/quick-reference/02-emojis/#body-parts)
- [Person](/docs/hugo/quick-reference/02-emojis/#person)
- [Person Gesture](/docs/hugo/quick-reference/02-emojis/#person-gesture)
- [Person Role](/docs/hugo/quick-reference/02-emojis/#person-role)
- [Person Fantasy](/docs/hugo/quick-reference/02-emojis/#person-fantasy)
- [Person Activity](/docs/hugo/quick-reference/02-emojis/#person-activity)
- [Person Sport](/docs/hugo/quick-reference/02-emojis/#person-sport)
- [Person Resting](/docs/hugo/quick-reference/02-emojis/#person-resting)
- [Family](/docs/hugo/quick-reference/02-emojis/#family)
- [Person Symbol](/docs/hugo/quick-reference/02-emojis/#person-symbol)

### Hand Fingers Open

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👋 | `:wave:` | 🤚 | `:raised_back_of_hand:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🖐️ | `:raised_hand_with_fingers_splayed:` | ✋ | `:hand:` `:raised_hand:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🖖 | `:vulcan_salute:` | 🫱 | `:rightwards_hand:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🫲 | `:leftwards_hand:` | 🫳 | `:palm_down_hand:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🫴 | `:palm_up_hand:` | 🫷 | `:leftwards_pushing_hand:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🫸 | `:rightwards_pushing_hand:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Hand Fingers Partial

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👌 | `:ok_hand:` | 🤌 | `:pinched_fingers:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🤏 | `:pinching_hand:` | ✌️ | `:v:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🤞 | `:crossed_fingers:` | 🫰 | `:hand_with_index_finger_and_thumb_crossed:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🤟 | `:love_you_gesture:` | 🤘 | `:metal:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🤙 | `:call_me_hand:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Hand Single Finger

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👈 | `:point_left:` | 👉 | `:point_right:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👆 | `:point_up_2:` | 🖕 | `:fu:` `:middle_finger:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👇 | `:point_down:` | ☝️ | `:point_up:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🫵 | `:index_pointing_at_the_viewer:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Hand Fingers Closed

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👍 | `:+1:` `:thumbsup:` | 👎 | `:-1:` `:thumbsdown:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | ✊ | `:fist:` `:fist_raised:` | 👊 | `:facepunch:` `:fist_oncoming:` `:punch:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🤛 | `:fist_left:` | 🤜 | `:fist_right:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Hands

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👏 | `:clap:` | 🙌 | `:raised_hands:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🫶 | `:heart_hands:` | 👐 | `:open_hands:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🤲 | `:palms_up_together:` | 🤝 | `:handshake:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🙏 | `:pray:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Hand Prop

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | ✍️ | `:writing_hand:` | 💅 | `:nail_care:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🤳 | `:selfie:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Body Parts

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 💪 | `:muscle:` | 🦾 | `:mechanical_arm:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🦿 | `:mechanical_leg:` | 🦵 | `:leg:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🦶 | `:foot:` | 👂 | `:ear:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🦻 | `:ear_with_hearing_aid:` | 👃 | `:nose:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🧠 | `:brain:` | 🫀 | `:anatomical_heart:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🫁 | `:lungs:` | 🦷 | `:tooth:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🦴 | `:bone:` | 👀 | `:eyes:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👁️ | `:eye:` | 👅 | `:tongue:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👄 | `:lips:` | 🫦 | `:biting_lip:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Person

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👶 | `:baby:` | 🧒 | `:child:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👦 | `:boy:` | 👧 | `:girl:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🧑 | `:adult:` | 👱 | `:blond_haired_person:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👨 | `:man:` | 🧔 | `:bearded_person:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🧔‍♂️ | `:man_beard:` | 🧔‍♀️ | `:woman_beard:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👨‍🦰 | `:red_haired_man:` | 👨‍🦱 | `:curly_haired_man:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👨‍🦳 | `:white_haired_man:` | 👨‍🦲 | `:bald_man:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👩 | `:woman:` | 👩‍🦰 | `:red_haired_woman:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🧑‍🦰 | `:person_red_hair:` | 👩‍🦱 | `:curly_haired_woman:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🧑‍🦱 | `:person_curly_hair:` | 👩‍🦳 | `:white_haired_woman:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🧑‍🦳 | `:person_white_hair:` | 👩‍🦲 | `:bald_woman:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🧑‍🦲 | `:person_bald:` | 👱‍♀️ | `:blond_haired_woman:` `:blonde_woman:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👱‍♂️ | `:blond_haired_man:` | 🧓 | `:older_adult:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👴 | `:older_man:` | 👵 | `:older_woman:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Person Gesture

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🙍 | `:frowning_person:` | 🙍‍♂️ | `:frowning_man:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🙍‍♀️ | `:frowning_woman:` | 🙎 | `:pouting_face:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🙎‍♂️ | `:pouting_man:` | 🙎‍♀️ | `:pouting_woman:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🙅 | `:no_good:` | 🙅‍♂️ | `:ng_man:` `:no_good_man:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🙅‍♀️ | `:ng_woman:` `:no_good_woman:` | 🙆 | `:ok_person:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🙆‍♂️ | `:ok_man:` | 🙆‍♀️ | `:ok_woman:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 💁 | `:information_desk_person:` `:tipping_hand_person:` | 💁‍♂️ | `:sassy_man:` `:tipping_hand_man:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 💁‍♀️ | `:sassy_woman:` `:tipping_hand_woman:` | 🙋 | `:raising_hand:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🙋‍♂️ | `:raising_hand_man:` | 🙋‍♀️ | `:raising_hand_woman:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🧏 | `:deaf_person:` | 🧏‍♂️ | `:deaf_man:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🧏‍♀️ | `:deaf_woman:` | 🙇 | `:bow:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🙇‍♂️ | `:bowing_man:` | 🙇‍♀️ | `:bowing_woman:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🤦 | `:facepalm:` | 🤦‍♂️ | `:man_facepalming:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🤦‍♀️ | `:woman_facepalming:` | 🤷 | `:shrug:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🤷‍♂️ | `:man_shrugging:` | 🤷‍♀️ | `:woman_shrugging:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Person Role

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🧑‍⚕️ | `:health_worker:` | 👨‍⚕️ | `:man_health_worker:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👩‍⚕️ | `:woman_health_worker:` | 🧑‍🎓 | `:student:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👨‍🎓 | `:man_student:` | 👩‍🎓 | `:woman_student:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🧑‍🏫 | `:teacher:` | 👨‍🏫 | `:man_teacher:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👩‍🏫 | `:woman_teacher:` | 🧑‍⚖️ | `:judge:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👨‍⚖️ | `:man_judge:` | 👩‍⚖️ | `:woman_judge:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🧑‍🌾 | `:farmer:` | 👨‍🌾 | `:man_farmer:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👩‍🌾 | `:woman_farmer:` | 🧑‍🍳 | `:cook:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👨‍🍳 | `:man_cook:` | 👩‍🍳 | `:woman_cook:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🧑‍🔧 | `:mechanic:` | 👨‍🔧 | `:man_mechanic:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👩‍🔧 | `:woman_mechanic:` | 🧑‍🏭 | `:factory_worker:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👨‍🏭 | `:man_factory_worker:` | 👩‍🏭 | `:woman_factory_worker:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🧑‍💼 | `:office_worker:` | 👨‍💼 | `:man_office_worker:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👩‍💼 | `:woman_office_worker:` | 🧑‍🔬 | `:scientist:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👨‍🔬 | `:man_scientist:` | 👩‍🔬 | `:woman_scientist:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🧑‍💻 | `:technologist:` | 👨‍💻 | `:man_technologist:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👩‍💻 | `:woman_technologist:` | 🧑‍🎤 | `:singer:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👨‍🎤 | `:man_singer:` | 👩‍🎤 | `:woman_singer:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🧑‍🎨 | `:artist:` | 👨‍🎨 | `:man_artist:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👩‍🎨 | `:woman_artist:` | 🧑‍✈️ | `:pilot:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👨‍✈️ | `:man_pilot:` | 👩‍✈️ | `:woman_pilot:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🧑‍🚀 | `:astronaut:` | 👨‍🚀 | `:man_astronaut:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👩‍🚀 | `:woman_astronaut:` | 🧑‍🚒 | `:firefighter:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👨‍🚒 | `:man_firefighter:` | 👩‍🚒 | `:woman_firefighter:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👮 | `:cop:` `:police_officer:` | 👮‍♂️ | `:policeman:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👮‍♀️ | `:policewoman:` | 🕵️ | `:detective:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🕵️‍♂️ | `:male_detective:` | 🕵️‍♀️ | `:female_detective:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 💂 | `:guard:` | 💂‍♂️ | `:guardsman:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 💂‍♀️ | `:guardswoman:` | 🥷 | `:ninja:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👷 | `:construction_worker:` | 👷‍♂️ | `:construction_worker_man:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👷‍♀️ | `:construction_worker_woman:` | 🫅 | `:person_with_crown:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🤴 | `:prince:` | 👸 | `:princess:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👳 | `:person_with_turban:` | 👳‍♂️ | `:man_with_turban:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👳‍♀️ | `:woman_with_turban:` | 👲 | `:man_with_gua_pi_mao:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🧕 | `:woman_with_headscarf:` | 🤵 | `:person_in_tuxedo:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🤵‍♂️ | `:man_in_tuxedo:` | 🤵‍♀️ | `:woman_in_tuxedo:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👰 | `:person_with_veil:` | 👰‍♂️ | `:man_with_veil:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👰‍♀️ | `:bride_with_veil:` `:woman_with_veil:` | 🤰 | `:pregnant_woman:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🫃 | `:pregnant_man:` | 🫄 | `:pregnant_person:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🤱 | `:breast_feeding:` | 👩‍🍼 | `:woman_feeding_baby:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👨‍🍼 | `:man_feeding_baby:` | 🧑‍🍼 | `:person_feeding_baby:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Person Fantasy

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👼 | `:angel:` | 🎅 | `:santa:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🤶 | `:mrs_claus:` | 🧑‍🎄 | `:mx_claus:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🦸 | `:superhero:` | 🦸‍♂️ | `:superhero_man:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🦸‍♀️ | `:superhero_woman:` | 🦹 | `:supervillain:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🦹‍♂️ | `:supervillain_man:` | 🦹‍♀️ | `:supervillain_woman:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🧙 | `:mage:` | 🧙‍♂️ | `:mage_man:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🧙‍♀️ | `:mage_woman:` | 🧚 | `:fairy:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🧚‍♂️ | `:fairy_man:` | 🧚‍♀️ | `:fairy_woman:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🧛 | `:vampire:` | 🧛‍♂️ | `:vampire_man:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🧛‍♀️ | `:vampire_woman:` | 🧜 | `:merperson:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🧜‍♂️ | `:merman:` | 🧜‍♀️ | `:mermaid:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🧝 | `:elf:` | 🧝‍♂️ | `:elf_man:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🧝‍♀️ | `:elf_woman:` | 🧞 | `:genie:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🧞‍♂️ | `:genie_man:` | 🧞‍♀️ | `:genie_woman:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🧟 | `:zombie:` | 🧟‍♂️ | `:zombie_man:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🧟‍♀️ | `:zombie_woman:` | 🧌 | `:troll:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Person Activity

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 💆 | `:massage:` | 💆‍♂️ | `:massage_man:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 💆‍♀️ | `:massage_woman:` | 💇 | `:haircut:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 💇‍♂️ | `:haircut_man:` | 💇‍♀️ | `:haircut_woman:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🚶 | `:walking:` | 🚶‍♂️ | `:walking_man:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🚶‍♀️ | `:walking_woman:` | 🧍 | `:standing_person:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🧍‍♂️ | `:standing_man:` | 🧍‍♀️ | `:standing_woman:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🧎 | `:kneeling_person:` | 🧎‍♂️ | `:kneeling_man:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🧎‍♀️ | `:kneeling_woman:` | 🧑‍🦯 | `:person_with_probing_cane:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👨‍🦯 | `:man_with_probing_cane:` | 👩‍🦯 | `:woman_with_probing_cane:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🧑‍🦼 | `:person_in_motorized_wheelchair:` | 👨‍🦼 | `:man_in_motorized_wheelchair:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👩‍🦼 | `:woman_in_motorized_wheelchair:` | 🧑‍🦽 | `:person_in_manual_wheelchair:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👨‍🦽 | `:man_in_manual_wheelchair:` | 👩‍🦽 | `:woman_in_manual_wheelchair:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🏃 | `:runner:` `:running:` | 🏃‍♂️ | `:running_man:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🏃‍♀️ | `:running_woman:` | 💃 | `:dancer:` `:woman_dancing:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🕺 | `:man_dancing:` | 🕴️ | `:business_suit_levitating:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👯 | `:dancers:` | 👯‍♂️ | `:dancing_men:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👯‍♀️ | `:dancing_women:` | 🧖 | `:sauna_person:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🧖‍♂️ | `:sauna_man:` | 🧖‍♀️ | `:sauna_woman:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🧗 | `:climbing:` | 🧗‍♂️ | `:climbing_man:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🧗‍♀️ | `:climbing_woman:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Person Sport

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🤺 | `:person_fencing:` | 🏇 | `:horse_racing:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | ⛷️ | `:skier:` | 🏂 | `:snowboarder:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🏌️ | `:golfing:` | 🏌️‍♂️ | `:golfing_man:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🏌️‍♀️ | `:golfing_woman:` | 🏄 | `:surfer:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🏄‍♂️ | `:surfing_man:` | 🏄‍♀️ | `:surfing_woman:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🚣 | `:rowboat:` | 🚣‍♂️ | `:rowing_man:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🚣‍♀️ | `:rowing_woman:` | 🏊 | `:swimmer:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🏊‍♂️ | `:swimming_man:` | 🏊‍♀️ | `:swimming_woman:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | ⛹️ | `:bouncing_ball_person:` | ⛹️‍♂️ | `:basketball_man:` `:bouncing_ball_man:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | ⛹️‍♀️ | `:basketball_woman:` `:bouncing_ball_woman:` | 🏋️ | `:weight_lifting:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🏋️‍♂️ | `:weight_lifting_man:` | 🏋️‍♀️ | `:weight_lifting_woman:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🚴 | `:bicyclist:` | 🚴‍♂️ | `:biking_man:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🚴‍♀️ | `:biking_woman:` | 🚵 | `:mountain_bicyclist:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🚵‍♂️ | `:mountain_biking_man:` | 🚵‍♀️ | `:mountain_biking_woman:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🤸 | `:cartwheeling:` | 🤸‍♂️ | `:man_cartwheeling:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🤸‍♀️ | `:woman_cartwheeling:` | 🤼 | `:wrestling:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🤼‍♂️ | `:men_wrestling:` | 🤼‍♀️ | `:women_wrestling:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🤽 | `:water_polo:` | 🤽‍♂️ | `:man_playing_water_polo:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🤽‍♀️ | `:woman_playing_water_polo:` | 🤾 | `:handball_person:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🤾‍♂️ | `:man_playing_handball:` | 🤾‍♀️ | `:woman_playing_handball:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🤹 | `:juggling_person:` | 🤹‍♂️ | `:man_juggling:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🤹‍♀️ | `:woman_juggling:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Person Resting

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🧘 | `:lotus_position:` | 🧘‍♂️ | `:lotus_position_man:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🧘‍♀️ | `:lotus_position_woman:` | 🛀 | `:bath:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🛌 | `:sleeping_bed:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Family

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🧑‍🤝‍🧑 | `:people_holding_hands:` | 👭 | `:two_women_holding_hands:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👫 | `:couple:` | 👬 | `:two_men_holding_hands:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 💏 | `:couplekiss:` | 👩‍❤️‍💋‍👨 | `:couplekiss_man_woman:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👨‍❤️‍💋‍👨 | `:couplekiss_man_man:` | 👩‍❤️‍💋‍👩 | `:couplekiss_woman_woman:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 💑 | `:couple_with_heart:` | 👩‍❤️‍👨 | `:couple_with_heart_woman_man:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👨‍❤️‍👨 | `:couple_with_heart_man_man:` | 👩‍❤️‍👩 | `:couple_with_heart_woman_woman:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👨‍👩‍👦 | `:family_man_woman_boy:` | 👨‍👩‍👧 | `:family_man_woman_girl:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👨‍👩‍👧‍👦 | `:family_man_woman_girl_boy:` | 👨‍👩‍👦‍👦 | `:family_man_woman_boy_boy:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👨‍👩‍👧‍👧 | `:family_man_woman_girl_girl:` | 👨‍👨‍👦 | `:family_man_man_boy:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👨‍👨‍👧 | `:family_man_man_girl:` | 👨‍👨‍👧‍👦 | `:family_man_man_girl_boy:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👨‍👨‍👦‍👦 | `:family_man_man_boy_boy:` | 👨‍👨‍👧‍👧 | `:family_man_man_girl_girl:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👩‍👩‍👦 | `:family_woman_woman_boy:` | 👩‍👩‍👧 | `:family_woman_woman_girl:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👩‍👩‍👧‍👦 | `:family_woman_woman_girl_boy:` | 👩‍👩‍👦‍👦 | `:family_woman_woman_boy_boy:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👩‍👩‍👧‍👧 | `:family_woman_woman_girl_girl:` | 👨‍👦 | `:family_man_boy:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👨‍👦‍👦 | `:family_man_boy_boy:` | 👨‍👧 | `:family_man_girl:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👨‍👧‍👦 | `:family_man_girl_boy:` | 👨‍👧‍👧 | `:family_man_girl_girl:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👩‍👦 | `:family_woman_boy:` | 👩‍👦‍👦 | `:family_woman_boy_boy:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👩‍👧 | `:family_woman_girl:` | 👩‍👧‍👦 | `:family_woman_girl_boy:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👩‍👧‍👧 | `:family_woman_girl_girl:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Person Symbol

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 🗣️ | `:speaking_head:` | 👤 | `:bust_in_silhouette:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👥 | `:busts_in_silhouette:` | 🫂 | `:people_hugging:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#people--body) | 👪 | `:family:` | 👣 | `:footprints:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

## 动物与自然

- [Animal Mammal](/docs/hugo/quick-reference/02-emojis/#animal-mammal)
- [Animal Bird](/docs/hugo/quick-reference/02-emojis/#animal-bird)
- [Animal Amphibian](/docs/hugo/quick-reference/02-emojis/#animal-amphibian)
- [Animal Reptile](/docs/hugo/quick-reference/02-emojis/#animal-reptile)
- [Animal Marine](/docs/hugo/quick-reference/02-emojis/#animal-marine)
- [Animal Bug](/docs/hugo/quick-reference/02-emojis/#animal-bug)
- [Plant Flower](/docs/hugo/quick-reference/02-emojis/#plant-flower)
- [Plant Other](/docs/hugo/quick-reference/02-emojis/#plant-other)

### Animal Mammal

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🐵 | `:monkey_face:` | 🐒 | `:monkey:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🦍 | `:gorilla:` | 🦧 | `:orangutan:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🐶 | `:dog:` | 🐕 | `:dog2:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🦮 | `:guide_dog:` | 🐕‍🦺 | `:service_dog:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🐩 | `:poodle:` | 🐺 | `:wolf:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🦊 | `:fox_face:` | 🦝 | `:raccoon:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🐱 | `:cat:` | 🐈 | `:cat2:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🐈‍⬛ | `:black_cat:` | 🦁 | `:lion:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🐯 | `:tiger:` | 🐅 | `:tiger2:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🐆 | `:leopard:` | 🐴 | `:horse:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🫎 | `:moose:` | 🫏 | `:donkey:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🐎 | `:racehorse:` | 🦄 | `:unicorn:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🦓 | `:zebra:` | 🦌 | `:deer:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🦬 | `:bison:` | 🐮 | `:cow:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🐂 | `:ox:` | 🐃 | `:water_buffalo:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🐄 | `:cow2:` | 🐷 | `:pig:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🐖 | `:pig2:` | 🐗 | `:boar:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🐽 | `:pig_nose:` | 🐏 | `:ram:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🐑 | `:sheep:` | 🐐 | `:goat:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🐪 | `:dromedary_camel:` | 🐫 | `:camel:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🦙 | `:llama:` | 🦒 | `:giraffe:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🐘 | `:elephant:` | 🦣 | `:mammoth:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🦏 | `:rhinoceros:` | 🦛 | `:hippopotamus:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🐭 | `:mouse:` | 🐁 | `:mouse2:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🐀 | `:rat:` | 🐹 | `:hamster:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🐰 | `:rabbit:` | 🐇 | `:rabbit2:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🐿️ | `:chipmunk:` | 🦫 | `:beaver:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🦔 | `:hedgehog:` | 🦇 | `:bat:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🐻 | `:bear:` | 🐻‍❄️ | `:polar_bear:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🐨 | `:koala:` | 🐼 | `:panda_face:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🦥 | `:sloth:` | 🦦 | `:otter:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🦨 | `:skunk:` | 🦘 | `:kangaroo:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🦡 | `:badger:` | 🐾 | `:feet:` `:paw_prints:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Animal Bird

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🦃 | `:turkey:` | 🐔 | `:chicken:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🐓 | `:rooster:` | 🐣 | `:hatching_chick:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🐤 | `:baby_chick:` | 🐥 | `:hatched_chick:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🐦 | `:bird:` | 🐧 | `:penguin:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🕊️ | `:dove:` | 🦅 | `:eagle:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🦆 | `:duck:` | 🦢 | `:swan:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🦉 | `:owl:` | 🦤 | `:dodo:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🪶 | `:feather:` | 🦩 | `:flamingo:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🦚 | `:peacock:` | 🦜 | `:parrot:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🪽 | `:wing:` | 🐦‍⬛ | `:black_bird:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🪿 | `:goose:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Animal Amphibian

|  | ico | shortcode |  |
| --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🐸 | `:frog:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Animal Reptile

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🐊 | `:crocodile:` | 🐢 | `:turtle:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🦎 | `:lizard:` | 🐍 | `:snake:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🐲 | `:dragon_face:` | 🐉 | `:dragon:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🦕 | `:sauropod:` | 🦖 | `:t-rex:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Animal Marine

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🐳 | `:whale:` | 🐋 | `:whale2:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🐬 | `:dolphin:` `:flipper:` | 🦭 | `:seal:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🐟 | `:fish:` | 🐠 | `:tropical_fish:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🐡 | `:blowfish:` | 🦈 | `:shark:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🐙 | `:octopus:` | 🐚 | `:shell:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🪸 | `:coral:` | 🪼 | `:jellyfish:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🦀 | `:crab:` | 🦞 | `:lobster:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🦐 | `:shrimp:` | 🦑 | `:squid:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🦪 | `:oyster:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Animal Bug

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🐌 | `:snail:` | 🦋 | `:butterfly:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🐛 | `:bug:` | 🐜 | `:ant:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🐝 | `:bee:` `:honeybee:` | 🪲 | `:beetle:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🐞 | `:lady_beetle:` | 🦗 | `:cricket:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🪳 | `:cockroach:` | 🕷️ | `:spider:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🕸️ | `:spider_web:` | 🦂 | `:scorpion:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🦟 | `:mosquito:` | 🪰 | `:fly:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🪱 | `:worm:` | 🦠 | `:microbe:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Plant Flower

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 💐 | `:bouquet:` | 🌸 | `:cherry_blossom:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 💮 | `:white_flower:` | 🪷 | `:lotus:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🏵️ | `:rosette:` | 🌹 | `:rose:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🥀 | `:wilted_flower:` | 🌺 | `:hibiscus:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🌻 | `:sunflower:` | 🌼 | `:blossom:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🌷 | `:tulip:` | 🪻 | `:hyacinth:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Plant Other

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🌱 | `:seedling:` | 🪴 | `:potted_plant:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🌲 | `:evergreen_tree:` | 🌳 | `:deciduous_tree:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🌴 | `:palm_tree:` | 🌵 | `:cactus:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🌾 | `:ear_of_rice:` | 🌿 | `:herb:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | ☘️ | `:shamrock:` | 🍀 | `:four_leaf_clover:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🍁 | `:maple_leaf:` | 🍂 | `:fallen_leaf:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🍃 | `:leaves:` | 🪹 | `:empty_nest:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#animals--nature) | 🪺 | `:nest_with_eggs:` | 🍄 | `:mushroom:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

## 食物与饮品

- [Food Fruit](/docs/hugo/quick-reference/02-emojis/#food-fruit)
- [Food Vegetable](/docs/hugo/quick-reference/02-emojis/#food-vegetable)
- [Food Prepared](/docs/hugo/quick-reference/02-emojis/#food-prepared)
- [Food Asian](/docs/hugo/quick-reference/02-emojis/#food-asian)
- [Food Sweet](/docs/hugo/quick-reference/02-emojis/#food-sweet)
- [Drink](/docs/hugo/quick-reference/02-emojis/#drink)
- [Dishware](/docs/hugo/quick-reference/02-emojis/#dishware)

### Food Fruit

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🍇 | `:grapes:` | 🍈 | `:melon:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🍉 | `:watermelon:` | 🍊 | `:mandarin:` `:orange:` `:tangerine:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🍋 | `:lemon:` | 🍌 | `:banana:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🍍 | `:pineapple:` | 🥭 | `:mango:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🍎 | `:apple:` | 🍏 | `:green_apple:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🍐 | `:pear:` | 🍑 | `:peach:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🍒 | `:cherries:` | 🍓 | `:strawberry:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🫐 | `:blueberries:` | 🥝 | `:kiwi_fruit:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🍅 | `:tomato:` | 🫒 | `:olive:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🥥 | `:coconut:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Food Vegetable

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🥑 | `:avocado:` | 🍆 | `:eggplant:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🥔 | `:potato:` | 🥕 | `:carrot:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🌽 | `:corn:` | 🌶️ | `:hot_pepper:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🫑 | `:bell_pepper:` | 🥒 | `:cucumber:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🥬 | `:leafy_green:` | 🥦 | `:broccoli:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🧄 | `:garlic:` | 🧅 | `:onion:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🥜 | `:peanuts:` | 🫘 | `:beans:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🌰 | `:chestnut:` | 🫚 | `:ginger_root:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🫛 | `:pea_pod:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Food Prepared

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🍞 | `:bread:` | 🥐 | `:croissant:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🥖 | `:baguette_bread:` | 🫓 | `:flatbread:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🥨 | `:pretzel:` | 🥯 | `:bagel:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🥞 | `:pancakes:` | 🧇 | `:waffle:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🧀 | `:cheese:` | 🍖 | `:meat_on_bone:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🍗 | `:poultry_leg:` | 🥩 | `:cut_of_meat:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🥓 | `:bacon:` | 🍔 | `:hamburger:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🍟 | `:fries:` | 🍕 | `:pizza:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🌭 | `:hotdog:` | 🥪 | `:sandwich:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🌮 | `:taco:` | 🌯 | `:burrito:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🫔 | `:tamale:` | 🥙 | `:stuffed_flatbread:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🧆 | `:falafel:` | 🥚 | `:egg:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🍳 | `:fried_egg:` | 🥘 | `:shallow_pan_of_food:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🍲 | `:stew:` | 🫕 | `:fondue:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🥣 | `:bowl_with_spoon:` | 🥗 | `:green_salad:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🍿 | `:popcorn:` | 🧈 | `:butter:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🧂 | `:salt:` | 🥫 | `:canned_food:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Food Asian

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🍱 | `:bento:` | 🍘 | `:rice_cracker:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🍙 | `:rice_ball:` | 🍚 | `:rice:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🍛 | `:curry:` | 🍜 | `:ramen:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🍝 | `:spaghetti:` | 🍠 | `:sweet_potato:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🍢 | `:oden:` | 🍣 | `:sushi:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🍤 | `:fried_shrimp:` | 🍥 | `:fish_cake:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🥮 | `:moon_cake:` | 🍡 | `:dango:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🥟 | `:dumpling:` | 🥠 | `:fortune_cookie:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🥡 | `:takeout_box:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Food Sweet

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🍦 | `:icecream:` | 🍧 | `:shaved_ice:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🍨 | `:ice_cream:` | 🍩 | `:doughnut:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🍪 | `:cookie:` | 🎂 | `:birthday:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🍰 | `:cake:` | 🧁 | `:cupcake:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🥧 | `:pie:` | 🍫 | `:chocolate_bar:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🍬 | `:candy:` | 🍭 | `:lollipop:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🍮 | `:custard:` | 🍯 | `:honey_pot:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Drink

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🍼 | `:baby_bottle:` | 🥛 | `:milk_glass:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | ☕ | `:coffee:` | 🫖 | `:teapot:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🍵 | `:tea:` | 🍶 | `:sake:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🍾 | `:champagne:` | 🍷 | `:wine_glass:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🍸 | `:cocktail:` | 🍹 | `:tropical_drink:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🍺 | `:beer:` | 🍻 | `:beers:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🥂 | `:clinking_glasses:` | 🥃 | `:tumbler_glass:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🫗 | `:pouring_liquid:` | 🥤 | `:cup_with_straw:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🧋 | `:bubble_tea:` | 🧃 | `:beverage_box:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🧉 | `:mate:` | 🧊 | `:ice_cube:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Dishware

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🥢 | `:chopsticks:` | 🍽️ | `:plate_with_cutlery:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🍴 | `:fork_and_knife:` | 🥄 | `:spoon:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🔪 | `:hocho:` `:knife:` | 🫙 | `:jar:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#food--drink) | 🏺 | `:amphora:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

## 旅行与地点

- [Place Map](/docs/hugo/quick-reference/02-emojis/#place-map)
- [Place Geographic](/docs/hugo/quick-reference/02-emojis/#place-geographic)
- [Place Building](/docs/hugo/quick-reference/02-emojis/#place-building)
- [Place Religious](/docs/hugo/quick-reference/02-emojis/#place-religious)
- [Place Other](/docs/hugo/quick-reference/02-emojis/#place-other)
- [Transport Ground](/docs/hugo/quick-reference/02-emojis/#transport-ground)
- [Transport Water](/docs/hugo/quick-reference/02-emojis/#transport-water)
- [Transport Air](/docs/hugo/quick-reference/02-emojis/#transport-air)
- [Hotel](/docs/hugo/quick-reference/02-emojis/#hotel)
- [Time](/docs/hugo/quick-reference/02-emojis/#time)
- [Sky & Weather](/docs/hugo/quick-reference/02-emojis/#sky--weather)

### Place Map

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🌍 | `:earth_africa:` | 🌎 | `:earth_americas:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🌏 | `:earth_asia:` | 🌐 | `:globe_with_meridians:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🗺️ | `:world_map:` | 🗾 | `:japan:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🧭 | `:compass:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Place Geographic

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🏔️ | `:mountain_snow:` | ⛰️ | `:mountain:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🌋 | `:volcano:` | 🗻 | `:mount_fuji:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🏕️ | `:camping:` | 🏖️ | `:beach_umbrella:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🏜️ | `:desert:` | 🏝️ | `:desert_island:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🏞️ | `:national_park:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Place Building

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🏟️ | `:stadium:` | 🏛️ | `:classical_building:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🏗️ | `:building_construction:` | 🧱 | `:bricks:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🪨 | `:rock:` | 🪵 | `:wood:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🛖 | `:hut:` | 🏘️ | `:houses:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🏚️ | `:derelict_house:` | 🏠 | `:house:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🏡 | `:house_with_garden:` | 🏢 | `:office:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🏣 | `:post_office:` | 🏤 | `:european_post_office:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🏥 | `:hospital:` | 🏦 | `:bank:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🏨 | `:hotel:` | 🏩 | `:love_hotel:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🏪 | `:convenience_store:` | 🏫 | `:school:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🏬 | `:department_store:` | 🏭 | `:factory:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🏯 | `:japanese_castle:` | 🏰 | `:european_castle:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 💒 | `:wedding:` | 🗼 | `:tokyo_tower:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🗽 | `:statue_of_liberty:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Place Religious

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | ⛪ | `:church:` | 🕌 | `:mosque:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🛕 | `:hindu_temple:` | 🕍 | `:synagogue:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | ⛩️ | `:shinto_shrine:` | 🕋 | `:kaaba:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Place Other

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | ⛲ | `:fountain:` | ⛺ | `:tent:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🌁 | `:foggy:` | 🌃 | `:night_with_stars:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🏙️ | `:cityscape:` | 🌄 | `:sunrise_over_mountains:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🌅 | `:sunrise:` | 🌆 | `:city_sunset:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🌇 | `:city_sunrise:` | 🌉 | `:bridge_at_night:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | ♨️ | `:hotsprings:` | 🎠 | `:carousel_horse:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🛝 | `:playground_slide:` | 🎡 | `:ferris_wheel:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🎢 | `:roller_coaster:` | 💈 | `:barber:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🎪 | `:circus_tent:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Transport Ground

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🚂 | `:steam_locomotive:` | 🚃 | `:railway_car:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🚄 | `:bullettrain_side:` | 🚅 | `:bullettrain_front:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🚆 | `:train2:` | 🚇 | `:metro:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🚈 | `:light_rail:` | 🚉 | `:station:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🚊 | `:tram:` | 🚝 | `:monorail:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🚞 | `:mountain_railway:` | 🚋 | `:train:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🚌 | `:bus:` | 🚍 | `:oncoming_bus:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🚎 | `:trolleybus:` | 🚐 | `:minibus:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🚑 | `:ambulance:` | 🚒 | `:fire_engine:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🚓 | `:police_car:` | 🚔 | `:oncoming_police_car:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🚕 | `:taxi:` | 🚖 | `:oncoming_taxi:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🚗 | `:car:` `:red_car:` | 🚘 | `:oncoming_automobile:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🚙 | `:blue_car:` | 🛻 | `:pickup_truck:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🚚 | `:truck:` | 🚛 | `:articulated_lorry:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🚜 | `:tractor:` | 🏎️ | `:racing_car:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🏍️ | `:motorcycle:` | 🛵 | `:motor_scooter:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🦽 | `:manual_wheelchair:` | 🦼 | `:motorized_wheelchair:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🛺 | `:auto_rickshaw:` | 🚲 | `:bike:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🛴 | `:kick_scooter:` | 🛹 | `:skateboard:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🛼 | `:roller_skate:` | 🚏 | `:busstop:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🛣️ | `:motorway:` | 🛤️ | `:railway_track:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🛢️ | `:oil_drum:` | ⛽ | `:fuelpump:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🛞 | `:wheel:` | 🚨 | `:rotating_light:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🚥 | `:traffic_light:` | 🚦 | `:vertical_traffic_light:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🛑 | `:stop_sign:` | 🚧 | `:construction:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Transport Water

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | ⚓ | `:anchor:` | 🛟 | `:ring_buoy:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | ⛵ | `:boat:` `:sailboat:` | 🛶 | `:canoe:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🚤 | `:speedboat:` | 🛳️ | `:passenger_ship:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | ⛴️ | `:ferry:` | 🛥️ | `:motor_boat:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🚢 | `:ship:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Transport Air

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | ✈️ | `:airplane:` | 🛩️ | `:small_airplane:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🛫 | `:flight_departure:` | 🛬 | `:flight_arrival:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🪂 | `:parachute:` | 💺 | `:seat:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🚁 | `:helicopter:` | 🚟 | `:suspension_railway:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🚠 | `:mountain_cableway:` | 🚡 | `:aerial_tramway:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🛰️ | `:artificial_satellite:` | 🚀 | `:rocket:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🛸 | `:flying_saucer:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Hotel

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🛎️ | `:bellhop_bell:` | 🧳 | `:luggage:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Time

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | ⌛ | `:hourglass:` | ⏳ | `:hourglass_flowing_sand:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | ⌚ | `:watch:` | ⏰ | `:alarm_clock:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | ⏱️ | `:stopwatch:` | ⏲️ | `:timer_clock:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🕰️ | `:mantelpiece_clock:` | 🕛 | `:clock12:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🕧 | `:clock1230:` | 🕐 | `:clock1:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🕜 | `:clock130:` | 🕑 | `:clock2:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🕝 | `:clock230:` | 🕒 | `:clock3:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🕞 | `:clock330:` | 🕓 | `:clock4:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🕟 | `:clock430:` | 🕔 | `:clock5:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🕠 | `:clock530:` | 🕕 | `:clock6:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🕡 | `:clock630:` | 🕖 | `:clock7:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🕢 | `:clock730:` | 🕗 | `:clock8:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🕣 | `:clock830:` | 🕘 | `:clock9:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🕤 | `:clock930:` | 🕙 | `:clock10:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🕥 | `:clock1030:` | 🕚 | `:clock11:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🕦 | `:clock1130:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Sky & Weather

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🌑 | `:new_moon:` | 🌒 | `:waxing_crescent_moon:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🌓 | `:first_quarter_moon:` | 🌔 | `:moon:` `:waxing_gibbous_moon:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🌕 | `:full_moon:` | 🌖 | `:waning_gibbous_moon:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🌗 | `:last_quarter_moon:` | 🌘 | `:waning_crescent_moon:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🌙 | `:crescent_moon:` | 🌚 | `:new_moon_with_face:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🌛 | `:first_quarter_moon_with_face:` | 🌜 | `:last_quarter_moon_with_face:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🌡️ | `:thermometer:` | ☀️ | `:sunny:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🌝 | `:full_moon_with_face:` | 🌞 | `:sun_with_face:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🪐 | `:ringed_planet:` | ⭐ | `:star:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🌟 | `:star2:` | 🌠 | `:stars:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🌌 | `:milky_way:` | ☁️ | `:cloud:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | ⛅ | `:partly_sunny:` | ⛈️ | `:cloud_with_lightning_and_rain:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🌤️ | `:sun_behind_small_cloud:` | 🌥️ | `:sun_behind_large_cloud:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🌦️ | `:sun_behind_rain_cloud:` | 🌧️ | `:cloud_with_rain:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🌨️ | `:cloud_with_snow:` | 🌩️ | `:cloud_with_lightning:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🌪️ | `:tornado:` | 🌫️ | `:fog:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🌬️ | `:wind_face:` | 🌀 | `:cyclone:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🌈 | `:rainbow:` | 🌂 | `:closed_umbrella:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | ☂️ | `:open_umbrella:` | ☔ | `:umbrella:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | ⛱️ | `:parasol_on_ground:` | ⚡ | `:zap:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | ❄️ | `:snowflake:` | ☃️ | `:snowman_with_snow:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | ⛄ | `:snowman:` | ☄️ | `:comet:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🔥 | `:fire:` | 💧 | `:droplet:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#travel--places) | 🌊 | `:ocean:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

## 活动

- [Event](/docs/hugo/quick-reference/02-emojis/#event)
- [Award Medal](/docs/hugo/quick-reference/02-emojis/#award-medal)
- [Sport](/docs/hugo/quick-reference/02-emojis/#sport)
- [Game](/docs/hugo/quick-reference/02-emojis/#game)
- [Arts & Crafts](/docs/hugo/quick-reference/02-emojis/#arts--crafts)

### Event

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#activities) | 🎃 | `:jack_o_lantern:` | 🎄 | `:christmas_tree:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#activities) | 🎆 | `:fireworks:` | 🎇 | `:sparkler:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#activities) | 🧨 | `:firecracker:` | ✨ | `:sparkles:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#activities) | 🎈 | `:balloon:` | 🎉 | `:tada:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#activities) | 🎊 | `:confetti_ball:` | 🎋 | `:tanabata_tree:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#activities) | 🎍 | `:bamboo:` | 🎎 | `:dolls:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#activities) | 🎏 | `:flags:` | 🎐 | `:wind_chime:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#activities) | 🎑 | `:rice_scene:` | 🧧 | `:red_envelope:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#activities) | 🎀 | `:ribbon:` | 🎁 | `:gift:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#activities) | 🎗️ | `:reminder_ribbon:` | 🎟️ | `:tickets:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#activities) | 🎫 | `:ticket:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Award Medal

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#activities) | 🎖️ | `:medal_military:` | 🏆 | `:trophy:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#activities) | 🏅 | `:medal_sports:` | 🥇 | `:1st_place_medal:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#activities) | 🥈 | `:2nd_place_medal:` | 🥉 | `:3rd_place_medal:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Sport

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#activities) | ⚽ | `:soccer:` | ⚾ | `:baseball:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#activities) | 🥎 | `:softball:` | 🏀 | `:basketball:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#activities) | 🏐 | `:volleyball:` | 🏈 | `:football:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#activities) | 🏉 | `:rugby_football:` | 🎾 | `:tennis:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#activities) | 🥏 | `:flying_disc:` | 🎳 | `:bowling:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#activities) | 🏏 | `:cricket_game:` | 🏑 | `:field_hockey:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#activities) | 🏒 | `:ice_hockey:` | 🥍 | `:lacrosse:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#activities) | 🏓 | `:ping_pong:` | 🏸 | `:badminton:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#activities) | 🥊 | `:boxing_glove:` | 🥋 | `:martial_arts_uniform:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#activities) | 🥅 | `:goal_net:` | ⛳ | `:golf:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#activities) | ⛸️ | `:ice_skate:` | 🎣 | `:fishing_pole_and_fish:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#activities) | 🤿 | `:diving_mask:` | 🎽 | `:running_shirt_with_sash:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#activities) | 🎿 | `:ski:` | 🛷 | `:sled:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#activities) | 🥌 | `:curling_stone:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Game

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#activities) | 🎯 | `:dart:` | 🪀 | `:yo_yo:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#activities) | 🪁 | `:kite:` | 🔫 | `:gun:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#activities) | 🎱 | `:8ball:` | 🔮 | `:crystal_ball:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#activities) | 🪄 | `:magic_wand:` | 🎮 | `:video_game:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#activities) | 🕹️ | `:joystick:` | 🎰 | `:slot_machine:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#activities) | 🎲 | `:game_die:` | 🧩 | `:jigsaw:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#activities) | 🧸 | `:teddy_bear:` | 🪅 | `:pinata:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#activities) | 🪩 | `:mirror_ball:` | 🪆 | `:nesting_dolls:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#activities) | ♠️ | `:spades:` | ♥️ | `:hearts:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#activities) | ♦️ | `:diamonds:` | ♣️ | `:clubs:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#activities) | ♟️ | `:chess_pawn:` | 🃏 | `:black_joker:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#activities) | 🀄 | `:mahjong:` | 🎴 | `:flower_playing_cards:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Arts & Crafts

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#activities) | 🎭 | `:performing_arts:` | 🖼️ | `:framed_picture:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#activities) | 🎨 | `:art:` | 🧵 | `:thread:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#activities) | 🪡 | `:sewing_needle:` | 🧶 | `:yarn:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#activities) | 🪢 | `:knot:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

## 物品

- [Clothing](/docs/hugo/quick-reference/02-emojis/#clothing)
- [Sound](/docs/hugo/quick-reference/02-emojis/#sound)
- [Music](/docs/hugo/quick-reference/02-emojis/#music)
- [Musical Instrument](/docs/hugo/quick-reference/02-emojis/#musical-instrument)
- [Phone](/docs/hugo/quick-reference/02-emojis/#phone)
- [Computer](/docs/hugo/quick-reference/02-emojis/#computer)
- [Light & Video](/docs/hugo/quick-reference/02-emojis/#light--video)
- [Book Paper](/docs/hugo/quick-reference/02-emojis/#book-paper)
- [Money](/docs/hugo/quick-reference/02-emojis/#money)
- [Mail](/docs/hugo/quick-reference/02-emojis/#mail)
- [Writing](/docs/hugo/quick-reference/02-emojis/#writing)
- [Office](/docs/hugo/quick-reference/02-emojis/#office)
- [Lock](/docs/hugo/quick-reference/02-emojis/#lock)
- [Tool](/docs/hugo/quick-reference/02-emojis/#tool)
- [Science](/docs/hugo/quick-reference/02-emojis/#science)
- [Medical](/docs/hugo/quick-reference/02-emojis/#medical)
- [Household](/docs/hugo/quick-reference/02-emojis/#household)
- [Other Object](/docs/hugo/quick-reference/02-emojis/#other-object)

### Clothing

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 👓 | `:eyeglasses:` | 🕶️ | `:dark_sunglasses:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🥽 | `:goggles:` | 🥼 | `:lab_coat:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🦺 | `:safety_vest:` | 👔 | `:necktie:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 👕 | `:shirt:` `:tshirt:` | 👖 | `:jeans:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🧣 | `:scarf:` | 🧤 | `:gloves:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🧥 | `:coat:` | 🧦 | `:socks:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 👗 | `:dress:` | 👘 | `:kimono:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🥻 | `:sari:` | 🩱 | `:one_piece_swimsuit:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🩲 | `:swim_brief:` | 🩳 | `:shorts:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 👙 | `:bikini:` | 👚 | `:womans_clothes:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🪭 | `:folding_hand_fan:` | 👛 | `:purse:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 👜 | `:handbag:` | 👝 | `:pouch:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🛍️ | `:shopping:` | 🎒 | `:school_satchel:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🩴 | `:thong_sandal:` | 👞 | `:mans_shoe:` `:shoe:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 👟 | `:athletic_shoe:` | 🥾 | `:hiking_boot:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🥿 | `:flat_shoe:` | 👠 | `:high_heel:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 👡 | `:sandal:` | 🩰 | `:ballet_shoes:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 👢 | `:boot:` | 🪮 | `:hair_pick:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 👑 | `:crown:` | 👒 | `:womans_hat:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🎩 | `:tophat:` | 🎓 | `:mortar_board:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🧢 | `:billed_cap:` | 🪖 | `:military_helmet:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | ⛑️ | `:rescue_worker_helmet:` | 📿 | `:prayer_beads:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 💄 | `:lipstick:` | 💍 | `:ring:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 💎 | `:gem:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Sound

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🔇 | `:mute:` | 🔈 | `:speaker:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🔉 | `:sound:` | 🔊 | `:loud_sound:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 📢 | `:loudspeaker:` | 📣 | `:mega:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 📯 | `:postal_horn:` | 🔔 | `:bell:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🔕 | `:no_bell:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Music

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🎼 | `:musical_score:` | 🎵 | `:musical_note:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🎶 | `:notes:` | 🎙️ | `:studio_microphone:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🎚️ | `:level_slider:` | 🎛️ | `:control_knobs:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🎤 | `:microphone:` | 🎧 | `:headphones:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 📻 | `:radio:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Musical Instrument

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🎷 | `:saxophone:` | 🎺 | `:trumpet:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🪗 | `:accordion:` | 🎸 | `:guitar:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🎹 | `:musical_keyboard:` | 🎻 | `:violin:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🪕 | `:banjo:` | 🥁 | `:drum:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🪘 | `:long_drum:` | 🪇 | `:maracas:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🪈 | `:flute:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Phone

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 📱 | `:iphone:` | 📲 | `:calling:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | ☎️ | `:phone:` `:telephone:` | 📞 | `:telephone_receiver:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 📟 | `:pager:` | 📠 | `:fax:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Computer

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🔋 | `:battery:` | 🪫 | `:low_battery:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🔌 | `:electric_plug:` | 💻 | `:computer:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🖥️ | `:desktop_computer:` | 🖨️ | `:printer:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | ⌨️ | `:keyboard:` | 🖱️ | `:computer_mouse:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🖲️ | `:trackball:` | 💽 | `:minidisc:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 💾 | `:floppy_disk:` | 💿 | `:cd:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 📀 | `:dvd:` | 🧮 | `:abacus:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Light & Video

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🎥 | `:movie_camera:` | 🎞️ | `:film_strip:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 📽️ | `:film_projector:` | 🎬 | `:clapper:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 📺 | `:tv:` | 📷 | `:camera:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 📸 | `:camera_flash:` | 📹 | `:video_camera:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 📼 | `:vhs:` | 🔍 | `:mag:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🔎 | `:mag_right:` | 🕯️ | `:candle:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 💡 | `:bulb:` | 🔦 | `:flashlight:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🏮 | `:izakaya_lantern:` `:lantern:` | 🪔 | `:diya_lamp:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Book Paper

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 📔 | `:notebook_with_decorative_cover:` | 📕 | `:closed_book:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 📖 | `:book:` `:open_book:` | 📗 | `:green_book:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 📘 | `:blue_book:` | 📙 | `:orange_book:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 📚 | `:books:` | 📓 | `:notebook:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 📒 | `:ledger:` | 📃 | `:page_with_curl:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 📜 | `:scroll:` | 📄 | `:page_facing_up:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 📰 | `:newspaper:` | 🗞️ | `:newspaper_roll:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 📑 | `:bookmark_tabs:` | 🔖 | `:bookmark:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🏷️ | `:label:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Money

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🪙 | `:coin:` | 💰 | `:moneybag:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 💴 | `:yen:` | 💵 | `:dollar:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 💶 | `:euro:` | 💷 | `:pound:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 💸 | `:money_with_wings:` | 💳 | `:credit_card:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🧾 | `:receipt:` | 💹 | `:chart:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Mail

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | ✉️ | `:envelope:` | 📧 | `:e-mail:` `:email:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 📨 | `:incoming_envelope:` | 📩 | `:envelope_with_arrow:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 📤 | `:outbox_tray:` | 📥 | `:inbox_tray:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 📦 | `:package:` | 📫 | `:mailbox:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 📪 | `:mailbox_closed:` | 📬 | `:mailbox_with_mail:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 📭 | `:mailbox_with_no_mail:` | 📮 | `:postbox:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🗳️ | `:ballot_box:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Writing

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | ✏️ | `:pencil2:` | ✒️ | `:black_nib:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🖋️ | `:fountain_pen:` | 🖊️ | `:pen:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🖌️ | `:paintbrush:` | 🖍️ | `:crayon:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 📝 | `:memo:` `:pencil:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Office

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 💼 | `:briefcase:` | 📁 | `:file_folder:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 📂 | `:open_file_folder:` | 🗂️ | `:card_index_dividers:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 📅 | `:date:` | 📆 | `:calendar:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🗒️ | `:spiral_notepad:` | 🗓️ | `:spiral_calendar:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 📇 | `:card_index:` | 📈 | `:chart_with_upwards_trend:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 📉 | `:chart_with_downwards_trend:` | 📊 | `:bar_chart:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 📋 | `:clipboard:` | 📌 | `:pushpin:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 📍 | `:round_pushpin:` | 📎 | `:paperclip:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🖇️ | `:paperclips:` | 📏 | `:straight_ruler:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 📐 | `:triangular_ruler:` | ✂️ | `:scissors:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🗃️ | `:card_file_box:` | 🗄️ | `:file_cabinet:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🗑️ | `:wastebasket:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Lock

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🔒 | `:lock:` | 🔓 | `:unlock:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🔏 | `:lock_with_ink_pen:` | 🔐 | `:closed_lock_with_key:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🔑 | `:key:` | 🗝️ | `:old_key:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Tool

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🔨 | `:hammer:` | 🪓 | `:axe:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | ⛏️ | `:pick:` | ⚒️ | `:hammer_and_pick:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🛠️ | `:hammer_and_wrench:` | 🗡️ | `:dagger:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | ⚔️ | `:crossed_swords:` | 💣 | `:bomb:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🪃 | `:boomerang:` | 🏹 | `:bow_and_arrow:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🛡️ | `:shield:` | 🪚 | `:carpentry_saw:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🔧 | `:wrench:` | 🪛 | `:screwdriver:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🔩 | `:nut_and_bolt:` | ⚙️ | `:gear:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🗜️ | `:clamp:` | ⚖️ | `:balance_scale:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🦯 | `:probing_cane:` | 🔗 | `:link:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | ⛓️ | `:chains:` | 🪝 | `:hook:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🧰 | `:toolbox:` | 🧲 | `:magnet:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🪜 | `:ladder:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Science

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | ⚗️ | `:alembic:` | 🧪 | `:test_tube:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🧫 | `:petri_dish:` | 🧬 | `:dna:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🔬 | `:microscope:` | 🔭 | `:telescope:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 📡 | `:satellite:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Medical

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 💉 | `:syringe:` | 🩸 | `:drop_of_blood:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 💊 | `:pill:` | 🩹 | `:adhesive_bandage:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🩼 | `:crutch:` | 🩺 | `:stethoscope:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🩻 | `:x_ray:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Household

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🚪 | `:door:` | 🛗 | `:elevator:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🪞 | `:mirror:` | 🪟 | `:window:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🛏️ | `:bed:` | 🛋️ | `:couch_and_lamp:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🪑 | `:chair:` | 🚽 | `:toilet:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🪠 | `:plunger:` | 🚿 | `:shower:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🛁 | `:bathtub:` | 🪤 | `:mouse_trap:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🪒 | `:razor:` | 🧴 | `:lotion_bottle:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🧷 | `:safety_pin:` | 🧹 | `:broom:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🧺 | `:basket:` | 🧻 | `:roll_of_paper:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🪣 | `:bucket:` | 🧼 | `:soap:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🫧 | `:bubbles:` | 🪥 | `:toothbrush:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🧽 | `:sponge:` | 🧯 | `:fire_extinguisher:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🛒 | `:shopping_cart:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Other Object

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🚬 | `:smoking:` | ⚰️ | `:coffin:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🪦 | `:headstone:` | ⚱️ | `:funeral_urn:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🧿 | `:nazar_amulet:` | 🪬 | `:hamsa:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🗿 | `:moyai:` | 🪧 | `:placard:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#objects) | 🪪 | `:identification_card:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

## 符号

- [Transport Sign](/docs/hugo/quick-reference/02-emojis/#transport-sign)
- [Warning](/docs/hugo/quick-reference/02-emojis/#warning)
- [Arrow](/docs/hugo/quick-reference/02-emojis/#arrow)
- [Religion](/docs/hugo/quick-reference/02-emojis/#religion)
- [Zodiac](/docs/hugo/quick-reference/02-emojis/#zodiac)
- [Av Symbol](/docs/hugo/quick-reference/02-emojis/#av-symbol)
- [Gender](/docs/hugo/quick-reference/02-emojis/#gender)
- [Math](/docs/hugo/quick-reference/02-emojis/#math)
- [Punctuation](/docs/hugo/quick-reference/02-emojis/#punctuation)
- [Currency](/docs/hugo/quick-reference/02-emojis/#currency)
- [Other Symbol](/docs/hugo/quick-reference/02-emojis/#other-symbol)
- [Keycap](/docs/hugo/quick-reference/02-emojis/#keycap)
- [Alphanum](/docs/hugo/quick-reference/02-emojis/#alphanum)
- [Geometric](/docs/hugo/quick-reference/02-emojis/#geometric)

### Transport Sign

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🏧 | `:atm:` | 🚮 | `:put_litter_in_its_place:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🚰 | `:potable_water:` | ♿ | `:wheelchair:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🚹 | `:mens:` | 🚺 | `:womens:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🚻 | `:restroom:` | 🚼 | `:baby_symbol:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🚾 | `:wc:` | 🛂 | `:passport_control:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🛃 | `:customs:` | 🛄 | `:baggage_claim:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🛅 | `:left_luggage:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Warning

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | ⚠️ | `:warning:` | 🚸 | `:children_crossing:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | ⛔ | `:no_entry:` | 🚫 | `:no_entry_sign:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🚳 | `:no_bicycles:` | 🚭 | `:no_smoking:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🚯 | `:do_not_litter:` | 🚱 | `:non-potable_water:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🚷 | `:no_pedestrians:` | 📵 | `:no_mobile_phones:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🔞 | `:underage:` | ☢️ | `:radioactive:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | ☣️ | `:biohazard:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Arrow

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | ⬆️ | `:arrow_up:` | ↗️ | `:arrow_upper_right:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | ➡️ | `:arrow_right:` | ↘️ | `:arrow_lower_right:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | ⬇️ | `:arrow_down:` | ↙️ | `:arrow_lower_left:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | ⬅️ | `:arrow_left:` | ↖️ | `:arrow_upper_left:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | ↕️ | `:arrow_up_down:` | ↔️ | `:left_right_arrow:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | ↩️ | `:leftwards_arrow_with_hook:` | ↪️ | `:arrow_right_hook:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | ⤴️ | `:arrow_heading_up:` | ⤵️ | `:arrow_heading_down:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🔃 | `:arrows_clockwise:` | 🔄 | `:arrows_counterclockwise:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🔙 | `:back:` | 🔚 | `:end:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🔛 | `:on:` | 🔜 | `:soon:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🔝 | `:top:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Religion

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🛐 | `:place_of_worship:` | ⚛️ | `:atom_symbol:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🕉️ | `:om:` | ✡️ | `:star_of_david:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | ☸️ | `:wheel_of_dharma:` | ☯️ | `:yin_yang:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | ✝️ | `:latin_cross:` | ☦️ | `:orthodox_cross:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | ☪️ | `:star_and_crescent:` | ☮️ | `:peace_symbol:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🕎 | `:menorah:` | 🔯 | `:six_pointed_star:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🪯 | `:khanda:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Zodiac

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | ♈ | `:aries:` | ♉ | `:taurus:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | ♊ | `:gemini:` | ♋ | `:cancer:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | ♌ | `:leo:` | ♍ | `:virgo:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | ♎ | `:libra:` | ♏ | `:scorpius:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | ♐ | `:sagittarius:` | ♑ | `:capricorn:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | ♒ | `:aquarius:` | ♓ | `:pisces:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | ⛎ | `:ophiuchus:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Av Symbol

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🔀 | `:twisted_rightwards_arrows:` | 🔁 | `:repeat:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🔂 | `:repeat_one:` | ▶️ | `:arrow_forward:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | ⏩ | `:fast_forward:` | ⏭️ | `:next_track_button:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | ⏯️ | `:play_or_pause_button:` | ◀️ | `:arrow_backward:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | ⏪ | `:rewind:` | ⏮️ | `:previous_track_button:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🔼 | `:arrow_up_small:` | ⏫ | `:arrow_double_up:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🔽 | `:arrow_down_small:` | ⏬ | `:arrow_double_down:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | ⏸️ | `:pause_button:` | ⏹️ | `:stop_button:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | ⏺️ | `:record_button:` | ⏏️ | `:eject_button:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🎦 | `:cinema:` | 🔅 | `:low_brightness:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🔆 | `:high_brightness:` | 📶 | `:signal_strength:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🛜 | `:wireless:` | 📳 | `:vibration_mode:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 📴 | `:mobile_phone_off:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Gender

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | ♀️ | `:female_sign:` | ♂️ | `:male_sign:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | ⚧️ | `:transgender_symbol:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Math

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | ✖️ | `:heavy_multiplication_x:` | ➕ | `:heavy_plus_sign:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | ➖ | `:heavy_minus_sign:` | ➗ | `:heavy_division_sign:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🟰 | `:heavy_equals_sign:` | ♾️ | `:infinity:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Punctuation

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | ‼️ | `:bangbang:` | ⁉️ | `:interrobang:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | ❓ | `:question:` | ❔ | `:grey_question:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | ❕ | `:grey_exclamation:` | ❗ | `:exclamation:` `:heavy_exclamation_mark:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 〰️ | `:wavy_dash:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Currency

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 💱 | `:currency_exchange:` | 💲 | `:heavy_dollar_sign:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Other Symbol

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | ⚕️ | `:medical_symbol:` | ♻️ | `:recycle:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | ⚜️ | `:fleur_de_lis:` | 🔱 | `:trident:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 📛 | `:name_badge:` | 🔰 | `:beginner:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | ⭕ | `:o:` | ✅ | `:white_check_mark:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | ☑️ | `:ballot_box_with_check:` | ✔️ | `:heavy_check_mark:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | ❌ | `:x:` | ❎ | `:negative_squared_cross_mark:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | ➰ | `:curly_loop:` | ➿ | `:loop:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 〽️ | `:part_alternation_mark:` | ✳️ | `:eight_spoked_asterisk:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | ✴️ | `:eight_pointed_black_star:` | ❇️ | `:sparkle:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | ©️ | `:copyright:` | ®️ | `:registered:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | ™️ | `:tm:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Keycap

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | #️⃣ | `:hash:` | \*️⃣ | `:asterisk:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 0️⃣ | `:zero:` | 1️⃣ | `:one:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 2️⃣ | `:two:` | 3️⃣ | `:three:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 4️⃣ | `:four:` | 5️⃣ | `:five:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 6️⃣ | `:six:` | 7️⃣ | `:seven:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 8️⃣ | `:eight:` | 9️⃣ | `:nine:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🔟 | `:keycap_ten:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Alphanum

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🔠 | `:capital_abcd:` | 🔡 | `:abcd:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🔢 | `:1234:` | 🔣 | `:symbols:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🔤 | `:abc:` | 🅰️ | `:a:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🆎 | `:ab:` | 🅱️ | `:b:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🆑 | `:cl:` | 🆒 | `:cool:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🆓 | `:free:` | ℹ️ | `:information_source:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🆔 | `:id:` | Ⓜ️ | `:m:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🆕 | `:new:` | 🆖 | `:ng:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🅾️ | `:o2:` | 🆗 | `:ok:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🅿️ | `:parking:` | 🆘 | `:sos:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🆙 | `:up:` | 🆚 | `:vs:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🈁 | `:koko:` | 🈂️ | `:sa:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🈷️ | `:u6708:` | 🈶 | `:u6709:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🈯 | `:u6307:` | 🉐 | `:ideograph_advantage:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🈹 | `:u5272:` | 🈚 | `:u7121:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🈲 | `:u7981:` | 🉑 | `:accept:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🈸 | `:u7533:` | 🈴 | `:u5408:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🈳 | `:u7a7a:` | ㊗️ | `:congratulations:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | ㊙️ | `:secret:` | 🈺 | `:u55b6:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🈵 | `:u6e80:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Geometric

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🔴 | `:red_circle:` | 🟠 | `:orange_circle:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🟡 | `:yellow_circle:` | 🟢 | `:green_circle:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🔵 | `:large_blue_circle:` | 🟣 | `:purple_circle:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🟤 | `:brown_circle:` | ⚫ | `:black_circle:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | ⚪ | `:white_circle:` | 🟥 | `:red_square:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🟧 | `:orange_square:` | 🟨 | `:yellow_square:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🟩 | `:green_square:` | 🟦 | `:blue_square:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🟪 | `:purple_square:` | 🟫 | `:brown_square:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | ⬛ | `:black_large_square:` | ⬜ | `:white_large_square:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | ◼️ | `:black_medium_square:` | ◻️ | `:white_medium_square:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | ◾ | `:black_medium_small_square:` | ◽ | `:white_medium_small_square:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | ▪️ | `:black_small_square:` | ▫️ | `:white_small_square:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🔶 | `:large_orange_diamond:` | 🔷 | `:large_blue_diamond:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🔸 | `:small_orange_diamond:` | 🔹 | `:small_blue_diamond:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🔺 | `:small_red_triangle:` | 🔻 | `:small_red_triangle_down:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 💠 | `:diamond_shape_with_a_dot_inside:` | 🔘 | `:radio_button:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#symbols) | 🔳 | `:white_square_button:` | 🔲 | `:black_square_button:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

## 旗帜

- [Flag](/docs/hugo/quick-reference/02-emojis/#flag)
- [Country Flag](/docs/hugo/quick-reference/02-emojis/#country-flag)
- [Subdivision Flag](/docs/hugo/quick-reference/02-emojis/#subdivision-flag)

### Flag

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🏁 | `:checkered_flag:` | 🚩 | `:triangular_flag_on_post:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🎌 | `:crossed_flags:` | 🏴 | `:black_flag:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🏳️ | `:white_flag:` | 🏳️‍🌈 | `:rainbow_flag:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🏳️‍⚧️ | `:transgender_flag:` | 🏴‍☠️ | `:pirate_flag:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Country Flag

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇦🇨 | `:ascension_island:` | 🇦🇩 | `:andorra:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇦🇪 | `:united_arab_emirates:` | 🇦🇫 | `:afghanistan:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇦🇬 | `:antigua_barbuda:` | 🇦🇮 | `:anguilla:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇦🇱 | `:albania:` | 🇦🇲 | `:armenia:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇦🇴 | `:angola:` | 🇦🇶 | `:antarctica:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇦🇷 | `:argentina:` | 🇦🇸 | `:american_samoa:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇦🇹 | `:austria:` | 🇦🇺 | `:australia:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇦🇼 | `:aruba:` | 🇦🇽 | `:aland_islands:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇦🇿 | `:azerbaijan:` | 🇧🇦 | `:bosnia_herzegovina:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇧🇧 | `:barbados:` | 🇧🇩 | `:bangladesh:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇧🇪 | `:belgium:` | 🇧🇫 | `:burkina_faso:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇧🇬 | `:bulgaria:` | 🇧🇭 | `:bahrain:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇧🇮 | `:burundi:` | 🇧🇯 | `:benin:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇧🇱 | `:st_barthelemy:` | 🇧🇲 | `:bermuda:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇧🇳 | `:brunei:` | 🇧🇴 | `:bolivia:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇧🇶 | `:caribbean_netherlands:` | 🇧🇷 | `:brazil:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇧🇸 | `:bahamas:` | 🇧🇹 | `:bhutan:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇧🇻 | `:bouvet_island:` | 🇧🇼 | `:botswana:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇧🇾 | `:belarus:` | 🇧🇿 | `:belize:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇨🇦 | `:canada:` | 🇨🇨 | `:cocos_islands:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇨🇩 | `:congo_kinshasa:` | 🇨🇫 | `:central_african_republic:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇨🇬 | `:congo_brazzaville:` | 🇨🇭 | `:switzerland:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇨🇮 | `:cote_divoire:` | 🇨🇰 | `:cook_islands:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇨🇱 | `:chile:` | 🇨🇲 | `:cameroon:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇨🇳 | `:cn:` | 🇨🇴 | `:colombia:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇨🇵 | `:clipperton_island:` | 🇨🇷 | `:costa_rica:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇨🇺 | `:cuba:` | 🇨🇻 | `:cape_verde:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇨🇼 | `:curacao:` | 🇨🇽 | `:christmas_island:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇨🇾 | `:cyprus:` | 🇨🇿 | `:czech_republic:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇩🇪 | `:de:` | 🇩🇬 | `:diego_garcia:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇩🇯 | `:djibouti:` | 🇩🇰 | `:denmark:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇩🇲 | `:dominica:` | 🇩🇴 | `:dominican_republic:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇩🇿 | `:algeria:` | 🇪🇦 | `:ceuta_melilla:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇪🇨 | `:ecuador:` | 🇪🇪 | `:estonia:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇪🇬 | `:egypt:` | 🇪🇭 | `:western_sahara:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇪🇷 | `:eritrea:` | 🇪🇸 | `:es:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇪🇹 | `:ethiopia:` | 🇪🇺 | `:eu:` `:european_union:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇫🇮 | `:finland:` | 🇫🇯 | `:fiji:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇫🇰 | `:falkland_islands:` | 🇫🇲 | `:micronesia:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇫🇴 | `:faroe_islands:` | 🇫🇷 | `:fr:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇬🇦 | `:gabon:` | 🇬🇧 | `:gb:` `:uk:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇬🇩 | `:grenada:` | 🇬🇪 | `:georgia:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇬🇫 | `:french_guiana:` | 🇬🇬 | `:guernsey:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇬🇭 | `:ghana:` | 🇬🇮 | `:gibraltar:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇬🇱 | `:greenland:` | 🇬🇲 | `:gambia:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇬🇳 | `:guinea:` | 🇬🇵 | `:guadeloupe:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇬🇶 | `:equatorial_guinea:` | 🇬🇷 | `:greece:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇬🇸 | `:south_georgia_south_sandwich_islands:` | 🇬🇹 | `:guatemala:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇬🇺 | `:guam:` | 🇬🇼 | `:guinea_bissau:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇬🇾 | `:guyana:` | 🇭🇰 | `:hong_kong:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇭🇲 | `:heard_mcdonald_islands:` | 🇭🇳 | `:honduras:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇭🇷 | `:croatia:` | 🇭🇹 | `:haiti:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇭🇺 | `:hungary:` | 🇮🇨 | `:canary_islands:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇮🇩 | `:indonesia:` | 🇮🇪 | `:ireland:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇮🇱 | `:israel:` | 🇮🇲 | `:isle_of_man:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇮🇳 | `:india:` | 🇮🇴 | `:british_indian_ocean_territory:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇮🇶 | `:iraq:` | 🇮🇷 | `:iran:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇮🇸 | `:iceland:` | 🇮🇹 | `:it:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇯🇪 | `:jersey:` | 🇯🇲 | `:jamaica:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇯🇴 | `:jordan:` | 🇯🇵 | `:jp:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇰🇪 | `:kenya:` | 🇰🇬 | `:kyrgyzstan:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇰🇭 | `:cambodia:` | 🇰🇮 | `:kiribati:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇰🇲 | `:comoros:` | 🇰🇳 | `:st_kitts_nevis:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇰🇵 | `:north_korea:` | 🇰🇷 | `:kr:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇰🇼 | `:kuwait:` | 🇰🇾 | `:cayman_islands:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇰🇿 | `:kazakhstan:` | 🇱🇦 | `:laos:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇱🇧 | `:lebanon:` | 🇱🇨 | `:st_lucia:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇱🇮 | `:liechtenstein:` | 🇱🇰 | `:sri_lanka:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇱🇷 | `:liberia:` | 🇱🇸 | `:lesotho:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇱🇹 | `:lithuania:` | 🇱🇺 | `:luxembourg:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇱🇻 | `:latvia:` | 🇱🇾 | `:libya:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇲🇦 | `:morocco:` | 🇲🇨 | `:monaco:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇲🇩 | `:moldova:` | 🇲🇪 | `:montenegro:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇲🇫 | `:st_martin:` | 🇲🇬 | `:madagascar:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇲🇭 | `:marshall_islands:` | 🇲🇰 | `:macedonia:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇲🇱 | `:mali:` | 🇲🇲 | `:myanmar:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇲🇳 | `:mongolia:` | 🇲🇴 | `:macau:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇲🇵 | `:northern_mariana_islands:` | 🇲🇶 | `:martinique:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇲🇷 | `:mauritania:` | 🇲🇸 | `:montserrat:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇲🇹 | `:malta:` | 🇲🇺 | `:mauritius:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇲🇻 | `:maldives:` | 🇲🇼 | `:malawi:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇲🇽 | `:mexico:` | 🇲🇾 | `:malaysia:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇲🇿 | `:mozambique:` | 🇳🇦 | `:namibia:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇳🇨 | `:new_caledonia:` | 🇳🇪 | `:niger:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇳🇫 | `:norfolk_island:` | 🇳🇬 | `:nigeria:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇳🇮 | `:nicaragua:` | 🇳🇱 | `:netherlands:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇳🇴 | `:norway:` | 🇳🇵 | `:nepal:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇳🇷 | `:nauru:` | 🇳🇺 | `:niue:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇳🇿 | `:new_zealand:` | 🇴🇲 | `:oman:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇵🇦 | `:panama:` | 🇵🇪 | `:peru:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇵🇫 | `:french_polynesia:` | 🇵🇬 | `:papua_new_guinea:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇵🇭 | `:philippines:` | 🇵🇰 | `:pakistan:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇵🇱 | `:poland:` | 🇵🇲 | `:st_pierre_miquelon:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇵🇳 | `:pitcairn_islands:` | 🇵🇷 | `:puerto_rico:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇵🇸 | `:palestinian_territories:` | 🇵🇹 | `:portugal:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇵🇼 | `:palau:` | 🇵🇾 | `:paraguay:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇶🇦 | `:qatar:` | 🇷🇪 | `:reunion:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇷🇴 | `:romania:` | 🇷🇸 | `:serbia:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇷🇺 | `:ru:` | 🇷🇼 | `:rwanda:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇸🇦 | `:saudi_arabia:` | 🇸🇧 | `:solomon_islands:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇸🇨 | `:seychelles:` | 🇸🇩 | `:sudan:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇸🇪 | `:sweden:` | 🇸🇬 | `:singapore:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇸🇭 | `:st_helena:` | 🇸🇮 | `:slovenia:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇸🇯 | `:svalbard_jan_mayen:` | 🇸🇰 | `:slovakia:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇸🇱 | `:sierra_leone:` | 🇸🇲 | `:san_marino:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇸🇳 | `:senegal:` | 🇸🇴 | `:somalia:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇸🇷 | `:suriname:` | 🇸🇸 | `:south_sudan:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇸🇹 | `:sao_tome_principe:` | 🇸🇻 | `:el_salvador:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇸🇽 | `:sint_maarten:` | 🇸🇾 | `:syria:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇸🇿 | `:swaziland:` | 🇹🇦 | `:tristan_da_cunha:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇹🇨 | `:turks_caicos_islands:` | 🇹🇩 | `:chad:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇹🇫 | `:french_southern_territories:` | 🇹🇬 | `:togo:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇹🇭 | `:thailand:` | 🇹🇯 | `:tajikistan:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇹🇰 | `:tokelau:` | 🇹🇱 | `:timor_leste:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇹🇲 | `:turkmenistan:` | 🇹🇳 | `:tunisia:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇹🇴 | `:tonga:` | 🇹🇷 | `:tr:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇹🇹 | `:trinidad_tobago:` | 🇹🇻 | `:tuvalu:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇹🇼 | `:taiwan:` | 🇹🇿 | `:tanzania:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇺🇦 | `:ukraine:` | 🇺🇬 | `:uganda:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇺🇲 | `:us_outlying_islands:` | 🇺🇳 | `:united_nations:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇺🇸 | `:us:` | 🇺🇾 | `:uruguay:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇺🇿 | `:uzbekistan:` | 🇻🇦 | `:vatican_city:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇻🇨 | `:st_vincent_grenadines:` | 🇻🇪 | `:venezuela:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇻🇬 | `:british_virgin_islands:` | 🇻🇮 | `:us_virgin_islands:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇻🇳 | `:vietnam:` | 🇻🇺 | `:vanuatu:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇼🇫 | `:wallis_futuna:` | 🇼🇸 | `:samoa:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇽🇰 | `:kosovo:` | 🇾🇪 | `:yemen:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇾🇹 | `:mayotte:` | 🇿🇦 | `:south_africa:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🇿🇲 | `:zambia:` | 🇿🇼 | `:zimbabwe:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

### Subdivision Flag

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🏴󠁧󠁢󠁥󠁮󠁧󠁿 | `:england:` | 🏴󠁧󠁢󠁳󠁣󠁴󠁿 | `:scotland:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#flags) | 🏴󠁧󠁢󠁷󠁬󠁳󠁿 | `:wales:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |

## GitHub 自定义 emoji

|  | 图标 | 短代码 | 图标 | 短代码 |  |
| --- | --- | --- | --- | --- | --- |
| [top](/docs/hugo/quick-reference/02-emojis/#github-custom-emoji) | :accessibility: | `:accessibility:` | :atom: | `:atom:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#github-custom-emoji) | :basecamp: | `:basecamp:` | :basecampy: | `:basecampy:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#github-custom-emoji) | :bowtie: | `:bowtie:` | :copilot: | `:copilot:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#github-custom-emoji) | :dependabot: | `:dependabot:` | :electron: | `:electron:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#github-custom-emoji) | :feelsgood: | `:feelsgood:` | :finnadie: | `:finnadie:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#github-custom-emoji) | :fishsticks: | `:fishsticks:` | :goberserk: | `:goberserk:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#github-custom-emoji) | :godmode: | `:godmode:` | :hurtrealbad: | `:hurtrealbad:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#github-custom-emoji) | :neckbeard: | `:neckbeard:` | :octocat: | `:octocat:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#github-custom-emoji) | :rage1: | `:rage1:` | :rage2: | `:rage2:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#github-custom-emoji) | :rage3: | `:rage3:` | :rage4: | `:rage4:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#github-custom-emoji) | :shipit: | `:shipit:` | :suspect: | `:suspect:` | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
| [top](/docs/hugo/quick-reference/02-emojis/#github-custom-emoji) | :trollface: | `:trollface:` |  |  | [top](/docs/hugo/quick-reference/02-emojis/#table-of-contents) |
