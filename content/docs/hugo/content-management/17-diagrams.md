---
title: "图表"
weight: 17
---

# 图表

使用围栏代码块和 Markdown 渲染钩子在内容中包含图表。

## GoAT 图表（ASCII）

Hugo 原生支持 [GoAT](https://github.com/bep/goat) 图表，并带有[内置代码块渲染钩子](https://github.com/gohugoio/hugo/blob/master/tpl/tplimpl/embedded/templates/_markup/render-codeblock-goat.html)。这意味着这个代码块：

```
```goat
      .               .                .               .--- 1          .-- 1     / 1
     / \              |                |           .---+            .-+         +
    /   \         .---+---.         .--+--.        |   '--- 2      |   '-- 2   / \ 2
   +     +        |       |        |       |    ---+            ---+          +
  / \   / \     .-+-.   .-+-.     .+.     .+.      |   .--- 3      |   .-- 3   \ / 3
 /   \ /   \    |   |   |   |    |   |   |   |     '---+            '-+         +
 1   2 3   4    1   2   3   4    1   2   3   4         '--- 4          '-- 4     \ 4

```
```

会被渲染为：

123412341234123412341234

## Mermaid 图表

Hugo 不提供 Mermaid 图表的内置模板。可用[代码块渲染钩子](https://gohugo.io/render-hooks/code-blocks/)创建自己的模板：

layouts/\_markup/render-codeblock-mermaid.html

```
<pre class="mermaid">
  {{ .Inner | htmlEscape | safeHTML }}
</pre>
{{ .Page.Store.Set "hasMermaid" true }}
```

然后在 *基础*模板的*底部*、结束 `body` 标签之前加入这段代码：

layouts/baseof.html

```
{{ if .Store.Get "hasMermaid" }}
  <script type="module">
    import mermaid from 'https://cdn.jsdelivr.net/npm/mermaid/dist/mermaid.esm.min.mjs';
    mermaid.initialize({ startOnLoad: true });
  </script>
{{ end }}
```

这样你就可以在 Markdown 代码块中使用 `mermaid` 语言：

content/example.md

```
```mermaid
sequenceDiagram
    participant Alice
    participant Bob
    Alice->>John: Hello John, how are you?
    loop Healthcheck
        John->>John: Fight against hypochondria
    end
    Note right of John: Rational thoughts <br/>prevail!
    John-->>Alice: Great!
    John->>Bob: How about you?
    Bob-->>John: Jolly good!
```
```

## Goat ASCII 图表示例

以下示例展示了你可以用 GoAT 创建的图表范围。

### 图形

15042637+z+y+xv1vP0Xv3Eyve2RefractionReflection

### 复杂

&AMSioiqfbBxujoea(-xdra>efR>coCnuob(nr))dneeJdrosinNoRDtoiuaangddloitneDiagonalsCVuerrvteidcalnotANC:ouldrriAa/Ivnsineehstd-e-trlBihiision'sreqn.u\*oobttoelasd'\*lineDonSee?arc3h

### 流程

PSIRTNOAPCRUETTSSENDACPHROOICCEESSBCPORMOXPCLEESXSPREPARATIONX

### 文件树

创建自 <https://arthursonzogni.com/Diagon/#Tree>

───Linux─┬├││││├└────ADCFneeedbndritooaorinsad─┬│││└──UMbiunnttu─┬├├└────LKXXuuuubbbbuuuunnnnttttuuuu

### 时序图

<https://arthursonzogni.com/Diagon/#Sequence>

┌│└┌│└─A──A──l──l──i┬││││││┴i──c──H<─c──e─H─e──e─┐│┘e─l─┐│┘l─l─l─o─o───A─B─l─o─i─b─c─┌│└!─e─┌│└─B─>!──B──o┬││││││┴o──b──b─┐│┘┐│┘

### 流程图

<https://arthursonzogni.com/Diagon/#Flowchart>

OL\_DF\_KI\_BO\_OL\_AN\_UN\_O\_YE\_TE\_┌│└YW\_,\_S\_─I─O\_L\_Y\_┌│└──UC\_YA\_OL\_─L──H─H\_OB\_UA\_─I──A─UA\_\_UE\_\_B\_─S──T─NR\_│▽L\_│▽SE\_│▽T┬▽E─DT\_n\_SE\_n\_EL\_n─E───ES\_o\_ED\_o\_EE\_o─N──Y─R?\_\_E\_\_D\_─.──O─S\_\_'\_\_T\_┐│┘─U─T\_\_TY\_\_H'\_┐│┘A\_\_HE\_\_EN\_N\_\_ES\_\_O\_D\_\_'\_\_'\_\_?\_\_?\_\_y\_e\_y\_y\_s\_e\_e\_\_s\_s\_\_┌│└\_\_─W─\_\_─A─\_\_─I─\_\_─T─\_\_─,─\_\_──\_\_─W─\_\_─H─\_\_─A─\_\_─T─\_\_─?─\_\_┐│┘\_\_\_T\_\_H\_BF\_\_E\_UO\_\_\_TL\_\_AO\_L\_\_NN\_YO\_\_DE\_OW\_\_S\_UE\_\_Y\_D\_\_OL\_\_J\_\_UA\_│▽UT\_││└\_B\_n\_SH\_n─┌││└\_CE\_o\_TE\_o──(A─\_AL\_\_M\_──T─┌│└\_NE\_\_\_──HQ──S─\_D\_\_T\_──AU──C─\_S\_\_W\_──TE──R─\_E'\_\_I\_──S──E─\_EN\_\_C\_┬▽WT┬▽W┬└\_O\_\_E\_──AI────\_'\_\_?\_──SO──I──┌││└\_?\_──NN──T───HI─\_──')─┐│┘─┌│└─EN─\_\_y──T───L──YS─\_\_y\_e─┐││┘┬│└─E──,T─\_\_e\_s────T──A─\_\_s││││┘───'──IL─\_┌│└───S──L─\_─G──────SI─\_─O────G──HN─\_─O┬│││││││││││││││││┘┬▽O┬▽OG─\_─D─────U─\_┐│┘──D──LF─┌│└──R──DR──G───I──E──O───N──TE──O┬│││││││││││││││││││││││││┘─G──RB──D─┐│┘─YS──!──D─┐│┘─!─┐││┘

### 表格

<https://arthursonzogni.com/Diagon/#Table>

┌│├│├│├│├│├│├│├│├│├│├│├│└──S─P─E─T─F─────I─L───Y─R─X─E─A─────D─I───N─O─P─R─C─────E─T───T─D─R─M─T─────N─E───A─U─E──O─────T─R───X─C─S──R─────I─A────T─S───────F─L────I─I───────I─────O─O───────E─────N─N───────R─────────|─|─|─|─────=─=─=─=─=─────=─=────────L─"─"─"─────{─I─T─F─I─I─[─(─{─l─"────D─E─A─D─T─"─"─"─e─"───P─E─R─C─E─E────t─"───R─N─M─T─N─R─E─E─E─t─"───O─T──O─T─A─X─X─X─e────D─I─{─R─I─L─P─P─P─r─c───U─F───F──R─R─R──h───C─I─"─{─I──E─E─E─{─a───T─E─|──E──S─S─S──r───I─R─"─F─R──S─S─S─l─a───O───A───I─I─I─e─c───N─"─T─C───O─O─O─t─t────=─E─T───N─N─N─t─e───}─"─R─O──────e─r─────M─R───"─"─"─r────.─E─────]─)─}──{────X─}─}───"─"─"─}─────P─────────c────R─.─.─────.─.─h────E─────────a────S─────────r────S─────────a────I─────────c────O─────────t────N─────────e─────────────r────"─────────────.─────────}────"──────────────────────"────.─────────"─────────────"─────────────"──────────────────────────.─┐│┤│┤│┤│┤│┤│┤│┤│┤│┤│┤│┤│┘
