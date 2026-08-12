# Go/No-Go 范式的反应抑制测量：理论基础、神经证据与 TaskBeacon 实现

在优势反应已经形成的条件下，人能否根据当前规则放弃不适当行动，是认知控制研究的基本问题。Go/No-Go 范式通过频繁要求执行同一反应，并在部分试次要求完全不反应，将行动执行与行动克制置于同一任务情境。其主要优势是操作简洁，能够同时获得执行速度、遗漏、错误反应和成功克制等指标，并可与事件相关电位（event-related potential, ERP）和功能磁共振成像（functional magnetic resonance imaging, fMRI）结合。然而，成功 No-Go 试次没有可直接计时的外显反应；Go 与 No-Go 条件还常在概率、刺激意义和运动输出上同时不同。因此，该范式对“反应抑制”的测量依赖具体设计，不能仅凭 No-Go 正确率或 No-Go 相关脑活动推断一个独立且纯粹的抑制能力。

## 1. 范式起源与理论问题

Go/No-Go 程序可追溯至 Donders 的 C 反应：个体面对多个刺激，只对预先规定的一类作答，对其余刺激不作答。该程序最初服务于心理过程的时间测量，而非现代意义上的执行功能测验（Donders, 1969）。其后，范式被用于研究反应选择、动作准备和优势反应克制。与停止信号任务在动作启动后追加停止信号不同，Go/No-Go 在刺激出现时即规定“执行”或“不执行”，因而主要测量行动克制（action restraint），不提供由赛马模型定义的停止信号反应时。两类任务可共享部分控制网络，但其认知要求和神经活动并不等价（Swick et al., 2011）。

现代范式的核心操作是以高比例 Go 试次和较快节奏建立按键倾向，再用少量 No-Go 试次检验该倾向能否被克制。Wessel（2018）以侧化准备电位直接检验运动准备，发现快速、低 No-Go 概率的版本更稳定地在成功 No-Go 试次诱发预备运动活动；慢速、等概率版本的抑制相关活动明显减弱。由此，Go/No-Go 的构念效度取决于 Go 概率、刺激间隔、反应截止时间及序列结构是否确实产生了优势反应，任务名称本身不能保证构念有效性。

优势反应还具有局部序列依赖性。连续 Go 试次可强化下一试次的按键预期，No-Go 或错误反馈则可能诱发随后反应变慢。因此，同一总体 Go 比例下，随机序列、伪随机序列和固定序列可产生不同的冲突水平。条件频率对 N2 的影响进一步表明，低概率本身就是实验操作的一部分（Nieuwenhuis et al., 2003）。研究若关注纯粹的试次类型差异，应限制连续 No-Go 数量并建模前一试次类型；若关注适应性控制，则应预先规定 No-Go 后减速、错误后减速及其准确率代价的分析方法。

## 2. 任务逻辑、流程与核心指标

典型试次先呈现注视或空屏，随后呈现 Go 或 No-Go 刺激。参与者须在截止时间内对 Go 刺激按键，并对 No-Go 刺激保持不反应。频繁 Go 条件同时建立刺激—反应联结和快速反应策略；稀有 No-Go 则要求识别停止规则、处理低概率事件并克制按键。因而，`No-Go 正确拒绝 > Go 命中` 的差异并不能单独分离运动抑制，`No-Go > Go` 的神经对比也混合了刺激概率、注意重定向、规则检索、冲突监测和运动输出缺失。

主要行为结果包括 Go 反应时、Go 遗漏率、No-Go 虚报率与正确拒绝率。虚报反映在 No-Go 刺激后执行了不应执行的反应，但其变化既可能来自克制失败，也可能来自更激进的反应标准。遗漏增多或 Go 反应显著变慢，则提示注意波动、感觉辨别困难、疲劳或保守策略。信号检测论中的辨别力 *d′* 和反应标准 *c* 可辅助区分刺激辨别与反应偏向；完整反应时分布还可通过证据累积模型描述。Gomez 等（2007）比较多种扩散模型后指出，No-Go 包含可由隐含决策边界表征的决策过程。截止时限内未按键不宜直接等同于一个可观察的瞬时抑制事件。

行为指标的统计精度也受事件数制约。No-Go 比例降低虽可增强按键倾向，却减少虚报率的分母，使低错误率样本容易出现地板效应；Go 比例过低又可能不足以形成优势反应。研究设计应依据预期错误率和个体差异分析所需精度确定试次数，而不能只追求显著的组内 No-Go 效应。逐试次反馈可减少错误并维持投入，但会引入错误监测、学习和反馈后策略调整。若反馈不是研究对象，应固定其规则，记录反馈后试次，并检验排除这些试次后结论是否稳定。

参数改变会实质性改变测量含义。提高 Go 比例通常增强反应优势，但也加大 Go/No-Go 概率不匹配；缩短刺激间隔可增加虚报，却可能同时增加遗漏和误差方差。Hasegawa 等（2021）发现，极短的 400 ms 刺激间隔虽然提高虚报数，其虚报与其他控制测验的联系反而较弱，提示增加难度不必然提高效度。刺激可辨别性、情绪或奖励属性、逐试次反馈以及固定或随机间隔同样会改变注意、学习和策略。因此，跨研究比较须同时报告 Go 比例、试次数、刺激时长、反应窗口、间隔、反馈和练习安排。

## 3. 行为与神经科学证据

### 3.1 ERP 所揭示的时间进程

早期 ERP 研究在 No-Go 刺激后约 200–300 ms 观察到额中央 N2 增强，并将其联系于反应抑制（Jodo & Kayama, 1992）；高密度 EEG 研究进一步报告 No-Go N2 及更前部、潜伏期更长的 No-Go P3（Bokura et al., 2001）。后续操控改变了这一单一对应关系。Nieuwenhuis 等（2003）系统改变试次频率，发现低频 Go 与低频 No-Go 均可诱发增强的 N2，支持 N2 对反应冲突或事件概率敏感，而非 No-Go 抑制的专属标记。P3 与成功克制和运动活动下降的联系相对稳定；Wessel（2018）发现，单试次预备运动活动越强，成功 No-Go 的额中央 P3 越大。但 P3 同样受意外性、任务相关性和上下文更新影响，头皮分布也不能直接确定皮层发生源。

发展研究进一步显示 ERP 指标依赖年龄与版本。Barry 等（2022）在等概率 Go/No-Go 中观察到儿童行为和 ERP 成分随年龄变化，但等概率设计着重比较加工序列，不能据此断言其形成了与稀有 No-Go 版本相同的优势运动倾向。故 EEG 的主要贡献是刻画刺激识别、冲突与后期控制的时间顺序；将 N2 或 P3 振幅作为个体“抑制能力”指标之前，仍需控制试次概率、有效试次数和基线选择，并报告其个体水平信度。

### 3.2 fMRI 所揭示的网络参与

fMRI 研究通常在成功 No-Go 相对于 Go 或基线条件中观察到额叶、顶叶、前岛和辅助运动区等区域活动。跨 Go/No-Go 与停止任务的早期汇合分析显示二者存在共同的额顶参与，同时也有任务特异的侧化与反应选择成分（Rubia et al., 2001）。后续元分析表明，激活位置随任务复杂度和对比基线改变，任务依赖性不能忽略（Simmonds et al., 2008）。Go/No-Go 与停止信号任务均涉及前辅助运动区和前岛，但前者对额顶控制网络的招募更突出，进一步反对把两种任务视为同一抑制过程的可互换测量（Swick et al., 2011）。

对 30 项 Go/No-Go fMRI 实验的批判性元分析指出，复杂刺激所增加的注意与工作记忆要求可解释相当部分通常归于“抑制网络”的活动（Criaud & Boulinguez, 2013）。近年的等概率线索研究通过贝叶斯分析和元分析发现，在不确定情境中，部分额顶区域对 Go 与 No-Go 的活动可达到实质等价，支持非选择性、情境性控制的可能性（Masharipov et al., 2022）。这些结果允许将 No-Go 对比解释为控制网络在行动选择、显著事件检测和克制中的共同参与，但 fMRI 的相关性与时间分辨率不足以证明某一区域单独产生了抑制。

## 4. 范式发展与主要应用

Go/No-Go 已由简单几何刺激扩展到情绪、食物、成瘾线索和发展适配版本。此类修改可检验刺激价值如何改变行动偏向，但也把情绪注意、学习史或奖赏价值引入 No-Go 效应。临床研究中的群体差异具有统计意义，却不自动形成诊断工具。覆盖 11 类精神障碍的元分析发现，虚报差异总体为小到中等效应，且敏感性和特异性不足以支持单独诊断或生物标志物用途（Wright et al., 2014）。因此，临床解释应结合遗漏、反应时、症状量表及其他控制任务，避免把高虚报归结为单一疾病机制。

发展应用要求参数随年龄调整。Clark 等（2023）为不同儿童年龄段设计了时长与时序不同的 Go/No-Go—持续操作联合任务，其反应抑制和持续注意因子具有较好的内部一致性，但与家长评定的聚合效度仍受指标和年龄影响。这说明儿童版本需要在可理解性、天花板效应和有效 No-Go 试次数之间权衡。浏览器化工具则有利于远程和群体施测；ImGo 的多项研究报告了重测、分半及聚合/区分效度，但这些结果属于其特定刺激、计分和平台，不能直接外推到任意 Go/No-Go 实现（Šašinka et al., 2023）。

范式还被改造为反应抑制训练，通过反复把特定线索与不反应配对来改变选择。针对食物 Go/No-Go 与停止训练的近年元分析发现，对食物选择或摄入的总体效应较小，且研究参数存在显著异质性（McGreen et al., 2024）。训练效应可能同时包含刺激贬值、联结学习和需求特征，不能仅以行为变化证明一般抑制能力得到提升。

## 5. 测量效度、可靠性与解释边界

Go/No-Go 可在群体水平产生稳定的 No-Go 效应，但群体效应稳定不等于个体排序可靠。Weafer 等（2013）在行为冲动任务组中发现，不同指标的重测可靠性并不一致；Hedge 等（2018）虽在两个样本中得到 Go/No-Go 虚报的较高重测一致性，也指出许多经典差异指标因个体间方差受限而出现“可靠性悖论”。研究若以个体差异、纵向变化或临床预测为目的，应针对本版本估计重测信度、内部一致性和测量误差，而不应援引其他版本的信度代替。

构念效度至少受到四类混淆影响：稀有事件的注意捕获，Go 与 No-Go 的知觉难度差异，反应标准及速度—准确权衡，以及疲劳导致的注意波动。提高 Go 比例和缩短间隔可增强优势反应，也可能同步扩大这些混淆。较稳妥的分析同时报告虚报、遗漏、Go 反应时及其变异，并在条件允许时报告 *d′*、标准指标和序列效应。神经研究还应采用能分离刺激概率、运动输出与错误加工的对照条件。现有证据支持该范式作为受参数约束的行动克制实验操作；其单项得分不足以代表广义自控力，也不足以对个体作诊断性判断。

效度检验应与具体推论对应。用于实验操控时，可检验预定条件是否改变虚报或 No-Go 相关活动，并排除 Go 表现同步恶化；用于个体差异时，需要独立样本重测、足够的个体间方差及测量误差校正；用于发展或临床比较时，还须证明各组理解规则、刺激辨别和速度—准确策略具有可比性。若不同版本改变了刺激映射、No-Go 概率或反馈，所得分数不宜直接合并为同一量尺。上述约束限定了该范式最有证据支持的推论范围，同时保留其针对行动克制问题的实验价值。

## 6. TaskBeacon 中的任务实现

### 6.1 任务资源与访问入口

| 资源 | ID | 用途 | 地址 |
|---|---|---|---|
| 完整实验源码 | T000005 | PsychoPy 行为/EEG 实现 | [TaskBeacon/T000005-go-nogo](https://github.com/TaskBeacon/T000005-go-nogo) |
| 浏览器预览源码 | H000005 | prototype 阶段的行为型网页预览 | [TaskBeacon/H000005-go-nogo](https://github.com/TaskBeacon/H000005-go-nogo) |
| 公开体验入口 | H000005 | 在线体验网页任务 | [运行 H000005](https://taskbeacon.github.io/psyflow-web/?task=H000005-go-nogo) |

T000005 的任务清单将采集方式标为 EEG，并保留条件、刺激与反应事件标记；H000005 的清单将采集方式标为 behavior、成熟度标为 prototype。当前两者配置均为 3 个区组、每区组 70 个试次，网页预览在试次内逻辑和时序上对应 T 版本，但不构成 EEG 采集实现的等价替代。

### 6.2 实现流程与关键参数

TaskBeacon 当前版本采用 Go:No-Go = 3:1 的随机加权条件序列，共 210 个试次。每试次先呈现 0.8–1.0 s 随机注视，再呈现白色圆形或白色方形，最长 1.0 s。圆形要求按空格键；方形要求保持不反应。Go 遗漏和 No-Go 虚报各触发 0.8 s 中文错误反馈，正确试次不另呈现反馈。程序在区组结束后分别显示 Go 与 No-Go 正确率；未使用难度滴定或其他自适应控制器。

![TaskBeacon Go/No-Go 任务流程](../task_flow.png)

*图 1. T000005 的试次流程与参数。Go 与 No-Go 试次均由 0.8–1.0 s 的注视阶段开始；随后频繁 Go 条件呈现白色圆形，参与者须在最长 1.0 s 内按空格键，按键即结束反应窗，未按键记为遗漏并呈现 0.8 s“未按键”反馈；稀有 No-Go 条件呈现白色方形，参与者须在最长 1.0 s 内不作反应，超时记为正确克制，若按空格键则立即记为虚报并呈现 0.8 s“错误按键”反馈。条件按 3:1 权重随机生成；任务无逐试次难度调整或自适应规则。*

该实现的主要可解释结果是 Go 正确/遗漏、No-Go 正确克制/虚报、反应时及区组正确率。3:1 概率和较短时序有利于形成优势按键倾向，符合 Wessel（2018）所强调的设计方向；但圆形与方形映射固定，条件差异仍包含形状辨别和稀有性。错误后追加反馈还会改变相邻试次的注意与策略，序列分析需将反馈后试次单独建模或作为敏感性分析。现有仓库文件未规定把正确率或表现兑换为金钱奖励。

## 参考文献

Barry, R. J., De Blasio, F. M., & Cave, A. E. (2022). Development of children's performance and ERP components in the equiprobable Go/NoGo task. *International Journal of Psychophysiology, 171*, 12–19. https://doi.org/10.1016/j.ijpsycho.2021.11.002

Bokura, H., Yamaguchi, S., & Kobayashi, S. (2001). Electrophysiological correlates for response inhibition in a Go/NoGo task. *Clinical Neurophysiology, 112*(12), 2224–2232. https://doi.org/10.1016/S1388-2457(01)00691-5

Clark, C. A. C., Cook, K., Wang, R., Rueschman, M., Radcliffe, J., Redline, S., & Taylor, H. G. (2023). Psychometric properties of a combined go/no-go and continuous performance task across childhood. *Psychological Assessment, 35*(4), 353–365. https://doi.org/10.1037/pas0001202

Criaud, M., & Boulinguez, P. (2013). Have we been asking the right questions when assessing response inhibition in go/no-go tasks with fMRI? A meta-analysis and critical review. *Neuroscience & Biobehavioral Reviews, 37*(1), 11–23. https://doi.org/10.1016/j.neubiorev.2012.11.003

Donders, F. C. (1969). On the speed of mental processes. *Acta Psychologica, 30*, 412–431. https://doi.org/10.1016/0001-6918(69)90065-1 (Original work published 1868)

Gomez, P., Ratcliff, R., & Perea, M. (2007). A model of the go/no-go task. *Journal of Experimental Psychology: General, 136*(3), 389–413. https://doi.org/10.1037/0096-3445.136.3.389

Hasegawa, A., Matsumoto, N., Yamashita, Y., Tanaka, K., Kawaguchi, J., & Yamamoto, T. (2021). Do shorter inter-stimulus intervals in the go/no-go task enable better assessment of response inhibition? *Scandinavian Journal of Psychology, 62*(2), 118–124. https://doi.org/10.1111/sjop.12679

Hedge, C., Powell, G., & Sumner, P. (2018). The reliability paradox: Why robust cognitive tasks do not produce reliable individual differences. *Behavior Research Methods, 50*(3), 1166–1186. https://doi.org/10.3758/s13428-017-0935-1

Jodo, E., & Kayama, Y. (1992). Relation of a negative ERP component to response inhibition in a Go/No-go task. *Electroencephalography and Clinical Neurophysiology, 82*(6), 477–482. https://doi.org/10.1016/0013-4694(92)90054-L

Masharipov, R., Korotkov, A., Medvedev, S., & Kireev, M. (2022). Evidence for non-selective response inhibition in uncertain contexts revealed by combined meta-analysis and Bayesian analysis of fMRI data. *Scientific Reports, 12*(1), Article 10137. https://doi.org/10.1038/s41598-022-14221-x

McGreen, J., Kemps, E., & Tiggemann, M. (2024). The effectiveness of Go/No-Go and Stop-Signal training in reducing food consumption and choice: A systematic review and meta-analysis. *Appetite, 195*, Article 107215. https://doi.org/10.1016/j.appet.2024.107215

Nieuwenhuis, S., Yeung, N., van den Wildenberg, W., & Ridderinkhof, K. R. (2003). Electrophysiological correlates of anterior cingulate function in a go/no-go task: Effects of response conflict and trial type frequency. *Cognitive, Affective, & Behavioral Neuroscience, 3*(1), 17–26. https://doi.org/10.3758/CABN.3.1.17

Rubia, K., Russell, T., Overmeyer, S., Brammer, M. J., Bullmore, E. T., Sharma, T., Simmons, A., Williams, S. C. R., Giampietro, V., Andrew, C. M., & Taylor, E. (2001). Mapping motor inhibition: Conjunctive brain activations across different versions of go/no-go and stop tasks. *NeuroImage, 13*(2), 250–261. https://doi.org/10.1006/nimg.2000.0685

Simmonds, D. J., Pekar, J. J., & Mostofsky, S. H. (2008). Meta-analysis of Go/No-go tasks demonstrating that fMRI activation associated with response inhibition is task-dependent. *Neuropsychologia, 46*(1), 224–232. https://doi.org/10.1016/j.neuropsychologia.2007.07.015

Swick, D., Ashley, V., & Turken, U. (2011). Are the neural correlates of stopping and not going identical? Quantitative meta-analysis of two response inhibition tasks. *NeuroImage, 56*(3), 1655–1665. https://doi.org/10.1016/j.neuroimage.2011.02.070

Šašinka, Č., Lacko, D., Čeněk, J., Popelka, S., Ugwitz, P., Řádová, H., Fabianová, M., Šašinková, A., Brančík, J., & Jankovská, M. (2023). ImGo: A novel tool for behavioral impulsivity assessment based on Go/NoGo tasks. *Psychological Reports, 126*(1), 434–476. https://doi.org/10.1177/00332941211040431

Weafer, J., Baggott, M. J., & de Wit, H. (2013). Test–retest reliability of behavioral measures of impulsive choice, impulsive action, and inattention. *Experimental and Clinical Psychopharmacology, 21*(6), 475–481. https://doi.org/10.1037/a0033659

Wessel, J. R. (2018). Prepotent motor activity and inhibitory control demands in different variants of the go/no-go paradigm. *Psychophysiology, 55*(3), Article e12871. https://doi.org/10.1111/psyp.12871

Wright, L., Lipszyc, J., Dupuis, A., Thayapararajah, S. W., & Schachar, R. (2014). Response inhibition and psychopathology: A meta-analysis of go/no-go task performance. *Journal of Abnormal Psychology, 123*(2), 429–439. https://doi.org/10.1037/a0036295
