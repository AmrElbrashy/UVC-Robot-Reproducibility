# UV-C Robot Reproducibility

Supplementary materials for **Dose-Robust Dwell Planning and Controller Verification for a Mobile UV Disinfection Robot**.

Authors: Amr Elbrashy, Amr H. Hussein, Shaza Hany, Sara Majdi and Mahmoud Elsayed.

## Package contents

The accompanying archive `UVC_Supplementary.zip` is intended to contain 71 files, including numerical inputs, Python and C models, controller source, CSV/NPZ outputs, figures, and verification records.

- `uvc_package/`: main irradiance, dwell planning, navigation simulation, latency and mechanical models.
- `supplementary_robustness/`: fixed-schedule lamp-output sensitivity, dwell compensation script and CSV results.
- `supplementary_benchmark/`: instructions for the alternative emission-model and sampled-heading comparison; the corresponding script, results and figure are in `uvc_package/`.

## Running the analyses

Extract the archive, then run the main analysis from the extracted directory:

```bash
cd uvc_package
python -m pip install -r requirements.txt
python run_all.py
```

Python 3 and GCC with OpenMP are required. The supplied package reports testing on Linux; Windows users may use WSL. The detailed README inside the package describes dependencies, assumptions and verification.

From the extracted archive root, run the additional analyses:

```bash
python supplementary_robustness/uvc_robustness.py uvc_package/output/tables
python uvc_package/scripts/s9_external_benchmark.py
```

## Scope

The numerical outputs are model and simulation results, not experimental radiometric, microbiological or robot-motion measurements. The package is intended for computational reproducibility and design assessment; it does not establish safe clinical deployment.

## Archive integrity

SHA-256 of the intended archive:

`151599e9774e304f484243c4f80b225d54cbe90d10efafe0cb4870b9db9c108c`

## Correspondence

Amr Elbrashy — aelbrashy@horus.edu.eg
