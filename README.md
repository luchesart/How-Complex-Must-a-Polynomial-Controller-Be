# How Complex Must a Polynomial Controller Be? A Sharp Doubly Logarithmic Degree Threshold for a Growing Arithmetic System

**Latchezar Tomov** · New Bulgarian University, Sofia

[Lean proofs](PrimeGain_Lean.zip) · [Interactive Lean project](PrimeGain_Live.zip) · [27 standalone checks](PrimeGain_Checks.zip)

How much does the complexity of a controller depend on which observations we compare? Start with the even number 16. It has two representations as a sum of primes, 3 + 13 and 5 + 11. Call this row 8 because 16 = 2 × 8. Count how many of the four primes occur in each neighbouring row, then add the counts.

Open the GitHub Pages site for this repository or extract the site files and open `index.html`. Choose **Row comparison** with `X = 5` and `i = 8`. The table shows two ways to choose the neighbours.

| Which rows count? | Shared primes counted across rows | Leading gain for $t = i/X$ |
| --- | ---: | --- |
| All earlier rows from 3 to 7 | 1 + 2 + 2 + 1 + 2 = 8 | $2t$ |
| The other composite indices in the block from 5 to 9, namely 6 and 9 | 1 + 3 = 4 | $8 - 2t - 2/t$ |

As the block length $X$ grows, a linear controller achieves excess energy $O(1/X)$ in the first model. A constant falls short. In the block model, approximating the term $-2/t$ forces the minimum degree for the same accuracy to grow as

$$
d = \frac{\log\log X}{\log(3+2\sqrt 2)} + O(1).
$$

**Proposition 16** compares the two degree thresholds. The controller adjusts the gain assigned to each row. It cannot create a missing representation. The error target concerns the excess above the fixed contribution of all missing rows.

## Which comparison gives the lower excess?

**Corollary 17** considers the best excess energy achievable in each model for the same degree. Divide the one-sided minimum by the block minimum. For each fixed degree, the denominator is positive for all sufficiently large blocks.

| Allowed gain | Asymptotic ratio | Smaller excess for large blocks |
| --- | --- | --- |
| Constant | Between 3.5553617 and 3.5553618 in the limit | Fixed block |
| Polynomial of any fixed degree $d \ge 1$ | Tends to zero at rate $O(1/\log^2 X)$ | Earlier rows |

At $X=5$ the ratio is already $1786/1717>1$ for constants and $9/25<1$ for lines. All four minima are derived in `PrimeGain/ReversalFive.lean`. In the first Bulgarian experiment, switch the gain from **Константа** to **Права** to compare these values.

A fixed rational law also meets the block target. The function $(-2t^2+8t-2)/t$ agrees with the leading profile throughout $[1,2]$. Its denominator is strictly positive there. This is a sufficient form for the block. The degree threshold above applies to polynomials.

To inspect the proof, open **Corollary 17** in the proof map. In **Live Lean**, select **Corollary 17** and change the input of `#eval gain` from `3/2` to `7/4`. The output changes from 11/3 to 47/14.

## Explore the proof

* **Proof map** connects 17 numbered results and a worked example. Choose a node to see the argument, its dependencies, the relevant section of the paper and the corresponding Lean declarations.
* **Live Lean** lets you edit a check before opening it online. In the web editor, read **All Messages** to see evaluations and diagnostics. The online service requires a network connection and may use a different Mathlib version.
* **Примери на български** opens nine guided experiments in Bulgarian. The first one lets you compare the two gain profiles at a chosen position. In the next two, change the target row and the constant gain to see where the two overlap counts and the limiting constant $1/27$ come from.
* **Numerical lab** lets you fit a polynomial and inspect individual rows. **Blocks & tails** provides reference calculations. **Lean index** locates individual declarations.

## Verify the results locally

Both project downloads use Lean 4.19.0 and the same pinned Mathlib revision. Choose one project and extract it.

| Download | Directory | Contents |
| --- | --- | --- |
| [PrimeGain](PrimeGain_Lean.zip) | `PrimeGain/` | Complete proofs, declaration index and axiom checks |
| [PrimeGain Live](PrimeGain_Live.zip) | `PrimeGainLive/` | The same proofs plus `StartHere.lean`, nine experiments and editor configuration |
| [Standalone checks](PrimeGain_Checks.zip) | `checks/` | 19 proof steps and experiments, plus eight checks using rounded reference data |

With elan installed, run the following commands in the directory containing `lakefile.toml`. The initial build downloads dependencies and the Mathlib cache.

```sh
lake exe cache get
lake build PrimeGain
lake env lean Audit.lean
```

For the comparison, open `PrimeGain/Reversal.lean` and look for `loss_order_reversal`. The numerical enclosure is in `PrimeGain/ReversalBounds.lean` and the fixed rational gain in `PrimeGain/RationalGain.lean`. For the combined degree theorem, open `PrimeGain/PastComparison.lean` and look for `past_and_block_thresholds`. In PrimeGain Live you can also run `lake env lean StartHere.lean`.

To verify individual examples, copy the extracted `checks/` folder next to `lakefile.toml` and run

```sh
lake env lean checks/Reversal.lean
lake env lean checks/PastRows.lean
lake env lean checks/PastVariance.lean
```

The standalone checks isolate particular steps and state the hypotheses they use. The full project supplies the arithmetic proofs and includes the attribution and licence files for third-party sources.

## Publish the companion site

Extract the outer archive. Place all eight files, including `.nojekyll`, in the repository root. Keep the three ZIP downloads intact. Under **Settings → Pages**, choose **Deploy from a branch**, select the branch containing the files and **/(root)**, then save. All local links work from a project subdirectory.

The preprint is distributed separately through Zenodo. After publication, paste its public Zenodo record URL or DOI between the quotation marks in `zenodo.js`. An empty value hides the preprint link on both pages.
