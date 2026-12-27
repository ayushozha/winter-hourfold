# Hourfold

Find the UTC instants behind a local time, then inspect the Knolo guide and receipt for that case.

[Open Hourfold](https://winterlabs.srv1165436.hstgr.cloud/hourfold/) · [Watch the 63-second film](https://winterlabs.srv1165436.hstgr.cloud/hourfold/watch.html) · [Read the project notes](projects/hourfold/README.md)

[![Hourfold film poster](projects/hourfold/poster.jpg)](https://winterlabs.srv1165436.hstgr.cloud/hourfold/watch.html)

Built for [Knolo Open-Source Challenge](https://github.com/HiveForensics-AI/knolo-core/issues/294). OpenAI Codex developed the project and tests at Ayush Ojha’s request. See the [full credits and limitations](projects/hourfold/README.md) for the methods, data and tools used.

## Run locally

Use Node.js 22 or newer and Python 3.12 from the repository root. The browser build uses Node's built-in modules.

```sh
npm test
npm run build
npm start
```

Open [the local app](http://127.0.0.1:8090/hourfold/). The server binds to loopback. The film streams from Winter Labs.

## Browser checks

In a Python virtual environment, run these commands after the build. The test starts its own server for desktop and mobile checks.

```sh
python -m pip install -r test/requirements.txt
python -m playwright install chromium
python test/flows.py hourfold
```

To test the hosted app and film playback, run `python test/flows.py hourfold --url https://winterlabs.srv1165436.hstgr.cloud --video`.

## Source and film

The [application source](projects/hourfold/) matches the [deployed project snapshot](https://github.com/ayushozha/winter-labs-2026/tree/dc8cd0cb1a2cd9a7dda6793947e6dfe804b2ee85/projects/hourfold/) byte for byte. The per-project build and test runner are adapted for this repository.

The [Motion Studio composition](https://github.com/ayushozha/winter-labs-2026/tree/dc8cd0cb1a2cd9a7dda6793947e6dfe804b2ee85/motion/hourfold) includes the creative brief and render checks. [Download the MP4](https://winterlabs.srv1165436.hstgr.cloud/films/hourfold.mp4) or read the [captions](projects/hourfold/captions.vtt). The film’s SHA-256 digest is `a67d2c00277f948a74a4e0ac95e68241e36f25eefbf4525075fa8de9769cd004`.
