# 未归位原件检索｜从视频里找出还没放回的原物

[播放组会演示](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/)　[查看 16 道实拍题](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#cases)　[逐件回放洗碗机清单](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#kitchen)　[下载离线演示包](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/offline.zip)

## 01　从追踪一只车轮，到找全拆下后没装回的原件

上次我们给出一只已经拆下来的玩具车轮，往前查它原来装在哪里。

![Assembly101 同一次录制的两个视角。左图为查询轮，右图为四个候选](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/toy.jpg)

[左图的 Q](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-overhead~20) 最像[右图桌上的 A](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-side~2)。假设桌上两只没被换过，可以排除 A、B，车上的 C、D 仍分不清。

已有工作研究了拆装跟踪和跨视频关联。我们把这项能力用到维修清点上。**只指定车辆，让系统自己找全拆下后没装回的原件。**

## 02　真实换胎录像中，新轮已经装好，原轮仍在地上

![OmniST 换胎录像。橙框 A 是拆下的原轮，蓝框 B 是后来装上的另一只](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/wheel.jpg)

| 录像中的动作 | 作者标注 | 画面中的位置 |
| --- | --- | --- |
| [拆下原轮](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-wheel~50) | 第 50–99 帧，5 号轮 | 左图双手之间的橙框 A |
| [装上另一只轮子](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-wheel~230) | 第 230–295 帧，4 号轮 | 右图车轴处的蓝框 B，左下角仍是 A |

[暂停在第 295 帧](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-wheel~295)。换胎很正常，但旧轮要送检，仍得找出 A。按编号借还的仪器也有同样的需求。

## 03　输入指定设备和时间，输出未归位原件及其视频证据

**输入**　给一段录像，圈定设备或提供参考图，配一句请求。“清点这块手表从开始到第 229 帧，列出拆下后还没装回的原件。”

![手表第 229 帧。左上角两截深色带仍在桌上，手里拿着新装了浅色带的手表](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/watch-end.jpg)

**输出**　[暂停看第 229 帧](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case12~229)，两截深色原表带都在桌上。系统应列出这两件，附上各自的拆下片段。若后来又移动过，还要附上最后一次移动的片段和地点。全回就交空清单，看不清的单列为待核实。

**归位规则**　同一件回到原设备，才划掉它的取出片段。视频里的一帧就是一张画面，帧号用来精确定位。

## 04　验证一｜回看桌面，纠正了耳机已经归还的误判

![先看第 85 帧桌上的 A，再看第 110 帧同一画面中手里的 B 和桌上的 A](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/ear.jpg)

只比耳机小图，程序把放入的 B 当成取出的 A，报了空清单。[第 85 帧](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-earbuds~85)先记住桌面右侧的 A。[第 110 帧](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-earbuds~110)再看右侧，A 还在，手里却另有一只 B。两只同时出现，原来的配对就错了。

程序撤销这次配对，重新列出 A，返回[第 50–74 帧的取出片段](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-earbuds~50)。若桌面被遮住，这条证据就不够，仍需核实。

## 05　验证二｜16 段实拍录像中，外观匹配加复查答对了 9 题

从 **OmniST 拆装数据集** 选出 16 段实拍，每段只查一台设备。**要找的是还没归位的原件当初被取出的那几段录像。**

![三道真实题。橙框看取出，蓝框看装入。手表两件未回，耳机全部放回，卷笔刀只差圆环](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/examples.jpg)

从左往右看，橙框是取出，蓝框是装入。同一行编号相同才是同一件。图下分列动作范围和截图帧号。

- **[手表，返回两段](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case12)**　先拆下两截深色表带，装上两截浅色带。停在[第 229 帧](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case12~229)，应找回[第 17–37 帧](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case12~17)和[第 90–96 帧](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case12~90)。只找到一截也算错。
- **[耳机盒，返回空清单](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case02)**　同样取出两件、放入两件，但[这次两只原耳机都回盒](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case02~156)，所以答案是空清单。
- **[卷笔刀，只返回一段](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case04)**　拆下圆环和碎屑盒，只装回碎屑盒。应只返回[圆环被取下的第 12–28 帧](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case04~12)。连碎屑盒一起报就多了一件。

**计分方式**　每题看到指定设备最后一次装入完成为止。先把取放动作和物品小图交给程序，只测它能否选对取出片段。对照作者编号，不多不少才得 1 分。16 题中，10 题有原件未回，6 题已经全回。

四行分别代表四种做法。第一种装入一件就划掉最早取出的一件。第二种比外观，第三种再回看原位置，第四种只根据取放次数猜答案。

| 判断办法（每行 16 题） | 清单全对 | 没放全却报齐 | 已放全却报缺 | 发现缺件但选错 |
| --- | --- | --- | --- | --- |
| 按顺序划掉 | 6 | 9 | 0 | 1 |
| 只比外观 | 8 | 1 | 5 | 2 |
| 外观＋复查原位 | 9 | 0 | 5 | 2 |
| 只按次数猜 | 13 | 2 | 0 | 1 |

**看“外观＋复查原位”这一行**　9 题全对。没有一次漏掉整份清单。5 题早已全回，程序还让人去找。另 2 题选错了，[卷笔刀多报了碎屑盒](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case04)，[积木人偶漏报了头部](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case09)。合计 16 题。

**结论**　回看原位置只多答对了换耳机这 1 题。只按次数猜也能对 13 题，因为这批录像里，取出一件又装入一件的 7 题恰好全是换件。

[逐题查看 16 段实拍、答案和程序选择](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#cases)　[切换四种判断办法查看错题](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#results)

## 06　验证三｜洗碗机里的原物陆续放回，待找清单从 6 件减到 0 件

另用 HD-EPIC 厨房录像的移动标注出题。从 05:32 开始，拿出一件就记下，放回同一件才划掉。来自灶台的奶锅不抵数。

![白碗回到碗架，右手拿着白色绿边砧板，黑柄咖啡壶放回下层](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/kitchen.jpg)

[07:31 看两只碗](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-return-bowls~451)，[08:08 看右手的绿边砧板](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-return-board~488)，[08:27 看最后三件](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-return-jug~507)。每件以放回动作结束的时刻为准。

| 清点时刻 | 本次变化 | 还没放回的原物 |
| --- | --- | --- |
| 07:30 | 取出 6 件 | 白碗、刨丝器、大碗、咖啡壶、小碗、砧板 |
| 07:37 | 放回白碗、小碗，剩 4 件 | 刨丝器、大碗、咖啡壶、砧板 |
| 08:26 | 砧板放回，剩 3 件 | 刨丝器、大碗、咖啡壶 |
| 08:43 | 其余 3 件放回 | 无，清单为空 |

![按真实移动标注绘制的四次清点。橙色仍在外，绿色已归位](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/checklist.gif)

07:30 应返回[取出砧板的画面](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-take-board~413)。08:26 砧板已放回，同一段就要退出检索结果。

## 07　下一步｜固定取放次数，单独检验程序能否认出原件

借鉴 [DeepImageSearch](https://arxiv.org/abs/2602.10809) 用前后画面判断相关性，借鉴 [VHop](https://arxiv.org/abs/2609.38743) 分步检索。下一组录像尽量保持次数、路线和位置相同，只改变放回的是原件还是同款替代品。比较按需检索与全程跟踪的准确率和查看帧数。

## 备查一｜洗碗机里六件原物的取出、去向和归还时间

原片编号 P03-20240216-205923，全长约 24 分 23 秒。下面只看从 05:32 到 08:43 的清点。每行从左往右读，点时间可看相应动作。台面编号用于区分厨房里的不同位置。

| 从洗碗机取出的原物 | 取出片段 | 放到了哪儿 | 同一件放回片段 |
| --- | --- | --- | --- |
| 白碗 | [05:36–05:44](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-take-bowls~336) | 台面 1 | [07:32–07:35](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-return-bowls~452) |
| 刨丝器 | [05:38–05:44](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-take-bowls~338) | 台面 2 | [08:31–08:33](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-return-jug~511) |
| 大碗 | [05:44–05:48](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-take-bowls~344) | 台面 3 | [08:27–08:37](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-return-jug~507) |
| 咖啡壶 | [06:22–06:29](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-take-jug~382) | 台面 1 | [08:33–08:43](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-return-jug~513) |
| 小碗 | [06:30–06:36](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-take-jug~390) | 台面 1 | [07:34–07:37](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-return-bowls~454) |
| 砧板 | [06:53–07:01](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-take-board~413) | 台面 2 | [08:08–08:15](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-return-board~488) |

**以砧板为例**　从洗碗机拿到台面后，它进入待找清单。放回完成后就删去。[08:19 的再次挪动](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-adjust-board~499)全程在机内，清单不变。[约 06:40 放入的奶锅](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-take-jug~397)从灶台过来，不属于这六件。

**时间的读法**　表中向外取整到整秒，方便定位。实际按动作结束时间更新。最后三件动作有重叠，刨丝器约 08:32.7 放好，大碗约 08:36.0 放好，咖啡壶约 08:42.7 放好。因此 08:43 清单为空。

## 备查二｜16 道实拍题的标准答案和错题说明

### 从原录像到一道检索题

从先前抽取的 18 段 OmniST 拆装录像中，沿用这次评分的 16 段。每段只指定一台设备或一个容器，只核对选定的一组部件。换胎、玩具车和厨房录像单独讲解，换耳机计入第 03 题。

以[第 12 题手表](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case12)为例。程序拿到四个动作的起止帧、取出或装入的方向，以及对应的物品小图。前两段拆下表带，是可返回的候选。后两段装上表带，用来核对原件是否回来。到第 229 帧结算一次。原表带编号为 3、4，装入的是 2、1，所以前两段都该返回。作者编号用来评分，程序匹配时看不到。

### 逐题查看取出、装回和答案

点题名看带框实拍图，点物品名回放对应动作。编号只在同一段录像内有效。最后一列只列需要找出的片段。空清单表示本题核对的原件都已归位。

| 题号与实拍图 | 先取出（点开录像） | 再装入（点开录像） | 应该返回的取出片段 |
| --- | --- | --- | --- |
| [01 筋膜枪](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case01) | [原球头 1号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case01~17) | [另一球头 3号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case01~59) | 原球头（17–20 帧） |
| [02 耳机盒甲](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case02) | [耳机甲 4号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case02~48)、[耳机乙 3号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case02~93) | [耳机甲 4号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case02~156)、[耳机乙 3号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case02~183) | 空清单 |
| [03 换耳机](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case03) | [原耳机 1号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-earbuds~50) | [另一耳机 2号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-earbuds~110) | 原耳机（50–74 帧） |
| [04 电动卷笔刀](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case04) | [圆环 1号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case04~12)、[碎屑盒 2号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case04~69) | [碎屑盒 2号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case04~153) | 圆环（12–28 帧） |
| [05 摇摇杯](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case05) | [吸管 3号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case05~11)、[杯盖 4号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case05~47) | [杯盖 4号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case05~136)、[吸管 3号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case05~196) | 空清单 |
| [06 蓝色记号笔](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case06) | [蓝笔帽 1号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case06~45) | [黑笔帽 4号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case06~261) | 蓝笔帽（45–57 帧） |
| [07 电动牙刷](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case07) | [原刷头 4号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case07~43) | [另一刷头 1号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case07~120) | 原刷头（43–48 帧） |
| [08 耳机盒乙](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case08) | [耳机甲 3号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case08~38)、[耳机乙 4号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case08~72) | [耳机乙 4号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case08~136)、[耳机甲 3号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case08~171) | 空清单 |
| [09 积木人偶](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case09) | [蓝色外套 4号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case09~96)、[黄色头部 7号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case09~121) | [另一头部 3号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case09~188)、[黄色外套 2号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case09~226) | 蓝色外套（96–104 帧）、黄色头部（121–135 帧） |
| [10 蛋白粉罐](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case10) | [罐盖 3号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case10~8)、[量勺 4号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case10~63) | [量勺 4号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case10~188)、[罐盖 3号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case10~216) | 空清单 |
| [11 手机](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case11) | [原手机壳 2号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case11~100) | [另一手机壳 3号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case11~405) | 原手机壳（100–124 帧） |
| [12 手表](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case12) | [深色带甲 3号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case12~17)、[深色带乙 4号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case12~90) | [浅色带甲 2号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case12~155)、[浅色带乙 1号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case12~208) | 深色带甲（17–37 帧）、深色带乙（90–96 帧） |
| [13 眼镜盒](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case13) | [原太阳镜 2号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case13~60) | [另一太阳镜 3号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case13~306) | 原太阳镜（60–68 帧） |
| [14 耳机盒丙](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case14) | [左耳机 2号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case14~72)、[右耳机 1号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case14~133) | [右耳机 1号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case14~188)、[左耳机 2号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case14~241) | 空清单 |
| [15 黑笔](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case15) | [原笔芯 2号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case15~138) | [另一笔芯 3号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case15~171) | 原笔芯（138–143 帧） |
| [16 遥控器](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#case16) | [电池盖 2号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case16~20)、[电池 1号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case16~63) | [电池 1号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case16~136)、[电池盖 2号](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-case16~178) | 空清单 |

### 每道题只记在下面一栏

| 成绩表里的列名 | 对照标准答案 | 真实例子 |
| --- | --- | --- |
| 清单全对 | 不多一件，也不少一件 | 第 12 题，外观加复查找到了两截原表带 |
| 没放全却报齐 | 有原件没回，却报全回 | 第 03 题，只看外观把另一只耳机当成原耳机 |
| 已放全却报缺 | 原件全回了，却还报有东西没回 | 第 02 题，两只都已放回，外观加复查仍列两只 |
| 发现缺件但选错 | 确实有原件没回，但多选、少选或选错了 | 第 04 题多选碎屑盒，第 09 题少选头部 |

### 同一批题，改变判断办法后的成绩

| 判断办法（每行 16 题） | 清单全对 | 没放全却报齐 | 已放全却报缺 | 发现缺件但选错 |
| --- | --- | --- | --- | --- |
| 按顺序划掉 | 6 | 9 | 0 | 1 |
| 只比外观 | 8 | 1 | 5 | 2 |
| 外观＋复查原位 | 9 | 0 | 5 | 2 |
| 只按次数猜 | 13 | 2 | 0 | 1 |
| 所有原件都没回 | 9 | 0 | 6 | 1 |
| 所有原件都已回 | 6 | 10 | 0 | 0 |
| 只比位置 | 7 | 4 | 3 | 2 |
| 只比颜色 | 10 | 1 | 3 | 2 |
| 颜色＋复查原位 | 11 | 0 | 3 | 2 |
| 位置＋复查原位 | 7 | 4 | 3 | 2 |

每行是同一批 16 题，四种结果相加等于 16。第一列成绩越高越好，后三列分别记录三种错误。比如“所有原件都没回”也能对 9 题，却把 6 道已归位题全部报错。只看总分就会忽略这种差别。

| 办法 | 程序实际做的事 |
| --- | --- |
| 按顺序划掉 | 每放入一件，就划掉最早取出的那一件，不管它是谁。 |
| 只比外观 | CLIP 把局部图片转成数字，选最像且达到门槛的原物，判它已回。 |
| 外观＋复查原位 | 先比外观。若原位置仍有相似图块，同时手里另有一件，就撤销这次归还匹配。 |
| 只按次数猜 | 只数取出和装入的次数。在其他 15 题中找次数相同的题，照最常见的答案选第几段。没有同类题就全选。 |
| 所有原件都没回 | 始终返回每件取出物，检验“从不报齐”是否有用。 |
| 所有原件都已回 | 始终返回空清单。 |
| 只比位置 | 比较取出与放入时物体框中心的距离，近的优先匹配。 |
| 只比颜色 | 比较物品小图中各种颜色所占的比例，颜色越像，越倾向于配成一对。 |
| 颜色＋复查原位 | 先比颜色，再用相同的原位核验排除错配。 |
| 位置＋复查原位 | 先比位置，再用相同的原位核验排除错配。 |

**只按次数猜中 13 题的原因**　7 道一出一入全是换件，猜原件未回，答对 7 题。8 道两出两入中，6 道全回，猜都回来了，答对 6 题，错过换表带和换积木。剩下的卷笔刀题有两次取出、一次装回，猜两件都没回也错。这是看过样本后补做的检查，用来发现出题偏差。

**耳机复查的做法**　CLIP 把图片转成便于比较的数字。两只耳机小图的相似度是 0.938，表示长得像。程序随后拿第 85 帧的耳机小图，在第 110 帧桌面原位置周围 12 像素内寻找，排除手中区域。灰度匹配得分 0.881，高于设定的 0.80，就撤销归还。门槛调到 0.90，这题就纠不回来。两种分数都不能当作身份概率。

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

| 检查 | 实际结果 | 能说明什么 |
| --- | --- | --- |
| 上次的玩具车 | A、B 是桌上的 W1、W2，C、D 是车上的 W3、W4。两个机位拍的是同一次操作 | 外观会把 Q 指向 A。排除桌上两只还需要假设它们没被交换，车上两只仍分不清 |
| 16 道实拍题 | 已给取放动作和物体区域，外观加复查整单答对 9 题 | 测到的是原件匹配和片段选择。从文字和完整录像自动发现动作、找最后去向还没一起测 |
| 暂时拿掉一条身份依据 | 另在 20 个设备或容器上模拟 30 次，23 次需要保留待核实项，7 次靠其他线索仍能判断 | 这是用作者编号做的逻辑模拟。23 次表示证据不足，不能算成纠错成功 |
| 另取 50 道厨房题 | 已知类别、时间和地点后，只凭地点衔接最近的移动，清单对了 50 题，连最后移动片段也对的有 46 题 | 这批题没有空清单，地点提示太强。需要增加原件和替换件经过相同地点的题 |

**研究区别**　已有工作能追踪零件、按使用经历找物品、跨录像关联身份。这里从一台设备出发，由系统确定要找哪些原件和几段证据，再按后续归还情况更新答案。截至 2026 年 12 月 14 日的文献核对尚未确认完全相同的组合评测，检索覆盖有限。下一步与全程跟踪后查询记录的方法作同条件比较。

## 备查四｜论文、数据集与方法对照

数据集提供录像和标注。评测基准还规定怎么出题、什么算答对。方法是用来解题的程序或模型。点击英文论文名可打开原文页面。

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

**数据与素材来源**　[Assembly101](https://assembly-101.github.io/) · [OmniST 拆装录像与标注](https://huggingface.co/datasets/ch3ryllam/OmniST) · [HD-EPIC 移动记录](https://github.com/hd-epic/hd-epic-annotations/tree/9a47a428a90d83a2fd5d87356afe97bef5649989/scene-and-object-movements) · [DISBench](https://github.com/RUC-NLPIR/DeepImageSearch/tree/main/DISBench)

小车来自 Assembly101 双机位样片。换胎序列为 0KDMdYww4VE，耳机替换序列为 swap_earbuds。OmniST 演示视频静音并按帧号定位，从 0 开始计数。取放框和中文清单是讲解标记。[HD-EPIC 团队](https://hd-epic.github.io/site/) 的厨房录像按 [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) 用于非商业研究展示，已节选、缩小、降帧并静音。
