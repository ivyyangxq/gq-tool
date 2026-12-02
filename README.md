# GQ Toolbox

GQ Toolbox helps detect regime changes in dynamic economic models, especially changes in transition laws. It uses online learning to help restore control performance impaired by these changes.

The toolbox accompanies [*Prediction Is Not Control*](https://xueqingyang.com/research/#prediction-is-not-control), by Noah Williams and Ivy X. Yang.

## Install and open

Use Python 3.10 or later. Download `gq_tool-1.0.3-py3-none-any.whl` from the [v1.0.3 release](https://github.com/ivyyangxq/gq-tool/releases/tag/v1.0.3). From the download directory, run:

```sh
python -m venv .venv
# macOS / Linux
source .venv/bin/activate
# Windows: .venv\Scripts\activate
python -m pip install ./gq_tool-1.0.3-py3-none-any.whl
gq-tool --check
gq-tool
```

`gq-tool` opens the workbench in Jupyter Notebook. Run the launch cell with Shift+Enter and keep the terminal open while using it. Installation resolves the declared Python dependencies; the package includes the notebook and examples.

## Run the built-in example

1. Keep **Use the built-in small example** selected.
2. Click **1 Load data and configure columns**, then **2 Confirm mappings and timeline**.
3. Select **Same action as the mapped historical actual action; optimize candidate values** and confirm the inputs with **3a**. Enter `x-cost*a*a` and confirm the form with **3b**. Set `cost` to a fixed value of `2`, tick the confirmation checkbox and click **3c Confirm all parameters and fix reward**.
4. Click **4 Create fixed-objective session**, then **Advance one period** or **Run remaining periods**.
5. Inspect the recommendations and released outcomes in **View unified report**, or save them with **Export JSON and timeline CSV**.

To keep your own starter folder:

```sh
gq-tool --copy-example gq-starter
python -m notebook gq-starter/GQ_tool.ipynb
```

## Use your own model and data

Import the panel CSV and any public-input CSV. Map the state variables, actual actions, previous actual actions, next-period states and outcome-release dates. Specify the payoff, its parameters, feasible actions, discount factor and planning horizon. The [Python and Jupyter guide](https://github.com/ivyyangxq/gq-tool/blob/main/docs/START_HERE.md) explains the data format and the steps for change detection, source diagnosis and online repair, including their observation and calibration requirements.

The [command and equation reference](https://github.com/ivyyangxq/gq-tool/blob/main/docs/COMMANDS.md) connects the paper's calculations to the buttons, Python calls and output fields.

## Methods and bandit comparison diagrams

[Download the three-page PDF](https://github.com/ivyyangxq/gq-tool/releases/download/v1.0.3/GQ_toolbox_methods_and_bandits.pdf) or [view it in the repository](https://github.com/ivyyangxq/gq-tool/blob/main/docs/figures/GQ_toolbox_methods_and_bandits.pdf).

The diagrams explain G-VFI, Offline GQ and Online GQ, followed by the four paired bandit comparisons: the main path, fixed action, fixed latent state and both fixed. They show what each comparison holds common and what it measures. The PDF distinguishes a structural simulator's latent-state intervention from holding an observed public proxy fixed.

## Documentation

- [Installation](https://github.com/ivyyangxq/gq-tool/blob/main/docs/INSTALL.md)
- [Python and Jupyter guide](https://github.com/ivyyangxq/gq-tool/blob/main/docs/START_HERE.md)
- [Command and equation reference](https://github.com/ivyyangxq/gq-tool/blob/main/docs/COMMANDS.md)
- [One-seed integration example](https://github.com/ivyyangxq/gq-tool/blob/main/docs/ONE_SEED_TEST.md)

## License and citation

The source and wheel use the [MIT License](https://github.com/ivyyangxq/gq-tool/blob/main/LICENSE). Cite the software version you ran using [CITATION.cff](https://github.com/ivyyangxq/gq-tool/blob/main/CITATION.cff).
