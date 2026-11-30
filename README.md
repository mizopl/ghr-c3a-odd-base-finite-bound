# Explicit Finite-Depth ($N = 10^{13}$) Odd-Base Lower Bound $C_{3a}(V) > 1.19230254$ for the Gyarmati-Hennecart-Ruzsa Constant

## Result & Scope

This repository provides an explicit finite-depth ($N = 10^{13}$) constructive lower bound on the Gyarmati-Hennecart-Ruzsa sum-difference constant $C_{3a}$ ([`teorth/optimizationproblems/constants/3a.md`](https://github.com/teorth/optimizationproblems/blob/main/constants/3a.md)):

$$C_{3a}(V) \ge 1 + \frac{\log(|V - V| / |V + V|)}{\log(2\max V + 1)} > \mathbf{1.19230254070568368329} > \mathbf{1.19230254}.$$

- **Upstream acceptance:** Merged as **`[M2026]`** in [`teorth/optimizationproblems#236`](https://github.com/teorth/optimizationproblems/pull/236) and [`#340`](https://github.com/teorth/optimizationproblems/pull/340), improving the prior published finite-certified bound `1.19102809` (`[K2026b]`, base $Q = 2B + 1 = 34,065$) by **`+0.00127445`**.
- **Sister constant $C_{3e}$:** [`c3e_finite_certificate/`](./c3e_finite_certificate/README.md) certifies an explicit finite-depth carry-free lower bound **$C_{3e} > 1.27255802$** on the unnormalized single-set sum-difference constant ([`constants/3e.md`](https://github.com/teorth/optimizationproblems/blob/main/constants/3e.md), merged in [`teorth/optimizationproblems#339`](https://github.com/teorth/optimizationproblems/pull/339) and [`#388`](https://github.com/teorth/optimizationproblems/pull/388)), improving the 1999 Hennecart-Robert-Yudin bound $\log(1 + \sqrt{2}) / \log 2 = 1.271553303\dots$ (`[HRY1999]`) by **`+0.00100472`**.
- **Scope & limitations first:** This certifies an explicit finite-depth ($N = 10^{13}$) lower bound (`1.19230254 > 1.19102809`). It does **not** exceed Kleinwaks's non-explicit $N \to \infty$ asymptotic limit bound `1.19519192*` (`[K2026b]`), and the exact value of $C_{3a}$ remains open.

---

## Quick Verification

Run the standalone checker on both `C_{3a}` and `C_{3e}` certificates (including a negative control that mutates one digit of `n_0` and confirms rejection):

```bash
bash verify-it-yourself/run_checks.sh
```

Direct Python checks (~1.5 s total, standard Python 3; optional `mpmath` for the 60-digit interval cross-check alongside pure integer-interval arithmetic):

```bash
python3 verify-it-yourself/check_c3a.py object
python3 c3e_finite_certificate/check_c3e.py c3e_finite_certificate
```

Expected final line from `run_checks.sh`: `ALL CHECKS PASS`. Sample output and command receipts are recorded in [`RUN_IT_YOURSELF.md`](./RUN_IT_YOURSELF.md) and [`verify-it-yourself/RECEIPTS.md`](./verify-it-yourself/RECEIPTS.md).

---

## Plain-Language Idea & Construction Parameters

Because addition is commutative ($a + b = b + a$) while subtraction is not ($a - b \ne b - a$), a finite integer set $V$ can produce far more pairwise differences $V - V$ than pairwise sums $V + V$. Masked-digit constructions encode elements in base $q$ using digits from a sparse semigroup mask $M \subseteq [0, B]$. Previously, explicit finite-depth certificates used the carry-free base $Q = 2B + 1 = 34,065$, which inflated $\max V$ and capped the finite bound at `1.19102809`.

Shrinking to an **odd base $q = 27,995 < 2B + 1$** introduces carries, yet partitioning $\{1, \dots, q-1\}$ into $(q-1)/2 = 13,997$ disjoint pairs $\{r, q - r\}$ and picking the lower-cost representative from each pair yields a pruned difference alphabet $\widetilde{D} \subseteq M - M$ of size $27,995 = q$ that forms a complete residue system modulo $q$. Base-$q$ evaluation on $\widetilde{D}^N$ remains injective, and doubling $V = 2U$ guarantees $|V - V| < 2\max V + 1$ unconditionally.

- **Generators & mask:** $G = \{1518, 1524, 1587, 2024, 2032, 2116\} = \{3, 4\} \times \{506, 508, 529\}$, $B = 17,086$, $M = \mathrm{span}_{\mathbb{N}_0}(G) \cap [0, 17086]$ (`|M| = 3,153`, `|S| = |M + M| = 18,835`).
- **Explicit finite set:** $V = 2U \subset \mathbb{Z}_{\ge 0}$, where $U = \{\sum_{i=0}^{N-1} a_i \cdot 27995^i : a_i \in M,\ \sum_{i=0}^{N-1} a_i \le L\}$ with $N = 10^{13}$, $x_f = 9996683050229444 / 10^{16}$, $n_0 = 17,074,745,018$, and $L = 50,031,092,045,455,301$.
- **Full proofs & benchmark criteria:** Complete proofs of Theorems 1-4 (injectivity, multinomial difference lower bound, saddle-point sumset upper bound, GHR hypothesis verification) and the verbatim benchmark specification are in [`docs/DERIVATION.md`](./docs/DERIVATION.md) (and [`proof/CLSS_Preprint_2026.pdf`](./proof/CLSS_Preprint_2026.pdf)).

---

## Certified Results (`C_{3a}`, $N = 10^{13}$)

| Certificate File | $(B, q, N)$ | $\lvert M\rvert$ | $\lvert S\rvert$ | $\lvert \widetilde{D}_+\rvert$ | $\lvert \widetilde{D}\rvert$ | $n_0$ | $L$ | `mpmath` 60-dps Lower Bound | Pure Integer (Lean Stirling) Bound | Margin vs `1.19102809` |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `object/kleinwaks_finite_certificate_17032_34065.json` (Baseline) | $(17032, 34065, 10^{13})$ | $3,121$ | $18,730$ | $16,184$ | $32,369$ | $14,962,802,398$ | $51,500,691,976,683,641$ | `1.19102809427254087548` | `1.19102809424738956213` | `0.00000000` |
| `object/finite_certificate_17032_27995.json` (Secondary) | $(17032, 27995, 10^{13})$ | $3,121$ | $18,730$ | $13,997$ | $27,995$ | $17,075,622,128$ | $50,029,864,065,809,249$ | **`1.19229904840497896133`** | **`1.19229904838280822699`** | **`+0.00127095`** |
| `object/finite_certificate_17086_27995.json` (**Primary**) | $(17086, 27995, 10^{13})$ | $3,153$ | $18,835$ | $13,997$ | $27,995$ | $17,074,745,018$ | $50,031,092,045,455,301$ | **`1.19230254070568368329`** | **`1.19230254068351294895`** | **`+0.00127445`** |

All three certificates and witness tables (`object/mask_17086.txt`, `object/sum_support_17086.txt`, `object/pruned_differences_17086_27995.tsv`) are checked end-to-end by [`verify-it-yourself/check_c3a.py`](./verify-it-yourself/check_c3a.py). Primary certificate SHA-256: `b1230dd40bb7fcb2ae877bee31547f50dd52657d99c6e19e483271a871c1fe21` (full file sizes and SHA-256 hashes for `object/` are archived in [`docs/DERIVATION.md`](./docs/DERIVATION.md#3-checksums--files-in-object)).

---

## Companion Notes & Repository Map

- [`docs/DERIVATION.md`](./docs/DERIVATION.md): Benchmark criteria, full proofs of Theorems 1-4, and `object/` SHA-256 checksums.
- [`LESSONS_LEARNED.md`](./LESSONS_LEARNED.md): Post-mortem of our Oct 18-19 search trajectory, prior-art chronology, and the link from $C_{3a}$ to $C_{3e}$.
- [`c3e_finite_certificate/README.md`](./c3e_finite_certificate/README.md): Explicit finite-depth carry-free proof of $C_{3e} > 1.27255802$ (`constants/3e.md`, Problem 6.43 of `[GGSWT2025]`) using Carson Olafson's `[O2026]` $\langle 4, 5 \rangle \cap [0, B]$ two-temperature parameters in base $Q = 2B + 1$.
- [`HOW_WE_FOUND_IT.md`](./HOW_WE_FOUND_IT.md) · [`RUN_IT_YOURSELF.md`](./RUN_IT_YOURSELF.md) · [`verify-it-yourself/RECEIPTS.md`](./verify-it-yourself/RECEIPTS.md) · [`the-record-we-beat/3a.md`](./the-record-we-beat/3a.md).

---

## Independent Replays & Credits

- **Prior-art credit (`@carson-olaf`):** We credit **Carson Olafson (`@carson-olaf`)** for prior independent discovery of the $(B = 17,086, q = 27,995)$ $k = 1$ tuple on 2026-08-12 in [`teorth/optimizationproblems#134`](https://github.com/teorth/optimizationproblems/pull/134#issuecomment-5299513691), and for the two-temperature $\langle 4, 5 \rangle$ parameters (`[O2026]`, `#148`) used in our $C_{3e}$ finite certificate.
- **Independent third-party replays (`@arhancanli`, `@elder-plinius`):** Re-derived and replayed from scratch by **Arhan Canli (`@arhancanli`, Quantavane)** in [`arhancanli/quantavane-replays/tree/main/c3a`](https://github.com/arhancanli/quantavane-replays/tree/86099d017e3dc64ff2865a54d0fc55a35093430d/c3a) ([`PR #236` comment](https://github.com/teorth/optimizationproblems/pull/236#issuecomment-5591952940)) and by **Pliny (`@elder-plinius`)** ([`V3R1T4S#485` comment](https://github.com/elder-plinius/V3R1T4S/pull/485#issuecomment-5568341920)), whose [`elder-plinius/V3R1T4S`](https://github.com/elder-plinius/V3R1T4S) benchmark catalyzed this work.
- **Project repository:** [`mizopl/we-star`](https://github.com/mizopl/we-star).

<table>
  <tr>
    <td align="center" width="38%">
      <a href="./assets/we_star_constellation_dark.svg">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="./assets/we_star_constellation_dark.svg">
          <source media="(prefers-color-scheme: light)" srcset="./assets/we_star_constellation_light.svg">
          <img alt="Obsidian vault constellation" src="./assets/we_star_constellation_light.svg" width="200">
        </picture>
      </a>
    </td>
    <td align="center" width="62%">
      <a href="./assets/we_star_tree_teaser_dark.svg">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="./assets/we_star_tree_teaser_dark.svg">
          <source media="(prefers-color-scheme: light)" srcset="./assets/we_star_tree_teaser_light.svg">
          <img alt="we-star reasoning-tree excerpt" src="./assets/we_star_tree_teaser_light.svg" width="380">
        </picture>
      </a>
    </td>
  </tr>
</table>
