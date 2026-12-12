---
title: "函数索引"
weight: 3
---

# 函数

按命名空间分组查阅 Hugo 的函数。

*函数*在[*模板动作*](https://gohugo.io/quick-reference/glossary/#template-action)中使用，接收一个或多个[*参数*](https://gohugo.io/quick-reference/glossary/#argument)并返回一个值。与[*方法*](https://gohugo.io/quick-reference/glossary/#method)不同，函数不与[*对象*](https://gohugo.io/quick-reference/glossary/#object)关联。

## cast

用这些函数把值从一种数据类型转换到另一种。

[`cast.ToFloat`](https://gohugo.io/functions/cast/tofloat/)
:   返回转换为十进制浮点数（基 10）后的给定值。

[`cast.ToInt`](https://gohugo.io/functions/cast/toint/)
:   返回转换为十进制整数（基 10）后的给定值。

[`cast.ToString`](https://gohugo.io/functions/cast/tostring/)
:   返回转换为字符串后的给定值。

## collections

用这些函数操作和查询映射、切片与字符串。

[`collections.After`](https://gohugo.io/functions/collections/after/)
:   返回一个切片，包含给定切片中前 N 个元素之后的元素。

[`collections.Append`](https://gohugo.io/functions/collections/append/)
:   在给定切片末尾添加一个或多个元素（或另一个切片的元素）后返回的切片。

[`collections.Apply`](https://gohugo.io/functions/collections/apply/)
:   用指定函数和参数转换给定切片的每个元素后返回的切片。

[`collections.Complement`](https://gohugo.io/functions/collections/complement/)
:   返回一个切片，包含最后一个给定切片中未出现在前面任何切片里的元素。

[`collections.D`](https://gohugo.io/functions/collections/d/)
:   基于给定种子、数量和最大值，返回由唯一随机整数组成的有序切片。

[`collections.Delimit`](https://gohugo.io/functions/collections/delimit/)
:   用分隔符连接给定切片或映射的值后返回的字符串。

[`collections.Dictionary`](https://gohugo.io/functions/collections/dictionary/)
:   返回由给定键值对创建的映射。

[`collections.First`](https://gohugo.io/functions/collections/first/)
:   返回给定切片或字符串的前 N 个元素。

[`collections.Group`](https://gohugo.io/functions/collections/group/)
:   用给定键给页面集合打标签后返回的页面组。

[`collections.In`](https://gohugo.io/functions/collections/in/)
:   报告给定切片或字符串中是否存在某个值。

[`collections.Index`](https://gohugo.io/functions/collections/indexfunction/)
:   返回给定切片或映射在指定键（或索引）处的元素或值。

[`collections.Intersect`](https://gohugo.io/functions/collections/intersect/)
:   返回一个切片，包含两个给定切片中共有的元素，顺序与第一个切片一致。

[`collections.IsSet`](https://gohugo.io/functions/collections/isset/)
:   报告给定映射或切片中是否存在特定键或索引。

[`collections.KeyVals`](https://gohugo.io/functions/collections/keyvals/)
:   把给定键与值配对后返回的 KeyValues 对象。

[`collections.Last`](https://gohugo.io/functions/collections/last/)
:   返回给定切片或字符串的后 N 个元素。

[`collections.Merge`](https://gohugo.io/functions/collections/merge/)
:   合并两个或更多给定映射后返回的映射。

[`collections.NewScratch`](https://gohugo.io/functions/collections/newscratch/)
:   返回一个局部作用域的持久数据结构，用于存储和操作带键的值。

[`collections.Querify`](https://gohugo.io/functions/collections/querify/)
:   从给定映射、切片或键值对序列生成 URL 查询字符串。

[`collections.Reverse`](https://gohugo.io/functions/collections/reverse/)
:   反转给定切片元素顺序后返回的切片。

[`collections.Seq`](https://gohugo.io/functions/collections/seq/)
:   返回整数切片：从 1 或给定值开始，按 1 或给定步长递增，到给定值结束。

[`collections.Shuffle`](https://gohugo.io/functions/collections/shuffle/)
:   随机打乱给定切片元素顺序后返回的切片。

[`collections.Slice`](https://gohugo.io/functions/collections/slice/)
:   由给定值创建切片。

[`collections.Sort`](https://gohugo.io/functions/collections/sort/)
:   按给定键和顺序重排集合后返回的映射或切片。

[`collections.SymDiff`](https://gohugo.io/functions/collections/symdiff/)
:   返回包含两个给定切片对称差集的切片。

[`collections.Union`](https://gohugo.io/functions/collections/union/)
:   返回包含两个给定切片中唯一元素的切片。

[`collections.Uniq`](https://gohugo.io/functions/collections/uniq/)
:   去除重复元素后返回的切片。

[`collections.Where`](https://gohugo.io/functions/collections/where/)
:   按键、运算符和值过滤给定切片后返回的切片。

## compare

用这些函数比较两个或更多值。

[`compare.Conditional`](https://gohugo.io/functions/compare/conditional/)
:   根据控制参数的值返回两个参数之一。

[`compare.Default`](https://gohugo.io/functions/compare/default/)
:   若第二个参数已设置则返回它，否则返回第一个参数。

[`compare.Eq`](https://gohugo.io/functions/compare/eq/)
:   报告第一个参数是否等于后面任意一个参数。

[`compare.Ge`](https://gohugo.io/functions/compare/ge/)
:   报告第一个参数是否大于或等于后面所有参数。

[`compare.Gt`](https://gohugo.io/functions/compare/gt/)
:   报告第一个参数是否大于后面所有参数。

[`compare.Le`](https://gohugo.io/functions/compare/le/)
:   报告第一个参数是否小于或等于后面所有参数。

[`compare.Lt`](https://gohugo.io/functions/compare/lt/)
:   报告第一个参数是否小于后面所有参数。

[`compare.Ne`](https://gohugo.io/functions/compare/ne/)
:   报告第一个参数是否不等于后面任意一个参数。

## crypto

用这些函数创建加密哈希。

[`crypto.Hash`](https://gohugo.io/functions/crypto/hash/)
:   用给定哈希算法计算输入内容的校验和，并以十六进制字符串返回。

[`crypto.HMAC`](https://gohugo.io/functions/crypto/hmac/)
:   返回用密钥对消息签名的加密哈希。

[`crypto.MD5`](https://gohugo.io/functions/crypto/md5/)
:   返回输入内容的 MD5 校验和（十六进制字符串）。

[`crypto.SHA1`](https://gohugo.io/functions/crypto/sha1/)
:   返回输入内容的 SHA1 校验和（十六进制字符串）。

[`crypto.SHA256`](https://gohugo.io/functions/crypto/sha256/)
:   返回输入内容的 SHA256 校验和（十六进制字符串）。

## css

用这些函数处理 CSS 和 Sass 文件。

[`css.Build`](https://gohugo.io/functions/css/build/)
:   打包给定 CSS 资源（可选地转译并压缩）后返回的资源。

[`css.ChromaStyles`](https://gohugo.io/functions/css/chromastyles/)
:   返回语法高亮器使用的 CSS 样式表。

[`css.PostCSS`](https://gohugo.io/functions/css/postcss/)
:   用 PostCSS 处理给定 CSS 资源后返回的资源。

[`css.Quoted`](https://gohugo.io/functions/css/quoted/)
:   返回给定字符串，并把其数据类型标记为「在 CSS 中使用时必须加引号」。

[`css.Sass`](https://gohugo.io/functions/css/sass/)
:   把给定 Sass 资源转译为 CSS 后返回的资源。

[`css.TailwindCSS`](https://gohugo.io/functions/css/tailwindcss/)
:   用 Tailwind CSS CLI 处理给定资源后返回的资源。

[`css.Unquoted`](https://gohugo.io/functions/css/unquoted/)
:   返回给定字符串，并把其数据类型标记为「在 CSS 中使用时不得加引号」。

## debug

用这些函数调试模板。

[`debug.Dump`](https://gohugo.io/functions/debug/dump/)
:   以字符串形式返回对象转储。

[`debug.Timer`](https://gohugo.io/functions/debug/timer/)
:   返回一个具名计时器，用于测量执行耗时并把结果报告到控制台。

[`debug.VisualizeSpaces`](https://gohugo.io/functions/debug/visualizespaces/)
:   返回给定字符串，把空格和其它空白字符替换为可见占位符。

## diagrams

用这些函数渲染图表。

[`diagrams.Goat`](https://gohugo.io/functions/diagrams/goat/)
:   从给定 GoAT 标记创建的 SVGDiagram 对象。

## encoding

用这些函数编码和解码数据。

[`encoding.Base64Decode`](https://gohugo.io/functions/encoding/base64decode/)
:   返回给定内容的 base64 解码结果。

[`encoding.Base64Encode`](https://gohugo.io/functions/encoding/base64encode/)
:   返回给定内容的 base64 编码结果。

[`encoding.HexDecode`](https://gohugo.io/functions/encoding/hexdecode/)
:   返回给定内容的十六进制解码结果。

[`encoding.HexEncode`](https://gohugo.io/functions/encoding/hexencode/)
:   返回给定内容的十六进制编码结果。

[`encoding.Jsonify`](https://gohugo.io/functions/encoding/jsonify/)
:   返回编码为 JSON 的给定对象。

## fmt

用这些函数格式化字符串，或把消息记录到控制台。

[`fmt.Errorf`](https://gohugo.io/functions/fmt/errorf/)
:   从模板记录一条 ERROR。

[`fmt.Erroridf`](https://gohugo.io/functions/fmt/erroridf/)
:   从模板记录一条可抑制的 ERROR。

[`fmt.Print`](https://gohugo.io/functions/fmt/print/)
:   返回给定参数的默认字符串表示。

[`fmt.Printf`](https://gohugo.io/functions/fmt/printf/)
:   按给定格式字符串返回格式化后的字符串。

[`fmt.Println`](https://gohugo.io/functions/fmt/println/)
:   返回给定参数的默认字符串表示，并在末尾添加换行。

[`fmt.Warnf`](https://gohugo.io/functions/fmt/warnf/)
:   从模板记录一条 WARNING。

[`fmt.Warnidf`](https://gohugo.io/functions/fmt/warnidf/)
:   从模板记录一条可抑制的 WARNING。

## global

用这些全局函数访问页面和站点数据。

[`page`](https://gohugo.io/functions/global/page/)
:   返回传给顶层模板的 Page 对象，可在任意上下文中访问。

[`site`](https://gohugo.io/functions/global/site/)
:   返回正在渲染站点的 Site 对象，可在任意上下文中访问。

## go template

用这些函数和语句编写条件、循环及其它模板逻辑。

[`and`](https://gohugo.io/functions/go-template/and/)
:   返回第一个假值参数；若所有参数都为真，则返回最后一个参数。

[`block`](https://gohugo.io/functions/go-template/block/)
:   定义一个模板并就地执行它。

[`break`](https://gohugo.io/functions/go-template/break/)
:   停止最内层 range 遍历，跳过所有剩余迭代。

[`continue`](https://gohugo.io/functions/go-template/continue/)
:   停止最内层 range 的当前迭代，继续下一次迭代。

[`define`](https://gohugo.io/functions/go-template/define/)
:   定义一个模板。

[`else`](https://gohugo.io/functions/go-template/else/)
:   为 if、with 和 range 语句开启一个备用分支块。

[`end`](https://gohugo.io/functions/go-template/end/)
:   结束 if、with、range、block 和 define 语句。

[`if`](https://gohugo.io/functions/go-template/if/)
:   若表达式为真则执行该块。

[`len`](https://gohugo.io/functions/go-template/len/)
:   返回字符串、切片、映射或集合的长度。

[`not`](https://gohugo.io/functions/go-template/not/)
:   返回其单个参数的布尔取反值。

[`or`](https://gohugo.io/functions/go-template/or/)
:   返回第一个真值参数；若所有参数都为假，则返回最后一个参数。

[`range`](https://gohugo.io/functions/go-template/range/)
:   遍历非空集合，把上下文（点）依次绑定到各元素并执行该块。

[`return`](https://gohugo.io/functions/go-template/return/)
:   终止当前模板的执行；在 partial 模板中使用时返回给定值（若有）。

[`template`](https://gohugo.io/functions/go-template/template/)
:   执行给定模板，可选地传入上下文。

[`try`](https://gohugo.io/functions/go-template/try/)
:   对给定表达式求值后返回 TryValue 对象。

[`urlquery`](https://gohugo.io/functions/go-template/urlquery/)
:   返回参数的文本表示的转义值，可直接嵌入 URL 查询字符串。

[`with`](https://gohugo.io/functions/go-template/with/)
:   把上下文（点）绑定到表达式，若表达式为真则执行该块。

## hash

用这些函数创建非加密哈希。

[`hash.FNV32a`](https://gohugo.io/functions/hash/fnv32a/)
:   返回给定字符串的 32 位 FNV（Fowler-Noll-Vo）非加密哈希。

[`hash.XxHash`](https://gohugo.io/functions/hash/xxhash/)
:   返回给定字符串的 64 位 xxHash 非加密哈希。

## hugo

用这些函数访问 Hugo 应用和当前环境的信息。

[`hugo.BuildDate`](https://gohugo.io/functions/hugo/builddate/)
:   返回 Hugo 二进制的编译日期。

[`hugo.CommitHash`](https://gohugo.io/functions/hugo/commithash/)
:   返回 Hugo 二进制的 Git 提交哈希。

[`hugo.Context`](https://gohugo.io/functions/hugo/context/)
:   返回 Context 对象，可访问取决于 Hugo 如何渲染当前内容的各种值。

[`hugo.Data`](https://gohugo.io/functions/hugo/data/)
:   返回由 data 目录中文件组成的数据结构。

[`hugo.Deps`](https://gohugo.io/functions/hugo/deps/)
:   返回项目所依赖模块的切片。

[`hugo.Environment`](https://gohugo.io/functions/hugo/environment/)
:   返回当前运行环境。

[`hugo.Generator`](https://gohugo.io/functions/hugo/generator/)
:   返回标识站点生成软件的 HTML meta 元素。

[`hugo.GoVersion`](https://gohugo.io/functions/hugo/goversion/)
:   返回编译 Hugo 二进制所用的 Go 版本。

[`hugo.IsDevelopment`](https://gohugo.io/functions/hugo/isdevelopment/)
:   报告当前运行环境是否为 "development"。

[`hugo.IsExtended`](https://gohugo.io/functions/hugo/isextended/)
:   报告 Hugo 二进制是否为扩展版。始终返回 true。

[`hugo.IsMultihost`](https://gohugo.io/functions/hugo/ismultihost/)
:   报告每种已配置语言是否都有唯一的 baseURL。

[`hugo.IsMultilingual`](https://gohugo.io/functions/hugo/ismultilingual/)
:   报告是否配置了两种或更多语言。

[`hugo.IsProduction`](https://gohugo.io/functions/hugo/isproduction/)
:   报告当前运行环境是否为 "production"。

[`hugo.IsServer`](https://gohugo.io/functions/hugo/isserver/)
:   报告内置开发服务器是否正在运行。

[`hugo.Sites`](https://gohugo.io/functions/hugo/sites/)
:   返回所有维度的全部站点集合。

[`hugo.Store`](https://gohugo.io/functions/hugo/store/)
:   返回全局作用域的持久数据结构，用于存储和操作带键的值。

[`hugo.Version`](https://gohugo.io/functions/hugo/version/)
:   返回 Hugo 二进制的当前版本。

[`hugo.WorkingDir`](https://gohugo.io/functions/hugo/workingdir/)
:   返回项目工作目录。

## images

用这些函数处理图像。

[`images.AutoOrient`](https://gohugo.io/functions/images/autoorient/)
:   返回图像滤镜：按 Exif 方向标记旋转并翻转图像。

[`images.Brightness`](https://gohugo.io/functions/images/brightness/)
:   返回图像滤镜：改变图像亮度。

[`images.ColorBalance`](https://gohugo.io/functions/images/colorbalance/)
:   返回图像滤镜：改变图像色彩平衡。

[`images.Colorize`](https://gohugo.io/functions/images/colorize/)
:   返回图像滤镜：生成图像的着色版本。

[`images.Config`](https://gohugo.io/functions/images/config/)
:   返回给定路径（相对于工作目录）图片的 image.Config 对象。

[`images.Contrast`](https://gohugo.io/functions/images/contrast/)
:   返回图像滤镜：改变图像对比度。

[`images.Dither`](https://gohugo.io/functions/images/dither/)
:   返回图像滤镜：对图像做抖动处理。

[`images.Filter`](https://gohugo.io/functions/images/filter/)
:   对一个或多个图像滤镜应用到给定图像资源后返回的新图像资源。

[`images.Gamma`](https://gohugo.io/functions/images/gamma/)
:   返回图像滤镜：对图像做 gamma 校正。

[`images.GaussianBlur`](https://gohugo.io/functions/images/gaussianblur/)
:   返回图像滤镜：对图像应用高斯模糊。

[`images.Grayscale`](https://gohugo.io/functions/images/grayscale/)
:   返回图像滤镜：生成图像灰度版本。

[`images.Hue`](https://gohugo.io/functions/images/hue/)
:   返回图像滤镜：旋转图像色相。

[`images.Invert`](https://gohugo.io/functions/images/invert/)
:   返回图像滤镜：反转图像颜色。

[`images.Mask`](https://gohugo.io/functions/images/mask/)
:   返回图像滤镜：对图像应用蒙版。

[`images.Meta`](https://gohugo.io/functions/images/meta/)
:   返回图像滤镜：把给定元数据写入图像。

[`images.Opacity`](https://gohugo.io/functions/images/opacity/)
:   返回图像滤镜：改变图像不透明度。

[`images.Overlay`](https://gohugo.io/functions/images/overlay/)
:   返回图像滤镜：把给定图片叠加到给定坐标处（相对于左上角）。

[`images.Padding`](https://gohugo.io/functions/images/padding/)
:   返回图像滤镜：在不缩放图像的前提下调整画布尺寸。

[`images.Pixelate`](https://gohugo.io/functions/images/pixelate/)
:   返回图像滤镜：对图像应用像素化效果。

[`images.Process`](https://gohugo.io/functions/images/process/)
:   返回图像滤镜：按给定处理规格处理图像。

[`images.QR`](https://gohugo.io/functions/images/qr/)
:   返回包含二维码的图像资源，二维码由给定文本按指定选项编码而成。

[`images.Saturation`](https://gohugo.io/functions/images/saturation/)
:   返回图像滤镜：改变图像饱和度。

[`images.Sepia`](https://gohugo.io/functions/images/sepia/)
:   返回图像滤镜：生成图像棕褐色调版本。

[`images.Sigmoid`](https://gohugo.io/functions/images/sigmoid/)
:   返回图像滤镜：用 sigmoid 函数改变图像对比度。

[`images.Text`](https://gohugo.io/functions/images/text/)
:   返回图像滤镜：在图像上添加文字。

[`images.UnsharpMask`](https://gohugo.io/functions/images/unsharpmask/)
:   返回图像滤镜：锐化图像。

## inflect

用这些函数做词形变化，例如英语名词的单数化和复数化。

[`inflect.Humanize`](https://gohugo.io/functions/inflect/humanize/)
:   返回输入内容的人性化版本，并首字母大写。

[`inflect.Pluralize`](https://gohugo.io/functions/inflect/pluralize/)
:   按常见英语复数规则返回给定单词的复数形式。

[`inflect.Singularize`](https://gohugo.io/functions/inflect/singularize/)
:   按常见英语单数规则返回给定单词的单数形式。

## js

用这些函数处理 JavaScript 和 TypeScript 文件。

[`js.Babel`](https://gohugo.io/functions/js/babel/)
:   用 Babel 转译给定 JavaScript 资源后返回的资源。

[`js.Batch`](https://gohugo.io/functions/js/batch/)
:   返回一个批处理器，用于构建带全局代码分割的 JavaScript 打包组。

[`js.Build`](https://gohugo.io/functions/js/build/)
:   对给定 JavaScript 资源打包、转译、tree shaking 并压缩后返回的资源。

## lang

用这些函数让站点适配语言和地区要求。

[`lang.FormatAccounting`](https://gohugo.io/functions/lang/formataccounting/)
:   按当前语言和地区，以会计记法返回给定货币与精度的金额表示。

[`lang.FormatCurrency`](https://gohugo.io/functions/lang/formatcurrency/)
:   按当前语言和地区返回给定货币与精度的金额表示。

[`lang.FormatNumber`](https://gohugo.io/functions/lang/formatnumber/)
:   按当前语言和地区返回给定精度的数字表示。

[`lang.FormatNumberCustom`](https://gohugo.io/functions/lang/formatnumbercustom/)
:   用负号、小数和分组选项返回给定精度的数字表示。

[`lang.FormatPercent`](https://gohugo.io/functions/lang/formatpercent/)
:   按当前语言和地区返回给定精度的百分比表示。

[`lang.Merge`](https://gohugo.io/functions/lang/merge/)
:   返回给定页面集合的副本，并用另一个页面集合补齐缺失的翻译。

[`lang.Translate`](https://gohugo.io/functions/lang/translate/)
:   用 i18n 目录中的翻译表返回翻译后的字符串。

## math

用这些函数执行数学运算。

[`math.Abs`](https://gohugo.io/functions/math/abs/)
:   返回给定数字的绝对值。

[`math.Acos`](https://gohugo.io/functions/math/acos/)
:   返回给定数字的反余弦值（弧度）。

[`math.Add`](https://gohugo.io/functions/math/add/)
:   返回把一或多个数字加到第一个数字上的结果。

[`math.Asin`](https://gohugo.io/functions/math/asin/)
:   返回给定数字的反正弦值（弧度）。

[`math.Atan`](https://gohugo.io/functions/math/atan/)
:   返回给定数字的反正切值（弧度）。

[`math.Atan2`](https://gohugo.io/functions/math/atan2/)
:   返回给定数字对的反正切值（弧度），并根据符号确定正确象限。

[`math.Ceil`](https://gohugo.io/functions/math/ceil/)
:   返回大于或等于给定数字的最小整数值。

[`math.Cos`](https://gohugo.io/functions/math/cos/)
:   返回给定弧度值的余弦。

[`math.Counter`](https://gohugo.io/functions/math/counter/)
:   返回全局计数器值，每次调用时递增。

[`math.Div`](https://gohugo.io/functions/math/div/)
:   返回第一个数字除以一或多个数字的结果。

[`math.Floor`](https://gohugo.io/functions/math/floor/)
:   返回小于或等于给定数字的最大整数值。

[`math.Log`](https://gohugo.io/functions/math/log/)
:   返回给定数字的自然对数。

[`math.Max`](https://gohugo.io/functions/math/max/)
:   返回所有数字中的最大值。接受标量、切片或两者。

[`math.MaxInt64`](https://gohugo.io/functions/math/maxint64/)
:   返回有符号 64 位整数的最大值。

[`math.Min`](https://gohugo.io/functions/math/min/)
:   返回所有数字中的最小值。接受标量、切片或两者。

[`math.Mod`](https://gohugo.io/functions/math/mod/)
:   返回两个整数的模。

[`math.ModBool`](https://gohugo.io/functions/math/modbool/)
:   报告两个整数的模是否等于 0。

[`math.Mul`](https://gohugo.io/functions/math/mul/)
:   返回第一个数字乘以一或多个数字的结果。

[`math.Pi`](https://gohugo.io/functions/math/pi/)
:   返回数学常数 pi。

[`math.Pow`](https://gohugo.io/functions/math/pow/)
:   返回第一个数字的第二个数字次幂。

[`math.Product`](https://gohugo.io/functions/math/product/)
:   返回所有数字的乘积。接受标量、切片或两者。

[`math.Rand`](https://gohugo.io/functions/math/rand/)
:   返回半开区间 [0.0, 1.0) 内的伪随机数。

[`math.Round`](https://gohugo.io/functions/math/round/)
:   返回最接近的整数，半数远离零舍入。

[`math.Sin`](https://gohugo.io/functions/math/sin/)
:   返回给定弧度值的正弦。

[`math.Sqrt`](https://gohugo.io/functions/math/sqrt/)
:   返回给定数字的平方根。

[`math.Sub`](https://gohugo.io/functions/math/sub/)
:   返回从第一个数字中减去一或多个数字的结果。

[`math.Sum`](https://gohugo.io/functions/math/sum/)
:   返回所有数字之和。接受标量、切片或两者。

[`math.Tan`](https://gohugo.io/functions/math/tan/)
:   返回给定弧度值的正切。

[`math.ToDegrees`](https://gohugo.io/functions/math/todegrees/)
:   返回把给定弧度值转换为角度后的结果。

[`math.ToRadians`](https://gohugo.io/functions/math/toradians/)
:   返回把给定角度值转换为弧度后的结果。

## openapi3

用这些函数处理 OpenAPI 3 定义。

[`openapi3.Unmarshal`](https://gohugo.io/functions/openapi3/unmarshal/)
:   返回从给定资源反序列化得到的 OpenAPI 3 Description。

## os

用这些函数与操作系统交互。

[`os.FileExists`](https://gohugo.io/functions/os/fileexists/)
:   报告文件或目录是否存在。

[`os.Getenv`](https://gohugo.io/functions/os/getenv/)
:   返回环境变量的值；未设置时返回空字符串。

[`os.ReadDir`](https://gohugo.io/functions/os/readdir/)
:   返回按文件名排序的 FileInfo 切片，给定目录中每个条目对应一个。

[`os.ReadFile`](https://gohugo.io/functions/os/readfile/)
:   返回文件内容。

[`os.Stat`](https://gohugo.io/functions/os/stat/)
:   返回描述文件或目录的 FileInfo 对象。

## partials

用这些函数调用 partial 模板。

[`partials.Include`](https://gohugo.io/functions/partials/include/)
:   返回执行给定 partial 模板的结果，可选地传入上下文。

[`partials.IncludeCached`](https://gohugo.io/functions/partials/includecached/)
:   返回执行给定 partial 模板的缓存结果，可选地传入一个或多个变体键。

## path

用这些函数处理文件路径。

[`path.Base`](https://gohugo.io/functions/path/base/)
:   返回给定路径的最后一个元素。

[`path.BaseName`](https://gohugo.io/functions/path/basename/)
:   返回给定路径的最后一个元素，并去掉扩展名（若有）。

[`path.Clean`](https://gohugo.io/functions/path/clean/)
:   返回与给定路径等价的最短路径名。

[`path.Dir`](https://gohugo.io/functions/path/dir/)
:   返回给定路径除最后一个元素之外的部分。

[`path.Ext`](https://gohugo.io/functions/path/ext/)
:   返回给定路径的文件扩展名。

[`path.Join`](https://gohugo.io/functions/path/join/)
:   把给定路径元素合并为单个路径后返回其等价的最短路径名。

[`path.Split`](https://gohugo.io/functions/path/split/)
:   返回给定路径的目录和文件名两部分，在最后一个斜杠后立即拆分。

## reflect

用这些函数判断值的数据类型。

[`reflect.IsImageResource`](https://gohugo.io/functions/reflect/isimageresource/)
:   报告给定值是否为表示图片的 Resource 对象（按其媒体类型判定）。

[`reflect.IsImageResourceProcessable`](https://gohugo.io/functions/reflect/isimageresourceprocessable/)
:   报告给定值是否为图片类 Resource 对象，且 Hugo 可从中提取尺寸并执行转换、缩放、裁剪或滤镜等处理。

[`reflect.IsImageResourceWithMeta`](https://gohugo.io/functions/reflect/isimageresourcewithmeta/)
:   报告给定值是否为图片类 Resource 对象，且 Hugo 可从中提取尺寸以及（若有）Exif、IPTC 和 XMP 数据。

[`reflect.IsMap`](https://gohugo.io/functions/reflect/ismap/)
:   报告给定值是否为映射。

[`reflect.IsPage`](https://gohugo.io/functions/reflect/ispage/)
:   报告给定值是否为 Page 对象。

[`reflect.IsResource`](https://gohugo.io/functions/reflect/isresource/)
:   报告给定值是否为 Resource 对象。

[`reflect.IsSite`](https://gohugo.io/functions/reflect/issite/)
:   报告给定值是否为 Site 对象。

[`reflect.IsSlice`](https://gohugo.io/functions/reflect/isslice/)
:   报告给定值是否为切片。

## resources

用这些函数处理资源。

[`resources.ByType`](https://gohugo.io/functions/resources/bytype/)
:   返回给定资源类型的全局资源集合；未找到时返回 nil。

[`resources.Concat`](https://gohugo.io/functions/resources/concat/)
:   连接给定资源切片后返回的资源。

[`resources.Copy`](https://gohugo.io/functions/resources/copy/)
:   返回给定资源的副本，并指定新的目标路径。

[`resources.ExecuteAsTemplate`](https://gohugo.io/functions/resources/executeastemplate/)
:   由模板创建的资源：用给定上下文解析并执行该模板。

[`resources.Fingerprint`](https://gohugo.io/functions/resources/fingerprint/)
:   返回带指纹的资源，其指纹由对给定资源内容做加密哈希生成。

[`resources.FromString`](https://gohugo.io/functions/resources/fromstring/)
:   由字符串创建的资源。

[`resources.Get`](https://gohugo.io/functions/resources/get/)
:   返回给定路径的全局资源；未找到时返回 nil。

[`resources.GetMatch`](https://gohugo.io/functions/resources/getmatch/)
:   返回匹配给定 glob 模式的路径中第一个全局资源；未找到时返回 nil。

[`resources.GetRemote`](https://gohugo.io/functions/resources/getremote/)
:   返回给定 URL 的远程资源；未找到时返回 nil。

[`resources.Match`](https://gohugo.io/functions/resources/match/)
:   返回匹配给定 glob 模式的路径中的全局资源集合；未找到时返回 nil。

[`resources.Minify`](https://gohugo.io/functions/resources/minify/)
:   返回给定资源的压缩版本。

[`resources.PostProcess`](https://gohugo.io/functions/resources/postprocess/)
:   返回一个在构建后处理的资源。

[`resources.Publish`](https://gohugo.io/functions/resources/publish/)
:   发布给定资源后返回它。

## safe

用这些函数把来自可信来源的值在给定上下文中声明为 safe。

[`safe.CSS`](https://gohugo.io/functions/safe/css/)
:   返回声明为 safe CSS 的给定字符串。

[`safe.HTML`](https://gohugo.io/functions/safe/html/)
:   返回声明为 safe HTML 的给定字符串。

[`safe.HTMLAttr`](https://gohugo.io/functions/safe/htmlattr/)
:   返回声明为 safe HTML 属性的给定键值对。

[`safe.JS`](https://gohugo.io/functions/safe/js/)
:   返回声明为 safe JavaScript 表达式的给定字符串。

[`safe.JSStr`](https://gohugo.io/functions/safe/jsstr/)
:   返回声明为 safe JavaScript 字符串的给定字符串。

[`safe.URL`](https://gohugo.io/functions/safe/url/)
:   返回声明为 safe URL 或 URL 子串的给定字符串。

## strings

用这些函数处理字符串。

[`strings.Chomp`](https://gohugo.io/functions/strings/chomp/)
:   返回给定字符串，移除所有末尾换行符和回车符。

[`strings.Contains`](https://gohugo.io/functions/strings/contains/)
:   报告给定字符串是否包含给定子串。

[`strings.ContainsAny`](https://gohugo.io/functions/strings/containsany/)
:   报告给定字符串是否包含给定字符集中的任意字符。

[`strings.ContainsNonSpace`](https://gohugo.io/functions/strings/containsnonspace/)
:   报告给定字符串是否包含 Unicode 定义的非空格字符。

[`strings.Count`](https://gohugo.io/functions/strings/count/)
:   返回给定字符串中给定子串的非重叠出现次数。

[`strings.CountRunes`](https://gohugo.io/functions/strings/countrunes/)
:   返回给定字符串的 rune 数量，不含空白和 HTML 标签。

[`strings.CountWords`](https://gohugo.io/functions/strings/countwords/)
:   返回给定字符串的单词数，不含 HTML 标签。

[`strings.Diff`](https://gohugo.io/functions/strings/diff/)
:   以统一 diff 格式返回两段给定文本的锚定差异。

[`strings.FindRE`](https://gohugo.io/functions/strings/findre/)
:   返回匹配该正则表达式的字符串切片。

[`strings.FindRESubmatch`](https://gohugo.io/functions/strings/findresubmatch/)
:   返回该正则表达式及其子表达式的所有连续匹配组成的切片。

[`strings.FirstLower`](https://gohugo.io/functions/strings/firstlower/)
:   返回给定字符串，并把首字符转为小写。

[`strings.FirstUpper`](https://gohugo.io/functions/strings/firstupper/)
:   返回给定字符串，并把首字符转为大写。

[`strings.HasPrefix`](https://gohugo.io/functions/strings/hasprefix/)
:   报告给定字符串是否以给定前缀开头。

[`strings.HasSuffix`](https://gohugo.io/functions/strings/hassuffix/)
:   报告给定字符串是否以给定后缀结尾。

[`strings.Repeat`](https://gohugo.io/functions/strings/repeat/)
:   返回把给定字符串重复给定次数后的结果。

[`strings.Replace`](https://gohugo.io/functions/strings/replace/)
:   返回给定字符串，把所有 OLD 替换为 NEW。

[`strings.ReplacePairs`](https://gohugo.io/functions/strings/replacepairs/)
:   用「旧值/新值」对切片在一次遍历中完成多处替换后返回的字符串。

[`strings.ReplaceRE`](https://gohugo.io/functions/strings/replacere/)
:   返回给定字符串，把正则表达式的所有匹配替换为指定替换模式。

[`strings.RuneCount`](https://gohugo.io/functions/strings/runecount/)
:   返回给定字符串的 rune 数量，含空白和 HTML 标签。

[`strings.SliceString`](https://gohugo.io/functions/strings/slicestring/)
:   返回给定字符串的子串，从起始位置开始，到结束位置之前为止。

[`strings.Split`](https://gohugo.io/functions/strings/split/)
:   按分隔符拆分给定字符串后返回的字符串切片。

[`strings.Substr`](https://gohugo.io/functions/strings/substr/)
:   返回给定字符串的子串，从起始位置开始，长度为给定值。

[`strings.Title`](https://gohugo.io/functions/strings/title/)
:   返回转换为标题大小写的给定字符串。

[`strings.ToLower`](https://gohugo.io/functions/strings/tolower/)
:   返回把所有字符转为小写后的给定字符串。

[`strings.ToUpper`](https://gohugo.io/functions/strings/toupper/)
:   返回把所有字符转为大写后的给定字符串。

[`strings.Trim`](https://gohugo.io/functions/strings/trim/)
:   返回给定字符串，移除 cutset 中指定的首尾字符。

[`strings.TrimLeft`](https://gohugo.io/functions/strings/trimleft/)
:   返回给定字符串，移除 cutset 中指定的开头字符。

[`strings.TrimPrefix`](https://gohugo.io/functions/strings/trimprefix/)
:   返回给定字符串，从开头移除指定前缀。

[`strings.TrimRight`](https://gohugo.io/functions/strings/trimright/)
:   返回给定字符串，移除 cutset 中指定的结尾字符。

[`strings.TrimSpace`](https://gohugo.io/functions/strings/trimspace/)
:   返回给定字符串，移除 Unicode 定义的首尾空白。

[`strings.TrimSuffix`](https://gohugo.io/functions/strings/trimsuffix/)
:   返回给定字符串，从末尾移除指定后缀。

[`strings.Truncate`](https://gohugo.io/functions/strings/truncate/)
:   返回给定字符串，在单词边界处截断到最大长度，且不留下未闭合的 HTML 标签。

## templates

用这些函数检查模板并控制模板执行。

[`templates.Current`](https://gohugo.io/functions/templates/current/)
:   返回当前正在执行的模板信息。

[`templates.Defer`](https://gohugo.io/functions/templates/defer/)
:   把模板执行推迟到所有站点和输出格式渲染完毕之后。

[`templates.Exists`](https://gohugo.io/functions/templates/exists/)
:   报告相对于 layouts 目录的给定路径下是否存在模板文件。

[`templates.Inner`](https://gohugo.io/functions/templates/inner/)
:   用给定上下文执行由 partial 装饰器调用所包裹的模板块，并返回其结果。

## time

用这些函数处理时间值。

[`time.AsTime`](https://gohugo.io/functions/time/astime/)
:   把给定日期/时间作为 time.Time 值返回。

[`time.Duration`](https://gohugo.io/functions/time/duration/)
:   用给定时间单位和数字返回 time.Duration 值。

[`time.Format`](https://gohugo.io/functions/time/format/)
:   把给定日期/时间作为格式化并本地化的字符串返回。

[`time.In`](https://gohugo.io/functions/time/in/)
:   返回给定日期/时间在指定 IANA 时区中的表示。

[`time.Now`](https://gohugo.io/functions/time/now/)
:   返回当前本地时间。

[`time.ParseDuration`](https://gohugo.io/functions/time/parseduration/)
:   解析给定时长字符串后返回 time.Duration 值。

## transform

用这些函数把值从一种格式转换为另一种。

[`transform.CanHighlight`](https://gohugo.io/functions/transform/canhighlight/)
:   报告给定语言是否支持语法高亮。

[`transform.Emojify`](https://gohugo.io/functions/transform/emojify/)
:   返回给定输入，把 emoji 短代码替换为对应 emoji 字符。

[`transform.Highlight`](https://gohugo.io/functions/transform/highlight/)
:   返回用语法高亮器渲染后的给定代码。

[`transform.HighlightCodeBlock`](https://gohugo.io/functions/transform/highlightcodeblock/)
:   返回在代码块渲染钩子的上下文中收到的高亮代码。

[`transform.HTMLEscape`](https://gohugo.io/functions/transform/htmlescape/)
:   返回给定字符串，把特殊字符替换为 HTML 实体以完成转义。

[`transform.HTMLToMarkdown`](https://gohugo.io/functions/transform/htmltomarkdown/)
:   返回转换为 Markdown 的给定 HTML。

[`transform.HTMLUnescape`](https://gohugo.io/functions/transform/htmlunescape/)
:   返回给定字符串，把每个 HTML 实体替换为对应字符。

[`transform.Markdownify`](https://gohugo.io/functions/transform/markdownify/)
:   返回渲染为 HTML 的给定 Markdown。

[`transform.Plainify`](https://gohugo.io/functions/transform/plainify/)
:   返回移除所有 HTML 标签后的给定输入。

[`transform.PortableText`](https://gohugo.io/functions/transform/portabletext/)
:   返回转换为 Markdown 的给定 Portable Text。

[`transform.Remarshal`](https://gohugo.io/functions/transform/remarshal/)
:   以指定格式返回序列化数据字符串：把序列化数据字符串或映射序列化而来。

[`transform.ToMath`](https://gohugo.io/functions/transform/tomath/)
:   返回用 LaTeX 语言编写的给定数学标记渲染成的 HTML。

[`transform.Unmarshal`](https://gohugo.io/functions/transform/unmarshal/)
:   返回从 CSV、JSON、TOML、YAML 或 XML 格式的序列化数据中解析出的映射或切片。

[`transform.XMLEscape`](https://gohugo.io/functions/transform/xmlescape/)
:   返回给定字符串：先移除不允许的字符，再把结果转义为对应的 XML 形式。

## urls

用这些函数处理 URL。

[`urls.AbsLangURL`](https://gohugo.io/functions/urls/abslangurl/)
:   返回带语言前缀（若有）的绝对 URL。

[`urls.AbsURL`](https://gohugo.io/functions/urls/absurl/)
:   返回绝对 URL。

[`urls.Anchorize`](https://gohugo.io/functions/urls/anchorize/)
:   返回经净化、可用于 HTML id 属性的给定字符串。

[`urls.JoinPath`](https://gohugo.io/functions/urls/joinpath/)
:   返回把给定元素拼接、并解析所有指向当前或父目录的引用后得到的 URL。

[`urls.Parse`](https://gohugo.io/functions/urls/parse/)
:   返回从给定 URL 解析出的 URL 结构。

[`urls.PathEscape`](https://gohugo.io/functions/urls/pathescape/)
:   返回给定字符串：对特殊字符和保留分隔符做百分号编码，使其可安全用作 URL 路径中的一段。

[`urls.PathUnescape`](https://gohugo.io/functions/urls/pathunescape/)
:   返回给定字符串，把所有百分号编码序列替换为对应的未转义字符。

[`urls.Ref`](https://gohugo.io/functions/urls/ref/)
:   返回具有给定逻辑路径的页面的绝对 URL。

[`urls.RelLangURL`](https://gohugo.io/functions/urls/rellangurl/)
:   返回带语言前缀（若有）的相对 URL。

[`urls.RelRef`](https://gohugo.io/functions/urls/relref/)
:   返回具有给定逻辑路径的页面的相对 URL。

[`urls.RelURL`](https://gohugo.io/functions/urls/relurl/)
:   返回相对 URL。

[`urls.URLize`](https://gohugo.io/functions/urls/urlize/)
:   返回经净化、可用于 URL 的给定字符串。
