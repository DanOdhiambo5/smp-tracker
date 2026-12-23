# SMP Tracker

A Python project for tracking daily step performance and estimating
tomorrow's step count as part of the Self-Made Protocol (SMP).

## What It Does

- Predicts tomorrow's steps using the average of the two latest records.
- Calculates whether daily step performance is increasing or decreasing.
- Handles insufficient data.
- Returns a simple daily performance trend.

## Features

### 1. Tomorrow's Step Prediction

The `predict_tomorrow_steps(steps)` function:
- Requires at least two recorded step counts.
- Calculates the average of the latest two values.
- Rounds the prediction to the nearest whole number.

### 2. Daily Trend Analysis

The `calculate_daily_trend(steps)` function:
- Identifies increasing step counts.
- Identifies decreasing step counts.
- Detects unchanged performance.

## Usage

```python
from tracker import predict_tomorrow_steps, calculate_daily_trend

steps = [8000, 10000]

print(predict_tomorrow_steps(steps))
print(calculate_daily_trend(steps))