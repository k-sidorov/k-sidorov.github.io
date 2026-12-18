---
layout: page
title: scut
permalink: /scut/
description: Running experiments on Slurm without becoming an expert in sbatch flags.
nav: true
nav_order: 3
---

`scut` is a tool for researchers whose CV shouldn't read "expert in `sbatch` flags." You describe an experiment — inputs, programs, factor levels — in a TOML file, and `scut` turns it into Slurm job arrays, submits them within your quota, records every run as a structured event stream, and tells you afterwards which node each task landed on. It can also run the same campaign on your own workstation overnight, alert you when a campaign finishes or fails, cancel one cleanly (`scut abort`), and run a postprocessing script once the last task is done. Along the way, it refuses to let the variants you compare run on different hardware, to let two runs share a directory, to let a rerun overwrite an earlier one, or to let a run killed at the time limit lose its data.

```bash
uv tool install scut-cli    # or: pip install scut-cli
```

- **Documentation:** [scut.readthedocs.io](https://scut.readthedocs.io/en/stable/)
- **Code and issues:** [github.com/k-sidorov/scut](https://github.com/k-sidorov/scut)
- **Package:** [pypi.org/project/scut-cli](https://pypi.org/project/scut-cli/) (install `scut-cli`, not `scut`: that PyPI name belongs to an unrelated project)
- **Changelog:** [CHANGELOG.md](https://github.com/k-sidorov/scut/blob/master/CHANGELOG.md)
- **Announcement and walkthrough:** [blog post](/blog/2026/scut/)

`scut` is open source (MIT) and at version 0.8.0, the first release on PyPI. It is used on DelftBlue (TU Delft) and Monash M3, and runs on Linux (on Windows, over ssh on the cluster, or in WSL2 for local runs). It is usable, but the configuration format may still change before 1.0.

If you use `scut` in published work, please cite the [archived software record on 4TU.ResearchData](https://doi.org/10.4121/0bf0694b-3e80-4718-814b-e2d8606d0d60) until a paper about it is out.
