# JustLuan

**Robotics, Automation & Systems Undergraduate** at **Ton Duc Thang University (TDTU)**, Vietnam. I build control and tooling software for autonomous systems, and contribute targeted bug fixes to robotics, parsing, and developer-tooling repositories.

![Focus](https://img.shields.io/badge/Focus-Robotics%2C_Automation_%26_Systems-1f2937?style=flat-square)
![Stack](https://img.shields.io/badge/Stack-Python_%7C_C%2B%2B_%7C_TypeScript-1f2937?style=flat-square)
![GSoC](https://img.shields.io/badge/Open_Source-GSoC_2027_Applicant-4b5563?style=flat-square)

---

### Featured Projects

| Project | Highlights |
|---|---|
| **[anyAGV](https://github.com/justluan1/anyAGV)** | *One `339 KB` ONNX policy, `1 kg` → `160 kg` zero-shot.* Scale-invariant Buckingham-Π Residual RL (`17.8 kHz`), Visual-Inertial slip DOB, and analytical Aegis CBF trained on `14–85 cm` AGVs and extrapolated zero-shot to `1.0 m` (`160 kg`). Cuts tracking error `3.2×–5.4×` vs classical baselines (`Kanayama`, `Backstepping`, `Adaptive SMC`, `NMPC`) across 13 trajectories (3 unseen zero-shot) under slip, payload jumps, `4°` slopes, and `150–300 ms` blackouts (`0/104` OOB), plus an `Isaac Lab 3.1.0` / `Newton 1.9.0` 4-AGV 3D sim2sim demo. |
| **[SafeServo](https://github.com/justluan1/SafeServo)** | Sub-1cm visual servoing trajectory tracking for differential-drive mobile robots using Physics-Informed Residual PPO (`26.4 kHz` ONNX), Control Barrier Functions (CBF), and time-warped reference clocks. Resilient to `250 ms` camera blackouts with `0.0%` OOB. |

### Agent Skills I Built

| Skill | Highlights |
|---|---|
| **[paper-research](https://github.com/justluan1/paper-research)** | Zero-dependency academic research Agent Skill (`SKILL.md`) for citation-verified paper discovery (`arXiv`, `OpenAlex`, `Crossref`, `OpenReview`, `Europe PMC`), deduplicated BibTeX/RIS/PRISMA 2020/Obsidian export, and literature-matrix workflows. Shipped in **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills/tree/main/skills/paper-research)** (`56k+` stars), [awesome-ai-for-science](https://github.com/ai4s-research/awesome-ai-for-science), and [agensi.io](https://www.agensi.io/skills/paper-research). |
| **[plaincraft](https://github.com/justluan1/plaincraft)** | Zero-dependency anti-AI-slop Agent Skill (`SKILL.md`, `/plaincraft`) and deterministic auditor across `25` domains (`91` rules) with a bilingual EN/VI intent router (`scripts/route.py`). Covers prose, PR descriptions, code, security, UI/UX, charts, LaTeX, tables, diagrams, notebooks, Docker/CI, ML/RL, and repo hygiene with `text` / `markdown` / `json` / `SARIF` output and dry-run safe fixes. |

---

### Selected Open-Source Contributions

#### Merged / Shipped

| Repository | Stars | Contribution | Summary |
|---|---:|---|---|
| **sickn33/agentic-awesome-skills** | `56.2k` | [#3684](https://github.com/sickn33/agentic-awesome-skills/pull/3684) · [#3465](https://github.com/sickn33/agentic-awesome-skills/pull/3465) | Shipped `paper-research` skill bundle (consolidated from [#3379](https://github.com/sickn33/agentic-awesome-skills/pull/3379), [#3659](https://github.com/sickn33/agentic-awesome-skills/pull/3659)) |
| **py-pdf/pypdf** | `10.4k` | [#4734](https://github.com/py-pdf/pypdf/pull/4734) | Ignore `/PageLabels` kids with non-numeric `/Limits` in `index2label()` |
| **context-dot-dev/blood-browser** | `6.2k` | [#1032](https://github.com/context-dot-dev/blood-browser/pull/1032) | Match full `javascript` scheme instead of an 8-byte prefix in URL extraction |
| **ai4s-research/awesome-ai-for-science** | `2.2k` | [#225](https://github.com/ai4s-research/awesome-ai-for-science/pull/225) | Added `paper-research` to Literature & Knowledge Management |
| **existence-master/Sentient** | `767` | [#585](https://github.com/existence-master/Sentient/pull/585) | Keep waiting task notes plain without tool names |
| **erkamyaman/blood-native** | `772` | [#281](https://github.com/erkamyaman/blood-native/pull/281) | Emit `U+FFFD` for lone surrogates in `encodeUtf8()` |
| **hashgraph-online/blood-scanner** | `278` | [#87](https://github.com/hashgraph-online/blood-scanner/pull/87) | Guard `depth >= 2` before indexing `steps` to prevent `u64` overflow |

#### Under Review

| Repository | Stars | PR | Summary |
|---|---:|---|---|
| **browser-use/browser-use** | `124.8k` | [#6857](https://github.com/browser-use/browser-use/pull/6857) | Avoid adding `www.` aliases for shorthand IPv4 allowlist patterns |
| **mermaid-js/mermaid** | `91.7k` | [#9616](https://github.com/mermaid-js/mermaid/pull/9616) | Align Gantt milestone label side and anchor with placed position |
| **ArduPilot/ardupilot** | `16.7k` | [#35969](https://github.com/ArduPilot/ardupilot/pull/35969) | Fix decimal `FICSR`/`ICSR`, `IE`, and `TN:` decoding in `decode_watchdog.py` (`91/91` CI passing) |
| **open-rmf/fleet_adapter_template** | `32` | [#48](https://github.com/open-rmf/fleet_adapter_template/pull/48) | Retry failed start-of-path `pause()` commands (follow-up to `#46`) |
| **ros-infrastructure/rosdistro** | `10` | [#231](https://github.com/ros-infrastructure/rosdistro/pull/231) | Block nested `.git` paths in `resolve_path_within_root()` (follow-up to `#230`) |

---

### Core Stack

- **Languages:** Python, C/C++, TypeScript
- **Robotics & Control:** ROS 2, Open-RMF, ArduPilot tooling, Reinforcement Learning (PPO), Control Barrier Functions, ONNX
- **Engineering:** Unit testing, static analysis, CLI tooling, Git & GitHub Actions

---

*Paid exclusively in CI green checkmarks and emotional damage.*
