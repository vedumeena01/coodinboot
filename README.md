<div align="center">

<a href="https://colab.research.google.com/drive/1GBRKPaZ2uXS3UG48mtMpiogUOEt0M3ug?usp=sharing"><picture><source media="(max-width: 640px)" srcset=".github/assets/banner-mobile.svg"><img src=".github/assets/banner.svg" width="100%" alt="Game Theory: market entry and water bidding, played out as games in Python"></picture></a>

<a href="https://colab.research.google.com/drive/1GBRKPaZ2uXS3UG48mtMpiogUOEt0M3ug?usp=sharing"><img src=".github/assets/btn-colab.svg" width="160" alt="Open in Colab"></a>
<a href="#game-1-sharing-water"><img src=".github/assets/btn-games.svg" width="160" alt="The games"></a>
<a href="Game%20Theory%20Project.pdf"><img src=".github/assets/btn-report.svg" width="160" alt="Report PDF"></a>

Two small simulations about making decisions when other people are deciding too.

<img src="https://img.shields.io/badge/Python-161F2D?style=flat-square&logo=python&logoColor=DCE9F7" height="24" alt="Python"> <img src="https://img.shields.io/badge/Jupyter-161F2D?style=flat-square&logo=jupyter&logoColor=DCE9F7" height="24" alt="Jupyter"> <img src="https://img.shields.io/badge/NumPy-161F2D?style=flat-square&logo=numpy&logoColor=DCE9F7" height="24" alt="NumPy"> <img src="https://img.shields.io/badge/Matplotlib-161F2D?style=flat-square" height="24" alt="Matplotlib">

</div>

## Game 1: sharing water

A farmer, a factory and a group of homes bid for water over three rounds. There is only enough for half of what they need, so each one tries to get enough without overpaying.

- The highest bid is served first, up to a limit per round.
- If you are short, you raise your next bid by 20%. If you got enough, you lower it by 10%.

What happened in the run saved in the notebook:

| Player | Needed | Received | Covered |
| :-- | --: | --: | --: |
| Farmer | 37 | 37 | 100% |
| Factory | 59 | 45 | 76% |
| Homes | 34 | 34 | 100% |

[Open the notebook](Resource_Allocation.ipynb)

## Game 2: enter the market or stay out

One firm owns the market. A new firm decides whether to enter, and the owner decides whether to share the market or start a price war. Each cell shows the payoffs as (new firm, owner):

| | Owner shares | Owner fights |
| :-- | :-: | :-: |
| **New firm enters** | **(1, 1)** | (−4, −3) |
| **New firm stays out** | (0, 3) | (0, 3) |

Fighting costs the owner more than sharing, so its threat of a price war isn't believable. The expected outcome is that **the new firm enters and the owner shares**.

The notebook plays 1,000 games in which both firms choose at random, then charts the results. That shows how costly it is when nobody plays strategically.

[Open the notebook](Monopoly_Competition.ipynb)

## Run it

Use the Colab button above, or run the notebooks on your computer:

```bash
git clone https://github.com/vedumeena01/coodinboot.git
cd coodinboot
pip install notebook numpy matplotlib
jupyter notebook
```

The [project report](Game%20Theory%20Project.pdf) explains the theory behind both games. See everyone who worked on it on the [contributors page](https://github.com/vedumeena01/coodinboot/graphs/contributors).

## License

Released under the [MIT License](LICENSE).

<div align="center">

<a href="https://github.com/vedumeena01"><img src=".github/assets/footer.svg" width="100%" alt="More projects by Vedprakash Meena"></a>

Built by [Vedprakash Meena](https://github.com/vedumeena01) &nbsp;·&nbsp; [Portfolio](https://vedumeena01.github.io) &nbsp;·&nbsp; [LinkedIn](https://linkedin.com/in/vedprakash-meena-58a427309)

</div>
