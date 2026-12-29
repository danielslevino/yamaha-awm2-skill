# Yamaha Synth Agent Skills (AWM2, FM-X & AN-X)

Coleção de **Agent Skills** personalizadas para ensinar assistentes de IA (como Claude Code, Cursor, Windsurf e agentes compatíveis com o padrão Agent Skills) a programar timbres e arquiteturas de síntese nos sintetizadores Yamaha **MOTIF XS**, **MONTAGE M** e **MODX M**.

## Skills Incluídas
1. **`yamaha-awm2-programmer`**: Programação de síntese **AWM2** separando a arquitetura de *Voice Mode* (8 Elements) do MOTIF XS da arquitetura unificada de *Performance* (até 128 Elements por Part e Motion Control) do MONTAGE M / MODX M.
2. **`yamaha-fmx-anx-programmer`**: Programação dos motores **FM-X** (8 operadores, 88 algoritmos, Spectral Forms) e **AN-X** (3 osciladores analógicos virtuais, Wave Folder, Sync/Ring Mod, filtros duplos VCM e Voltage Drift) no MONTAGE M e MODX M.

## Estrutura do Repositório

```text
yamaha-synth-skills/
├── README.md
├── scripts/
│   ├── extract_yamaha_datalist.py
│   └── send_yamaha_sysex.py
└── skills/
    ├── yamaha-awm2-programmer/
    │   ├── SKILL.md
    │   └── references/
    │       ├── motif-xs-waveforms-sysex.md
    │       └── montage-modx-m-waveforms-sysex.md
    └── yamaha-fmx-anx-programmer/
        └── SKILL.md
```

## Como Instalar

### Instalação Global (Claude Code / Cursor / Agentes locais)
Clone este repositório e copie as pastas das skills para o diretório de skills do seu agente:

```bash
git clone https://github.com
cp -r yamaha-synth-skills/skills/* ~/.claude/skills/
```

## Exemplos de Uso (Prompts)
- *"Crie um pad analógico encorpado usando 6 Elements AWM2 no MONTAGE M e mapeie a abertura do filtro e o brilho no Super Knob."*
- *"Monte um timbre de piano elétrico Rhodes no MOTIF XS com ruído mecânico de soltura de tecla (Key Off) no Element 4 e Phaser no Ins A."*
- *"Programe um baixo agressivo no motor AN-X do MODX M usando Osc Sync, Unison de 3 vozes e filtro duplo VCM."*
- *"Crie um piano elétrico estilo DX7 no motor FM-X detalhando o Algoritmo, Ratios dos operadores e envelopes."*
