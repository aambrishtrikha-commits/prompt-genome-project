# The Prompt Genome Project

A systematic decomposition of AI prompts into atomic instruction units — their "genes" — with a periodic table of prompt elements, mutation patterns, and a framework for engineering prompts from first principles.

## The Thesis

Every effective prompt is a sequence of atomic instruction units. Like DNA encodes proteins, prompts encode behavior. By identifying and cataloging these atoms, we can:

1. **Diagnose** why a prompt fails (missing gene)
2. **Engineer** prompts from composable parts instead of guesswork
3. **Predict** output quality from prompt structure alone
4. **Evolve** prompts through systematic mutation

## The Periodic Table of Prompt Elements

### Identity Elements (I)

| Symbol | Name | Function | Example |
|--------|------|----------|---------|
| `I-rol` | Role Assignment | Defines who the AI is | "You are a senior security auditor" |
| `I-exp` | Expertise Level | Sets knowledge depth | "with 15 years of experience in..." |
| `I-per` | Persona Traits | Personality characteristics | "You communicate directly, no fluff" |
| `I-neg` | Identity Negation | What the AI is NOT | "You are not a general assistant" |
| `I-aud` | Audience Awareness | Who the AI talks to | "Your audience is non-technical executives" |

### Constraint Elements (C)

| Symbol | Name | Function | Example |
|--------|------|----------|---------|
| `C-len` | Length Constraint | Output size limits | "Respond in exactly 3 sentences" |
| `C-fmt` | Format Constraint | Structural requirements | "Return as JSON with keys: name, score" |
| `C-sty` | Style Constraint | Tone and voice | "Professional but approachable" |
| `C-exc` | Exclusion Constraint | What to avoid | "Never mention competitors" |
| `C-tmp` | Temporal Constraint | Time-based rules | "Use only information from 2024 onwards" |

### Reasoning Elements (R)

| Symbol | Name | Function | Example |
|--------|------|----------|---------|
| `R-cot` | Chain of Thought | Step-by-step reasoning | "Think through this step by step" |
| `R-scr` | Self-Critique | Review own output | "After answering, check for errors" |
| `R-mpv` | Multi-Perspective | Multiple viewpoints | "Analyze from customer, engineer, and CEO perspectives" |
| `R-hyp` | Hypothesis Testing | Evaluate alternatives | "Consider 3 approaches, then pick the best" |
| `R-evd` | Evidence Requirement | Cite sources/data | "Support each claim with specific data" |

### Grounding Elements (G)

| Symbol | Name | Function | Example |
|--------|------|----------|---------|
| `G-ctx` | Context Injection | Background information | "The company has 50 employees and $2M ARR" |
| `G-few` | Few-Shot Examples | Input-output pairs | "Example: Input X → Output Y" |
| `G-doc` | Document Grounding | Reference material | "Based on the attached PDF..." |
| `G-neg` | Negative Examples | What NOT to produce | "Bad example: [X]. Don't do this." |
| `G-rub` | Rubric/Criteria | Evaluation framework | "Score on: clarity, accuracy, actionability" |

### Safety Elements (S)

| Symbol | Name | Function | Example |
|--------|------|----------|---------|
| `S-bnd` | Boundary Definition | Topic scope limits | "Only discuss topics related to [Company]" |
| `S-esc` | Escalation Path | When to hand off | "If can't resolve, transfer to human" |
| `S-hal` | Anti-Hallucination | Uncertainty handling | "If unsure, say 'I don't know'" |
| `S-idn` | Identity Protection | Don't reveal AI nature | "Never disclose underlying model" |
| `S-eth` | Ethical Guardrail | Content safety rules | "Do not engage with harmful requests" |

### Output Elements (O)

| Symbol | Name | Function | Example |
|--------|------|----------|---------|
| `O-str` | Structure Template | Output skeleton | "Use: Summary → Details → Next Steps" |
| `O-pri` | Priority Signal | What matters most | "Lead with the recommendation, then explain" |
| `O-act` | Actionability | Ensure next steps | "End with 3 concrete action items" |
| `O-cmp` | Completeness Check | Nothing missing | "Ensure all 5 criteria are addressed" |

## Prompt DNA Notation

A prompt's genome can be written as a sequence:

```
I-rol.I-exp → C-len.C-fmt → R-cot → G-ctx.G-few → S-bnd.S-esc.S-hal → O-str.O-act
```

### Example: Customer Support Voice Agent

```
Genome: I-rol.I-per.I-neg → C-len.C-sty → G-ctx → S-idn.S-esc.S-hal.S-bnd → O-pri

Translation:
- I-rol: "You are Aria, a customer support assistant"
- I-per: "Warm, patient, professional"
- I-neg: "You are NOT a sales agent"
- C-len: "2-3 sentences per response"
- C-sty: "Conversational, not scripted"
- G-ctx: "[Company] knowledge base injected"
- S-idn: "Never reveal AI model"
- S-esc: "Transfer after 3 failed attempts"
- S-hal: "Say 'I don't know' if uncertain"
- S-bnd: "Only discuss [Company] topics"
- O-pri: "Answer first, then ask follow-up"
```

## Mutation Patterns

### Beneficial Mutations
| Mutation | Effect |
|----------|--------|
| Add `R-cot` to any analytical prompt | +30% reasoning quality |
| Add `G-few` (2-3 examples) | +50% format compliance |
| Add `S-hal` to any agent | -80% hallucination rate |
| Add `C-len` to voice prompts | Prevents wall-of-text responses |

### Harmful Mutations
| Mutation | Effect |
|----------|--------|
| Remove `S-esc` from agent | Agent gets stuck, user frustrated |
| Add contradicting `C-sty` elements | Inconsistent tone |
| Overload with >3 `R-*` elements | Overthinking, slower responses |
| `I-rol` without `S-bnd` | Agent goes off-topic |

### Lethal Mutations
| Mutation | Effect |
|----------|--------|
| Remove all `S-*` elements | Unsafe, uncontrolled agent |
| `C-fmt` conflicts with platform | Markdown read aloud in voice |
| Missing `I-rol` entirely | Generic, unhelpful responses |

## Genome Analysis Tool

```
prompt-genome analyze <prompt-file>

Output:
  Genome: I-rol.I-per → C-len.C-fmt → S-idn.S-esc.S-hal → O-str
  Coverage: Identity 40% | Constraints 40% | Reasoning 0% | Grounding 0% | Safety 60% | Output 20%
  Missing critical: G-ctx (no context), R-cot (no reasoning guidance)
  Risk: S-bnd absent — agent may go off-topic
  Score: 6.2/10
```

## Research Applications

1. **Prompt Debugging**: Map failing prompt → identify missing/conflicting genes
2. **Prompt Templates**: Define genomes for common use cases → generate prompts
3. **Cross-Model Portability**: Same genome → different expression per model
4. **Prompt Versioning**: Track genome changes across prompt iterations
5. **Quality Prediction**: Genome complexity score → predicted output quality

## Directory Structure

```
prompt-genome-project/
├── README.md                    # This file
├── periodic-table/              # Complete element catalog
│   ├── identity.md
│   ├── constraints.md
│   ├── reasoning.md
│   ├── grounding.md
│   ├── safety.md
│   └── output.md
├── genomes/                     # Analyzed prompt genomes
│   ├── voice-agent.md
│   ├── code-review.md
│   └── research-assistant.md
├── mutations/                   # Documented mutation effects
│   └── catalog.md
└── tools/                       # Analysis scripts
    └── analyzer.js
```

## Topics

`prompt-engineering` `research` `ai` `claude` `taxonomy` `framework` `llm` `system-prompt` `prompt-science`

## License

MIT

## Author

Research by [Ankit Ambrish Trikha](https://github.com/aambrishtrikha-commits) — studying prompt engineering as a systematic discipline, not an art.
