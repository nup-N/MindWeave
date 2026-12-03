# MindWeave 理论基础：双时间尺度脑启发个人 AI — 深度研究报告

> 研究日期：2026-12-03 | 范围：2024–2026 最新进展 + 经典基础 | 性质：理论 groundwork，非产品计划
> 阅读方式：每节先给**中文结论**，再列机制细节与关键论文。证据等级：**● 已确立**（多方法、多物种/多实验室重复）｜**◐ 新兴/待复现**（2024–2026 单篇高影响力论文，多为小鼠）｜**○ 假说/争议**（理论模型或证据冲突）。
> 凡标“小鼠/离体/预印本”的结论，不可直接外推到人类个人 AI；凡标“推论”的，是本报告从机制到 MindWeave 的映射建议，不是原始论文的主张。

## Summary（总览：一句话 + 设计总原则）

大脑不是用一个学习率学会一切的。它用**两套互补系统 + 三层门控 + 两段睡眠**解决稳定性–可塑性困境：

1. **快系统（海马）**当天立刻记 episodic 细节，表征稀疏、模式分离；**慢系统（新皮层）**在数天–数月里用交错回放慢慢抽统计结构。两者不是快慢两个数据库，而是**一次编码、两次巩固**：清醒时海马打标签（tag），睡眠时才决定哪些进长期结构。
2. **写权限是挣来的，不是默认的**：弱事件只留一个会衰减的“标记”；只有在时间窗内（经典为数十分钟–3 小时，离体新证据可达 9 小时）遇到强事件提供的可塑性相关蛋白（PRP），标记才能被“捕获”固化。没有强事件，弱记忆就应被遗忘——遗忘是设计，不是 bug。
3. **睡眠做两件相反的事**：NREM 用慢振荡–纺锤波–尖波涟漪三重耦合做**高保真回放 + 选择性强化**；REM 在低去甲肾上腺素、高乙酰胆碱环境下做**生成式重组 + 情绪脱钩 + 泛化**；同时全脑做**选择性突触下调（SHY）**——弱突触按比例缩小、最大最稳的突触豁免，腾出学习容量。
4. **保护旧知识有三道防线**：齿状回稀疏化/模式分离、新神经元驱动的 engram 重组与 gist 化、皮层内**近正交子空间**（图式只占决策子空间，刺激子空间自由变化）。
5. **提取不是只读操作**：只有**中等预测误差**才 destabilise 并更新记忆；无误差则稳定，大误差则另建新记忆。图式一致的信息可走快速通道直接进皮层，不一致的必须走慢速海马路径。

**对 MindWeave 的总启示**：不要只做“快写缓存 + 慢速微调”。缺失的关键件是：**清醒打标签 → 睡眠选拔 → 双相巩固（NREM 保真 + REM 生成）→ 选择性下调/剪枝 → 预测误差门控的再巩固**，以及**图式一致性路由**。第 6 节列出已建成什么、缺什么。

---

## Findings

### 1. 互补学习系统 CLS：海马快 / 新皮层慢

#### 1.1 经典分工 ●

- **问题起源**：单网络快速学习新 episodic 内容会灾难性遗忘旧知识（McCloskey & Cohen 1989）；慢速学习能抽结构但记不住单次事件。McClelland, McNaughton & O'Reilly（1995）提出用两套系统分工解决这一 trade-off。
- **海马（快）**：一次经历即可编码，表征稀疏、 conjunctive（把“人–地–时–物”绑成一个整体）、模式分离程度高；是**索引/指针**，不是长期仓库本身。损伤海马 → 新 episodic 记忆无法形成，但旧语义记忆保留。
- **新皮层（慢）**：表征重叠、分布式、统计性；通过**交错回放（interleaved replay）**——新旧经验混合、小步多次——逐渐抽取跨经验的规律，避免一次写入冲掉旧结构。
- **回放是转移算子**：清醒与睡眠中的海马回放把 episodic 痕迹反复“重播”给皮层，皮层在重播中做统计学习。经典证据：Wilson & McNaughton（1994）睡眠中 place cell 共激活重现；Skaggs & McNaughton（1996）序列回放。

#### 1.2 2016 年更新：CLS 不是“快慢”二字能概括的 ●

Kumaran, Hassabis & McClelland, *Trends in Cognitive Sciences* 2016（“What Learning Systems do Intelligent Agents Need? CLS Theory Updated”）对 1995 版做了三处关键修正，至今仍是 MindWeave 应以之为准的版本：

1. **回放不只是“重播统计”，而是目标加权**：回放可被奖励/新奇调制，重新加权经验分布，使巩固服务于 agent 的目标，而非环境频率。这直接对应 MindWeave 的回放优先级（reward / 用户反馈 / 惊奇度加权）。
2. **海马自身也能泛化**：通过多个 episodic 痕迹的**循环激活（recurrent activation）**，海马可发现经验之间的链接、支持推理与泛化——泛化不是皮层的专利。
3. **皮层也可以学得快**：信息与已有图式一致时，新皮层学习可以很快（见 §5 图式快速通道）。“慢”是有条件的，不是皮层的本质属性。

> 来源：https://www.cell.com/trends/cognitive-sciences/abstract/S1364-6613(16)30043-2 （2026-12-03 实测摘要）

#### 1.3 2024–2026 的更新与挑战

| 进展 | 内容 | 等级 |
|---|---|---|
| **海马内也有 CLS** ◐ | Schapiro 等人的模型：海马内两条通路分工——经齿状回–CA3 的三突触通路学单个 episode（稀疏、分离），内嗅皮层直达 CA1 的单突触通路学统计规律。Trade-off 可在海马内部解决，不必等到皮层。见 Kang & Toyoizumi 2024（§4）。 | 模型 + 大鼠 CA3 验证 |
| **生成式 CLS** ◐ | Spens & Burgess, *Nature Human Behaviour* 2024：海马快速编码 episode 后，回放训练皮层的**生成模型**；记忆是“图式预测 + 海马独特细节”重构出来的，巩固越久，图式扭曲越大——这是效率特征，不是缺陷。 | 理论模型，整合性强，待直接验证 |
| **CLS 是否必需？一系统挑战** ○ | Hewson, Sloman & Dubova, arXiv 2024《One system for learning and remembering episodes and rules》：表征容量足够大时，单一系统也能同时学 episode 与规则；灾难性遗忘可能源于容量限制，而非过程本身不兼容。 | 预印本、行为 + MLP 实验；未推翻 CLS 的神经证据，但提醒 MindWeave：**双系统是充分条件，不是逻辑必需**——小模型上“容量换分工”可能成立，但要付出可解释性与遗忘控制的代价 |
| **元学习涌现 CLS** ◐ | Zhou & Schapiro, CCN 2024《Emergence of complementary learning systems through meta-learning》：元学习自动学出分层的学习率与稀疏度，涌现出类 CLS 分化。提示：双时间尺度不必手工硬编码，可作为元学习目标出现。 | 会议论文，ANN 实验 |

**MindWeave 推论**：保留“快 episodic 索引 + 慢语义结构”双库是合理的，但不要把分工做死——应设**三条通路**：（a）快写 episodic；（b）慢速统计蒸馏；（c）图式一致时的快速皮层直通（§5）。回放优先级应显式包含目标/奖励权重，而非均匀采样。

---

### 2. 睡眠巩固：NREM / 尖波涟漪 / 回放 / REM / 突触稳态假说

#### 2.1 NREM：三重耦合是时间脚手架 ●

- **慢振荡（SO, ~0.5–1 Hz）** gating UP state；**纺锤波（~12–16 Hz）**定时间窗；**尖波涟漪（SWR, ~80–120 Hz）**嵌在纺锤波谷中。三者耦合把海马重播精确同步到皮层可塑性最高的时刻。
- 证据：Staresina 等，*Nature Neuroscience* 2023；Hahn 等，*eLife* 2024 Bayesian meta-analysis——SO–纺锤波耦合是可靠的巩固生物标志，但**效应量中等，且耦合相位比单纯共现更重要**。
- 近期综述（Chen et al., *Dialogues in Clinical Neuroscience*, 2027 年刊，2026-10-15 在线）：https://pmc.ncbi.nlm.nih.gov/articles/PMC13674668/ ——NREM 负责 labile 海马记忆向皮层的转移与稳定；REM 负责整合与情绪处理；两者协同而非简单分工。

#### 2.2 回放什么、选什么、剪什么

**回放什么 ◐/●**：回放是时间压缩的神经序列重激活（经典约 20 倍压缩，但 2025 年 Mallory 等，*Science* 发现速度谱远比这丰富）。早期回放偏当前/未来轨迹，后期偏过去经验，且需要皮层输入；回放之间存在**自我回避**（停止后 ~3 秒内避免重复同一路径），由连续吸引子 + 神经元疲劳产生。

**选什么——2024 年的关键突破 ◐**：Yang 等，*Science* 2024, 383:1478–1483：
- 清醒时奖励消费期间的 SWR 会“标记”其前后的 trial block；**白天跟随 5–20 个 SWR 的事件，夜间睡眠中被优先回放并巩固；几乎没有 SWR 的事件则不被巩固**。
- 这是**两阶段选择**：清醒 SWR 打标签 → 睡眠 SWR 巩固已标记的子集。这是 STC（§3）在系统层面的对应物。
- 来源：https://pmc.ncbi.nlm.nih.gov/articles/PMC11068097/ （小鼠，6 只，4,469 个 CA1 细胞）

**不是所有 SWR 都在巩固 ◐**：Robinson 等，*Neuron* 2025——只有少数**大振幅 SWR**与海马–前额叶真实再激活相关，且在新学习后睡眠中选择性增多；光遗传增强大 SWR 可让小鼠记住本会遗忘的短暂遭遇，甚至恢复认知受损小鼠的巩固。**启示：回放应有置信度/幅度阈值，只有高置信回放才触发权重更新。**

**回放可以没有涟漪 ◐**：Widloski & Foster, *Nature Communications* 2025——海马可在无 SWR 时回放长空间序列；SWR 更像是给一部分回放“加标签”，而非回放的必要条件。**启示：MindWeave 应分离“回放”（重处理）与“标记/巩固触发”两个概念。**

**新旧如何不互相冲掉——2025 年微结构 ◐**：Chang 等，*Nature* 2025, 637:1161–1169：
- NREM 内存在约 1 分钟周期的瞳孔振荡微结构：**瞳孔收缩期 SWR 主要回放新近经验，瞳孔扩张期主要回放旧记忆**；闭环破坏收缩期 SWR 只损害新记忆回忆，破坏扩张期无行为效应。
- 收缩期以外源兴奋输入为主，扩张期以局部抑制募集为主。作者称这是防止灾难性遗忘的“中间时间尺度”。
- 来源：https://pmc.ncbi.nlm.nih.gov/articles/PMC12107872/ （小鼠；人类是否有同类瞳孔微结构未证实）

**剪什么——巩固–重置平衡 ◐**：Karaba 等，*Science* 2024——CA2 锥体细胞 → CCK+ 篮状细胞产生**BARR（动作电位 barrage）**，抑制 SWR 刚再激活过的同一 CA1 assembly；学习后 SWR 再激活先升后回基线，沉默 CCK+ 细胞则 abolish 这一重置并损害巩固。**睡眠不只加强，还要主动“冷却”已排练够的记忆，腾出神经元给明天。**

**交错是关键 ◐**：Golden 等，bioRxiv 2025——慢波睡眠单个 UP state 内**交错回放新海马痕迹与熟悉皮层痕迹**（新在 UP 边界，旧在 UP 中段），使新记忆嵌入旧皮层池而不干扰。这是 CLS“交错学习”在单个慢振荡周期内的实现。

#### 2.3 REM：与 NREM 定性不同 ○/◐

- **神经化学**：REM 是高乙酰胆碱、低单胺（去甲肾上腺素/5-羟色胺近乎静默）状态；theta（6–12 Hz）同步边缘–前额–海马环路，PGO 波整合情绪与程序记忆。
- **功能画像**（综述共识 ● 方向，机制 ○）：REM 优先处理情绪记忆、抽 gist/规则、把新信息整合进已有图式、促进程序技能自动化；并使已巩固的皮层痕迹**逐渐脱离海马**（去情境化），从而泛化。
- **“睡着记住、睡着忘记”假说**（Walker 2009, SFSR）：REM 在保留记忆内容的同时削弱其情绪负荷。2024 年人类证据：含 REM 的午睡增强情绪刺激的泛化（Reichardt 等，*J Sleep Res* 2024）；REM 损害情绪记忆的特异性回忆、增强威胁信号识别（Lerner 等 2021）。
- **REM 不是 NREM 的重复**：2025 年 *Communications Biology* 论文指出 SWS 与 REM 对情绪记忆巩固都有贡献，且 TMR 收益与 REM×SWS 时间的**乘积**相关——提示两者是乘法协同，缺一不可。
- **对抗/生成式解释 ○（假说，非定论）**：Hoel, *Patterns* 2021《The overfitted brain: Dreams evolved to assist generalization》——梦是大脑用随机活动生成的**损坏/分布外感官输入**，防止白天学习过拟合；梦越 bizarre，越是有效的正则化。来源：https://pmc.ncbi.nlm.nih.gov/articles/PMC8134940/ 。这是优雅的理论假说，有 ML 类比支持，但**没有直接实验证明梦的内容本身提高泛化**；与之竞争的解释是 wake-sleep 算法式的生成–识别对齐（Hinton 等）。MindWeave 应把 REM 建模为“生成式重组 + 对抗压力测试”，但标注为假说驱动的设计选择。

#### 2.4 突触稳态假说 SHY（Tononi & Cirelli）● 核心证据强，细节仍有争议

- **主张**：清醒学习使全脑突触净增强（耗能、占空间、饱和可塑性、降低信噪比）；睡眠（主要是 NREM 慢波）做**全局按比例下调（downscaling）**，恢复到能量可持续的基线，是“可塑性的代价”（Tononi & Cirelli, *Neuron* 2014）。
- **最强证据**：de Vivo 等，*Science* 2017, 355:507–510——3D 电镜重建小鼠运动/感觉皮层 **6,920 个突触**，睡眠后轴突–棘突界面（ASI）平均 **−18%**，且与大小成比例（scaling）；但**选择性**：只发生在约 80% 的中小突触，最大的 20%（最稳定的痕迹）被豁免。来源：https://pmc.ncbi.nlm.nih.gov/articles/PMC5313037/
- **2024 年更新**：Squarcio, Tononi & Cirelli, *Eur J Neurosci* 2024——睡眠后皮层 GluA1-AMPA 受体标志物降低，**关键依赖 NREM 而非 REM**；睡眠剥夺后 5 小时恢复睡眠即足以 renormalize。来源：https://pubmed.ncbi.nlm.nih.gov/38973508/
- **争议/边界 ○**：SHY 与“睡眠主动巩固”（回放强化特定突触）表面上冲突，实则可调和——**下调是全局按比例的，相对差异保留**：被回放强化的突触下调得少甚至不上调，弱/无关突触下调得多，信噪比反而提高（“smart forgetting / down-selection”）。Diering 等 2017 与 de Vivo 在“优先下调小突触还是大突触”上有分歧；人类直接证据仍有限（多为啮齿类 + 间接 EEG/分子标志）。
- **MindWeave 推论**：巩固夜不能只有“加强”，必须有**按比例全局下调 + 豁免最强连接**的一步，否则长期运行必然饱和。这是多数 AI“睡眠”实现最缺的一环（见 §6）。

#### 2.5 靶向记忆再激活 TMR ●（可干预性的证明）

Gervasi 等，*npj Science of Learning* 2024 综述：https://pmc.ncbi.nlm.nih.gov/articles/PMC11018807/
- 学习时把内容与气味/声音线索绑定，睡眠中重放线索即可**偏置**哪些记忆被再激活；对陈述性、程序性、情绪记忆均有效；**既可促进记住，也可促进遗忘**（取决于方案）。
- 2024–2025 新进展：闭环刺激（在 SO UP state / 特定纺锤波相位给线索）效果更好；个性化 TMR（按个体提取表现调频率）对最难记忆尤其有效；TMR 是**特征选择性**的——增强物体的区分性特征，同时损害类别共享特征（Siefert 等，*J Neurosci* 2024）。
- **MindWeave 推论**：TMR 是“外部线索可编程巩固”的存在证明——对应到 AI，就是**用户提示/待办/关键词可作为巩固夜的偏置信号**，而非让巩固完全无监督运行。

---

### 3. 突触标记与捕获 STC：弱事件如何获得写权限

#### 3.1 机制 ●（离体确立，在体行为学支持）

Frey & Morris, *Nature* 1997；Redondo & Morris, *Nat Rev Neurosci* 2011 formalize：

1. **弱刺激** → 早期 LTP（early-LTP，数小时内衰减）+ 在突触上设一个**局部、暂时的“标记”（tag）**。标记本身不需蛋白质合成，设标记 ≠ 表达 LTP（两者可分离）。
2. **强刺激** → 晚期 LTP + 在同一神经元内合成**可塑性相关蛋白（PRP）**（蛋白质与 mRNA，扩散性）。
3. **捕获**：若 PRP 到达时标记仍活跃，弱突触“捕获”PRP，早期 LTP 转为蛋白质合成依赖的晚期 LTP，持久化。否则标记衰减，弱记忆消失。
4. **关键约束**：弱与强事件必须作用于**同一神经元集合/重叠网络**（不同脑区的新奇刺激不能 rescue 海马弱记忆；岛叶的弱味觉厌恶只能被同样 engage 岛叶的新奇味道 rescue）；PRP 有限，邻近突触间存在**竞争**，同一树突分支内的突触优先获胜（空间局域性）。

#### 3.2 时间窗：经典 vs 2025 年扩展

| 范式 | 经典窗口 | 来源 |
|---|---|---|
| 弱→强（标记先设） | 标记约 1 小时内衰减（离体切片 ~90 分钟，在体更短） | Dunsmoor 等 2022 综述 |
| 强→弱（PRP 先备） | PRP 可用约 2–3 小时 | 同上 |
| 行为学“半影”（penumbra） | 弱事件在强事件前后 **30 分钟–2 小时**内最易被 rescue，>3 小时无效 | 同上 |
| **2025 扩展** ◐ | Chong 等，*Communications Biology* 2025：强→弱范式下 **9 小时间隔仍可成功 STC** | 离体海马切片；是否适用于在体/行为仍未知，不可直接当作 MindWeave 的窗口参数 |

综述来源：Dunsmoor, Murty, Clewett, Phelps & Davachi, *Trends in Cognitive Sciences* 2022, 26:782–795，https://pmc.ncbi.nlm.nih.gov/articles/PMC9378568/ （2026-12-03 实测全文）。该文还指出：多巴胺（D1/D5 受体）是行为标记的关键门控；蓝斑（LC）向海马的多巴胺投射（而非经典 VTA）可驱动标记效应；新奇、情绪、惊奇通过 DA/NE 调制标记。

#### 3.3 什么在“发 PRP”、什么在“设标记”

- **设标记的信号**：谷氨酸能传递、局部 CaMKII/肌动蛋白重组等（分子身份仍在完善中，2024 年 *Phil Trans R Soc B* 综述确认 PRP 的蛋白质/mRNA 身份已有更多确认，但标记的完整分子清单未定）。
- **发 PRP 的信号**：强事件 → 多巴胺/去甲肾上腺素 → BDNF–mTOR 通路 → 局部蛋白质合成。BDNF–mTOR 有**双相激活**：即刻波（用储存的 BDNF）与约 3 小时后的延迟波（需新合成 BDNF），两波都缺一不可（2025 年局部蛋白质合成研究）。
- **抑制性可塑性的补充 ◐**：Liao 等，*Nature Neuroscience* 2024——抑制性突触的 Hebbian STDP 可解释回放统计为何偏离经验分布（显著刺激可被招募进或抑制出 SWR），从而支持泛化。**巩固不只是“加强兴奋”，还包括“学会抑制什么”。**

#### 3.4 MindWeave 推论：把 STC 翻译成写权限协议

大脑的答案不是“所有经历都写长期库”，而是**两阶段提交**：

```
编码时： 每个新记忆带一个 tag（强度 ∝ 新奇/情绪/预测误差），tag 按时间衰减
强事件时： 产生一份有限的 PRP 预算（巩固算力/写入额度）
巩固时： 只有 tag 仍活跃 且 与强事件共享表征/同一簇 的弱记忆才能捕获 PRP → 固化
         否则 tag 过期 → 进入遗忘候选
         同一树突簇/同一主题簇内竞争 PRP，避免无差别固化
```

这是 MindWeave 与普通 RAG/记忆库最本质的区别：**RAG 是写时即永恒；STC 是写时只是候选，固化要另付代价。**

---

### 4. 模式分离、齿状回神经发生、正交图式子空间：如何保护旧知识

#### 4.1 齿状回模式分离 ●（机制确立，细节在修正）

- **经典模型**：内嗅皮层 → 齿状回（DG）→ CA3。DG 把输入稀疏化、去相关化（sparse coding，约 2–5% 颗粒细胞活跃），使相似输入变成近正交的输出，CA3 才能把它们存为不互相干扰的 attractor；CA3 的循环连接则负责**模式完成**（由部分线索恢复整体）。
- **2024 年的关键修正 ◐**：Kang & Toyoizumi, *Nature Communications* 2024, 15:647——CA3 同时存两种编码：经 DG 苔藓纤维的**稀疏去相关编码**（保持区分、模式分离）与经穿通通路的**稠密相关编码**（随存储增多而合并、形成概念）。同一记忆的两套编码各有用途；人工网络同时用两种编码（HalfCorr 损失）在“区分样例 + 建立概念”多任务上双赢。来源：https://toyoizumilab.riken.jp/taro/papers/kang24natcomn.pdf
  - **启示**：MindWeave 不应只追求“越分离越好”；应**双通道编码**：一条去相关通道保 episodic 精度，一条相关通道做概念合并。只建一条通道会在“记准”与“泛化”之间二选一。

#### 4.2 成人神经发生：啮齿类强、人类争议 ○（证据最薄的一环）

- **啮齿类 ●**：DG 终身产生新颗粒细胞；年轻神经元高兴奋性、高可塑性、稀疏连接；抑制神经发生损害空间辨别，操纵神经发生影响遗忘与认知灵活性。但“年轻神经元增加模式分离”这一经典解释受到挑战：Johnston 等 2016 与后续 RBM 模型指出，年轻神经元高兴奋性反而产生**更重叠**的编码、降低模式分离，却通过稀疏连接与侧抑制**减少顺行/逆行干扰**——功能可能是“降干扰”而非“增分离”。
- **人类 ○ 争议中，2025 年有重要进展但未终结**：
  - 否定方：Sorrells 等 2018、Paredes 等 2018——成人 DG 几乎无 DCX+ 年轻神经元；且 DCX 并非新生神经元特有标志（在杏仁核、内嗅皮层成熟神经元中也有表达）。
  - 肯定方：Boldrini 等 2018、Spalding 等 2013（¹⁴C 测年）提示持续产生；**Dumitru 等，*Science* 2025, doi:10.1126/science.adu9575**——结合单核转录组 + 免疫组化，在 0–78 岁人脑中鉴定出 DG 内增殖的神经祖细胞，证实祖细胞存在，但个体差异巨大（有人多、有人几乎没有）。
  - 2026 年综述（Loumpourdi, *Exploration of Neuroscience*）认为汇聚证据支持**低水平终身神经发生**，但速率远低于啮齿类。
  - **关键保留**：即使人类成人神经发生存在，其**对认知的因果贡献仍未知**（Disouky 等 2026 多组学工作亦承认这一点）。MindWeave 不应把“加新神经元”当作已证实的人类机制来背书；可把它当作**工程类比**（定期加入新容量单元、稀释旧 engram），并标注为类比。
- **神经发生与 gist 化 ◐**：Ko 等 2025（§5）发现，消除神经发生阻止 engram 重组、保持精确记忆；促进神经发生加速 gist 出现。神经发生可能是**主动遗忘/泛化**的机制，而非单纯“增加记忆容量”。

#### 4.3 正交/近正交图式子空间——2026 年灵长类证据 ◐（最新、最相关）

Tian 等，*Nature Communications* 2026（2026-01-29 在线；收稿 2024-11-08，接受 2026-01-14）：《Domain-specific schema reuse supports flexible learning to learn in the primate brain》，来源：http://nature.com/articles/s41467-026-68692-x

- **实验**：3 只雄性猕猴，学一系列视觉–运动映射任务，记录背外侧前运动皮层（PMd）数百神经元。
- **发现**：
  1. **图式的神经相关物（NCS）只存在于决策子空间**，不在刺激子空间；新任务（B、C）学得比第一个（A）快，重访 A 更快——NCS 被复用，且复用程度越强，学得越快。
  2. **决策子空间与刺激子空间近正交**，使稳定知识与任务独特变化互不干扰；把图式限制在特定功能域内，是解决稳定性–可塑性困境的方案。
  3. 相反任务（Reverse-A，同一图片要求相反按键）学得更慢——与旧图式冲突的新规则反而受拖累。
- **局限**：单脑区（PMd）、单任务族（视觉运动映射）、n=3 只猴；“近正交”是群体几何描述，不是因果操纵证明。**MindWeave 可借用的原理**：把**稳定图式（决策/策略子空间）与易变细节（刺激/表层子空间）投影到近正交方向**，新学习只在刺激子空间大步更新、在决策子空间做流形内微扰；冲突任务应被检测为“反图式”，走慢速重学而非强行复用。
- 与之呼应的 AI 侧：正交梯度/子空间方法在持续学习中已有（如正交权重修正），但**按功能域划分正交子空间、且只在决策子空间复用图式**的做法，在 LLM 个人记忆中尚未建成（见 §6）。

---

### 5. 记忆再巩固与系统巩固：提取何时 destabilise、何时更新、何时稳定

#### 5.1 再巩固经典发现 ●

Nader, Schafe & LeDoux, *Nature* 2000, 406:722–726——已巩固的恐惧记忆被提取后，回到**不稳定、蛋白质合成依赖**的状态；提取后立即注射蛋白质合成抑制剂 anisomycin 可抹除记忆，不提取则无影响。**记忆不是一次写定（write-once），而是每次提取都可能重写。**
- 后续：Lee, Nader & Schiller, *Trends in Cognitive Sciences* 2017 更新；Haubrich & Nader 2016 综述了边界条件争议（存储缺损 vs 提取缺损之争未完全解决）。

#### 5.2 触发器是预测误差，不是提取本身 ●/◐

2025 年两篇综述收敛到同一模型：

- Groves 等，*Trends in Neurosciences* 2025, 48:865–876：https://pubmed.ncbi.nlm.nih.gov/41047330/ ——海马向蓝斑（LC）报告惊奇，LC 信号编码预测误差（PE）大小，决定记忆命运：
  - **无/微小 PE** → 简单提取，记忆保持稳定；
  - **中等 PE** → destabilise，进入再巩固窗口，可被编辑；
  - **大 PE** → 不编辑旧记忆，另建新 episodic 记忆。
  - 呈**倒 U 形**：太小的惊奇不足以 destabilise，太大的惊奇被当作全新事件。
- O'Neill & Winters, *Neuroscience* 2026（2025-12-16 在线）, 594:31–41：https://pubmed.ncbi.nlm.nih.gov/41412371/ ——多巴胺是克服边界条件的关键：D1 受体拮抗阻断 destabilise，激动剂可促使本来抗 destabilise 的旧记忆进入可更新状态；显著新奇线索同样可克服边界条件。
- 人类 episodic 证据：Sinclair & Barense（2018）——不完整的提醒（视频在结果前中断）+ 惊奇，使记忆易受后续干扰而产生错误记忆，且效应是时间依赖的（符合再巩固的时间进程，而非单纯来源混淆）。
- **边界条件 ●**：记忆越老、越强、训练越密集，越难 destabilise；提取持续时间也有影响——短暂重暴露（约 3 分钟，恐惧条件反射）触发再巩固，长时间重暴露（约 30 分钟）触发**消退（extinction，新建抑制性记忆）**而非更新。两者不是同一过程，不可混淆。

#### 5.3 再巩固窗口与分子机制 ◐

- 窗口约**提取后 ~6 小时**（综述共识，依任务而异）；期间需要蛋白质降解（destabilise）+ 再合成（re-stabilise）两步；AMPA 受体亚基交换参与 destabilise。
- **2024 年新机制 ◐**：Ko 等（*Neuron* 2024，另一篇与 Nature 2025 同组的系统再巩固工作）——远程回忆招募的是**新的海马 engram 集合**，而非原始集合；成人神经发生沉默原始 engram，新 engram 融入当前情境信息，支持远程记忆更新。**启示：更新不应原地覆盖，而应建新版本 + 保留旧版本（版本历史）。**

#### 5.4 系统巩固：转移模型正在被改写 ◐

- **经典标准模型**：记忆随时间从海马依赖转为皮层依赖（数天–数月–数年），海马是临时仓库。
- **转化 account / 多重痕迹理论**：记忆不是“搬家”，而是**转化**——细节随时间丢失，gist/图式保留；每次回忆都可能产生新痕迹。
- **2025 年改写 ◐**：Ko, Rong, Ramsaran 等，*Nature* 2025, 643:735–743：https://pubmed.ncbi.nlm.nih.gov/40369077/
  - 系统巩固**不只转移，还重组海马 engram 自身**：随时间推移，海马 engram 神经元变得“滥交”（promiscuous），在与原始训练不匹配的相关情境中也被激活，指导行为；
  - 这一重组**依赖神经发生**：消除神经发生 → 保持精确记忆、阻止重组；促进神经发生 → 加速重组与 gist 出现；
  - 结论：系统巩固模型必须更新，加入“海马内重组导致记忆精度质变（精确 → gist）”。
  - （小鼠情境恐惧；人类是否同样以神经发生为驱动未证实。）
- **记忆随时间变“生成式” ◐**：Spens & Burgess 2024（§1.3）与 Bavassi 等 2024 的 segregation-to-integration（SIT）模型一致：新记忆先是**分离的**（孤立 ensemble），反复再激活后变为**整合的**（互联、嵌入语义网），更易在新情境中被调用。

#### 5.5 图式一致 vs 不一致：两条速度不同的路 ●

- **Tse 等，*Science* 2007, 316:76–82；2011, 333:891–895**（大鼠）：已有图式时，新信息可在 **48 小时内**快速同化进新皮层（mPFC），并伴随图式依赖的基因激活；无图式时需缓慢的海马依赖巩固。
- **人类**：van Kesteren 等，*Scientific Reports* 2023——图式一致信息巩固更快；编码后 vmPFC–海马连接预测长期保留的方式对一致/不一致项目不同；mPFC 起“门控”作用，评估新信息的图式兼容性。
- **SLIMM 模型**（van Kesteren 等；Sekeres 等，*Phil Trans R Soc B* 2024）：图式的三属性——由重复经验形成的适应性框架、加速新信息在编码/巩固/提取全程的处理、由互联皮层表征 + 海马/mPFC 支撑。模型提出两条通路：高图式共振 → VTA 多巴胺通路，mPFC 激活、海马只存“delta”（与图式不同的部分）、皮层直接更新、数小时内巩固；低共振 → LC 去甲肾上腺素通路，海马存完整 episode、需多日标准巩固。**该双通路的神经调质细节是模型提案，非定论**，但“共振连续谱 + 快速通道”本身有行为与影像支持。
- **睡眠中的图式**：Guttesen 等，*J Neurosci* 2025——SO–纺锤波耦合预测图式对记忆巩固的增益，纺锤波密度越高，图式依赖的稳定化越强。

**MindWeave 推论（再巩固协议）**：
```
检索时计算预测误差 PE = 新信息与 stored 记忆的失配度
  PE < θ_low      → 只读，不开写窗口
  θ_low ≤ PE < θ_high → 开再巩固窗口（~数小时），原地更新 + 保留旧版本
  PE ≥ θ_high     → 不更新旧记忆，新建独立条目（避免污染）
  记忆越老/越强 → θ_low 越高（边界条件）；多巴胺样显著性信号可临时降低阈值
  图式一致度高 → 走快速通道（少次回放、直接更新语义层，只存 delta）
  图式不一致 → 走慢速通道（多次交错回放、保持 episodic 完整）
```

---

### 6. 向 AI 的翻译：已建成什么、缺什么

#### 6.1 已建成（按成熟度排序）

| 机制 | AI 对应物 | 状态与代表工作 |
|---|---|---|
| 经验回放（experience replay） | DQN 式 replay buffer；持续预训练中混入旧数据 | ● 最成熟。Ibrahim 等 2024：**5% 回放 + 学习率重暖/再衰减**即可在 405M 与 10B 上匹配从头全量重训（英→德强分布偏移亦然）；Abbes 等 2025：25% 回放比同等算力换更大模型更划算，50% 则不划算。回放是“买保留”，不是免费的 |
| 双速学习 | 快 episodic 缓存 + 慢参数更新；LoRA adapter、记忆层 | ◐ 普遍但粗糙。WSCL（下）与 LatentEvolve 是较完整的双相实现；多数 agent 记忆仍是“RAG 外挂 + 冻结权重”，检索 ≠ 学习 |
| 睡眠样离线巩固 | WSCL、Sleeping LLM、LatentEvolve | ◐ 概念验证阶段，见下 |
| 生成式回放 / 做梦 | 生成回放（generative replay）、Dreamer 世界模型 | ◐ RL 中成熟（Dreamer/DreamerV3 用学到的 latent 世界模型做想象 rollout 训练策略），LLM 个人记忆中基本没有 |
| TTT（测试时训练） | TTT layers、TTT-NN | ◐ Sun 等 2024：隐状态本身就是一个学习器，用自监督梯度步在测试序列上更新；125M–1.3B 上匹配/超越 Transformer 与 Mamba，长上下文持续受益。Hardt & Sun, ICLR 2024：每测试输入检索 20 个近邻、微调 1 步即大幅改善。但 TTT 是**在线、无门控**的更新，没有 STC 式 tag/PRP、没有睡眠相、没有下调 |
| 事件分割 + 惊奇检测 | EM-LLM（ICLR 2025） | ◐ 用贝叶斯惊奇做事件切分 + 两阶段检索（相似度 + 时间重排），LongBench/Infinity-Bench 超 InfLLM，可检索 1,000 万 token，无需微调 |
| 睡眠防遗忘（ANN） | 无监督睡眠回放 + Hebbian 学习 | ◐ *Nature Communications* 2022：随机激活 + 局部 Hebbian 的睡眠样回放显著减少灾难性遗忘，尤其在小数据任务上；与 Golden 2025 的生物交错回放互相印证 |
| 记忆管理操作 | Generative Agents 式 ADD/UPDATE/DELETE/NOOP + recency/importance/relevance 评分 | ● 工业界事实标准，但**写策略是提示工程，不是学习**；新近有 RL 训练的记忆管理员（Memory-R1），仍缺预测误差门控 |

**三个较完整的“睡眠 AI”原型**（均需标注证据等级）：

1. **WSCL — Wake-Sleep Consolidated Learning**（Sorrenti 等，arXiv:2401.08623，https://arxiv.org/html/2401.08623v1 ）：清醒相动态冻结参数 + 短期 episodic 缓存；睡眠相分 NREM（回放短/长期记忆、巩固权重、强化重要连接、削弱不重要连接）与 REM（接触未见过的真实感官经验、“做梦”探索特征空间、为未来知识准备突触）。在 CIFAR-10 / Tiny-ImageNet / FG-ImageNet 持续视觉分类上优于基线。**局限**：视觉分类任务，未涉及语言/个人记忆；REM 是“未见过的真实样本”，不是生成式重组。
2. **LatentEvolve**（EMNLP 2026，CLS 启发）：冻结主干 LLM，白天 episodic 动量迁移 + 每 200 个查询一次夜间回放，把高置信轨迹蒸馏进轻量 latent weaver（Qwen-2.5-1.5B）。来源为会议论文笔记：https://en.papernotes.org/EMNLP2026/llm_agent/latentevolve_self_evolving_test_time_scaling_in_llms_via_latent_trajector/ （未读原始论文全文，细节以原文为准）。
3. **Sleeping LLM**（Zenodo 预印本，https://zenodo.org/records/18778766/files/4-Sleeping-LLM.pdf?download=1 ）：MEMIT 做清醒即时事实注入，SWS 用 per-fact LoRA 逐条巩固，REM 用合成多事实对话修复分布损伤；3B 上 REM 把 SWS 导致的困惑度上升削减 88%（+1.6% → +0.2%），8B 上单周期 80%、双周期 95% 巩固率。作者自报三个负结果：对齐税门控零通过、8B 上 REM 略升困惑度、困惑度随规模非单调。**预印本、未同行评审，数字不可直接采信为产品指标，但“双相优于单相”的方向与生物学一致。**

#### 6.2 缺口：什么尚未建成（MindWeave 需要补的件）

按“生物机制 → AI 现状 → 缺失程度”排列，★ 越多越关键：

| # | 生物机制 | AI 现状 | 缺口 |
|---|---|---|---|
| ★★★ | **STC：tag + 有限 PRP + 竞争 + 时间窗**（§3） | 无。记忆写入是即时的、无预算的；回放优先级是启发式分数，无“标记衰减 + 强事件发放预算 + 同簇竞争”的闭环 | 需设计：tag（带衰减的候选标记）、PRP 预算（巩固算力池）、同簇竞争、强事件（高奖励/高惊奇/用户确认）触发 PRP 发放；弱记忆过期自动进遗忘候选 |
| ★★★ | **预测误差门控的再巩固 + 倒 U 阈值 + 版本历史**（§5.2–5.3） | 无。Agent 记忆多为提示驱动的 UPDATE/DELETE，无 PE 计算、无 θ_low/θ_high、无“大 PE 另建新条目”的分支；检索即视为可写 | 需设计：检索时显式计算 PE（embedding 失配/事实冲突度），三分支路由，旧版本保留而非覆盖 |
| ★★★ | **SHY 式选择性下调：全局按比例缩小 + 豁免最强连接**（§2.4） | 只有粗糙对应物：weight decay、剪枝、LoRA 合并。无“按强度比例、豁免大突触、NREM 门控”的下调算子；无 BARR 式“排练后主动冷却” | 需设计：巩固夜的最后一步做强度成比例的收缩，豁免高置信/高频使用的连接；并设“冷却”相防止强记忆垄断检索 |
| ★★★ | **REM 生成式/对抗式重组**（§2.3） | 只有 RL 世界模型（Dreamer）与数据增强。个人 LLM 无“低 NE 式自由生成 + 损坏样本 + 情绪脱钩”的 REM 相；合成数据多为“更多同分布样本”，不是分布外压力测试 | 需设计：REM 相用生成模型做记忆的重组/拼接/损坏变体训练，目标不是复述，而是泛化与去情境化；并设情绪/重要性标签的独立处理通道 |
| ★★ | **近正交子空间保护 + 图式只占决策子空间**（§4.3） | EWC（对角 Fisher 二次惩罚）与正交梯度方法存在，但按功能域划分、且只在决策子空间复用图式的架构未见于 LLM 个人记忆；LoRA 合并常互相干扰 | 需设计：把“策略/偏好/决策”与“事实/表层细节”投影到近正交子空间；新学习在刺激子空间大步、在决策子空间流形内微扰 |
| ★★ | **Chang 式新/旧微结构交错**（§2.2） | 回放比例是全局超参（5–25%），无“单次巩固窗口内新在边界、旧在中央”的时序结构；无“高置信回放才触发更新”的幅度阈值 | 需设计：单次巩固内分亚相（新→旧→新），并设回放置信度阈值 |
| ★★ | **图式共振路由 + delta 存储**（§5.5） | RAG 对所有记忆一视同仁；无“高共振走快速通道、只存与图式之差”的路由；语义层与 episodic 层无显式 delta 编码 | 需设计：写入时算 schema resonance（与现有语义簇的最大相似度），高共振直接更新语义 + 只存 delta，低共振存完整 episode |
| ★★ | **双通道编码：分离 vs 合并**（§4.1） | 单一 embedding 空间既要区分又要泛化，靠单一损失权衡 | 需设计：去相关通道（保精度）+ 相关通道（建概念）并存，检索时按任务选通道 |
| ★ | **TMR 式线索偏置巩固**（§2.5） | 无。巩固是无监督批处理，不接受外部偏置信号 | 需设计：用户提示/待办/日程可作为巩固夜的 cue，偏置回放分布；并支持“定向遗忘”cue |
| ★ | **Engram 漂移 / gist 化作为设计特征**（§5.4） | Embedding 是静态的；记忆老化只有时间衰减分数，无表征本身的系统性泛化 | 需设计：记忆随年龄主动放宽匹配半径、降低细节维度，精度换泛化，且可调速率 |
| ★ | **抑制性学习 / 对比巩固**（§3.3） | 回放只做正例强化，少有“回放不应关联什么”的负例训练 | 需设计：巩固时同时推远无关记忆（对比学习），而非只拉近相关记忆 |
| ★ | **可塑性丧失（loss of plasticity）** | Dohare 等，*Nature* 2024：深度持续学习中网络逐渐丧失可塑性，需持续反初始化等手段；小模型长期在线学习尤其脆弱 | MindWeave 若长期在线更新权重，必须显式监控并恢复可塑性，而非假设学习率恒定有效 |

**一句话总结缺口**：AI 已建成“回放”与“双速”，但还没建成**“门控”（谁配被写）、“相位”（NREM 与 REM 做不同的事）、“下调”（谁该被削弱）与“路由”（图式一致走快车、不一致走慢车）**。MindWeave 的理论独特性应落在后四者，而非再做一个 replay buffer。

---

### 7. 关键论文总表

**证据等级**：● 已确立 ｜ ◐ 新兴（2024–2026，待复现/多为动物）｜ ○ 假说/争议/预印本

#### 7.1 CLS 与系统巩固

| 论文 | 年份/出处 | 主要结果 | 链接 |
|---|---|---|---|
| McClelland, McNaughton & O'Reilly, Why there are complementary learning systems… | 1995, *Psychol Rev* 102:419–457 ● | CLS 奠基：海马快记 episode、新皮层慢抽结构、回放交错防遗忘 | —（经典，无需链接） |
| Kumaran, Hassabis & McClelland, What learning systems do intelligent agents need? CLS theory updated | 2016, *TiCS* ● | 回放可目标加权；海马循环激活可泛化；图式一致时皮层可快学 | https://www.cell.com/trends/cognitive-sciences/abstract/S1364-6613(16)30043-2 |
| Spens & Burgess, A generative model of memory construction and consolidation | 2024, *Nat Hum Behav* 8:526–543 ◐ | 记忆 = 图式预测 + 海马独特细节；巩固越久图式扭曲越大 | — |
| Ko et al., Systems consolidation reorganizes hippocampal engram circuitry | 2025, *Nature* 643:735–743 ◐ | 系统巩固重组海马 engram 自身，依赖神经发生，精确→gist | https://pubmed.ncbi.nlm.nih.gov/40369077/ |
| Hewson et al., One system for learning and remembering episodes and rules | 2024, arXiv:2407.05884 ○ | 容量足够时单系统亦可兼顾 episode 与规则，挑战 CLS 必需性 | https://pure.manchester.ac.uk/ws/files/328492735/2407.05884v1.pdf |

#### 7.2 睡眠、回放、SHY

| 论文 | 年份/出处 | 主要结果 | 链接 |
|---|---|---|---|
| Diekelmann & Born, The memory function of sleep | 2010, *Nat Rev Neurosci* 11:114–126 ● | SWS 转移陈述记忆、REM 整合程序/情绪记忆的双过程综述 | — |
| Tononi & Cirelli, Sleep and the price of plasticity | 2014, *Neuron* 81:12–34 ● | SHY 综述：清醒净增强、睡眠全局下调 | — |
| de Vivo et al., Ultrastructural evidence for synaptic scaling across the wake/sleep cycle | 2017, *Science* 355:507–510 ● | 6,920 突触，睡眠后 ASI −18%，~80% 中小突触缩小、最大者豁免 | https://pmc.ncbi.nlm.nih.gov/articles/PMC5313037/ |
| Squarcio, Tononi & Cirelli, Effects of NREM sleep on cortical GluA1… | 2024, *Eur J Neurosci* 60:3961–3972 ◐ | GluA1 renormalisation 关键依赖 NREM，5 h 恢复睡眠即足够 | https://pubmed.ncbi.nlm.nih.gov/38973508/ |
| Yang et al., Selection of experience for memory by hippocampal sharp wave ripples | 2024, *Science* 383:1478–1483 ◐ | 清醒 SWR 标记经验，睡眠 SWR 优先回放被标记者（两阶段选择） | https://pmc.ncbi.nlm.nih.gov/articles/PMC11068097/ |
| Karaba et al., A hippocampal circuit mechanism to balance memory reactivation during sleep | 2024, *Science* ◐ | BARR（CA2→CCK+ 篮状细胞）抑制已再激活 assembly，实现巩固–重置平衡 | 见 Kalanu 综述 §1.5 |
| Chang et al., Sleep microstructure organizes memory replay | 2025, *Nature* 637:1161–1169 ◐ | NREM 瞳孔微结构：收缩期回放新记忆、扩张期回放旧记忆，时序分离防干扰 | https://pmc.ncbi.nlm.nih.gov/articles/PMC12107872/ |
| Mallory et al., The time course and organization of hippocampal replay | 2025, *Science* ◐ | 回放自我回避 ~3 s、先未来后过去、速度谱丰富 | 见 Kalanu 综述 §1.3 |
| Widloski & Foster, Replay without sharp wave ripples… | 2025, *Nat Commun* ◐ | 无 SWR 也可回放；SWR 是标记子集，非回放必需 | 见 Kalanu 综述 §1.4 |
| Robinson et al., Large sharp-wave ripples promote hippocampo-cortical memory reactivation… | 2025, *Neuron* ◐ | 仅大 SWR 与真实再激活相关，增强之可恢复遗忘 | https://zenodo.org/records/17835185 （PREreview） |
| Hoel, The overfitted brain: Dreams evolved to assist generalization | 2021, *Patterns* 2:100244 ○ | 梦 = 损坏/分布外样本，防止过拟合（假说） | https://pmc.ncbi.nlm.nih.gov/articles/PMC8134940/ |
| Gervasi et al., An update on recent advances in targeted memory reactivation during sleep | 2024, *npj Sci Learn* ● | TMR 可偏置睡眠再激活，可促记忆也可促遗忘；闭环时机重要 | https://pmc.ncbi.nlm.nih.gov/articles/PMC11018807/ |
| Chen et al., Sleep EEG oscillations and synaptic plasticity in memory consolidation across NREM and REM sleep | 2027, *Dialogues Clin Neurosci* 29(1):32–56（2026-10-15 在线） ◐ | NREM 三重耦合转移、REM theta/PGO 情绪整合与去耦合的最新综述 | https://pmc.ncbi.nlm.nih.gov/articles/PMC13674668/ |

#### 7.3 STC 与图式

| 论文 | 年份/出处 | 主要结果 | 链接 |
|---|---|---|---|
| Frey & Morris, Synaptic tagging and long-term potentiation | 1997, *Nature* 385:533–536 ● | STC 奠基：弱刺激设 tag，强刺激供 PRP，捕获后转晚期 LTP | — |
| Redondo & Morris, Making memories last: the synaptic tagging and capture hypothesis | 2011, *Nat Rev Neurosci* 12:17–30 ● | tag 与 LTP 表达可分离；STC 重大修订版 | — |
| Dunsmoor et al., Tag and capture: how salient experiences target and rescue nearby events in memory | 2022, *TiCS* 26:782–795 ● | 行为标记：弱记忆在强事件前后 30 min–2 h 内被 rescue；DA/LC 门控；PRP 竞争 | https://pmc.ncbi.nlm.nih.gov/articles/PMC9378568/ |
| Chong et al., Beyond boundaries: extended temporal flexibility in synaptic tagging and capture | 2025, *Commun Biol* ◐ | 强→弱 9 h 间隔仍可 STC（离体切片），挑战 90 分钟上限 | doi:10.1038/s42003-025-07998-w |
| Tse et al., Schemas and memory consolidation | 2007, *Science* 316:76–82 ● | 有图式时新信息 48 h 内快速同化进新皮层 | — |
| van Kesteren et al., Effects of schema on post-encoding brain connectivity and durable memory | 2023, *Sci Rep* ◐ | 图式一致巩固更快；vmPFC–海马连接预测方式因一致性而异 | 见 Kalanu 综述 §2.3 |
| Liao et al., Inhibitory plasticity supports replay generalization in the hippocampus | 2024, *Nat Neurosci* 27:1987–1998 ◐ | 抑制性 STDP 解释回放偏离经验、支持泛化 | 见 Kalanu 综述 §3.4 |

#### 7.4 模式分离、神经发生、正交子空间

| 论文 | 年份/出处 | 主要结果 | 链接 |
|---|---|---|---|
| Kang & Toyoizumi, Distinguishing examples while building concepts in hippocampal and artificial networks | 2024, *Nat Commun* 15:647 ◐ | CA3 双编码：DG 稀疏去相关保区分、穿通稠密相关建概念；HalfCorr 双赢 | https://toyoizumilab.riken.jp/taro/papers/kang24natcomn.pdf |
| Tian et al., Domain-specific schema reuse supports flexible learning to learn in the primate brain | 2026, *Nat Commun* 17 ◐ | 3 猕猴 PMd：图式只在决策子空间、与刺激子空间近正交；复用加速学习 | http://nature.com/articles/s41467-026-68692-x |
| Dumitru et al., Identification of proliferating neural progenitors in the adult human hippocampus | 2025, *Science* ◐ | 成人 DG 存在增殖祖细胞（0–78 岁），个体差异大；认知意义未知 | doi:10.1126/science.adu9575 |
| Sorrells et al. vs Boldrini et al.（人类成人神经发生之争） | 2018, *Nature / Cell Stem Cell* ○ | DCX 标志争议：成人 DG 新生神经元是“几乎没有”还是“持续存在”，未终结 | — |

#### 7.5 再巩固

| 论文 | 年份/出处 | 主要结果 | 链接 |
|---|---|---|---|
| Nader, Schafe & LeDoux, Fear memories require protein synthesis in the amygdala for reconsolidation after retrieval | 2000, *Nature* 406:722–726 ● | 提取后记忆回不稳定态，需蛋白质合成再稳定 | — |
| Lee, Nader & Schiller, An update on memory reconsolidation updating | 2017, *TiCS* 21:531–545 ● | 再巩固更新的边界条件与机制综述 | — |
| Groves et al., How prediction error drives memory updating: role of locus coeruleus-hippocampal interactions | 2025, *Trends Neurosci* 48:865–876 ◐ | 小 PE 编辑旧记忆、大 PE 建新记忆；LC–海马环路编码 PE 大小 | https://pubmed.ncbi.nlm.nih.gov/41047330/ |
| O'Neill & Winters, Breaking boundaries: Dopamine's role in prediction error, salient novelty, and memory reconsolidation | 2026, *Neuroscience* 594:31–41 ◐ | 多巴胺克服边界条件，使抗 destabilise 的旧记忆可更新 | https://pubmed.ncbi.nlm.nih.gov/41412371/ |
| Sinclair & Barense, Surprise and destabilize: prediction error influences episodic memory reconsolidation | 2018, *Learn Mem* 25(8):369–381 ◐ | 人类 episodic 记忆：惊奇 + 不完整提醒可 destabilise，效应时间依赖 | https://sinclairlab.rice.edu/publications/48160.pdf |

#### 7.6 AI 翻译

| 论文/系统 | 年份/出处 | 主要结果 | 链接 |
|---|---|---|---|
| Kirkpatrick et al., Overcoming catastrophic forgetting in neural networks（EWC） | 2017, *PNAS* ● | Fisher 加权二次惩罚锚定重要权重 | — |
| Sorrenti et al., Wake-Sleep Consolidated Learning | 2024, arXiv:2401.08623 ◐ | 清醒冻结 + NREM 回放 + REM 做梦，持续视觉分类优于基线 | https://arxiv.org/html/2401.08623v1 |
| Sun et al., Learning to (Learn at Test Time): RNNs with Expressive Hidden States | 2024, arXiv:2407.04620 ◐ | 隐状态即学习器，测试时自监督更新；125M–1.3B 匹配/超越 Transformer/Mamba | https://arxiv.org/abs/2407.04620v1 |
| Hardt & Sun, Test-time training on nearest neighbors for LLMs | 2024, ICLR ◐ | 每输入检索 20 近邻、微调 1 步即大幅改善 Pile 任务 | — |
| Ibrahim et al., Simple and scalable strategies to continually pre-train LLMs | 2024, arXiv:2403.08763 ◐ | 5% 回放 + LR 重暖/再衰减匹配全量重训 | — |
| Dohare et al., Loss of plasticity in deep continual learning | 2024, *Nature* ◐ | 持续学习中网络逐渐丧失可塑性 | — |
| Fountas et al., Human-inspired Episodic Memory for Infinite Context LLMs（EM-LLM） | 2025, ICLR ◐ | 贝叶斯惊奇事件切分 + 两阶段检索，1,000 万 token，超 InfLLM | 见 Kalanu 综述 §6.1 |
| LatentEvolve: Self-Evolving Test-Time Scaling in Latent Space | 2026, EMNLP ○ | CLS 启发：白天 episodic 动量 + 每 200 查询夜间蒸馏进 latent weaver，冻结主干 | https://en.papernotes.org/EMNLP2026/llm_agent/latentevolve_self_evolving_test_time_scaling_in_llms_via_latent_trajector/ |
| Sleeping LLM: Two-Phase Memory Consolidation for Lifelong Learning | 2025–2026, Zenodo 预印本 ○ | MEMIT 清醒注入 + SWS per-fact LoRA + REM 合成对话；自报负结果亦值得读 | https://zenodo.org/records/18778766/files/4-Sleeping-LLM.pdf?download=1 |

---

## Could not verify / Open questions（未能核实与开放问题）

1. **人类成人神经发生对认知的因果作用**：2025 年 *Science* 证实祖细胞存在，但“有多少、是否影响记忆精度/泛化”仍未知。MindWeave 不应以此为人类机制背书，只能作工程类比。
2. **STC 9 小时窗口的在体意义**：Chong 等 2025 是离体切片强→弱范式；在体行为标记窗口是否同样延长、弱→强方向是否也延长，均未证实。
3. **REM 生成式假说的直接证据**：Hoel 的过拟合假说无直接实验验证梦内容提高泛化；REM 的情绪脱钩与 gist 抽取在人类多为相关性证据。
4. **SHY 的人类直接证据与小/大突触之争**：de Vivo（优先下调中小突触）与 Diering（2017）的结论在细节上不一致；人类数据多为间接标志物。
5. **Tian 等 2026 的普适性**：n=3 猕猴、单脑区 PMd、单任务族；近正交子空间是否普遍存在于语义/情景皮层、是否可因果操纵，均未证实。
6. **AI 原型的可复现性**：Sleeping LLM 为预印本、LatentEvolve 本次只读到会议笔记未读全文、WSCL 只在视觉分类上验证；三者的数字不可直接作为 MindWeave 的性能预期。
7. **未找到、但可能存在的实现**：本报告的“缺口”清单基于公开检索，未能证明“全世界无人实现 STC 门控 / PE 门控再巩固”——只能说在公开文献与主流 agent 记忆系统中未见成熟实现；若后续发现反例，应更新清单而非坚持。
8. **本报告未覆盖**：星形胶质细胞与睡眠巩固、昼夜节律对再巩固窗口的影响、记忆的情绪效价在 TMR 中的不对称性细节——这些在检索中出现但未及深入核实，列为后续可选补充。

**更正记录**：初稿曾将 Chen 等睡眠 EEG 综述误作 2026 年《J Integr Neurosci》，经 PubMed 核实为 *Dialogues in Clinical Neuroscience* 2027 年刊（2026-10-15 在线）；Sinclair & Barense 论文误作 2025 年，经核实为 2018 年 *Learning & Memory* 25(8):369–381。以上两处已在本版修正。

## Sources（来源总览，按核实方式）

**实测全文/摘要（verified live, 2026-12-03）**：
- Kumaran et al. 2016 CLS 更新 — https://www.cell.com/trends/cognitive-sciences/abstract/S1364-6613(16)30043-2
- Dunsmoor et al. 2022 STC 综述 — https://pmc.ncbi.nlm.nih.gov/articles/PMC9378568/
- Yang et al. 2024 SWR 选择 — https://pmc.ncbi.nlm.nih.gov/articles/PMC11068097/
- Chang et al. 2025 睡眠微结构 — https://pmc.ncbi.nlm.nih.gov/articles/PMC12107872/
- de Vivo et al. 2017 SHY — https://pmc.ncbi.nlm.nih.gov/articles/PMC5313037/
- Hoel 2021 过拟合脑 — https://pmc.ncbi.nlm.nih.gov/articles/PMC8134940/
- Gervasi et al. 2024 TMR 综述 — https://pmc.ncbi.nlm.nih.gov/articles/PMC11018807/
- Chen et al. 睡眠 EEG 综述（*Dialogues Clin Neurosci* 2027, online 2026）— https://pmc.ncbi.nlm.nih.gov/articles/PMC13674668/
- WSCL — https://arxiv.org/html/2401.08623v1
- TTT layers — https://arxiv.org/abs/2407.04620v1

**索引检索（index，摘要/元数据已核实，未读全文）**：
- Tian et al. 2026 — http://nature.com/articles/s41467-026-68692-x
- Ko et al. 2025 — https://pubmed.ncbi.nlm.nih.gov/40369077/
- Groves et al. 2025 — https://pubmed.ncbi.nlm.nih.gov/41047330/
- O'Neill & Winters 2026 — https://pubmed.ncbi.nlm.nih.gov/41412371/
- Squarcio et al. 2024 — https://pubmed.ncbi.nlm.nih.gov/38973508/
- Kang & Toyoizumi 2024 — https://toyoizumilab.riken.jp/taro/papers/kang24natcomn.pdf
- Sleeping LLM 预印本 — https://zenodo.org/records/18778766/files/4-Sleeping-LLM.pdf?download=1
- LatentEvolve 会议笔记 — https://en.papernotes.org/EMNLP2026/llm_agent/latentevolve_self_evolving_test_time_scaling_in_llms_via_latent_trajector/

**二手综述（secondary survey，仅作指针，其引用的原始论文已在正文中单独标注等级）**：
- Kalanu Brain《Memory Consolidation Advances (2023–2026)》— https://github.com/dag7/kalanu-brain/blob/HEAD/docs/research/memory-consolidation-advances-2023-2026.md
- Kalanu Brain《Memory Reconsolidation, Updating, and Flexibility》— https://github.com/dag7/kalanu-brain/blob/HEAD/docs/research/memory-reconsolidation-and-updating.md

**工作笔记**：`notes/source-01-cls-sleep.md`、`notes/source-02-stc-schema-reconsolidation.md`、`notes/source-03-ai-translation.md`、`notes/fix-check.md`
