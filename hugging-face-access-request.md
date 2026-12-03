# Hugging Face access request for an open-weight model proof of concept

## 1. Role, need for access, and impact if access is unavailable

I am a backend engineer evaluating open-weight models for two proofs of concept on existing internal GPU infrastructure. I am requesting download-only access from the designated non-production environment to Hugging Face for approved model weights, tokenizers, and configuration files. Fine-tuning and inference will take place on internal infrastructure. No production data, customer records, or proprietary source code will be sent to Hugging Face.

- **Name-list screening.** Use LoRA adapters to fine-tune a model on synthetic name-match examples. Evaluate whether the model can help reviewers distinguish likely false positives from alerts that merit review. Compare false-positive rates and recall for true matches against a baseline on held-out synthetic examples. The proof of concept will make no live screening decisions.
- **Long-running batch jobs.** Try deep code reviews, checks for potential security vulnerabilities, and documentation reviews on synthetic or approved public material. These jobs can read large amounts of code and documentation and make repeated model calls over many steps, which can make API token costs add up quickly. We want to see if models running on our existing GPUs can produce useful results at a fraction of the API cost.

Without access to the required model artifacts, the evaluation would be delayed and we could not measure whether existing GPU capacity can support these workloads. Local inference avoids external per-token API charges and requires no new GPU purchases for the proof of concept. GPU time, storage, and engineering effort still contribute to the total cost.

## 2. Why alternatives do not meet the need

A hosted model API may be useful as a benchmark, but it does not provide the model weights needed to test local LoRA fine-tuning or measure batch performance and resource usage on our existing GPUs. It would also incur usage charges for long-context requests. If an approved internal artifact mirror or managed import service can supply the same model versions and files, it can meet the requirement. The requested exception covers the case where those artifacts are unavailable through an approved internal route.

## 3. Anonymous project name

Open-Weight Model Evaluation PoC

## 4. Wildcard URL justification

The requested URL pattern is `https://huggingface.co/*`. The wildcard covers paths on the `huggingface.co` host. Hugging Face’s download client uses model- and revision-specific paths to look up repository metadata and retrieve multiple files, including model weight shards, tokenizers, and configuration files. A single static URL cannot cover those requests, and the full set of individual URLs depends on the approved model repositories and revisions selected during the proof of concept. The requested use is limited to downloading approved model artifacts from the designated non-production environment. All fine-tuning and inference will run internally, with no uploads to Hugging Face.

## 5. Line Manager or Managing Director change

Not Applicable

## 6. Summary and business justification

Request download-only access to `https://huggingface.co/*` from a designated non-production environment to obtain approved open-weight model artifacts. The proof of concept will use existing internal GPUs to evaluate LoRA-assisted name-list alert triage on synthetic data and run long-context batch jobs for deep code reviews, defensive vulnerability checks, and documentation reviews on synthetic or approved public material. These jobs can consume many tokens over repeated model calls. The goal is to see whether existing GPUs can deliver useful results at a fraction of the API cost. No production data will be used. With the required approvals, a future use case could process sensitive data on our own infrastructure, keeping the data within the internal environment and avoiding transfer to external model APIs. Running models internally avoids external per-token inference charges and allows us to estimate the cost and feasibility of broader authorized use.

---

The manager response assumes the default approver on page one was retained.
