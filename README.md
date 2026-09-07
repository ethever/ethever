<p align="right"><b>English</b> · <a href="README.zh-CN.md">简体中文</a></p>
<!-- All visual assets are stored in this repository. No third-party rendering endpoint. -->
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/header-dark-mobile.svg">
  <source media="(max-width: 600px) and (prefers-color-scheme: light)" srcset="assets/header-light-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
  <img alt="ethever — Turning bytecode into behavior. Reverse engineering, EVM security, and program analysis." src="assets/header-light.svg" width="100%">
</picture>
<h1 align="center">ethever</h1>
<p align="center"><b>Reverse Engineer · EVM Security · Program Analysis</b></p>
<p align="center"><code>Rust</code> &nbsp; <code>EVM</code> &nbsp; <code>Symbolic Execution</code> &nbsp; <code>Reproducible Analysis</code></p>
<h2>About</h2>
<p>I'm <strong>ethever</strong>, a reverse engineer focused on <strong>Ethereum Virtual Machine (EVM) security and program analysis</strong>. I build Rust tooling to understand what smart contracts actually do — from bytecode and execution traces to state-dependent behavior, especially when source code or reliable contract metadata is unavailable.</p>
<p>My work brings together bytecode analysis, symbolic execution, and on-chain state. I care about both the reasoning behind a finding and the execution context needed to reproduce it.</p>
<blockquote>
<p>Understand the behavior. Make the assumptions explicit. Reproduce the result.</p>
</blockquote>
<h2>What I work on</h2>
<table>
<thead>
<tr>
<th>Area</th>
<th>Questions I work on</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Bytecode → semantics</strong></td>
<td>Recovering control flow, intermediate representations (IR), and contract behavior without source code.</td>
</tr>
<tr>
<td><strong>Paths → constraints</strong></td>
<td>Combining symbolic and concrete execution, satisfiability modulo theories (SMT) solving, and concrete replay.</td>
</tr>
<tr>
<td><strong>Tokens → state changes</strong></td>
<td>Understanding ERC-20 transfer fees, mint/burn behavior, permissions, and state-dependent rules.</td>
</tr>
<tr>
<td><strong>State → security</strong></td>
<td>Analyzing DeFi interactions, cross-contract execution, and behavior against a specified chain state.</td>
</tr>
</tbody>
</table>
<h2>Current direction</h2>
<p>I am working toward practical bytecode-level security analysis: preserving execution context, checking findings with concrete replay, and balancing exploration coverage with computational cost.</p>
<pre><code>bytecode + chain state
          ↓
    execution &amp; analysis
          ↓
inspectable behavior + reproducible traces
</code></pre>
<h2>Tools I use</h2>
<table>
<thead>
<tr>
<th>Layer</th>
<th>Tools</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Implementation</strong></td>
<td>Rust · Solidity · Linux</td>
</tr>
<tr>
<td><strong>Execution &amp; analysis</strong></td>
<td>Z3 · Foundry · Reth</td>
</tr>
<tr>
<td><strong>Rules &amp; data</strong></td>
<td>Datalog / Soufflé · DuckDB · Parquet</td>
</tr>
<tr>
<td><strong>Reproducibility</strong></td>
<td>Nix · Git</td>
</tr>
</tbody>
</table>
<h2>How I approach analysis</h2>
<ul>
<li><strong>Explicit assumptions.</strong> State what the analysis models and what it leaves out.</li>
<li><strong>Evidence before claims.</strong> Separate observed behavior, modeled behavior, and hypotheses.</li>
<li><strong>Reproducible results.</strong> Keep execution context and evaluate both coverage and computational cost.</li>
</ul>
<hr />
<p align="center"><sub>Bytecode first. Behavior matters. Evidence over assumptions.</sub></p>
<!--
Add selected projects only after their public URLs, your role, and results are confirmed.
Do not add private repository names, internal implementation details, guessed contact
information, unsupported audit claims, or unverified performance numbers.
-->
