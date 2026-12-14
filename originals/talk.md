# 原来那件，回来了吗？从视频中找出未归位的原件

**收工时，只知道用过这个器材箱，说不出漏了什么。能否让系统找出还在外面的原件，直接给出取走和最后移动它们的录像？**

[整页演示](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/)　[输入输出](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#taskview)　[耳机纠错](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#ear)　[逐行读表](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#results)　[动态清单](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#kitchen)　[原片导览](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/#movie)

## 01　输入什么，返回什么？

**输入**　来源参考图或圈定的容器、一段录像和带时限的请求。例如“从 05:32 到 08:26，从这台洗碗机取出的东西，哪些还没放回？”

**输出**　刨丝器、大碗、咖啡壶。每件附取出和最后移动的片段、最后记录到的地点。只移动一次就共用一个片段。已收齐则清单为空，身份不明的单列待核实。

## 02　为什么从一只轮子扩展到整套清点？

![换胎时，原轮 A 留在地上，装上的是 B](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/wheel.jpg)

上次指定[玩具车的一只轮子](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/)查来源，最后还剩两只候选。这次只指定整辆车，让系统自己查哪些原件没装回去。看这段真实换胎录像，左图手里的 A 仍在右图左下角，车上装的是 B。换胎很正常，但若设备各有校准记录，同型号补齐也值得追查原件。

## 03　验证一　能纠正一次认错吗？

![同一时刻，桌上有 A，手里有 B](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/ear.jpg)

先看左图盒子右边的 A，再看右图手中的 B。只比外观，程序把两只认成一只，误报已齐。让程序复查右侧桌面，发现 A 和 B 同时在场，便撤销匹配，找回第 50–74 帧 A 的取出片段。若桌面被挡住，保留取出记录，归还状态改为待核实。

## 04　验证二　能稳定地找全吗？

16 段录像，每段选一个来源，在最后一次放入后核对。**10 段没收齐，6 段已收齐。** 本轮已给动作和物体区域，只测清单能否找对。

| 判断办法 | 整份找对 ↑ | 漏报未齐 ↓ | 误报缺件 ↓ | 找错或漏选 ↓ |
| --- | --- | --- | --- | --- |
| 放入就划掉 | 6/16 | 9/10 | 0/6 | 1/16 |
| 只比外观 | 8/16 | 1/10 | 5/6 | 2/16 |
| 外观＋回看原位 | 9/16 | 0/10 | 5/6 | 2/16 |
| 只按次数猜 | 13/16 | 2/10 | 0/6 | 1/16 |

看第三行。16 段里 9 段全对，10 段未齐中 0 段被报成已齐，6 段已齐中有 5 段让人白找。另 2 段知道有遗漏，却找错或没找全。**9＋0＋5＋2＝16。**

- 放一件就划掉一件，10 段未齐中有 9 段会让人提前停止寻找。
- 比较中间两行。加上原位复查，从 8 段对到 9 段，只纠正了耳机一例。
- 不看画面，按相同出入次数下其他录像的常见答案猜，竟然对 13 段，却漏掉换表带和换积木两段。当前题目有规律可猜。

## 05　验证三　同一段录像，为什么清单会越变越短？

从 05:32 开始记。取到机外就加入清单，同一件回到这台机器里才划掉。按动作完成时更新。机内挪动不算取出，从灶台来的奶锅也不能抵消任何一件。

![按 HD-EPIC 移动标注回放六件原物的去向](https://pandaxiong-jingzhao.github.io/video-object-provenance-demo/originals/checklist.gif)

| 暂停看清单 | 本次变化 | 此时仍要找的原物 |
| --- | --- | --- |
| 07:30 | 取出 6 件 | 白碗、刨丝器、大碗、咖啡壶、小碗、砧板 |
| 07:37 | 放回白碗、小碗，剩 4 件 | 刨丝器、大碗、咖啡壶、砧板 |
| 08:26 | 砧板放回，剩 3 件 | 刨丝器、大碗、咖啡壶 |
| 08:43 | 其余 3 件放回 | 无，清单为空 |

**现场看三段，共约半分钟。** [07:31–07:37 看双手把两只碗放进碗架](https://youtu.be/ksIwSq7DgNk?t=451)。[08:08–08:16 看右手白色绿边的砧板](https://youtu.be/ksIwSq7DgNk?t=488)。[08:27–08:44 看最后三件，留意黑柄咖啡壶](https://youtu.be/ksIwSq7DgNk?t=507)。

07:30 应该搜到砧板的取出片段，08:26 它已归位，这段就应退出结果。**后续画面改变了早先片段是否相关。** 厨房例子用 HD-EPIC 标注回放，未计入 16 段。

## 06　下一步要验证什么？

[OmniST](https://arxiv.org/abs/2611.26269) 已测拆装跟踪，[RePin](https://arxiv.org/abs/2612.01173) 已测从一次使用找到指定物品。我们只给来源，让系统自己找全清单，逐件提供证据。借鉴 DeepImageSearch 的上下文检索和 VHop 的多步检索，先找取出、再查归还，遇到冲突再补看。

下一组让次数、路线和位置尽量一致，只改放回哪一件。比较完整跟踪后查表和按需回看，检查谁找得全、误报少、看得省。现有证据支持继续做对照，尚未证明全球首创。

## 备查一　每件物品具体在哪几秒？

[打开 HD-EPIC 原片 P03-20240216-205923](https://youtu.be/ksIwSq7DgNk?t=332)。全长约 24 分 23 秒。下表点击时间会从动作开始附近播放，看到区间右端即可暂停。起点向下、终点向上取整到秒，清单用原始小数秒计算。

| 从洗碗机取出的原物 | 取出片段 | 放到了哪儿 | 同一件放回片段 |
| --- | --- | --- | --- |
| 白碗 | [05:36–05:44](https://youtu.be/ksIwSq7DgNk?t=336) | 台面 1 | [07:32–07:35](https://youtu.be/ksIwSq7DgNk?t=452) |
| 刨丝器 | [05:38–05:44](https://youtu.be/ksIwSq7DgNk?t=338) | 台面 2 | [08:31–08:33](https://youtu.be/ksIwSq7DgNk?t=511) |
| 大碗 | [05:44–05:48](https://youtu.be/ksIwSq7DgNk?t=344) | 台面 3 | [08:27–08:37](https://youtu.be/ksIwSq7DgNk?t=507) |
| 咖啡壶 | [06:22–06:29](https://youtu.be/ksIwSq7DgNk?t=382) | 台面 1 | [08:33–08:43](https://youtu.be/ksIwSq7DgNk?t=513) |
| 小碗 | [06:30–06:36](https://youtu.be/ksIwSq7DgNk?t=390) | 台面 1 | [07:34–07:37](https://youtu.be/ksIwSq7DgNk?t=454) |
| 砧板 | [06:53–07:01](https://youtu.be/ksIwSq7DgNk?t=413) | 台面 2 | [08:08–08:15](https://youtu.be/ksIwSq7DgNk?t=488) |

容易看错的两处。[06:40 左右进入洗碗机的奶锅](https://youtu.be/ksIwSq7DgNk?t=397) 从灶台来，不能划掉六件中的任何一件。[08:19–08:26 的砧板调整](https://youtu.be/ksIwSq7DgNk?t=499) 起点和终点都在机内，所以 08:26 仍只剩三件。最后三项动作有重叠，完成顺序是刨丝器约 08:32.7、大碗约 08:36.0、咖啡壶约 08:42.7。

## 备查二　怎样读懂四种结果？

假设拿走两支探头甲和乙，只有乙回来。系统只列甲才全对。返回空清单会让人误以为已齐。只列乙或两支都列，属于找错或漏选。若甲乙其实都回来却仍报缺甲，属于误报缺件。表里“漏报未齐”就是把还有东西在外的录像误报为收齐。

| 判断办法 | 整份找对 ↑ | 漏报未齐 ↓ | 误报缺件 ↓ | 找错或漏选 ↓ |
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

**两段证据怎样用？** 在另一段录像中，砧板甲在 [01:46](https://youtu.be/CfD8JwSTawk?t=106) 从微波炉上方被拿到台面，[17:09](https://youtu.be/CfD8JwSTawk?t=1029) 又被移至水槽。[31:00](https://youtu.be/CfD8JwSTawk?t=1860) 回去的是乙。问截至 31:05 原砧板去哪了，应返回前两段，第三段用来排除误认。水槽是最后记录到的位置。

- **上次的轮子**。第 20 秒给出桌上的 Q，追查第 2 秒。A、B 对应桌上 W1、W2，C、D 对应车上 W3、W4。外观先选 A。只有假设桌上两只没有交换，才可排除 A、B。C、D 仍未决。两个机位属于同一次录制。
- **本次的输入边界**。目标任务从参考图、文字和原始视频开始。目前用 OmniST 已选事件、裁剪和来源，按每段一个主体核对未归位的取出片段。换胎单独说明概念，耳机计入 16 段。完整的文本理解、自动找动作和去向检索尚未端到端测试。
- **回查与撤证**。真实图像补查改对耳机一例。另在 20 个主体上模拟撤回 30 条身份判断，23 次仍需核实，7 次其他线索足够。模拟中由作者标注提供身份依据，不能当作 23 次自动纠错。
- **是否必须看图**。另用 HD-EPIC 构造 50 个多物问题。已知类别、动作起止和地点后，按相同地点连接最近一次移动就能找对 50 份清单，加上最后移动片段能对 46 份。这些题都非空，仍缺少收齐和困难替换对照。
- **能否声称首创**。截至 2026 年 12 月 14 日，已核对的研究中未确认完全相同的组合评测。部分检索请求失败。“未知清单的证据片段检索”和“同路线替换与逐件证据更新”是拟验证差异。若完整跟踪后查表已能同成本解决，应收窄为应用评测。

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

换胎序列 0KDMdYww4VE，A、B 对应作者编号 5、4。耳机序列 swap_earbuds，A、B 对应 1、2。框线与清单图用于讲解。各段编号独立。
