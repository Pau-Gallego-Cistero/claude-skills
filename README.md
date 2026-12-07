# Claude Skills

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A collection of custom **Agent Skills** for Claude that I have designed and written with AI assistance. Each skill packages a set of instructions, reference material and templates (a `SKILL.md` file plus its assets) so that Claude follows a strict, repeatable workflow for a specific academic or professional task.

---

## 🧩 Skills

| Skill | Domain | What it does | Language | Trigger words |
| :--- | :--- | :--- | :--- | :--- |
| **[📝 informe](./informe/)** | Scientific writing | Writes university Physics lab reports in LaTeX using a custom template (title page, coloured headings, figures, equations, references, optional Python/Mathematica code blocks). Includes a companion prompt, `renderizado-pdf`, that renders the `.tex` into a PDF without a local LaTeX compiler. | English / Spanish | `informe`, `LaTeX pdf`, `renderizado` |
| **[📊 bioestadistica](./bioestadistica/)** | Biostatistics | Solves Biostatistics and Health Sciences problems with university-level rigour: a fixed 7-step resolution protocol, assumption checks, diagnostic-test analysis (sensitivity, specificity, PPV/NPV) and clinical interpretation. | Spanish (adapts to other languages) | `bioestadistica`, `bioestadística`, `bioestad` |
| **[🏛️ pliegos-arquitectura-es](./pliegos-arquitectura-es/)** | Architecture & public procurement (Spain) | Drafts and reviews technical specifications (PPT), technical bids (Sobre B), competition panel reports and regulatory checks (LCSP, CTE) under a zero-tolerance policy for invented regulations. Includes `.docx` templates and a surface-area validation script. | Spanish | Requests about PPT, Sobre B, architecture competitions or Spanish building regulations |

Each folder has its own `README.md` with the full description, features, structure and usage notes of that skill.

---

## 📂 Repository Structure

```text
claude-skills/
├── informe/
│   ├── SKILL.md               # LaTeX report generation skill
│   ├── renderizado-pdf.md     # Companion prompt: compiler-less PDF rendering
│   ├── assets/                # LaTeX template, code-block preambles, logo
│   └── README.md
├── bioestadistica/
│   ├── SKILL.md               # Biostatistics skill
│   ├── assets/                # Reference notes and bibliography (LaTeX)
│   └── README.md
├── pliegos-arquitectura-es/
│   ├── SKILL.md               # Architecture tenders & regulations skill
│   ├── references/            # Regulatory protocol, legal map, structures, style guide
│   ├── assets/                # .docx templates and surface-area table
│   ├── scripts/               # check_superficies.py (arithmetic validation)
│   └── README.md
├── LICENSE
└── README.md
```

---

## ⚙️ Installation

### Claude Code
Copy the skill folder (the one that contains `SKILL.md`) into your skills directory:

- **Personal (all projects):** `~/.claude/skills/<skill-name>/`
- **Single project:** `<your-project>/.claude/skills/<skill-name>/`

Claude loads the skill automatically when a request matches its description or trigger words.

### Claude.ai (web and desktop apps)
1. Compress the skill folder into a `.zip` file, keeping `SKILL.md` at the top level of that folder.
2. Go to **Settings → Capabilities → Skills** and upload the `.zip`.

### Other assistants
Open `SKILL.md`, skip the YAML header (`--- ... ---`) and paste the rest as custom instructions or a system prompt. Upload the files in `assets/` and `references/` as project knowledge.

---

## ✍️ Authorship

All skills in this repository were conceived, designed and curated by me and a mix of Generative AI models. AI assistance was used to help draft and structure the instructions, as noted in each skill's README. Each skill is built on the following source material:

- **informe (LaTeX reports):** my own personalised LaTeX template, based on the original template by Ernest Tarrús.
- **bioestadistica:** course documentation from the Biostatistics subject of the Medicine degree at the Universitat Internacional de Catalunya (UIC).
- **pliegos-arquitectura-es:** domain content written entirely by hand by my father, included with his consent.

---

## 📄 License

Distributed under the [MIT License](LICENSE).

**Trademark notice:** the Universidad Europea logo included in `informe/assets/` is a registered trademark of its owner. It is included for educational typesetting purposes only and is **not** covered by the MIT License.
