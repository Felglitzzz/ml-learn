# Neural networks, hands-on

You can read a function, follow a loop and debug a failing test. How do you build a function when you have examples of the right answers but don't know the rule?

Start with [a fare estimator that fails its first test](00-vocabulary-and-mindset.ipynb). You'll follow the same example from a €7 prediction to a training loop, then build a small neural network and call it from an app-style function. No prior calculus or ML experience needed.

## A developer's guide to the examples

| In your code | In ML | What to check |
|---|---|---|
| A value from a request | Feature | Did the right value reach the right argument? |
| A setting learned from examples | Parameter | Does it change during training and stay fixed during prediction? |
| Expected result | Target | Is it paired with the right input? |
| A score for the mismatch | Loss | Does a closer prediction get a smaller score? |
| Calling the trained function | Inference | Can you predict without seeing the target? |

## How to study

Open one notebook at a time. Run cells from the top with **Shift + Enter** or use the play button in Colab. Each lesson starts fresh. If you rerun cells out of order, old values can stick around. Restart the kernel and run from the top to reproduce a result. After changing a number, rerun the cells that depend on it. Restore the original number before moving on.

Pause at each question and predict an answer. After running the code, explain one row of output aloud. At the end, try **Check yourself** before opening the worked answers. Each lesson ends with a **Short version** for review.

- **00–03** · Make a prediction and measure the mistake.
- **04–06** · Use the mistake to adjust a price. If the calculus feels unfamiliar, focus on what changes when the price goes up by one cent.
- **07–08** · Follow one weight through a network. Trace the upper path first.
- **09–10** · Train on four examples and compare your results with PyTorch.

| Lesson | You learn | On your phone |
|---|---|---|
| [00 Vocabulary and mindset](00-vocabulary-and-mindset.ipynb) | the whole picture and the words | [Open in Colab](https://colab.research.google.com/github/Felglitzzz/ml-learn/blob/main/nn-hands-on/00-vocabulary-and-mindset.ipynb) |
| [01 One neuron](01-one-neuron.ipynb) | weight and bias | [Open in Colab](https://colab.research.google.com/github/Felglitzzz/ml-learn/blob/main/nn-hands-on/01-one-neuron.ipynb) |
| [02 Activation functions](02-activation-functions.ipynb) | why the bend matters | [Open in Colab](https://colab.research.google.com/github/Felglitzzz/ml-learn/blob/main/nn-hands-on/02-activation-functions.ipynb) |
| [03 Loss](03-loss.ipynb) | measuring how wrong | [Open in Colab](https://colab.research.google.com/github/Felglitzzz/ml-learn/blob/main/nn-hands-on/03-loss.ipynb) |
| [04 Derivatives](04-derivatives.ipynb) | slope and nudging | [Open in Colab](https://colab.research.google.com/github/Felglitzzz/ml-learn/blob/main/nn-hands-on/04-derivatives.ipynb) |
| [05 Partial derivatives](05-partial-derivatives.ipynb) | one knob at a time | [Open in Colab](https://colab.research.google.com/github/Felglitzzz/ml-learn/blob/main/nn-hands-on/05-partial-derivatives.ipynb) |
| [06 Gradient descent](06-gradient-descent.ipynb) | how learning happens | [Open in Colab](https://colab.research.google.com/github/Felglitzzz/ml-learn/blob/main/nn-hands-on/06-gradient-descent.ipynb) |
| [07 Chain rule](07-chain-rule.ipynb) | slopes through many steps | [Open in Colab](https://colab.research.google.com/github/Felglitzzz/ml-learn/blob/main/nn-hands-on/07-chain-rule.ipynb) |
| [08 Backpropagation](08-backpropagation.ipynb) | every slope in a network | [Open in Colab](https://colab.research.google.com/github/Felglitzzz/ml-learn/blob/main/nn-hands-on/08-backpropagation.ipynb) |
| [09 Train it](09-train-it.ipynb) | your network learns XOR | [Open in Colab](https://colab.research.google.com/github/Felglitzzz/ml-learn/blob/main/nn-hands-on/09-train-it.ipynb) |
| [10 PyTorch](10-pytorch.ipynb) | the same thing with a library | [Open in Colab](https://colab.research.google.com/github/Felglitzzz/ml-learn/blob/main/nn-hands-on/10-pytorch.ipynb) |

## Run locally

From the repository root, install the packages in your Python environment with `python -m pip install -r requirements.txt`. Open a notebook in a Jupyter editor and select that environment as the kernel. The sliders in lesson 01 are optional.
