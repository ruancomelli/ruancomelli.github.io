+++
title = "Currículo"
template = "info-page.html"
path = "/pt/about/resume"
+++

Obrigado pelo interesse no meu currículo! Na seção [Currículo Completo](#curriculo-completo), você encontrará uma visão detalhada da minha experiência profissional, educação e habilidades, escrita de forma livre e narrativa. Alternativamente, se você está procurando uma versão mais concisa, de uma página, pode encontrá-la na seção [Currículo Resumido](#curriculo-resumido).

Ou você pode baixar uma versão em PDF (em inglês):

<div class="quick-links-grid">

<a href="/pdfs/resume/en.pdf" class="quick-link-card">
    <h3 class="quick-link-title">
        <span class="quick-link-icon">📄</span>
        Currículo PDF (Inglês)
    </h3>
    <p class="quick-link-description">
        Experiência profissional e habilidades • Última atualização em 5 de nov. de 2025
    </p>
</a>

</div>

<!-- Ou você pode escolher uma versão em PDF para baixar (em inglês):

<div class="quick-links-grid">

<a href="/pdfs/resume/rust.pdf" class="quick-link-card">
    <h3 class="quick-link-title">
        <span class="quick-link-icon">🦀</span>
        Focado em Rust
    </h3>
    <p class="quick-link-description">
        Desenvolvimento de sistemas e análise estática
    </p>
</a>

<a href="/pdfs/resume/python.pdf" class="quick-link-card">
    <h3 class="quick-link-title">
        <span class="quick-link-icon">🐍</span>
        Focado em Python
    </h3>
    <p class="quick-link-description">
        IA Generativa e desenvolvimento web
    </p>
</a>

</div> -->

---

# Currículo completo

## Canonical (Jan 2026 - Presente)

Em janeiro de 2026, entrei na [Canonical](https://canonical.com/) como Engenheiro de Software no time de Ubuntu Runtimes, com foco na toolchain Rust e na engenharia do Ubuntu.

Grande parte do meu dia a dia envolve manter o compilador e o ecossistema Rust atualizados e confiáveis nas diferentes versões do Ubuntu, desde versões em desenvolvimento até versões LTS como Jammy (22.04), Noble (24.04) e Resolute (26.04). Isso inclui empacotar e fazer backport de novas versões do compilador e de ferramentas da toolchain como `rustc`, `cargo`, `clippy`, `rustfmt`, `rustdoc`, `rust-src` e `rust-miri`, além de corrigir falhas de compilação (FTBFS) e regressões de `autopkgtest` em arquiteturas como `x86_64`, `armhf`, `riscv64` e WASI.

Além da toolchain Rust, contribuo de forma ampla para o repositório do Ubuntu, desbloqueando migrações de pacotes, corrigindo bugs em pacotes Python, C/C++ e Go, gerenciando merge proposals e PPAs no Launchpad e enviando patches upstream para o Debian e projetos open-source. Também atuo na entrega de software para nuvem, criando e mantendo definições de slices do [Chisel](https://github.com/canonical/chisel-releases) para a toolchain Rust, viabilizando imagens mínimas de contêineres Ubuntu.

Ao longo desse trabalho, também invisto em produtividade de engenharia e na comunidade: aprimorando ferramentas internas de automação de empacotamento e backport, integrando fluxos com IA/LLMs para revisões de código e análise de backports, escrevendo documentação oficial do Ubuntu, publicando atualizações no Ubuntu Discourse, mentorando colegas e avaliando entrevistas técnicas.

<!-- TODO: adicionar restante do currículo completo -->
<h1 style="text-align: center">
🚧 Em Construção 🚧
</h1>

---

# Currículo resumido

<div style="text-align: center">

Ruan Cardoso Comelli • [LinkedIn](https://www.linkedin.com/in/ruancomelli) • [Email](mailto:me@ruancomelli.com) • [Website](https://www.ruancomelli.com) • Florianópolis, SC - Brasil

</div>

## Experiência profissional

### Engenheiro de Software

**[Canonical](https://canonical.com/) • Jan 2026 - Presente**

- Empacoto, atualizo e faço backport da toolchain Rust entre versões atuais e LTS do Ubuntu
- Depuro e resolvo falhas de compilação (FTBFS) e regressões de `autopkgtest` em múltiplas arquiteturas
- Contribuo para o repositório do Ubuntu desbloqueando migrações de pacotes, corrigindo bugs em pacotes Python, C/C++ e Go e enviando patches upstream para o Debian e projetos open-source
- Crio e mantenho definições de slices do Chisel para a toolchain Rust, viabilizando imagens mínimas de contêineres Ubuntu
- Evoluo ferramentas internas de automação de backport, integro fluxos com IA/LLMs para revisão de código e análise de diffs, escrevo documentação oficial do Ubuntu e avalio entrevistas técnicas

### Engenheiro de Software Sênior

**[Intellectsoft](https://www.intellectsoft.net/) • Ago 2025 - Jan 2026**

- Projetei e implementei uma nova API para permitir comparação rápida de diferentes modelos de IA Generativa
- Investiguei e resolvi problemas críticos nos sistemas backend de múltiplas aplicações existentes, permitindo o deploy de 5 aplicações, anteriormente bloqueadas, para produção
- Desenvolvi capacidades RAG para um agente de perguntas e respostas, incluindo construção de pipeline ETL, integração a um banco de dados vetorial e implementação da lógica de recuperação

### Engenheiro de Software Sênior

**[Waivern](https://www.waivern.com/) • Fev 2025 - Jan 2026** _(freelance)_

- Liderei o desenvolvimento inicial de [um framework open-source](https://github.com/waivern-compliance/waivern-compliance) para análise de conformidade com a GDPR e a Regulamentação Europeia sobre IA
- Projetei um sistema modular de plugins para suportar extensibilidade em diversos casos de uso legais e técnicos
- Atuei como consultor técnico: revisando design de sistemas, contribuindo seletivamente e ajudando com a direção de engenharia de longo prazo

### Engenheiro de Software Sênior

**[Sourcery AI](https://sourcery.ai/) • Nov 2021 - Fev 2025**

- Desenvolvi agentes de IA baseados em LLM para [revisões de código](https://docs.sourcery.ai/Code-Review/) e [correção de bugs](https://sourcery.ai/production-issues) automatizadas
- Re-arquitetei uma infraestrutura orientada a eventos de bots do GitHub e GitLab, suportando [comandos de comentários em linguagem natural](https://docs.sourcery.ai/Code-Review/#interacting-with-sourcery)
- Assumi a responsabilidade por funcionalidades como [títulos e resumos de PR](https://docs.sourcery.ai/Code-Review/#pr-summary) automatizados, [visualização de diagramas Mermaid](https://docs.sourcery.ai/Code-Review/#review-guide) e revisões focadas em segurança — todas amplamente adotadas e amadas pelos usuários
- Construí datasets de avaliação e scripts para patches gerados por IA, usando LangSmith para testes e observabilidade
- Melhorei nossa [CLI](https://docs.sourcery.ai/Coding-Assistant/Guides/Getting-Started/Command-Line/), [GitHub Action](https://docs.sourcery.ai/Coding-Assistant/Guides/Getting-Started/CI/) e [extensões para IDEs](https://docs.sourcery.ai/Coding-Assistant/Guides/Getting-Started/VSCode/) para otimizar fluxos de trabalho e aumentar adoção da ferramenta
- Liderei esforços de modernização da base de código; substituí Isort, Black e PyLint pelo Ruff; mantive dependências e a própria versão do Python atualizadas para uma experiência de desenvolvimento mais produtiva
- Aprimorei nosso motor interno de análise estática e refatoração; adicionei regras de linting e refatoração

### Tech Lead

**[Elint Tech](https://www.elint.io/en) • Dez 2020 - Nov 2021**

- Liderei uma equipe de 4 engenheiros no desenvolvimento de uma prova de conceito para extração automatizada de dados de arquivos PDF, entregando com sucesso uma solução que foi adotada pelo cliente
- Arquitetei e implementei uma solução de OCR customizada que superou ferramentas comerciais populares, incluindo o Google Vision, combinando o Tesseract com modelos open-source do estado-da-arte
- Projetei e implementei pipelines serverless de processamento de documentos usando infraestrutura como código na AWS

## Habilidades

- **Linguagens de Programação:** Python (extensa experiência), Rust (produção e manutenção de toolchain), C/C++ e Go (familiar), Shell scripting (Bash)
- **Sistemas & Empacotamento:** Empacotamento Ubuntu/Debian (`dpkg`, `debuild`, `dh-cargo`, `lintian`), toolchain Rust (`rustc`, `cargo`, `clippy`, `rustfmt`, `rustdoc`, `rust-src`, `rust-miri`), [Launchpad](https://launchpad.net/~ruancomelli), PPAs, `autopkgtest`, [Chisel](https://github.com/canonical/chisel-releases) (container slicing)
- **Ecossistema Rust:** [clap](https://docs.rs/clap), [Ratatui](https://ratatui.rs/), [Crossterm](https://docs.rs/crossterm), [dialoguer](https://docs.rs/dialoguer); [Tokio](https://tokio.rs/), [Reqwest](https://docs.rs/reqwest), [Serde](https://serde.rs/), [thiserror](https://docs.rs/thiserror), [anyhow](https://docs.rs/anyhow), [tracing](https://docs.rs/tracing); [PyO3](https://pyo3.rs/), [Maturin](https://www.maturin.rs/); [Clippy](https://doc.rust-lang.org/clippy/), [rustfmt](https://rust-lang.github.io/rustfmt/), [cargo-audit](https://rustsec.org/), [cargo-deny](https://embarkstudios.github.io/cargo-deny/), [assert_cmd](https://docs.rs/assert_cmd) (veja [thermite](https://github.com/canonical/thermite) e [gitree](https://github.com/ruancomelli/gitree))
- **Sistemas Operacionais:** Linux (Ubuntu, 9+ anos de uso pessoal/profissional), Windows (familiar)
- **IA & Dados:** Agentes de IA, RAG, MCP; [Pydantic](https://docs.pydantic.dev/), [Pydantic AI](https://ai.pydantic.dev/), [LangChain](https://www.langchain.com/), [LangSmith](https://www.langchain.com/langsmith), [LangGraph](https://www.langchain.com/langgraph); integração com LLMs, engenharia de prompt/contexto, avaliação de modelos; [TensorFlow](https://www.tensorflow.org/), [Keras](https://keras.io/), [AutoKeras](https://autokeras.com/), PyTorch, OpenCV; [NumPy](https://numpy.org/), [Pandas](https://pandas.pydata.org/), [Pandera](https://pandera.readthedocs.io/), Polars
- **Backend & DevOps:** [uv](https://docs.astral.sh/uv/), Pipenv; Click, [Typer](https://typer.tiangolo.com/), [Rich](https://rich.readthedocs.io/), [MkDocs](https://www.mkdocs.org/), Sphinx; [SQLAlchemy](https://www.sqlalchemy.org/), Alembic; CI/CD, Git, GitHub, GitHub Actions, Pre-commit; FastAPI, Docker, GCP, AWS
- **Qualidade de Código & Testes:** [Ruff](https://docs.astral.sh/ruff/), [Mypy](https://mypy.readthedocs.io/), Tree-sitter; [Pytest](https://docs.pytest.org/), CodeCov, TDD; foco em type safety, mantenabilidade, cobertura robusta de testes e documentação completa
- **Arquitetura & Estratégia:** Arquitetura de sistemas, design orientado a domínio, modularização, design de API/serviços, sistemas orientados a eventos, visão de produto, prototipagem & desenvolvimento de MVPs, design centrado no usuário, decisões baseadas em métricas, adoção de tecnologias emergentes, colaboração com stakeholders
- **Comunicação & Colaboração:** Comunicação verbal e escrita clara, colaboração assíncrona e síncrona, escuta ativa, revisões de código excelentes, documentação para usuários e desenvolvedores, facilitação de reuniões, trabalho em equipe multifuncional
- **Mentalidade:** Pensamento crítico, adaptabilidade, proatividade, aprendizado contínuo, atitude positiva
- **Projetos Open Source:** Contribuí para o [compilador Rust](https://github.com/rust-lang/rust/pull/141521), empacotamento Ubuntu/Debian ([Launchpad](https://launchpad.net/~ruancomelli)), [thermite](https://github.com/canonical/thermite) (CLI em Rust para empacotamento da toolchain Rust no Ubuntu), [definições de slices do Chisel](https://github.com/canonical/chisel-releases), [devpack-for-rust](https://github.com/canonical/devpack-for-rust) e [lpcli](https://github.com/canonical/lpcli). Criei o [gitree](https://github.com/ruancomelli/gitree) (CLI em Rust para fluxos com git worktree), o [Brag AI](https://www.ruancomelli.com/brag-ai/) (CLI em Python com LLMs para brag documents) e o [spotify-now-playing](https://github.com/ruancomelli/spotify-now-playing) (Go). Disponibilizei a minha pesquisa de mestrado como projeto open-source no [Boiling Learning](https://github.com/ruancomelli/boiling-learning).
- **Idiomas:** Inglês (profissional), Português (nativo)

## Educação

### Mestrado em Engenharia Mecânica

**[Universidade Federal de Santa Catarina](https://en.ufsc.br/) • 2019 - 2023**

- Construí e treinei Redes Neurais Convolucionais (CNNs) otimizadas com AutoML para estimativa de fluxo de calor em ebulição em piscina com 200.000+ imagens
- Reduzi o erro de predição em 73-80% com modelos até 96% menores que o estado da arte anterior
- Publicado na Applied Thermal Engineering da Elsevier: [Artigo](https://doi.org/10.1016/j.applthermaleng.2024.124040) | [Dissertação](https://repositorio.ufsc.br/bitstream/handle/123456789/249851/PEMC2305-D.pdf)

### Graduação em Engenharia Mecânica

**[Universidade Federal de Santa Catarina](https://en.ufsc.br/) • 2014 - 2018**

- Trabalhei como pesquisador júnior por 2,5 anos, desenvolvendo simuladores numéricos em C++ para mecânica de fluidos computacional

## Palestras

| Evento | Palestra | Idioma | Ano | Links | Descrição |
| --- | --- | --- | --- | --- | --- |
| [PyNE2023](https://2023.pythonnordeste.org/) | **Construindo um assistente de código utilizando LLMs** | PT-BR | 2023 | [Gravação](https://www.youtube.com/watch?v=tRblTqqqJ04) | Padrões práticos e ferramentas para construir um assistente de código com LLMs. |
| [PyBR2022](https://2022.pythonbrasil.org.br/) | **Refatoração: boas práticas e automação** | PT-BR | 2022 | [Gravação](https://www.youtube.com/watch?v=DNsWPcGgi3c) | Boas práticas de refatoração e como automatizá-las. |

_TO-DO: dar palestras em inglês!_
