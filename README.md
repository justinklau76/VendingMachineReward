# Modeling Reward and Reversal Learning

**Justin Lau | Computational Neuroscience Project**

## Overview

I developed a Python simulation to explore how an agent learns from rewards and adjusts its decisions when the environment changes. I was interested in how computational models can help explain learning, decision-making, and behavioral flexibility.

The model uses two hypothetical vending machines that provide rewards with different probabilities. The simulated agent must learn which machine is more rewarding through trial and error. Halfway through the experiment, the reward probabilities switch, requiring the agent to adapt.

## Research questions

- How does the learning rate affect how quickly an agent adjusts to changes in reward probabilities?
- How does the tendency to choose the currently preferred option affect performance before and after a reward reversal?

I expected higher learning rates to help agents adjust more quickly after the reversal. I also expected agents that favored the better-valued option more strongly to make more optimal choices, although this could make exploration more difficult.

## Model and methods

Each simulated agent begins with an estimated reward value of 0.5 for both machines. The true reward probabilities are:

| Trials | Machine A | Machine B |
|---|---:|---:|
| 1–100 | 80% | 20% |
| 101–200 | 20% | 80% |

After each choice, the agent receives a reward of 1 or no reward (0). It compares the outcome with its expected reward to calculate a **reward prediction error**:

```text
Prediction error = Actual reward − Expected reward
Updated value = Previous value + α × Prediction error
```

Only the value of the machine that was chosen is updated. The learning rate, **α (alpha)**, determines how much the agent changes its expectation after each outcome. A higher alpha places more weight on recent outcomes.

The model uses a **softmax choice rule** to convert the two estimated values into probabilities of choosing each machine. The inverse temperature, **β (beta)**, controls how strongly the agent favors the machine with the higher estimated value. Lower beta encourages more random exploration, while higher beta favors exploitation of the currently preferred option.

I compared five combinations of alpha and beta. Each setting included 200 simulated agents, and each agent completed 200 trials, for a total of 1,000 simulated runs and 200,000 choices. I measured the proportion of choices that selected the machine with the higher true reward probability before and after the reversal. The simulation uses a fixed random seed of 2027.

## Results

The following results were reproduced by executing the simulation with the original parameters and random seed.

| Alpha | Beta | Before reversal | After reversal | SD before | SD after |
|---:|---:|---:|---:|---:|---:|
| 0.05 | 4 | 78.8% | 66.0% | 4.4 pp | 5.7 pp |
| 0.20 | 4 | 85.9% | 82.4% | 4.4 pp | 5.3 pp |
| 0.60 | 4 | 86.1% | 84.9% | 5.1 pp | 6.3 pp |
| 0.20 | 1 | 63.0% | 61.6% | 5.3 pp | 5.6 pp |
| 0.20 | 10 | 95.4% | 90.6% | 2.6 pp | 4.0 pp |

Values represent the average percentage of optimal choices across agents in each 100-trial phase. SD is the standard deviation across simulated agents, expressed in percentage points (pp).

At a fixed beta of 4, the agents with higher learning rates achieved better average performance after the reversal. Agents with alpha = 0.05 adapted more slowly because their reward estimates changed less after each trial.

At a fixed alpha of 0.20, increasing beta generally improved the percentage of optimal choices in this simulation. The setting alpha = 0.20 and beta = 10 produced the highest average performance both before and after the reversal among the settings tested.

The learning curves show a temporary drop in optimal choices when the reward probabilities switch, followed by recovery as agents learn which machine is now more rewarding. The plotted curves use a trailing 15-trial moving average.

These results demonstrate how differences in learning and choice parameters can affect behavior in a controlled computational model. They do not establish that the same parameter settings are optimal for real people.

## Connection to neuroscience

Reward prediction error is a useful concept in computational neuroscience because it describes how expectations change when an outcome is better or worse than predicted. Reversal learning also provides a simple way to study behavioral flexibility, or the ability to adjust decisions when circumstances change.

This project is a simplified model of these processes. It does not simulate specific neurons or measure dopamine, and it does not use human behavioral or clinical data.

## Limitations and future work

- Only five parameter combinations and one reward schedule were tested.
- The results depend on the assumptions of the model and the simulated environment.
- The pre- and post-reversal averages do not directly measure the number of trials required to adapt.
- Future work could test additional parameter combinations, run multiple independent seeds, measure adaptation time and compare simulated behavior with real experimental data.

## How to reproduce the experiment

1. Open [Reward_learning_withdefexp.ipynb](Reward_learning_withdefexp.ipynb) in Google Colab or Jupyter.
2. Make sure NumPy and Matplotlib are installed. The verification used NumPy 2.3.5 and Matplotlib 3.10.8.
3. For a portable output folder, change the output path in the first cell to:

   ```python
   OUT = Path("results")
   OUT.mkdir(exist_ok=True)
   ```

4. Run all existing cells. They define the agent and the experiment but do not start the experiment.
5. Add and run a new final code cell:

   ```python
   experiment()
   ```

The experiment generates `results/summary.csv` and `results/learning_curves.png`. Repeating the experiment with the same seed and software environment reproduces the same summary.

## Repository files

- [Reward_learning.ipynb](Reward_learning.ipynb): the original reward-learning agent.
- [Reward_learning_withdefexp.ipynb](Reward_learning_withdefexp.ipynb): the expanded simulation that compares learning rates and choice strategies.

