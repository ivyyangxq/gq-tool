# GQ Tool for Python and Jupyter

The Python distribution provides a Jupyter workbench and a Python API for fitting GQ on released panel transitions, evaluating actions under a fixed payoff and running evidence-based diagnostics. The [command and equation reference](COMMANDS.md) maps the paper's equations to the buttons, API calls and output fields used here.

## Install and run the starter example

1. From the directory containing `gq_tool-1.0.4-py3-none-any.whl`, install with Python 3.10 or later. pip resolves NumPy, SciPy, pandas, scikit-learn, the Jupyter and widget packages, and cloudpickle. The complete version requirements are in [pyproject.toml](../pyproject.toml).

   ```sh
   python3 -m venv .venv
   . .venv/bin/activate
   python -m pip install ./gq_tool-1.0.4-py3-none-any.whl
   gq-tool --check
   gq-tool --copy-example gq-starter
   ```

   On Windows, create the environment with `py -3 -m venv .venv` and activate it in PowerShell with `.venv\Scripts\Activate.ps1`. In the complete Python source directory, `python -m pip install .` also works. The distribution is named `gq-tool` and imports as `pinc_toolbox`. Install from the supplied file or source directory so pip selects this project.

2. Run `gq-tool` to open a notebook with a kernel bound to that environment. Run the launch cell with **Shift+Enter**. Jupyter prints a local URL if the browser needs to be opened manually. `--check` constructs the menus and exits.

3. Select **Use the built-in small example**. Click **1 Load data and configure columns** and **2 Confirm mappings and timeline**. Keep the observed-input mode and the example's dates, grid and discount. Select **Same action as the mapped historical actual action; optimize candidate values**, keep aliases `x` and `a`, and click **3a Confirm selected inputs and choice**. Enter `x-cost*a*a`, click **3b Confirm function form**, set `cost` to a fixed numerical parameter with value `2`, tick the confirmation checkbox and click **3c Confirm all parameters and fix reward**.

4. Click **4 Create fixed-objective session** and **Advance one period**. The example estimates from historical releases and produces a recommendation at date 0. The tested notebook controls showed `available`, recorded action `0.07` and recommendation `0.08` in separate columns.

### Python API

Save the following as `first_run.py` next to `gq-starter`, then run `python first_run.py`. It reads the copied starter CSVs and `settings.json` without launching Jupyter. The starter file uses three state nodes per action-memory group and two innovation nodes. The notebook controls use five and eight. Use fresh output names on a repeat run.

```python
import json
from pathlib import Path

import pandas as pd
from pinc_toolbox.product import prepare_panel
from pinc_toolbox.tool.persistence import (
    InstalledPanelSession, load_checkpoint, save_checkpoint,
)

starter = Path("gq-starter")
spec = json.loads((starter / "settings.json").read_text())
history = prepare_panel(
    pd.read_csv(starter / "panel.csv", float_precision="round_trip"),
    pd.read_csv(starter / "public.csv", float_precision="round_trip"),
    spec["panel_mapping"], spec["public_value"], spec["public_release"],
)
if "input_origin" in spec:
    history.attrs["input_origin"] = spec["input_origin"]
settings = spec["settings"]
settings["reward"] = {
    "expression": "x-cost*a*a",
    "inputs": {"x": "state", "a": "action"},
    "parameters": {"cost": 2},
}
session = InstalledPanelSession(history, settings)
decision = session.advance()
print({key: decision[key] for key in
       ("date", "status", "recorded_action", "recommended_action", "detection")})
session.export("gq-first-run")
save_checkpoint(session, "gq-first-run.gq")
print("Next decision:", load_checkpoint("gq-first-run.gq").next_date)
```

The wheel run returned date `0`, `available`, recorded action `0.07` and recommendation `0.07`. Both `detection.stage1` and `detection.source` were `unavailable` because no applicable evidence was supplied. The reopened checkpoint had `next_date = 1`.

### Open a copied notebook

Run `python -m notebook gq-starter/GQ_tool.ipynb` from the activated environment. If the environment is missing from the notebook's kernel list, register it with `python -m ipykernel install --user --name gq-tool --display-name "Python (GQ Tool)"` and select **Python (GQ Tool)**. Starting with `gq-tool` configures the kernel automatically.

## Bring your own released panel

| File | Example header | Meaning |
| --- | --- | --- |
| Panel | `unit,date,released,x,executed,next_x` | Unit ID, decision date, actual release date of the transition, current physical state, externally executed investment and realized successor state |
| Panel, optional | `anchor` | Previous actual action `p_t=a_{t-1}`. Supply it explicitly or construct it only from consecutive actions for the same unit. |
| Public | `publication,macro_W` | Actual publication period and public value. Include a unit key and select the unit-specific option if this is an individual proxy. |

Clear **Use the built-in small example** to supply your CSVs. Map the example roles using `gq-starter/settings.json` or inspect the complete files in [examples/starter](../examples/starter/). Each unit/date pair must be unique. Use a single clock for decisions, successor releases and public observations. A transition recorded at `t` enters the fit only after its successor is released. GQ joins the current and successor public values by their actual publication clocks. Check the displayed calendar when you use date labels.

Exports record how the inputs were loaded. A supplied CSV can contain model-generated data.

Confirm the fixed payoff form and all numerical parameters. The form can use the supplied state, public input, previous actual action and trial action. Set `learn_start < learn_end <= start <= end`, with `learn_end` exclusive for training dates, and select the query unit. Choose a feasible candidate menu on the increasing scalar action grid, a discount `β`, planning horizon `H` and historical rolling window `h`. The workbench uses a zero terminal continuation value.

GQ uses two physical coordinates `(x,w)` and a scalar action with previous-action memory. Insufficient rank, missing exact action-memory nodes or an unsupported continuation can make a recommendation unavailable. The geometric radius `eta` separately measures neighborhoods in the state-action cloud, with fixed scales ordered as `[state, w, previous_action, action]`. Leave missing actions or outcomes blank and add them as they become available.

## Compare Offline GQ and Online GQ

Let $u=(x_t,w_t,p_t)$ be the common observed decision record at date $t$. The public proxy $w_t$ comes from the observation record available at the decision. The G-step uses released transitions to estimate the mean of the physical successor $(x',w')$ around the previous actual action $p_t$. It fits the baseline $\widehat m_0$ at the anchor and the centered action response $\widehat\Gamma$ relative to it. To evaluate continuation, the Q-step uses a fitted successor law $\widehat P_t$ that adds representative joint residuals to the fitted mean and projects onto nodes. It values each trial action under the same payoff. At every successor, action memory moves to the trial action.

The paper's Offline GQ table $\widehat Q_H^{\mathrm{fix}}$ retains the initial fit. Online GQ $\widehat Q_{t,H}^{\mathrm{on}}$ uses the fit available at $t$, updated from complete transitions in the latest $h$ periods with outcomes released by that date. Compare the two action gaps at the same $u$, pair $a,a'$, reward, discount, terminal payoff, horizon $H$ and feasible and supported continuation menus.

$$
\bigl[\widehat Q_{t,H}^{\mathrm{on}}(u,a)-\widehat Q_{t,H}^{\mathrm{on}}(u,a')\bigr]
-
\bigl[\widehat Q_H^{\mathrm{fix}}(u,a)-\widehat Q_H^{\mathrm{fix}}(u,a')\bigr].
$$

The immediate payoff gap cancels. The difference measures a revision in relative continuation value. Both latent conditions and the mechanism can affect that revision. To compare both tables at the recorded inputs, use two **Online (Observed Inputs)** sessions with update rules `fixed` and `rolling`. Read `action_values` on `grid`, keeping both actions finite in both tables. The formal common-target comparison also requires that the continuation menus agree. The `Offline` UI mode initializes at the first observed state and then steps a model-generated path.

## Detect change

The Q-gap revision has no universal cutoff. Choose the observation and monitoring program and its calibration before treating a score as an alarm.

**Ordinary Python session.** See `observed_action_monitoring.released_issued_residuals` for released errors on forecasts issued for recorded actions. `calibrated_alarm` in that descriptive block is null. The applicable evidence decision appears separately in `detection.stage1` or `live_evidence.stage1`. For the finite-history route, load an **Evidence request JSON** and its **Applicability JSON**, then execute the offered reference, region and source steps. Set `operation` to `eta_monitor_certified` and provide `public_rows`, `reference`, `monitor`, `as_of` and `window_index`. Supply the finite measurement design and domain, weights, error budgets, noise bounds and admitted source alternatives. Set `application_binding` to the session `identity` and describe the actual applicability premises. [Request and workflow implementation](../src/pinc_toolbox/public_history_workflow.py)

For that route, the no-change class `C0` implies zero in every monitored moment coordinate. The implementation forms weighted mean forecast residual moments $m_j$ from released outcomes and builds coordinate radii $b_j$ from projected reference-fit error, a noise allowance and any declared arithmetic allowance. The alarm is $\mathbf 1\{\exists j:\lvert m_j\rvert>b_j\}$. Read `moments_exact` and `source_radius_exact` in the selected region and `stage1.alarm` after the `C0` check. If the region is unavailable or `C0` remains unresolved, there is no calibrated yes/no result. The user supplies and justifies the reference, selection and noise assumptions, including the moment generating function bounds used to construct the region. [Region calculation](../src/pinc_toolbox/certified_monitor.py) · [Exact no-change check](../src/pinc_toolbox/certified_source_workflow_backend.py)

**Controlled Python run.** The packaged same-reset benchmark uses an eight-date observation window and ten-period action values. It evaluates decisions 32–39 using outcomes released at 33–40. For a residual sequence $e$ and weights $v$, the energy is $(\sum v_s e_s)^2/\sum v_s^2$, with zero for a denominator at or below `1e-15`. `scalar` uses issued full productivity forecast errors with unit weights. `serial` uses issued public-coordinate errors with the preceding error as weight and zero initial weight. `paired_signed_sum` sums the high-minus-low full productivity forecast errors over eight same-reset pairs. It is available only with all 16 endpoints complete.

With accepted null banks from the matching program, the controlled alarm is

$$
\mathbf 1\{S_{\mathrm{scalar}}>\max B_{\mathrm{scalar}}\ \lor\
S_{\mathrm{serial}}>\max B_{\mathrm{serial}}\ \lor\
p_{\mathrm{paired}}\le 1/60\}.
$$

Each energy cutoff is the strict maximum of 59 accepted null scores. The paired branch uses 119 qualified null scores and the two-sided rank $p=\min\{1,2\min[(1+\#\{b\ge S\})/(B+1),(1+\#\{b\le S\})/(B+1)]\}$, with $B$ the bank size. Ties count in both tails. Missing paired evidence contributes no paired trigger. An unavailable main monitor leaves `alarm` null. To inspect the exact cutoffs and `alarm`, run the controlled test under [Python validation](#python-validation) and open `gq-controlled-cm/controlled_acquisition/LIVE_SOURCE.json` at `stage1.scores` and `stage1.thresholds`. With a trusted, locally generated acquisition directory, **Verify and attach controlled source evidence** recomputes the decision against the matching panel, fixed reward, archived measurement and registered calibration. The supplied banks belong to this protocol. [Controlled acquisition and verification](../src/pinc_toolbox/controlled_product.py)

## Diagnose the source

Let $C$ cover the diagnostic target under the actual acquisition and selection rule, including selection after an alarm. Let $S_{\mathrm{old}}$ include its implications under every admitted unchanged mechanism, including admissible latent changes. When the coverage and identification premises hold, the decision to report mechanism involvement uses

$$
\mathbf{1}\{C\cap S_{\mathrm{old}}=\varnothing\}.
$$

An overlap leaves the unchanged class compatible with the evidence. Missing coverage, incomplete releases and undecided numerical results can leave the question unavailable or unresolved.

- **Matched curvature test.** At the same full state and innovation, acquire released outcomes $x'(a)$ from three distinct supported, actually executed actions $a_L<a_M<a_H$. The contrast is $x'(a_M)-\frac{a_H-a_M}{a_H-a_L}x'(a_L)-\frac{a_M-a_L}{a_H-a_L}x'(a_H)$. For a quadratic response term $-\chi_t a^2$ it equals $\chi_t(a_M-a_L)(a_H-a_M)$. If every unchanged law has the same curvature and each endpoint error is bounded by $\epsilon$, exclusion requires an absolute discrepancy from the old contrast strictly greater than $2\epsilon$. Constant and linear terms cancel under the matched reset. Three unrelated rows in a panel do not share that reset. The controlled Python receipt reports `qualified_triples`, `violating_dates`, `arithmetic_allowance` and `source_outcome`. Its `5e-10` allowance is specific to that benchmark.
- **Finite moment-region route.** The finite-history evidence workflow tests compatibility with no change (`C0`), latent changes with an unchanged mechanism (`CL`), mechanism changes (`CM`), and their joint family (`CMIX`). The general report of mechanism involvement requires exclusion of the latent-only class and a compatible maintained explanation that allows a mechanism change. Read `status` and the router's `outcome` and tested classes in the evidence report. An ambiguous region, a compatible old class, or an inadequate joint family does not establish mechanism involvement. The code checks the supplied represented inputs and feasibility or exclusion certificates. The user establishes that the candidate family covers the scientific alternatives and that the region has valid simultaneous coverage for the acquisition.

A mechanism report can coexist with a latent change. The curvature route itself does not test the latent component. Source results do not rank the available actions.

## Repair after the alarm

1. Choose how the estimator will update. Continuous rolling estimation can continue as applicable outcomes arrive. To request a diagnosis-guided update, choose an online mode and **User chooses an update after MODEL evidence**. After a released, resolved source result bound to the session with `repair_applicable=true`, select `rolling_base_GQ` or `rolling_full_RA_GQ` and click **Accept selected update after MODEL evidence**. Activation is at the next unprocessed period. **Decline diagnosis-guided update** keeps the chosen baseline rule. Offline paths keep the initial fit.
2. Re-estimate on complete released action variation relevant to the comparisons. Base GQ updates the physical fit and Bellman values. Full RA-GQ also reconstructs the auxiliary history $\mathcal E_t$ from the root mean squared changes of fitted $\widehat\Gamma$ and $\widehat m_0$ on common support and a lagged productivity forecast error. The reconstructed errors use the recorded state and actual logged action with the information available at that vintage. Full RA requires a complete dated prefix, sufficient warmup, common supported probes and the release pattern it implements, including next-period outcomes. Delayed or missing outcomes can block full RA. The auxiliary record enters Q while physical G still uses the physical record and action. The released implementation uses a numerical approximation for auxiliary continuation.
3. Inspect the candidate and continuation support again. The solver chooses the highest finite fitted Q on its admitted feasible grid and reports refusal when it cannot form that comparison. New complete releases may bring an action back into numerical support. Older records can expire or cease to represent the current law. Check the updated masks and date-specific fit, and keep the recommendation separate from the actual action. Economic support also requires a justified controlled comparison in the current regime, with enough variation and coverage for the chosen action and continuation.

At common targets and on the same admitted menu, let $a$ be the Online GQ recommendation and $a'$ the RA-GQ recommendation. Use $e_{\eta,t}$ for a simultaneous bound on the **total** error of fitted action-value differences on the records and pairs at issue. It includes sampling error and any remaining population discrepancy from the true value gap. The paper's switch condition is $\widehat Q_t^{\mathcal E}(a')-\widehat Q_t^{\mathcal E}(a)>e_{\eta,t}$, since the true gain is at least that fitted gain minus $e_{\eta,t}$. The bound must cover the data-selected pair and the planning continuation.

For the actual action $a_t$ in the comparison set $\mathcal A_t(u)$, let $\xi_t$ bound its shortfall from the fitted maximum on that set. Then

$$
\max_{a\in\mathcal A}Q_t(a)-Q_t(a_t)
\ \le\
\bigl[\max_{a\in\mathcal A}Q_t(a)-\max_{a\in\mathcal A_t(u)}Q_t(a)\bigr]
+e_{\eta,t}+\xi_t .
$$

The bracket measures the cost of excluded feasible actions. To claim maintained recovery, establish the comparison and exclusion bounds under the current controlled law, verify execution and the fitted shortfall, and show that the budget is below the declared loss tolerance on every date of the maintenance interval. The workbench reports the fit, support, recommendation, execution record and repair activation. It leaves economic recovery unestablished.

| Paper notation | Where to look |
| --- | --- |
| $u=(x,w,p)$ and actual $a_t$ | `query_state` and `recorded_action` |
| $H$, $h$, $\beta$ | `horizon`, `window`, `discount`. Check fit vintage with `fit_as_of`. |
| $\widehat Q$ and fitted choice | `action_values` and `recommended_action` |
| $\widehat{\mathcal V}_\eta$, $\mathcal A_t(u)$ | Read geometric `eta` measurements, then the separate numerical support and finite-value masks. Economic admission requires additional evidence. |
| $\mathcal E_t$, $e_{\eta,t}$ | `auxiliary` and `auxiliary_audit`. Establish the economic comparison-error bound separately. |

## Save a run and add releases

Export to a new directory for `report.json` and `timeline.csv`, or use a `.gq` path with **Save resumable checkpoint** and **Restore checkpoint**. Load only trusted checkpoints because cloudpickle can execute code during loading. **Ingest updated CSV / new releases** uses the same mappings and unit labels with the updated full input. It can add dates and complete missing unprocessed releases. Known values cannot be revised. Ingestion clears the old source binding.

## Optional controlled ABCD

The workbench's **Execute all four ABCD paths** requires a matching controlled host and logged prefix. The four paths vary the action and public environment holds and return finite discounted payoffs and a signed interaction. A public proxy hold and an explicit evaluator latent hold intervene on different variables. The branch returns do not measure regret or attribute a source.

## Python validation

With the installed Python distribution and the complete Python source archive or tree, run the package checks from its directory. Choose a fresh output directory for the controlled test.

```sh
gq-tool --check
python tests/test_installed_launcher.py
python tests/test_installed_product.py
python tests/test_one_seed_end_to_end.py --output gq-controlled-cm
```

A clean wheel install in Python 3.13.5 on macOS passed these checks, including an actual Jupyter kernel and widget callbacks. A separate install from the unpacked Python source distribution passed `gq-tool --check`. In the controlled CM seed `3260040000`, `stage1.alarm` was `true`. The scalar score `0.00508237` exceeded its bank maximum `0.00159823`, the serial score stayed below its cutoff, and the paired rank was `1/60`. Seven qualified endpoint triples contradicted the old curvature. The run reported `model_involvement`, activated `rolling_full_RA_GQ` at date 40, and returned 24 available decisions for dates 24–47 and a two-period ABCD result. It recorded `economic_recovery: not_established`. The seed exercises acquisition, recomputation and the repair handoff under a controlled protocol. It supplies no statistical power or size estimate. [Integration test guide](ONE_SEED_TEST.md)

## License and citation

The Python source tree and wheel carry the [MIT License](../LICENSE). Cite the version you ran using [CITATION.cff](../CITATION.cff).
