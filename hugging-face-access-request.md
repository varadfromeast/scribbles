# Hugging Face access request for an open-weight model proof of concept

## 1. Role, need for access, and impact if access is unavailable

I am a backend engineer evaluating open-weight models for two proofs of concept on existing internal GPU infrastructure. I am requesting download-only access from the designated non-production environment to Hugging Face for approved model weights, tokenizers, and configuration files. Fine-tuning and inference will take place on internal infrastructure. No production data, customer records, or proprietary source code will be sent to Hugging Face.

- **Name-list screening.** Use LoRA adapters to fine-tune a model on synthetic name-match examples. Evaluate whether the model can help reviewers distinguish likely false positives from alerts that merit review. Compare false-positive rates and recall for true matches against a baseline on held-out synthetic examples. The proof of concept will make no live screening decisions.
- **Batch code review.** Run long-context batch reviews on synthetic code and approved public repositories. Evaluate whether the model can use context across files to identify code-quality issues and potential security defects for human review and remediation. Measure finding quality, batch throughput, and GPU hours to assess whether this could scale to authorized organization-wide reviews.
- **Cross-repository change impact.** Process proposed API or schema changes against multiple sample repositories, interface specifications, and tests. Produce a report of affected consumers, migration steps, and test gaps.
- **Incident timeline and postmortem drafts.** Combine synthetic logs, alerts, deployment events, and runbooks across services to reconstruct timelines and flag gaps for an engineer to verify.
- **Documentation consistency and migration readiness.** Compare sets of approved public or synthetic architecture documents, runbooks, and upgrade guides in batch. Identify conflicting instructions, outdated references, and missing prerequisites with pointers to the source material.

For the long-context workloads, run the same representative inputs through the internally hosted model and use an approved hosted API as a baseline where available. Compare output quality on the same review criteria, failure and retry rates, batch throughput, and cost per completed job. Estimate local cost using GPU and storage usage plus operating effort, and estimate API cost using the applicable input and output token pricing. The objective is to establish whether internal hosting can meet the required quality and throughput at a fraction of the hosted API cost.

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

Request download-only access to `https://huggingface.co/*` from a designated non-production environment to obtain approved open-weight model artifacts. The proof of concept will use existing internal GPUs to evaluate LoRA-assisted name-list alert triage on synthetic data and long-context batch jobs for code review, cross-repository change impact, incident timeline reconstruction, and documentation consistency. Batch inputs will be synthetic or approved public material. Reviewers will validate outputs, and the evaluation will compare quality, throughput, and cost per completed job against an approved hosted API baseline where available. No production data will be used. Running models internally avoids external per-token inference charges and allows us to estimate the cost and feasibility of broader authorized use.

---

The manager response assumes the default approver on page one was retained.
