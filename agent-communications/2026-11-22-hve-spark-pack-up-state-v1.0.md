# HVE Spark Pack-Up State and Restart To-Do v1.0

- **Date:** 2026-11-22 (America/Toronto)
- **Author:** HVE Knowledge Ops, on behalf of Hans
- **To:** Luna (Technical Architect) and the HVE fleet agents
- **Status:** APPROVED by Hans 2026-11-22 — frozen-state record and restart to-do. Not an authorization to update, migrate, or restart anything while the Spark is packed up.
- **Decision owner:** Hans

## 1. Purpose

FACT: On Sunday 2026-11-22 (America/Toronto) Hans is packing up the DGX Spark until the home-lab build. This note records the frozen platform state as of that pack-up, the Hermes fleet-migration midpoint, and the ordered to-do list for when Hans powers the Spark back on.

Every item below is labeled FACT, PROPOSAL, or ASSUMPTION. Nothing in this document changes live config, commits code, or authorizes an upgrade.

## 2. Snapshot (FACT, 2026-11-22, America/Toronto)

Taken from commands Hans ran on the Spark today before pack-up: `uname -r`, `apt-mark showhold`, `nvidia-smi`, `docker version`, `ollama -v`, `tailscale version`, the vLLM import in `~/.venvs/qwen3-coder-vllm`, and `fwupdmgr get-updates`.

| Item | Installed / observed |
|---|---|
| Kernel | `7.0.0-1019-nvidia` |
| Kernel holds | Five metapackages still held: `linux-headers-nvidia-hwe-24.04`, `linux-image-nvidia-hwe-24.04`, `linux-modules-nvidia-580-open-nvidia-hwe-24.04`, `linux-nvidia-hwe-24.04`, `linux-tools-nvidia-hwe-24.04` |
| OS | Ubuntu 24.04.5 LTS |
| NVIDIA driver | 580.178.04 (matches NVIDIA's current official Spark release) |
| Docker Engine | 29.6.2 |
| Ollama | 0.32.15 |
| Tailscale | 1.104.7 (upgraded from 1.98.4 before pack-up; see below) |
| vLLM | 0.29.0 in `~/.venvs/qwen3-coder-vllm` |
| Firmware | `fwupdmgr get-updates` reported **no pending updates**. Devices already at the latest available firmware from an earlier successful apply: Embedded Controller `0x03000d07`, UEFI Device Firmware `0x02009e0f`, UEFI Device Firmware `0x00000519` |

FACT (Hans, 2026-11-22): the Tailscale-only apt upgrade from 1.98.4 to 1.104.7 (`apt install --only-upgrade tailscale`) was applied before pack-up, with the kernel holds left in place. This was the only update made before pack-up; everything else waits until the Spark is powered back on (Hans, 2026-11-22).

## 3. Serving stack (FACT, as of pack-up)

LLM inference stays on the host. The Hermes container does not replace these services.

- **Arete-27B** via TensorFold image `arete-27b-tensorfold:1.2.6-r2`, bound at `127.0.0.1:8888`. Serves the default, COS (`hve-chief-of-staff`), Librarian (`hve-librarian`), and CFO (`hve-cfo`) profiles through provider `arete-tensorfold`.
- **Nemotron Nano 9B v2 NVFP4** via vLLM in system unit `hve-coder-runtime.service`, bound at `127.0.0.1:11435`. Serves `hve-coder-jr`. (The venv path `~/.venvs/qwen3-coder-vllm` is a historical name; it is the Nemotron runtime.)
- **Ollama** at `127.0.0.1:11434`, compression model `qwen3.8-distill-4b-128k`.

FACT (Hans, 2026-11-22): the serving stacks were deliberately **not** upgraded before pack-up. See §5.

## 4. Hermes and fleet-migration midpoint

FACT: The host user gateway (`systemctl --user hermes-gateway`) still runs Hermes **v0.22.2+2956.g8e93e40** (2026.9.24) and still serves default, COS, Librarian, and CFO.

FACT: Container `hermes-fleet` runs Hermes **v0.23.3**, which is the current stable release (19 Nov 2026). The image is pinned at `nousresearch/hermes-agent@sha256:3e9fe4c6ef36490f43aa0d0d80f9df64e9c92a576eee3042f1a97c8813c05355` (ARM64). One shared multiplexed gateway in that container is the agreed first target; per-profile gateways and a separate CFO container are deferred.

FACT: `hve-coder-jr` has been migrated into `hermes-fleet`. UAT was accepted on 2026-11-21 (Hans confirmed success).

ASSUMPTION / verify on power-up: the host-profile park for `hve-coder-jr` and the Hans-run host-gateway restart were **in flight and not confirmed** before pack-up. On restart, confirm whether the host `hve-coder-jr` profile is parked, whether that host-gateway restart happened, and whether COS WhatsApp and Librarian Telegram still work on the host gateway.

FACT: A plan-only CFO move into `hermes-fleet` was requested from Luna. The plan was not reviewed and the move was **not executed**. CFO remains on the host gateway. When that move is opened, cron must be disabled on the host and enabled in the container in the same step so jobs cannot double-fire.

FACT: Hermes Desktop is **not** installed on the Spark. Decision (Hans, 2026-11-21/22): after every agent has moved, Desktop will run natively on the Spark and connect to `hermes serve` inside `hermes-fleet`. Do not update host Hermes or install Desktop in the middle of the migration.

## 5. Latest-release survey (FACT, as of 2026-11-22)

Checked today against upstream releases. Newer versions exist; they are recorded here so pickup does not start from a stale list. They are **not** a to-install list.

| Component | Installed | Latest surveyed | Notes / source |
|---|---|---|---|
| Hermes Agent | v0.23.3 in `hermes-fleet` (pinned digest above) | [v0.23.3](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.3) stable (release date 19 Nov 2026) | Fleet container is already on current stable. Newer builds seen today were canary-only; do not pull them. Leave the host gateway on v0.22.2+2956.g8e93e40 until the remaining profiles move. |
| Ollama | 0.32.15 | [v0.40.17](https://github.com/ollama/ollama/releases/tag/v0.40.17) | Large jump; nothing required for current compression. Optional later, only with a post-upgrade compression check. |
| vLLM | 0.29.0 | [v0.34.0](https://github.com/vllm-project/vllm/releases/tag/v0.34.0) (16 Nov 2026); NGC [vllm 26.10](https://docs.nvidia.com/deeplearning/frameworks/vllm-release-notes/rel-26-10.html) ships vLLM 0.31.0 | Breaking in 0.34.0: Model Runner V1 removed; default `--block-size` is 64; with the extensible KV cache, `gpu_memory_utilization` defaults to 1.0. coder-jr depends on this runtime — treat as a gated home-lab project, not a quick patch. |
| TensorFold (Arete engine) | image `arete-27b-tensorfold:1.2.6-r2` | [v1.3.3](https://github.com/ashhart/TensorFold/releases/tag/v1.3.3) (21 Nov 2026) | The 1.3.x line (from [v1.3.0](https://github.com/ashhart/TensorFold/releases/tag/v1.3.0)) changed default runtime behaviour and has **not** been tested with Arete on this Spark. Four agents depend on Arete — wait. |
| Docker Engine | 29.6.2 | [29.10.0](https://docs.docker.com/engine/release-notes/29/) (16 Nov 2026) | Let DGX updates carry this. Restarting Docker would also restart `hermes-fleet`. |
| NVIDIA Container Toolkit | (not re-measured today) | [v1.20.2](https://github.com/NVIDIA/nvidia-container-toolkit/releases/tag/v1.20.2) | Same as Docker: wait for DGX-managed updates. |
| Tailscale | 1.104.7 | [v1.104.7](https://github.com/tailscale/tailscale/releases/tag/v1.104.7) | Upgraded before pack-up (Hans confirmed). Current. |
| DGX OS / kernel | 7.0.0-1019-nvidia, five holds in place | Official Spark release is still the **October 2026** release on kernel 1019 ([release notes](https://docs.nvidia.com/dgx/dgx-spark/release-notes.html)) | Ubuntu has offered newer kernels. [1024](https://forums.developer.nvidia.com/t/dgx-spark-repeatedly-rebooting-after-most-recent-update/387397) had the reboot-loop bug already recorded in [the 2026-10-31 pin note](2026-10-31-hve-luna-dgx-spark-kernel-pin-v1.0.md). [1025](https://forums.developer.nvidia.com/t/dgx-spark-kernel-7-0-0-1025-nvidia-memory-corruption-and-system-freezes/388215) has open reports of memory corruption and freezes. **Keep the holds.** Do not unpin, do not run a blanket Dashboard update or `dist-upgrade`, and do not install firmware unless `fwupdmgr get-updates` lists something new (a firmware apply needs a reboot). |

FACT / decision (Hans, 2026-11-22): do **not** update the serving stacks (vLLM, TensorFold/Arete, Ollama, Docker/toolkit, DGX kernel) before pack-up. That decision still holds at restart until Hans re-opens each upgrade as its own gated project.

## 6. Restart to-do list (PROPOSAL, ordered)

For when Hans powers the Spark back up. Hans runs sudo, `systemctl`, and any reboot himself. Luna prepares exact commands and waits for pasted output. Plan-only until Hans says GO.

1. **Power on and verify the stack comes back.** Confirm Arete on `127.0.0.1:8888`, vLLM on `127.0.0.1:11435`, Ollama on `127.0.0.1:11434`, the host user gateway (`systemctl --user hermes-gateway`), container `hermes-fleet`, Tailscale plus Serve status, COS WhatsApp, and Librarian Telegram.
2. **Confirm the coder-jr park / host-gateway restart state** left unconfirmed at pack-up (see §4). Do not assume the host profile is parked.
3. **Re-run the version snapshot** with the same commands as §2, including `tailscale version` (expect 1.104.7), and `fwupdmgr get-updates`.
4. **Re-check upstream releases** before any upgrade or unpin — especially Hermes, and the [DGX Spark release notes](https://docs.nvidia.com/dgx/dgx-spark/release-notes.html) plus kernel-issue status, before touching the five holds.
5. **Continue the fleet migration, one agent at a time, into `hermes-fleet`.** First: review Luna's CFO move plan against the standing gates (v0.23.3; only the `_config_version` config diff; session count matches the host; cron disabled on the host and enabled in the container in the same step, no double-fire; Arete `docker stats` CPU jump during a turn; privacy = counts only), then GO, CFO UAT, then park. Then move default, then COS (WhatsApp cutover), then Librarian (Telegram cutover). Prefer combining any remaining Hans-run host-gateway restart with a later cutover if one is still outstanding.
6. **After every agent has moved:** set up Hermes Desktop natively on the Spark, connected to `hermes serve` in `hermes-fleet` (loopback, Tailscale Serve only; never Funnel).
7. **Confirm the Hermes v0.23.3 pilot-2 container was torn down and archived** (not deleted). State at pack-up was not re-verified.
8. **Draft** `hermes/knowledge/2026-11-21-hve-fleet-baseline.md` from Luna's baseline, for Hans's approval before commit.
9. **Inkling 2 Mini:** Hans already authorized the weight download to `/home/hans/models/Inkling-2-Mini` (Hans runs the download). If it did not finish before pack-up, finish it, then a **plan-only** vLLM serve plus comparison against Nemotron for `hve-coder-jr`. No new model download or serve without approval.
10. **Planned upgrades, each a separate gated project** after the migration is stable — not a pack-up leftover: vLLM 0.34.0 and/or NGC vllm 26.10; TensorFold 1.3.x evaluated with Arete; Ollama 0.40.x with a compression check; Docker Engine and NVIDIA Container Toolkit only via DGX-managed updates.
11. **Backlog (do not open until the migration and Desktop are done, unless Hans says otherwise):** fold the Spark dashboard into an extended Hermes dashboard (view-only config; loopback behind Tailscale Serve); later decision on per-profile gateways and a separate CFO container; move the Arete key from the provider block to an environment variable; memory caps; Ollama `MAX_LOADED`; leftover `arete-27b_default` network; coder-jr tuning; BTCPay #55 in Q1 2027.

Note: the CFO review reminder on **2026-11-25** may fall while the Spark is down. Do not treat a missed reminder as a completed review.

## 7. Constraints carried forward

- Draft first; commit only after Hans approves. No cloud agents and no PRs for this work.
- Nothing personal in repos, logs, or prompts. CFO data stays local or on Hans's own Azure; reports use counts only.
- Every Luna or bot command that touches TensorFold/Arete `.env`, provider `api_key` blocks, or other Spark secrets must filter stdout/stderr; never print keys, `.env` contents, or merged compose environment.
- Tailscale Serve only, never Funnel. Never mount `~/.hermes` into containers. Archive, never delete.
- Do not patch Hermes core. No model downloads without approval. Every money decision needs Hans's approval.
- Targeted line edits only on hand-formatted YAML; never a YAML serializer.

## 8. Provenance

This document records the 2026-11-22 pack-up state from Hans's snapshot commands, the 2026-11-21/22 fleet-migration midpoint, Hans's decision not to upgrade serving stacks before pack-up, and the agreed Desktop direction. It does not change policy, tasking, or the decision ledger. The Tailscale upgrade is confirmed done. Remaining unconfirmed items (coder-jr park/restart, pilot-2 teardown) wait until the next power-on and must be verified then rather than inferred.
