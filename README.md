<p align="right">🌐 <code><b>EN</b></code> · <a href="README.zh-CN.md"><code>简体中文</code></a></p>

<!-- All visual assets are self-hosted in this repository. Zero third-party rendering endpoints. -->
<p align="center">
  <img src="assets/hero-en.png" alt="ethever.eth — Turning bytecode into behavior. Reverse Engineer · EVM Security · Program Analysis" width="100%" />
</p>

<p align="center">
  🦀 <code>RUST</code> &nbsp;·&nbsp;
  🧬 <code>EVM BYTECODE</code> &nbsp;·&nbsp;
  ⚡ <code>SYMBOLIC EXECUTION</code> &nbsp;·&nbsp;
  🧠 <code>SMT / Z3</code> &nbsp;·&nbsp;
  🔁 <code>REPRODUCIBLE ANALYSIS</code>
</p>

<br />

### ⚡ `// 00 · IDENTITY`

🔬 I'm **ethever**, a reverse engineer focused on **Ethereum Virtual Machine (EVM) security and program analysis**. I build 🦀 **Rust** tooling to dissect what smart contracts actually execute — from raw bytecode and execution traces to state-dependent behavior, especially when source code or trustworthy metadata does not exist.

> 🎯 **Understand the behavior. Make the assumptions explicit. Reproduce the result.**

<br />

### 🔌 `// 01 · EXECUTION & ANALYSIS PIPELINE`

⚙️ Working toward practical bytecode-level security analysis: preserving execution context, verifying findings via concrete fork replay, and making explicit trade-offs between exploration coverage and computational cost.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/pipeline-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/pipeline-light.svg" />
  <img src="assets/pipeline-dark.svg" alt="EVM bytecode and chain state to IR/CFG, symbolic SMT solving, concrete replay, and reproducible traces" width="100%" />
</picture>

<br />

### 🛰️ `// 02 · RESEARCH FOCUS`

<table>
  <tr>
    <td width="50%" valign="top">
      <p>🧬 <code>01 // BYTECODE ──▶ SEMANTICS</code></p>
      <p>Recovering control-flow graphs (CFG), intermediate representations (IR), and real contract semantics directly from raw bytecode without source code.</p>
    </td>
    <td width="50%" valign="top">
      <p>🧠 <code>02 // PATHS ──▶ CONSTRAINTS</code></p>
      <p>Combining symbolic and concrete execution, SMT solving (Z3), and deterministic fork replay to prove reachable execution paths.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <p>🪙 <code>03 // TOKENS ──▶ STATE DELTAS</code></p>
      <p>Dissecting ERC-20 transfer taxes, mint/burn mechanics, privileged hooks, and subtle state-dependent execution rules.</p>
    </td>
    <td width="50%" valign="top">
      <p>🛡️ <code>04 // STATE ──▶ SECURITY</code></p>
      <p>Analyzing DeFi protocol interactions, cross-contract call graphs, and exploitability pinned to exact on-chain state.</p>
    </td>
  </tr>
</table>

<br />

### 🛠️ `// 03 · TOOLCHAIN`

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stack-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/stack-light.svg" />
  <img src="assets/stack-dark.svg" alt="Toolchain: Rust, Solidity, Linux; Z3, Foundry, Reth; Datalog/Souffle, DuckDB, Parquet; Nix, Git" width="100%" />
</picture>

<br />

### 🔐 `// 04 · OPERATING INVARIANTS`

<table>
  <tr>
    <td width="33%" valign="top">
      <p>📐 <code>01 · EXPLICIT ASSUMPTIONS</code></p>
      <p>State clearly what the analysis models and what it deliberately leaves out.</p>
    </td>
    <td width="33%" valign="top">
      <p>🔍 <code>02 · EVIDENCE BEFORE CLAIMS</code></p>
      <p>Strictly separate observed execution, modeled behavior, and unverified hypotheses.</p>
    </td>
    <td width="34%" valign="top">
      <p>🧪 <code>03 · REPRODUCIBLE CONTEXT</code></p>
      <p>Pin execution state and measure both path coverage and computational cost.</p>
    </td>
  </tr>
</table>

<br />

---

<p align="center">
  <sub>💎 <code>0x6080604052</code> &nbsp;·&nbsp; ⚡ Bytecode first. Behavior matters. Evidence over assumptions.</sub>
</p>

<!--
Add selected projects only after their public URLs, your role, and results are confirmed.
Do not add private repository names, internal implementation details, guessed contact
information, unsupported audit claims, or unverified performance numbers.
-->
