---
icon: material/cloud-upload-outline
---

# Data Deposition

The BTI Bioinformatics Core can help deposit sequencing data to public repositories ahead of publication.
See [Services](pi-services.md) for the repositories we support, or [submit a request][request-form]{ target="_blank" rel="noopener" } to get started.

---

## SRA (Non-Human Data)

The NCBI [Sequence Read Archive (SRA)](https://www.ncbi.nlm.nih.gov/sra/docs/submit/){target="_blank" rel="noopener"} is the right place for raw, publicly shareable (non-controlled access) sequencing data such as mouse BAMs, CRAMs, and FASTQs.
It is not appropriate for human data that requires controlled access, methylation array data (IDATs), or processed data.

The PI owns the submission in the NCBI wizard, and the Core handles the data files:

1. **Core:** Fills out the SRA metadata template with the file names for your samples and sends it to you.
2. **PI:** Starts a new SRA submission, fills in the rest of the forms, and sends the Core the submission number (`SUBxxxxxxxx`).
3. **Core:** Uploads the data to the BTI SRA bucket and sends you the bucket name.
4. **PI:** Enters the bucket name in the wizard, reviews, and clicks **Submit**.

Step-by-step instructions with screenshots: [SRA Submission Instructions - Mouse](https://childrensnational.box.com/s/vat919yt8dua0nzlvf2tehho9bpowcyn){target="_blank" rel="noopener"}

---

## GEO (Non-Human Data)

The NCBI [Gene Expression Omnibus (GEO)](https://www.ncbi.nlm.nih.gov/geo/info/submission.html){target="_blank" rel="noopener"} is the right place for non-human functional genomics data, such as RNA-seq and methylation arrays.
See GEO's list of [data types it accepts](https://www.ncbi.nlm.nih.gov/geo/info/faq.html#kinds){target="_blank" rel="noopener"}.
It is not appropriate for human data that requires controlled access (see [dbGaP](#dbgap)).
If you're not sure whether your data belongs in GEO, [contact the Core](pi-working-with-core.md) before starting.

GEO requires both raw and processed data files, plus descriptive metadata.
The PI owns the GEO account, and the Core handles the data files and the submission:

1. **Core:** Pre-fills the GEO metadata spreadsheet with file information (file names, types, checksums) and sends it to you. If you're submitting more than one data type (e.g. RNA-seq and methylation), you'll get a separate spreadsheet for each.
2. **PI:** Completes the remaining fields and returns the spreadsheet(s) to the Core:
    - **Study information:** title, summary, overall design, and contributors.
    - **Wet lab methods:** e.g. DNA extraction through array scanning, or RNA-seq library prep and sequencing. If your paper's methods section is already written, share that.
    - **Per-sample information:** e.g. sex and preservation method (fresh frozen, FFPE).
    - **Externally processed files:** if processed data was generated outside the Core, add those files to the sheet. They must follow GEO's [processed data guidelines](https://www.ncbi.nlm.nih.gov/geo/info/seq.html#processed){target="_blank" rel="noopener"}.
3. **PI:** Creates a [GEO submitter account](https://www.ncbi.nlm.nih.gov/geo/submitter/){target="_blank" rel="noopener"} and adds Rehman Qureshi and Bailey Farrow as Submitters/Account Managers.
4. **PI:** Gets your personalized upload folder from the [GEO FTP upload page](https://www.ncbi.nlm.nih.gov/geo/info/submissionftp.html){target="_blank" rel="noopener"} and sends the folder name to the Core.
5. **Core:** Transfers the data files and metadata spreadsheets to GEO and creates the submission.

GEO typically issues accession numbers within 5 business days of a complete submission, but plan for at least 2 months end to end (see [Data Deposition Timelines](pi-authorship-guidelines.md#data-deposition-timelines)).

Step-by-step instructions with screenshots: [GEO Submission Instructions](https://childrensnational.box.com/s/ixv13smr5jdegb9co1dmgkucexg3d5f0){target="_blank" rel="noopener"}

---

## dbGaP

The NIH [database of Genotypes and Phenotypes (dbGaP)](https://www.ncbi.nlm.nih.gov/gap/){target="_blank" rel="noopener"} is the right place for human genomic data that requires controlled access.
You cannot register a study in dbGaP yourself. A Genomic Program Administrator (GPA) at an NIH institute or center starts the registration for you.

Plan for at least 3 months end to end (see [Data Deposition Timelines](pi-authorship-guidelines.md#data-deposition-timelines)), and contact your GPA as early as possible.

!!! warning "You need a signed Institutional Certification"
    Every dbGaP submission needs an Institutional Certification, whether or not the study is NIH-funded.
    It confirms that sharing the data is consistent with participants' consent, and it sets any limits on how others can use the data.
    After IRB review, both the PI and the Institutional Signing Official must sign it.

    For NIH grants and contracts, it is requested at Just-in-Time and must be accepted **before the award is issued**.

### Complete the Institutional Certification

1. **PI:** Downloads the right form from [Completing an Institutional Certification Form](https://grants.nih.gov/policy-and-compliance/policy-topics/sharing-policies/gds/completing-institutional-certification-form){target="_blank" rel="noopener"}. The version depends on your funding, whether samples were collected before January 25, 2015, and whether participants consented.
2. **PI:** Fills in the study information and the data use limitations, based on the language in your consent forms.
3. **PI:** Gets IRB review. If the review won't be finished in time for an NIH award, ask your program officer whether you can use the provisional form on the same page.
4. **PI:** Signs the form, then sends it to the Institutional Signing Official to sign last. Their electronic signature locks the form.

If samples came from several institutions, you can submit one certification per site, or one site can certify on behalf of all of them.
See [About Institutional Certifications](https://grants.nih.gov/policy-and-compliance/policy-topics/sharing-policies/gds/institutional-certifications){target="_blank" rel="noopener"} for details.

### Get the study registered

=== "NIH-funded studies"

    All large-scale human genomic studies funded by NIH must be registered in dbGaP, even if the data will go to another repository.

    1. **PI:** Asks your program officer who your GPA is, or finds them in the [list of GPAs](https://grants.nih.gov/policy-and-compliance/policy-topics/sharing-policies/gds/gds-ic-contacts){target="_blank" rel="noopener"}.
    2. **PI:** Makes sure the signed Institutional Certification has gone to your program officer, and sends the GPA the [basic study information](#basic-study-information).
    3. **GPA:** Starts the registration in dbGaP once the certification is approved.

=== "Studies without NIH funding"

    An NIH institute or center must agree to accept your study before it can be registered.

    1. **PI:** Chooses the institute or center closest to your research and contacts its GPA from the [list of GPAs](https://grants.nih.gov/policy-and-compliance/policy-topics/sharing-policies/gds/gds-ic-contacts){target="_blank" rel="noopener"}. For the National Cancer Institute (NCI), fill out the [NCI Data Submission Request Form (Non-NCI-Funded Study)](https://forms.cloud.microsoft/Pages/ResponsePage.aspx?id=eHW3FHOX1UKFByUcotwrBjcbADvs4RxIobADe4cxh_ZURUxNNUUzU0NTWDdGR0dLWjdPSFg4SVRDUi4u){target="_blank" rel="noopener"}.
    2. **PI:** Sends the [basic study information](#basic-study-information), the publication status, and the signed Institutional Certification. NIH can start its review without the certification, but including it speeds things up.
    3. **GPA:** Reviews the request and tells you whether the study is accepted. If it is, the GPA starts the registration in dbGaP.

    Submissions over 1 TB to SRA must have support arranged to cover the submission costs. Ask your GPA about this early.

#### Basic study information

Your GPA will need the following, and may ask for more:

- Target dates for data submission and release
- Number of participants
- Data type
- Secondary contact
- Consent groups
- Acknowledgement statement

### Submit the data

The details of this step can differ by NIH institute or center, so follow your GPA's instructions if they differ from these.

1. **PI:** Completes the study registration in dbGaP. You may get an email invitation with instructions.
2. **GPA:** Uploads the signed Institutional Certification and verifies the registration.
3. **NIH:** Sets up a study bucket for your data and sends the credentials to access it.
4. **PI:** [Submits a request][request-form]{target="_blank" rel="noopener"} and [contacts the Core](pi-working-with-core.md) to arrange bucket access. Do not put the credentials in the request form, email, Slack, or GitHub.
5. **Core:** Uploads the data files to the study bucket.
6. **PI and Core:** Fill out the metadata template from your institute or center. For example, see the [Childhood Cancer Data Initiative (CCDI) template](https://childrensnational.box.com/s/xb1q82jx1e5hnvvh3t4xerkapgkweteb){target="_blank" rel="noopener"}.
7. **PI:** Receives the study accession number, then reviews and approves the preview site. dbGaP releases the study after you approve it.

For file and metadata requirements, see the [dbGaP submission guide](https://www.ncbi.nlm.nih.gov/gap/docs/submissionguide/){target="_blank" rel="noopener"}.

Full NIH instructions: [How to Register and Submit a Study in dbGaP](https://grants.nih.gov/policy-and-compliance/policy-topics/sharing-policies/gds/register-submit-study-dbgap){target="_blank" rel="noopener"}

---

## Synapse

[Synapse](https://www.synapse.org/){target="_blank" rel="noopener"} is Sage Bionetworks' platform for sharing research data, including data on the NF Data Portal.
The Core works with the NF Open Science Initiative (NF-OSI) support team at Sage to transfer files from our AWS storage to Synapse.

!!! warning "Uploaders need a certified Synapse account"
    Everyone who uploads data must register for Synapse and pass a short certification quiz, which takes about 15 to 20 minutes.
    See [Synapse User Account Types](https://docs.synapse.org/synapse-docs/synapse-user-account-types){target="_blank" rel="noopener"}.

**What to share:** Raw data is the most valuable to other researchers. You can also share harmonized outputs as additional datasets. Per-sample files and matrices are both fine, so there is no need to reformat your data.

1. **PI:** [Submits a request][request-form]{target="_blank" rel="noopener"} to the Core and emails the NF-OSI team at [nf-osi@sagebionetworks.org](mailto:nf-osi@sagebionetworks.org) to start the submission.
2. **PI:** Completes the NF-OSI data sharing plan. List any data that must be shared under controlled access, and confirm that your IRB approval and consent forms allow sharing. See [How to Share Data](https://help.nf.synapse.org/nf-data-portal-documentation/contributing-data/how-to-share-data-an-overview){target="_blank" rel="noopener"}.
3. **NF-OSI:** Sets up your Synapse project.
4. **PI:** Gives the Core staff who will upload the data access to the project.
5. **Core:** Works with the NF-OSI team to move the files from our AWS storage, using one of these options:
    - **Bulk upload:** the Synapse Python client uploads a whole folder tree from one [manifest file](https://python-docs.synapse.org/en/stable/tutorials/python/upload_data_in_bulk/){target="_blank" rel="noopener"}. This works well for large numbers of files.
    - **Linked bucket:** Synapse registers our S3 bucket as a [custom storage location](https://docs.synapse.org/synapse-docs/custom-storage-locations){target="_blank" rel="noopener"}, so the files are added to your project without being copied.
6. **PI and Core:** Add the required metadata (annotations) to the files.
7. **PI:** Reviews the project and approves its release.

Full instructions: [How to Upload Data](https://help.nf.synapse.org/nf-data-portal-documentation/contributing-data/how-to-upload-data){target="_blank" rel="noopener"} and the [Data Contributor Checklist](https://help.nf.synapse.org/nf-data-portal-documentation/contributing-data/data-contributor-checklist){target="_blank" rel="noopener"}
