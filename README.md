<a id="readme-top"></a>

[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]

<br />
<div align="center">
  <h3 align="center">Spotify Genre Trend Classification (RNN Lab)</h3>

  <p align="center">
    Classifying music genres from yearly feature trends (2009–2025) on Spotify Global Music data using SimpleRNN, LSTM, and GRU in PyTorch.
    <br />
    <a href="https://github.com/khgngx/Spotify-Lab--RNN"><strong>Explore the docs »</strong></a>
    <br />
    <br />
    <a href="https://github.com/khgngx/Spotify-Lab--RNN/issues/new?labels=bug">Report Bug</a>
    &middot;
    <a href="https://github.com/khgngx/Spotify-Lab--RNN/issues/new?labels=enhancement">Request Feature</a>
  </p>
</div>

<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#built-with">Built With</a></li>
        <li><a href="#methodology">Methodology</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation</a></li>
      </ul>
    </li>
    <li><a href="#usage">Usage</a></li>
    <li><a href="#results">Results</a></li>
    <li><a href="#roadmap">Roadmap</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
    <li><a href="#collaborators">Collaborators</a></li>
    <li><a href="#acknowledgments">Acknowledgments</a></li>
  </ol>
</details>

## About The Project

**Spotify Genre Trend Classification** explores sequence modeling on tabular-temporal music data (`Spotify Global Music 2009–2025`). For each genre, yearly averages of track features (popularity, duration, explicit ratio) are aggregated into `(17 years, 3 features)` sequences, sliced with a sliding window, and classified into one of 6 genres.

### Methodology

1. **EDA:** Inspect genre distributions, missing years, and feature trends across 2009–2025.
2. **Artist-Grouped Split:** Data is split by `artist_name` *before* sequence construction to prevent data leakage between train and test windows.
3. **Sequence Construction (`make_series`):** Subsamples tracks per genre, computes yearly means, interpolates missing years into `(17, 3)` matrices, and applies a sliding window (`stride=1`).
4. **Model Architectures:** Shared backbone across `SimpleRNN`, `LSTM`, and `GRU`: recurrent layer (`hidden_size=32`) → final hidden state → `Dropout(0.2)` → `Dense(16, ReLU)` → `Dense(n_classes)` trained with `CrossEntropyLoss`.

<p align="right"><a href="#readme-top"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/top-dark.svg"><img src=".github/assets/top-light.svg" width="26" height="26" alt="Back to top"></picture></a></p>

### Built With

* [![Python][Python-shield]][Python-url]
* [![PyTorch][PyTorch-shield]][PyTorch-url]
* [![Pandas][Pandas-shield]][Pandas-url]
* [![NumPy][NumPy-shield]][NumPy-url]
* [![scikit-learn][Sklearn-shield]][Sklearn-url]
* [![Jupyter][Jupyter-shield]][Jupyter-url]

<p align="right"><a href="#readme-top"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/top-dark.svg"><img src=".github/assets/top-light.svg" width="26" height="26" alt="Back to top"></picture></a></p>

## Getting Started

### Prerequisites

* Python 3.10+
* Jupyter Notebook / JupyterLab (or VS Code Jupyter extension)

### Installation

1. Clone the repository
   ```sh
   git clone https://github.com/khgngx/Spotify-Lab--RNN.git
   cd Spotify-Lab--RNN
   ```
2. Create a virtual environment and install dependencies
   ```sh
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```

<p align="right"><a href="#readme-top"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/top-dark.svg"><img src=".github/assets/top-light.svg" width="26" height="26" alt="Back to top"></picture></a></p>

## Usage

Open and run `rnn_spotify_genre_trend.ipynb` in Jupyter or VS Code:

```sh
jupyter notebook rnn_spotify_genre_trend.ipynb
```

<p align="right"><a href="#readme-top"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/top-dark.svg"><img src=".github/assets/top-light.svg" width="26" height="26" alt="Back to top"></picture></a></p>

## Results

Test-set accuracy across 6 genres (random chance baseline = 16.7%):

| Model | Test Accuracy |
|---|---|
| **GRU** | **0.483** |
| SimpleRNN | 0.423 |
| LSTM | 0.423 |
| Logistic Regression (flattened sequence) | 0.381 |
| Majority-class baseline | 0.167 |

All three recurrent models outperform the flattened Logistic Regression baseline, with **GRU** achieving the highest accuracy.

<p align="right"><a href="#readme-top"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/top-dark.svg"><img src=".github/assets/top-light.svg" width="26" height="26" alt="Back to top"></picture></a></p>

## Roadmap

- [x] Exploratory Data Analysis & artist-grouped train/test split
- [x] Sliding-window yearly sequence generator
- [x] SimpleRNN, LSTM, GRU & Logistic Regression comparison
- [ ] Experiment with bidirectional layers and additional audio features

See the [open issues](https://github.com/khgngx/Spotify-Lab--RNN/issues) for a full list of proposed features and known issues.

<p align="right"><a href="#readme-top"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/top-dark.svg"><img src=".github/assets/top-light.svg" width="26" height="26" alt="Back to top"></picture></a></p>

## Contributing

Contributions are welcome!

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request


<p align="right"><a href="#readme-top"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/top-dark.svg"><img src=".github/assets/top-light.svg" width="26" height="26" alt="Back to top"></picture></a></p>

## License

No explicit license file is currently included in this repository. Contact the author for usage permissions.

<p align="right"><a href="#readme-top"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/top-dark.svg"><img src=".github/assets/top-light.svg" width="26" height="26" alt="Back to top"></picture></a></p>

## Contact

Nguyen Van Khang - [@khgngx](https://github.com/khgngx)

Project Link: [https://github.com/khgngx/Spotify-Lab--RNN](https://github.com/khgngx/Spotify-Lab--RNN)

<p align="right"><a href="#readme-top"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/top-dark.svg"><img src=".github/assets/top-light.svg" width="26" height="26" alt="Back to top"></picture></a></p>

## Collaborators

<p>
  <a href="https://github.com/khgngx"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/khgngx-dark.png"><img src=".github/assets/khgngx-light.png" width="140" alt="Khang (@khgngx)"></picture></a>&nbsp;&nbsp;&nbsp;<a href="https://antigravity.google/"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/anti-dark.png"><img src=".github/assets/anti-light.png" width="140" alt="Anti (Antigravity)"></picture></a>&nbsp;&nbsp;&nbsp;<a href="https://claude.ai/"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/claude-dark.png"><img src=".github/assets/claude-light.png" width="140" alt="Claude (Claude Code)"></picture></a>
</p>

<p align="right"><a href="#readme-top"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/top-dark.svg"><img src=".github/assets/top-light.svg" width="26" height="26" alt="Back to top"></picture></a></p>

## Acknowledgments

* [PyTorch](https://pytorch.org/)
* [Best-README-Template](https://github.com/othneildrew/Best-README-Template)

<p align="right"><a href="#readme-top"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/top-dark.svg"><img src=".github/assets/top-light.svg" width="26" height="26" alt="Back to top"></picture></a></p>

[forks-shield]: https://img.shields.io/github/forks/khgngx/Spotify-Lab--RNN.svg?style=for-the-badge
[forks-url]: https://github.com/khgngx/Spotify-Lab--RNN/network/members
[stars-shield]: https://img.shields.io/github/stars/khgngx/Spotify-Lab--RNN.svg?style=for-the-badge
[stars-url]: https://github.com/khgngx/Spotify-Lab--RNN/stargazers
[issues-shield]: https://img.shields.io/github/issues/khgngx/Spotify-Lab--RNN.svg?style=for-the-badge
[issues-url]: https://github.com/khgngx/Spotify-Lab--RNN/issues
[Python-shield]: https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white
[Python-url]: https://www.python.org/
[PyTorch-shield]: https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white
[PyTorch-url]: https://pytorch.org/
[Pandas-shield]: https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white
[Pandas-url]: https://pandas.pydata.org/
[NumPy-shield]: https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white
[NumPy-url]: https://numpy.org/
[Sklearn-shield]: https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white
[Sklearn-url]: https://scikit-learn.org/
[Jupyter-shield]: https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white
[Jupyter-url]: https://jupyter.org/
