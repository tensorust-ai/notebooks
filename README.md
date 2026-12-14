# Tensorust notebooks

Runnable data notebooks on public Tensorust datasets and free feeds. Each one loads its data, does the analysis, draws the charts and ends with the conclusions. Open any of them in Colab and run all cells: no keys and no setup needed.

| Notebook | What it answers | Colab | Kaggle |
|---|---|---|---|
| [LLM API price trends and the cheapest host](llm-api-price-trends-cheapest-host.ipynb) | How LLM API prices moved by tier, the cheapest models per tier, and how much the host choice saves on the same open model | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tensorust-ai/notebooks/blob/main/llm-api-price-trends-cheapest-host.ipynb) | [Kaggle](https://www.kaggle.com/code/tensorust/llm-api-price-trends-cheapest-host) |
| [Screening a vendor list against US restricted-party lists](screen-vendor-list-us-restricted-parties.ipynb) | Which vendors match Section 1260H, Section 889, the FCC Covered List, UFLPA and BIOSECURE, and why plain name lookups miss them | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tensorust-ai/notebooks/blob/main/screen-vendor-list-us-restricted-parties.ipynb) | [Kaggle](https://www.kaggle.com/code/tensorust/screen-vendor-list-us-restricted-parties) |
| [US data-center power: pipeline and slippage](us-data-center-power-pipeline-signals.ipynb) | Where new generation near data-center sites is planned, and where online dates slip | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tensorust-ai/notebooks/blob/main/us-data-center-power-pipeline-signals.ipynb) | [Kaggle](https://www.kaggle.com/code/tensorust/us-data-center-power-pipeline-signals) |
| [Every current FAA TFR, mapped](faa-tfr-map-current-flight-restrictions.ipynb) | Active Temporary Flight Restrictions on a map, by type, altitude and duration, with a point-in-TFR check | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tensorust-ai/notebooks/blob/main/faa-tfr-map-current-flight-restrictions.ipynb) | [Kaggle](https://www.kaggle.com/code/tensorust/faa-tfr-map-current-flight-restrictions) |
| [Hospital financial distress signals](hospital-financial-distress-signals.ipynb) | Where hospitals carry multi-year losses and distress flags, from Medicare cost reports | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tensorust-ai/notebooks/blob/main/hospital-financial-distress-signals.ipynb) | [Kaggle](https://www.kaggle.com/code/tensorust/hospital-financial-distress-signals) |

## Data

The notebooks read the public datasets on [Hugging Face](https://huggingface.co/tensorust) and [Kaggle](https://www.kaggle.com/tensorust) (on Kaggle they read the attached copy), and the TFR notebook reads the hourly FAA TFR GeoJSON feed. The dataset previews are public summaries; each notebook ends with where to get the full or live data.

## Python SDK

```sh
pip install tensorust
```

[tensorust on PyPI](https://pypi.org/project/tensorust/): restricted-party screening, LLM prices, UAS airspace and more.

## Licence

Notebook code: MIT. Data: see each dataset's card.
