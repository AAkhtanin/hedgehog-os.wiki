# Verify the Workspace evidence on Linux

The published package records what happened when the audio service stopped. Check that the photo result survived and that the old action was refused.

## 1. Check the 18 public files

Start in a new directory with Git, GNU coreutils and awk. The pinned checkout below contains the verifier and its inputs.

```sh
git clone https://github.com/AAkhtanin/hedgehog-os.git radiolaria-workspace
cd radiolaria-workspace
git checkout --detach 0012aa19568e852d68498813a90a1f8854e09fb2
d=docs/showcase/ephemeral_workspace_v01
(
  set -eu
  cd "$d"
  test "$(awk '$2 ~ /^public_safe_package\// {n++} END {print n+0}' SHA256SUMS)" -eq 18
  awk '$2 ~ /^public_safe_package\//' SHA256SUMS | sha256sum -c -
)
```

Expect 18 lines ending in `OK`. Stop on a mismatch. The full checksum list also includes the surrounding documentation.

## 2. Run the anchored verifier

Use Python 3.11 or later. If you already have the project dependencies, use that interpreter and skip the installation block. For a fresh checkout with venv and pip, install the dependencies first. This step may need network access.

```sh
python3 -m venv .venv
.venv/bin/python -m pip install -e .
.venv/bin/python -m pip check
```

Run the following block from the repository root. It uses the local environment in `.venv` if present, or `python3`. To choose another interpreter, set `EWS_PYTHON` to its absolute path.

```sh
d=docs/showcase/ephemeral_workspace_v01
sh "$d/verify_replay.sh" \
  693fc6b5c2e8499161b40dc7bb6c22a21ca040c38325f1e657f176e9ff7bf525
```

Expected result — `ANCHORED_PASS` and exit code 0. The last argument is the reviewed publication ID. Keep it fixed. This verifies the published evidence package without rerunning the private session.

For an exact comparison, capture the verifier’s unmodified output and check it against the published [verification record](https://github.com/AAkhtanin/hedgehog-os/blob/0012aa19568e852d68498813a90a1f8854e09fb2/docs/showcase/ephemeral_workspace_v01/anchor_verification_v01.json). This is an optional second run. From the same directory, run the block as a single command.

```sh
(
  set -eu
  out=$(mktemp)
  trap 'rm -f "$out"' EXIT
  sh docs/showcase/ephemeral_workspace_v01/verify_replay.sh \
    693fc6b5c2e8499161b40dc7bb6c22a21ca040c38325f1e657f176e9ff7bf525 > "$out"
  printf '%s  %s\n' 397b8e1a1eb2b46c4359a84a11b4cce7a075ccdbda9f7e3e118b0281adfe1fae "$out" | sha256sum -c -
)
```

Expected output size is 37,950 bytes. The comparison uses `raw_stdout_sha256` inside the record. The record itself is a different file.

## 3. Inspect the recorded decision

Both files are in `docs/showcase/ephemeral_workspace_v01/public_safe_package/`. Use these JSON Pointers.

| File | JSON Pointer | Expected value |
| --- | --- | --- |
| [final_safe_execution_report_v01.json](https://github.com/AAkhtanin/hedgehog-os/blob/0012aa19568e852d68498813a90a1f8854e09fb2/docs/showcase/ephemeral_workspace_v01/public_safe_package/final_safe_execution_report_v01.json) | `/payload/safe_document/summary/facts/old_packet_refusal` | `host_current_action_not_executable` |
| [session_event_summary_v01.json](https://github.com/AAkhtanin/hedgehog-os/blob/0012aa19568e852d68498813a90a1f8854e09fb2/docs/showcase/ephemeral_workspace_v01/public_safe_package/session_event_summary_v01.json) | `/payload/safe_document/summary/photo_and_old_authority_unchanged` | `true` |

To inspect both without extra tools, run this from the repository root.

```sh
python3 - <<'PY'
import json
from pathlib import Path

root = Path("docs/showcase/ephemeral_workspace_v01/public_safe_package")
def summary(name):
    return json.loads((root / name).read_text(encoding="utf-8"))["payload"]["safe_document"]["summary"]

reason = summary("final_safe_execution_report_v01.json")["facts"]["old_packet_refusal"]
preserved = summary("session_event_summary_v01.json")["photo_and_old_authority_unchanged"]
print("old_packet_refusal =", reason)
print("photo_and_old_authority_unchanged =", json.dumps(preserved))
if reason != "host_current_action_not_executable" or preserved is not True:
    raise SystemExit("Unexpected evidence values")
PY
```

[Read the package instructions](https://github.com/AAkhtanin/hedgehog-os/blob/0012aa19568e852d68498813a90a1f8854e09fb2/docs/showcase/ephemeral_workspace_v01/README.md) · [Inspect SHA256SUMS](https://github.com/AAkhtanin/hedgehog-os/blob/0012aa19568e852d68498813a90a1f8854e09fb2/docs/showcase/ephemeral_workspace_v01/SHA256SUMS) · [Read the verifier](https://github.com/AAkhtanin/hedgehog-os/blob/0012aa19568e852d68498813a90a1f8854e09fb2/docs/showcase/ephemeral_workspace_v01/verify_replay.sh)
