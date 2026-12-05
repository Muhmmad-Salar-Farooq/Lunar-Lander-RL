# 🚀 DQN Lunar Lander

**An AI that teaches itself to land a spaceship. No rules given. No human help. Just trial, error, and a neural network.**

Built from scratch in PyTorch, based on DeepMind's DQN paper, and trained entirely on **free Google Colab**.

---

## 🎬 Demo

> Add your video or GIF here: `demo/lunar_lander.mp4`

---

## 🎯 The Mission

LunarLander-v3 is a classic control challenge. The agent must land between two flags using four actions: do nothing, fire the left engine, fire the main engine, or fire the right engine. Every crash is a lesson. Every smooth landing is a reward.

| Metric | Result |
|---|---|
| Environment | LunarLander-v3 (Gymnasium) |
| Algorithm | Deep Q-Network (DQN) |
| Average score | **156.8** (last 100 episodes) |
| Training time | **~4 min** on free Colab CPU |

---

## ⚡ What Makes It Work

- **Experience Replay:** the agent learns from random memories, not consecutive moves, so training stays stable.
- **Target Network:** a slow-moving copy of the brain gives steady learning targets.
- **Epsilon-Greedy Exploration:** it starts curious, then becomes confident.
- **Clean Config Class:** every setting lives in one place, so experiments take seconds.

---

## 🛠️ Quick Start

1. Open the notebook in Google Colab.
2. Run the cells from top to bottom.
3. Watch the agent learn, then download your landing video.

```bash
pip install swig
pip install "gymnasium[box2d]" torch numpy matplotlib "imageio[ffmpeg]"
```

---

## ⚙️ Configuration

All hyperparameters are set in one `Config` class:

```python
gamma = 0.99
lr = 5e-4
batch_size = 64
buffer_size = 100_000
eps_decay_steps = 80_000
```

---

## 🧰 Tech Stack

`Python` · `PyTorch` · `Gymnasium` · `NumPy` · `Matplotlib` · `Google Colab`

---

## 🗺️ Roadmap

- [ ] Double DQN
- [ ] Dueling DQN
- [ ] Prioritized Experience Replay
- [ ] Atari (pixel-based) version

---

## 📚 Reference

Mnih et al., *Human-level control through deep reinforcement learning*, Nature, 2015.

---

## 👤 Author

**Your Name**
[LinkedIn](https://linkedin.com/in/your-profile) · [GitHub](https://github.com/your-username)

---

⭐ **If this project helped you, give it a star.**
