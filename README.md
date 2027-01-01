# Force prediction and adaptive authority in iterative learning control

**Version 1.11.24** · Zhou Zhang

Simulation software and supplementary materials for “Persistence-Anchored AI Force Prediction and Control-Weighted Adaptive Authority for Disturbance-Decoupled Iterative Learning Control”.

## Reproduce the simulations

1. Download all parts of `ILC_Supplementary_Materials.zip` from the [Package folder](./Package/) into one local folder. Keep the original filenames. Use a split-file utility to join the parts in numerical order, starting with `.001`. Verify the SHA-256 digest below before extracting the combined ZIP into a new folder.
2. Open `ILC_Technical_Supplement.docx` for the methods and results. See `Analysis_Files.txt` for the corresponding analysis files.
3. Extract `ILC_Simulation_v1.11.24_Windows11.zip`. On Windows 11 x64, use Ubuntu 24.04 as the default WSL 2 distribution and start `Run_Windows.cmd`. For Linux, follow `Study/README.md`.
4. Check that `full_run` and `passed` are both true in `results/status.json`. Keep the entire run folder.
5. Follow the enclosed `README.txt` to compare a completed run using `Check_Onsite.zip`. The reference comparison is in `Onsite_Comparison.zip`.

**SHA-256 of the reassembled `ILC_Supplementary_Materials.zip`**

```text
80b20b42ccae6ad88f74cd63b8b861863ccfe56e969f22c10b6488054922f0a4
```

The package includes a frozen GRU model and synthetic experimental inputs. It contains no human participant data.

## Attribution and reuse

See [CITATION.cff](CITATION.cff) for the authors and version. The [MIT license](LICENSE) applies to software and scripts. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) applies to the synthetic data, models, figures and documentation. See [LICENSING.md](LICENSING.md) for scope and third-party terms.
