# SurgeLab

An interactive load-testing dashboard prototype for exploring traffic scenarios and performance metrics.

## Live demo

Try SurgeLab here: [https://himanshu0404.github.io/surge-lab/](https://himanshu0404.github.io/surge-lab/)

## Features

- Configure a target URL and HTTP method (GET, POST, PUT, DELETE)
- Adjust virtual users (10–1,000), ramp-up time, and test duration
- Choose steady, sudden-spike, or gradual-ramp traffic patterns
- View simulated requests/second, average latency, error rate, and total requests
- Inspect a live-style performance chart, response breakdown, and event log
- Start, stop, and reset a test session
- Responsive dark dashboard; no build step or dependencies

## Run locally

Open `index.html` in a modern browser. The project is a static, self-contained HTML/CSS/JavaScript app.

## GitHub Pages

This repository can be hosted directly with GitHub Pages:

1. Open **Settings → Pages**.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Select **main** and **/(root)**, then save.
4. After deployment, the site will be available at `https://himanshu0404.github.io/surge-lab/`.

## Important: demo mode

SurgeLab currently **simulates metrics in the browser**. It does not send HTTP requests to the configured target URL and is not a production load-testing engine. The target URL is used for display in the simulated run log only.
