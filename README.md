# SMB v2.0 on Amazon SageMaker

Read the [v4 model card](MODEL_CARD.md) for the intended use, input requirements,
and guidance on interpreting scores.

This repository documents the inputs and outputs of the SMB v2.0
Marketplace model. OS refers to overall survival; TTNT refers to time to next
treatment or death. The repository contains documentation, synthetic examples,
and a notebook for using a subscribed model package. The public multimodal
walkthrough includes a selection manifest and a preparation helper that download
deidentified clinical data and images from their public providers. This repository
contains no private patient data.
The walkthrough includes eight recorded AWS inference responses and code to
compare your results with that run.

Start with the [public multimodal notebook](public_multimodal_walkthrough.ipynb).
It prepares clinical data and images for two public patients, submits eight
requests in one batch, verifies the responses, and cleans up the AWS resources.
The [walkthrough](PUBLIC_DATA_WALKTHROUGH.md) includes setup instructions and
explains how to prepare your own patient data.

- [Run the public multimodal notebook](public_multimodal_walkthrough.ipynb)
- [Read the step-by-step walkthrough](PUBLIC_DATA_WALKTHROUGH.md)
- [Request format and options](MODEL_CARD.md#requestjson-schema)
- [Patient data formats](MODEL_CARD.md#patient-data-formats)
- [Real-time inference](MODEL_CARD.md#real-time-inference)
- [Batch Transform](MODEL_CARD.md#batch-transform)
- [Output format](MODEL_CARD.md#output-format)
- [Optional synthetic endpoint example](sagemaker_quickstart.ipynb)

## Notebook setup

Follow [the setup instructions](PUBLIC_DATA_WALKTHROUGH.md#2-set-up-the-notebook)
and open [public_multimodal_walkthrough.ipynb](public_multimodal_walkthrough.ipynb).
Fill in your AWS settings and run the cells in order.

For a small endpoint example, use
[sagemaker_quickstart.ipynb](sagemaker_quickstart.ipynb). It constructs synthetic
EHR data in memory and demonstrates both endpoint inference and Batch
Transform. This alternative creates an endpoint as well as a batch job.
Run its cleanup cell to remove both sets of resources when finished.

## Get help

See [Get help](SUPPORT.md) for the issue tracker, private product support, and
the diagnostics to include. For account setup, use [AWS permissions](AWS_SETUP.md).
