## Follow the ePIC Υ analysis note

**[Explore the figures](https://gkrintir.github.io/ePIC-Upsilon/#mass)** to see the plots, open the matching analysis code, and jump to the figure in your copy of the note. Start with [the two beam energies in Fig. 10](https://gkrintir.github.io/ePIC-Upsilon/beams.html#state=1S&group=quarkonium&observable=reco_y) or [the efficiency maps in Fig. 13](https://gkrintir.github.io/ePIC-Upsilon/#efficiency). Import a local replay to inspect individual bins and download their values. The section and figure numbers follow analysis note revision `ad6c3b0`.

The paper projects proton-tagged Υ production at 9×275 GeV and 2.5 fb⁻¹. The note also considers 9×130 GeV at 1 fb⁻¹. For the equal-luminosity kinematic comparison, both energies use 10 fb⁻¹ and the inclusive reconstructed selection, which requires the scattered electron and decay pair but allows events without a recoil-proton tag.

| Note section | Figure or table | Where to start |
|---|---|---|
| §1 and §2.1 · Physics scope | Figs. 1–2 introduce the detector and the exclusive production process. Table 1 gives the beam energies and early-science exposures. | [Analysis overview](https://github.com/gkrintir/ePIC-Upsilon/blob/main/README.md) |
| §2.2 · Simulated samples | Fig. 3 compares raw generated 1S distributions. The six merged files cover all three states at both energies. The upper Q² limit is 1 GeV² for 1S and 0.01 GeV² for 2S and 3S, for both selection and flux integration. | [Input manifest](https://github.com/gkrintir/ePIC-Upsilon/blob/main/inputs/paper_inputs.csv) · [Normalization](https://github.com/gkrintir/ePIC-Upsilon/blob/main/docs/selections-and-normalization.md) |
| §§2.3–2.4 · Reconstruction and particle identification | Table 6 defines the categories. Figs. 4–6 show electron identification, central and tagger track multiplicities, and the producer event counters. All six inputs use reconstructed track–cluster matching. | [Selections](https://github.com/gkrintir/ePIC-Upsilon/blob/main/docs/selections-and-normalization.md) · [Kinematic plots](https://github.com/gkrintir/ePIC-Upsilon/blob/main/analysis/scripts/reporting/render_note_kinematics.py) |
| §2.5 · Mass fits | Figs. 7–9 include single-state mass calibrations. The [continued Fig. 7 and Table 8](https://gkrintir.github.io/ePIC-Upsilon/#mass) give the simultaneous tagged fit, with 66.9, 20.8 and 17.6 fitted events for 1S, 2S and 3S. | [Mass calibrations](https://github.com/gkrintir/ePIC-Upsilon/blob/main/analysis/scripts/reporting/render_note_mass_efficiency.py) · [Simultaneous fit in notebook 07](https://github.com/gkrintir/ePIC-Upsilon/blob/main/plotting/07_mass_and_efficiency_w_xv.ipynb) |
| §2.5 · Yields and kinematics | Table 9 counts selected events in the 8–12 GeV mass window. [Figs. 10–11](https://gkrintir.github.io/ePIC-Upsilon/beams.html) compare quarkonium and lepton kinematics at equal luminosity. | [Two-energy kinematics](https://github.com/gkrintir/ePIC-Upsilon/blob/main/analysis/scripts/reporting/render_note_kinematics.py) |
| §2.6 · Momentum-transfer estimators | [Fig. 12](https://gkrintir.github.io/ePIC-Upsilon/beams.html#state=1S&group=estimators&observable=reco_pT2) compares the projective estimator and dielectron pT² for inclusive 1S candidates at both energies. See Appendix C for the response and closure checks. | [Estimator plots](https://github.com/gkrintir/ePIC-Upsilon/blob/main/analysis/scripts/reporting/render_note_kinematics.py) |
| §§2.7–2.8 · Detector corrections and systematics | [Fig. 13](https://gkrintir.github.io/ePIC-Upsilon/#efficiency) shows the tagged 1S efficiency maps. Of the eligible truth events, 19.59% pass before the tag and 12.82% after it. Table 10 lists systematic sources whose numerical uncertainties remain to be evaluated. | [Efficiency calculation](https://github.com/gkrintir/ePIC-Upsilon/blob/main/docs/efficiency.md) · [Validation scope](https://github.com/gkrintir/ePIC-Upsilon/blob/main/docs/validation.md) |
| §2.9 and §3 · Spectra and conclusions | [Fig. 14](https://gkrintir.github.io/ePIC-Upsilon/#w) gives the three W spectra. [Fig. 15(a)](https://gkrintir.github.io/ePIC-Upsilon/#differential) shows the 1S dielectron pT² slope, 2.46 (+0.66 / −0.62) GeV⁻². Fig. 15(b) gives the laboratory rapidity spectra with each state’s integrated flux normalization. | [W notebook](https://github.com/gkrintir/ePIC-Upsilon/blob/main/plotting/02_w_cross_section.ipynb) · [pT² and rapidity notebook](https://github.com/gkrintir/ePIC-Upsilon/blob/main/plotting/03_differential.ipynb) |

## Reproduce a result

**Paper figures.** After installation, run the following from the repository root. Choose a fresh output directory. Notebook 07 runs as part of the replay. [Installation](https://github.com/gkrintir/ePIC-Upsilon/blob/main/README.md#clone-and-install) · [Figure paths and expected values](https://github.com/gkrintir/ePIC-Upsilon/blob/main/paper/README.md)

```bash
python3 inputs/fetch_paper_inputs.py work/paper-inputs
python3 paper/replay_paper.py --inputs work/paper-inputs --output work/paper-replay
```

Open `work/paper-replay/paper_replay.json` for the checks and the mass-and-efficiency PDF path. Under the same output directory, `reconstruction/efficiency_cells.csv` gives the counts behind Fig. 13. In `spectra/displayed_points.csv` each row gives the value, interval and validation status for a point in Figs. 14–15 or for the slope. The W and rapidity projections failed coverage checks. The 1S pT² slope passed under the fixed-response, signal-only assumptions. [Checks by observable](https://github.com/gkrintir/ePIC-Upsilon/blob/main/docs/validation.md)

**Equal-luminosity comparison.** Use the six inputs downloaded above. Copy `configs/local.example.json` to `configs/local.json` and set `input_base` to the absolute path of `work/paper-inputs`. Run both energies in one inclusive workspace. [Workspace setup and output paths](https://github.com/gkrintir/ePIC-Upsilon/blob/main/docs/analysis.md)

```bash
python3 upsilon.py init --name inclusive-note --selection inclusive
python3 upsilon.py analysis run --workspace inclusive-note --energy all \
  --states 1S 2S 3S --lumi 10 --batch-id note-two-energy-L10 --hash-inputs
```

Look in each state run under `artifacts/note/compare_9x130_9x275/` for the two-energy kinematics. The note project’s `verification/selected_yields.csv` records the counts used for Table 9.

## Appendices

- **A · Earlier releases (Figs. 16–20).** The note preserves the earlier samples and fits, including the 25.12.0 release. Its archived figures are in the note project. The historical code map uses the older note’s numbering. [Historical figure and code map](https://github.com/gkrintir/ePIC-Upsilon/blob/main/docs/historical_2026_08/REPORT_CODE_MAP.md)
- **B · Normalization and W response (Figs. 21–26).** Follow the generated rates and flux through the common-W beam comparison, tagged efficiency, W migration and resolution, and transverse-profile diagnostic. Table 14 lists the displayed W bins. [Normalization audit](https://github.com/gkrintir/ePIC-Upsilon/blob/main/analysis/tools/normalization_audit/README.md) · [W resolution](https://github.com/gkrintir/ePIC-Upsilon/blob/main/analysis/scripts/validation/validate_w_resolution.py) · [Transverse profile](https://github.com/gkrintir/ePIC-Upsilon/blob/main/analysis/scripts/reporting/render_note_physics.py)
- **C · Momentum-transfer response (Figs. 27–31).** Figs. 27–30 use the inclusive 1S sample with narrower fiducial selections to study the response and closure on held-out events. Fig. 31 compares estimator residuals on the same proton-tagged events. The note project records those values in `verification/tagged_estimator_residuals.csv`. [Unfolding](https://github.com/gkrintir/ePIC-Upsilon/blob/main/analysis/scripts/unfolding/unfold_t_spectrum.py) · [Estimator benchmark](https://github.com/gkrintir/ePIC-Upsilon/blob/main/analysis/scripts/validation/benchmark_t_estimators.py)
