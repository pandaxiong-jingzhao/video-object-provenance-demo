# 未归位原件检索｜从视频里找出还没放回的原物

[播放组会演示](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/)　[查看 16 道实拍题](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#cases)　[逐件回放洗碗机待找名单](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#kitchen)　[下载离线演示包](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/offline.zip)

## 01　背景与任务定义｜只给设备，让系统找出未归位原件

维修或整理结束时，“同类零件数量够了”不等于“原来那件已经回来”。新轮胎可以装上车，旧轮仍留在地上；同型号仪器可以放回箱子，带编号或校准记录的原件却可能还在外面。只问“画面里有没有轮胎”或“盒里有几件”回答不了原件去了哪里。

**研究问题**　给定要清点的设备、相关录像和截止时刻，系统能不能自己找出所有从这台设备取出、但截至该时刻还没有回来的原件，并给出能核对判断的录像证据？用户只需指出要查哪台设备，不必先说出漏了什么或有几件。

| 输入 | 输出 |
| --- | --- |
| 要检查的设备或容器参考图；一段或多段维修录像；起止时间或截止时刻；例如“找出还没装回的原件”这样的请求 | 一份待找名单。每件原物附上它离开设备的片段和之后最后一次可核对的移动片段；若身份依据不足，标为“待核实”。若原件全部回来，明确返回“没有待找原件”，不返回拆卸片段。 |

这里做的是**视频检索任务**：从很多录像时间段里，找出和“哪些原件还没回来”这个问题有关的片段。一个片段是否该返回，要看后面有没有同一件原物回来；证据不足时不能把猜测写成已归还。

| 论文带来的启发 | 用在这个问题里的想法 |
| --- | --- |
| [DeepImageSearch](https://arxiv.org/abs/2602.10809) | 一张图片是否和问题有关，要结合它在视觉记录中的前后文判断。这里，一段“拆下零件”的录像是不是仍该返回，要结合后来有没有同一件回来判断。 |
| [VHop](https://arxiv.org/abs/2609.38743) | 检索可以分几步完成，前一步找到的线索可用于下一步搜索。这里先找取出片段，再查疑似放回片段；身份对不上时，回到原位置补查。当前先导验证只做了局部回查，没有复现 VHop 智能体。 |

和只给定一个物体、要求跟踪它的位置的任务相比，这里从“设备”开始，物品身份和待找数量都未知；系统需要返回完整名单、每件的证据，并允许名单为空或逐件待核实。拆装跟踪、跨视频身份关联、视频检索和答案撤回已有相关研究，完整可靠的跟踪加查询也可能解出本题。因此研究差异要通过同条件对比来检验，不能仅凭任务描述宣称无人做过。

## 02　研究起点｜为什么把小车“找一只轮子”扩展为“清点全部原件”

上次的问题是：给出一只已经拆下来的玩具车轮，往前找它原来属于哪个位置。这是一个有价值的**单件身份追溯**子问题。

![Assembly101 同一次录制的两个视角。左图为查询轮，右图为四个候选](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/toy.jpg)

[左图的 Q](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-overhead~20) 最像[右图桌上的 A](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-side~2)。即使假设桌上两只没有互换，位置线索也只能排除 A、B，车上的 C、D 仍无法区分，不能可靠地给出唯一来源。样例还是同次录制的两个同步机位，没有显示原轮后来装回的全过程。

这不是因为“找轮子”没有价值，也不是把这项能力丢掉。它仍是判断一个原件从哪里来、后来是否回来所需的基础能力。只是单独追一只已知轮子，问题范围窄，而且和已有的跨视角追踪、拆装跟踪及身份关联研究相邻。下一步把目标扩成更实际的一问：**只指定整辆车，系统能不能找出所有拆下后还没装回的原件？** 轮子身份追溯保留为其中一个子问题。

## 03　真实换胎录像｜新轮已经装好，原轮仍在地上

![OmniST 换胎录像。橙框 A 是拆下的原轮，蓝框 B 是后来装上的另一只](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/wheel.jpg)

| 录像中的动作 | 作者标注 | 画面中的位置 |
| --- | --- | --- |
| [拆下原轮](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-wheel~50) | 第 50–99 帧，5 号轮 | 左图双手之间的橙框 A |
| [装上另一只轮子](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-wheel~230) | 第 230–295 帧，4 号轮 | 右图车轴处的蓝框 B，左下角仍是 A |

[暂停在第 295 帧](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-wheel~295)。换胎很正常，但旧轮要送检，仍得找出 A。按编号借还的仪器也有同样的需求。

## 04　任务输出示例｜未归位原件名单和对应视频证据

本文中说的“清单”就是“待找原件名单”。它不是设备的全部零件，也不是视频里出现过的所有东西，只列一件事：**在用户指定的设备和截止时刻，哪些原来的零件已经拿出来、但同一件还没有回到这台设备。** 一件、多件都可能在名单里，也可能一件都没有。名单里的每一项代表一件原物，并附上它被拿出来时的录像，方便人找到它。

![手表第 229 帧。桌上两截深色表带还没装回，手中是换了浅色表带的手表](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/watch-end.jpg)

例如[暂停在手表第 229 帧](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case12~229)，两截深色原表带还在桌上，因此要返回[第一截表带拆下的录像](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case12~17)和[第二截表带拆下的录像](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case12~90)。这两段视频就是系统找到两截原表带后给出的证据。

**“清单为空”或“没有待找原件”**表示题目里要查的原件都已经回到指定设备，所以不需要再找，也没有拆卸片段要返回。这不是录像为空、没有画面或程序没作答，而是一个明确结论。比如[第 02 题：两只原耳机都已回到盒子](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case02)。

**归还的判断**只有同一件零件回到指定设备，才算归还。外形一样的新零件不能抵消旧零件。

**完整任务的输入和输出**　输入是一段录像、要检查的设备和清点的起止时刻。输出是还没回去的原件名单；名单每一项附有“原件被拿出的录像”和“它最后一次被看到移动的录像”，让人既知道要找谁，也知道从哪段录像开始找。当前 16 题的先导实验范围更窄：录像里的取出和装入动作、小图已经整理好，程序只判断哪些取出物还没回去，并返回对应的取出片段。它没有从整段长录像里自动找动作，也没有完整评估最后去向；这些仍是后续要做的部分。

## 05　原件核验｜回看桌面，纠正原耳机已归还的误判

![第 85 帧，橙框原耳机 A 在桌面；第 110 帧，蓝框另一只耳机 B 在手里](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/ear.jpg)

[第 85 帧先看 A](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-earbuds~85)，这是原来从盒里取出的耳机。到[第 110 帧再看桌面和手](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-earbuds~110)，桌上的 A 仍在，手里的 B 正准备放进盒子。

只比外观时，程序错把 B 当成 A，于是回答“没有还没放回的原件”，漏掉了 A 的拆卸录像。回看桌面，看到 A 仍在，才能纠正这个判断。正确答案要返回[A 被取出的视频](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-earbuds~50)。如果桌面被遮挡，正确做法是说“证据不够，暂时无法判断”。

## 06　未归位原件检索的评分标准与实测成绩

用 OmniST 的 16 段实拍录像出 16 道题。10 道还有原件在外，6 道原件已全部放回。程序已拿到取出和装入的动作片段及物品小图。这轮只评能否从中选对还没放回的原件对应的取出片段，未考查自动定位动作、追查最后去向或判断证据是否充足。

**一段录像算一题，满分 1 分。** 在最后一次指定的装入动作结束时，用数据集的物品编号核对哪些原件还没放回。程序要选出这些原件各自被取走的片段。全部选对得 1 分，漏选、多选、认错都得 0 分。原件全部放回时，选零段得 1 分。

![从上到下看手表、耳机盒和卷笔刀的拆装动作。橙框是取出，蓝框是装入](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/examples.jpg)

从左往右看，橙框是取出，蓝框是装入。编号相同表示同一件。[手表](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case12)要选两段深色表带的拆卸录像，[耳机盒甲](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case02)两只都回来了，正确答案是零段。[卷笔刀](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case04)只需选圆环。只报碎屑盒虽然数量对了，仍得 0 分。

### 先看整题得分，再看两种误报

- **主指标 · 整题完全正确率（Exact Match）↑**　答对的题数 ÷ 全部 16 题。越高越好，表示有多少次能把该找的物品一次报全、报准。
- **误报已齐率 ↓**　在确实还缺原件的 10 题中，程序却说“都回来了”的题数 ÷ 10。越低越好，避免让人过早停止寻找。
- **误报缺件率 ↓**　在确实已经收齐的 6 题中，程序却说“还有东西要找”的题数 ÷ 6。越低越好，避免让人白找。

| 办法 | 整题完全正确率 ↑ | 误报已齐率 ↓ | 误报缺件率 ↓ | 知道缺件，选错物品 ↓ |
| --- | --- | --- | --- | --- |
| 按时间顺序配对（先拆先回） | 6/16（37.5%） | 9/10（90%） | 0/6（0%） | 1 题 |
| 只比物品外观 | 8/16（50%） | 1/10（10%） | 5/6（83.33%） | 2 题 |
| 比外观后再看原位置 | 9/16（56.25%） | 0/10（0%） | 5/6（83.33%） | 2 题 |
| 比较颜色后回看原位置 | 11/16（68.75%） | 0/10（0%） | 3/6（50%） | 2 题 |

最后一列是另一种错题数。程序知道还有东西没放回，但报错了物品、报多了或报少了。四列的**题数**合计 16。前三列百分比的分母分别是 16、10、6，不能相加。

**以“比外观后再看原位置”为例。** 10 道有东西要找的题，8 道全对，[卷笔刀](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case04)多报了碎屑盒，[积木人偶](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case09)漏掉了原来的头部。6 道已经收齐的题，只答对[耳机盒乙](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case08)这 1 道。所以一共答对 **8 ＋ 1 ＝ 9 题，9/16 ＝ 56.25%**。0/10 只说明程序没有把缺件说成收齐，仍可能漏掉其中一件。

**比较结果。** 先拆先回只按顺序猜。只比外观用 CLIP 图像模型选出长得最像且达到门槛的物品。再看原位置能检查原物是否仍在外面。这一步只改对了[换耳机](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case03)一题，整题完全正确率从 50% 提高到 56.25%（增加 6.25 个百分点），但已收齐的 6 题仍有 5 题让人白找。

**这批题上得分最高的图像方法**用小图里各种颜色的占比来配对，再回看原位置。它答对 11/16（68.75%），比外观加复查多答对[第 02 题](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case02)和[第 14 题](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case14)。**多得的两分都来自减少误报。** 真正缺件的 10 题，两种方法都答对 8 题，都在卷笔刀上多报，在积木人偶上漏报。完整结果见备查二。这批题没有设合格线，也还没有用独立录像检验。

[切换四种办法，查看每一题的得分和错因](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#results)　[查看 16 道实拍题及标准答案](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#cases)

## 07　动态清点示例｜六件原物逐步放回，名单从 6 件变成 0 件

这段厨房录像单独演示“待找原件名单”会怎样随时间变化。从 05:32 开始，只核对**从洗碗机拿出的六件原物**。每拿出一件，就把它记为还要找；只有同一件回到洗碗机，才把它从待找名单中删去。

![HD-EPIC 实拍：白碗放回，右手拿白色绿边砧板，黑柄咖啡壶进入下层](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/kitchen.jpg)

依次看[07:31 两只碗放回](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-return-bowls~451)、[08:08 砧板放回](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-return-board~488)、[08:27 最后三件归位](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-return-jug~507)。下面的表里，“还没回到洗碗机的原物”就是当时还要找的东西。

| 暂停时刻 | 刚才发生的事 | 还没回到洗碗机的原物 |
| --- | --- | --- |
| 07:30 | 从洗碗机拿出 6 件 | 白碗、刨丝器、大碗、咖啡壶、小碗、砧板 |
| 07:37 | 白碗、小碗回到机器，剩 4 件 | 刨丝器、大碗、咖啡壶、砧板 |
| 08:26 | 原砧板回到机器，剩 3 件 | 刨丝器、大碗、咖啡壶 |
| 08:43 | 刨丝器、大碗和咖啡壶也回到机器 | 没有；六件原物都已放回 |

![四个时刻的待找原件名单。橙色表示还没回到洗碗机，绿色表示已经回去](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/checklist.gif)

奶锅是从灶台拿进来的，不是从这台洗碗机拿出去的六件之一，所以不能用它抵消其中任何一件。砧板在洗碗机里面挪位置也不代表它又被拿出或放回。

对照[07:30 的砧板拆卸片段](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-take-board~413)和[08:26 的清点时刻](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-return-jug~506)。07:30 砧板尚未归还，搜索结果应包含它被拿出的录像。到 08:26，它已回到洗碗机，搜索结果应删去这段。这说明同一段视频在不同截止时刻，正确答案可能改变。

这项厨房演示根据 HD-EPIC 已有的物品移动标注整理。它不属于 OmniST 的 16 道实验题，也没有拿来算上面的 9/16。


## 08　研究差异与价值｜固定动作条件，检验系统是否认出了原件

[DeepImageSearch](https://arxiv.org/abs/2602.10809) 研究从个人视觉历史中找相关图片，[VHop](https://arxiv.org/abs/2609.38743) 研究怎样把视觉搜索拆成连续步骤。它们分别启发“判断片段是否仍相关”和“先找线索、再继续检索”。本任务要检验的具体问题是：用户只指定一台设备时，系统能否自己发现未知数量的未归位原件，并为每件返回取出与后续去向证据；原件身份依据被推翻时，能否只更新受影响的条目。

研究价值在于把“看起来补齐了”与“原来的东西确实回来了”分开，并把结果做成可逐项核查的录像证据。为判断这是不是独立且值得研究的检索细分方向，下一步会制作动作次数、路径和设备尽量相同、只改变“放回原件还是同款替代品”的成对录像题；让题目同时包含全归还、部分归还、同类替换与没有待找物品。比较完整跟踪后查询和按需检索，分别计整份名单、逐件证据、误报已齐、误报缺件、证据不足时的待核实比例，以及查看的帧数。当前 16 段实拍是任务可行性先导检查，不是完整基准，也不足以单独证明全球首创。

## 备查一｜洗碗机里六件原物的取出、去向和归还时间

原片编号 P03-20240216-205923，全长约 24 分 23 秒。下面只看从 05:32 到 08:43 的清点。每行从左往右读，点时间可看相应动作。台面编号用于区分厨房里的不同位置。

**一张简单表格的例子。** 最左边记录某时刻的状态，中间写刚发生了什么，最右边写还没回来的原件。最右边写“没有”表示这六件都已回到洗碗机，不再需要找。

| 从洗碗机取出的原物 | 取出片段 | 放到了哪儿 | 同一件放回片段 |
| --- | --- | --- | --- |
| 白碗 | [05:36–05:44](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-take-bowls~336) | 台面 1 | [07:32–07:35](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-return-bowls~452) |
| 刨丝器 | [05:38–05:44](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-take-bowls~338) | 台面 2 | [08:31–08:33](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-return-jug~511) |
| 大碗 | [05:44–05:48](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-take-bowls~344) | 台面 3 | [08:27–08:37](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-return-jug~507) |
| 咖啡壶 | [06:22–06:29](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-take-jug~382) | 台面 1 | [08:33–08:43](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-return-jug~513) |
| 小碗 | [06:30–06:36](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-take-jug~390) | 台面 1 | [07:34–07:37](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-return-bowls~454) |
| 砧板 | [06:53–07:01](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-take-board~413) | 台面 2 | [08:08–08:15](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-return-board~488) |

**以砧板为例**　砧板从洗碗机拿到台面后，就成为要找回的原件。放回完成后才从名单里删去。[08:19 的再次挪动](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-adjust-board~499)全程在机内，名单不变。[约 06:40 放入的奶锅](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-take-jug~397)从灶台过来，不属于这六件。

**时间的读法**　表中向外取整到整秒，方便定位。实际按动作结束时间更新。最后三件动作有重叠，刨丝器约 08:32.7 放好，大碗约 08:36.0 放好，咖啡壶约 08:42.7 放好。因此 08:43 没有要找的原件。

## 备查二｜16 道实拍题的标准答案、评分规则和逐项比较

### 16 道实拍题的构造方法

从 OmniST 先前选出的录像中，抽出 16 段。每段只指定一个设备，再核对事先选定的部件。例如[第 12 题手表](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case12)拆下两截深色表带，换上浅色表带，暂停在第 229 帧时原表带还留在桌上。正确答案是两截原表带对应的两段拆卸视频。

程序收到各个取出和装入动作的时间及小图，并选择尚未归还的取出片段。作者的物体编号只用来制作正确答案和评分，程序看不到。

### 每题实拍图的阅读方法

| 图上标记 | 代表什么 |
| --- | --- |
| 橙色框 | 从指定设备拆下或拿出的物品 |
| 蓝色框 | 后来装入设备的物品 |
| 动作帧 | 动作实际发生的起止范围 |
| 图帧 | 为了看清物品，额外选出的一张录像画面 |
| 物体编号 | 同一段录像中作者标注的物品身份。编号相同才是同一件，只用于核对答案 |

图帧可能拍在动作进行中，动作帧才代表整段动作时间。点击题名看标框图，点击物品名称播放取出或装入动作。

### 16 道题的正确答案

| 题号与实拍图 | 先取出（点开录像） | 再装入（点开录像） | 应该返回的取出片段 |
| --- | --- | --- | --- |
| [01 筋膜枪](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case01) | [原球头 1号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case01~17) | [另一球头 3号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case01~59) | 原球头（17–20 帧） |
| [02 耳机盒甲](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case02) | [耳机甲 4号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case02~48)、[耳机乙 3号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case02~93) | [耳机甲 4号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case02~156)、[耳机乙 3号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case02~183) | 无待找原件（指定部件都已回到设备；不返回取出片段） |
| [03 换耳机](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case03) | [原耳机 1号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-earbuds~50) | [另一耳机 2号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-earbuds~110) | 原耳机（50–74 帧） |
| [04 电动卷笔刀](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case04) | [圆环 1号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case04~12)、[碎屑盒 2号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case04~69) | [碎屑盒 2号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case04~153) | 圆环（12–28 帧） |
| [05 摇摇杯](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case05) | [吸管 3号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case05~11)、[杯盖 4号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case05~47) | [杯盖 4号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case05~136)、[吸管 3号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case05~196) | 无待找原件（指定部件都已回到设备；不返回取出片段） |
| [06 蓝色记号笔](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case06) | [蓝笔帽 1号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case06~45) | [黑笔帽 4号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case06~261) | 蓝笔帽（45–57 帧） |
| [07 电动牙刷](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case07) | [原刷头 4号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case07~43) | [另一刷头 1号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case07~120) | 原刷头（43–48 帧） |
| [08 耳机盒乙](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case08) | [耳机甲 3号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case08~38)、[耳机乙 4号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case08~72) | [耳机乙 4号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case08~136)、[耳机甲 3号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case08~171) | 无待找原件（指定部件都已回到设备；不返回取出片段） |
| [09 积木人偶](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case09) | [蓝色外套 4号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case09~96)、[黄色头部 7号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case09~121) | [另一头部 3号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case09~188)、[黄色外套 2号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case09~226) | 蓝色外套（96–104 帧）、黄色头部（121–135 帧） |
| [10 蛋白粉罐](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case10) | [罐盖 3号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case10~8)、[量勺 4号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case10~63) | [量勺 4号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case10~188)、[罐盖 3号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case10~216) | 无待找原件（指定部件都已回到设备；不返回取出片段） |
| [11 手机](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case11) | [原手机壳 2号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case11~100) | [另一手机壳 3号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case11~405) | 原手机壳（100–124 帧） |
| [12 手表](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case12) | [深色带甲 3号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case12~17)、[深色带乙 4号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case12~90) | [浅色带甲 2号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case12~155)、[浅色带乙 1号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case12~208) | 深色带甲（17–37 帧）、深色带乙（90–96 帧） |
| [13 眼镜盒](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case13) | [原太阳镜 2号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case13~60) | [另一太阳镜 3号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case13~306) | 原太阳镜（60–68 帧） |
| [14 耳机盒丙](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case14) | [左耳机 2号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case14~72)、[右耳机 1号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case14~133) | [右耳机 1号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case14~188)、[左耳机 2号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case14~241) | 无待找原件（指定部件都已回到设备；不返回取出片段） |
| [15 黑笔](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case15) | [原笔芯 2号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case15~138) | [另一笔芯 3号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case15~171) | 原笔芯（138–143 帧） |
| [16 遥控器](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case16) | [电池盖 2号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case16~20)、[电池 1号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case16~63) | [电池 1号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case16~136)、[电池盖 2号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case16~178) | 无待找原件（指定部件都已回到设备；不返回取出片段） |

“没有待找原件”表示这道题里核对的部件全部回到指定设备，所以不返回拆卸视频。该返回的取出录像一个不少、不该返回的一个没有，才算答对。

### 从标准答案到每题的 1 分或 0 分

这套评分由我们为先导实验设计。OmniST 提供视频和物品编号。评分时把每件未归位原件对应到一个取出片段，比较程序和标准答案选了哪几段。无需给片段排名，选中的片段必须完全一致。

| 标准答案 | 程序实际选了什么 | 归类与得分 |
| --- | --- | --- |
| [12 手表](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case12)应找两截深色原表带 | 外观加复查选了第 17–37 帧和第 90–96 帧 | 整题正确，1 分 |
| [08 耳机盒乙](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case08)两只都已放回 | 外观加复查返回零段 | 整题正确，1 分 |
| [03 换耳机](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case03)应找原耳机 | 只比外观返回零段 | 误报已齐，0 分 |
| [02 耳机盒甲](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case02)两只都已放回 | 外观加复查仍报两只 | 误报缺件，0 分 |
| [04 卷笔刀](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case04)应找圆环 | 按先后顺序只报碎屑盒，外观加复查报了圆环和碎屑盒 | 前者找错，后者多报。两种办法各得 0 分 |
| [09 积木人偶](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case09)应找蓝色外套和原头部 | 外观加复查只报外套 | 漏了一件，0 分 |

最后两行都属于“双方都列了物品但名单不符”。每题只算一次。卷笔刀选错物品时，虽同时漏了圆环、多报了碎屑盒，仍只算一道错题。

### 按整题计分的三个指标

- **主指标 · 整题完全正确率（Exact Match）↑**　答对的题数 ÷ 全部 16 题。越高越好，表示有多少次能把该找的物品一次报全、报准。
- **误报已齐率 ↓**　在确实还缺原件的 10 题中，程序却说“都回来了”的题数 ÷ 10。越低越好，避免让人过早停止寻找。
- **误报缺件率 ↓**　在确实已经收齐的 6 题中，程序却说“还有东西要找”的题数 ÷ 6。越低越好，避免让人白找。

正好全对的题数，加上误报已齐、误报缺件、双方都列了物品但名单不符的题数，等于 16。以外观加复查为例，9 ＋ 0 ＋ 5 ＋ 2 ＝ 16。后面三类都得 0 分，分开统计是为了看清程序会让人停止寻找、白找，还是找错了东西。

这轮已给出候选片段，程序只从中挑选，没有对候选排序，也没有预测起止帧。只看排名第一的片段，无法评价手表题的两截表带是否都找到了，或耳机盒题该不该返回零段。


### 四种判断办法分别用了哪些线索

四种办法都做同一批题。先比较顺序、外观、外观加复查，再加入本次得分最高的图像方法，核对它在哪些题上有改善。

| 对照办法 | 每题具体怎么做 | 想检查什么 |
| --- | --- | --- |
| 按时间顺序配对（先拆先回） | 每装入一件，就假设最早拆下的那件已回来。不检查零件身份和结构。 | 把同一条顺序规则用在所有设备上，测出只看时间能猜对多少。 |
| 只比物品外观 | 用预训练的 CLIP 图片模型比较取出物和装入物的小图。对每次装入，挑目前未配对的取出物里最像的一件；相似度达到门槛才认作同一件。 | 看起来相像，能不能说明就是同一件？ |
| 比外观后再看原位置 | 先按外观配对，再查看放入时原物所在位置附近的画面。如果还能看到原物，就取消这次配对。 | 检查原物是否仍在外面，发现换入同款替代品的情况。 |
| 比较颜色后回看原位置 | 把外观配对换成比较两张小图里各颜色所占的比例，保留相同的原处复查步骤。 | 检查用更简单的颜色信息配对，结果会有什么变化。 |

这四种办法由我们为先导实验设计，用来逐项检查不同线索的作用。OmniST 提供原始素材与标注。尤其是“先拆先回”只代表时间顺序猜测，不代表真实装配规则。真正的强对照还要加入完整视频跟踪和近期视频模型。

**配对和复查步骤。** 第一种只按时间删最早取出的原件，装入的小图和它的身份都不检查，也没有编码卷笔刀或其他物品的装配结构。第二种按每次装入的时间，在尚未配对的取出小图中选 CLIP 相似度最高的一张；分数没到门槛，就不算归还。门槛用其他录像上的标注试出来，目标录像本身不参加门槛选择。第三种在第二种的基础上，用灰度小图检查原位置周围 12 像素范围；找到相似度超过 0.80 的原物图块，就撤销对应的归还判断。第四种只改变配对时比较的图像信息。原位置检查是在看到耳机错例后才加进去的，容易受遮挡、镜头移动和背景相似影响，所以这些结果只能作探索。

**卷笔刀的真实装配顺序。** [第 12 帧开始拆圆环](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case04~12)，[第 69 帧开始拆碎屑盒](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case04~69)，[第 153 帧开始装回碎屑盒](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case04~153)。[第 203 帧清点](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case04~203)时圆环还在机器左侧。先拆先回会把两件认反。有些零件需要按拆卸的反序装回，这条简化规则只用于对照。

### 同一批 16 题的全部九种对照

| 办法 | 整题完全正确率 ↑ | 误报已齐率 ↓ | 误报缺件率 ↓ | 知道缺件，选错物品 ↓ |
| --- | --- | --- | --- | --- |
| 按时间顺序配对（先拆先回） | 6/16（37.5%） | 9/10（90%） | 0/6（0%） | 1 题 |
| 只比物品外观 | 8/16（50%） | 1/10（10%） | 5/6（83.33%） | 2 题 |
| 比外观后再看原位置 | 9/16（56.25%） | 0/10（0%） | 5/6（83.33%） | 2 题 |
| 比较颜色后回看原位置 | 11/16（68.75%） | 0/10（0%） | 3/6（50%） | 2 题 |
| 把拆下的物品都报为未归还 | 9/16（56.25%） | 0/10（0%） | 6/6（100%） | 1 题 |
| 一律回答所有物品都已归还 | 6/16（37.5%） | 10/10（100%） | 0/6（0%） | 0 题 |
| 只比物品在画面的位置 | 7/16（43.75%） | 4/10（40%） | 3/6（50%） | 2 题 |
| 比较位置后回看原位置 | 7/16（43.75%） | 4/10（40%） | 3/6（50%） | 2 题 |
| 只比物品小图的颜色 | 10/16（62.5%） | 1/10（10%） | 3/6（50%） | 2 题 |

位置方法比较物品框中心的距离，颜色方法比较小图中各颜色所占的比例。加复查时都用同一条规则，检查原件是否仍在原位置。图像方法中，颜色加复查的整题得分最高，仍错了 5 题，其中 3 题误报缺件，另 2 题列错物品。

**单看一个数字容易误判。** 一律说“全部在外”和“外观加复查”都对了 9/16。前者在 6 道已收齐的题上全错，后者答对 1 道，却漏掉了积木人偶的头部。比较时先看整题完全正确率，再看两种误报和具体错题。两种错误的代价取决于使用情境，本轮没有给它们另加权重或设定合格线。

### 补充分析｜逐件看找回多少、报对多少

以下按原有预测重新统计，只解释“外观加复查”这一行。把 16 道题的物品合在一起，每件对应一段取出录像。标准答案共 12 件，程序报了 22 件，其中 11 件正确。

- **查全率（Recall）** ＝ 找对件数 ÷ 实际应找件数 ＝ 11/12 ＝ 91.67%。应找的原件中漏了 1 件。
- **查准率（Precision）** ＝ 找对件数 ÷ 程序报出的件数 ＝ 11/22 ＝ 50%。程序让人去找的物品中，只有一半确实需要找。

这两个比例越高越好。它们按件统计，正确回答“全部归还”不会增加找对件数。主指标按题统计，这样的回答也能得 1 分。因此 91.67% 的查全率和 56.25% 的整题完全正确率可以同时成立。

### 13/16 是题目规律检查，不是模型成绩

对每道题，先看另外 15 道里取出数和装入数相同的题，照着出现最多的答案猜。没见过这种次数组合，就猜所有取出物都还在外面。7 道一出一入全是替换，8 道两出两入中有 6 道全部归还，另有 1 道两出一入。结果猜对 13/16。

这项检查是在看过结果后追加的。虽然没用当前题的答案，但用到了同批其他题的答案，只能说明出题有规律可猜。上表单独比较预先给定取放动作后的检索结果。

### 当前成绩只代表先导观察

CLIP 的图片相似度门槛参考了本批其他录像的标注，原位置检查又是在看过耳机错例后才加入。我们没有留出一组从未用于设定门槛或规则的新录像。因此当前结果只说明在这 16 道演示题上出现了哪些情况，不能证明系统已经可靠。

正式验证时要先固定规则，再按完整原始录像划分开发集和测试集。测试集的答案不能用于调门槛或改方法，最后才一次性计分。

### CLIP 和相似分数的解释

CLIP 是已经用大量图片训练好的图像模型。它可以把小图片变成数字表示，再比较两张图有多像。本实验只用了图像比较功能，没有使用文字功能，也没有重新训练 CLIP。相似度分数只表示“两张图看上去有多像”，**不表示**“它们是同一件物品的概率”。

## 备查三｜从录像找最后去向，以及本轮验证的范围

### 木砧板先到台面，最后一次记录在水槽

![另一间厨房 P06 的三个时刻。先追木板甲，再排除蓝板乙](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/boards.jpg)

| 时间 | 对着画面看 | 对答案的作用 |
| --- | --- | --- |
| [01:46](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-board-from~106) | 木砧板甲从微波炉上方取下，移到黑色台面 | 证明它离开了原处 |
| [17:09](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-board-sink~1029) | 甲从台面移到窗边水槽 | 把最后记录的位置从台面更新为水槽 |
| [31:00](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-board-back~1860) | 放回原处的是蓝色砧板乙 | 排除“甲已归还”的误判 |

截至 31:05，应该列出木砧板甲，返回前两段。第三段解释为什么保留甲。水槽是最后有记录的位置，后续看不见时不能保证它仍在那里。这是另一间厨房，与前面的绿边砧板分开看。

### 已经完成的检查和能解释的结论

| 检查 | 实际结果 | 这个结果实际说明什么 |
| --- | --- | --- |
| 上次的玩具车 | A、B 是桌上的 W1、W2，C、D 是车上的 W3、W4。两个机位拍的是同一次操作 | 外观会把 Q 指向 A。排除桌上两只还需要假设它们没被交换，车上两只仍分不清 |
| 16 道实拍题 | 外观加复查的整题完全正确率为 9/16，颜色加复查为 11/16 | 已给取放动作和物品小图，评分仅核对选出的取出片段。尚未联合评估从完整录像找动作、检索最后去向和处理待核实项 |
| 暂时拿掉一条身份依据 | 另在 20 个设备或容器上模拟 30 次，23 次需要保留待核实项，7 次靠其他线索仍能判断 | 这是用作者编号做的逻辑模拟。23 次表示证据不足，不能算成纠错成功 |
| 另取 50 道厨房题 | 已知类别、时间和地点后，只凭地点衔接最近的移动，50/50 题选对全部未归位原件（100%），其中 46/50 题还选对了全部最后移动片段（92%） | 这批题每题都有东西要找，与 16 道拆装题分开计分，地点提示又很强，不能说明系统认出了原物。需要增加原件和替换件经过相同地点的题 |

**研究区别**　已有工作能追踪零件、按使用经历找物品、跨录像关联身份。这里从一台设备出发，由系统指出未归还的原件，并返回能证明这一判断的录像。新动作发生后，系统还要更新结果。截至 2026 年 12 月 14 日的文献核对中尚未确认有完全相同的组合评测，但这不等于已经证明无人做过。下一步与全程跟踪后查询记录的方法作同条件比较。

## 备查四｜这些论文、数据集和方法分别做什么

数据集提供录像及其原有标注。评测基准还规定题目、标准答案和计分办法。方法是解题的程序或模型。同一研究可以发布数据集和基准，也可以提出一种方法。点击论文名可打开原文页面。

| 名称和类型 | 对应论文（点击原文） | 这项工作和本次汇报的关系 |
| --- | --- | --- |
| Assembly101 · 多视角活动数据集 | [Assembly101: A Large-Scale Multi-View Video Dataset for Understanding Procedural Activities](https://arxiv.org/abs/2203.14712) | 上次玩具车录像的来源。 |
| OmniST · 数据集与评测基准，Atlas · 方法 | [Tracking Objects Through Assembly and Decomposition](https://arxiv.org/abs/2611.26269) | 跟踪零件的拆分和组装。提供换胎录像和 16 道实拍题的素材，检索题与计分方式由我们设计。 |
| HD-EPIC · 第一视角视频数据集 | [HD-EPIC: A Highly-Detailed Egocentric Video Dataset](https://arxiv.org/abs/2502.04144) | 提供物品移动、起止时刻和场所标注。洗碗机问题是我们按记录构造的。 |
| DeepImageSearch · 检索任务，DISBench · 基准 | [DeepImageSearch: Benchmarking Multimodal Agents for Context-Aware Image Retrieval in Visual Histories](https://arxiv.org/abs/2602.10809) | 从相册和前后画面找指定图片。我们借鉴用其他画面判断一段视频是否仍该返回的思路。 |
| VHop · 数据生成框架与基准，VHop-Router · 检索方法 | [Learning to Route in Visual Space via Multi-Step Embedding Retrieval](https://arxiv.org/abs/2609.38743) | 把一次检索结果作为下一步线索。这里先查取出，再查归还，目前只做了一步原位复查。 |
| RePin · 评测基准 | [RePin: Benchmarking Interaction-Grounded Object Memory in Egocentric Video](https://arxiv.org/abs/2612.01173) | 根据过去一次使用找到特定物品、位置与方向。我们把来源作为查询，物品与数量未知。 |
| CLoVR-Bench · 基准，HOLMES · 推理框架 | [From Finding to Linking: Benchmarking and Advancing Cross-Long-Video Reasoning for Multimodal LLMs](https://arxiv.org/abs/2612.09789) | 已研究跨长视频身份关联与纠错。当前先导实验每题只用一段录像。 |
| Whareformer · 跟踪方法 | [Whareformer: Learning to Track What is Where in Long Egocentric Videos](https://arxiv.org/abs/2607.08537) | 跟踪长视频中的物品位置，是完整跟踪后查表的参考。 |
| CoMem · 跟踪方法 | [Learning from Competing Memories for Egocentric 3D Object Tracking](https://arxiv.org/abs/2612.14935) | 保留多种可能的身份对应，减少一次错配的后续影响。 |
| RetractBench · 评测基准 | [RetractBench: Measuring, Explaining, and Repairing Answer Retraction Failures in Streaming Video MLLMs](https://arxiv.org/abs/2612.12398) | 研究后续画面改变原判断时能否撤回答案。 |
| EgoIDK · 评测基准 | [EgoIDK: Benchmarking Abstention under Missing Visual Evidence in Egocentric Videos](https://arxiv.org/abs/2612.11598) | 研究视觉依据不足时能否回答不知道。 |

**数据与素材来源**　[Assembly101（小车）](https://assembly-101.github.io/) · [OmniST（16 道拆装题和换胎录像）](https://huggingface.co/datasets/ch3ryllam/OmniST) · [HD-EPIC（厨房物品移动录像）](https://github.com/hd-epic/hd-epic-annotations/tree/9a47a428a90d83a2fd5d87356afe97bef5649989/scene-and-object-movements) · [DeepImageSearch 的 DISBench（检索任务参考）](https://github.com/RUC-NLPIR/DeepImageSearch/tree/main/DISBench)

小车来自 Assembly101 双机位录像。换胎序列为 0KDMdYww4VE，耳机题来自 swap_earbuds。OmniST 视频已静音，播放器按帧号定位，从 0 开始计数。图片里的橙蓝框和中文提示是汇报中添加的讲解标记，不是数据集作者标注。[HD-EPIC 团队](https://hd-epic.github.io/site/) 的厨房录像按 [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) 用于非商业研究展示，已节选、缩小、降帧并静音。
