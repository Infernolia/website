---
title: "On the Most Frequent Gaps Between Consecutive Semiprimes, P₂ Numbers and 3-Almost Primes Computational Evidence and Heuristic Models, with Exact Jumping Champions to 2 × 10¹¹, Sampled Transitions to 10¹⁸, and a Hardy–Littlewood-Type Formula for Semiprime Pair Correlations"
date: 2026-12-08
description: "For the primes, the most common gap between neighbours is expected to grow from 6 to 30 and later to 210, and this curiosity-driven exploration asks whether semiprimes, P₂ numbers and 3-almost primes do the same. In sample stretches sieved up to 10¹⁸, gap 6 overtakes gap 2 near 1.1 × 10¹⁷ for semiprimes and near 1.8 × 10¹⁷ for P₂. An exact count of every number up to 2 × 10¹¹ pins the 3-almost-prime switch from gap 1 to gap 2, counted from the start, at 97,451,329,774. Models built only on divisibility by small primes and prime-counting formulas place the first two switches within 10% of the counts and predict that gap 30 overtakes gap 6 for semiprimes near 10³⁴⁰, while a Hardy–Littlewood-type formula derived for the report matches semiprime pair counts to within 0.4%."
image: /blogs/img/computational_number_theory_almost_primes_most_frequent_gaps_thumbnail.png
---

# On the Most Frequent Gaps Between Consecutive Semiprimes, P₂ Numbers and 3-Almost Primes

**Computational Evidence and Heuristic Models, with Exact Jumping Champions to 2 × 10¹¹, Sampled Transitions to 10¹⁸, and a Hardy–Littlewood-Type Formula for Semiprime Pair Correlations**

**Author:** Aboli Marathe

*December 2026*

## Introduction

Multiply two primes together and you get a **semiprime**: $$6 = 2\times3$$, $$9 = 3\times3$$, $$35 = 5\times7$$. Like the primes, semiprimes thin out as numbers grow. The distances (gaps) between neighbouring ones jump around in a way that looks random but isn't quite.

Two such patterns are well known for the primes themselves:
- **The most common gap changes.** Counting every gap up to $$x$$, the most common gap between neighbouring primes is 6 for every $$x$$ from 947 (Finding 9) up to at least $$10^{15}$$ ([Goldston & Ledoan 2011](https://doi.org/10.1142/s179304211100471x)). Heuristic estimates predict that it becomes 30 near $$10^{35}$$ and 210 far later ([Odlyzko, Rubinstein & Wolf 1999](https://doi.org/10.1080/10586458.1999.10504393); [CRC Concise Encyclopedia of Mathematics](https://archive.lib.msu.edu/crcmath/math/math/j/j084.htm)).
- **Neighbours avoid repeating.** Neighbouring primes repeat their last digit less often than chance would suggest ([Lemke Oliver & Soundararajan 2016](https://doi.org/10.1073/pnas.1605366113)).

This exploration asks the same kind of questions about semiprimes and two close relatives: P₂ (primes and semiprimes together) and 3-almost primes (exactly three prime factors). The work had four steps:
1. A computer sieve counted the prime factors of every integer in sample stretches up to $$10^{18}$$ (a billion billion).
2. We measured the gaps between neighbours.
3. We compared what we saw with simple models in which only divisibility by small primes matters. Where counting cannot reach, a model built from prime-counting formulas makes predictions.
4. Finally, we counted every number up to $$2\times10^{11}$$ exactly, and derived and tested a formula for how often two semiprimes sit a given distance apart.

Ten findings follow, each in its own section, and each section opens with a short summary in plain words. In short: the most common gap does switch, at sizes we can measure, and divisibility by small primes accounts for nearly everything we saw. The clearest miss is a small one, for 3-almost primes (Finding 5).

The key findings, in the order of the sections below:

- **Gap 6 overtakes gap 2 as the most common gap between neighbouring semiprimes near 1.1 × 10¹⁷.**
- **For P₂, the same switch from gap 2 to gap 6 comes near 1.8 × 10¹⁷.**
- **Divisibility by small primes explains both switches: a model built only on divisibility and prime-counting formulas places them within 10% of the counted values.**
- **Gap 30 is predicted to overtake gap 6 near 10³⁴⁰ for semiprimes and 10³⁷² for P₂, give or take a couple of powers of ten.**
- **Among 3-almost primes, gap 2 overtakes gap 1 near 3.4 × 10¹⁰.**
- **Neighbouring semiprimes share a last digit only 0.2 to 0.6 times as often as random digits would, as divisibility predicts.**
- **Chen primes fall from 35% of all primes near 10⁶ to 16% near 10¹⁸, in line with the divisibility-class model.**
- **Neighbouring semiprimes avoid repeating remainders, and divisibility by small primes explains this as well.**
- **Counting every number up to 2 × 10¹¹ pins down the 3-almost-prime switch exactly: after the lead changes hands 220 times within 159,765 numbers, gap 2 stays ahead from 97,451,329,774 to the end of the count.**
- **A Hardy–Littlewood-type formula predicts how often two semiprimes sit a given distance apart, to about 0.03% in the full count to 2 × 10¹¹ and within 0.4% in samples up to 10¹⁸, and shows why gap 30 takes so long to overtake gap 6.**

## A note before reading

This is a lighthearted, curiosity-driven exploration, not a research paper.

- **The results are raw.** They are the direct output of quick computer experiments. Every experiment was later rerun from scratch with separately written code and gave the same data. That check was also done by the AI assistant (see the AI use disclosure), and no human expert has reviewed the work.
- **The models are rough,** and the far-off predictions are educated guesses.
- **The references** were gathered quickly and not all read closely, so some may be incomplete or not quite right.
- **Prior work.** The references may not cover all relevant earlier work, so some of these results may already be known. Their novelty remains to be established, and no claim of priority is made.

Please treat everything here as a fun first look rather than established results, and check anything before relying on it.

---

## Definitions

- **Counting prime factors.** $$\Omega(n)$$ is the number of prime factors of $$n$$ counted with repetition, so $$\Omega(12) = \Omega(2\cdot2\cdot3) = 3$$.
- **Semiprimes and 3-almost primes.** A **semiprime** (also called a 2-almost prime) has $$\Omega(n) = 2$$, so squares of primes are included. A **3-almost prime** has $$\Omega(n) = 3$$, so repeated factors count, as in $$8 = 2^3$$ and $$12 = 2^2\cdot3$$. These are the standard definitions (OEIS [A001358](https://oeis.org/A001358) and [A014612](https://oeis.org/A014612)).
- **P₂ and Chen primes.** **P₂** is the set of $$n > 1$$ with $$\Omega(n) \le 2$$: primes and semiprimes together. This is the set in Chen's theorem ([Chen 1973](https://doi.org/10.1142/9789812776600_0021)). A **Chen prime** is a prime $$p$$ with $$p + 2$$ in P₂.
- **Gap.** For a sequence $$s_1 < s_2 < \dots$$, the gap is $$g_k = s_{k+1} - s_k$$.
- **Share (relative frequency) of a gap.** In a stretch $$W$$ of consecutive integers, the share of gap $$g$$ is $$f_W(g) = N_W(g)/N_W$$. Here $$N_W(g)$$ counts neighbouring pairs inside $$W$$ with gap $$g$$, and $$N_W$$ counts all gaps.
- **Most common gap near $$x$$.** This is $$\arg\max_g f_W(g)$$ for stretches $$W$$ starting at or near $$x$$.
- **Jumping champion.** The standard term counts every gap from the start instead. It maximizes $$N(x, g) = \#\{n : s_n \le x,\ s_n - s_{n-1} = g\}$$ ([Goldston & Ledoan 2011](https://doi.org/10.1142/s179304211100471x)).
- **Pair count and normalized pair correlation.** $$E(x; h)$$ is the number of $$n \le x$$ with $$n$$ and $$n+h$$ both semiprimes (not necessarily neighbours). The normalized pair correlation $$K_h(n)$$ is the expected number of such pairs per unit length near $$n$$, divided by the square of the semiprime density there. For primes the same ratio is conjectured to tend to the Hardy–Littlewood singular series $$\mathfrak S(h)$$.
- **Switch point.** The $$x$$ at which two gap shares are equal.
- **Same residue class.** Two neighbours are in the same residue class mod $$q$$ when they leave the same remainder on division by $$q$$. Finding 6 uses $$q = 10$$ (the last digit) and Finding 8 uses $$q = 3$$.
- **SE and $$z$$.** SE is a standard error. $$z$$ is a difference divided by its SE; $$|z| > 3$$ is very unlikely to be chance.

## Assumptions

- **A1. Sampling.** A stretch of $$10^7$$ consecutive integers is a fair sample of numbers near its starting point. Apart from the full count up to $$2\times10^{11}$$ (Findings 9 and 10), every count comes from such samples.
- **A2. Independence given divisibility.** All the models assume each integer is a member independently, with a probability that depends only on which small primes divide it.
  - For primes this is the heuristic behind the Hardy–Littlewood conjectures ([Hardy & Littlewood 1923](https://doi.org/10.1007/BF02403921)), though not the conjectures themselves, which are unproven. For semiprimes it is the natural analogue.
  - Assuming a form of the Hardy–Littlewood conjecture for prime pairs and triples, it has been proved that all sufficiently large jumping champions are primorials (products of the first primes: 6, 30, 210, …), and that every sufficiently large primorial is the jumping champion over a long range of $$x$$ ([Goldston & Ledoan 2015](https://doi.org/10.1112/S0025579315000078)). Exactly where the switches happen, including 6 → 30 and 30 → 210, has not been proved, even under such assumptions.
- **A3. Formula model.**
  - It uses leading-order density formulas and ignores squares of large primes.
  - It checks the candidate gaps 1, 2, 4, 6, 12, 30, 60, 210, 420 and 2310. A check of all gaps up to 240, at six sizes, found the same winners.
  - "Primes up to $$y$$" with $$y = 97$$ is the main setting; $$y = 31$$ tests how sensitive the results are. A second run with $$y = 499$$ and 1999 (Finding 4) shows how the far switches move as more primes are tracked.
- **A4. Switch fits.** Near a switch, the ratio of the two gap counts (for 3-almost primes, the difference of their shares) changes linearly in $$\log_{10}x$$. The fits are consistent with this: $$\chi^2/\text{dof}$$ = 5.0/9 (Finding 1), 1.6/4 (Finding 2) and 4.7/9 (Finding 5).
- **A5. Near versus up to $$x$$.** The jumping champion counts every gap from the start, so it switches later than the local switch $$x_0$$, where the two gaps are equally common nearby.
  - Near $$x_0$$ the fitted quantity of A4 (the ratio minus 1, or the difference of the shares) grows in proportion to $$\ln t - \ln x_0$$. The number of gaps it applies to, per unit length, thins out slowly, roughly like $$t^{-\varepsilon}$$. The running difference up to $$x$$ is then proportional to $$\int^x t^{-\varepsilon}(\ln t - \ln x_0)\,dt$$, which is zero at $$x = x_0\,e^{1/(1-\varepsilon)}$$.
  - Without thinning ($$\varepsilon = 0$$) this gives $$e\,x_0 \approx 2.72\,x_0$$, which adds 0.43 to $$\log_{10}x$$.
  - For the counted switches, $$\varepsilon$$ is fitted to the counts: 0.037 for semiprimes and 0.040 for P₂ (gaps of 2), and 0.013 for 3-almost primes (all gaps). The factors are 2.82, 2.83 and 2.76.
  - These factors are rough, and probably a little low. The exact count in Finding 9 implies 2.84–2.88 for 3-almost primes, and the formula model's own count up to $$x$$ gives 2.89–2.90 for its switches from gap 2 to gap 6.
  - Finding 4 adds the plain 0.43 to its far-off switches. There the formula model's own count up to $$x$$ switches only about 0.001 later in $$\log_{10}x$$ near $$10^{340}$$ and beyond, and 0.016 later for the primes near $$10^{35}$$.
  - These "up to $$x$$" values are derived, not counted, except in Finding 9.
- **A6. Pair formula.** For each pair of smaller prime factors, the Bateman–Horn conjecture ([Bateman & Horn 1962](https://doi.org/10.1090/s0025-5718-1962-0148632-7)) says how often both cofactors are prime. Like A2, it is unproven.

## Setup and methods

**Counting $$\Omega(n)$$.** A segmented sieve processes each stretch $$[lo, hi]$$:
1. For every prime $$p \le \sqrt{hi}$$ and every power $$p^j \le hi$$, add 1 to $$\Omega(n)$$, and $$\ln p$$ to a running total $$\ell(n)$$, for each $$n$$ in the stretch divisible by $$p^j$$.
2. At most one prime factor larger than $$\sqrt{hi}$$ can remain. It is added when $$\ln n - \ell(n) > 1$$.

The primes up to 1,000,010,000 (50,848,021 of them) cover every stretch up to $$10^{18} + 10^7$$.

**Checks of the sieve:**
- Exact division on 450,000 integers (starting at 2, at $$10^{12}$$ and at $$10^{15}$$) gave 0 mismatches.
- Trial division on 3,000 consecutive integers from $$10^9 + 7$$ and 400 random integers near $$10^{12}$$ matched every value.

**Counting every number (Finding 9).**
- **The counter.** A C program runs the same sieve in blocks of $$2^{17}$$ integers, with a look-ahead of 256 so pairs up to $$h = 210$$ can be checked.
- **The run.** It covered 1 to $$2\times10^{11}$$ in 200 chunks of $$10^9$$ on 2 cores, in 25 minutes. For each chunk it recorded gap counts for the four sequences, the first and last members, and semiprime pair counts.
- **Following the leader exactly.** Chunk totals were added in order. A safe test flagged every chunk where the most common gap could change inside it (112 of 200). Those chunks were counted again gap by gap, from their saved starting states, in 14 minutes. Every replay's totals matched the added-up totals.
- **The peak of gap 1's lead.** The stretch from $$2.7$$ to $$3.6\times10^{10}$$ was counted once more from a saved state, recording the running totals every $$10^7$$ from $$3.1\times10^{10}$$ on. Its totals at every $$10^9$$ match the main run.
- **Checks:**
  - The C and Python sieves agree on 31 million numbers (0 mismatches), and trial division agrees on 300 numbers near $$2\times10^{11}$$.
  - The earlier $$10^{18}$$ stretch and 3-almost-prime counts at $$10^{10}$$ were reproduced exactly.
  - Champion changes up to $$10^6$$ were identical to those of an independent Python tracker (83 changes).
  - The count of primes up to $$10^{11}$$, 4,118,054,813, equals the published value ([CRC Concise Encyclopedia of Mathematics, "Prime Counting Function"](https://archive.lib.msu.edu/crcmath/math/math/p/p574.htm)).

**Statistics.**
- **Share:** $$\mathrm{SE}(f) = \sqrt{f(1-f)/N}$$.
- **Difference of two gap counts:** $$\mathrm{Var}(n_a - n_b) = n_a + n_b - (n_a - n_b)^2/N$$.
- **Ratio** $$r = n_6/n_2$$: $$\mathrm{SE} \approx r\sqrt{1/n_6 + 1/n_2}$$.
- **Switch:**
  - A weighted least-squares line $$r \approx a + b\log_{10}x$$, with weights $$1/\mathrm{SE}^2$$, crosses 1 at $$\log_{10}x^* = (1-a)/b$$. For 3-almost primes (Finding 5) the line is fitted to the difference of the two shares instead, and crosses 0.
  - The 95% ranges come from 20,000 draws of $$(a, b)$$ from the fit's covariance (a parametric bootstrap).

**Models.** If $$d(n)$$ is the probability that $$n$$ is a member, the expected share of gap $$g$$ is

$$P(g) = \frac{\sum_n d(n)\,d(n+g)\prod_{0<j<g}\bigl(1-d(n+j)\bigr)}{\sum_n d(n)} .$$

Most model values in this report are this $$P(g)$$, computed exactly. Three sets are simulated instead: random sequences are drawn in which each integer is a member independently with probability $$d(n)$$, and the same quantities are measured on them as on the counted sequences. These are:
- the models by largest prime in Findings 3 and 8 (average of 4 runs, seed 2026);
- the model row of the last-digit table in Finding 6 (average of 2 runs, seed 11);
- the model columns of the coarse 3-almost-prime grid in Finding 5 (2 runs with primes up to 97, and 1 run with 2 and 3 only; seed 11).

The models themselves:
- **Divisibility-class model, primes up to $$y$$.**
  - An integer's class is: $$n \bmod 12$$; whether $$8 \mid n$$; whether $$9 \mid n$$; and which primes $$5 \le p \le y$$ divide $$n$$ (none, exactly one with or without its square, or two or more).
  - The value of $$d$$ for a class is the fraction of that class's integers in the stretch that are members.
- **Residue-class models** (mod 12, mod 420 or mod 4620): the same idea, with one class for each residue $$n \bmod M$$.
- **Formula model.** It uses no counts, so it runs at any size. Let $$L_x = \ln x$$ and $$\Phi_y = \prod_{q \le y}(1 - 1/q)$$.
  - For an integer with no prime factor up to $$y$$:
    - $$d_{\text{prime}} = 1/(L_x\Phi_y)$$;
    - $$d_{\text{semiprime}} = \Phi_y^{-1}\sum_{y < p \le \sqrt x}\frac{1}{p\,(L_x - \ln p)}$$.
  - For an integer divisible by exactly one $$p \le y$$ (and not by $$p^2$$): $$d_{\text{semiprime}} = 1/\bigl((L_x - \ln p)\,\Phi_y\bigr)$$.
  - P₂ adds the prime and semiprime densities.
  - The densities are laid on $$2\times10^6$$ consecutive integers starting at $$10^{12}$$. A second stretch, starting at $$7\times10^{14} + 3$$, checks accuracy.
  - The scan covers $$\log_{10}x = 6, 8, \dots, 520$$, and each switch is refined by bisection.

---

## Finding 1: Semiprimes switch from gap 2 to gap 6 near 1.1 × 10¹⁷

For the primes, the most common distance from one prime to the next is not fixed: it is expected to move up to bigger values as numbers grow. We wanted to know whether semiprimes do the same. Among smaller numbers, two neighbouring semiprimes are most often 2 apart, like 55 and 57. We counted the gaps in sample stretches of ten million numbers at sizes up to a billion billion ($$10^{18}$$). A gap of 6, as between 15 and 21, slowly catches up. It draws level once numbers reach 18 digits, near $$1.1\times10^{17}$$, and leads in every sample beyond that.

**Data.**
- **Sizes:** 11, from $$10^{16}$$ to $$10^{18}$$.
- **Stretches:** three of $$10^7$$ consecutive integers at each size $$x$$, starting at $$x + r\cdot10^9 + U_r$$ ($$r = 0, 1, 2$$; $$U_r$$ uniform in $$[0, 10^8)$$; seed 7).
- **Volume:** about 3 million gaps per size.

**Result.**

| $$x$$ | gaps of 2 | gaps of 6 | 6 ÷ 2 | $$z$$ |
|---|---:|---:|---:|---:|
| $$10^{16}$$ | 399,156 | 389,597 | 0.9761 | −10.8 |
| $$5\times10^{16}$$ | 375,920 | 373,484 | 0.9935 | −2.8 |
| $$10^{17}$$ | 366,891 | 365,738 | 0.9969 | −1.3 |
| $$1.5\times10^{17}$$ | 360,723 | 361,420 | 1.0019 | +0.8 |
| $$3\times10^{17}$$ | 351,594 | 355,706 | 1.0117 | +4.9 |
| $$10^{18}$$ | 337,277 | 344,978 | 1.0228 | +9.3 |

*The table shows 6 of the 11 sizes.*

- **Fitted switch:** $$10^{17.03} = 1.08\times10^{17}$$ (95% range $$0.93$$ to $$1.25\times10^{17}$$).
- **Counting every number from 1 up to $$x$$:** about $$3.0\times10^{17}$$ (A5).
- **Squares of primes** change nothing, because these stretches contain none.

## Finding 2: P₂ switches from gap 2 to gap 6 near 1.8 × 10¹⁷

Primes and semiprimes are often studied together as one group, called P₂: all the numbers with at most two prime factors. It is the group in Chen's theorem, one of the best-known steps towards the twin prime conjecture. We checked whether this combined group goes through the same switch from gap 2 to gap 6. It does, a little later than the semiprimes alone: near $$1.8\times10^{17}$$, also an 18-digit number.

**Data.** The same stretch positions as Finding 1, at the 6 sizes from $$5\times10^{16}$$ to $$3\times10^{17}$$. That gives 3.7 to 3.8 million gaps per size.

**Result.**

| $$x$$ | gaps of 2 | gaps of 6 | $$z$$ |
|---|---:|---:|---:|
| $$5\times10^{16}$$ | 608,212 | 598,551 | −8.8 |
| $$10^{17}$$ | 590,944 | 586,373 | −4.2 |
| $$2\times10^{17}$$ | 575,655 | 576,467 | +0.8 |
| $$3\times10^{17}$$ | 565,819 | 569,934 | +3.9 |

*The table shows 4 of the 6 sizes.*

- **Fitted switch:** $$10^{17.25} = 1.79\times10^{17}$$ (95% range $$1.57$$ to $$2.12\times10^{17}$$).
- **Counting every number up to $$x$$:** about $$5.1\times10^{17}$$ (A5).

## Finding 3: Divisibility by small primes explains both switches

Counting shows where the switch happens, but not why. Two things pull in opposite directions. A short gap is easier, because fewer numbers in between have to fail to be semiprimes: one for a gap of 2, five for a gap of 6. But a number and the number 6 further on always leave the same remainder when divided by 3, while a number and the number 2 further on never do. Semiprimes are seldom multiples of 3, so the number 6 further on from a semiprime is usually not a multiple of 3 either, which makes it more likely to be a semiprime too. This gives gap 6 an advantage. (Dividing by 2 does not separate the two gaps, because both are even.) As numbers grow, semiprimes thin out, the first effect fades, and the second wins. To test whether divisibility by small primes really is the whole story, we built simple models that know only which small primes divide each number and how common semiprimes are. A model that knows only 2 and 3 predicts no switch at all up to $$10^{18}$$. Models that also know the primes up to 97 place both switches within 10% of where we counted them.

**Data.** One stretch per size, at $$10^k$$ and $$3\cdot10^k$$ ($$k = 6, \dots, 17$$) and at $$10^{18}$$, each $$\min(10^7, x)$$ long. These are compared with the models in Setup and methods; the formula model uses no counts.

**Result.**
- **Mod-12 model** (knows only 2 and 3): it predicts no switch up to $$10^{18}$$. In the semiprime stretch at $$10^{18}$$ it expects 119,702 gaps of 2 against 116,961 of 6.
- **Mod-4620 model** (adds 5, 7 and 11): it puts the semiprime switch between $$10^{17}$$ and $$3\times10^{17}$$, and the P₂ switch between $$3\times10^{17}$$ and $$10^{18}$$.
- **Formula model, primes up to 97:**
  - In the first run (Finding 4) it puts the switch at $$10^{17.04}$$ (semiprimes) and $$10^{17.29}$$ (P₂); the second run's means are $$10^{17.05}$$ and $$10^{17.29}$$. The counted values are $$10^{17.03}$$ and $$10^{17.25}$$.
  - Its 6 ÷ 2 ratio is within 0.2–0.6% of the counts at $$10^{16}$$, $$10^{17}$$ and $$10^{18}$$.
- **Trend:** models that know more small primes generally come closer to the counts.

**Why.** Gap 6 keeps a number's remainder on division by 3, while gap 2 always changes it; on division by 2 the two gaps behave alike. The models know only which small primes divide each number and how common semiprimes are at each size, and that is enough to place both switches.

## Finding 4: Predicted — gap 30 overtakes gap 6 near 10³⁴⁰ (semiprimes) and 10³⁷² (P₂)

For the primes, gap 6 is expected to give way to gap 30 (2 × 3 × 5) around $$10^{35}$$, and gap 30 to gap 210 (2 × 3 × 5 × 7) far later. If semiprimes follow the same pattern, gap 30 should one day overtake gap 6 for them too. Those sizes are far beyond what any computer can count, so we used a model built only from formulas for how common primes and semiprimes are, together with divisibility. It reproduces the switches we could count, and run on the primes it lands very close to the published estimate of the switch from 6 to 30. It predicts that gap 30 overtakes gap 6 near $$10^{340}$$ for semiprimes and near $$10^{372}$$ for P₂: numbers with about 340 and 370 digits. These are predictions, not counts, and could be off by a couple of powers of ten.

**Data.**
- **First run:** the formula model scanned from $$10^6$$ to $$10^{520}$$, tracking primes up to 97 (and 31 as a check), on stretches of $$2\times10^6$$.
- **Second run:** stretches ten times longer ($$2\times10^7$$), at three starting points, tracking primes up to 97, 499 and 1999, with bisection near each switch.
- **For checking:** counted gaps of 30 and of 6, in one stretch per size from $$10^6$$ to $$10^{18}$$.

**Result.** The second run's switch points, as $$\log_{10}x$$ for numbers near $$x$$. Each value is the mean over the three starting points, with the range in brackets:

| Sequence | Switch | primes to 97 | to 499 | to 1999 | counted |
|---|---|---:|---:|---:|---:|
| semiprimes | 2 → 6 | 17.05 | 17.02 | 17.00 | 17.03 |
| P₂ | 2 → 6 | 17.29 | 17.27 | 17.25 | 17.25 |
| semiprimes | 6 → 30 | 341.1 (340.9–341.2) | 340.3 (339.8–340.7) | **339.9** (339.0–341.0) | — |
| P₂ | 6 → 30 | 373.2 (373.0–373.4) | 372.4 (371.8–372.8) | **372.0** (370.8–373.2) | — |

*The first run gave 341.4 and 373.6. To count every number up to $$x$$ instead, add about 0.45 to the 2 → 6 values and 0.43 to the 6 → 30 values (A5).*

- **The checkable switches line up.** The 2 → 6 switches match the counted ones at every prime limit.
- **The far switches drift.** As more primes are tracked, they move slowly down, by about one power of ten from 97 to 1999, and the starting point moves them by up to about one power of ten either way.
- **No 210 takeover.** Gap 210 never takes over for semiprimes or P₂ before $$10^{520}$$, the end of the first run's scan.

**Checks.**
- **The race that decides it**:
  - Among semiprimes, the counted ratio of 30-gaps to 6-gaps grew 51-fold, from 0.0017 at $$10^6$$ to 0.085 at $$10^{18}$$.
  - From $$10^9$$ to $$10^{18}$$ the model stays within −1.6% to +3.9% of the counts. Between $$10^6$$ and $$10^8$$ it is off by up to 19%.
  - The ratio must still grow about 12-fold for 30 to catch 6.
- **The same model for primes**, counting every prime up to $$x$$ as the published estimates do (adding 0.43; A5). These estimates come from the same kind of heuristic (A2), so this checks the model against another heuristic, not against counts:
  - **6 → 30:** tracking primes up to 97, 499 and 1999, the mean moves from $$10^{35.37}$$ to $$10^{35.32}$$ to $$10^{35.26}$$. The published estimate is $$1.7427\times10^{35} = 10^{35.24}$$ ([Odlyzko, Rubinstein & Wolf 1999](https://doi.org/10.1080/10586458.1999.10504393)), so the gap closes from a factor of 1.35 to 1.05; with the model's own count up to $$x$$ (A5) it closes from 1.40 to 1.09. The starting points spread the last value by −0.14 to +0.12.
  - **30 → 210** (first run only): over both starting stretches, tracking primes up to 31 or 97, it gives $$10^{426.44}$$ to $$10^{428.73}$$. That is about 1.4 to 3.7 powers of ten after the "about $$10^{425}$$" in the [CRC Concise Encyclopedia of Mathematics](https://archive.lib.msu.edu/crcmath/math/math/j/j084.htm).

**Caveat.** About $$10^{340}$$ and $$10^{372}$$ rest on assumption A2, and still drift slowly as more primes are tracked. Treat them as uncertain by a couple of powers of ten.

## Finding 5: 3-almost primes switch from gap 1 to gap 2 near 3.4 × 10¹⁰

Numbers with exactly three prime factors, such as 8 = 2 × 2 × 2, 12 = 2 × 2 × 3 and 30 = 2 × 3 × 5, are common enough that two of them often sit side by side, like 27 and 28 or 44 and 45. So for a long time their most common gap is 1. We wanted to see whether, and where, gap 2 takes over. It does, near 34 billion ($$3.4\times10^{10}$$). That is small enough to check by counting every number, which Finding 9 does. The divisibility model gets close, at 41 billion, but not exactly right: it expects gaps of 1 a little more often than they really occur.

**Data.**
- **Sizes:** 15, at $$\log_{10}x = 10.0, 10.1, \dots, 11.0, 11.25, 11.5, 11.75, 12.0$$.
- **Stretches:** three consecutive stretches of $$10^7$$ from each $$x$$.
- **Volume:** about 6.5 million gaps per size.

**Result.**

| $$\log_{10}x$$ | gaps of 1 | gaps of 2 | $$z$$ (1 − 2) |
|---|---:|---:|---:|
| 10.0 | 1,242,914 | 1,203,140 | +25.4 |
| 10.5 | 1,188,889 | 1,187,857 | +0.7 |
| 10.6 | 1,177,087 | 1,181,740 | −3.0 |
| 12.0 | 1,038,876 | 1,129,541 | −61.6 |

*The table shows 4 of the 15 sizes. Single stretches at $$10^6, 10^8, \dots, 10^{18}$$ show gap 1 most common up to $$10^{10}$$, and gap 2 from $$10^{12}$$ on.*

- **Fitted switch:** a line through $$10^{10}$$ to $$10^{11}$$ gives $$10^{10.5295} = 3.38\times10^{10}$$ (95% range $$3.29$$ to $$3.48\times10^{10}$$). A curved fit over all 15 sizes gives $$10^{10.521}$$.
- **Counting every number up to $$x$$:** predicted about $$9.3\times10^{10}$$ (A5); the exact count in Finding 9 gives $$9.745\times10^{10}$$.
- **The model misses slightly here.**
  - The divisibility-class model (primes up to 97) puts the switch at $$4.1\times10^{10}$$.
  - Between $$10^{10}$$ and $$10^{11}$$ its share of gap 1 is 0.09–0.11 percentage points too high at every size. That is 6.0–7.4 SE of the counted share, or 3.8–4.7 SE of the difference between the shares of gaps 1 and 2.
  - Its share of gap 2 is within 0.03 percentage points of the counts from $$10^{10}$$ to $$10^{11}$$, and within 0.04 up to $$10^{12}$$.

## Finding 6: Neighbouring semiprimes rarely share a last digit

In 2016, two mathematicians found that neighbouring primes repeat their last digit less often than chance would suggest. We asked whether neighbouring semiprimes do the same. They do, much more strongly: near $$10^{18}$$, two neighbouring semiprimes end in the same digit only 0.2 to 0.6 times as often as they would if last digits were random. The reason is simple. Two numbers end in the same digit only if they are 10, 20, 30 or more apart, and at that size neighbouring semiprimes are only about 10 apart on average, so such long gaps are uncommon. A model that knows only about divisibility by small primes reproduces the pattern.

**Data.** One stretch of $$10^7$$ at $$10^{18}$$, with 953,598 neighbouring pairs.

**Result.** How often neighbours share a last digit:

| last digit | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ÷ independent digits | 0.608 | 0.217 | 0.582 | 0.225 | 0.441 | 0.209 | 0.588 | 0.248 | 0.608 |
| ÷ divisibility-class model | 0.990 | 0.921 | 0.999 | 0.970 | 1.079 | 1.000 | 0.999 | 1.053 | 1.005 |

- **Why so rare:** sharing a last digit means the gap is a multiple of 10, and the average gap at $$10^{18}$$ is only 10.49.
- **The divisibility-class model accounts for the pattern.** The cells for a repeated even digit hold only about 200 pairs each, so they are only good to about ±7%. The largest departure is the digit 5: 1.079, from 1,161 pairs. That is 2.6 SE from 1 counting only the noise in the counts, and about 2.1 SE once the noise of the simulated model is added. One cell this far out among nine is not surprising.

## Finding 7: Chen primes thin out from 35% to 16% of primes

Chen's theorem (1973) says there are infinitely many primes $$p$$ for which $$p + 2$$ is a prime or a semiprime. Such primes are called Chen primes. We asked what share of all primes are Chen primes, and how that share changes as numbers grow. Near a million, about 35% of primes are Chen primes; near $$10^{18}$$, only about 16% are. A model that knows the primes up to 97 predicts the number of Chen primes to within 0.7% at every size we checked. A model that knows only 2 and 3 expects about 10% too many.

**Data.** One stretch of $$10^7$$ integers at each of $$10^6, 10^8, \dots, 10^{16}, 10^{17}$$ and $$10^{18}$$. At $$10^6$$ the stretch is $$10^6$$ long. A prime $$p$$ is counted only if $$p + 2$$ is also in the stretch. This leaves out one prime, at $$10^{14}$$, where the stretch holds 310,582 primes in all.

**Result.**

| $$x$$ | primes | Chen primes | share (±SE) | ÷ model (primes to 97) | ÷ model (2 and 3 only) |
|---|---:|---:|---:|---:|---:|
| $$10^6$$ | 70,435 | 24,847 | 35.28% (0.18) | 0.9995 | 0.917 |
| $$10^{10}$$ | 434,650 | 107,244 | 24.67% (0.07) | 0.9964 | 0.908 |
| $$10^{14}$$ | 310,581 | 59,187 | 19.06% (0.07) | 0.9984 | 0.907 |
| $$10^{18}$$ | 241,295 | 37,818 | 15.67% (0.07) | 0.9974 | 0.904 |

*The table shows 4 of the 8 sizes.*

- **Model:** the expected count is $$\sum_n d_{\text{prime}}(n)\,d_{P_2}(n+2)$$.
- **Primes up to 97:** the model stays within about 1.5 SE of every count.
- **Only 2 and 3:** the model expects 9–11% more Chen primes than there are.

## Finding 8: Neighbouring semiprimes avoid repeating remainders, because of divisibility

Finding 6 is one case of a more general question. Divide each semiprime by a small number, say 3, and look at the remainder. Do neighbouring semiprimes leave the same remainder more or less often than expected? Against a crude model that knows only about 2 and 3, they repeat a remainder 1 to 2% less often than expected. A model that knows the primes up to 97 typically matches them to about 0.1%, so divisibility explains this too. An apparent opposite effect for P₂ also disappeared once the model knew more primes.

**Data.** One stretch at $$10^k$$ and $$3\cdot10^k$$ ($$k = 6, \dots, 17$$) and at $$10^{18}$$, each $$\min(10^7, x)$$ long.

**Result.**
- **Against the mod-12 model:** consecutive semiprimes share a remainder mod 3 only 0.980–0.987 times as often as the model expects, across all 25 stretches.
- **Against the model with primes up to 97:** the median difference is 0.09%.
- **An apparent reversal for P₂ was an artifact.**
  - Against mod 12, P₂ seemed to flip, from 1.020 at $$10^6$$ down to as low as 0.984 at large sizes.
  - Against mod 4620 it stays between 0.998 and 1.004.
  - So the flip came from a baseline that was too simple.

## Finding 9: Counting every number up to 2 × 10¹¹ — the exact most common gaps

The samples in Findings 1 to 8 show which gap is most common near a given size. The classic question for primes, about so-called jumping champions, asks something slightly different: which gap is most common among all the gaps from the very start up to a given size. Answering that exactly needs every number counted. We counted the prime factors of every number up to 200 billion ($$2\times10^{11}$$) and followed, gap by gap, which gap was ahead. For the numbers with three prime factors, gap 2 first drew level with gap 1 at 97,451,170,009. The lead then changed hands 220 times within the next 159,765 numbers, and from 97,451,329,774 on, gap 2 stays ahead all the way to the end of the count. Our earlier prediction from the samples was about 4% short of this exact value. For the other three groups the leader has not changed since very small numbers: gap 6 for the primes, as already known, and gap 2 for semiprimes and P₂.

**Data.** Every integer from 1 to $$2\times10^{11}$$, with its prime factors counted by the C counter (Setup and methods). For each sequence, the most common gap among *all* gaps up to $$x$$ (the standard jumping champion) was followed gap by gap wherever it could change, ties included. A lead change is any change in which gap or gaps are ahead, counting ties and the very first leader.

**Result.**

| Sequence | Most common gap at $$2\times10^{11}$$ | Sole leader since $$x =$$ | Lead changes from the start |
|---|:-:|---:|---:|
| primes | 6 | 947 | 27 |
| semiprimes | 2 | 1,841 | 15 |
| P₂ | 2 | 97 | 13 |
| 3-almost primes | 2 | 97,451,329,774 | 248 |

- **Primes (a check).** Gap 6 has led since $$x = 947$$. This agrees with published counts, in which 6 is the most common prime gap up to at least $$10^{15}$$ ([Goldston & Ledoan 2011](https://doi.org/10.1142/s179304211100471x)).
- **3-almost primes: the exact switch.**
  - Gap 1 led from $$x = 508$$ until gap 2 first tied it at $$x$$ = 97,451,170,009.
  - The lead then changed hands 220 times within 159,765 numbers.
  - From $$x$$ = 97,451,329,774, about $$9.745\times10^{10}$$, gap 2 stays ahead to the end of the count. By $$2\times10^{11}$$ it is ahead by 145,968,777.
- **The prediction held.** From sampled stretches (Finding 5) and the "up to $$x$$" rule (A5), the switch was predicted at about $$9.33\times10^{10}$$, 4.3% below the exact value.
- **A consistency check.** Gap 1's running lead over gap 2 stops growing where the two gaps are equally common locally, so it should peak at the local switch. Counted every $$10^7$$, the lead peaks at $$x \approx 3.43\times10^{10}$$, with 40,393,105 more gaps of 1 than of 2; among the checkpoints every $$10^9$$, the largest lead is at $$3.3\times10^{10}$$. Both lie inside Finding 5's 95% range for the local switch ($$3.29$$ to $$3.48\times10^{10}$$).
- **Semiprimes and P₂.** Their switches to gap 6 are far beyond counting (about $$3.0\times10^{17}$$ and $$5.1\times10^{17}$$; A5). At $$2\times10^{11}$$ gap 2 still leads clearly. Among semiprimes there are 4,534,808,069 gaps of 2, 3,737,122,740 of 4 and 3,606,524,951 of 6.

## Finding 10: A Hardy–Littlewood-type formula for semiprime pairs

For primes, a famous conjecture of Hardy and Littlewood (1923) predicts how often two primes sit a given distance apart, for example how many twin primes there are. We wanted a formula of the same kind for semiprimes. We built one by writing each semiprime as a smaller prime times a larger prime, and applying the same kind of prime-pair prediction to the larger factors. Its predictions match the counts to about 0.03% in the full count up to 200 billion, and to within 0.4% in samples up to $$10^{18}$$. It also shows that semiprimes pair up more and more like primes as numbers grow, but extremely slowly, and this slowness is why gap 30 needs until about $$10^{340}$$ to overtake gap 6.

**Idea.**
- Write each semiprime with its smaller prime factor first: $$n = a\cdot q$$ with $$a \le q$$.
- For $$n$$ and $$n+h$$ to both be semiprimes, with smaller factors $$a$$ and $$b$$, the cofactors $$q$$ and $$r = (aq+h)/b$$ must both be prime.
- That is a pair of linear forms, and the Bateman–Horn conjecture ([Bateman & Horn 1962](https://doi.org/10.1090/s0025-5718-1962-0148632-7)) predicts how often both are prime. Working out its constant gives the Hardy–Littlewood constant $$\mathfrak S(abh)$$ that appears in the formula below (derived for this report; see the AI use disclosure).
- Summing over $$a$$ and $$b$$ gives the expected number of pairs:

$$E(x;h) \approx \sum_{\substack{a \ne b\\ a,\,b\,\nmid\, h}} \frac{\mathfrak S(abh)}{ab}\int^{x}\frac{dn}{\ln(n/a)\,\ln(n/b)} \;+\; \sum_{a \mid h}\frac{\mathfrak S(h/a)}{a}\int^{x}\frac{dn}{\ln(n/a)\,\ln\!\big((n+h)/a\big)}$$

Here:
- $$a$$ and $$b$$ run over primes, with $$n \ge a^2$$ and $$n \ge b^2$$.
- $$\mathfrak S(m) = 2C_2\prod_{p \mid m,\ p > 2}\frac{p-1}{p-2}$$ for even $$m$$, and 0 for odd $$m$$. This is the Hardy–Littlewood constant for prime pairs at distance $$m$$, with $$C_2 = 0.6601618\ldots$$.
- The second sum covers $$a = b$$. Then $$a$$ must divide $$h$$, and $$q$$, $$q + h/a$$ are a prime pair.
- When $$a$$ and $$b$$ are both large, the constant is $$\mathfrak S(h)$$ times a factor close to 1. So semiprimes whose factors are all large pair up like primes, asymptotically. [Evans 2023](https://doi.org/10.1017/s0305004122000251) proved this on average: it holds for almost all distances $$h$$, when one prime factor of each number is restricted in size.
- The same bookkeeping gives the semiprime density, $$\rho(n) = \sum_{p \le \sqrt n} \frac{1}{p\,\ln(n/p)}$$.

**Self-checks.**
- Where the sum is split between small and large factors makes no difference.
- Averaged over all distances up to 2,000, the formula reproduces $$\rho(n)^2$$ to about 0.06%, as it must.

**Data.**
- Exact pair counts for every $$n$$ up to $$2\times10^{11}$$ (from Finding 9's run).
- Three stretches of $$10^7$$ at each of $$10^{12}$$, $$10^{14}$$, $$10^{16}$$ and $$10^{18}$$.
- Distances $$h$$ = 1, 2, 3, 4, 6, 30, 60 and 210.

**Result.** Counted pairs ÷ formula (no counts enter the formula):

| | $$h$$=1 | 2 | 3 | 4 | 6 | 30 | 60 | 210 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| every $$n$$ up to $$2\times10^{11}$$ | 0.9999 | 0.9998 | 0.9999 | 0.9998 | 0.9997 | 0.9997 | 0.9997 | 0.9997 |
| stretches at $$10^{12}$$ | 1.0013 | 1.0012 | 1.0000 | 1.0010 | 1.0007 | 1.0011 | 1.0001 | 1.0008 |
| stretches at $$10^{14}$$ | 0.9972 | 0.9995 | 1.0015 | 0.9988 | 0.9991 | 0.9978 | 0.9985 | 0.9976 |
| stretches at $$10^{16}$$ | 0.9963 | 0.9993 | 0.9993 | 0.9989 | 1.0004 | 1.0000 | 0.9994 | 0.9977 |
| stretches at $$10^{18}$$ | 0.9994 | 0.9983 | 1.0011 | 0.9985 | 0.9999 | 0.9999 | 1.0007 | 0.9972 |

*Standard errors are 0.1–0.33% for the stretches and below 0.003% for the full count.*

- Every value is within 0.4% of 1. The density formula $$\rho(n)$$ matches the counted number of semiprimes just as closely: 0.9999 up to $$2\times10^{11}$$, and 0.9995 to 1.0004 in the stretches.

**Normalized pair correlations.** $$K_h(n)$$, from the formula:

| $$h$$ | $$n = 10^9$$ | $$10^{18}$$ | $$10^{100}$$ | $$10^{300}$$ | primes (limit) |
|---|---:|---:|---:|---:|---:|
| 1 | 0.42 | 0.34 | 0.23 | 0.19 | 0 |
| 2 | 1.22 | 1.25 | 1.28 | 1.29 | 1.32 |
| 6 | 1.59 | 1.78 | 2.03 | 2.12 | 2.64 |
| 30 | 1.75 | 2.04 | 2.45 | 2.61 | 3.52 |
| 210 | 1.85 | 2.21 | 2.75 | 2.96 | 4.23 |

- **What $$K_h(n)$$ shows.** Semiprimes pair up like primes only in the limit, and very slowly. Over hundreds of powers of ten, $$K_h(n)$$ creeps toward the primes' values, because a sizeable share of semiprimes have a small factor (2 × a prime, 3 × a prime, …).
- **Odd distances** come only from pairs involving 2 × a prime, so for odd $$h$$, $$K_h(n)$$ falls slowly to 0.
- **The link to Finding 4.** The slow creep is why gap 30 needs until around $$10^{340}$$ to beat gap 6.

---

## What may be new, and limits

**Related work:**
- The work on gaps between almost primes that we found mainly asks how small these gaps can be ([Goldston et al. 2009](https://doi.org/10.1112/plms/pdn046); [Sono 2020](https://doi.org/10.2969/jmsj/74937493)).
- The studies of biases among semiprimes that we found mostly look at single numbers rather than at neighbouring pairs ([Ford & Sneed 2010](https://doi.org/10.1080/10586458.2010.10390630); [Dummit, Granville & Kisilevsky 2016](https://doi.org/10.1112/s0025579315000339)).
- The OEIS lists the gaps between semiprimes ([A065516](https://oeis.org/A065516)); we did not find their most frequent value recorded there.

**What may be new**, as far as the references here show:
- the measured and predicted numbers in Findings 1–10;
- the explicit pair formula of Finding 10, built from known ingredients (Bateman–Horn and the Hardy–Littlewood constants).

The mechanism behind all of them, divisibility by small primes, is the known one.

**Limits:**
- The models depend on assumption A2, and the pair formula on A6; both are unproven.
- Finding 4 extrapolates over hundreds of powers of ten.
- The 3-almost-prime model is off by about 0.1 percentage point.
- Exact counts reach only $$2\times10^{11}$$, so the semiprime and P₂ switches to gap 6 "up to $$x$$" remain predictions.
- Apart from Finding 9 and the pair counts of Finding 10, each size was sampled with one to three stretches of $$10^7$$.

## Reproducibility

- **Software:** Python 3.13.18, NumPy 2.5.3, pandas 3.0.5 and Matplotlib 3.11.2, plus gcc 13.3 for the C counter, on a cloud Linux machine with 2 cores.
- **Seeds:**
  - 7: positions of the pooled stretches (Findings 1 and 2), and the 400 test numbers near $$10^{12}$$;
  - 5: the 300 test numbers near $$2\times10^{11}$$;
  - 11: model simulations for Findings 5 and 6;
  - 2026: model simulations by largest prime (Findings 3 and 8);
  - 1 and 3: the 95% ranges (parametric bootstrap; Findings 1 and 2, and Finding 5).
- **Run time:**
  - the sieve takes about 0.5–5 seconds per stretch of $$10^7$$;
  - the formula-model scan took 386 seconds;
  - the Finding 5 grid took 181 seconds;
  - the full count to $$2\times10^{11}$$ took 25 minutes on 2 cores, plus 14 minutes of exact replays;
  - the recount every $$10^7$$ around the peak of gap 1's lead took 2 minutes;
  - the re-prediction with larger prime limits took about 20 minutes.

The full version of this report comes with the data behind every table, the plots and the source code of the C counter.

**Run records:** every number here was printed or written by a recorded run, which keeps its code, inputs, outputs and software versions.

## Conclusion

Across semiprimes, P₂ and 3-almost primes, the most common gap between neighbours changes as numbers grow, as it does for the primes, and divisibility by small primes accounts for nearly all of it, apart from a small miss for 3-almost primes (Finding 5). The key findings:

- **Gap 6 overtakes gap 2 as the most common gap between neighbouring semiprimes near 1.1 × 10¹⁷.**
- **For P₂, the same switch from gap 2 to gap 6 comes near 1.8 × 10¹⁷.**
- **Divisibility by small primes explains both switches: a model built only on divisibility and prime-counting formulas places them within 10% of the counted values.**
- **Gap 30 is predicted to overtake gap 6 near 10³⁴⁰ for semiprimes and 10³⁷² for P₂, give or take a couple of powers of ten.**
- **Among 3-almost primes, gap 2 overtakes gap 1 near 3.4 × 10¹⁰.**
- **Neighbouring semiprimes share a last digit only 0.2 to 0.6 times as often as random digits would, as divisibility predicts.**
- **Chen primes fall from 35% of all primes near 10⁶ to 16% near 10¹⁸, in line with the divisibility-class model.**
- **Neighbouring semiprimes avoid repeating remainders, and divisibility by small primes explains this as well.**
- **Counting every number up to 2 × 10¹¹ pins down the 3-almost-prime switch exactly: after the lead changes hands 220 times within 159,765 numbers, gap 2 stays ahead from 97,451,329,774 to the end of the count.**
- **A Hardy–Littlewood-type formula predicts how often two semiprimes sit a given distance apart, to about 0.03% in the full count to 2 × 10¹¹ and within 0.4% in samples up to 10¹⁸, and shows why gap 30 takes so long to overtake gap 6.**

## AI use disclosure

This exploration was carried out in conversation with Claude (Anthropic; model Claude Opus 5.5) on claude.ai, using the Claude Science plugin's compute tools.
- **Claude did:** wrote and ran all code, derived the pair formula of Finding 10, searched the literature, checked that each reference's DOI points to the paper named, made the figures, drafted this report, and later reran every experiment from scratch to check the numbers.
- **The author did:** chose the questions and directed the experiments.

## References

1. Bateman, P. T., Horn, R. A. (1962). A heuristic asymptotic formula concerning the distribution of prime numbers. *Mathematics of Computation* 16(79), 363–367. <https://doi.org/10.1090/s0025-5718-1962-0148632-7>
2. Chen, J. R. (1973). On the representation of a larger even integer as the sum of a prime and the product of at most two primes. *Scientia Sinica* 16, 157–176. Reprinted in Wang, Y. (ed.), *The Goldbach Conjecture*, 2nd ed., Series in Pure Mathematics 4, World Scientific (2002), 275–294. <https://doi.org/10.1142/9789812776600_0021>
3. Dummit, D., Granville, A., Kisilevsky, H. (2016). Big biases amongst products of two primes. *Mathematika* 62(2), 502–507. <https://doi.org/10.1112/s0025579315000339>
4. Evans, N. (2023). Correlations of almost primes. *Mathematical Proceedings of the Cambridge Philosophical Society* 174(2), 301–344. <https://doi.org/10.1017/s0305004122000251>
5. Ford, K., Sneed, J. (2010). Chebyshev's bias for products of two primes. *Experimental Mathematics* 19(4), 385–398. <https://doi.org/10.1080/10586458.2010.10390630>
6. Goldston, D. A., Graham, S. W., Pintz, J., Yıldırım, C. Y. (2009). Small gaps between products of two primes. *Proceedings of the London Mathematical Society* 98(3), 741–774. <https://doi.org/10.1112/plms/pdn046>
7. Goldston, D. A., Ledoan, A. H. (2011). Jumping champions and gaps between consecutive primes. *International Journal of Number Theory* 7(6), 1413–1421. <https://doi.org/10.1142/s179304211100471x>
8. Goldston, D. A., Ledoan, A. H. (2015). The jumping champion conjecture. *Mathematika* 61(3), 719–740. <https://doi.org/10.1112/S0025579315000078>
9. Hardy, G. H., Littlewood, J. E. (1923). Some problems of 'Partitio numerorum'; III: On the expression of a number as a sum of primes. *Acta Mathematica* 44, 1–70. <https://doi.org/10.1007/BF02403921>
10. Lemke Oliver, R. J., Soundararajan, K. (2016). Unexpected biases in the distribution of consecutive primes. *Proceedings of the National Academy of Sciences* 113(31), E4446–E4454. <https://doi.org/10.1073/pnas.1605366113>
11. Odlyzko, A., Rubinstein, M., Wolf, M. (1999). Jumping champions. *Experimental Mathematics* 8(2), 107–118. <https://doi.org/10.1080/10586458.1999.10504393>
12. Sono, K. (2020). Small gaps between the set of products of at most two primes. *Journal of the Mathematical Society of Japan* 72(1), 81–118. <https://doi.org/10.2969/jmsj/74937493>
13. Weisstein, E. W. (1999). *CRC Concise Encyclopedia of Mathematics*, CRC Press, entry "Jumping Champion". <https://archive.lib.msu.edu/crcmath/math/math/j/j084.htm>
14. Weisstein, E. W. (1999). *CRC Concise Encyclopedia of Mathematics*, CRC Press, entry "Prime Counting Function". <https://archive.lib.msu.edu/crcmath/math/math/p/p574.htm>
15. OEIS Foundation, The On-Line Encyclopedia of Integer Sequences, sequence A001358 (semiprimes). <https://oeis.org/A001358>
16. OEIS Foundation, The On-Line Encyclopedia of Integer Sequences, sequence A014612 (3-almost primes). <https://oeis.org/A014612>
17. OEIS Foundation, The On-Line Encyclopedia of Integer Sequences, sequence A065516 (gaps between semiprimes). <https://oeis.org/A065516>
