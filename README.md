# Model Explanation Operations Center

Risk and compliance teams need a repeatable way to inspect model explanations before models affect customers.

Inspired by [meta-pytorch/captum](https://github.com/meta-pytorch/captum).

## What is included

- Production-style FastAPI app scaffold
- 3D GitHub Pages landing page
- Upstream issue and pull request review memo
- Docker, Compose, CI, and smoke test

## Run locally

```bash
pip install -r requirements.txt
uvicorn src.app.main:app --reload
```

## Pages target

`https://r-behera.github.io/model-explanation-operations-center/`
