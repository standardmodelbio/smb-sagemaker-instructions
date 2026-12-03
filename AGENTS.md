# SMB v2.0 on SageMaker

Use this Marketplace package for oncology research. Each request returns one patient's risk score for one outcome.

- `time_to_death` ranks the risk of earlier death after the observation cutoff.
- `time_to_next_treatment_or_death` ranks the risk of starting a new line of systemic treatment or dying, whichever comes first. The benchmark uses the start of first systemic treatment as its cutoff.

## Prepare and run a request

Package one patient and one task per uncompressed TAR. Put `request.json` at the root and patient files under `input/`. To score both outcomes, create two requests with distinct UUIDs. [Request schema](MODEL_CARD.md#requestjson-schema) · [Example TAR](examples/os.tar)

Include only information available by the cutoff, including report text and undated history. Each patient needs a nonempty `patient_characteristics.parquet` and at least one dated clinical or imaging event by the cutoff. [Guide for your own data](OWN_DATA.md)

Use the authorized AWS account and data destination. Follow the [AWS setup guide](AWS_SETUP.md), [synthetic endpoint example](sagemaker_quickstart.ipynb), or [multimodal batch walkthrough](PUBLIC_DATA_WALKTHROUGH.md).

## Report results

Within the same task and model version, **smaller `prediction` values mean higher risk**. Sort ascending to list highest risk first. When reporting a rank or percentile, name the comparison cohort and cutoff. The score gives neither a duration nor an event probability. [Output format](MODEL_CARD.md#output-format) · [Recorded AWS results](examples/public_multimodal/reference-run/README.md)
