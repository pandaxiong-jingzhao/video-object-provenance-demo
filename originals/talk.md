# 原来那件，回来了吗？视频中的未归位原件检索

[组会演示](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/)　[下载离线版（解压后打开 index.html）](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/offline.zip)　[实验读表](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#results)　[逐件清点](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#kitchen)

## 01　从追一只轮子，到清点整辆车

老师，上次的小车实验还在继续。当时给定一只已经拆下的轮子，往前查它原来是哪一只。

![玩具车的同一次录制，左为俯视查询，右为侧视候选](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/toy.jpg)

先看[第 20 秒右下角的 Q](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-overhead~20)，再看[第 2 秒的四个候选](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-side~2)。外观最像桌上的 A。假设桌上两只一直没交换，才能把 A、B 暂时排除。车上的 C、D 仍然分不清。

查阅拆装跟踪和跨视频关联研究后，我们保留了追踪原件的思路，把问题往前推了一步。**只给一辆车，能否从维修录像里找出所有拆过、但还没装回的原件？** 这次用户连要找哪一件、要找几件都不知道。

## 02　车轮装上了，为什么还要找？

![OmniST 真实换胎案例，原轮在地上，另一只装上车](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/wheel.jpg)

| 操作 | 作者标注帧 | 物体编号 | 看哪里 |
| --- | --- | --- | --- |
| [拆下原轮](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-wheel~50) | 50–99 | 5 | 左图双手拿着的橙框 A |
| [装上另一只](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-wheel~230) | 230–295 | 4 | 右图车轴是蓝框 B，左下角仍有 A |

这是另一段真实换胎录像。问“有没有装上轮子”，答案是有。问“原轮回来了吗”，答案是没有。正常换胎完全合理。对按编号借出、单独校准的仪器，同型号补齐后仍要找回原件。

## 03　输入和输出是什么？

**输入**　来源参考图或圈定的容器、一段视频和带时限的文字请求。比如“05:32 到 08:26，从这台洗碗机拿出去的东西，哪些还没放回来？”

**输出**　刨丝器、大碗、咖啡壶。每件附取出片段、最后移动片段和最后记录到的地点。只动一次可共用片段。收齐则清单为空，证据不足的单列待核实。

## 04　验证一　认错了，能回查吗？

![第 110 帧，蓝框 B 在手里，橙框 A 在桌上](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/ear.jpg)

[先看右侧的 A](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-earbuds~85)，再看[放入时手里的 B](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-earbuds~110)。只比外观，程序误报已齐。回查桌面，发现 A 和 B 同时出现，便撤销匹配，恢复[第 50–74 帧的取出记录](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-earbuds~50)。若右侧被遮挡，只能暂缓判断。

## 05　验证二　能稳定找全吗？

16 段录像，每段选一个来源，最后一次放入后计分。按标注，**10 段没齐，6 段已齐**。这轮给了取放事件和物体区域，只测原件匹配与取出片段选择。

| 判断办法 | 整份找对 ↑ | 没齐却报齐 ↓ | 误报缺件 ↓ | 找错或漏选 ↓ |
| --- | --- | --- | --- | --- |
| 放入就划掉 | 6/16 | 9/10 | 0/6 | 1/16 |
| 只比外观 | 8/16 | 1/10 | 5/6 | 2/16 |
| 外观＋回看原位 | 9/16 | 0/10 | 5/6 | 2/16 |
| 只按次数猜 | 13/16 | 2/10 | 0/6 | 1/16 |

第三行的 16 段中，9 段全对，0 段把未齐报成已齐，5 段已经齐了却让人白找，另 2 段发现有遗漏却找错或漏选。**9＋0＋5＋2＝16。**

放一件就划掉一件，10 段未齐里会漏掉 9 段。回查让外观匹配从 8 段答对到 9 段，只纠正了耳机一例。仅按次数猜也能对 13 段，偏偏漏了换表带和换积木。可见样本中有捷径。

## 06　验证三　同一段录像，为什么清单会缩短？

05:32 起，取出一件就记下，同一件放回这台机器才划掉。按动作结束更新。奶锅从灶台来，不能抵消其他物品。

![实拍片段，白碗、砧板、咖啡壶正在归位](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/kitchen.jpg)

看三处。[07:31 看两只碗](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-return-bowls~451)，[08:08 看白色绿边砧板](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-return-board~488)，[08:27 看最后三件](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-return-jug~507)。最后一段注意右手的黑柄咖啡壶。

![由真实移动标注生成的清单回放](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/checklist.gif)

| 暂停看清单 | 本次变化 | 此时仍要找的原物 |
| --- | --- | --- |
| 07:30 | 取出 6 件 | 白碗、刨丝器、大碗、咖啡壶、小碗、砧板 |
| 07:37 | 放回白碗、小碗，剩 4 件 | 刨丝器、大碗、咖啡壶、砧板 |
| 08:26 | 砧板放回，剩 3 件 | 刨丝器、大碗、咖啡壶 |
| 08:43 | 其余 3 件放回 | 无，清单为空 |

07:30 应返回砧板的取出录像，08:26 它已经归位，同一段就该退出结果。**后续发生的事会改变早先片段的检索价值。** 这段厨房录像独立于上面 16 题。

## 07　接下来验证什么？

借鉴 DeepImageSearch 用历史判断相关性，借鉴 VHop 分步检索。让系统从来源发现目标，逐件找证据，有冲突再回看。下一组控制次数、路线和位置，只改放回哪一件，比较按需检索与完整跟踪后查表谁找得准、看得少。

## 备查一　每件物品具体在哪几秒？

HD-EPIC 的 P03-20240216-205923 全长约 24 分 23 秒。这里按动作截取，所有时码均对应原片。点击时间跳到相应操作，区间显示向外取整到秒，清单按小数秒计算。

| 从洗碗机取出的原物 | 取出片段 | 放到了哪儿 | 同一件放回片段 |
| --- | --- | --- | --- |
| 白碗 | [05:36–05:44](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-take-bowls~336) | 台面 1 | [07:32–07:35](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-return-bowls~452) |
| 刨丝器 | [05:38–05:44](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-take-bowls~338) | 台面 2 | [08:31–08:33](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-return-jug~511) |
| 大碗 | [05:44–05:48](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-take-bowls~344) | 台面 3 | [08:27–08:37](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-return-jug~507) |
| 咖啡壶 | [06:22–06:29](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-take-jug~382) | 台面 1 | [08:33–08:43](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-return-jug~513) |
| 小碗 | [06:30–06:36](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-take-jug~390) | 台面 1 | [07:34–07:37](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-return-bowls~454) |
| 砧板 | [06:53–07:01](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-take-board~413) | 台面 2 | [08:08–08:15](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-return-board~488) |

容易看错的两处。[06:40 左右进入洗碗机的奶锅](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-take-jug~397) 从灶台来，不能划掉六件中的任何一件。[08:19–08:26 的砧板调整](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-adjust-board~499) 起点和终点都在机内，所以 08:26 仍只剩三件。最后三项动作有重叠，完成顺序是刨丝器约 08:32.7、大碗约 08:36.0、咖啡壶约 08:42.7。

## 备查二　怎样读懂四种结果？

假设拿走两支探头甲和乙，只有乙回来。系统只列甲才全对。返回空清单会让人误以为已齐。只列乙或两支都列，属于找错或漏选。若甲乙其实都回来却仍报缺甲，属于误报缺件。

| 判断办法 | 整份找对 ↑ | 没齐却报齐 ↓ | 误报缺件 ↓ | 找错或漏选 ↓ |
| --- | --- | --- | --- | --- |
| 放入就划掉 | 6/16 | 9/10 | 0/6 | 1/16 |
| 只比外观 | 8/16 | 1/10 | 5/6 | 2/16 |
| 外观＋回看原位 | 9/16 | 0/10 | 5/6 | 2/16 |
| 只按次数猜 | 13/16 | 2/10 | 0/6 | 1/16 |
| 全算在外 | 9/16 | 0/10 | 6/6 | 1/16 |
| 全算收齐 | 6/16 | 10/10 | 0/6 | 0/16 |
| 只比位置 | 7/16 | 4/10 | 3/6 | 2/16 |
| 只比颜色 | 10/16 | 1/10 | 3/6 | 2/16 |
| 颜色＋回看原位 | 11/16 | 0/10 | 3/6 | 2/16 |
| 位置＋回看原位 | 7/16 | 4/10 | 3/6 | 2/16 |

上箭头表示越高越好，下箭头表示越低越好。前四行和正文是同一批结果。下面几行用来检查颜色、位置以及极端回答能解释多少。一律说还在外面也能拿到 9/16，所以不能只看总分。按外观、颜色或位置匹配时，判断门槛用其他录像校准。

**放入就划掉**　每放入一件，就划掉最早取出的那一件，不管它是谁。

**只比外观**　CLIP 把局部图片转成数字，选最像且达到门槛的原物，判它已回。

**外观＋回看原位**　先比外观。若原位置仍有相似图块，同时手里另有一件，就撤销这次归还匹配。

**只按次数猜**　遮住当前录像，只看取放次数。在另外 15 段里找次数相同的，猜最常见的未归位取出序号。没见过该组合就全选。

**全算在外**　始终返回每件取出物，检验“从不报齐”是否有用。

**全算收齐**　始终返回空清单。

**只比位置**　比较取出与放入时物体框中心的距离，近的优先匹配。

**只比颜色**　只比较局部图中各种颜色所占比例。

**颜色＋回看原位**　先比颜色，再用相同的原位核验排除错配。

**位置＋回看原位**　先比位置，再用相同的原位核验排除错配。

**为什么次数能猜中 13 段？** 7 段一出一入全是替换。8 段两出两入中，6 段收齐，2 段两件都没回来。还有 1 段两出一入。猜常见答案能命中前两组的 7＋6 段。此对照为观察数据后添加，不能据此比较通用能力。

**耳机复查怎么做？** CLIP 是图像与文字对齐模型，这里只用了图片特征。两张局部图的余弦相似度 0.938 反映外观相似，不能理解为同一件的概率。复查时，在原位置上下左右 12 像素内找相似灰度图块，避开手中放入物。局部匹配分 0.881 超过门槛 0.80，取消归还。调到 0.90 就改不对这例。两种分值来自不同计算，不可直接比较。

## 备查三　实际验证到了哪一步？

**两段证据怎样用？** 这是 P06 的另一间厨房，和 P03 的白色绿边砧板分开看。

![三段真实片段中的木砧板甲和蓝色砧板乙](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/boards.jpg)

木砧板甲在 [01:46](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-board-from~106) 从微波炉上方被拿到台面，[17:09](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-board-sink~1029) 又被移至水槽。[31:00](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#v-board-back~1860) 放回的是蓝砧板乙。问截至 31:05 原砧板去哪了，应返回前两段，第三段排除误认。水槽是最后记录到的位置。

- **上次的轮子**。第 20 秒给出桌上的 Q，追查第 2 秒。A、B 对应桌上 W1、W2，C、D 对应车上 W3、W4。外观先选 A。只有假设桌上两只没有交换，才可排除 A、B。C、D 仍未决。两个机位属于同一次录制。
- **本次的输入边界**。目标任务从参考图、文字和原始视频开始。目前用 OmniST 已选事件、裁剪和来源，按每段一个主体核对未归位的取出片段。换胎单独说明概念，耳机计入 16 段。完整的文本理解、自动找动作和去向检索尚未端到端测试。
- **回查与撤证**。真实图像补查改对耳机一例。另在 20 个主体上模拟撤回 30 条身份判断，23 次仍需核实，7 次其他线索足够。模拟中由作者标注提供身份依据，不能当作 23 次自动纠错。
- **是否必须看图**。另用 HD-EPIC 构造 50 个多物问题。已知类别、动作起止和地点后，按相同地点连接最近一次移动就能找对 50 份清单，加上最后移动片段能对 46 份。这些题都非空，仍缺少收齐和困难替换对照。
- **是否已有同类研究**。截至 2026 年 12 月 14 日，已核对的研究中未确认完全相同的组合评测。部分检索请求失败。“未知清单的证据片段检索”和“同路线替换与逐件证据更新”是拟验证差异。若完整跟踪后查表已能同成本解决，应收窄为应用评测。

## 备查四　论文、数据集与方法对照

数据集提供录像和标注。基准还规定题目、答案和评分方式。方法是解决题目的程序或模型。下列链接均指向论文。

**Assembly101 · 多视角活动数据集**  
[Assembly101: A Large-Scale Multi-View Video Dataset for Understanding Procedural Activities](https://arxiv.org/abs/2203.14712)  
上次玩具车录像的来源。

**OmniST · 数据集与评测基准，Atlas · 方法**  
[Tracking Objects Through Assembly and Decomposition](https://arxiv.org/abs/2611.26269)  
在组装和拆分时跟踪身份。换胎、耳机及 16 段评测取材于此。

**HD-EPIC · 第一视角视频数据集**  
[HD-EPIC: A Highly-Detailed Egocentric Video Dataset](https://arxiv.org/abs/2502.04144)  
提供物品移动、起止时刻和场所标注。洗碗机问题是我们按记录构造的。

**DeepImageSearch · 检索任务，DISBench · 基准**  
[DeepImageSearch: Benchmarking Multimodal Agents for Context-Aware Image Retrieval in Visual Histories](https://arxiv.org/abs/2602.10809)  
借鉴用其他视觉记录判断候选片段是否仍相关。

**VHop · 数据生成框架与基准，VHop-Router · 检索方法**  
[Learning to Route in Visual Space via Multi-Step Embedding Retrieval](https://arxiv.org/abs/2609.38743)  
借鉴多步视觉检索。这里仅实现了一步原位复查。

**RePin · 评测基准**  
[RePin: Benchmarking Interaction-Grounded Object Memory in Egocentric Video](https://arxiv.org/abs/2612.01173)  
根据过去一次使用找到特定物品、位置与方向。我们把来源作为查询，物品与数量未知。

**CLoVR-Bench · 基准，HOLMES · 推理框架**  
[From Finding to Linking: Benchmarking and Advancing Cross-Long-Video Reasoning for Multimodal LLMs](https://arxiv.org/abs/2612.09789)  
已研究跨长视频身份关联与纠错。当前先导实验每题只用一段录像。

**Whareformer · 跟踪方法**  
[Whareformer: Learning to Track What is Where in Long Egocentric Videos](https://arxiv.org/abs/2607.08537)  
跟踪长视频中的物品位置，是完整跟踪后查表的参考。

**CoMem · 跟踪方法**  
[Learning from Competing Memories for Egocentric 3D Object Tracking](https://arxiv.org/abs/2612.14935)  
保留多种可能的身份对应，减少一次错配的后续影响。

**RetractBench · 评测基准**  
[RetractBench: Measuring, Explaining, and Repairing Answer Retraction Failures in Streaming Video MLLMs](https://arxiv.org/abs/2612.12398)  
研究后续画面改变原判断时能否撤回答案。

**EgoIDK · 评测基准**  
[EgoIDK: Benchmarking Abstention under Missing Visual Evidence in Egocentric Videos](https://arxiv.org/abs/2612.11598)  
研究视觉依据不足时能否回答不知道。

**数据出处**　[OmniST 拆装标注与实拍帧](https://huggingface.co/datasets/ch3ryllam/OmniST) · [HD-EPIC 移动与身份标注](https://github.com/hd-epic/hd-epic-annotations/tree/9a47a428a90d83a2fd5d87356afe97bef5649989/scene-and-object-movements) · [DISBench](https://github.com/RUC-NLPIR/DeepImageSearch/tree/main/DISBench)

**素材说明**　小车取自 Assembly101 双机位样片。厨房录像来自 [HD-EPIC 团队](https://hd-epic.github.io/site/)，按 [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) 用于非商业研究展示，已截取、缩小、降帧和静音。OmniST 录像已转为静音演示版。各片播放键按演示版帧率定位，原动作判断依据发布的身份标注。

换胎序列 0KDMdYww4VE，A、B 对应作者编号 5、4。耳机序列 swap_earbuds，A、B 对应 1、2。框线与清单图用于讲解。各段编号独立。
