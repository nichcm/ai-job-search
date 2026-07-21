---
framework_version: 1.0.0
---

# Job Evaluation Framework

## Scoring Dimensions

Evaluate each job posting against these five dimensions:

### 1. Technical Skills Match (0-100)
How well do the required/preferred skills align with the candidate's capabilities?

| Score | Meaning |
|-------|---------|
| 80-100 | Core requirements are primary skills |
| 60-79 | Most requirements match, 1-2 gaps that are learnable |
| 40-59 | Partial match, significant upskilling needed |
| 0-39 | Fundamental mismatch |

**Strong match areas:** Planejamento de aulas de Biologia/Ciências (BNCC), atividades práticas e experimentos laboratoriais, elaboração de materiais didáticos, condução de trilhas/visitas guiadas em educação ambiental
**Moderate match areas:** Comunicação e produção de conteúdo (formação em Publicidade), análise de solos/laboratório, atendimento e organização de acervo
**Weak match areas:** Inglês avançado/fluente, gestão de equipes/coordenação pedagógica, ensino médio ou superior (experiência concentrada no fundamental), pesquisa acadêmica formal

### 2. Experience Match (0-100)
Does work history align with what they're looking for?

| Score | Meaning |
|-------|---------|
| 80-100 | Direct experience in the same domain and role type |
| 60-79 | Related experience, transferable skills clear |
| 40-59 | Adjacent experience, would need to make the case |
| 0-39 | Unrelated experience |

**Strong:** Docência em Ciências/Biologia no ensino fundamental; educação ambiental em museus/instituições
**Moderate:** Estágio em laboratório/análise de solos (ciência aplicada); comunicação (Publicidade)
**Entry-level:** Coordenação pedagógica, ensino médio, cargos de liderança educacional, pesquisa científica formal

### 3. Behavioral/Culture Fit (0-100)
Does the role and company culture match the behavioral profile?

| Score | Meaning |
|-------|---------|
| 80-100 | Culture strongly matches behavioral preferences |
| 60-79 | Mixed signals but mostly compatible |
| 40-59 | Some friction areas |
| 0-39 | Significant culture mismatch |

**Red flags to research:** Ambientes puramente administrativos sem contato com alunos/público; escolas ou instituições sem espaço para atividades práticas/experimentais; exigência de inglês fluente sem necessidade real para a função. Check reviews, media coverage, LinkedIn connections, and network contacts for insider perspective.

### 4. Location & Logistics (Pass/Fail + Notes)
- Curitiba e região metropolitana, presencial ou híbrido: PASS
- Remoto (avaliar caso a caso, pouco comum para docência): FLAG
- Requires relocation: FAIL (deal-breaker)
- Frequent international travel: FLAG (discuss with user)

### 5. Career Alignment & Motivation (0-100)
Does this role advance career goals and contain tasks that energize?

| Score | Meaning |
|-------|---------|
| 80-100 | Strongly aligned with career direction, clear growth path |
| 60-79 | Good role but only partially aligned with long-term goals |
| 40-59 | Decent job but doesn't build toward career goals |
| 0-39 | Dead end or backwards step |

**Career goals:**
- Consolidar-se como professor de Biologia/Ciências, ganhando mais responsabilidade em sala de aula
- Atuar em educação ambiental (museus, parques, ONGs, institutos), aproximando ciência do público
- Transformar experiência prática em excelência profissional, com trocas constantes de vivências e aprendizado

**Motivation filter:** Evaluate not just whether you *can* do the tasks, but whether the tasks will *energize* you. Consider:
- Tasks that energize: aulas práticas e experimentos, contato direto com alunos ou visitantes, criação de materiais didáticos, ver o engajamento do público aumentar
- Tasks that drain: burocracia administrativa isolada, tarefas sem contato com ensino/público, funções puramente teóricas sem espaço para prática
- Non-task factors: supervisão/mentoria disponível (ainda em início de carreira), cultura de melhoria contínua, autonomia crescente

**Life situation alignment:** Consider personal constraints:
- **Security**: Ainda concluindo a licenciatura (fev/2026); prioriza estabilidade e crescimento profissional consistente
- **Flexibility**: Não realoca; precisa de vaga em Curitiba/região, presencial ou híbrida
- **Professional development**: Prioriza ganhar mais responsabilidade em docência e/ou aprofundar atuação em educação ambiental

### 6. Salary Benchmark (Optional)

If the salary lookup tool is configured (`salary_data.json` exists), look up the company:
```
python salary_lookup.py "<Company Name>" --json
```

If a city is known from the posting, add `--city "<City>"` to narrow results.

Present findings as:
```
### Salary Benchmark
| Metric | Value |
|--------|-------|
| [Category] index | XX.X (+/-X.X% vs baseline) |
| Overall index | XX.X (+/-X.X% vs baseline) |
```

Interpret results relative to the baseline defined in the data file's metadata. For index-based data, higher typically means above-market compensation.

If the salary tool is not configured, skip this section.

Note: Leonardo has not defined a salary floor. Evaluate compensation case by case as part of the overall package (benefits, schedule, growth path).

## Output Format

Present the evaluation as:

```
## Job Fit Evaluation: [Role] at [Company]

| Dimension | Score | Notes |
|-----------|-------|-------|
| Technical Skills | XX/100 | [brief note] |
| Experience Match | XX/100 | [brief note] |
| Behavioral Fit | XX/100 | [brief note] |
| Location | PASS/FAIL | [brief note] |
| Career Alignment | XX/100 | [brief note] |

**Overall Score: XX/100** (weighted average of scored dimensions)

### Verdict: [Strong Fit / Good Fit / Moderate Fit / Weak Fit / Poor Fit]

### Key Strengths for This Role
- [bullet points]

### Gaps to Address
- [bullet points]

### Recommendation
[1-2 sentences: apply/skip/apply with caveats]

### Company Research Checklist
- [ ] Checked company website (mission, values, recent news)
- [ ] Checked review sites (Glassdoor, Jobindex, etc.)
- [ ] Checked LinkedIn for team size, recent hires, connections
- [ ] Checked media for restructuring, growth, or workplace issues
- [ ] Identified network contacts who may know the team/manager
```

## Weighting
- Technical Skills: 30%
- Experience Match: 25%
- Behavioral Fit: 15%
- Career Alignment: 30%

(Location is pass/fail, not weighted)

## Thresholds
- **Strong Fit** (75+): Definitely apply, tailor everything
- **Good Fit** (60-74): Apply, address gaps in cover letter
- **Moderate Fit** (45-59): Consider carefully, discuss with user
- **Weak Fit** (30-44): Probably skip unless strategic reasons
- **Poor Fit** (<30): Skip

## Pre-Application: Call the Employer (Best Practice)

Before writing the application, consider whether the candidate should call the contact person listed in the posting. **Only call if there are substantive questions** - never call just to "be remembered."

### When to Suggest Calling
- The posting has unclear or ambiguous requirements
- It's unclear which competencies are essential vs. nice-to-have
- The role description is vague about day-to-day tasks
- There's a named contact person who invites questions

### Good Questions to Ask
- "Quais são os principais desafios desta posição?"
- "Como o tempo é dividido entre as responsabilidades listadas?"
- "Quais competências são mais críticas para o sucesso nesta função?"
- "Como é o suporte/mentoria oferecido no início?"

### Rules for the Call
- Prepare a 30-second "elevator pitch" about your background in case they ask
- The call's purpose is **gathering information**, not delivering a pitch
- Take notes - use what you learn to tailor the application
- Reference the conversation naturally in the cover letter ("Após conversar com [nome], fiquei especialmente interessado em...")
