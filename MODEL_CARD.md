# SMB v2.0 model card for AWS Marketplace release v4

**SMB-v2** is the latest version of the Standard Model, Standard Model Bio's
clinical world model for oncology. It reads a patient's history the way a care
team does (as one story that unfolds over time, across many kinds of data) and
estimates where that patient is heading, including how that may change with
treatment.

In its current sagemaker deployment, SMB v2.0 supports oncology research that compares
patients by their risk of an earlier event. Each SageMaker request selects one
of two outcomes.

| Task | Event being ranked |
| --- | --- |
| Overall survival (OS) | Death after the observation cutoff. |
| Time to next treatment or death (TTNT) | The start of a new line of cancer treatment or death, whichever comes first. The benchmark uses the start of first systemic treatment as the cutoff. |

## Why we built it

A cancer patient's record is not one document. It is years of visits, lab results, treatments, scans, pathology slides, and genomic reports, each arriving on its own schedule. Most clinical AI looks at one of these at a time, or at a single snapshot of the patient.

The questions that matter in oncology are about the future, and about choices: *How is this patient likely to do? How soon might they need a change in therapy? What does the course of disease look like from here, and how might it differ under another treatment plan?*

We built SMB-v2 to answer those questions from the whole record. It treats a patient as a trajectory rather than a snapshot, and it treats treatment as something that changes that trajectory rather than as one more data point.

## How to read a prediction

Compare scores across patients for the same task and model version.
**A smaller score means higher risk of an earlier event.** For example, the
model ranks a patient with an OS score of 100 at higher risk of earlier death
than a patient with an OS score of 200. Neither value tells you how
many days a patient will live or the probability of surviving to a given date.
OS and TTNT have separate scales. [Response fields and examples](README.md#output-format)

## Foundation model training data

Standard Model Biomedicine trained the SMB v2.0 foundation model on
approximately 50,000 patient records from private and public sources. The
training data included patients with bladder, kidney, lung, ovarian, pancreatic,
prostate, and uterine cancers, as well as patients with sarcoma or upper
gastrointestinal cancers.

## Inputs and deployment

Send one uncompressed TAR archive per patient and task. Include a usable
electronic health record and only information available by the observation
cutoff. Missing records or incorrect dates can change a patient's score. For
example, a lab result recorded with the wrong date can fall outside the cutoff.
Pathology slides and CT studies are optional. The model can return a
score even when it skips an image because its date or file is missing.
[Patient data requirements](README.md#patient-data-formats)

Release v4 supports real-time endpoints and Batch Transform on
`ml.g5.2xlarge` and `ml.g6.2xlarge`. Use Batch Transform for large imaging
requests. AWS completed technical validation of the v4 package. The public
walkthrough lets you check your setup by reproducing eight OS scores recorded
with v3 for two patients with lung adenocarcinoma. These checks do not establish
how well the model ranks patients at new clinical sites or in prospective use,
when predictions are made before outcomes are known.
[Public walkthrough](PUBLIC_DATA_WALKTHROUGH.md) ·
[Recorded responses](examples/public_multimodal/reference-run/README.md) ·
[Product support](SUPPORT.md)
