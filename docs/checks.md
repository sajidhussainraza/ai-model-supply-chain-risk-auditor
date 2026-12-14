# Checks

## Model provenance not verified

Key `provenance_verified`, severity critical, weight 20. Unknown-origin weights can carry backdoors no prompt test will find. Fix: Verify publisher identity and download source for every model.

## Weight signatures not checked

Key `weights_signature_checked`, severity critical, weight 16. Unsigned weights can be swapped in transit or storage. Fix: Verify signed hashes before loading any model artefact.

## Unsafe serialisation format in use

Key `safe_serialisation_format`, severity high, weight 16. Pickle-based formats execute code on load. Fix: Require safetensors or equivalent non-executable formats.

## Dataset lineage not documented

Key `dataset_lineage_documented`, severity high, weight 12. Poisoned or unlicensed training data becomes your liability. Fix: Document dataset sources, licences and filtering steps.

## No vulnerability scan of the stack

Key `vulnerability_scan_done`, severity medium, weight 12. Inference libraries carry known CVEs attackers reuse. Fix: Scan model, runtime and dependencies before deployment.

## Licence not reviewed

Key `licence_reviewed`, severity medium, weight 8. Model licences restrict commercial and derivative use. Fix: Record licence terms and confirm your use case complies.

## No pre-deployment evaluation

Key `evaluation_before_deploy`, severity medium, weight 10. Untested models fail safety and quality gates in production. Fix: Run safety, bias and task evaluations against acceptance criteria.

## Version not pinned for rollback

Key `rollback_version_pinned`, severity low, weight 6. Silent model updates change behaviour without review. Fix: Pin exact versions and keep a tested rollback artefact.
