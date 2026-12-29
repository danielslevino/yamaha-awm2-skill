# Yamaha AWM2 Agent Skill

Uma **Agent Skill** personalizada para ensinar assistentes de IA (como Claude Code, Cursor, Windsurf e agentes compatíveis com o padrão [Agent Skills](https://agentskills.io)) a programar timbres e arquiteturas de síntese **AWM2** nos sintetizadores Yamaha **MOTIF XS**, **MONTAGE M** e **MODX M**.

## O que esta Skill faz
- **Separa as gerações de hardware:** Impede que a IA misture menus de *Voice Mode* (8 Elements) do MOTIF XS com a arquitetura unificada de *Performance* (até 128 Elements por Part e Motion Control) do MONTAGE M / MODX M.
- **Gera fichas técnicas de timbres (Patch Sheets):** Entrega parâmetros exatos de osciladores, limites de *Key/Velocity*, tipos de filtro, envelopes (AEG/FEG/PEG), roteamento de efeitos (*Ins A/B*) e *XA Control*.
- **Programa Motion Control e SysEx:** Configura atribuições de *Super Knob*, *Assignable Knobs* e gera mensagens MIDI SysEx baseadas nas tabelas de referência.

## Estrutura do Repositório

```text
yamaha-synth-skills/
├── README.md
└── skills/
    └── yamaha-awm2-programmer/
        ├── SKILL.md
        └── references/
            ├── motif-xs-waveforms-sysex.md
            └── montage-modx-m-waveforms-sysex.md
```

## Como Instalar

### Instalação Global (Claude Code / Cursor / Agentes locais)
Clone este repositório e copie a pasta `yamaha-awm2-programmer` para o diretório de skills do seu agente:

```bash
git clone https://github.com
cp -r yamaha-synth-skills/skills/yamaha-awm2-programmer ~/.claude/skills/
```

### Exemplos de Uso (Prompts)
- *"Crie um pad analógico encorpado usando 6 Elements no MONTAGE M e mapeie a abertura do filtro e o brilho no Super Knob."*
- *"Monte um timbre de piano elétrico Rhodes no MOTIF XS com ruído mecânico de soltura de tecla (Key Off) no Element 4 e Phaser no Ins A."*
- *"Qual o comando SysEx para alterar o Cutoff do Element 1 da Part 1 no MODX M?"*
