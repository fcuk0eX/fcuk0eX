# Yasin Jones

I build and debug systems from the command line: Linux, Python, and the tools that keep them running. I am now building applied AI engineering skills in public: local language models, retrieval-augmented generation (RAG), evaluation, and MLOps. Each project below has a dated build log, decisions and lessons learned.

## Projects

| Project | What it is | Dates | Status |
|---|---|---|---|
| [prompt-grading](https://github.com/fcuk0eX/prompt-grading) | Python grader for prompt output: gates, weighted checks, human review sheets and calibration against labelled examples. Standard library only. | Nov 2026 to Dec 2026 | Public, MIT licence |
| [88x2bu fork](https://github.com/fcuk0eX/88x2bu-20210702) | Linux 7.2 build fixes for the Realtek RTL8822BU Wi-Fi driver. Tested on Kali Linux (kernel 7.2.15): joins a 5 GHz network, passes traffic, runs monitor mode and packet injection on 2.4 and 5 GHz. | Nov 2026 to Dec 2026 | Public fork, README records test results |
| [fbscrape](https://github.com/MEOMcGill/fbscrape) | Python scraping library for social-media research. I contributed fixes to the hybrid capture path (pull requests #35 and #36, submitted 22 Dec 2026). | Dec 2026 | Contributor |
| [portfolio site](https://yasinjones.is-a.dev/) | Plain HTML, CSS and JavaScript portfolio, deployed to GitHub Pages with a one-step deploy script. | Oct 2026 | Live |
| [humble-networks](https://foetstech.github.io/humble-networks/) | Website for a small network-installation and IT support business in Cape Town. Versioned releases with automated browser tests (Playwright and Chromium). | Nov 2026 to Dec 2026 | Live |

## Skills, with the evidence

- **Python**: the grader above, and the scraping library contributions.
- **Linux and the kernel**: out-of-tree driver porting and DKMS builds, debugging against kernel headers, monitor mode and packet injection tests.
- **Shell and automation**: Bash scripts with timestamped logs, backups before every edit, and checks before reporting success.
- **Git and GitHub**: repository hygiene, pull requests, and release and publish workflows.
- **Testing**: automated browser tests for a live site; calibration tests for a grader.
- **Networking**: routers, VLANs, VPN and monitoring for home and small-office setups.

## Building now (in progress, tracked in the open)

- A retrieval-augmented question-answering API in FastAPI, with Docker and automated tests.
- An ML pipeline with scikit-learn and PyTorch, tracked in MLflow, with drift checks.
- Kubernetes deployment on a local cluster, then one service on a free cloud tier.
- My local language-model work, which will be published once it is cleaned of internal detail.

## How I work

- Every change is backed up first, checked against its backup, and recorded in a dated changelog.
- Commits use a GitHub no-reply identity. Pushes go only to my own forks, never to upstream projects.
- Each project keeps a build log, its decisions, and its lessons learned.
- Continuous integration runs the test suite on every push.

## Recent verified results

- Portfolio site redesign (dark palette, icon buttons, Inter and JetBrains Mono) merged to `main` on the portfolio repo.
- local-llm-rag-lab 0.2.0: FastAPI service, Docker compose, pinned dependencies, and a green CI run on the latest commit.
- Storage check: hashed 185 GiB across 175 files with SHA-256, with zero hash errors.

Every step is recorded in the repo's `docs/BUILD-LOG.md`.
