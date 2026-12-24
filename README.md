# Critical Times for Local Controllability and Steady-State Transfer of a Water Tank

**[Download Lean proofs v2.0.0](https://github.com/liuzhaobo-site/coron-water-tank-lean/releases/download/v2.0.0/WaterTank-v2.0.0.zip)** · [Release notes and checksum](https://github.com/liuzhaobo-site/coron-water-tank-lean/releases/tag/v2.0.0)

Use the linked ZIP for verification. GitHub’s automatic source archives do not include the proof modules.

SHA-256 `bbc4a824a2d624753124157f284795d5ee4386b16d11896a193c874d9e220e15`

**Feizheng Huang and Zhaobo Liu** · Lean 4.35.0 · Release v2.0.0

This archive contains the Lean proofs, the corresponding paper (manuscript.pdf),
the verification script and a pinned archive of external sources. The paper uses
the SIAM layout. The arXiv v3 source uses a different layout with the same
mathematical text and equation numbers. Use theorem numbers rather than page numbers.

The system labeled (1.6) in the comments of `CoronCritical/CriticalParameters.lean` in the external dependencies is equation (1.5) in the current paper.

## Where to start

Open lean/AuditOfficial.lean for the main statements and their axiom checks.
The declarations below are in the CoronCritical.Submission namespace.
Paths in the table are relative to lean/WaterTankV27/.

| Paper | Declaration | File |
|---|---|---|
| Definition 1.1 | spatialNorm, stateSize, small, admissible, connects, C, S | Submission.lean |
| Theorem 1.2, unique critical pair and infimum | critical_pair, local_time_infimum | Submission.lean |
| Theorem 1.2, local controllability iff T > 2 + d_c | exact_local_classification | SubmissionFull/SubmissionExactManuscriptClassification.lean |
| Theorem 1.2, one direction and tolerance for all subcritical and critical times | uniform_unreachable_ray_via_submission_weighted_flux | SubmissionFull/SubmissionWeightedRay.lean |
| Theorem 1.3, transfer iff T > 2 | exact_transfer_classification | SubmissionFull/SubmissionExactManuscriptClassification.lean |
| Theorem 1.3, rigidity at T = 2 with gradient bound at most 10⁻⁶ | exact_rigidity_at_two | SubmissionFull/SubmissionExactManuscriptClassification.lean |

For additional results see lean/AuditFormulaDetails.lean, including
CoronCritical.proposition_A1_weak. For the explicit bounds in (A.1) see
CoronCritical.SubmissionFull.submission_appendix_bounds_via_tent in lean/AuditOfficial.lean.

## Reproduction on Windows x64

Use 64-bit Windows, PowerShell, Python 3.11 or later, Git, tar.exe and
[Elan](https://github.com/leanprover/elan). Use a short writable path.
Run `py -3 --version` to check that the Python launcher selects Python 3.11 or later.
If `py` is unavailable or selects an older version, replace `py -3` in step 3 with
`& 'C:\path\to\python.exe'`, using the actual path to Python 3.11 or later.
The verifier checks the exact Windows release of Lean 4.35.0
(commit eb6cafb7290e8bd5f2937522d8d804f58f02bafc).
Run the commands in the same PowerShell session. Stop if any command fails.

### 1. Extract the release and the external project

Start in the directory containing the downloaded WaterTank-v2.0.0.zip.
Choose a new working directory. The second archive contains the locked sources,
including Mathlib. Keep the hidden .lake directory and file contents intact.

```powershell
$work = 'C:\wt2'
New-Item -ItemType Directory -Path $work -ErrorAction Stop
tar.exe -xf .\WaterTank-v2.0.0.zip -C $work
$root = Join-Path $work 'WaterTank-v2.0.0'
tar.exe -xf "$root\evidence\Coron_7_1_Lean_20261122.zip" -C $work
$project = Join-Path $work 'Coron_7_1_Lean_20261122\lean'
Set-Location $project
elan toolchain install leanprover/lean4:v4.35.0
$lean = (elan which lean).Trim()
& $lean --version
```

### 2. Prepare external dependencies

Build the external project first. The full build can take substantial time and
disk space. Do not run lake update. If you already have an exact build of this
pinned external project you may use its lean directory as $project instead.
It must not contain compiled WaterTankV27 modules.

```powershell
lake --fail-fast build CoronA CoronCritical FixedPointTheorems
if ($LASTEXITCODE -ne 0) { throw 'External build failed' }
```

### 3. Compile the proofs and run the audits

Use a fresh output directory for each run. Leave Python assertions enabled.
One job reduces peak memory use. The script accepts one to four jobs.

```powershell
Set-Location $root
$out = Join-Path $work 'results'
py -3 -X utf8 verify.py --project "$project" --lean "$lean" --output "$out" --jobs 1
if ($LASTEXITCODE -ne 0) { throw 'Verification failed' }
Get-Content -Encoding UTF8 "$out\summary.json"
Get-Content -Encoding UTF8 "$out\logs\AuditOfficial.log"
```

The script checks file hashes and four external configuration files, compiles
715 local modules in dependency order and runs 22 audit files. The module
summary is written before the audits. Check the final exit code and the audit
logs as well. The individual module records are in status.json.

## Interpreting the checks

The recorded Windows run for these exact proof and audit sources passed
715 module builds and 22 audits. Its 832 axiom reports listed only propext,
Classical.choice and Quot.sound. Inspect the lists in logs/Audit*.log.
The script checks Lean exit codes, but does not enforce an axiom allowlist.
The recorded run used prebuilt external dependencies. The preparation commands
above describe how to build those dependencies from source. They were not
rerun on a fresh Windows installation for this repackaging.

Lean checks the formal statements. Correspondence with the paper requires
comparing the definitions and quantifiers. SOURCE_MANIFEST.json records hashes
of the packaged files other than the manifest itself. The release checksum
covers the complete archive.
