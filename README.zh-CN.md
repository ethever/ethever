<p align="right">🌐 <a href="README.md"><code>EN</code></a> · <code><b>简体中文</b></code></p>

<!-- 所有视觉素材均托管于本仓库内，不依赖任何第三方渲染服务。 -->
<p align="center">
  <img src="assets/hero-zh.png" alt="ethever.eth — 从字节码还原真实行为。逆向工程 · EVM 安全 · 程序分析" width="100%" />
</p>

<p align="center">
  🦀 <code>RUST</code> &nbsp;·&nbsp;
  🧬 <code>EVM 字节码</code> &nbsp;·&nbsp;
  ⚡ <code>符号执行</code> &nbsp;·&nbsp;
  🧠 <code>SMT / Z3</code> &nbsp;·&nbsp;
  🔁 <code>可复现分析</code>
</p>

<br />

### ⚡ `// 00 · 关于我`

🔬 我是 **ethever**，一名聚焦 **以太坊虚拟机（EVM）安全与程序分析** 的逆向工程师。我主要使用 🦀 **Rust** 构建智能合约分析工具，从原始字节码、执行轨迹与链上状态出发，还原合约真实执行的行为——尤其关注缺少源码或可靠元数据的场景。

> 🎯 **理解行为，明确假设，复现结果。**

<br />

### 🔌 `// 01 · 分析流水线`

⚙️ 持续探索更实用的字节码级安全分析：完整保留执行上下文，通过具体分叉重放检验每一条发现，并在路径覆盖率与计算成本之间做出清晰可控的权衡。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/pipeline-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/pipeline-light.svg" />
  <img src="assets/pipeline-dark.svg" alt="从字节码与链上状态到 IR/CFG、符号执行与 SMT 求解、具体重放及可复现轨迹的分析流水线" width="100%" />
</picture>

<br />

### 🛰️ `// 02 · 研究方向`

<table>
  <tr>
    <td width="50%" valign="top">
      <p>🧬 <code>01 // 字节码 ──▶ 语义还原</code></p>
      <p>在无源码条件下，从原始 EVM 字节码恢复控制流图（CFG）、中间表示（IR）与真实合约语义。</p>
    </td>
    <td width="50%" valign="top">
      <p>🧠 <code>02 // 路径 ──▶ 约束求解</code></p>
      <p>结合符号执行与具体执行、SMT 求解器（Z3）及确定性分叉重放，验证可达路径与触发条件。</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <p>🪙 <code>03 // 代币 ──▶ 状态变化</code></p>
      <p>剖析 ERC-20 转账税费、铸造/销毁逻辑、特权钩子以及依赖链上状态的特殊规则。</p>
    </td>
    <td width="50%" valign="top">
      <p>🛡️ <code>04 // 状态 ──▶ 安全分析</code></p>
      <p>在指定区块状态下分析 DeFi 协议组合、跨合约调用链路与真实安全边界。</p>
    </td>
  </tr>
</table>

<br />

### 🛠️ `// 03 · 工具链`

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stack-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/stack-light.svg" />
  <img src="assets/stack-dark.svg" alt="工具链：Rust、Solidity、Linux；Z3、Foundry、Reth；Datalog/Souffle、DuckDB、Parquet；Nix、Git" width="100%" />
</picture>

<br />

### 🔐 `// 04 · 分析原则`

<table>
  <tr>
    <td width="33%" valign="top">
      <p>📐 <code>01 · 假设明确</code></p>
      <p>清晰界定分析模型覆盖了什么、刻意排除了什么边界条件。</p>
    </td>
    <td width="33%" valign="top">
      <p>🔍 <code>02 · 证据优先</code></p>
      <p>严格区分实际观测到的执行、模型推导的行为与待验证推论。</p>
    </td>
    <td width="34%" valign="top">
      <p>🧪 <code>03 · 上下文可复现</code></p>
      <p>锁定区块与执行上下文，同时量化路径覆盖率与计算开销。</p>
    </td>
  </tr>
</table>

<br />

---

<p align="center">
  <sub>💎 <code>0x6080604052</code> &nbsp;·&nbsp; ⚡ 从字节码出发，用行为和证据说话。</sub>
</p>

<!-- 公开项目、联系方式和量化成果在确认后再添加；不公开私有仓库信息。 -->
