# gfw-med-data-lab

Work from the **Global Fishing Watch Mediterranean Data Lab** (Rome, 20-22 October 2026): the analyses of the `climate-env-ais` working group, curated into a reproducible report and presentation, plus the analyses I prepared before the Lab.

All analyses use R, with Global Fishing Watch data accessed through [`gfwr`](https://github.com/GlobalFishingWatch/gfwr). Reports and slides are built with [Quarto](https://quarto.org) and published with GitHub Pages.

## Folders

| Folder | What it contains | Outputs |
|---|---|---|
| [`climate-env-ais/`](climate-env-ais/) | **Main work.** The working group's analyses on climate, the environment and trawling effort (AIS), focused on red mullet (*Mullus barbatus*) in northern Spain (GSA 6) and the Adriatic (GSAs 17-18): species distribution models, marine heatwaves, fleet behaviour and a vulnerability index. The group's scripts were collected from a shared Google Drive, cleaned, reproduced and extended. See its [README](climate-env-ais/README.md). | [Report](https://theophilemt92.github.io/gfw-med-data-lab/climate-env-ais/Quarto_report_CLIMATE-ENV-AIS.html) · [Slides](https://theophilemt92.github.io/gfw-med-data-lab/climate-env-ais/Quarto_slides_CLIMATE-ENV-AIS.html) · [Section 2c slides](https://theophilemt92.github.io/gfw-med-data-lab/climate-env-ais/Quarto_slides_2C_red_mullet.html) |
| [`my-pre-work/`](my-pre-work/) | Preliminary analyses prepared before the Lab (AIS fishing effort and Sentinel-1 SAR vessel detections across the Mediterranean, 2017-2024). Not used at the workshop; kept as a record. See its [README](my-pre-work/README.md). | [Report](https://theophilemt92.github.io/gfw-med-data-lab/my-pre-work/index.html) |

## How the workshop work was produced

1. The working group designed and ran analyses around the table and shared R scripts, data, figures and documents on a Google Drive.
2. The Drive was read and curated with the help of AI (Claude): paths fixed, errors corrected, results reproduced, unfinished analyses continued and discussion points flagged.
3. Everything was committed to this repository.
4. A Quarto report presents methods, results and discussion points and archives all analyses.
5. Quarto slides read the report's figures and numbers, so the presentation stays in sync with it.

## Data

Raw and intermediate data are not tracked (`data/` folders are listed in `.gitignore`): they come from MEDITS (JRC), Copernicus Marine and Global Fishing Watch, and from the working group's shared Drive. Each folder's README says which files are needed to re-render its report. A Global Fishing Watch API token (`GFW_TOKEN`) is needed in `.Renviron` for steps that call the API.
