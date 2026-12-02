# Python command and equation reference

Start with the [installation and starter run](START_HERE.md). The CLI opens the notebook or copies its files. The session API runs the same workflow in scripts. The lower-level functions at the end work on arrays supplied by the caller.

## Terminal and notebook commands

| Command | How to use it | Result |
| --- | --- | --- |
| `gq-tool` | Run in the environment where you installed the wheel. Execute the notebook's launch cell with Shift+Enter. | Opens Jupyter with the tool's Python kernel. Keep the terminal open while using it. |
| `gq-tool --help` | Run in the same environment. | Lists the launcher options. |
| `gq-tool --check` | Run after installation or when debugging the environment. | Constructs the installed menus and prints their location. |
| `gq-tool --copy-example gq-starter` | Choose a new directory. | Writes `panel.csv`, `public.csv`, `settings.json`, a notebook and a guide. |
| `gq-tool --copy-notebook my_gq_tool.ipynb` | Choose a new file path. Open it with `python -m notebook my_gq_tool.ipynb` from the installed environment. | Copies the notebook so you can keep your own changes. |
| `python -m pinc_toolbox.tool_cli` | Use the same options if you prefer to invoke the entry point through Python. | Runs the same launcher. |
| `python -m ipykernel install --user --name gq-tool --display-name "Python (GQ Tool)"` | Run only when opening a copied notebook manually and the installed environment is missing from the kernel list. | Registers a kernel you can select in Jupyter. |

Use one launcher option per invocation. The copy commands require fresh destinations.

## Prepare, fit and run a session

The [starter script](START_HERE.md#python-api) provides the initial `history` and `settings` used below. Install the wheel before running any Python example.

| Command and import | What to pass | What comes back |
| --- | --- | --- |
| `pinc_toolbox.tool.launch_tool(show=True)` | Call in a notebook. Set `show=False` if another notebook cell will display the workbench. | A dictionary containing the UI and reward, evidence-related geometry, persistence and ABCD controls. |
| `pinc_toolbox.product.prepare_panel(panel, macro, mapping, macro_value, macro_release, macro_unit=None)` | Two pandas frames, the panel role-to-column mapping from `settings.json`, the public value and release column names, and an optional public series key. | Canonical history indexed by unit and integer period, with release dates, current inputs, actual action and successor inputs. |
| `pinc_toolbox.product.released_window(history, as_of, window, learn_start, learn_end, updating=True)` | Use the canonical history and integer dates from the same clock. Set `updating=False` for the historical fit. | The fit rows and a window receipt. Only outcomes available by that date enter the fit. |
| `pinc_toolbox.tool.persistence.InstalledPanelSession(history, settings)` | Set mode, update rule, date range, query unit, action grid, candidates and fixed payoff. Use `window` for $h$, `horizon` for $H$ and `discount` for $\beta$. | A session with `next_date` and a data and settings `identity`. |
| `session.advance()` | Call once for the next unprocessed date. | One row with `status`, `fit_as_of`, `query_state`, `action_values`, `support`, `recorded_action` and `recommended_action`. |
| `session.run()` / `session.report()` | Run advances all remaining dates. Use report to inspect without advancing. | A unified report including the timeline, the last evidence report and repair status. |
| `session.export(directory, compress=False)` | Pass a new directory. Use `compress=True` for compressed JSON and CSV. | The export directory with the report and timeline. |
| `save_checkpoint(session, path)` / `load_checkpoint(path)` | Import both from `pinc_toolbox.tool.persistence`. Save to a fresh `.gq` path and load only trusted files. | The saved path or an installed session ready to continue. |
| `session.ingest(updated_history)` | Re-run `prepare_panel` on the updated full CSVs. Keep the existing unit mappings and known rows. | An ingestion receipt. A later release or missing unprocessed successor can be added. Previously attached source evidence must be re-established against the new history. |

In the notebook, use **Advance one period**, **Run remaining periods**, **View unified report**, **Export JSON and timeline CSV**, and the checkpoint and intake controls. An unavailable decision has no recommendation. Read `fit_error`, `support`, `native` and `auxiliary_audit` for the reason. `recorded_action` always comes from the data.

## Calculate the paper's action comparison

1. **Fit $\widehat m_0$ and $\widehat\Gamma$.** Use the same history and role mapping for both fits. The observed record is $u_t=(x_t,w_t,p_t)$, with $p_t=a_{t-1}$. For a physical G fit in isolation, call `fit_physical_g` as shown below. Its baseline uses the previous actual action; its centered response uses the candidate action.
2. **Compute $\widehat Q_{t,H}(u,a)$.** Advance a session at the observed record. Read the Q values in `decision["action_values"]`. The table is a list of `{"action": ..., "q": ...}` entries. An absent or nonfinite Q is an unavailable comparison. The economic feasible set $\mathcal A(x)$ and the actions included in the calculation $\mathcal A_t(u)$ have different roles. Check the candidate settings, the numerical support masks and the maintained identification conditions before interpreting the Q values as economic comparisons.
3. **Subtract the two gaps.** Run two sessions with observed inputs and different update rules. Use the same payoff, horizon, discount, recorded state and continuation restrictions. The sign convention below is the online difference $Q(a)-Q(a')$ minus the fixed-fit difference with the same ordering.

```python
from math import isfinite
from pinc_toolbox.tool.persistence import InstalledPanelSession

fixed = InstalledPanelSession(history, {**settings, "update_policy": "fixed"})
online = InstalledPanelSession(history, {**settings, "update_policy": "rolling"})
before, after = fixed.advance(), online.advance()
assert before["date"] == after["date"]
assert before["query_state"] == after["query_state"]

def finite_values(row):
    entries = row["action_values"] or []
    return {v["action"]: v["q"] for v in entries
            if v["q"] is not None and isfinite(v["q"])}

q_fixed, q_online = finite_values(before), finite_values(after)
actions = sorted(q_fixed.keys() & q_online.keys())
if len(actions) < 2:
    print("This date has no common finite action pair.")
else:
    a, ap = actions[:2]
    revision = (q_online[a] - q_online[ap]) - (q_fixed[a] - q_fixed[ap])
    print(before["date"], a, ap, revision)
```

At the first decision the fits can agree. Advance both sessions together to compare later releases. Check that continuation menus agree before interpreting a revision as the effect of a changed transition fit. The revision by itself supplies no alarm threshold.

## Run the two diagnostic decisions

| Calculation | How to run it | Where to read it |
| --- | --- | --- |
| Issued forecast residual, realized minus predicted successor productivity | Run an observed-input session and advance past the outcome's release. The forecast was issued for the actual logged action. | `observed_action_monitoring.released_issued_residuals`. `calibrated_alarm` in this descriptive block is null. |
| First-layer moment test, whether any $\lvert m_j\rvert>b_j$ | Attach a valid finite-history request and applicability declaration. Fit its reference, build its region and test `C0` using the steps below. $m_j$ is the monitored residual moment, and $b_j$ is its corresponding error radius. | Selected `stage1.moments_exact`, `stage1.source_radius_exact` and `stage1.alarm`. A missing or undecided region gives no calibrated decision. |
| First-layer scalar and serial energy and paired signed rank | Run `python tests/test_one_seed_end_to_end.py --output gq-controlled-cm` from the source tree with the installed tool. The [detection section](START_HERE.md#detect-change) defines the weights, bank maxima and rank cutoff. | `gq-controlled-cm/controlled_acquisition/LIVE_SOURCE.json` under `stage1.scores`, `stage1.thresholds` and `stage1.alarm`. |
| Second-layer comparison, whether the covered region $C$ excludes every old mechanism in $S_{\mathrm{old}}$ | In the finite-history workflow, follow the offered tests on the no-change, latent-only, mechanism and joint classes. In the controlled example, **Verify and attach controlled source evidence** recomputes the decision from the matched acquisition. | `source_outcome`, tested classes and witness or exclusion evidence. For the controlled example, inspect `qualified_triples`, `violating_dates` and `arithmetic_allowance`. |

For your own finite-history design, use **Evidence request JSON**, **Applicability JSON**, **Load evidence request**, then **Execute selected evidence step**. The same entry points in Python are:

```python
# request and applicability come from your declared measurement design.
request["application_binding"] = session.identity
evidence = session.attach_evidence(request, applicability=applicability)
evidence = session.evidence_step("fit_reference")
# Continue only when the fitted reference is ready.
if evidence["status"] == "reference_ready":
    evidence = session.evidence_step("build_region")
print(evidence["native_snapshot"]["choices"])
```

Use an `eta_monitor_certified` request with `public_rows`, `reference`, `monitor`, `as_of` and `window_index`, and a declaration with `scope`, `premises` and the applicable `repair_applicable` flag. Bind the request to the session when constructing it from the same records. The reference and monitor specify the actual measurement weights, error and noise allowances, and maintained source classes. [Request schema and step implementation](../src/pinc_toolbox/public_history_workflow.py)

Use `session.evidence_step(action, node)` with the action and node in the returned choices. `fit_reference` fits the declared reference data. `build_region` calculates the declared region. `continue` progresses the workflow, `test` asks for the offered source-class evaluation, and `skip` leaves that evidence uncollected. `stop` pauses the workflow, `more_data` records a request for additional evidence, and `resume` continues a paused workflow. If a branch is unavailable, read its status and the applicable assumptions before continuing. A fresh request is needed for changed inputs.

## Repair and read the loss inequalities

| Mathematical step | Command and interpretation |
| --- | --- |
| Switch to the chosen rolling estimator after a released mechanism finding | In the notebook select **Accept selected update after MODEL evidence**, or call `session.decide_repair(True, method="rolling_base_GQ")` or `method="rolling_full_RA_GQ"`. Then call `advance()`. Check `repair.activation_date` and the fresh fit. The current bound source report must be resolved and applicable. Full RA-GQ also needs a dated auxiliary warmup and complete release history. |
| Keep the current update rule | Click **Decline diagnosis-guided update** or call `session.decide_repair(False)`. |
| Check the fitted gain from switching $a$ to $a'$ | Read $\widehat Q_t^{\mathcal E}(a')-\widehat Q_t^{\mathcal E}(a)$ from the RA-GQ row at their common record, date and horizon. Subtract your simultaneous total gap bound $e_{\eta,t}$. A positive lower bound implies a true gain under those premises. The tool supplies the fitted values. The user provides the bound. |
| Check the maintained-loss inequality | At each date use the actual action. On $\mathcal A_t(u)$, compute its fitted shortfall $\xi_t$ as the largest finite fitted Q minus the fitted Q of that actual action. If the actual action has no fitted value, the inequality cannot be evaluated through this comparison. To bound true regret, add $e_{\eta,t}$ and the economic loss from excluding feasible actions. Compare the total with your tolerance throughout the maintenance interval. The session reports activation and supports these inputs. It does not calculate the missing true-value and exclusion bounds. |

For the [controlled ABCD comparison](START_HERE.md#optional-controlled-abcd), use **Execute all four ABCD paths**. In Python, `pinc_toolbox.tool.abcd_v1.run_abcd(root, session, seed=..., family=..., fork=40, steps=4, mode="public_proxy_freeze")` takes a matching controlled environment and returns the four branch paths and interaction. `export_abcd(directory, request, report)` saves them in a fresh directory. The [one-seed test](ONE_SEED_TEST.md) shows a runnable fork using shipped resources.

## Public numerical API

The `pinc_toolbox` imports below are independent of Jupyter. These functions work on supplied data or tables.

| Import | Call and meaning |
| --- | --- |
| `released_physical_history` | `released_physical_history(history, as_of=t, window=h)` keeps complete released rows in the decision-date window. Give canonical `state,w,previous_action,action,next_state,next_w,path_id,period` columns and `release_period` for non-immediate releases. |
| `fit_physical_g` | `fit_physical_g(history, as_of=t, window=h, estimator="linear")` returns the fitted physical model and `diagnostics_`. Optional `estimator_params` or `config` configure an explicit estimator, and `seed` sets its random seed. |
| `SimpleGQ` | `SimpleGQ(state_features, action_features, memory_index=-1, physical_indices=None)` builds the array-level mean fit. Call `fit(states, actions, next_physical)`, or `fit_released_window(states, actions, next_physical, release_dates, as_of, window)` to use a **release-date** window. |
| `linear_physical_memory_features, scalar_action_features` | `linear_physical_memory_features(states, (0, 1), 2)` builds intercept, physical coordinates and previous-action columns for a three-column `states` array. `scalar_action_features(states, actions)` gives one action column per row. |
| `SimpleGQ.reference_motion, response, predict_physical, predict_next` | Call `model.reference_motion(states)` for $\widehat m_0$ and `model.response(states, actions)` for $\widehat\Gamma$. Their sum is `model.predict_physical(states, actions)`. `predict_next(states, actions, auxiliary_next=None)` also sets the next action memory to the candidate action. For augmented arrays pass an explicitly supplied next auxiliary array. |
| `solve_finite, solve_bellman, solve_value_iteration` | See the runnable example below. All three take rewards and a Boolean mask shaped `(states, actions)` and probabilities shaped `(states, actions, next_states)`. Finite planning takes a positive horizon and a terminal vector. The two infinite-horizon solvers take an optional tolerance and iteration limit. |
| `QResult, VResult` | Read `q`, `policy` (action indices), `residual`, `iterations` and `status`. `solve_value_iteration` also returns `values`. |
| `EnvironmentSpec, ReleasedData, DetectorConfig, validate_environment` | Construct `EnvironmentSpec(state=("x",), action="a", reward="r", next_state=("next_x",), release_date="release", decision_date="date")`, `ReleasedData(table, action_grid=(0., 1.))` and `DetectorConfig(eta=.1, fit_window=24, monitoring_window=8, q_horizon=10, q_mode="finite")`. `validate_environment(spec, data, config)` checks the schema and returns the declared configuration. It selects no alarm cutoff. |
| `diagnose_sources` | `diagnose_sources(evaluate, alarm=None, available=None, goal="full")` routes already-supported checks. The callback receives `C0`, `CL`, `CM` or `CMIX` and returns a status plus the actual evidence description for compatible or excluded results. Use `goal="model_required"` to focus on mechanism involvement. |
| `IdentificationError, SupportError, MDPTableError, AdapterError` | Catch the corresponding exception when a supplied design cannot identify the fit, a required point lacks support, the MDP arrays are invalid, or the environment declaration is inconsistent. |

Using the `history` prepared from the starter CSVs, you can inspect the G-step decomposition before building a Bellman table.

```python
import numpy as np
from pinc_toolbox import (
    SimpleGQ, fit_physical_g, linear_physical_memory_features,
    released_physical_history, scalar_action_features,
)

training = released_physical_history(history, as_of=0, window=24)
physical = fit_physical_g(history, as_of=0, window=24)
print(physical.diagnostics_["training_first_period"])

states = training[["state", "w", "previous_action"]].to_numpy()
actions = training["action"].to_numpy()
successors = training[["next_state", "next_w"]].to_numpy()
mean_fit = SimpleGQ(
    lambda u: linear_physical_memory_features(u, (0, 1), 2),
    scalar_action_features,
    memory_index=2,
    physical_indices=(0, 1),
).fit(states, actions, successors)
u, a = states[:4], actions[:4]
baseline = mean_fit.reference_motion(u)
response = mean_fit.response(u, a)
np.testing.assert_allclose(mean_fit.predict_physical(u, a), baseline + response)
np.testing.assert_allclose(mean_fit.response(u, u[:, 2]), 0)
np.testing.assert_allclose(mean_fit.predict_next(u, a)[:, 2], a)
```

The array example uses a simple linear dictionary to illustrate $\widehat m_0+\widehat\Gamma$. For the workbench's physical fit use `fit_physical_g` or advance the session.

For a one-state table with two feasible actions and deterministic self-transitions, the finite-horizon Bellman calculation is directly executable.

```python
import numpy as np
from pinc_toolbox import solve_bellman, solve_finite, solve_value_iteration

rewards = [[1., 2.]]
transitions = [[[1.], [1.]]]
mask = [[True, True]]
finite = solve_finite(rewards, transitions, mask, beta=.5, horizon=2, terminal=[0.])
q = solve_bellman(rewards, transitions, mask, beta=.5)
v = solve_value_iteration(rewards, transitions, mask, beta=.5)
np.testing.assert_allclose(finite.q, [[2., 3.]])
np.testing.assert_allclose(q.q, [[3., 4.]])
np.testing.assert_allclose(v.q, q.q)
assert finite.policy[0] == q.policy[0] == v.policy[0] == 1
```

The table solvers accept $0\le\beta<1$. Set unsupported entries to false in the mask, and leave at least one supported action in every state. Each supported transition row must sum to one. If an infinite-horizon result reports `nonconverged`, inspect its residual before using it.
