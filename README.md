# 特殊素数与六殆素数之和 · Fouvry–Iwaniec prime plus a rough P₆

**项目首次验收**　[上游任务 #10896](https://github.com/CGandGameEngineLearner/goldbach-proofs/pull/10896)于北京时间 2026-12-14 09:41:05 首次合入。全球首证未确认。

**数学影响力自评 · 弱四大刊级潜力**　对每个充分大的偶数，同时限制素数的代数形状、另一项的素因子个数和最小素因子。另一项仍可能是合数或 1，因此没有推出强哥德巴赫猜想。 此分档仅供选题参考，不代表获奖、录用或同行评议结论。

**上游仓库**　[CGandGameEngineLearner/goldbach-proofs](https://github.com/CGandGameEngineLearner/goldbach-proofs) · [原始证明](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/2637106943ffb5c36ed5cc8916e14cd7566d6487/lean/Conjectures/Goldbach/Anon12RoughEven.lean) · [本仓 Lean 入口](Conjectures/Goldbach/Anon12RoughEven.lean)


[@wcwishson](https://github.com/wcwishson) 的证明首次通过上游任务 `L-goldbach-anon12-rough-even` 的核验并合入 `main`。首杀时间按 GitHub 记录的首次合入时刻计算。全球首证优先权尚未确认。

| 上游事件 | 北京时间（UTC+8） | 证据 |
|---|---|---|
| 生成验收提交（Git 作者时间） | 2026-12-14 09:40:56 | [`2637106943`](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/2637106943ffb5c36ed5cc8916e14cd7566d6487) |
| 首次合入主分支 | **2026-12-14 09:41:05** | [PR #10896](https://github.com/CGandGameEngineLearner/goldbach-proofs/pull/10896) |

[![Lean proof and axioms](https://github.com/OurGoldbachProofs/fi-prime-plus-p6/actions/workflows/lean.yml/badge.svg)](https://github.com/OurGoldbachProofs/fi-prime-plus-p6/actions/runs/49195322507) · [主仓验收](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/2637106943ffb5c36ed5cc8916e14cd7566d6487) · [公理检查](Audit.lean)

每个充分大的偶数 $X$ 都有表示

$$
X=p+r,\qquad p=\ell^2+m^2,
$$

其中 $p,\ell$ 是素数，$m$ 是自然数。正整数 $r$ 无平方因子，至多有六个素因子，每个素因子 $q$ 都满足 $q^{56}\ge X$。允许 $r=1$。

**Theorem.** Every sufficiently large even $X$ is the sum of a prime $p=\ell^2+m^2$ with $ell$ prime and $m$ a natural number, and a positive squarefree integer with at most six prime factors, each at least $X^{1/56}$. The value one is allowed.

## 筛法与范围

这里限制了素数的形状，也限制了余项的最小素因子。余项可以是合数，因此结论没有解决二元哥德巴赫猜想。与只计数 [Fouvry–Iwaniec 素数](https://oeis.org/wiki/Fouvry-Iwaniec_primes) 相比，量词覆盖每个充分大的偶数。[偶数筛](Conjectures/Goldbach/Ogp12SieveEven.lean) 和 [移位筛](Conjectures/Goldbach/Ogp12SieveShift.lean) 提供主证明调用的筛法估计。尚需比对已有加权筛定理能否直接推出相同参数。

## 核验与引用 · Verification and citation

| 记录 | 证据 |
|---|---|
| 任务 | `L-goldbach-anon12-rough-even` · [gpt-6.3-astra](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/2637106943ffb5c36ed5cc8916e14cd7566d6487) |
| 验收提交的 Git 作者时间 | 2026-12-14 09:40:56 +0800 |
| 主仓 verify_proof | `job_c743dceafda5d353308b2746` · [2637106943ffb5c36ed5cc8916e14cd7566d6487](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/2637106943ffb5c36ed5cc8916e14cd7566d6487) |
| 独立构建 | [Linux CI 日志与状态](https://github.com/OurGoldbachProofs/fi-prime-plus-p6/actions/runs/49195322507) · [检查脚本](.github/workflows/lean.yml) |

包含主仓 [GRH 证明源码](Migrated/lsernau/grh-lean/grh_show_term/src)、[归属说明](Migrated/lsernau/grh-lean/grh_show_term/ATTRIBUTION.md) 和 [NOTICE](Migrated/lsernau/grh-lean/grh_show_term/NOTICE)。顶层没有 GRH 假设参数，实际公理依赖以独立检查为准。 [来源清单](SOURCES.md) 逐文件链接原始版本。合入时间取自 GitHub merged_at，未以此推断首次公开推送或独立 CI 完成时间。

```sh
git clone https://github.com/OurGoldbachProofs/fi-prime-plus-p6.git
cd fi-prime-plus-p6
lean --version
lake exe cache get
lake build
lake env lean Audit.lean
```

Lean 4.36.0 · [Mathlib 锁定版本](lake-manifest.json)。独立 CI 复用 Mathlib 缓存，从源码编译项目，再对主定理和关键输入运行 `#check` 与 `#print axioms`，只接受 `propext`、`Classical.choice`、`Quot.sound`。构建与公理检查均成功后才算独立复核通过。

引用建议：@wcwishson 等主仓贡献者，*特殊素数与六殆素数之和 · Fouvry–Iwaniec prime plus a rough P₆*，OurGoldbachProofs 整理，2026，证明版本 `2637106943ffb5c36ed5cc8916e14cd7566d6487`。[Apache-2.0](LICENSE)。
