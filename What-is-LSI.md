# What is LSI?

**Liquidity Sequencing Infrastructure (LSI)** is a framework for organizing, sequencing, and settling money based on **time**, not only value.

Instead of treating payments as isolated events, LSI treats them as **timed liquidity commitments** that must be ordered across:

- incomes
- obligations
- transfers
- cross-border flows

## Why It Exists

Traditional rails fail at the micro-timing layer:
- incomes and bills collide out of order
- remittances arrive late relative to obligations
- liquidity is wasted in buffers and overfunding

LSI introduces:
- a **Sequencing Graph** to choose *when* events execute
- a **Flow Optimization Engine (FOE)** to choose *how/where* events execute
- a **Liquidity-Time Curve** to measure timing alignment and stress

LSI is the **sequencing layer of money**.
