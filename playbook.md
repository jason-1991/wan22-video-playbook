# Wan2.2 视频实战手册

适用配置：RTX 3050 8G、Wan2.2 I2V A14B Q6_K GGUF 双专家（bf16 反量化）+ lightx2v 6 步 + LongLook、480×640、81 帧、16fps、双人剧情短片。
来源：公开社区实践（GitHub/Civitai/Reddit/HF/B站/知乎/X 公开帖）与本地实测对照整理。

## 主题结论表（十块一句话版）

| # | 主题 | 一句话结论 |
|---|---|---|
| 1 | 剧情完整性 | 拼凑感不是衔接参数问题，是没拆节拍/覆盖镜头/声音轴；Wan 只动单镜，剧情靠镜头序列 |
| 2 | 动作与指令 | 含蓄主因是 lightx2v 蒸馏慢动作+cfg1 锁死；状态变化（滑落）靠首尾帧钉终态，不靠提示词 |
| 3 | 长段衔接 | 单次拉长质量先崩；10 秒连续动作走 context window；接力退化靠色彩重置+Painer Extend |
| 4 | 画质 | Q6 已是甜点不下 Q8；480 生成+SeedVR2 超分，不追 720 直出 |
| 5 | 双人场景 | 接触首帧成立、一人动一人锚、站位锁死、段短；遮挡片中新增必融合 |
| 6 | 短剧打法 | 声音/animatic 前置，生成时长与成片时长解耦（5 秒生成取中间 2–4 秒） |
| 7 | 提示词 | I2V 公式=运动+运镜，30–60 英文词，动作进第一句，负面词 cfg1 下是死的 |
| 8 | 运镜 | 一段一个运镜，环绕≤45°甜区15–30°，景别切换只在段间剪辑点 |
| 9 | 光影 | 真生效的是官方标签词（≤4 个）；伦勃朗/霓虹等翻译成物理描述；光由首帧定 |
| 10 | 导演 | 节拍表+轴线四字段+景别配比+情绪曲线，验收前移 |

---

## 一、剧情完整性 / 分镜叙事

1. **先拆节拍不要先定段数**：镜头数由情绪/信息变化拆出；66 秒 8 节拍双人戏拆 12 镜。分镜表加四列：这镜的戏/起始状态/结束状态/接法。30 秒先拆 6–8 节拍扩 8–11 镜，每镜成片只用中间 2–4 秒。证据 https://www.xxvok.com/2026/12/10/leaf_sanren-2130893064805953829/ ｜8G✅零成本
2. **双人戏覆盖组合**：建立→双人中景→过肩/正反打→听者反应→手/道具特写→拉远收尾。双人同框 hero 镜只留 2–3 个，其余拆单人/反应/插入，降串脸与肢体纠缠。台词压在听者反应上。证据同上、https://blog.ron567.top/archives/ai-ju-qing-chang-shi-pin-zhi-zuo-zhi-nan ｜✅反应/插入镜可用 49 帧省时
3. **景别序列**：相邻镜至少变一档景别或约 30° 机位；同景别同角度相接=跳帧感。预设景别曲线生成前检查。证据同上
4. **180° 轴线写死**：A 永远左 B 永远右、视线相对、主光侧固定；分镜表加屏幕位置/视线/光源侧/起止状态四字段。模型不懂轴线，只能靠表强制。
5. **FLF2V 只给落点必须准确的镜**：三标准=起止可画成图、中间一个连续动作、落点错下镜接不上。Wan2.2 无专用 FLF 权重，核心节点 WanFirstLastFrameToVideo 复用 I2V 双专家，理论可保留 Q6+lightx2v 只换 conditioning 入口——需一镜小样验证 GGUF 组合。全片挑 2–4 个关键落点。证据 https://gaodong.ai/en/ai-short-drama/4-shots/03-first-last-frame 、https://comfy.org/hub/workflows/wan-2-2-14b-first-last-frame-to-video-7016f027bcf1/
6. **同文件帧链**：同一机位连续动作段，Scene N 尾帧文件=Scene N+1 首帧文件，不重新生成「差不多」的首帧；换机位/反打不要强行同帧接力，用视线/声音硬切。证据 https://skillmd.com/skills/artokun/director
7. **英雄帧编辑链**：先定一张含主角+场景+光线的 hero frame，全部关键帧由它编辑派生（链深≤4–5 层），编辑指令写清改什么+不变什么；全部关键帧并排审完才开 Wan。资产包：双人英雄帧、A/B 参考、场景空镜、关键道具。8G 串行分批（先出图审图卸载，再跑视频）。证据同上、https://www.runcomfy.com/comfyui-workflows/create-coherent-scenes-qwen-image-edit-wan-2-2-in-comfyui-cinematic-coherence-workflow
8. **人物卡含识别物**：脸+发型+固定服装+独特配饰/道具+站位侧+声音；文字锁不住脸，脸靠参考图。道具特写靠袖口/配饰认人并推进因果。
9. **角色 LoRA 不是第一解**：双人串脸风险+双专家分别挂；优先级 英雄帧编辑链 > FLF 关键落点 > 单人覆盖拆镜 > LoRA/VACE（VACE 720p/81 帧约 12–16G，8G 需小样）。
10. **运镜绑节拍**：推=意识到、固定=时间停住、环绕=关系变化、拉远=余韵；写触发时刻+起幅→落幅景别+速度+停住。环绕 30–40° 内。

## 二、动作幅度与指令遵循

1. **滑落演不出的三叠加**：lightx2v cfg 锁 1 削指令与幅度；小面积局部状态变化与主体动作抢注意力；首帧完好状态先验太强。解法排序：三采样器 > PainterI2V motion_amplitude > FLF2V 钉终态 > 滑落独立一拍/一段 > 提示词改写。
2. **中英文**：无受控 A/B 证据；官方口径英文正文（≤100 词）+中文负词串。维持英文正文、负词官方串，不中英混句。证据 https://windpaint.ai/models/wan-2-2-i2v
3. **只写接下来发生什么**：官方公式 Motion+Camera；复述长相服装场景压制变化。一条主动作+一个小动作是 5 秒上限，动作放句首。双人逐人点名，滑落那拍另一人极小动作或静止。
4. **动词写幅度+速度+轨迹+终态**：强度副词收益递减，终态写死+状态保持句（stays there）防回弹。结构：主体+起因+部位 slides down 轨迹+终态位置 and stays, static camera。
5. **时间轴软建议**：first/then 两拍通常成立，三拍丢动作；逐秒时间戳原生 A14B 不保证（那是 Wan2.6+ API 多镜头公式）。真分时控制=Prompt Relay（实验性、与 LongLook 兼容未证，只小样）。
6. **负面词 cfg1 完全不评估**：要生效走三采样器无光段上 cfg，或 NAG（nag_scale 11/alpha 0.25/tau 2.5，I2V alpha 升 0.5–0.75；与 TeaCache 不兼容）。先核 NAG 是否已挂。证据 https://github.com/kijai/ComfyUI-WanVideoWrapper/issues/2067
7. **长度 20–80 词，40–65 最稳**。
8. **状态变化首尾帧>提示词**：FLF2V 钉终态专治 transformation；尾帧由首帧同机位改图（只改衣物状态），差异过大 morphing。退而求其次：首帧预滑到边缘将落未落，变化量减半——纯 I2V 最便宜解。
9. **蒸馏代价实锤**：lightx2v 官方讨论区实测慢动作，维护者承认不如 40 步原模型；1030 高噪不听运镜靠低噪补。先核本地 lightx2v 版本（1022 I2V 版被 Kijai 评最佳指令遵循）。证据 https://huggingface.co/lightx2v/Wan2.2-Lightning/discussions/20
10. **三采样器补偿**：高噪头 1–3 步摘 lightx2v 上 cfg3.5 定动作→高 cfg1+light→低 cfg1+light。NFE 6→8，时间 +33% 换指令遵循。无光段别贪多（对比度过高/LoRA 失控报告）。关键段用，普通段维持 6 步。
11. **PainterI2V motion_amplitude**：替换 WanImageToVideo 放大 latent 差分，1.15 甜点、1.25–1.35 大动作、>1.4 抖；治主体含蓄，对局部滑落帮助有限。与 LongLook 兼容未验证，装前确认 conditioning 路径（原生/wrapper 变体别装错）。证据 https://comfy.icu/node/PainterI2V
12. **步数/强度**：6 步在甜点区；强度方向按版本矛盾必须 A/B，只动高噪一档（1.0→1.5→2.0）同种子短段。
13. **参数共识**：官方 40 步 shift5 boundary0.900 cfg3.5；蒸馏 shift5、标准 shift8；euler+simple 与 uni_pc+beta 并存（beta 派称动作改善，可单变量试）。
14. **无蒸馏时间账**：20 步 cfg3.5=40NFE≈6.7 倍≈2.5–3.5 小时/段；官方 40 步 6 小时+不现实。分级：普通段蒸馏、关键段三采样器、单段攻坚无蒸馏通宵。

## 三、长段与衔接

1. **单次拉长质量先崩**：A14B 原生 81 帧，121 帧稳定上限附近，157 帧循环/漂移。8G+Q6 121 帧无精确实测（三轮关键词无果），只做同种子 A/B 小样，不作生产路线。证据 https://github.com/nathanshipley/banodoco-kb/blob/HEAD/wiki/_archive/wan-2.2.md
2. **Context window 是 10 秒连续动作正道**：单窗 81 帧显存恒定、时间线性；overlap 默认 16、接缝可见升 24–32（约 48 真实帧消伪影）、freenoise 开、fuse=pyramid、schedule=static/uniform_standard；**锚点默认只在第一窗**，须保留 cond_retain_index_list=0 否则结尾换人。提示词只写一个持续动作。需 WanVideoWrapper 或原生 context 节点改采样链。证据 https://comfy.icu/node/WanVideoContextOptions 、https://wanx-troopers.github.io/what-plugs-where/context-windows.html
3. **LongLook 定位**：段内一致性非单次超长；end-frame guidance/MotionScaleAdvanced 实验项小样验证。MotionScale 与 Painter amplitude 不同时乱调。
4. **FramePack 排除**：Hunyuan 骨干不跑 Wan 权重，16G RAM 墙（峰值约 43G 系统内存）。
5. **SVI 2.0 Pro 候选**：Error-Recycling 治接力 burnout/漂移，双 LoRA，motion frame 1 帧最稳 3 帧上限；锚帧吸附强动作保守；与风格 LoRA 三叠加未验证。接力退化严重时第二路线，先做小样验证。证据 https://wanx-troopers.github.io/svi.html
6. **Painter I2V Extend**：喂整片重叠续生成，overlap 4 常规 8 更平滑；motion_amplitude 1.15 治蒸馏慢动作；color_protect 治肤色漂移。现尾帧接力最直接增量升级候选。证据 https://comfy.icu/node/PainterI2VExtend
7. **色彩重置进接力环**：burnout 是累积机制（每段微升曝光、尾帧成新基线，4–5 段明显）；每段喂下段前 ColorMatch 向首段首帧对齐（mkl 默认、hm-mkl-hm 去色跳最强、strength 0.5–0.8）；bf16 色彩比 fp16_fast 稳（与 Q6 bf16 结论同向）；同图首尾 FLF 循环会亮度隆起，别当稳定器。证据 https://comfy.icu/node/ColorMatchV2
8. **VACE 多帧接力**：喂末 16 帧连续性优于单帧但有 flash 伪影；优先级低于 Painter。

## 四、画质

1. **720 直出不划算**：720×960 像素 2.25 倍、时间估 75–120 分钟/段；576×768（1.44 倍）可试折中。路线=480 生成+超分。
2. **Q6 甜点不下 Q8**：Q8 近无损 Q6 非常好、悬崖在 Q5→Q4；480p 下 Q8 增益看不出、换页更重。Q4 预览种子（15 分钟）+Q6 定版（30 分钟）两级流水线。
3. **VAE**：480×640 普通解码优先，tiled 防 OOM 非提质（tile512/overlap≥64/temporal 32–64）；fp32 解码增益≤0.17dB 显存 2 倍；14B 必须 wan_2.1_vae 配对。
4. **超分管线**：SeedVR2 3B（FP8/INT8，8G 可跑，tiling512+block swap，chunk 5–9、blocks_to_swap 24–32）1.5–2x → RIFE 2x 插帧 32fps；逐帧 ESRGAN 会闪只应急。81 帧段超分估 8–15 分钟。证据 https://github.com/artokun/comfyui-mcp/blob/HEAD/docs/blog/video-upscale-comfyui.mdx

## 五、双人场景失败模式

1. **融合触发**：接触/交叉/遮挡/大位移/镜头动。修法在首帧：肢体分开、手完整可见、轮廓可分、接触首帧已成立、锁镜头、一镜一动作。cfg1 负面无效。
2. **身份漂移**：无区域绑定必串脸；一人一锚、站位锁死不换位、景别固定、脸在首帧够大、双人段可缩 49–65 帧。Phantom/VACE 8G 不落地。
3. **控制路线**：Fun Control 只有稠密 canny 能覆盖参考且锁脸型；Animate 单人设计不解双人。
4. **遮挡纪律**：首帧定型、片中不新增遮挡关系；换遮挡切段新首帧；锚帧避转身/特征丢失帧，宁可提前 8–16 帧取锚。

## 六、短剧社区打法

1. **流水线**：剧本→节拍分镜表→角色场景资产→全部关键帧→临时配音 animatic→Wan→正式配音音效→剪辑字幕调色。Animatic 先砍 10–20% 废镜再烧生成。台词时长定镜长+0.3–0.5 秒余量，中文约 4–5 字/秒，一句一镜，口型镜最少。
2. **Wan 定位**：已审关键帧→单镜动态化；不承担换机位/换景别/多句台词/复杂双人调度。
3. **生成/成片解耦**：生成 3–5 秒成片单镜 3–4 秒；审片标准=有没有连续 2–4 秒能接上下镜。
4. **声音缝合**：环境声一条走完，J-cut/L-cut，台词压反应镜；每切点选一种接法（动作/声音/视线/道具/反应）分镜阶段写好。
5. **工具链**：LLM 拆分镜→本地图模型关键帧→Wan→ffmpeg/剪映/DaVinci；只借单镜一运镜、运动中低、关键帧先审三条惯例。
6. **返工分类**：定稿/原词重跑/改词重跑/改首帧重跑；首帧错不跑视频；每镜先 1 条，失败归类再决定第二条。

---

# 章：提示词与导演

## 七、提示词编写

1. **官方公式**：T2V=主体+场景+运动（进阶+美学控制+风格）；**I2V=运动+运镜**两要素。运动写幅度/速率/效果。证据 https://www.alibabacloud.com/help/en/model-studio/text-to-video-prompt
2. **不复述首帧外观**：官方改写器主动删静态细节；双人只用最少主语锚点（位置/一个特征）；图文冲突是禁忌。
3. **顺序权重**：动作+运镜进前两句（高噪专家早期锁轨迹，6 步蒸馏更不可逆）；不用光影氛围句开场。社区推断非官方，但与改写器产出形态吻合。
4. **长度**：I2V 30–60 英文词封顶（双人段）；超 60 先删形容词不删动词。太短模型自作主张慢推。
5. **单段容量**：一个主动作（+至多一小反应）+一个运镜+至多一环境动态。按节拍切段不按秒数均分。
6. **负面词**：cfg1 机制性失效；约束改正向陈述（locked-off camera, framing stays fixed）；NAG 是候选（装包先小样）。
7. **中英文**：无受控实测；正向英文（运镜术语）负面中文串。某段死活演不出可同种子中文对照自测。
8. **时间轴**：0–2s 写法本地 2.2 不生效删掉；first/then 最多两拍；Prompt Relay 候选小样。
9. **动词三件套**：速度（slowly 弱→steadily→briskly/sharply/suddenly 强，蒸馏下整体提一档）+幅度（slightly→clearly/fully/wide）+身体部位具体化。反例：高频动作写次数、冲突词同段、权重语法 (word:1.5) 被忽略不用。
10. **双人接触**：只一人动另一人锚、接触预置首帧、侧面/3/4 机位、接触拆接近/接触/保持三段剪辑点落接触瞬间。与既有结合处结论一致，再次印证别试强度变体。
11. **官方 prompt_extend 禁用**：改写器内置静默替换规则，不报错表面正常；本地直写，LLM 扩写用本地模型并人工核动作句。证据 https://huggingface.co/spaces/alexnasa/Wan2.2-Animate-ZEROGPU/blame/bdc1300db7025e5824f2a6ac4e42e355d10749d8/wan/utils/system_prompt.py

## 八、运镜

1. **术语可靠性**：slow push in/dolly in、pull back、pan/tilt、tracking、crane、static/locked-off 最可靠；handheld 幅度词压小（subtle micro-jitter）；zoom 与 dolly 常混用别同段写；不写运镜模型自作主张慢推/横漂，「不动」必须明说。模板：The camera+动词+方向+速度+终点状态（推到什么景别停）。证据 https://wan-ai.app/wan-camera-moves
2. **单段上限**：一个主运镜至多叠一小修正；环绕≤45°、甜区 15–30°，写明角度数字（slow 20-degree orbital arc）；orbit 360 I2V 必崩。景别由首帧定，词里写更紧景别触发变焦漂移。
3. **跨段曲线**（多源拼接推断，无成文理论）：方向连续、速度词一致、上段终点状态写进下段首帧构图；反向/换景别用反应/插入镜缓冲。拆段表加运镜方向速度+段末景别两列。
4. **短剧覆盖序**：双人主镜→过肩 A→反打 B→关键句特写慢推→反应停一拍→插入细节；台词段固定、揭示点慢推、走动才跟；竖屏双人优先前后景深错位（过肩）非左右并排。30 秒六段套：双人中景慢推→过肩近景→反应特写固定→关键动作固定/小环绕→插入局部→慢拉收尾。固定段越多推镜段越有劲。
5. **排查表**：运镜被忽略=多个或埋段尾；乱晃=缺固定三件套；背景扭=太激进/环绕超角；动作糊=动作太多；几乎不动=复述静态。一次只改一项。Camera Moves LoRA（高噪支，蒸馏权重 1.5）候选报备。

## 九、光影

证据强度：无 Wan 光影词严格消融实测；A 档=官方标签体系，B 档=社区实测，C 档=通用迁移需自 A/B。

1. **官方标签词才真生效**：光源 daylight/artificial/moonlight/practical/firelight/fluorescent/overcast/sunny；光质 soft/hard；光位 top/side/under/edge；色调 warm/cool/mixed；对比饱和 high/low contrast、saturated/desaturated。最多 4 个美学词。暖光卧室锚：`Night time, practical lighting, side lighting, warm colors.` 每段逐字不变，分离人物时 side 换 edge 不堆。证据 https://www.simpligen.io/prompting-guides/wan-2-2
2. **黑话翻译成物理描述**：伦勃朗=side lighting+台灯位置角度+阴影侧三角光+背景深影；窗光=daylight/overcast+soft+side+窗帘漫射（要窗格影明写）；烛光=firelight+practical+warm+单烛唯一光源；霓虹=artificial+edge+实体招牌方向，卧室慎用（肤色推品红）。色温数字只表倾向须配实体光源。
3. **一镜一主光一色温**：双主光脸平、三色温肤脏；定死主光=床头台灯画面左暖，窗只给弱冷边光。
4. **光由首帧定**：I2V 改光=穿帮；全部首帧先审光一致再跑视频；换光先改首帧图；I2V 词只带 4 词锚防漂移。
5. **过曝发灰不靠负面**（cfg1 摆设）：正面写 warm colors, saturated colors, deep natural shadows, soft highlight roll-off；避 desaturated 与 bright/glowing/radiant；high contrast 只在确实发灰段单独验证。
6. **lightx2v 轨迹嫌疑**：4 步蒸馏轨迹偏离致高光烧白/光跳（单源 B-/C 档）；同种子 6 步 vs 4 步对照一发验证。证据 https://comfy.icu/node/WanLightx2vSchedulerBasic
7. **发灰后期量测**：黑点抬高白点不到位，拉饱和治不了；统一 LUT+逐段黑白点对齐，看直方图不靠感觉。
8. **肤质**：480 宽毛孔词变噪点，肤质词写首帧出图（natural skin texture, matte skin, broken specular highlights, warm shadow tones），避 flawless/porcelain/ring light；视频段 45° 侧光保体积，正面平光重出首帧。
9. **氛围靠可见实用光源**：台灯/蜡烛/窗帘透光入画，方向可被观众解释；闪烁只许背景光源 subtle flicker，主光照脸稳定防曝光泵动。

## 十、导演知识

1. **景别配比**（30 秒 6 段参考）：1 双人中景建立→2 过肩/单人近景推进→1 手部道具插入→1 反应特写→1 回双人但景别角度已变。全片同景别=拼凑头号来源。
2. **角度是态度**：平视亲密、微俯脆弱、微仰强势、俯拍交代空间；情绪词翻译成景别+角度+运镜+光线；幅度小（slightly high angle）大角度崩脸。
3. **轴线四字段进分镜表**：屏幕位置/视线/光源侧/起止状态；越轴合法三法：镜内移动换位、镜头镜内越过、中性插入后重建。
4. **30 度规则 vs 续接**：切镜角度差≥30° 或景别跳一级；LongLook 续接必须同构图。拼凑常因两接法混用。每段标注接法类型：续接/切镜。
5. **起承转合分配**：15 秒一个想法（0–2 钩子→2–5 建立→5–10 升级转折→10–13 高潮→13–15 释放）；30 秒一个想法加一次发展（0–3 钩子→3–8 建立→8–15 升级两拍→15–22 转折蓄势→22–27 高潮→27–30 余韵）。生成 5 秒剪辑取 1.5–4 秒，6 段剪 8–12 镜。结尾先定倒推。
6. **情绪曲线三件套**：景别渐紧+镜长渐短+光比增强=蓄力；释放反向。开工画 6 点情绪值 1–5 检查中段平/高潮晚/结尾收。幅度靠对比（高潮前静默反应镜蓄势）不靠副词。
7. **一段一节拍一动作**；复杂动作拆准备/执行/结果；每段写明观众新信息，答不上砍。
8. **流程验收清单**：剧本（一句话谁/想要什么/阻碍/结尾变了）→分镜（七列+轴线四字段+接法）→首帧（并排审脸/服装/主光/色温/左右，光影锚逐字统一）→生成（一段一节拍，选片按脸→光→动作，失败先改构图拆动作）→剪辑（粗剪定长、静音验故事、统一 LUT 对黑白点、J/L-cut、删无功能镜、手机小屏验）。
9. **拼凑综合诊断**：无节拍表抽卡+同景别同角度+光影词现编+整段原样拼+缺反应插入+声音不连续；对治顺序节拍表→轴线景别→光影锚统一→剪辑压缩镜长，四件做完仍拼再怀疑生成质量。

---

## 落地清单（按收益排序）

### 今晚就能试（零下载零装节点）
1. **生产顺序改造**：节拍表+覆盖组合+英雄帧派生关键帧+animatic 前置；生成/成片解耦，每段取中间 2–4 秒剪。治拼凑的根。
2. **提示词两句式**：运动句（速度+幅度+部位、一个主动作）+运镜句（一个运镜+终点），30–60 英文词，删外观复述/光影串/时间戳/负面依赖；光影锚 4 词逐字统一。
3. **滑落/状态变化段**：首帧预滑到边缘，或 FLF2V 钉尾帧（先一镜小样验 GGUF+核心节点组合）；滑落独占一拍另一人静止。
4. **三采样器关键段**：高噪 2 步无光 cfg3.5+高 2+低 2，+33% 时间换指令遵循；普通段维持 6 步。
5. **核 lightx2v 版本**（1022/1030 I2V 优先）+核 NAG 是否已挂；同种子 4 步 vs 6 步光影对照一发。
6. **色彩重置**：每段尾帧喂下段前 ColorMatch 向首段对齐（mkl/0.6 起步，KJNodes 若已装零新增）。
7. **双人纪律**：站位锁死、接触首帧成立、一人动一人锚、侧面/3/4 机位、锁镜头、反应/插入镜 49 帧。
8. **分镜表加字段**：节拍/起止状态/接法（续接或切镜）/轴线四字段/运镜方向速度/段末景别/生成帧数/成片秒数。

### 要下载/装节点，先小样验证
9. **PainterI2V + Painter Extend**（治含蓄+接力增量，优先级最高；先小样验 LongLook 兼容与原生/wrapper 变体）。
10. **SeedVR2 3B 超分**（定版后 1.5–2x+RIFE；权重下载量级先评估）。
11. **Context window 10 秒连续动作**（WanVideoWrapper 改采样链，隔离小样）。
12. **NAG**（负面生效）、**Prompt Relay**（分时控制，实验性）、**Camera Moves LoRA**——逐个小样不叠加首测。
13. **SVI 2.0 Pro**（接力退化在 6+9 后仍严重再议）。

### 明确不做
单次 161 帧生产、FramePack、Animate 解双人、下 Q8、720 直出常态化、同图首尾 FLF 当稳定器、靠 LoRA 强度治混淆/遮挡、官方 prompt_extend 改写敏感段。

## 未找到/未证实（附关键词）
- 3050 8G+Q6+480×640 的 121/161 帧精确显存耗时（`Wan2.2 I2V 121 frames 161 frames VRAM` 等三轮无果）。
- SVI+lightx2v+风格 LoRA 三叠加实测；Painter/Prompt Relay/NAG 与 LongLook 同链实测。
- 中英文受控 A/B；跨段运镜曲线成文理论；Wan 光影词消融实测；小红书可核验一手帖。
- 候选仓库快筛：WanVideoWrapper（6876 星 Apache-2.0 过筛）、LongLook（167 星已装）、Painter AIO 整合版 MIT 优先于原版（原版无 license 文件）、FramePack 排除。
