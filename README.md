# Coder Compare

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24209256.svg)](https://doi.org/10.5281/zenodo.24209256)

Finds where coders disagree in their ELAN files.

Coder Compare reads each coder's `.eaf` files for the same recordings and lists every utterance where they differ, by recording and time stamp. It replaces the manual routine of exporting from ELAN, sorting in Excel, and comparing rows by eye.

Created by Taylor G. Morales Long.

## What it finds

| Finding | Meaning |
|---|---|
| Disagreement | The coders annotated the same utterance but gave it different codes |
| Different timing | Same tier, but the start or end time differs |
| Different tier | Same times, but the coders used different tiers. Optionally, also a code whose first three letters do not match the last three letters of its tier, such as `CAR:CON` on a tier ending in `chi` |
| Missing | One coder has an annotation the other does not |

It also lists the pairs of codes that are most often confused.

If a recording has files from only one coder so far, Coder Compare still reads them and lists their annotations by time at the end of the results, as cards in the same style as the By type view, with a second column, Mismatched, for any code on the wrong tier (when the tier-letters option is ticked). In Steps in time order, those wrong-tier codes become a checklist. The Per utterance view also shows the utterance each is tied to. They are compared once another coder's files are added.

New users can click **Guided tour** at the top of the page for a step-by-step walk through each part of the tool, using made-up example data.

**Searching for a pair of codes:** type two codes separated by a comma, like `CHI:CON, CHI:INS`, to see only the utterances where different coders used each of them. To work through several pairs at once, separate them with semicolons (`CHI:CON, CHI:INS; CAR:CON, CAR:INS`), or tick them in Most common disagreements and click **Go to steps**: every matching utterance is listed in one checklist, in time order.

Findings can be viewed three ways (instructions and background are on the page's About and help tab):

- **By type**: grouped by kind of problem.
- **Steps in time order**: a checklist with one step per utterance that needs fixing, in the order they occur in the recording. Click a step to tick it off.
- **Per utterance**: each finding next to the utterance it is tied to, with the utterances just before and after it. This needs the utterance tiers. Coder Compare picks them for you when your coded tiers are attached to them in ELAN, or when a tier looks like speech, and you can click to change them.

**Working next to ELAN.** Click **Side-by-side with ELAN** for a narrow layout that fits half a screen, with ELAN in the other half. The page shows how to set the two windows up. To jump to a finding, type its time into ELAN's time code box. Coder Compare never changes your files, so all edits are made in ELAN.

## How to use it

1. Download `index.html` and open it in a browser. Nothing needs to be installed.
2. Name each file so it starts with the recording ID and ends with the coder, separated by underscores, for example `F004_task_TM.eaf`.
3. Choose the folder that holds all the `.eaf` files you want to compare.
4. Type the names of the tiers to compare, exactly as they appear in ELAN.
   Optionally, enter the minimum overlap percentage you will use in ELAN for Cohen's kappa. At 100, times must be identical.
5. Click a recording to see its findings.

The page opens with made-up example data so you can see how it works first.

## Privacy

- Files are read inside the browser tab. They are never uploaded.
- The page makes no connection to any other site, and it works with no internet connection.
- Only `.eaf` files are read, and only the tiers named in step 2. Video and audio are never opened.
- Utterance text, if you use the Per utterance view, is shown on screen only. It is never included in the CSV or Excel files you save.
- Nothing is stored. Closing the tab clears everything.

You can confirm this by turning off Wi-Fi after the page loads, or by watching the Network tab in your browser's developer tools.

## Checking the results

Click **Save Excel check file** to get a workbook that holds every annotation and every utterance, with the counts written as Excel formulas. Its Summary sheet recounts agreement straight from the raw annotations and compares that with the tool's own count.

## What it does not do

- **It does not calculate reliability.** Use ELAN's own inter-annotator reliability function for the figures you report. Coder Compare is for finding and resolving disagreements faster.
- **Matching follows your overlap setting.** By default, two annotations count as the same utterance only when the tier, start time and end time are identical. You can lower the overlap needed for a match to the percentage you use in ELAN, measured the way ELAN does for modified Cohen's kappa: as a percentage of the longer of the two annotations. The tool works best for projects where every coder starts from the same pre-segmented file.
- **Tier names must match.** The same tier must have the same name in every coder's file.

## Testing so far

- The matching logic was checked against one real data set of 7 recordings and 2 coders, and against Excel formulas.
- The author has run it on real `.eaf` files from a coding project, as well as on small made-up test files.
- The code has not yet had an independent review.

Try it on one recording you have already checked by hand before relying on it.

## How it was made

The author designed the tool, decided how it should work, and tested it. The code was written with an AI assistant (Claude, by Anthropic) from the author's instructions.

## How to cite

If you use Coder Compare in your research, please cite it:

> Morales Long, T. G. (2026). *Coder Compare: Finds coder disagreements in ELAN files* (Version 1.20) [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.24209256

That DOI always points to the latest version. To cite the exact version you used, open the Zenodo page and copy the DOI listed for that version.

A sentence you can adapt for a methods section:

> Disagreements between coders were identified using Coder Compare (Version 1.20; Morales Long, 2026) and resolved through discussion. Inter-coder reliability was calculated in ELAN.

BibTeX:

```
@software{moraleslong2026codercompare,
  author    = {Morales Long, Taylor G.},
  title     = {Coder Compare: Finds coder disagreements in ELAN files},
  year      = {2026},
  version   = {1.20},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.24209256},
  url       = {https://doi.org/10.5281/zenodo.24209256}
}
```

## License

Released under the MIT License. See `LICENSE`.

The embedded fonts, IBM Plex Sans and IBM Plex Mono, are by IBM and are used under the SIL Open Font License 1.1. See `LICENSE-IBM-Plex-OFL.txt`.

Coder Compare is an independent tool. It is not affiliated with ELAN or with The Language Archive at the Max Planck Institute for Psycholinguistics.
