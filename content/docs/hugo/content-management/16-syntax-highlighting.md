---
title: "语法高亮"
weight: 16
---

# 语法高亮

为代码示例添加语法高亮。

Hugo 提供几种为代码示例添加语法高亮的方法：

- 在模板中使用 [`transform.Highlight`](https://gohugo.io/functions/transform/highlight/) 函数
- 对任何[内容格式](https://gohugo.io/quick-reference/glossary/#content-format)使用 [`highlight`](https://gohugo.io/shortcodes/highlight/) 短代码
- 对 Markdown 内容格式使用围栏代码块

## 围栏代码块

在默认配置下，Hugo 会对围栏代码块中的代码示例进行高亮，形式如下：

content/example.md

```
```LANG [OPTIONS]
CODE
```
```

`CODE`
:   要高亮的代码。

`LANG`
:   要高亮的代码的语言。从[支持的语言](https://gohugo.io/content-management/syntax-highlighting/#languages)中选择一个。此值不区分大小写。如果省略或不受支持，Hugo 会把文本渲染为不带语法高亮的纯文本块。与 [CommonMark](https://spec.commonmark.org/current/#indented-code-blocks) 规范一致，围栏代码块需要已知的语言标识符才能触发语义语法高亮。

`OPTIONS`
:   一个或多个用大括号包裹的、以空格或逗号分隔的键值对。在[项目配置](https://gohugo.io/configuration/markup/#highlight)中为每个选项设置默认值。键名不区分大小写。

例如，给定如下 Markdown：

content/example.md

```
```go {linenos=inline hl_lines=[3,"6-8"] style=emacs}
package main

import "fmt"

func main() {
    for i := 0; i < 3; i++ {
        fmt.Println("Value of i:", i)
    }
}
```
```

Hugo 渲染为：

```
1package main
2
3import "fmt"
4
5func main() {
6    for i := 0; i < 3; i++ {
7        fmt.Println("Value of i:", i)
8    }
9}
```

## 选项

`anchorLineNos`
:   （`bool`）是否把每个行号渲染为 HTML 锚点元素，把周围 `span` 元素的 `id` 属性设为行号。如果 `lineNos` 为 `false` 则无关。默认为 `false`。

`codeFences`
:   （`bool`）是否高亮围栏代码块。默认为 `true`。

`guessSyntax`
:   （`bool`）当 `LANG` 参数为空或设置为没有对应 [lexer](https://gohugo.io/quick-reference/glossary/#lexer) 的语言时，是否自动检测语言。如果无法自动检测语言，则回退到纯文本 lexer。默认为 `false`。

    语法高亮器包含约 300 种语言的 lexer，但其中只有 5 种实现了自动语言检测。

`hl_Lines`
:   （`string`）一个以空格分隔的行号列表，表示要高亮代码中要强调的行。要强调第 2、3、4 和 7 行，把此值设为 `2-4 7`。此选项与 `lineNoStart` 选项无关。

`hl_inline`
:   （`bool`）是否在不带包装容器的情况下渲染高亮代码。默认为 `false`。

`lineAnchors`
:   （`string`）把行号渲染为 HTML 锚点元素时，给周围 `span` 元素的 `id` 属性加上此前缀。当一个页面包含两个或更多代码块时，这提供了唯一的 `id` 属性。如果 `lineNos` 或 `anchorLineNos` 为 `false` 则无关。

`lineNoStart`
:   （`int`）第一行开头显示的数字。如果 `lineNos` 为 `false` 则无关。默认为 `1`。

`lineNos`
:   （`any`）控制行号显示。默认为 `false`。

    - `true`：启用行号，由 `lineNumbersInTable` 控制。
    - `false`：禁用行号。
    - `inline`：启用行内行号（把 `lineNumbersInTable` 设为 `false`）。
    - `table`：启用基于表格的行号（把 `lineNumbersInTable` 设为 `true`）。

`lineNumbersInTable`
:   （`bool`）是否把高亮代码渲染为具有两个单元格的 HTML 表格。左侧单元格包含行号，右侧单元格包含代码。如果 `lineNos` 为 `false` 则无关。默认为 `true`。

`noClasses`
:   （`bool`）是否使用行内 CSS 样式而不是外部 CSS 文件。默认为 `true`。要使用外部 CSS 文件，把此值设为 `false`，并用 [`hugo gen chromastyles`](https://gohugo.io/commands/hugo_gen_chromastyles/) 命令生成 CSS 文件：

```
hugo gen chromastyles --style=github > assets/css/highlight.css
```

    [v0.164.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.164.0)

    某些样式提供独立的浅色和深色配色。用 `--mode` 标志为特定模式生成样式表，用 `--modeSelector` 标志把每个选择器限定在顶层模式类下（如 `.dark .chroma`）：

```
hugo gen chromastyles --style=monokai --mode=light > assets/css/highlight.css
hugo gen chromastyles --style=monokai --mode=dark --modeSelector > assets/css/highlight-dark.css
```

    通过在根元素上添加或移除 `dark` 类来切换深色模式。如果省略 `--mode`，Hugo 会使用样式的默认模式生成样式表。

    或者，使用 [`css.ChromaStyles`](https://gohugo.io/functions/css/chromastyles/) 函数在模板中生成样式表。

`style`
:   （`string`）应用于高亮代码的 CSS 样式。此值不区分大小写。默认为 `monokai`。参见[语法高亮样式](https://gohugo.io/quick-reference/syntax-highlighting-styles/)。

`tabWidth`
:   （`int`）用此数量的空格替换高亮代码中的每个制表符。如果 `noClasses` 为 `false` 则无关。默认为 `4`。

`wrapperClass`
:   （`string`）用于高亮代码最外层元素的一个或多个类。默认为 `highlight`。

## 转义

在记录短代码用法时，需要转义标签定界符：

content/example.md

```
```text {linenos=inline}
{{</* shortcode-1 */>}}

{{%/* shortcode-2 */%}}
```
```

Hugo 渲染为：

```
1{{</* shortcode-1 */>}}
2
3{{%/* shortcode-2 */%}}
```

## 语言

以下是支持的语言。在为下列对象指定语言时，使用标识符之一，而不是语言名称：

- [`transform.Highlight`](https://gohugo.io/functions/transform/highlight/) 函数
- [`highlight`](https://gohugo.io/shortcodes/highlight/) 短代码
- 围栏代码块

> 说明：下表为语言名与对应标识符的对照表，语言名为国际标准名称，保留原文不译，便于你直接查用。

Language | Identifiers
--- | ---
ABAP | `abap`
ABNF | `abnf`
ActionScript | `as`, `actionscript`
ActionScript 3 | `as3`, `actionscript3`
Ada | `ada`, `ada95`, `ada2005`
Agda | `agda`
AL | `al`
Alloy | `alloy`
AMPL | `ampl`
Angular2 | `ng2`
ANTLR | `antlr`
ApacheConf | `apacheconf`, `aconf`, `apache`
APL | `apl`
AppleScript | `applescript`
ArangoDB AQL | `aql`
Arduino | `arduino`
ArmAsm | `armasm`
Arturo | `arturo`, `art`
ATL | `atl`
AutoHotkey | `autohotkey`, `ahk`
AutoIt | `autoit`
Awk | `awk`, `gawk`, `mawk`, `nawk`
Ballerina | `ballerina`
Bash | `bash`, `sh`, `ksh`, `zsh`, `shell`
Bash Session | `bash-session`, `console`, `shell-session`
Batchfile | `bat`, `batch`, `dosbatch`, `winbatch`
Beef | `beef`
BibTeX | `bib`, `bibtex`
Bicep | `bicep`
BlitzBasic | `blitzbasic`, `b3d`, `bplus`
BNF | `bnf`
BQN | `bqn`
Brainfuck | `brainfuck`, `bf`
C | `c`
C# | `csharp`, `c#`
C++ | `cpp`, `c++`
C3 | `c3`
Caddyfile | `caddyfile`, `caddy`
Caddyfile Directives | `caddyfile-directives`, `caddyfile-d`, `caddy-d`
Cap'n Proto | `capnp`
Cassandra CQL | `cassandra`, `cql`
Ceylon | `ceylon`
CFEngine3 | `cfengine3`, `cf3`
cfstatement | `cfs`
ChaiScript | `chai`, `chaiscript`
Chapel | `chapel`, `chpl`
Cheetah | `cheetah`, `spitfire`
Clojure | `clojure`, `clj`, `edn`
CMake | `cmake`
COBOL | `cobol`
CoffeeScript | `coffee-script`, `coffeescript`, `coffee`
Common Lisp | `common-lisp`, `cl`, `lisp`
Coq | `coq`
Core | `core`
Crystal | `cr`, `crystal`
CSS | `css`
CSV | `csv`
CUE | `cue`
Cython | `cython`, `pyx`, `pyrex`
D | `d`
Dart | `dart`
Dax | `dax`
Desktop file | `desktop`, `desktop_entry`
Devicetree | `devicetree`, `dts`
Diff | `diff`, `udiff`
Django/Jinja | `django`, `jinja`
dns | `zone`, `bind`
Docker | `docker`, `dockerfile`, `containerfile`
DTD | `dtd`
Dylan | `dylan`
EBNF | `ebnf`
Elixir | `elixir`, `ex`, `exs`
Elm | `elm`
EmacsLisp | `emacs`, `elisp`, `emacs-lisp`
ERB | `erb`, `html+erb`, `html+ruby`, `rhtml`
Erlang | `erlang`
Factor | `factor`
Fennel | `fennel`, `fnl`
Fish | `fish`, `fishshell`
Forth | `forth`
Fortran | `fortran`, `f90`
FortranFixed | `fortranfixed`
FSharp | `fsharp`
GAS | `gas`, `asm`
GDScript | `gdscript`, `gd`
GDScript3 | `gdscript3`, `gd3`
Gemfile.lock | `gemfile-lock`, `gemfilelock`
Gemtext | `gemtext`, `gmi`, `gmni`, `gemini`
Genshi | `genshi`, `kid`, `xml+genshi`, `xml+kid`
Genshi HTML | `html+genshi`, `html+kid`
Genshi Text | `genshitext`
Gettext | `pot`, `po`
Gherkin | `cucumber`, `Cucumber`, `gherkin`, `Gherkin`
Gleam | `gleam`
GLSL | `glsl`
Gnuplot | `gnuplot`
Go | `go`, `golang`
Go HTML Template | `go-html-template`
Go Template | `go-template`
Go Text Template | `go-text-template`
GraphQL | `graphql`, `graphqls`, `gql`
Groff | `groff`, `nroff`, `man`
Groovy | `groovy`
Handlebars | `handlebars`, `hbs`
Hare | `hare`
Haskell | `haskell`, `hs`
Haxe | `hx`, `haxe`, `hxsl`
HCL | `hcl`
Hexdump | `hexdump`
HLB | `hlb`
HLSL | `hlsl`
HolyC | `holyc`
HTML | `html`
HTTP | `http`
Hy | `hylang`
Idris | `idris`, `idr`
Igor | `igor`, `igorpro`
INI | `ini`, `cfg`, `dosini`
Io | `io`
ISCdhcpd | `iscdhcpd`
J | `j`
Janet | `janet`
Java | `java`
JavaScript | `js`, `javascript`
JSON | `json`, `jsonl`
JSONata | `jsonata`
Jsonnet | `jsonnet`
Julia | `julia`, `jl`
Jungle | `jungle`
Kakoune | `kak`, `kakoune`, `kakrc`, `kakscript`
KDL | `kdl`
Kotlin | `kotlin`
Lateralus | `lateralus`, `ltl`
Lean4 | `lean4`, `lean`
Lighttpd configuration file | `lighty`, `lighttpd`
LilyPond | `lilypond`
LLVM | `llvm`
lox |
Lua | `lua`
Luau | `luau`
Makefile | `make`, `makefile`, `mf`, `bsdmake`
Mako | `mako`
markdown | `md`, `mkd`
Markless | `mess`
Mason | `mason`
Materialize SQL dialect | `materialize`, `mzsql`
Mathematica | `mathematica`, `mma`, `nb`
Matlab | `matlab`
MCFunction | `mcfunction`, `mcf`
Meson | `meson`, `meson.build`
Metal | `metal`
microcad | `µcad`
MiniZinc | `minizinc`, `MZN`, `mzn`
MLIR | `mlir`
Modelica | `modelica`
Modula-2 | `modula2`, `m2`
Mojo | `mojo`, `🔥`
MonkeyC | `monkeyc`
MoonBit | `moonbit`, `mbt`
MoonScript | `moonscript`, `moon`
MorrowindScript | `morrowind`, `mwscript`
Myghty | `myghty`
MySQL | `mysql`, `mariadb`
NASM | `nasm`
Natural | `natural`
NDISASM | `ndisasm`
Newspeak | `newspeak`
Nginx configuration file | `nginx`
Nim | `nim`, `nimrod`
Nix | `nixos`, `nix`
NSIS | `nsis`, `nsi`, `nsh`
Nu | `nu`
Objective-C | `objective-c`, `objectivec`, `obj-c`, `objc`
ObjectPascal | `objectpascal`
OCaml | `ocaml`
Octave | `octave`
Odin | `odin`
OnesEnterprise | `ones`, `onesenterprise`, `1S`, `1S:Enterprise`
OpenEdge ABL | `openedge`, `abl`, `progress`, `openedgeabl`
OpenSCAD | `openscad`
Org Mode | `org`, `orgmode`
PacmanConf | `pacmanconf`
Perl | `perl`, `pl`
PHP | `php`, `php3`, `php4`, `php5`
PHTML | `phtml`
Pig | `pig`
PkgConfig | `pkgconfig`
PL/pgSQL | `plpgsql`
plaintext | `text`, `plain`, `no-highlight`
Plutus Core | `plutus-core`, `plc`
Pony | `pony`
PostgreSQL SQL dialect | `postgresql`, `postgres`
PostScript | `postscript`, `postscr`
POVRay | `pov`
PowerQuery | `powerquery`, `pq`
PowerShell | `powershell`, `posh`, `ps1`, `psm1`, `psd1`, `pwsh`
Prolog | `prolog`
Promela | `promela`
PromQL | `promql`
properties | `java-properties`
Protocol Buffer | `protobuf`, `proto`
Protocol Buffer Text Format | `txtpb`
PRQL | `prql`
PSL | `psl`
Puppet | `puppet`
Python | `python`, `py`, `sage`, `python3`, `py3`, `starlark`
Python 2 | `python2`, `py2`
QBasic | `qbasic`, `basic`
QML | `qml`, `qbs`
R | `splus`, `s`, `r`
Racket | `racket`, `rkt`
Ragel | `ragel`
Raku | `perl6`, `pl6`, `raku`
react | `jsx`, `react`
ReasonML | `reason`, `reasonml`
reg | `registry`
Rego | `rego`
reStructuredText | `rst`, `rest`, `restructuredtext`
Rexx | `rexx`, `arexx`
RGBDS Assembly | `rgbasm`
Ring | `ring`
RPGLE | `SQLRPGLE`, `RPG IV`
RPMSpec | `spec`
Ruby | `rb`, `ruby`, `duby`
Rust | `rust`, `rs`
SAS | `sas`
Sass | `sass`
Scala | `scala`
scdoc | `scdoc`
Scheme | `scheme`, `scm`
Scilab | `scilab`
SCSS | `scss`
Sed | `sed`, `gsed`, `ssed`
Sieve | `sieve`
Smali | `smali`
Smalltalk | `smalltalk`, `squeak`, `st`
Smarty | `smarty`
SNBT | `snbt`
Snobol | `snobol`
Solidity | `sol`, `solidity`
SourcePawn | `sp`
Spade | `spade`
SPARQL | `sparql`
SQL | `sql`
SquidConf | `squidconf`, `squid.conf`, `squid`
Standard ML | `sml`
stas |
Stylus | `stylus`
Svelte | `svelte`
Swift | `swift`
SYSTEMD | `systemd`
systemverilog | `systemverilog`, `sv`
TableGen | `tablegen`
Tal | `tal`, `uxntal`
TASM | `tasm`
Tcl | `tcl`
Tcsh | `tcsh`, `csh`
Templ | `templ`
Termcap | `termcap`
Terminfo | `terminfo`
Terraform | `terraform`, `tf`, `hcl`
TeX | `tex`, `latex`
Thrift | `thrift`
TOML | `toml`
TradingView | `tradingview`, `tv`
Transact-SQL | `tsql`, `t-sql`
Turing | `turing`
Turtle | `turtle`
Twig | `twig`
TypeScript | `ts`, `tsx`, `typescript`
TypoScript | `typoscript`
TypoScriptCssData | `typoscriptcssdata`
TypoScriptHtmlData | `typoscripthtmldata`
Typst | `typst`
ucode |
V | `v`, `vlang`
V shell | `vsh`, `vshell`
Vala | `vala`, `vapi`
VB.net | `vb.net`, `vbnet`
verilog | `verilog`, `v`
VHDL | `vhdl`
VHS | `vhs`, `tape`, `cassette`
VimL | `vim`
vue | `vue`, `vuejs`
WDTE |
WebAssembly Text Format | `wast`, `wat`
WebGPU Shading Language | `wgsl`
WebVTT | `vtt`
Whiley | `whiley`
XML | `xml`
Xorg | `xorg.conf`
YAML | `yaml`
YAML+Jinja | `yaml+jinja`, `salt`, `sls`, `ansible`
YANG | `yang`
Z80 Assembly | `z80`
Zed | `zed`
Zig | `zig`
