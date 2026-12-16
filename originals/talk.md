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

## 05　身份核验示例｜放回来的确实是原件吗

![第 85 帧，橙框原耳机 A 在桌面；第 110 帧，蓝框另一只耳机 B 在手里](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/ear.jpg)

[第 85 帧先看 A](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-earbuds~85)，这是原来从盒里取出的耳机。到[第 110 帧再看桌面和手](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-earbuds~110)，桌上的 A 仍在，手里的 B 正准备放进盒子。

只比外观时，程序错把 B 当成 A，于是回答“没有还没放回的原件”，漏掉了 A 的拆卸录像。回看桌面，看到 A 仍在，才能纠正这个判断。正确答案要返回[A 被取出的视频](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-earbuds~50)。如果桌面被遮挡，正确做法是说“证据不够，暂时无法判断”。

## 06　先导数据与对照｜16 段实拍录像怎样检验找件能力

16 道题来自 OmniST 的真实拆装录像。画面里有人拆卸、装配或替换手表、耳机、卷笔刀等物品。每题指定一台设备和一个暂停时刻，要求返回仍未回到设备的原件被拿出时的录像。16 题里有 10 题确实还有原件没回来，另 6 题核对的原件都已经回来。

![三个真实例子。橙框表示拆下物品，蓝框表示装入物品](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/examples.jpg)

每行从左向右看。橙框对应拆下，蓝框对应装入。同一录像中的编号相同，作者标注的是同一件。题图下方分别写“动作帧”和“图帧”。“动作帧”是动作实际发生的时间范围，“图帧”是从录像中挑出的一张画面，方便看清物品。

这轮交给程序的是整理好的取出、装入动作和物品小图。程序只挑出仍需寻找的取出片段。作者标注的物体编号只用来核对答案，程序看不到。因此这轮测的是“给了动作和图片后，能不能认出是不是同一件”，还不是从头读完整视频的全自动系统。

**为什么选这三种办法？** 任务里容易取得的线索有三类：动作先后、物品外观、物品原来所在的位置。我们把它们做成三种简单对照，便于逐项看线索是否有帮助。这些对照是本研究为先导实验自己定义的，不是 OmniST 官方指定的方法，也不是领域最强模型。以后还要和完整视频跟踪等更强方法比较。

**先把“按时间顺序配对”说清楚。** 它不是耳机专用的方法，也不是现实中的装配规律。它只是一个故意简化的参照，只问“谁先拆下”，完全不看零件结构和装配依赖。OmniST 的电动卷笔刀录像正好能说明它为什么会错：第 12 帧先拆下圆环，第 69 帧再拆下碎屑盒；第 153 帧先装回碎屑盒，到第 203 帧清点时，圆环还在机器旁。正确的待找结果只有圆环。这个简单规则却会把最早拆下的圆环划掉，误把已装回的碎屑盒留在名单里。像卷笔刀这样的零件，装回顺序可能受结构限制，常需要后拆的内层零件先装、先拆的外层零件最后装。具体关系要看物品结构和录像，不能套用一条通用时间顺序。

- **按时间顺序配对（先拆先回）**　每看到一次装入，就把最早拿出来的原件当作已回来，从待找名单里删掉，不看两件是不是同一件，也不看结构上是否必须倒序装配。它只检查“单靠先后顺序猜身份”会不会出错，不能当成真实装配规律。卷笔刀实拍题正好展示了它会怎样猜反，完整过程见上面的帧号说明。
- **只比物品外观**　每次看到装入，就用已经训练好的 CLIP 图片模型比较装入物和还没配对的取出物小图，把最像的那件配起来。相似度没达到门槛就不算归还。本轮用现成模型，没有训练它；相似度只表示外观接近，不代表身份相同。
- **比外观后再看原位置**　先按外观配对，再回看原件被拿出的位置。如果装入之后仍能看到原件，就取消这次配对，把原件留在待找名单里。这是检查原位置能不能揭穿同款替换。当前只做局部图片核对，在遮挡、镜头移动或背景变化时可能失败。

| 比较办法 | 16 题中答案完全正确 | 还有原件没回来，却回答“没有待找原件” | 原件都回来了，却还让人去找 | 只找对一部分，仍有漏报或多报 |
| --- | ---: | ---: | ---: | ---: |
| 按时间顺序配对（先拆先回） | 6 | 9 | 0 | 1 |
| 只比物品外观 | 8 | 1 | 5 | 2 |
| 外观配对后回看原位置 | 9 | 0 | 5 | 2 |

**读表方法**　每行都是 16 道题，每道题只算一种结果，所以四列数字相加是 16。比如最后一行“9、0、5、2”表示：9 题所有该找的片段都找对了；10 道真实未齐题里没有一题被误判为“都回来了”；6 道真实已齐题里有 5 题仍被错误地要求找东西；另外 2 题只找到一部分，或多报了物品。这里“答案完全正确”指该返回的取出片段一个不少，不该返回的一个没有。

本批 16 题中，原位置复查只把耳机替换这一题从错改对。它在耳机错例被发现后才加进来，也在这 16 题上选择了图片相似度门槛。因此这里的成绩只是先导观察，不能说明它已经在新录像上稳定有效。

[逐题看 16 段实拍、标准答案和程序的实际选择](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#cases)　[用不同例子查看这三种办法的错误](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#results)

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

## 备查二｜16 道题的正确答案和计分方法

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

### 四种计分结果分别是什么意思

| 结果名称 | 具体意思 | 实例 |
| --- | --- | --- |
| 完全正确 | 该找的拆卸录像都找到了，多余的录像一段也没有。 | 手表题必须返回两截深色原表带的拆卸录像。 |
| 漏掉所有还没回来的原件 | 录像里有原件没回来，程序却回答“没有东西要找”，一个拆卸片段也没给。 | 换耳机题里，桌上的原耳机 A 仍在，程序却把手里的 B 当成 A 已经回来。 |
| 东西已经回来，程序还叫人去找 | 指定原件都回到设备了，程序仍返回拆卸录像，造成白找。 | 耳机盒甲的两只原耳机都回盒了，程序却仍报有耳机缺失。 |
| 找对一部分，但还有多报或漏报 | 有些拆卸录像选对了，但还漏掉一件或多报一件。 | 卷笔刀题正确答案只有圆环，程序还把已经装回的碎屑盒也报出来。 |

每题只会计入其中一种结果。以两件原表带为例，如果程序只返回一段拆卸视频，就叫“找对一部分但仍有漏报”：一段找对了，另一段还没找出来。

### 三种简单对照各自检查的线索

“对照办法”就是给同一道题用的简单参照做法，像先用几把简单尺子量一遍，方便看新线索有没有帮助。这里依次检查动作先后、物品外观和原处现场：

| 对照办法 | 每题具体怎么做 | 想检查什么 |
| --- | --- | --- |
| 按时间顺序配对（先拆先回） | 按时间排好取出的原件。每出现一次装入，就把最早取出的那件当成已经回来并删掉，不看装入的是否真是同一件，也不看零件的装配依赖。卷笔刀里圆环先拆、碎屑盒后拆，后来先装回碎屑盒；规则却先删圆环。 | 只用时间顺序、不看外观和结构，能不能认对原件？ |
| 只比物品外观 | 用预训练的 CLIP 图片模型比较取出物和装入物的小图。对每次装入，挑目前未配对的取出物里最像的一件；相似度达到门槛才认作同一件。 | 看起来相像，能不能说明就是同一件？ |
| 比外观后再看原位置 | 先用外观配对，再查看放入后原物取出位置附近的画面。如果还能看到原物，就取消这次配对。 | 再看一眼原处，能不能发现放回的是同款替代品？ |

这三种办法是我们为先导实验自己定义和实现的简单对照，不是 OmniST 官方提供的方法名单，也不是领域最强模型。选择依据是它们分别代表了三类容易取得的线索，并且可以逐项比较。尤其是“先拆先回”只代表时间顺序猜测，不代表真实装配规则。真正的强对照还要加入完整视频跟踪和近期视频模型。

**具体怎么执行？** 第一种只按时间删最早取出的原件，装入的小图和它的身份都不检查，也没有编码卷笔刀或其他物品的装配结构。第二种按每次装入的时间，在尚未配对的取出小图中选 CLIP 相似度最高的一张；分数没到门槛，就不算归还。门槛用其他录像上的标注试出来，目标录像本身不参加门槛选择。第三种在第二种的基础上，用灰度小图检查原位置周围 12 像素范围；找到相似度超过 0.80 的原物图块，就撤销对应的归还判断。本地位置检查是在看到耳机错例后才加进去的，容易受遮挡、镜头移动和背景相似影响，所以这些结果只能作探索。

### 三种主要办法在 16 道题里的结果

| 对照办法 | 16 题答案完全正确 | 10 道未齐题中错答“没有待找原件” | 6 道已齐题中仍报缺件 | 16 题中只找对一部分 |
| --- | ---: | ---: | ---: | ---: |
| 按时间顺序配对（先拆先回） | 6 | 9 | 0 | 1 |
| 只比物品外观 | 8 | 1 | 5 | 2 |
| 外观配对后回看原位置 | 9 | 0 | 5 | 2 |

每一行四项相加为 16。例如，外观配对后回看原位置，9 题答案完全正确；10 道确实未齐的题中没有一题被误报成“都回来了”；6 道已经收齐的题中有 5 题仍被误报缺件；另有 2 题只找对一部分。回看原位置只把本批换耳机例子从错改对。因此这结果不能证明复查规则在新录像中稳定有效。

### 额外的简单参照，以及它们的用途

| 辅助参照 | 怎么做 | 想检查什么 | 16 题中返回结果完全正确 |
| --- | --- | --- | ---: |
| 不管发生什么，都说拆下的全没回来 | 把每个取出片段都列进待找名单，完全不检查有没有装回。 | “只怕漏报、从不怕多报”会让人白找多少次？ | 9/16 |
| 不管发生什么，都说东西已经回来 | 每题都返回“没有待找原件”，一个取出片段都不给。 | “什么都不找”会漏掉多少题？ | 6/16 |
| 只按画面位置配对 | 比较取出和装入时标记框的中心点，配对离得最近的一对。 | 如果只知道画面上两件东西离得近，能不能认出原件？ | 7/16 |
| 只按颜色配对 | 比较取出和装入小图里不同颜色所占的比例，配对颜色分布最接近的一对。 | 颜色线索单独使用够不够？ | 10/16 |

这些辅助项用于查看简单规则和图像特征，不应和前三种主对照混成一组。前三种分别检查动作先后、物品外观、现场复查会带来什么变化。

### 13/16 是题目规律检查，不是模型成绩

另做过一个只检查出题规律的尝试：先看同一批其他录像的正确答案，再挑出取出件数和装入件数相同的题，照着最常见的正确答案猜本题。本批刚好有 7 道“一件拿出、一件装入”的题都发生了替换；8 道“两件拿出、两件装入”的题里有 6 道两件都已回来。这样猜可以答对 13/16。

这相当于考试时先偷看了同一份试卷里其他题的答案，再来答当前题，所以叫**答案泄漏**。13/16 不是模型成绩，不能和前三种办法公平比较。它只是提醒我们：如果不同题目的拿出和放入数量有固定规律，系统可能靠数数猜答案。正式测试必须把不同录像分到开发组和测试组，并且答测试题时不能看到测试组的答案。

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
| 16 道实拍题 | 已给取放动作和物体区域，外观加复查整单答对 9 题 | 测到的是原件匹配和片段选择。从文字和完整录像自动发现动作、找最后去向还没一起测 |
| 暂时拿掉一条身份依据 | 另在 20 个设备或容器上模拟 30 次，23 次需要保留待核实项，7 次靠其他线索仍能判断 | 这是用作者编号做的逻辑模拟。23 次表示证据不足，不能算成纠错成功 |
| 另取 50 道厨房题 | 已知类别、时间和地点后，只凭地点衔接最近的移动，50 题的待找原件名单都对，连最后移动片段也给对的有 46 题 | 这批题没有“没有待找原件”的情况，地点提示又很强，不能说明系统认出了原物。需要增加原件和替换件经过相同地点的题 |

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
