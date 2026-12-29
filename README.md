# PHI Shield

PHI Shield helps identify and mask sensitive text before AI use. This repository hosts the [website](https://phishield.dev/) and [release downloads](https://github.com/roniamiel111/phishield-site/releases).

- [Try three synthetic privacy exercises](https://phishield.dev/synthetic-note-lab.html) with no installation.
- [Open the demo](https://phishield.dev/demo.html) using fictional text only.
- [Install the local proxy](https://phishield.dev/install.html) or explore [the Python package](https://pypi.org/project/phi-shield/).
- [Run an offline test](https://phishield.dev/python-phi-detection.html) and [review the workflow](https://phishield.dev/resources.html).

## Practice with synthetic examples

- [Try the Hugging Face exercise](https://huggingface.co/spaces/RoniAmiel/phi-shield-synthetic-review) — Compare three fictional strings to spot a missed identifier. No installation or text entry required.
- [Watch the error log walkthrough on YouTube](https://www.youtube.com/watch?v=ABL8h8smM8U) — See how a fictional email can reappear in a log after masking.
- [Run the Python logging test on DEV](https://dev.to/roni_h_amiel/catch-a-synthetic-identifier-hiding-in-a-python-exception-3kn) — Use a synthetic marker to check whether a traceback exposes input that the log message omits.

Review output for missed identifiers and changes in meaning. Reversible masking alone does not establish HIPAA de-identification.
