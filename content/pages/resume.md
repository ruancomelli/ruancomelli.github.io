+++
title = "Résumé"
template = "info-page.html"
path = "/about/resume"
+++

Thank you for your interest in my résumé! In the [Full Résumé](#full-resume) section, you'll find a detailed overview of my professional experience, education, and skills, written in a free-form and narrative style. Alternatively, if you're looking for a more concise, single-page version, you can find it in the [Short Résumé](#short-resume) section.

Or you can download a PDF version:

<div class="quick-links-grid">

<a href="/pdfs/resume/en.pdf" class="quick-link-card">
    <h3 class="quick-link-title">
        <span class="quick-link-icon">📄</span>
        Résumé PDF (English)
    </h3>
    <p class="quick-link-description">
        Professional experience and skills • Last updated on Nov 5, 2025
    </p>
</a>

</div>


<!-- 
Or you can pick a PDF version to download:

<div class="quick-links-grid">

<a href="/pdfs/resume/rust.pdf" class="quick-link-card">
    <h3 class="quick-link-title">
        <span class="quick-link-icon">🦀</span>
        Rust-focused
    </h3>
    <p class="quick-link-description">
        Systems development and static analysis
    </p>
</a>

<a href="/pdfs/resume/python.pdf" class="quick-link-card">
    <h3 class="quick-link-title">
        <span class="quick-link-icon">🐍</span>
        Python-focused
    </h3>
    <p class="quick-link-description">
        Generative AI and web development
    </p>
</a>

</div> -->

---

# Full résumé

## Canonical (Jan 2026 - Present)

In January 2026, I joined [Canonical](https://canonical.com/) as a Software Engineer on the Ubuntu Runtimes team, focusing on the Rust toolchain and Ubuntu distribution engineering.

Most of my day-to-day work revolves around keeping the Rust compiler and ecosystem up to date and reliable across Ubuntu releases, from current development releases back to LTS releases such as Jammy (22.04), Noble (24.04) and Resolute (26.04). This includes packaging and backporting new compiler versions alongside core tooling like `rustc`, `cargo`, `clippy`, `rustfmt`, `rustdoc`, `rust-src`, and `rust-miri`, as well as debugging build failures (FTBFS) and `autopkgtest` regressions across architectures including `x86_64`, `armhf`, `riscv64`, and WASI.

Beyond the Rust toolchain, I contribute broadly to the Ubuntu archive, unblocking package migrations, fixing bugs across Python, C/C++, and Go packages, managing Launchpad merge proposals and PPAs, and sending patches upstream to Debian and open-source maintainers. I also work on cloud-native delivery, creating and maintaining [Chisel](https://github.com/canonical/chisel-releases) slice definitions for the Rust toolchain to enable minimal Ubuntu container images.

Along the way, I enjoy investing in developer productivity and the broader community: improving internal packaging and backporting automation, integrating AI/LLM workflows into daily engineering tasks like code reviews and backport analysis, writing official Ubuntu documentation, sharing progress updates on Ubuntu Discourse, mentoring teammates, and helping evaluate technical candidates.

<!-- TODO: add remaining sections of full résumé -->
<h1 style="text-align: center">
🚧 Under Construction 🚧
</h1>

---

# Short résumé

<div style="text-align: center">

Ruan Cardoso Comelli • [LinkedIn](https://www.linkedin.com/in/ruancomelli) • [Email](mailto:me@ruancomelli.com) • [Website](https://www.ruancomelli.com) • Florianópolis, SC - Brazil

</div>

## Work experience

### Software Engineer

**[Canonical](https://canonical.com/) • Jan 2026 - Present**

- Package, upgrade, and backport Rust toolchains across Ubuntu current and LTS releases
- Debug and resolve package build failures (FTBFS) and `autopkgtest` regressions across multiple architectures
- Contribute to the Ubuntu archive by unblocking package migrations, fixing bugs across Python, C/C++, and Go packages, and sending patches upstream to Debian and open-source projects
- Create and maintain Chisel slice definitions for the Rust toolchain to enable minimal Ubuntu container images
- Extend internal backporting automation, integrate AI/LLM workflows for code review and diff analysis, author official Ubuntu documentation, and evaluate technical interviews

### Senior Software Engineer

**[Intellectsoft](https://www.intellectsoft.net/) • Aug 2025 - Jan 2026** _(contractor)_

- Designed and implemented a new API to enable quick comparison of different GenAI models
- Investigated and resolved critical issues in the backend systems of multiple existing applications, enabling deployment of 5 previously blocked apps to production
- Developed RAG capabilities for a QnA agent, including building an ETL pipeline, integrating a vector DB and implementing the retrieval logic

### Senior Software Engineer

**[Waivern](https://www.waivern.com/) • Feb 2025 - Jan 2026** _(freelance)_

- Led initial development of [an open-source framework](https://github.com/waivern-compliance/waivern-compliance) for GDPR/AI Act compliance analysis
- Designed a modular plugin system to support extensibility across diverse legal and technical use cases
- Advised as a technical consultant: reviewed system design, contributed selectively, and helped guide the long-term engineering direction

### Senior Software Engineer

**[Sourcery AI](https://sourcery.ai/) • Nov 2021 - Feb 2025**

- Developed LLM-powered AI agents for automated [code reviews](https://docs.sourcery.ai/Code-Review/) and [bug fixing](https://sourcery.ai/production-issues)
- Re-architected an event-driven GitHub/GitLab bot infrastructure supporting [natural language comment commands](https://docs.sourcery.ai/Code-Review/#interacting-with-sourcery)
- Owned and implemented features like automated [PR titles and summaries](https://docs.sourcery.ai/Code-Review/#pr-summary), [Mermaid diagram visualization](https://docs.sourcery.ai/Code-Review/#review-guide), and security-focused reviews — all widely adopted and loved by users
- Built evaluation datasets and scripts for AI-generated patches, using LangSmith for testing and observability
- Improved our [CLI](https://docs.sourcery.ai/Coding-Assistant/Guides/Getting-Started/Command-Line/), [GitHub Action](https://docs.sourcery.ai/Coding-Assistant/Guides/Getting-Started/CI/), and [IDE extensions](https://docs.sourcery.ai/Coding-Assistant/Guides/Getting-Started/VSCode/) to streamline workflows and increase adoption
- Led codebase modernization efforts; replaced Isort, Black and PyLint with Ruff; upgraded Python/runtime dependencies for a smoother dev experience
- Enhanced our internal static analysis and refactoring engine; added linting and refactoring rules

### Tech Lead

**[Elint Tech](https://www.elint.io/en) • Dec 2020 - Nov 2021**

- Led a team of 4 engineers in developing a proof-of-concept for automated PDF data extraction, successfully delivering a solution that was adopted by the client
- Architected and implemented a custom OCR solution that outperformed popular commercial tools, including Google Vision, by combining Tesseract with modern open-source, state-of-the-art models
- Designed and implemented serverless document processing pipelines using infrastructure-as-code on AWS

## Skills

- **Programming Languages:** Python (extensive experience), Rust (production & toolchain maintenance), C/C++ & Go (familiar), Shell scripting (Bash)
- **Systems & Packaging:** Ubuntu/Debian packaging (`dpkg`, `debuild`, `dh-cargo`, `lintian`), Rust toolchain (`rustc`, `cargo`, `clippy`, `rustfmt`, `rustdoc`, `rust-miri`), Launchpad, PPAs, `autopkgtest`, [Chisel](https://github.com/canonical/chisel-releases) (container slicing)
- **Operating Systems:** Linux (Ubuntu, 9+ years personal/professional), Windows (familiar)
- **AI & Data:** Agentic AI, RAG, MCP; Pydantic, PydanticAI, LangChain, LangSmith, LangGraph; LLM integration, prompt/context engineering, model evaluation; TensorFlow, PyTorch, OpenCV; NumPy, Pandas, Polars
- **Backend & DevOps:** [UV](https://docs.astral.sh/uv/), Pipenv; Click, Typer, MkDocs, Sphinx; SQLAlchemy, Alembic; CI/CD, Git, GitHub, GitHub Actions, Pre-commit; FastAPI, Docker, GCP, AWS
- **Code Quality & Testing:** Ruff, MyPy, Tree-sitter; Pytest, CodeCov, TDD; focus on type safety, maintainability, robust test coverage, and comprehensive documentation
- **Architecture & Strategy:** Systems architecture, domain-driven design, modularization, API/service design, event-driven systems, product vision, prototyping & MVP development, user-centric design, metrics-driven decisions, emerging tech adoption, stakeholder collaboration
- **Communication & Collaboration:** Clear verbal & written communication, async/sync collaboration, active listening, excellent mentor-level code reviews, user & dev documentation, meeting facilitation, cross-functional teamwork
- **Mindset:** Critical thinking, adaptability, proactivity, continuous learning, positive attitude
- **Open Source Projects:** Contributed to the [Rust compiler](https://github.com/rust-lang/rust/pull/141521), Ubuntu/Debian packaging, and [Chisel slice definitions](https://github.com/canonical/chisel-releases). Created [Brag AI](https://www.ruancomelli.com/brag-ai/) (still v0.X!), a CLI tool that turns Git commits into polished achievements using LLMs. Open-sourced Master's deep learning research in [Boiling Learning](https://github.com/ruancomelli/boiling-learning).
- **Languages:** English (professional), Portuguese (native)

## Education

### Master's in Mechanical Engineering

**[Universidade Federal de Santa Catarina](https://en.ufsc.br/) • 2019 - 2023**

- Built and trained AutoML-optimized Convolutional Neural Networks (CNNs) for pool boiling heat flux estimation on 200,000+ images
- Reduced prediction error by 73–80% with models up to 96% smaller than the previous state-of-the-art
- Published in Elsevier's Applied Thermal Engineering: [Paper](https://doi.org/10.1016/j.applthermaleng.2024.124040) | [Thesis](https://repositorio.ufsc.br/bitstream/handle/123456789/249851/PEMC2305-D.pdf)

### Bachelor's in Mechanical Engineering

**[Universidade Federal de Santa Catarina](https://en.ufsc.br/) • 2014 - 2018**

- Worked as a junior researcher for 2.5 years, developing numerical simulators in C++ for computational fluid dynamics
