## Tools for computational neuroscience

I work on MRI and EEG, in rodent models and in people. Most of what's here started as something I needed
for my own studies. Some of it does the analysis. The rest, Constellation, is about doing research with AI
assistants without losing track of what's been done, or what it actually shows.

## MRI Tools

Raw scans in, statistics out.

- **[neurovrai](https://github.com/alexedmon1/neurovrai)** is a pipeline for human MRI, driven by one config
  file. Anatomical, diffusion, resting-state and arterial spin labelling, using FSL and ANTs.
- **[neurofaune](https://github.com/alexedmon1/neurofaune)** does the same for rats and mice, which turn out
  to need a surprising number of changes.
- **[neuroaider](https://github.com/alexedmon1/neuroaider)** builds the design matrices and contrasts for
  the statistics.

## EEG Tools

From recordings, to sources in the brain, to statistics.

- **[source-localization](https://github.com/alexedmon1/source-localization)** finds where EEG signals come
  from in mouse models. You can pick the head model and the inverse method.
- **[source-analytics](https://github.com/alexedmon1/source-analytics)** runs the statistics on those
  sources: power spectra, connectivity, networks. Python and R.

Both sets write their results in the same format. So every analysis in a study, MRI or EEG, can be read the
same way. That's where Constellation comes in.

## Constellation

Three tools for doing computational neuroscience with AI assistants. Each has its own repository and works
on its own. (The name comes from their logos, which are all drawn in stars.) Together they follow a study
from the day-to-day work all the way to what it ends up claiming.

| | |
|---|---|
| **Esprit** | The hub. Every project, with its decisions, jobs and files, so nothing gets lost. |
| **Duet** | Keeps the scientific record. Every hypothesis, finding and claim goes to an independent AI critic, one that can't know what you're hoping to hear. |
| **Lumière** | Shows what every analysis in a study found, on one page, the same way whichever tool made it. |

All three are coming out publicly soon; links will be here when they do.

**How they fit together**

```mermaid
flowchart LR
    tools["MRI and EEG Tools"] -- "analysis folders" --> lumiere["Lumière<br/>study gallery"]
    lumiere <-- "findings cite analyses" --> duet["Duet<br/>scientific record"]
    duet -- "what waits on you" --> esprit["Esprit<br/>the hub"]
    lumiere -- "galleries linked" --> esprit
```

The MRI and EEG Tools write the results. Lumière turns them into one page you can browse. When Duet records
a finding, it names the analysis behind it, so you can see which findings rest on which analysis. And
Esprit keeps the whole thing in view: each project's record, its pages, the jobs still running, what's
waiting on a decision, and where the last work session left off.
