# simproof2
Catch non-deterministic bugs in robotics &amp; simulation. Instantly tells you why your code gives different results on the same input — and exactly how to fix it.
# SIMPROOF — Deterministic Reproducibility Debugging

**"Why did my simulation change when nothing changed?"**

[![Python Version](https://img.shields.io/badge/python-3.8+-blue.svg)](https://python.org)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![CI](https://github.com/simproof/simproof/actions/workflows/test.yml/badge.svg)](https://github.com/simproof/simproof/actions)

SIMPROOF tells you **exactly why** your simulation or ML pipeline is non-deterministic — and how to fix it.

## 🔥 The Problem

Your simulation runs fine locally. Then CI fails. Results don't match across machines. Training runs diverge.

You spend hours debugging. You still don't know why.

## ✅ The Solution

```bash
pip install simproof
simproof check .
