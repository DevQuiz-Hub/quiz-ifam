# quiz-ifam 🧠

Interactive self-assessment test engine for IFAM (Intervención con Familias y Atención a Menores en Riesgo Social / Intervention with Families and Care for Minors at Social Risk).

This repository contains an original self-assessment platform and curated question set created by the repository owner with AI-assisted content generation, validation and refinement workflows.

Part of the DevQuiz-Hub ecosystem.

## 📚 Core Topics Covered

* **Marco normativo, familia y centros de atención a la infancia:**
  * International and national legal framework: Geneva Declaration (1924), UN Convention on the Rights of the Child (1989, binding treaty and core principles), Spanish Constitution (1978), Organic Law on the Legal Protection of the Minor (LOPJM), and Organic Law on Comprehensive Protection of Children and Adolescents against Violence (LOPIVI).
  * Public protection mechanisms (prevention, detection, reparation), risk vs. abandonment/helplessness situations, best interests of the child (prioritizing family foster care over residential care, stability, consensus), family foster care vs. adoption (breaking prior legal ties), and physical/behavioral child and parental indicators.
  * Family typologies and parenting/discipline styles (democratic, authoritarian, negligent, etc.), biological and cognitive needs, and family intervention axes (preventive, educational/assistential, alternative services).
  * Care centers for children/minors (temporary/exceptional residential placement, first-reception programs, day care centers), center planning documents (Proyecto Educativo de Centro, Programación Anual and meeting schedules), individual files/final reports, initial group assessment, and Individualized Educational Projects (PEI: personal, family, school, and social areas; six structural sections; family cooperation indicators)[cite: 3].

## 🛠️ Data Contract & Logic

This repository implements the standardized architecture of the organization:

* `ifam_questions.json`: Holds the structured question schema (`settings`, `questions` with `single_choice` format, explanatory justifications, and `meta` tags)[cite: 3].
* `quiz.js`: Core asynchronous engine handling in-place shuffling, dynamic data fetching, and client-side state management.
* `index.html`: Zero-dependency SPA frontend built with responsive modern CSS variables.

## 🚀 Live Demo

🔗 https://devquiz-hub.github.io/quiz-ifam/
