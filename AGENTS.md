# Open-YiXianCard 项目地图（给 Codex / 编码 Agent）

## 一句话定位

非官方《弈仙牌》全 Rust 模拟器：单场战斗引擎 + 八席整局环境 + 摆牌求解器。
约 13.2 万行 Rust（220 个 `.rs`），规则目标为原作 Steam build 27467814。
两个独立 crate，**没有 workspace 根 Cargo.toml**，命令都要带 `--manifest-path`。

## 目录地图

| 路径 | 职责 | 规模 |
|---|---|---|
| `engine-rust/` | 战斗引擎 crate（库名 `yixian_engine`）：单场战斗结算、卡牌/状态/伤害/治疗/资源、事件与追踪 | 约 8.9 万行，166 文件 |
| `env-rust/` | 整局环境 crate（库名 `yixian_env`，依赖 engine-rust）：八席对局、卡池、突破、布阵、结算、JSON 行协议服务 | 约 4.3 万行，54 文件 |
| `shared/data/` | 规则数据表 JSON（见下） | 9 个文件 |
| `public-export-manifest.json` | 公开导出清单（文件哈希），不要手改 | — |

### engine-rust/src/ 关键模块

- `lib.rs`（75 行）：库入口与公开类型，先看这里。
- `contracts.rs` / `model.rs`：引擎输入契约与核心数据模型。调用方负责准备符合契约的战斗初始状态。
- `data.rs`：从仓库根目录加载 `shared/data/` 数据表。
- `replay/`（约 60 个文件，引擎主体）：战斗流程与卡牌效果实现。按主题拆分，如 `combat_core*.rs`（战斗核心）、`flow_*.rs`（流程阶段）、`cards_*.rs`（各门派/系列卡牌效果）、`formations.rs`（阵法）、`swords.rs`、`mechanism_state.rs`、`cards_missing.rs`（未注册卡）。
- `solver/`（3487 行）：摆牌求解器。`exact_search.rs` 精确枚举、`stratified.rs` 分层采样、`candidate_decks.rs` 候选牌组、`advisor.rs` 剩余牌序建议、`counterfactual.rs` 反事实解释、`variant.rs` 变体。
- `oracle/`：对照/差分校验（`diff.rs`、`full_state.rs`、`events.rs`）。
- `bin/`：`replay_import.rs`（本地回放 `.bin`/JSON/JSONL 记录复演）、`solve_deck.rs` / `solve_deck_batch.rs`（求解器 CLI）、`replay_slice.rs`、`replay_diagnostic_prefix.rs`。

### env-rust/src/ 关键模块

- `lib.rs`（19 行）：库入口。
- `bin/global_env.rs`（1105 行）：JSON 行协议服务入口，命令分发在此。
- `global_env.rs` + `global_env/`：整局状态机。`protocol.rs` 协议、`setup/` 开局、`step.rs`/`phases.rs` 回合推进、`battle.rs`+`battle/` 战斗衔接、`deploy.rs` 布阵、`fork.rs` 工作区分叉、`batch.rs` 批量。
- `xian_mo/`：赛季机制（见「赛季」一节）。`picker.rs` 选择、`actions.rs` 生效、`trait_draws.rs` 抽取、`transforms.rs` 转化。
- 其余：`card_pool.rs` 卡池、`cards.rs`、`offers.rs` 商店刷新、`talents.rs` 天赋、`levels.rs` 等级、`matchmaking.rs` 配对、`policy.rs` 内置线性自博弈策略、`tables.rs` 表加载、`workers.rs` 并行。

### shared/data/ 数据表

`card-archive.json`（卡牌档案）、`original-card-configs.json`（原版卡配置）、
`base-card-traits.json`、`buff-ids.json`、`level-config.json`（等级生命表）、
`talent-archive.json`、`character-talent-audit.json`、`fate-strategy-cards.json`、
`original-build-profiles.json`。代码通过 `engine-rust/src/data.rs` 与 `env-rust/src/tables.rs` 加载；
**改数据表前先确认加载方字段定义，数据与代码必须同步改**。

## 关键入口速查

- 单场战斗：`engine-rust/src/lib.rs` → `contracts.rs` 看输入契约 → `replay/` 看结算流程。
- 整局对局：`env-rust/src/bin/global_env.rs`（协议）→ `global_env.rs` 的 `MatchConfig`（种子/赛季/八席角色副职/回合上限）。
- JSON 协议命令：`ping`（返回 `"pong":true` 与 capabilities）、`reset`（建对局，状态留在进程内）、`round`（推进回合）、`duel`（单场对决）、`beam`（布阵搜索）、`fork`（复制工作区）。每行一条 JSON。
- 求解器：`engine-rust/src/solver/mod.rs`；CLI 用 `solve_deck`。
- 回放校验：`replay_import`，逐轮对照 `expected`/`actual`，胜方+行动次数+生命差三项全同才 `exact:true`。

## 常用命令（仓库根目录执行）

```bash
# 协议服务冒烟测试
echo '{"cmd":"ping"}' | cargo run --locked --manifest-path env-rust/Cargo.toml --bin global_env -- serve .

# 检查 / 构建 / 测试（两个 crate 分开跑）
cargo check --manifest-path engine-rust/Cargo.toml --locked
cargo build --release --manifest-path engine-rust/Cargo.toml --locked
cargo test --manifest-path engine-rust/Cargo.toml --locked
cargo test --manifest-path env-rust/Cargo.toml --locked

# 回放复演（可加 --round N 只跑第 N 轮）
cargo run --release --manifest-path engine-rust/Cargo.toml --bin replay_import -- <record.bin|record.json|record.jsonl>
```

全仓约 1565 个 `#[test]`。改哪个 crate 就先跑哪个 crate 的测试。

## 赛季说明（易踩坑）

只支持**无赛季 + 百家之道**。代码里百家之道叫 `XianMo`（mechanism 10），
README 里写的「仙魔赛季」指的就是它，**不是仙魔赛季**，不要按仙魔理解或新增仙魔逻辑。
相关代码：`env-rust/src/xian_mo/`、`env-rust/src/global_env/xianmo_hooks.rs`、
测试 `env-rust/src/global_env/tests_xianmo.rs`。

## 改动守则

1. **改战斗规则**：先在 `engine-rust/src/replay/` 按主题定位文件（卡牌效果多在 `cards_*.rs`），
   再看 `shared/data/` 对应数据行；规则与数据表是两处，缺一处都会错位。
2. **未建模必须显式报错**：本项目约定未实现的效果返回错误，禁止静默吞掉、
   禁止用默认值假装算对。新增卡牌效果时保持这一约定。
3. **不要手改** `public-export-manifest.json`；不要往仓库里加对局语料/回放记录文件。
4. 改协议（`global_env` 命令/字段）要同步改 `protocol.rs` 与 `bin/global_env.rs` 分发，
   并保持每行一条 JSON、状态在进程内的模型不变。
5. 性能敏感路径在 solver 与战斗结算（release profile 开了 fat LTO）；
   改热路径后用 `solve_deck_batch` 或现有测试粗测吞吐，别只看功能对不对。

## 已知限制（不要当 bug 修，也不要假装不存在）

- 战斗卡 1008 张中 885 张可执行，**123 张未注册**（见 `replay/cards_missing.rs`），遇到会显式报错。
- 整局环境的**抽牌/刷新概率是模拟近似**，不是原作精确概率。
- 求解器**没有对手预判/信念建模**：枚举假设对手牌序已知，评分以生命差（HpDelta）为主；
  精确枚举默认约 20 万候选取 top20，分层采样上限约 100 万。
- 仓库**不含对局语料**，回放 `exact` 通过率无法用公开仓库复核；
  不要引用或编造通过率数字。

## 给 Codex 的工作方式

1. 动手前先用几句话复述你对相关模块结构的理解（入口、调用链、数据来源），确认无误再改。
2. 一次只动一个模块/crate；跨 crate 改动先说明接口变化。
3. 改完跑对应 crate 的 `cargo test --locked`，把结果贴出来；测试不过不要声称完成。
4. 拿不准规则时查数据表与现有测试用例，不要凭游戏印象猜数值。
5. 任务大时先给计划和涉及文件清单，再逐个执行，不要一次读全仓。
