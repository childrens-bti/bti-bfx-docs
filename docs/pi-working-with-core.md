---
icon: material/handshake-outline
---

# Working with the BTI Bioinformatics Core

This page is for Principal Investigators (PIs) who are interested in collaborating with the Brain Tumor Institute (BTI) Bioinformatics Core on a project.
See also [Services](pi-services.md) for what we offer and [Authorship Guidelines](pi-authorship-guidelines.md) for how we handle authorship and acknowledgment.

!!! tip "Ready to start?"
    [Submit a request][request-form]{ target="_blank" rel="noopener" } through our request forms.
    If you're still shaping the idea, take a look around.

---

## Getting Started

1. **Reach out early.** Fill out the appropriate form on our [Request Forms page][request-form]{ target="_blank" rel="noopener" } to tell us about your project idea, even at the conception stage.
Requests go to Bailey Farrow (Senior Bioinformatics Operations and Program Manager), so they can be logged and prioritized alongside other Core work.
Early involvement allows the Core to contribute meaningfully to study design, which is often required to meet authorship criteria (see [Authorship Guidelines](pi-authorship-guidelines.md)).
2. **Have your project details ready.** The form will ask for:
    - A brief description of the scientific question and study design.
    - The type(s) of data involved (e.g. RNA-seq, WGS/WES, single-cell, clinical/metadata) and where they currently live.
    - Anticipated timeline and any hard deadlines (e.g. grant submissions, conference abstracts).
    - Funding source for the analysis.

## File Manifests

A file manifest is a spreadsheet that lists each data file you are sending us and describes the sample it came from.
We use it to check that your files arrived intact and to link each file to the right sample.

1. **Download the template** for your data type from the table below. If you have more than one data type, fill out one manifest for each.
2. **Fill in the `Manifest Template` tab**, with one row per file. The `Data Dictionary` tab explains each column, whether it is required, and which values are allowed.
3. **Leave the Core's columns blank**, even if they are marked as required. The Core fills in every column marked `True` under `BTI Derived` in the `Data Dictionary` tab, including `participant_id`, `event_id`, and `aliquot_id`. Do not make up your own IDs for these columns; put your sample names in the `external_` columns.

    **Exception for models:** for samples from models, such as cell lines, xenografts, and organoids, fill in `parental_model_id` and `model_id`, and enter the `parental_model_id` value in `participant_id` too.

4. **Send us the manifest with your data.** If you are using the L Drive, save it alongside the raw data (see [depositing data](access.md#instructions-for-depositing-data-into-cancerimmunology-bti)).

| Data type | Template | Column details |
|---|---|---|
| WGS, WXS, or targeted panel | [Excel](https://github.com/childrens-bti/manifest-template/raw/main/excel_templates/wgs_wxs_panel_manifest_template.xlsx) | [Field guide](https://github.com/childrens-bti/manifest-template/blob/main/docs/wgs_wxs_panel_manifest_template.md) |
| RNA-seq or miRNA-seq | [Excel](https://github.com/childrens-bti/manifest-template/raw/main/excel_templates/rnaseq_mirnaseq_manifest_template.xlsx) | [Field guide](https://github.com/childrens-bti/manifest-template/blob/main/docs/rnaseq_mirnaseq_manifest_template.md) |
| TIRTL-seq | [Excel](https://github.com/childrens-bti/manifest-template/raw/main/excel_templates/tirtl_manifest_template.xlsx) | [Field guide](https://github.com/childrens-bti/manifest-template/blob/main/docs/tirtl_manifest_template.md) |
| Single cell: 10x Flex | [Excel](https://github.com/childrens-bti/manifest-template/raw/main/excel_templates/single_cell_flex_manifest_template.xlsx) | [Field guide](https://github.com/childrens-bti/manifest-template/blob/main/docs/single_cell_flex_manifest_template.md) |
| Single cell: CITE-seq, BCR, or TCR | [Excel](https://github.com/childrens-bti/manifest-template/raw/main/excel_templates/single_cell_citeseq_bcrtcr_manifest_template.xlsx) | [Field guide](https://github.com/childrens-bti/manifest-template/blob/main/docs/single_cell_citeseq_bcrtcr_manifest_template.md) |
| Spatial | [Excel](https://github.com/childrens-bti/manifest-template/raw/main/excel_templates/single_cell_spatial_manifest_template.xlsx) | [Field guide](https://github.com/childrens-bti/manifest-template/blob/main/docs/single_cell_spatial_manifest_template.md) |
| Methylation | [Excel](https://github.com/childrens-bti/manifest-template/raw/main/excel_templates/methylation_manifest_template.xlsx) | [Field guide](https://github.com/childrens-bti/manifest-template/blob/main/docs/methylation_manifest_template.md) |
| Proteomics | [Excel](https://github.com/childrens-bti/manifest-template/raw/main/excel_templates/proteomics_manifest_template.xlsx) | [Field guide](https://github.com/childrens-bti/manifest-template/blob/main/docs/proteomics_manifest_template.md) |
| Immunopeptidomics | [Excel](https://github.com/childrens-bti/manifest-template/raw/main/excel_templates/immunopeptidomics_manifest_template.xlsx) | [Field guide](https://github.com/childrens-bti/manifest-template/blob/main/docs/immunopeptidomics_manifest_template.md) |

CSV versions and the full validation rules are in the [manifest-template repository](https://github.com/childrens-bti/manifest-template).
If your data type isn't listed or you're not sure how to fill in a column, ask the Core before sending your files.

## Prioritization and Scheduling

The Core plans work in two-week sprints.
New requests are reviewed and prioritized during sprint planning, so turnaround time depends on current workload and priority relative to other active projects.
Time-sensitive requests (e.g. an upcoming submission deadline) should be flagged as early as possible so they can be accounted for in planning.

## Lead Times for Grant Consults

Grant-related requests need more lead time than typical analysis requests, since they compete with other Core commitments and often require budget or methods input from multiple staff.
Please reach out according to the following minimum lead times, counted from your **internal** (institutional) due date, not the sponsor deadline:

| Request Type | Minimum Lead Time |
|---|---|
| Grant review — specific aims and experimental details outlined, for budget assessment | 4 weeks (1 month) before internal due date |
| Grant methods writing | 8 weeks (2 months) before internal due date |

For requirements around pre-submission review of the resulting scholarly outputs (abstracts, manuscripts, etc.), see [Pre-Submission Review](pi-authorship-guidelines.md#ix-pre-submission-review-by-the-bti-bioinformatics-core).

## During the Project

- Bailey Farrow will be the primary point of contact for the project.
- Multiple engineers and scientists may play roles in the project, but one scientist will serve as lead analyst.
- Progress and blockers are tracked internally through GitHub and Airtable.<br>
**Coming soon**{ .coming-soon } real-time project tracking for PIs.
- The PI is expected to be reasonably available to answer scientific questions that affect analysis decisions, since Core staff involved in analytical judgment calls may be entitled to authorship consideration.
- The PI is expected to attend meetings related to the project.

## Before Submission

Any scholarly output (abstract, poster, presentation, preprint, manuscript, patent) that includes bioinformatics contributions should be shared with the Core for review before submission.
See [Pre-Submission Review](pi-authorship-guidelines.md#ix-pre-submission-review-by-the-bti-bioinformatics-core) for required notice periods.

### Data Deposition

Many journals require sequencing data to be deposited in a public or controlled-access repository (e.g. SRA, GEO, dbGaP) before publication.
Contact the Core well before submission so deposition can be scheduled alongside other work; repository processing can take several weeks to months before accession numbers are issued and data is deposited.
See [Data Deposition](pi-data-deposition.md) for the repositories we support and how the submission process works.
