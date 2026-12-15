# How versions are tracked

The aim is that anyone can check that each analysis was planned before it was run,
and can rerun exactly the code behind each published result.

## 1. Pre-registrations
1. Draft the plan in `prereg/drafts/` (ignored by git, so drafts stay private).
2. When final, export it to PDF and copy it to `prereg/` as
   `prereg_<RQ>_v<major>.<minor>.pdf`, e.g. `prereg_RQ1_v1.0.pdf`.
3. Record its hash:
   ```bash
   shasum -a 256 prereg/prereg_RQ1_v1.0.pdf >> prereg/HASHES.txt
   ```
4. Commit, then tag the commit and push the tag:
   ```bash
   git add prereg/ && git commit -m "Pre-register RQ1 v1.0"
   git tag -a prereg-RQ1-v1.0 -m "RQ1 pre-registration, ResearchBox box <number>"
   git push origin main --tags
   ```
5. Upload the same PDF to ResearchBox, and paste the SHA-256 hash and the
   tag name into the box description. Both timestamps (ResearchBox and git)
   must come before any outcome model is run.
6. Any later change gets a new version (`v1.1`), a new hash and tag, and an
   entry in `prereg/DEVIATIONS.md` explaining what changed and why.

## 2. Analysis code
- Work on short-lived branches and merge into `main`.
- Tag the exact commit behind every result that leaves the repository:
  `paper1-submitted-v1`, `paper1-revision-v2`, `transfer-of-status`, `confirmation-of-status`.
- R package versions are locked with `renv` (`renv.lock`) and Python with `requirements.txt`;
  random seeds are set at the top of every script.
- At each paper submission, create a GitHub release from the tag; archiving the release
  on Zenodo gives it a DOI to cite in the paper.

## 3. What never enters the repository
DHS microdata, GPS coordinates and any cluster-level derived file (see `.gitignore`).
These stay on encrypted university storage and the Oxford ARC cluster.
