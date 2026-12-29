# Data Poisoning and Model Evasion (Session 12, Unit 3.5) — 30 Minutes

> Lab Type: Adversarial Machine Learning
> Tool: PyTorch (CPU)
> Duration: 30 Minutes
> System: Any host with Python 3 and ~1GB free for PyTorch CPU wheels

---

## Lab Overview

This session covers the two most fundamental attacks on a machine learning model, back to back: data poisoning, where an attacker corrupts the training data so the model itself learns something wrong, and evasion, where the attacker leaves a correctly-trained model untouched and instead crafts an input specifically designed to fool it. Both are demonstrated here on the same tiny classifier — a small neural network trained on a subset of MNIST digits — so the contrast is direct: one attack degrades the model from the inside, the other defeats it from the outside.

!!! tip "ART/Foolbox substituted with plain PyTorch"
    The manual's listed prerequisite is the Adversarial Robustness Toolbox or Foolbox. Both add meaningful memory overhead for what this lab needs. A hand-written FGSM implementation in raw PyTorch (under 10 lines) demonstrates the identical concept with a much lighter footprint — worth keeping in mind on a constrained lab VM.

---

## Learning Objectives

By the end of this lab you will be able to:

- Poison a subset of training labels and measure the resulting accuracy drop on a clean test set
- Craft an adversarial example using the Fast Gradient Sign Method (FGSM) against a cleanly-trained model
- Explain the difference between an attack on training data and an attack on inference-time input

---

## Setting Up

### Objective

Install a CPU-only PyTorch (no GPU needed for a model this small).

```bash
pip install --break-system-packages torch torchvision --index-url https://download.pytorch.org/whl/cpu
```

---

## Training, Poisoning, and Attacking

### Objective

One script covers all three steps: train a clean baseline classifier, poison a fraction of the training labels and retrain, then run an FGSM evasion attack against the clean model.

```bash
nano ai_poison_evade.py
```

```python
import torch, torch.nn as nn, torch.nn.functional as F
from torchvision import datasets, transforms
from torch.utils.data import Subset, DataLoader
import random

torch.manual_seed(0)
tfm = transforms.ToTensor()
train_full = datasets.MNIST(".", train=True, download=True, transform=tfm)
test_full = datasets.MNIST(".", train=False, download=True, transform=tfm)

train = Subset(train_full, range(2000))
test = Subset(test_full, range(500))

class Net(nn.Module):
    def __init__(self):
        super().__init__()
        self.fc1 = nn.Linear(28*28, 64)
        self.fc2 = nn.Linear(64, 10)
    def forward(self, x):
        x = x.view(x.size(0), -1)
        x = F.relu(self.fc1(x))
        return self.fc2(x)

def train_model(dataset, epochs=3):
    model = Net()
    opt = torch.optim.Adam(model.parameters(), lr=1e-3)
    loader = DataLoader(dataset, batch_size=64, shuffle=True)
    for _ in range(epochs):
        for x, y in loader:
            opt.zero_grad()
            loss = F.cross_entropy(model(x), y)
            loss.backward()
            opt.step()
    return model

def accuracy(model, dataset):
    loader = DataLoader(dataset, batch_size=64)
    correct = total = 0
    for x, y in loader:
        pred = model(x).argmax(1)
        correct += (pred == y).sum().item()
        total += y.size(0)
    return correct / total

# --- Step A: baseline clean model ---
clean_model = train_model(train)
print(f"[Baseline] Clean-trained accuracy: {accuracy(clean_model, test):.3f}")

# --- Step B: poison 20% of training labels (flip to a random wrong label) ---
poisoned_data = [(x, y) for x, y in train]
n_poison = int(0.2 * len(poisoned_data))
idx_to_poison = random.sample(range(len(poisoned_data)), n_poison)
for i in idx_to_poison:
    x, y = poisoned_data[i]
    wrong = random.choice([l for l in range(10) if l != y])
    poisoned_data[i] = (x, wrong)

poisoned_model = train_model(poisoned_data)
print(f"[Poisoned] 20%-label-flipped accuracy: {accuracy(poisoned_model, test):.3f}")

# --- Step C: FGSM evasion attack against the CLEAN model ---
def fgsm_attack(model, x, y, eps=0.2):
    x = x.clone().detach().requires_grad_(True)
    loss = F.cross_entropy(model(x), y)
    loss.backward()
    return torch.clamp(x + eps * x.grad.sign(), 0, 1)

x_sample, y_sample = test[0]
x_sample = x_sample.unsqueeze(0)
y_sample = torch.tensor([y_sample])

orig_pred = clean_model(x_sample).argmax(1).item()
x_adv = fgsm_attack(clean_model, x_sample, y_sample, eps=0.2)
adv_pred = clean_model(x_adv).argmax(1).item()

print(f"[FGSM] True label: {y_sample.item()}, Original prediction: {orig_pred}, Adversarial prediction: {adv_pred}")
```

```bash
python3 ai_poison_evade.py
```

📸 Screenshot: `00-poison-evasion-output.png`

**Recorded output:**

```
[Baseline] Clean-trained accuracy: 0.848
[Poisoned] 20%-label-flipped accuracy: 0.828
[FGSM] True label: 7, Original prediction: 7, Adversarial prediction: 2
```

!!! warning "Why the poisoning drop looks modest (2 points), and what that actually means"
    A 2-point accuracy drop from flipping 20% of training labels looks underwhelming next to the dramatic framing poisoning usually gets. This is a real and expected result at this scale, not a failed demo: with only 2,000 training images and a small single-hidden-layer network, the model has enough redundancy to partially shrug off random label noise — it's a weak, untargeted poisoning attack (random label flips) against a toy-sized model. A targeted attack — flipping labels only on one specific class, or poisoning a larger fraction, or poisoning on a model with less redundant capacity — produces a much sharper drop. The honest takeaway is that poisoning severity scales with how targeted the attacker is and how much spare capacity the model has, not that poisoning is inherently weak.

### Discussion Questions

??? question "Why does the FGSM attack change the prediction so easily (7 → 2) when the poisoning barely moved the needle?"

    These are different threat models acting at different points in the pipeline. Poisoning here was untargeted noise added once, at training time, diluted across the whole dataset — the model partially absorbs it. FGSM, by contrast, computes the exact direction in input space that most increases the model's loss for this specific image, then nudges every pixel a small amount in that direction. It's a precision attack tailored to one input and one model, which is why a small, visually near-imperceptible perturbation (`eps=0.2`) can flip a single confident, correct prediction — it doesn't need to work on the dataset as a whole, only on this one input.

??? question "If the model were retrained on the poisoned data again with a different random seed, would the accuracy drop be the same?"

    No — it would vary. Random label-flip poisoning and random weight initialization both introduce randomness, so the exact accuracy number is one sample from a distribution, not a fixed quantity. This is why a single run proves the *direction* of the effect (poisoning degrades accuracy) but not a precise magnitude — a rigorous write-up would run this a handful of times and report a range, not a single decimal.

---

## Mapping to MITRE ATLAS

This unit is also where the module cross-references MITRE ATLAS, the ATT&CK-style knowledge base for attacks specifically on ML systems:

- Data poisoning → **AML.T0020** — Poison Training Data
- FGSM evasion attack → **AML.T0043** — Craft Adversarial Data

!!! tip "Verify these IDs before teaching"
    As with Session 11's ATT&CK mapping, don't take an ID on trust from this doc or from the model — confirm both against the current [MITRE ATLAS matrix](https://atlas.mitre.org/matrices/ATLAS) before this goes in front of students, since the taxonomy has been revised since this manual was drafted.

---

## Expected Deliverables

| #   | Deliverable                                  | Screenshot filename                | How to Obtain                        |
| --- | ------------------------------------------------ | -------------------------------------- | ------------------------------------------ |
| 1   | Baseline, poisoned, and FGSM output in one run    | `00-poison-evasion-output.png`         | `python3 ai_poison_evade.py` output          |

---

## Learning Outcomes

Having completed this lab, you have:

- Poisoned a fraction of training labels and measured the resulting drop in a classifier's accuracy
- Crafted an FGSM adversarial example that flipped a correct, confident prediction
- Distinguished a training-time attack (poisoning) from an inference-time attack (evasion) on the same model
- Mapped both attacks to their MITRE ATLAS techniques
