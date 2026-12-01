<div align="center">

## Tools for computational neuroscience

**MRI · EEG · AI-assisted research**

<img src="assets/esprit.svg" height="34" alt="">&nbsp;&nbsp;&nbsp;<img src="assets/duet.svg" height="34" alt="">&nbsp;&nbsp;&nbsp;<img src="assets/lumiere.svg" height="34" alt="">

</div>

I work on MRI and EEG, in rodent models and in people. Most of what's here started as something I needed
for my own studies. Some of it does the analysis. The rest, Constellation, is about doing research with AI
assistants without losing track of what's been done, or what it actually shows.

---

### 🧲 MRI Tools

Raw scans in, statistics out.

| | Tool | What it does |
|:---:|---|---|
| <img src="assets/neurovrai.svg" height="26" alt=""> | **[neurovrai](https://github.com/alexedmon1/neurovrai)** | A pipeline for human MRI, driven by one config file. Anatomical, diffusion, resting-state and arterial spin labelling, using FSL and ANTs. |
| <img src="assets/neurofaune.svg" height="26" alt=""> | **[neurofaune](https://github.com/alexedmon1/neurofaune)** | The same for rats and mice, which turn out to need a surprising number of changes. |
| <img src="assets/neuroaider.svg" height="26" alt=""> | **[neuroaider](https://github.com/alexedmon1/neuroaider)** | Builds the design matrices and contrasts for the statistics. |
| <img src="assets/brukerview.svg" height="26" alt=""> | **[brukerview](https://github.com/alexedmon1/brukerview)** | Opens Bruker ParaVision scans and NIfTI files without converting them first: a viewer, NIfTI export, an FSLeyes launcher and an ImageJ/Fiji macro. |

### ⚡ EEG Tools

From recordings, to sources in the brain, to statistics.

| | Tool | What it does |
|:---:|---|---|
| <img src="assets/source-localization.svg" height="26" alt=""> | **[source-localization](https://github.com/alexedmon1/source-localization)** | Finds where EEG signals come from in mouse models. You pick the head model and the inverse method. |
| <img src="assets/source-analytics.svg" height="26" alt=""> | **[source-analytics](https://github.com/alexedmon1/source-analytics)** | Runs the statistics on those sources: power spectra, connectivity, networks. Python and R. |

Both sets write their results in the same format. So every analysis in a study, MRI or EEG, can be read the
same way. That's where Constellation comes in.

---

### ✨ Constellation

Three tools for doing computational neuroscience with AI assistants. Each has its own repository and works
on its own. (The name comes from their logos, which are all drawn in stars.) Together they follow a study
from the day-to-day work all the way to what it ends up claiming.

| | Tool | What it does |
|:---:|---|---|
| <img src="assets/esprit.svg" height="26" alt=""> | **Esprit** | The hub. Every project, with its decisions, jobs and files, so nothing gets lost. |
| <img src="assets/duet.svg" height="26" alt=""> | **Duet** | Keeps the scientific record. Every hypothesis, finding and claim goes to an independent AI critic, one that can't know what you're hoping to hear. |
| <img src="assets/lumiere.svg" height="26" alt=""> | **Lumière** | Shows what every analysis in a study found, on one page, the same way whichever tool made it. |

<sub>All three are coming out publicly soon; links will be here when they do.</sub>

#### How they fit together

```mermaid
flowchart LR
    tools["MRI and EEG Tools"] -- "analysis folders" --> lumiere["Lumière<br/>study gallery"]
    lumiere <-- "findings cite analyses" --> duet["Duet<br/>scientific record"]
    duet -- "what waits on you" --> esprit["Esprit<br/>the hub"]
    lumiere -- "galleries linked" --> esprit
    classDef tools fill:#f1f5f9,stroke:#64748b,color:#1e293b
    classDef esprit fill:#ede9fe,stroke:#7c3aed,color:#3b0764
    classDef duet fill:#fce7f3,stroke:#db2777,color:#500724
    classDef lumiere fill:#fef3c7,stroke:#b45309,color:#451a03
    class tools tools
    class esprit esprit
    class duet duet
    class lumiere lumiere
```

The MRI and EEG Tools write the results. Lumière turns them into one page you can browse. When Duet records
a finding, it names the analysis behind it, so you can see which findings rest on which analysis. And
Esprit keeps the whole thing in view: each project's record, its pages, the jobs still running, what's
waiting on a decision, and where the last work session left off.
