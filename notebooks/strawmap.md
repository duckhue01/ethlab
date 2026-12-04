# Ethereum L1 Strawmap — Simple Guide

> **Source:** [strawmap.org](https://strawmap.org) (snapshot updated **Nov 27, 2026**)  
> **Maintained by:** EF Protocol / EF Architecture (Justin, Thomas, Toni, Vitalik)  
> **Canvas draft:** [diagram.excalidraw](./diagram.excalidraw)

---

## 1. What is the Strawmap?

**Strawmap** = **Strawman** + **Roadmap**.

It is a draft visual map of where Ethereum's Layer 1 (L1) protocol could go over the next several years (through **2029–2030+**). Unlike short-term trackers that only look 1–2 upgrades ahead, the Strawmap puts the long-term vision on one page so researchers and developers can see how upgrades connect.

> **Important:** It is a **conversation starter**, not a guaranteed schedule or official mandate.

---

## 2. The 5 Big Goals ("North Stars")

Everything on the map flows toward **5 final goals** (with **PQAI L1** now pulled forward directly into **`I*` / mid 2028**, and the other four on the right):

| North Star | Layer | What it means in plain English |
|---|---|---|
| **Fast L1** | Consensus (CL) | Transactions get included and finalized in **seconds** (instead of ~13 minutes). |
| **Teragas L2** | Data (DL) | **1 Gbyte/sec** of data capacity (~10M TPS for Layer 2 rollups). |
| **PQAI L1** | Cross-Layer (`I*`, mid 2028) | **Post-Quantum & Post-AI** security — upgrade signatures, proofs, and data sampling to **hash-based crypto** so quantum computers and AI cryptanalysis cannot break Ethereum. |
| **Gigagas L1** | Execution (EL) | **1 Ggas/sec** (~10K TPS directly on L1) powered by zkEVMs and real-time proving. |
| **Private L1** | Execution (EL) | Built-in **shielded transfers** so privacy works natively on Ethereum L1. |

---

## 3. How to Read the Map

### Time Moves Left → Right (Hard Forks)
Upgrades are grouped into roughly **6-month network upgrades (forks)** with explicit **PQAI** readiness phases at the top:

- **Glamsterdam (`G*`, `early 2027` · `no PQAI`)** → **Hegotá (`H*`, `late 2027` · `some PQAI`)** → **`I*` (`mid 2028` · `full PQAI`)** → **`J*` (`early 2029`)** → **`K*` (`late 2029`)** → **`L*` (`mid 2030`)** → **Longer term** → **North Stars**
- Named forks (`Glamsterdam`, `Hegotá`) are near-term and concrete; star names (`I*`, `J*`, `K*`, `L*`) are placeholders for future forks.

### Three Horizontal Layers (Top → Bottom)
1. **Consensus Layer (CL — Orange):** How validators agree on blocks and finalize the chain (slots, finality, validator roles, specs, proofs, PQAI).
2. **Data Layer (DL — Green):** How blob data for rollups is stored, sampled, and scaled.
3. **Execution Layer (EL — Blue):** How transactions, gas, EVM state, privacy, and zkEVM proving work.
4. **Cross-Layer (Purple seam):** Shared hash-based proving (`leanVM proofs` in `Hegotá`) converging on the **`PQAI L1`** North Star in **`I*`**.

### Colors, Badges & Symbols

| Visual | Meaning |
|---|---|
| **Dark solid box** | **Headliner** — the main flagship upgrade of that fork (usually 1 CL + 1 EL per fork). |
| **Medium colored box** | **Onchain upgrade** — changes Ethereum's protocol rules directly. |
| **Grey box** | **Offchain upgrade** — client, networking, or spec improvements that don't need a hard fork rule change. |
| **Black box with ★** | **North Star** — one of the 5 long-term destination goals. |
| **`SFI` / `CFI` / `EIP`** | **Status badge:** *Scheduled For Inclusion* (`SFI`), *Considered For Inclusion* (`CFI`), or linked `EIP` proposal. |
| **`#`** | **PQAI** — Post-Quantum & Post-AI hash-based upgrade (replaces the older `⚛` icon). |
| **🤔** | **Uncertain** — might change or never ship. |
| **Arrows (→)** | **Throughlines** — natural progressions (not strict hard dependencies). |

---

## 4. What Happens in Each Layer? (Simple Walkthrough)

### Consensus Layer (Orange) — *"Make L1 fast, simple, and PQAI-safe"*
- **Near term (`Glamsterdam` & `Hegotá`):**
  - **ePBS** (`SFI`, `EIP-7732`): Separates block proposers from block builders inside the protocol.
  - **FOCIL** (`SFI`, `EIP-7805`): Improves censorship resistance by letting committees enforce transaction inclusion.
  - **Fast confirmation** (offchain) & **`leanXMSS registrations`** (`#`, `EIP`): Faster UX confirmations and early validator registration for quantum-safe XMSS keys.
- **Medium term (`I*` – `J*`):**
  - **Decoupled consensus** (`I*` CL headliner) & **`leanXMSS attestations`** (`I*`, `#`): Decouples block production from finality and switches attestations to hash-based PQ signatures, completing CL `full PQAI`.
  - **Quick slots** (`J*` CL headliner, `EIP-8198`) & **tapered issuance burn** (`J*`, `EIP-8363`, `🤔`): Faster slot times and proposed staking issuance curve.
- **Longer term (`K*` – `L*`+):**
  - **`leanCL STF in Lean 4`** (`K*`, offchain) + **slot duration decreases** (`K*`+) + **1-round finality** (`L*` CL headliner) → **Fast L1 (finality in seconds)**.
  - **`attester-proposer separation`** (`L*`, `🤔`), **`tech debt reset`** (`L*`), and **real-time `cl-asm` proofs** (`L*`) enable **return to 1M attesters** (`🤔`), **distributed block building**, **51% attack auto-recovery**, **secret proposers**, and a **CL-enshrined shielded pool**.

### Data Layer (Green) — *"Scale rollup data to 1 GB/sec"*
- **Near term (`Glamsterdam`):** **Sparse blobpool** (`SFI`, `EIP-8070`) and **cell-level deltas** (`SFI`, `EIP-8136`) make propagating blob data much lighter.
- **Medium term (`I*` – `J*`):** **`leanDA sampling`** (accelerated to `I*`, `#`, `EIP` for `full PQAI`), followed by **distributed blob reconstruction** (`J*`, `EIP-8371`) and continuous **data availability increases** (`J*`+).
- **Longer term (`K*`+):** **Remove blob transactions** (`K*`), **blob streaming**, **proofs of custody** (`🤔`), and **short-dated blob futures** (`🤔`) → **Teragas L2 (1 Gbyte/sec)**.

### Execution Layer (Blue) — *"Scale L1 to 10K TPS with zkEVMs, PQAI & native privacy"*
- **Near term (`Glamsterdam` & `Hegotá`):**
  - **Glamsterdam:** **BALs** (*Block-Level Access Lists*, `SFI`, `EIP-7928`), **`evm-asm guest`** (offchain), and **Glamsterdam repricing** (`SFI`, `EIP-8007`).
  - **Hegotá (`some PQAI`):** **Frame transactions** (EL headliner, `SFI`, `EIP-8141`), **`leanSPHINCS frame`** (`#`, offchain PQ transactions), **fast payload broadcast** (`CFI`, `EIP-8411`), **keyed nonces & recent roots** (`CFI`, `EIP-8250`/`EIP-8272`), **optional proofs** (`EIP-8025`), **data repricing** (`CFI`), and ongoing **gas limit increases**.
- **Medium term (`I*` – `J*`):**
  - **`I*` (`full PQAI`):** **`leanSPHINCS aggregation`** (EL headliner, `#`, `EIP-8288`) — recursively aggregates PQ signatures/proofs to complete EL `full PQAI`.
  - **`J*`:** **Partitioned binary tree** (EL headliner, `EIP-8297`), **payload sampling** (`EIP-8142`), **`leanPCS frame`** (`EIP`), **pureth purges** (`EIP-7919`), **validity-only partial state** (offchain), and **multidimensional pricing** (`EIP-7999`).
- **Longer term (`K*` – `L*`+):**
  - **`K*` – `L*`:** **Mandatory 1-of-1 proofs** (`K*` headliner), **EVMify long-tail precompiles** (`EIP-8200`), **decentralized state**, **p2p unification**, and **native rollups** (`L*` headliner, `EIP-8079`) → **Gigagas L1 (1 Ggas/sec)**.
  - **Longer term:** **Sharded mempool**, **encrypted mempool** (`EIP-8184`, `🤔`), **wormholes** (`EIP-7503`), and **endgame state** (`🤔`) → **Private L1 (shielded transfers)**.

---

## 5. Summary in One Sentence

The Strawmap charts Ethereum's path over ~6 forks from **Glamsterdam (early 2027)** to **2030+** toward five concrete goals: **full PQAI (hash-based security) by `I*` (mid 2028)**, **finality in seconds**, **10K TPS on L1**, **10M TPS on L2**, and **native L1 privacy**.
