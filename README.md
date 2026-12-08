# Ruleseverything

*Rewrite every skill as rules for every LLM.* Come nel meme "Rewrite Everything in Rust": qui si riscrive ogni skill nel formato di ogni LLM.

**Sito:** https://simonediroma.github.io/Rulesevwrything/

Converte una skill di Claude (`SKILL.md` + file di supporto) in regole per altri tool AI.

> La skill è la scheda perforata, l'LLM è il calcolatore. Ruleseverything perfora una **punch card per ogni LLM**. Vedi [MANIFESTO.md](MANIFESTO.md).

## Uso (CLI Python, nessuna dipendenza obbligatoria)
```bash
python ruleseverything.py ./mia-skill -o ./progetto            # tutti i target
python ruleseverything.py ./skills/ -t cursor,copilot --zip   # più skill, solo alcuni target
python ruleseverything.py gh:simonediroma/cdp                  # da repo GitHub pubblico
python ruleseverything.py gh:owner/repo@main/skills -t cursor  # branch + sottocartella
python ruleseverything.py --list                               # elenco target
```
Input: cartella con SKILL.md, file SKILL.md, `.zip`/`.skill`, cartella con più skill, o repo GitHub pubblico (`gh:owner/repo` o URL).

## Target
| Target | Output | Note |
|---|---|---|
| skills | `.agents/skills/<nome>/` | Standard Agent Skills: Codex, Gemini CLI, Cursor, OpenCode, Antigravity leggono SKILL.md nativo |
| copilot-skill | `.github/skills/<nome>/` | Copilot (VS Code / coding agent) |
| cursor | `.cursor/rules/<nome>.mdc` | Agent Requested (`alwaysApply: false`, decide dalla description) |
| copilot | `.github/instructions/<nome>.instructions.md` | |
| windsurf | `.windsurf/rules/<nome>.md` | `trigger: model_decision` |
| cline | `.clinerules/<nome>.md` | |
| agents-md | `AGENTS.md` | indice che punta alla skill |
| gemini | `GEMINI.md` + `.gemini/skills/` | import `@file` |
| chatgpt | `chatgpt/<nome>.instructions.txt` | Custom GPT/Gem/Project; limite 8000 car., il resto va in Knowledge |
| system-prompt | `system-prompts/<nome>.md` | per API (tutti i file testo inclusi) |

I percorsi ai file di supporto (es. `references/x.md`, `scripts/y.py`) vengono riscritti verso la cartella copiata.
Avvisi se una regola supera 6000 caratteri (Cursor/Windsurf) o 8000 (ChatGPT).

## Classe di fedeltà (a/b/c)
Ogni skill viene classificata (heuristica sul testo, regole dalla matrice CDP) e il risultato finisce in `PUNCHCARDS.md`:
- **a** si trasferisce pulita come testo statico
- **b** funziona ma perde fedeltà: script, comandi, dati live, richiami ad altre skill
- **c** serve supporto dinamico: dialogo interattivo, subagent, connettori. Meglio il formato nativo SKILL.md

`index.html` è la stessa logica in versione web (zero dipendenze): carica skill da repo GitHub pubblico, cartella o testo incollato. Il caricamento da GitHub funziona sul sito pubblicato, non nell'anteprima dentro Claude.
