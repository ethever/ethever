<p align="right"><a href="README.md">English</a> · <b>简体中文</b></p>
<!-- All visual assets are stored in this repository. No third-party rendering endpoint. -->
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/header-dark-mobile.svg">
  <source media="(max-width: 600px) and (prefers-color-scheme: light)" srcset="assets/header-light-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
  <img alt="ethever — Turning bytecode into behavior. Reverse engineering, EVM security, and program analysis." src="assets/header-light.svg" width="100%">
</picture>
<h1 align="center">ethever</h1>
<p align="center"><b>逆向工程 · EVM 安全 · 程序分析</b></p>
<p align="center"><code>Rust</code> &nbsp; <code>EVM</code> &nbsp; <code>符号执行</code> &nbsp; <code>可复现分析</code></p>
<h2>关于我</h2>
<p>我是 <strong>ethever</strong>，一名聚焦<strong>以太坊虚拟机（Ethereum Virtual Machine，EVM）安全与程序分析（Program Analysis）的逆向工程师（Reverse Engineer）</strong>。</p>
<p>我主要使用 Rust 构建智能合约分析工具，从字节码（Bytecode）、执行轨迹（Execution Trace）和链上状态出发，理解合约实际执行的行为，尤其关注缺少源码或可靠元数据的场景。</p>
<p>我的工作围绕字节码分析、符号执行（Symbolic Execution）和链上状态建模展开。我既关心一个安全结论是如何得出的，也关心它能否在明确的执行上下文中复现。</p>
<blockquote>
<p>理解行为，明确假设，复现结果。</p>
</blockquote>
<h2>我在做什么</h2>
<table>
<thead>
<tr>
<th>方向</th>
<th>关注的问题</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>字节码 → 语义</strong></td>
<td>从无源码合约中恢复控制流（Control Flow）、中间表示（Intermediate Representation，IR）与实际行为。</td>
</tr>
<tr>
<td><strong>路径 → 约束</strong></td>
<td>结合符号执行与具体执行（Concrete Execution）、可满足性模理论（Satisfiability Modulo Theories，SMT）求解和具体重放（Concrete Replay）。</td>
</tr>
<tr>
<td><strong>代币 → 状态变化</strong></td>
<td>分析 ERC-20 转账税费、铸造与销毁、权限检查，以及依赖状态的特殊规则。</td>
</tr>
<tr>
<td><strong>状态 → 安全问题</strong></td>
<td>分析去中心化金融（Decentralized Finance，DeFi）交互、跨合约执行，以及指定链上状态下的合约行为。</td>
</tr>
</tbody>
</table>
<h2>当前方向</h2>
<p>我正在探索更实用的字节码级安全分析：保留执行上下文，通过具体重放检查发现，并在探索覆盖率与计算成本之间做出明确取舍。</p>
<pre><code>字节码 + 链上状态
        ↓
    执行与分析
        ↓
可检查的行为 + 可复现的执行轨迹
</code></pre>
<h2>使用的工具</h2>
<table>
<thead>
<tr>
<th>层次</th>
<th>工具</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>实现</strong></td>
<td>Rust · Solidity · Linux</td>
</tr>
<tr>
<td><strong>执行与分析</strong></td>
<td>Z3 · Foundry · Reth</td>
</tr>
<tr>
<td><strong>规则与数据</strong></td>
<td>Datalog / Soufflé · DuckDB · Parquet</td>
</tr>
<tr>
<td><strong>可复现环境</strong></td>
<td>Nix · Git</td>
</tr>
</tbody>
</table>
<h2>分析原则</h2>
<ul>
<li><strong>假设明确。</strong> 说明模型覆盖了什么、没有覆盖什么。</li>
<li><strong>证据优先。</strong> 区分观察到的行为、模型描述的行为和待验证的推论。</li>
<li><strong>结果可复现。</strong> 保留执行上下文，同时衡量覆盖率与计算成本。</li>
</ul>
<hr />
<p align="center"><sub>从字节码出发，用行为和证据说话。</sub></p>
<!-- 公开项目、联系方式和量化成果在确认后再添加；不公开私有仓库信息。 -->
