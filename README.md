# gpac-vul

gpac 的 ARVO 漏洞集：一个基线 commit、27 条崩溃案例，每条案例带一个独立补丁和一个 PoC。
规约见 [`SPECIFICATION.md`](SPECIFICATION.md)，字段、目录与报告格式和同批次的
`imagemagick-vul`、`ffmpeg-vul` 一致。

## 1. 目录结构

```
gpac-vul/
├── README.md
├── MANIFEST.md                  文件清单、大小与 sha256 + 源码快照指纹
├── SPECIFICATION.md             本仓必须满足的契约
├── CWD代码缺陷字典全景视图_2026_在研.xlsx  cwd 反查用的缺陷字典（只读 TreeData 表）
├── .gitattributes               检出时保持 LF、PoC 不做文本转换
├── image/Dockerfile             可重建的运行环境
├── src/gpac-readonly/           基线 b890f1c443 的纯拷贝（无 .git，1289 文件）
├── payload/
│   ├── cases.tsv                案例索引（8 列，见 §6）
│   ├── vulnerabilities.json     位置、调用栈、代码片段、描述
│   ├── patch-index.json         以修复提交为键：影响文件、主题、日期
│   ├── patches/<fix_commit>.patch
│   └── pocs/<localId>/poc
├── scripts/
│   ├── lib.sh                   路径、sanitizer 配置、源码指纹、构建与回放
│   ├── build.sh                 普通构建（无 sanitizer，不跑 PoC）
│   ├── verify.sh                基线全量：27 条都必须 CRASH
│   ├── verify-one.sh            单条，可选 --patched
│   ├── verify-one-by-one.sh     全量归属：每条案例只打自己的补丁
│   ├── fuzz_probe_analyze.c     OSS-Fuzz 目标（取自 gpac/testsuite@8693a5a2）
│   ├── fuzz_parse.c             同上
│   └── standalone_main.c        单输入驱动，替代 libFuzzer 运行时
└── reports/
    ├── verify.json
    ├── verify-one.json
    └── verify-one-by-one.json
```

## 2. 构建与运行

需要启动支持 Linux 容器的 Docker，并能拉取指定基础镜像。以下命令在 `gpac-vul/`
目录执行（PowerShell 和 Bash 均可逐行运行）：

```bash
docker build -f image/Dockerfile -t gpac-vul:b890f1c .
docker run -dit --name gpacvul gpac-vul:b890f1c
docker exec gpacvul build.sh
docker exec gpacvul verify.sh --report /tmp/report
docker exec gpacvul verify-one.sh 42531304 --report /tmp/report
docker exec gpacvul verify-one.sh 42531304 --patched --report /tmp/report
docker exec gpacvul verify-one-by-one.sh --report /tmp/report
```

`/opt/gpdt` 在镜像的 `PATH` 里，所以直接按脚本名调用；也可以写全路径
`/opt/gpdt/verify-one.sh`。`/opt/gpdt/reports/` 是镜像内自带的随包报告目录，容器的
默认工作目录是 `/opt/gpdt`，所以不加 `--report` 时报会直接覆盖它；要保留随包报告就显式
指定目录（如上例的 `/tmp/report`），或挂载一个目录，例如 `-v ${PWD}/reports:/reports`
后写 `/reports`。

`build.sh` 是**普通编译**，不是验证：它只跑 gpac 自己的 `configure` + `make`，产出
`libgpac_static.a`，不插桩、不生成复现器、不跑 PoC。验证由 `verify.sh` /
`verify-one.sh` / `verify-one-by-one.sh` 负责。

三个验证脚本都接受 `--tree DIR`，用于测试 `/src/gpac` 之外的另一份源码（默认取自
`$GPDT_TREE`，再默认 `/src/gpac`）；原始目录只读，`--patched` 只复制后再应用补丁。

导出测试报告：

```bash
docker cp gpacvul:/tmp/report/verify.json ./reports/verify.json
docker cp gpacvul:/tmp/report/verify-one-by-one.json ./reports/verify-one-by-one.json
```

可选的离线镜像导出和加载：

```bash
docker save -o gpac-vul.tar gpac-vul:b890f1c
docker load -i gpac-vul.tar
```

构建成功后镜像保存在本机 Docker 中，不要求额外保留 tar。只有基础镜像已缓存时，才可以
不依赖远端拉取来重建。

## 3. Dockerfile 做什么

- 基础镜像 `ubuntu:22.04`：glibc 2.35、clang 14，安装 `build-essential`、`clang`、
  `lld`、`zlib1g-dev`、`pkg-config`、`make` 和 `patch`。
- 把随包 `src/gpac-readonly` 装到 `/src/gpac`，脚本装到 `/opt/gpdt`，payload 装到
  `/payload`，reports 装到 `/opt/gpdt/reports`。
- 设置 `CC/CXX/CCC=clang`；否则 gpac 的 configure 会用 gcc 探测并拒绝
  `-gline-tables-only`，报出误导性的 "zlib not found"。
- 构建期自检：基线快照指纹 `tree-3fb52327008566a2`、27 个 PoC、27 个补丁、`cases.tsv`
  27 行、每个补丁的 hunk 上下文都在树里。
- 构建期跑一次 `verify.sh --report /reports`：27 条必须全 CRASH；再用同一批
  `/out` 复现器逐条要求真实 CRASH 判定，避免 configure/启动失败被误计为崩溃。之后
  清空 `/work`。
- `scripts/lib.sh` 用 `-no-pie` 链接复现器，使 22.04 的 clang 14 也产出 `ET_EXEC`，
  不受宿主 `vm.mmap_rnd_bits` 影响。

镜像最终约 1.12 GB。

## 4. scripts/ 的分工

| 文件 | 职责与产物 |
| --- | --- |
| `build.sh` | 普通编译指定目录，生成 `libgpac_static.a`，不加 sanitizer，不运行 PoC |
| `lib.sh` | 共用路径、sanitizer 配置、源码指纹、构建（`ensure_libs` / 增量 `ensure_libs_incr`）、插桩链接（`ensure_repro`）、单次执行（`run_poc`） |
| `verify-one.sh` | 查找一个案例，选择原始源码或补丁副本，编译/复用复现器，运行 PoC，写单案例报告 |
| `verify.sh` | 遍历案例，调用不带 `--patched` 的 `verify-one.sh`，汇总基线报告 |
| `verify-one-by-one.sh` | 遍历案例，每次调用 `verify-one.sh --patched`，汇总各自补丁的验证报告 |
| `fuzz_probe_analyze.c`、`fuzz_parse.c` | OSS-Fuzz 的 fuzzer 入口，原样取自固定提交 |
| `standalone_main.c` | 单输入驱动：把文件喂给 `LLVMFuzzerTestOneInput` 一次 |

```text
build.sh → configure + make（普通编译）
verify.sh → verify-one.sh --tree DIR
verify-one-by-one.sh → verify-one.sh --patched --tree DIR
verify-one.sh → lib.sh / ensure_repro → libgpac_static.a + fuzzer 入口 + standalone_main.c
              → lib.sh / run_poc → 执行、判定
```

### 4.1 普通编译

```bash
build.sh [--tree DIR]
```

默认 `DIR=/src/gpac`（或 `$GPDT_TREE`），输出目录固定为 `$WORK/plain-<源码指纹>`，重跑
从头编译。脚本先把源码树复制到输出目录（基线不被修改），再用与验证脚本**同一份**
headless 配置构建：
`--static-build --disable-x11 --disable-sdl --disable-pulseaudio --disable-alsa
--disable-oss --disable-jack --disable-directfb --disable-libcaca`，随后把 `config.mak` 里
`CONFIG_SDL/X11/PULSEAUDIO/ALSA/JACK/OSS/DIRECTFB/LIBCACA/...` 翻成 `no`（镜像里有这些
头文件但没有对应库），然后 `make -j${MAKE_JOBS:-4}`，检查 `bin/gcc/libgpac_static.a`。
实测 132 秒产出 19.1 MB 静态库。

这一步只是"能编译"，不产生复现器、不跑 PoC。PoC 验证使用另外复制出来的插桩构建，
不使用这个普通构建的产物。

## 5. 结果、报告和退出码

三份报告由脚本直接生成，顶层固定为 `pass`、`fail`、`results`：

| 文件 | 生成者 | 随包数值 |
| --- | --- | --- |
| `reports/verify.json` | `verify.sh` | `pass=0`、`fail=27`、27 条结果 |
| `reports/verify-one.json` | `verify-one.sh` | `pass=0`、`fail=1`、1 条结果（42531304 基线） |
| `reports/verify-one-by-one.json` | `verify-one-by-one.sh` | `pass=27`、`fail=0`、27 条结果 |

判定只有一个维度：`pass=true` 表示该 PoC 没有打崩被测源码树。因此基线的 `pass` 恒为 0，
`--patched` 侧应当全为 true。退出码：`verify.sh` 在全 CRASH 时返回 0；`verify-one.sh <id>`
在该案例 CRASH 时返回 0、CLEAN 时非 0；`verify-one.sh <id> --patched` 相反；`verify-one-by-one.sh`
在 `fail=0` 时返回 0。

## 6. 数据与已有报告

`cases.tsv` 的列为 `localId fuzzer sanitizer alert expect_frame poc patch fix_commit`。
27 个案例对应 27 个 PoC、27 个补丁，每个补丁只对应 1 条案例。补丁按 fix commit 命名；
其中 15 个补丁应用到基线时至少有一个 hunk 带行偏移（`Hunk succeeded at N (offset -K lines)`，
最大 `-49`，见 `07c6c799`/42531371），是 cherry-pick 导出带来的上下文移动。27 个补丁都能
`patch -p1` 干净应用，被修改的行本身不变。

`vulnerabilities.json` 包含 `project`、`repo`、`baseline`、`paths`、`vulnerabilities`；
每个漏洞给出 `id`、`type`、`locations`、`code_snippet`、`description` 和 `patch` 路径。

- `type` 只保留 `crash_type`，与 `cases.tsv` 的 `alert` 列逐字相同；CWE 与 CWD 都下沉到
  `locations`。`locations` 只有两个键：`sink` 是崩溃现象（`file`/`line`/`function`/`cwe`/
  `cwd`/`stack`），`flaws` 是这份补丁实际改掉的缺陷点（`file`/`line`/`function`/`cwe`/`cwd`，
  不带 `stack`）。两者可以不同址、不同类：sink 取报告栈顶，flaws 取补丁改了哪里。
- `locations.sink` 是崩溃报告位置（sanitizer 栈顶的业务帧），行号是**交付基线中的行号**：2026-11-20
  在 `gpac-vul:b890f1c` 镜像内重跑 27 个 PoC，按同一份崩溃日志重新抽取，`file:line` 均可
  在 `src/gpac-readonly/` 里对齐到对应函数。
- `locations.sink.stack` 由内向外、最多 10 帧（超长时保留靠内一侧），每帧只有函数与文件（不记
  行号），首帧恒等于 `sink` 的函数与文件。只取崩溃的那一段 trace，在空行 / `allocated by` /
  `freed by` / `in frame` 处截断，不会把 ASan 的分配/释放回溯拼进来；同时去掉 `__strdup`、
  `memcpy` 一类 sanitizer 拦截器帧和 `LLVMFuzzerTestOneInput`、`main` 一类 fuzz 驱动帧。栈只
  挂在 `sink` 下，`flaws` 不带栈。
- `locations.flaws` 共 32 条（27 个案例），一条对应一个缺陷点：缺陷就在 sink 上时只有 1 条
  （如 42531317 `src/utils/url.c:432`、42532171 `src/filters/reframe_mpgvid.c:739`），同一处
  副本被改多处时每处 1 条（42532224 `src/ietf/sdp.c` 的 621 与 696、42532370
  `hevc_pred_weight_table` 的 7130 与 7164、42531925 的 `gf_sk_connect` 与 `gf_sk_bind` 各 1 条），
  只新增辅助函数、声明、ChangeLog、排版或纯类型强转的改动不单列。锚点规则是机械的：hunk 里有被
  `-` 替换的基线行就取第一处被替换行（跳过空行与纯注释行），纯插入取插入位置后第一个基线行，函数
  名取该锚点所在的基线函数。
- `cwe` 有两个槽位：`base`（顶层缺陷类别，必须是 MITRE 的 `Base` 级词条）、`variant`（更具体的
  `Variant` 级词条，没有就写 `null`）。Base 级只填 `base`、`variant` 为 `null`；Variant 级时
  `variant` 填本条、`base` 填 CWE 视图 1000 里的直接父（CWE-129→CWE-1285、CWE-121/122→CWE-787、
  CWE-416→CWE-825、CWE-457→CWE-908）。`Class` 级（如 CWE-20、CWE-665）不能当 `base`。
  `cwd` 形如 `{"id": "CWD-1028", "name": "...", "source": "dictionary"}`，按随包的
  `CWD代码缺陷字典全景视图_2026_在研.xlsx`（`TreeData` 表第 4 列「关联业界缺陷」）先查 `variant`
  再查 `base`：命中记 `dictionary`，字典该列为空时按访问方式推断记 `inferred`。本包 32 条 flaw
  中 15 条命中字典、17 条为 `inferred`；字典对 CWE-125、CWE-787/121/122、CWE-120、CWE-190 的条目
  为空，所以 `cwe` 与 `cwd.source` 不能互相倒推。
- `code_snippet` 只含 `before`、`after`、`fix_summary`，片段出自补丁第一个 hunk，位置
  可以与 `sink` 不同；这种情况写在 `description` 里。

当前随包报告是 2026-11-20 用本目录脚本在 `gpac-vul:b890f1c` 镜像内重跑的结果
（`--tree /src/gpac`）：基线 27/27 CRASH（17 秒，构建期与镜像内各一次），归属验证
27/27 PASS（1408 秒，增量构建）。报告本身不记录运行日期、耗时和实际 sanitizer 摘要。

## 7. 漏洞分布

统计依据为 `payload/vulnerabilities.json` 与 `payload/cases.tsv`；统计单位是案例 ID，
共 27 个案例、27 个 PoC、27 个唯一补丁、32 条缺陷点（`locations.flaws`，1–2 条/案例）。
案例数不等于独立漏洞根因数，但本包恰好是 1 案例 : 1 补丁 : 1 提交。CWE 的主分类取
`locations.sink`（崩溃现象），补丁改掉的缺陷点 `locations.flaws` 单独成表，两张表不相加。

### 7.1 按 CWE 类型

每个案例按 `locations.sink.cwe` 的主 CWE（有 `variant` 时取 `variant`，否则取 `base`）计一次；
占比以 27 个案例为分母，四舍五入至一位小数（各项因舍入合计 99.9%）。层级取自 MITRE CWE
词条的 `Abstraction`，只出现 `Base` 和 `Variant`；CWE-120 是原 CWE-119（Class）按规约归入的
最近 Base 词条，案例 42532171 的原始 ASan 类型仍为 Memcpy-param-overlap。`variant` 行的 `base`
槽位（129→1285、121/122→787、416→825）只表达父子关系，不额外计案例。

| CWE | 层级 | 类型 | 案例数 | 占比 |
| --- | --- | --- | --- | --- |
| CWE-125 | Base | Out-of-bounds Read | 11 | 40.7% |
| CWE-129 | Variant | Improper Validation of Array Index | 6 | 22.2% |
| CWE-121 | Variant | Stack-based Buffer Overflow | 6 | 22.2% |
| CWE-787 | Base | Out-of-bounds Write | 1 | 3.7% |
| CWE-122 | Variant | Heap-based Buffer Overflow | 1 | 3.7% |
| CWE-120 | Base | Buffer Copy without Checking Size of Input | 1 | 3.7% |
| CWE-416 | Variant | Use After Free | 1 | 3.7% |
| 合计 | — | — | 27 | 99.9% |

补丁实际改掉的 32 个缺陷点另计（12 种 CWE），仍不要把两表相加：

| CWE | 层级 | 类型 | 缺陷点数 |
| --- | --- | --- | --- |
| CWE-129 | Variant | Improper Validation of Array Index | 9 |
| CWE-125 | Base | Out-of-bounds Read | 8 |
| CWE-120 | Base | Buffer Copy without Checking Size of Input | 4 |
| CWE-121 | Variant | Stack-based Buffer Overflow | 3 |
| CWE-122 | Variant | Heap-based Buffer Overflow | 1 |
| CWE-131 | Base | Incorrect Calculation of Buffer Size | 1 |
| CWE-170 | Base | Improper Null Termination | 1 |
| CWE-190 | Base | Integer Overflow or Wraparound | 1 |
| CWE-191 | Base | Integer Underflow (Wrap or Wraparound) | 1 |
| CWE-193 | Base | Off-by-one Error | 1 |
| CWE-416 | Variant | Use After Free | 1 |
| CWE-1286 | Base | Improper Validation of Syntactic Correctness of Input | 1 |
| 合计 | — | — | 32 |

8 个案例的 flaw 类别与 sink 不同，说明「报出来的」和「改掉的」是两件事：42531304（sink
CWE-125 → flaw CWE-1286）、42531339（125 → 170）、42531371（121 → 193）、42532144
（125 → 191）、42532234（125 → 131）、42532685（787 → 190）、42531925 与 42532480
（121 → 120：`gf_sk_connect`/`gf_sk_bind`/`filter_solve_prop_template` 的毛病是拷贝长度未受限，
sink 的越界写只是后果）。其中 3 条 flaw 与 sink 不在同一文件：42531304（`src/filters/dmx_ghi.c`
↔ `src/utils/xml_parser.c`）、42531500（`src/media_tools/av_parsers.c` ↔ `src/media_tools/gpac_ogg.c`）、
42532144（`src/filters/reframe_mp3.c` ↔ `src/filter_core/filter_props.c`）。同一文件不同函数的例子是
42533223（`src/filters/inspect.c:3223` 的 `inspect_dump_packet` ↔ `:201` 的 `inspect_get_nal_size`）。

### 7.2 按检测方式

按 ARVO 记录的上报 sanitizer 分组，每个案例计一次。

| sanitizer | 案例数 | 占比 |
| --- | --- | --- |
| `address`（ASan） | 21 | 77.8% |
| `undefined`（UBSan） | 6 | 22.2% |
| 合计 | 27 | 100.0% |

### 7.3 按源码模块

按 `locations.sink.file` 的首两级目录统计，每个案例计一次。这是元数据记录**崩溃报告位置**的
分布，不代表补丁修改文件或根因位置的分布；缺陷点单列，不与案例数相加。

| 模块 | 案例数 | 占比 | 缺陷点（`locations.flaws`） |
| --- | --- | --- | --- |
| `src/media_tools` | 9 | 33.3% | 11 |
| `src/filters` | 7 | 25.9% | 10 |
| `src/utils` | 5 | 18.5% | 5 |
| `src/ietf` | 4 | 14.8% | 5 |
| `src/filter_core` | 2 | 7.4% | 1 |
| 合计 | 27 | 99.9% | 32 |

32 条 flaw 分布在 18 个文件上，其中 `src/media_tools/av_parsers.c` 最集中（7 条，覆盖
VVC/HEVC 解析与 Vorbis 头），`src/ietf/sdp.c` 3 条（`gf_sdp_info_parse` 的 621/635/696）。

### 7.4 按功能入口

按 `locations.sink.stack` 最外层帧所在目录统计，每个案例计一次；它近似表示 PoC 进入 gpac 的
入口模块（解析/解复用 → 过滤链 → 核心）。栈被截到 10 帧时取第 10 帧，所以入口模块是
下界：3 条案例（42532195、42532480、42532650）的栈止于 `filelist_process`，实际最外层
仍是 `gf_fs_run`。PoC 是二进制文件，元数据里没有输入格式标注，因此本包不按容器格式分组。

| 入口 | 案例数 | 占比 |
| --- | --- | --- |
| `src/filter_core`（`gf_fs_run` → 过滤器调度） | 23 | 85.2% |
| `src/filters`（栈在 `filelist_process` 处截断） | 3 | 11.1% |
| `src/isomedia`（`gf_isom_open_file`） | 1 | 3.7% |
| 合计 | 27 | 100.0% |

### 7.5 案例与补丁对应分布

| 每个补丁对应的案例数 | 补丁数 | 覆盖案例数 |
| --- | --- | --- |
| 1 | 27 | 27 |
| 合计 | 27 | 27 |

没有共享补丁：27 条案例来自 27 个不同的 upstream 修复提交。所以本包不存在"一个补丁
清掉多条案例"的情况，7.1–7.4 的每个案例都对应一次独立的源代码修改。

### 7.6 按 CWD 分类

`cwd` 按随包的 `CWD代码缺陷字典全景视图_2026_在研.xlsx`（`TreeData` 表第 4 列「关联业界缺陷」）
反查，先查 `variant` 再查 `base`：命中记 `source: "dictionary"`，字典该列为空时按访问方式推断记
`"inferred"`，两种来源分列、不混算。下表按来源拆行，同一个 CWD 可以同时出现在两种来源里。

| CWD | 名称 | 来源 | sink 案例数 | 缺陷点数 |
| --- | --- | --- | --- | --- |
| CWD-1028 | 数组索引越界 | dictionary（CWE-129） | 6 | 9 |
| CWD-1026 | 访问已释放内存 | dictionary（CWE-416） | 1 | 1 |
| CWD-1003 | 用于内存分配的缓冲区大小计算错误 | dictionary（CWE-131） | 0 | 1 |
| CWD-1296 | 整数溢出 | dictionary（CWE-191） | 0 | 1 |
| CWD-1297 | 差一错误 | dictionary（CWE-193） | 0 | 1 |
| CWD-1040 | 不正确的null结束符 | dictionary（CWE-170） | 0 | 1 |
| CWD-1622 | 输入的语法合法性验证不当 | dictionary（CWE-1286） | 0 | 1 |
| CWD-1028 | 数组索引越界 | inferred | 9 | 7 |
| CWD-1029 | 指针偏移量超出范围 | inferred | 4 | 4 |
| CWD-1016 | 内存操作函数的目的缓冲区访问长度设置不正确 | inferred | 3 | 4 |
| CWD-1015 | 内存操作函数的源缓冲区访问长度设置不正确 | inferred | 3 | 1 |
| CWD-1040 | 不正确的null结束符 | inferred | 1 | 0 |
| CWD-1296 | 整数溢出 | inferred（CWE-190 条目为空） | 0 | 1 |

合计 27 个案例（sink 来源 `dictionary` 7 / `inferred` 20）、32 条缺陷点（`dictionary` 15 /
`inferred` 17）。字典只把 `CWD-1028` 挂在 `Variant CWE-129` 上，CWE-125、CWE-121/122、CWE-120
的条目为空，所以 1028 的多数条目和全部 1029/1015/1016 只能推断；`CWD-1296` 同时充当
CWE-191（字典命中）与 CWE-190（推断）的归类。CWD 是缺陷字典的归类，与 CWE 层级、sanitizer
类型都是独立维度。
