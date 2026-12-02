# PINC GQ Tool

GQ Tool accompanies *Prediction Is Not Control*. It fits a physical transition from released panel data and compares policy actions under a fixed payoff. It also provides procedures for calibrated change detection, source diagnosis and post-alarm repair.

## Install Python 1.0.3

Use Python 3.10 or later. Download `gq_tool-1.0.3-py3-none-any.whl` from the [v1.0.3 release](https://github.com/ivyyangxq/gq-tool/releases/tag/v1.0.3). From the download directory, run:

```sh
python -m venv .venv
. .venv/bin/activate
python -m pip install ./gq_tool-1.0.3-py3-none-any.whl
gq-tool --check
gq-tool
```

The [Python and Jupyter guide](docs/START_HERE.md) covers Windows setup, the built-in example, CSV mapping, both diagnostic decisions and the repair workflow. The [command and equation reference](docs/COMMANDS.md) shows which command runs each calculation, what it takes and where the result appears. The release also includes `gq_tool-1.0.3.tar.gz` for source installs.

## License and citation

The source and wheel carry the [MIT License](LICENSE). Cite the software version you ran using [CITATION.cff](CITATION.cff).
