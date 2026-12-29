# MOTIF XS - Reference Data (Waveforms & SysEx)

> Fonte: Yamaha **MOTIF XS Data List**, volume 1 (`motifxs_en_dl_c0 1.pdf`), especialmente *Waveform List* (p. 29–33) e *MIDI Data Table* (p. 54 em diante). O volume 2 (`motifxs_en_dl2_b0.pdf`) contém listas complementares de performances, arpejos e atribuições remotas.
>
> **Nota de integridade:** as tabelas abaixo foram extraídas automaticamente do PDF. Linhas que não puderam ser recuperadas com segurança não foram inventadas. Confira a tabela impressa para usos críticos.

## 1. SysEx Header & Parameter Format (MOTIF XS)

Formato de **Parameter Change** (endereçamento nativo):

```text
F0 43 1n 7F 03 aa bb cc dd ... F7
```

- `F0` / `F7`: início / fim de SysEx.
- `43`: fabricante Yamaha.
- `1n`: mensagem Parameter Change com número de dispositivo `n` (0–F); `10` é o exemplo para `n=0`.
- `7F 03`: identificação do modelo MOTIF XS.
- `aa bb cc`: endereço de três bytes; `dd ...`: dados de 7 bits.
- Não confundir o endereço de *bulk dump* com o de *parameter change*.

### Grupos de endereços de Normal Voice

| Grupo | Endereço-base (hex) | Significado |
|---|---|---|
| Normal Voice Common | `40 00 00` | Common 1 |
| Normal Voice Common | `40 01 00` | Reverb |
| Normal Voice Common | `40 02 00` | Chorus |
| Normal Voice Common | `40 05 00` | Insertion L |
| Normal Voice Common | `40 06 00` | Controller + LFO |
| Normal Voice Common | `40 30 00` | ARP |
| Normal Voice Element Group 1 | `41 ee 00` | `ee` = elemento `00` a `07` |
| Normal Voice Element Group 2 | `42 ee 00` | `ee` = elemento `00` a `07` |

**Correção importante:** `01 [Elem] [Offset]` não é o endereço-base nativo de elementos da Normal Voice nesta tabela. Também não trate `00 00 00 a 00 00 09` como um único endereço de três bytes. Consulte as tabelas completas abaixo antes de escrever SysEx.

### Tabelas de parâmetros nativos

As tabelas seguintes preservam o texto extraído da seção MIDI do PDF, incluindo campos de endereço, tamanho e faixa. Por serem tabelas multicoluna, confira a disposição visual no PDF antes de implementar um parser.

#### Tabelas oficiais extraídas: Normal Voice Common e Element

```text
                                                                                                  31 pp 20       1     00 – 7F    reserved                      bit 0: reserved
               0C    1    34 – 4C     EQ Gain 4                        -12 – +12 [dB]
                                                                                                                                  Receive Control Change        bit 2: off, on Control
               0D    1     0E – 36    EQ Frequency 4                   100 – 10.0 [kHz]                                                                         Change
               0E    1     01 – 78    EQ Q4                            0.1 – 12.0                                                 reserved                      bit 3: reserved
                                                                                                                                  reserved                      bit 4: reserved
               0F    1                reserved                                                                                    Receive AT                    bit 5: off, on AT
               10    1    34 – 4C     EQ Gain 5                        -12 – +12 [dB]                                             Receive PB                    bit 6: off, on PB
               11    1    1C – 3A     EQ Frequency 5                   0.5 – 16.0 [kHz]                    21    1     00 – 7F    Receive Expression            bit 0: off, on Expression
                                                                                                                                  reserved                      bit 1: reserved
               12    1     01 – 78    EQ Q5                            0.1 – 12.0                                                 Receive Sustain/Sostenuto     bit 2: off, on Sustain/
               13    1     00 – 01    EQ Shape 5                       shelv, peak                                                                              Sostenuto
                                                                                                                                  Receive MW                    bit 3: off, on MW
     TOTAL SIZE = 20      14 (HEX)                                                                                                reserved                      bit 4: reserved
                                                                                                                                  Receive FC1                   bit 5: off, on FC1
                                                                                                                                  Receive FC2                   bit 6: off, on FC2
     30   11   00    2     00 – 7F    Master Effect Type MSB           Refer to “Effect
                           00 – 7F    Master Effect Type LSB           Parameter List.”                    22    1     00 – 7F    Receive FS                    bit 0: off, on FS
                                                                                                                                  Receive BC                    bit 1: off, on BC
               02    1     00 – 7F    Template Number                                                                             Receive RB                    bit 2: off, on RB
               03    2     00 – 7F    Master Effect Parameter 1 MSB            :                                                  Receive Assignable Knob 1     bit 3: off, on AS1
                           00 – 7F    Master Effect Parameter 1 LSB                                                               Receive Assignable Knob 2     bit 4: off, on AS2
                                                                                                                                  Receive Assignable Button 1   bit 5: off, on AF1
               05    2     00 – 7F    Master Effect Parameter 2 MSB            :
                                                                                                                                  Receive Assignable Button 2   bit 6: off, on AF2
                           00 – 7F    Master Effect Parameter 2 LSB
                                                                                                  31 pp 23       1     00 – 01    Voice Pan on/off              off, on
               07    2     00 – 7F    Master Effect Parameter 3 MSB            :
                           00 – 7F    Master Effect Parameter 3 LSB                                        24    1     00 – 7F    AEG Attack Time               -64 – +63
               09    2     00 – 7F    Master Effect Parameter 4 MSB            :                           25    1     00 – 7F    AEG Decay Time                -64 – +63
                           00 – 7F    Master Effect Parameter 4 LSB                                        26    1     00 – 7F    AEG Sustain Level             -64 – +63
               0B    2     00 – 7F    Master Effect Parameter 5 MSB            :                           27    1     00 – 7F    AEG Release Time              -64 – +63
                           00 – 7F    Master Effect Parameter 5 LSB
                                                                                                           28    1     00 – 7F    FEG Attack Time               -64 – +63
               0D    2     00 – 7F    Master Effect Parameter 6 MSB            :
                           00 – 7F    Master Effect Parameter 6 LSB                                        29    1     00 – 7F    FEG Decay Time                -64 – +63

               0F    2     00 – 7F    Master Effect Parameter 7 MSB            :                           2A    1     00 – 7F    FEG Sustain Level             -64 – +63
                           00 – 7F    Master Effect Parameter 7 LSB                                        2B    1     00 – 7F    FEG Release Time              -64 – +63
               11    2     00 – 7F    Master Effect Parameter 8 MSB            :                           2C    1     00 – 7F    FEG Depth                     -64 – +63
                           00 – 7F    Master Effect Parameter 8 LSB
                                                                                                           2D    1     00 – 7F    reserved
               13    2     00 – 7F    Master Effect Parameter 9 MSB            :
                                                                                                           2E    1     00 – 7F    Filter Cutoff Frequency       -64 – +63
                           00 – 7F    Master Effect Parameter 9 LSB
                                                                                                           2F    1     00 – 7F    Filter Resonance/Width        -64 – +63
               15    2     00 – 7F    Master Effect Parameter 10 MSB           :
                           00 – 7F    Master Effect Parameter 10 LSB                              31 pp 30       1       00       reserved
               17    2     00 – 7F    Master Effect Parameter 11 MSB           :                           31    2   002E – 0136 Low Frequency MSB              50.1 – 2.00k
                           00 – 7F    Master Effect Parameter 11 LSB                                                             Low Frequency LSB
               19    2     00 – 7F    Master Effect Parameter 12 MSB           :                           33    1     20 – 60    Low Gain                      -32 – +32
                           00 – 7F    Master Effect Parameter 12 LSB                                       34    1       00       reserved
               1B    2     00 – 7F    Master Effect Parameter 13 MSB           :                           35    2   0053 – 0171 Mid Frequency MSB              139.7 – 10.1k
                           00 – 7F    Master Effect Parameter 13 LSB                                                             Mid Frequency LSB
               1D    2     00 – 7F    Master Effect Parameter 14 MSB           :                           37    1     20 – 60    Mid Gain                      -32 – +32
                           00 – 7F    Master Effect Parameter 14 LSB
                                                                                                           38    1     00 – 1F    Mid Q                         0 – 31
               1F    2     00 – 7F    Master Effect Parameter 15 MSB           :
                           00 – 7F    Master Effect Parameter 15 LSB                                       39    2   0103 – 017F High Frequency MSB             503.8 – 14k
                                                                                                                                 High Frequency LSB
               21    2     00 – 7F    Master Effect Parameter 16 MSB           :
                           00 – 7F    Master Effect Parameter 16 LSB                                       3B    1     20 – 60    High Gain                     -32 – +32
               23    1     00 – 01    Master Effect ON/OFF             0: OFF, 1: ON                       3C    1       00       reserved

     TOTAL SIZE = 36      24 (HEX)                                                                TOTAL SIZE = 61     3D (HEX)
                                                                                                  pp = part number
                                                                                                       00 – 03   Part 1 – 4 (Normal, Drum)




62   MOTIF XS Data List

                                                                                                                                                                                                      MIDI Data Table


                                                                                                                MIDI PARAMETER CHANGE TABLE
                                                                                                                (NORMAL VOICE COMMON)
  Address     Size Data Range              Parameter Name                       Description           Notes      Address       Size Data Range          Parameter Name                Description                Notes
                     (HEX)                                                                                                            (HEX)
 34 pp 00      1    00 – 01     ARP Switch                                off, on                               40   00   00    1   00, 20 – 7E   Voice Name 1               0, 32 – 126 (ASCII)
         01    1    00 – 01     ARP MIDI Out Switch                       off, on                                         01    1   00, 20 – 7E   Voice Name 2               0, 32 – 126 (ASCII)
         02    1    00 – 10     ARP MIDI Out Channel                      1 – 16, kbd-ch                                  02    1   00, 20 – 7E   Voice Name 3               0, 32 – 126 (ASCII)
         03    1                reserved                                                                                  03    1   00, 20 – 7E   Voice Name 4               0, 32 – 126 (ASCII)
         04    2                reserved                                                                                  04    1   00, 20 – 7E   Voice Name 5               0, 32 – 126 (ASCII)
         06    1    00 – 01     ARP Loop                                  off, on                                         05    1   00, 20 – 7E   Voice Name 6               0, 32 – 126 (ASCII)
         07    1    00 – 02     ARP Hold                                  sync-off, off, on                               06    1   00, 20 – 7E   Voice Name 7               0, 32 – 126 (ASCII)
         08    1    00 – 06     ARP Unit Multiply                         50%, 66%, 75%, 100%,                            07    1   00, 20 – 7E   Voice Name 8               0, 32 – 126 (ASCII)
                                                                          133%, 150%, 200%                                08    1   00, 20 – 7E   Voice Name 9               0, 32 – 126 (ASCII)
         09    1    00 – 7F     ARP Note Limit Low                        C-2 – G8                                        09    1   00, 20 – 7E   Voice Name 10              0, 32 – 126 (ASCII)
         0A    1    00 – 7F     ARP Note Limit High                       C-2 – G8                                        0A    1   00, 20 – 7E   Voice Name 11              0, 32 – 126 (ASCII)
         0B    1    01 – 7F     ARP Velocity Limit Low                    1 – 127                                         0B    1   00, 20 – 7E   Voice Name 12              0, 32 – 126 (ASCII)
         0C    1    01 – 7F     ARP Velocity Limit High                   1 – 127                                         0C    1   00, 20 – 7E   Voice Name 13              0, 32 – 126 (ASCII)
         0D    1    00 – 04     ARP Key Mode                              sort, thru, direct,                             0D    1   00, 20 – 7E   Voice Name 14              0, 32 – 126 (ASCII)
                                                                          sort+direct, thru+direct
                                                                                                                          0E    1   00, 20 – 7E   Voice Name 15              0, 32 – 126 (ASCII)
         0E    1    00 – 01     ARP Vel Mode                              original, thru
                                                                                                                          0F    1   00, 20 – 7E   Voice Name 16              0, 32 – 126 (ASCII)
         0F    1    00 – 01     ARP Change Timing                         realtime, measure
                                                                                                                          10    1   00, 20 – 7E   Voice Name 17              0, 32 – 126 (ASCII)
         10    1    01 – 07     ARP Quantize Value                        32th, 16th Triplet, 16th,
                                                                          8th Triplet, 8th, 4th                           11    1   00, 20 – 7E   Voice Name 18              0, 32 – 126 (ASCII)
                                                                          Triplet, 4th                                    12    1   00, 20 – 7E   Voice Name 19              0, 32 – 126 (ASCII)
         11    1    00 – 64     ARP Quantize Strength                     0 – 100%                                        13    1   00, 20 – 7E   Voice Name 20              0, 32 – 126 (ASCII)
         12    2     0000 –     ARP Velocity Rate MSB                     0 – 200%                                        14    1                 reserved
                      0148      ARP Velocity Rate LSB
                                                                                                                          15    1                 reserved
         14    2     0000 –     ARP Gate Time Rate MSB                    0 – 200%
                      0148      ARP Gate Time Rate LSB                                                                    16    1                 reserved

         16    2                reserved                                                                                  17    1                 reserved

         18    2                reserved                                                                                  18    1     00 – 10     Voice Category 1 (Main)    0 – 16 (Pn – --)               Pn, Kb, Or, Gt,
                                                                                                                                                                                                            Bs, St, Br, SW,
         1A    2     0008 –     ARP Swing MSB                             -120 – 0 – +120                                                                                                                   Ld, Pd, Sc, Cp,
                      0178      ARP Swing LSB                                                                                                                                                               Dr, Se, Me, Et, --
         1C    1    00 – 7F     ARP Accent Velocity Threshold             off, 1 – 127                                    19    1     00 – 05     Voice Category 1 (Sub)     0 – 5 (Sub1 – Sub5)            Refer to
         1D    1    00 – 01     ARP Accent Start Quantize                 off, on                                                                                                                           “Category List.”
         1E    1    3D – 43     ARP Octave Range                          -3 – 0 – +3                                     1A    1     00 – 10     Voice Category 2 (Main)    0 – 16 (Pn – --)               Pn, Kb, Or, Gt,
                                                                                                                                                                                                            Bs, St, Br, SW,
         1F    1    36 – 4A     ARP Output Octave Shift                   -10 – 0 – +10
                                                                                                                                                                                                            Ld, Pd, Sc, Cp,
         20    1    00 – 01     ARP Trigger Mode                          Gate, Toggle                                                                                                                      Dr, Se, Me, Et, --
         21    1    00 – 01     ARP Random SFX                            off, on                                         1B    1     00 – 05     Voice Category 2 (Sub)     0 – 5 (Sub1 – Sub5)            Refer to
                                                                                                                                                                                                            “Category List.”
         22    1    00 – 01     ARP Random SFX Key On Control             off, on
                                                                                                                          1C    1                 reserved
         23    1    00 – 7F     ARP Random SFX Velocity Offset            -64 – 0 – +63
                                                                                                                          1D    1                 reserved
         24    2     001C –     ARP Assign Velocity Rate Offset SF1 MSB -100 – 0 – +100
                      0164      ARP Assign Velocity Rate Offset SF1 LSB                                                   1E    1     00 – 02     Knob Function Select       0=Tone1, 1=Tone2,
                                                                                                                                                                             2=ARP FX
         26    2     001C –     ARP Assign Gate Time Offset SF1 MSB       -100 – 0 – +100
                      0164      ARP Assign Gate Time Offset SF1 LSB                                                       1F    1     01 – 7F     Pan                        L63 – C – R63
         28    2     001C –     ARP Assign Velocity Rate Offset SF2 MSB -100 – 0 – +100                                   20    1     28 – 58     Note Shift                 -24 – +24 [semitones]
                      0164      ARP Assign Velocity Rate Offset SF2 LSB                                                   21    1     00 – 7F     AEG Attack Time            -64 – +63
         2A    2     001C –     ARP Assign Gate Time Offset SF2 MSB       -100 – 0 – +100                                 22    1     00 – 7F     AEG Decay Time             -64 – +63
                      0164      ARP Assign Gate Time Offset SF2 LSB
                                                                                                                          23    1     00 – 7F     AEG Sustain Level          -64 – +63
         2C    2     001C –     ARP Assign Velocity Rate Offset SF3 MSB -100 – 0 – +100
                      0164      ARP Assign Velocity Rate Offset SF3 LSB                                                   24    1     00 – 7F     AEG Release Time           -64 – +63
         2E    2     001C –     ARP Assign Gate Time Offset SF3 MSB       -100 – 0 – +100                                 25    1     00 – 7F     FEG Attack Time            -64 – +63
                      0164      ARP Assign Gate Time Offset SF3 LSB                                                       26    1     00 – 7F     FEG Decay Time             -64 – +63
         30    2     001C –     ARP Assign Velocity Rate Offset SF4 MSB -100 – 0 – +100                                   27    1                 reserved
                      0164      ARP Assign Velocity Rate Offset SF4 LSB
                                                                                                                          28    1     00 – 7F     FEG Release Time           -64 – +63
         32    2     001C –     ARP Assign Gate Time Offset SF4 MSB       -100 – 0 – +100
                      0164      ARP Assign Gate Time Offset SF4 LSB                                                       29    1     00 – 7F     FEG Depth                  -64 – +63

         34    2     001C –     ARP Assign Velocity Rate Offset SF5 MSB -100 – 0 – +100                                   2A    1     00 – 7F     Cutoff Frequency           -64 – +63
                      0164      ARP Assign Velocity Rate Offset SF5 LSB                                                   2B    1     00 – 7F     Resonance                  -64 – +63
         36    2     001C –     ARP Assign Gate Time Offset SF5 MSB       -100 – 0 – +100                                 2C    1       00        reserved
                      0164      ARP Assign Gate Time Offset SF5 LSB
                                                                                                                          2D    2   002E – 0136 EQ Low Frequency MSB         50.1 – 2.00k
         38    2    00 – 7F     ARP SF1 Assign Type MSB                              —                                                          EQ Low Frequency LSB
                    00 – 7F     ARP SF1 Assign Type LSB
                                                                                                                          2F    1     20 – 60     EQ Low Gain                -32 – +32
         3A    2    00 – 7F     ARP SF2 Assign Type MSB                              —                                    30    1       00        reserved
                    00 – 7F     ARP SF2 Assign Type LSB
                                                                                                                          31    2   0053 – 0171 EQ Mid Frequency MSB         139.7 – 12.9k 10.1k
         3C    2    00 – 7F     ARP SF3 Assign Type MSB                              —                                                          EQ Mid Frequency LSB
                    00 – 7F     ARP SF3 Assign Type LSB
                                                                                                                          33    1     20 – 60     EQ Mid Gain                -32 – +32
         3E    2    00 – 7F     ARP SF4 Assign Type MSB                              —
                    00 – 7F     ARP SF4 Assign Type LSB                                                                   34    1     00 – 1F     EQ Mid Q                   0 – 31
         40    2    00 – 7F     ARP SF5 Assign Type MSB                              —                                    35    2   0103 – 017F EQ High Frequency MSB        503.8 – 10.1k 14k
                    00 – 7F     ARP SF5 Assign Type LSB                                                                                         EQ High Frequency LSB
TOTAL SIZE = 66     42 (HEX)                                                                                              37    1     20 – 60     EQ High Gain               -32 – +32
pp = part number                                                                                                          38    1       00        reserved
          00 – 03   Part 1 – 4 (Normal, Drum)                                                                             39    1     00 – 7F     Assignable Knob 1 Value    -64 – +63
                                                                                                                          3A    1     00 – 7F     Assignable Knob 2 Value    -64 – +63
  Address     Size Data Range        Parameter Name                   Description                 Notes                   3B    1     00 – 01     Assignable Button 1 Mode   momentary, latch
                     (HEX)                                                                                                3C    1     00 – 01     Assignable Button 2 Mode   momentary, latch
 35 pp 00      1    00 – 03     Audio Input Mode                L mono, R mono, L+R                                       3D    1     00 – 01     RB Mode                    hold, reset
                                                                mono, stereo
                                                                                                                          3E    1                 reserved
         01    1    00 – 7F     Audio Input Part Volume         0 – 127
                                                                                                                          3F    1                 reserved
         02    1    01 – 7F     Audio Input Part Pan            L63 – C – R63
                                                                                                                          40    1     00 – 7F     Volume                     0 – 127
         03    1    00 – 7F     Audio Input Part Reverb Send 0 – 127
                                                                                                                          41    1     00 – 01     Key Assign Mode            single, multi
         04    1    00 – 7F     Audio Input Part Chorus Send 0 – 127
                                                                                                                          42    1     00 – 01     Mono/Poly Mode             mono, poly
         05    1    00 – 7F     reserved
                                                                                                                          43    1     00 – 14     Micro Tuning Scale         Equal, Pure Major, Pure
         06    1    00 – 7F     Audio Input Part Dry Level      0 – 127                                                                                                      Minor, Werckmeist,
         07    1    00 – 4F     Audio Input Part Output         0: L&R, 8: asnL&R, 9-15:      The mLAN                                                                       Kirnberger, Vallot&Yng, 1/
                                Select                          mLAN1&2, ...,                 input Part                                                                     4 Shift, 1/4 Tone, 1/8 Tone,
                                                                mLAN13&14, 64-79:             Output Select                                                                  Indian, Arabic 1, Arabic 2,
                                                                asnL, asnR, mLAN1, ...,       cannot be set                                                                  Arabic 3, User 1, User 2,
                                                                mLAN14, 112: insL             to “112: insL”.                                                                User 3, User 4, User 5,
                                                                                                                                                                             User 6, User 7, User 8
TOTAL = 8           08 (HEX)
                                                                                                                          44    1     00 – 0B     Micro Tuning Root          C–B
        40 – 41     A/D, mLAN
                                                                                                                          45    1     10 – 58     Pitch Bend Range Upper     -48 – +24 [semitones]




                                                                                                                                                                                           MOTIF XS Data List                    63

 MIDI Data Table




       Address      Size Data Range           Parameter Name                     Description                Notes           Address      Size    Data                Parameter Name                    Description    Notes
                           (HEX)                                                                                                                Range
                                                                                                                                                (HEX)
               46    1      10 – 58      Pitch Bend Range Lower        -48 – +24 [semitones]
               47    1      00 – 01      Portamento Mode               fingered, fulltime                                           41    2     001C –     ARP Assign Velocity Rate Offset SF5 MSB -100 – 0 – +100
                                                                                                                                                 0164      ARP Assign Velocity Rate Offset SF5 LSB
               48    1      00 – 01      Portamento Switch             off, on
                                                                                                                                    43    2     001C –     ARP Assign Gate Time Offset SF5 MSB      -100 – 0 – +100
               49    1      00 – 7F      Portamento Time               0 – 127                                                                   0164      ARP Assign Gate Time Offset SF5 LSB
               4A    1      00 – 03      Portamento Time Mode          rate1, time1, rate2, time2                                   45    2     00 – 7F    ARP SF1 Assign Type MSB                            —
               4B    1      00 – 07      Legato Slope                  0-7                                                                      00 – 7F    ARP SF1 Assign Type LSB
               4C    1      00 – 7F      Reverb Send                   -∞dB – 0dB                                                   47    2     00 – 7F    ARP SF2 Assign Type MSB                            —
                                                                                                                                                00 – 7F    ARP SF2 Assign Type LSB
               4D    1      00 – 7F      Chorus Send                   -∞dB – 0dB
                                                                                                                                    49    2     00 – 7F    ARP SF3 Assign Type MSB                            —
               4E    1      00 – 03      Insertion Connect Type        Para, A->B, B->A, Ins L                                                  00 – 7F    ARP SF3 Assign Type LSB
               4F    1         7F        reserved                      127                                                          4B    2     00 – 7F    ARP SF4 Assign Type MSB                            —
               50    1         7F        reserved                      127                                                                      00 – 7F    ARP SF4 Assign Type LSB
               51    1         00        reserved                                                                                   4D    2     00 – 7F    ARP SF5 Assign Type MSB                            —
                                                                                                                                                00 – 7F    ARP SF5 Assign Type LSB
     TOTAL SIZE = 82       52 (HEX)
                                                                                                                          TOTAL SIZE = 79       4F (HEX)

       Address      Size    Data                 Parameter Name                      Description            Notes
                           Range                                                                                            Address      Size Data Range            Parameter Name                   Description      Notes
                           (HEX)                                                                                                                (HEX)
     40   30   00    1     00 – 04    ARP SF Select                               SF1 – SF5                               40   01   00    2      00 – 7F     Reverb Type MSB                     Refer to “Effect
                                                                                                                                                 00 – 7F     Reverb Type LSB                     Parameter List.”
               01    2     0005 –     ARP Tempo MSB                               5 – 300
                            022C      ARP Tempo LSB                                                                                 02    1      00 – 7F     Template Number
               03    1                reserved                                                                                      03    2      00 – 7F     Reverb Parameter 1 MSB                       :
                                                                                                                                                 00 – 7F     Reverb Parameter 1 LSB
               04    1                reserved
                                                                                                                                    05    2      00 – 7F     Reverb Parameter 2 MSB                       :
               05    2                reserved
                                                                                                                                                 00 – 7F     Reverb Parameter 2 LSB
               07    2                reserved
                                                                                                                                    07    2      00 – 7F     Reverb Parameter 3 MSB                       :
               09    2                reserved                                                                                                   00 – 7F     Reverb Parameter 3 LSB
               0B    2                reserved                                                                                      09    2      00 – 7F     Reverb Parameter 4 MSB                       :
               0D    1     00 – 01    ARP Switch                                  off, on                                                                    Reverb Parameter 4 LSB

               0E    1                reserved                                                                                      0B    2      00 – 7F     Reverb Parameter 5 MSB                       :
                                                                                                                                                 00 – 7F     Reverb Parameter 5 LSB
               0F    1                reserved
                                                                                                                                    0D    2      00 – 7F     Reverb Parameter 6 MSB                       :
               10    1                reserved                                                                                                   00 – 7F     Reverb Parameter 6 LSB
               11    2                reserved                                                                                      0F    2      00 – 7F     Reverb Parameter 7 MSB                       :
               13    1     00 – 01    ARP Loop                                    off, on                                                        00 – 7F     Reverb Parameter 7 LSB
               14    1     00 – 02    ARP Hold                                    sync-off, off, on                                 11    2      00 – 7F     Reverb Parameter 8 MSB                       :
                                                                                                                                                 00 – 7F     Reverb Parameter 8 LSB
               15    1     00 – 06    ARP Unit Multiply                           50%, 66%, 75%,
                                                                                  100%, 133%,                                       13    2      00 – 7F     Reverb Parameter 9 MSB                       :
                                                                                  150%, 200%                                                     00 – 7F     Reverb Parameter 9 LSB
               16    1     00 – 7F    ARP Note Limit Low                          C-2 – G8                                          15    2      00 – 7F     Reverb Parameter 10 MSB                      :
                                                                                                                                                 00 – 7F     Reverb Parameter 10 LSB
               17    1     00 – 7F    ARP Note Limit High                         C-2 – G8
                                                                                                                                    17    2      00 – 7F     Reverb Parameter 11 MSB                      :
               18    1     01 – 7F    ARP Velocity Limit Low                      1 – 127
                                                                                                                                                 00 – 7F     Reverb Parameter 11 LSB
               19    1     01 – 7F    ARP Velocity Limit High                     1 – 127                                           19    2      00 – 7F     Reverb Parameter 12 MSB                      :
               1A    1     00 – 04    ARP Key Mode                                sort, thru, direct,                                            00 – 7F     Reverb Parameter 12 LSB
                                                                                  sort+direct,                                      1B    2      00 – 7F     Reverb Parameter 13 MSB                      :
                                                                                  thru+direct                                                    00 – 7F     Reverb Parameter 13 LSB
               1B    1     00 – 01    ARP Vel Mode                                original, thru                                    1D    2      00 – 7F     Reverb Parameter 14 MSB                      :
               1C    1     00 – 01    ARP Change Timing                           realtime,                                                      00 – 7F     Reverb Parameter 14 LSB
                                                                                  measure                                           1F    2      00 – 7F     Reverb Parameter 15 MSB                      :
               1D    1     01 – 07    ARP Quantize Value                          32th, 16th Triplet,                                            00 – 7F     Reverb Parameter 15 LSB
                                                                                  16th, 8th Triplet,                                21    2      00 – 7F     Reverb Parameter 16 MSB                      :
                                                                                  8th, 4th Triplet,                                              00 – 7F     Reverb Parameter 16 LSB
                                                                                  4th
                                                                                                                                    23    1      00 – 7F     Reverb Return                       -∞dB – 0dB – +6dB
               1E    1     00 – 64    ARP Quantize Strength                       0 – 100%                                                                                                       (0 – 96 – 127)
               1F    2     0000 –     ARP Velocity Rate MSB                       0 – 200%                                          24    1      01 – 7F     Reverb Pan                          L63 – C – R63
                            0148      ARP Velocity Rate LSB
               21    2     0000 –     ARP Gate Time Rate MSB                      0 – 200%                                TOTAL SIZE = 37       25 (HEX)
                            0148      ARP Gate Time Rate LSB
               23    2                reserved                                                                              Address      Size Data Range            Parameter Name                   Description      Notes
               25    2                reserved                                                                                                  (HEX)
               27    2     0008 –     ARP Swing MSB                               -120 – 0 – +120       The setting of    40   02   00    2      00 – 7F     Chorus Type MSB                     Refer to “Effect
                            0178      ARP Swing LSB                                                     this parameter                           00 – 7F     Chorus Type LSB                     Parameter List.”
                                                                                                        will be applied
                                                                                                                                    02    1      00 – 7F     Template Number
                                                                                                        to the Quantize
                                                                                                        Value.                      03    2      00 – 7F     Chorus Parameter 1 MSB                       :
                                                                                                                                                 00 – 7F     Chorus Parameter 1 LSB
               29    1     00 – 7F    ARP Accent Velocity Threshold               off, 1 – 127
                                                                                                                                    05    2      00 – 7F     Chorus Parameter 2 MSB                       :
               2A    1     00 – 01    ARP Accent Start Quantize                   off, on
                                                                                                                                                 00 – 7F     Chorus Parameter 2 LSB
               2B    1     3D – 43    ARP Octave Range                            -3 – 0 – +3
                                                                                                                                    07    2      00 – 7F     Chorus Parameter 3 MSB                       :
               2C    1     36 – 4A    ARP Output Octave Shift                     -10 – 0 – +10                                                  00 – 7F     Chorus Parameter 3 LSB
               2D    1     00 – 01    ARP Trigger Mode                            Gate, Toggle                                      09    2      00 – 7F     Chorus Parameter 4 MSB                       :
               2E    1     00 – 01    ARP Random SFX                              off, on                                                        00 – 7F     Chorus Parameter 4 LSB

               2F    1     00 – 01    ARP Random SFX Key On Control               off, on                                           0B    2      00 – 7F     Chorus Parameter 5 MSB                       :
                                                                                                                                                 00 – 7F     Chorus Parameter 5 LSB
               30    1     00 – 7F    ARP Random SFX Velocity Offset              -64 – 0 – +63
                                                                                                                                    0D    2      00 – 7F     Chorus Parameter 6 MSB                       :
               31    2     001C –     ARP Assign Velocity Rate Offset SF1 MSB -100 – 0 – +100                                                    00 – 7F     Chorus Parameter 6 LSB
                            0164      ARP Assign Velocity Rate Offset SF1 LSB
                                                                                                                                    0F    2      00 – 7F     Chorus Parameter 7 MSB                       :
               33    2     001C –     ARP Assign Gate Time Offset SF1 MSB         -100 – 0 – +100                                                00 – 7F     Chorus Parameter 7 LSB
                            0164      ARP Assign Gate Time Offset SF1 LSB
                                                                                                                                    11    2      00 – 7F     Chorus Parameter 8 MSB                       :
               35    2     001C –     ARP Assign Velocity Rate Offset SF2 MSB -100 – 0 – +100                                                    00 – 7F     Chorus Parameter 8 LSB
                            0164      ARP Assign Velocity Rate Offset SF2 LSB
                                                                                                                                    13    2      00 – 7F     Chorus Parameter 9 MSB                       :
               37    2     001C –     ARP Assign Gate Time Offset SF2 MSB         -100 – 0 – +100                                                00 – 7F     Chorus Parameter 9 LSB
                            0164      ARP Assign Gate Time Offset SF2 LSB
                                                                                                                                    15    2      00 – 7F     Chorus Parameter 10 MSB                      :
               39    2     001C –     ARP Assign Velocity Rate Offset SF3 MSB -100 – 0 – +100                                                    00 – 7F     Chorus Parameter 10 LSB
                            0164      ARP Assign Velocity Rate Offset SF3 LSB
                                                                                                                                    17    2      00 – 7F     Chorus Parameter 11 MSB                      :
               3B    2     001C –     ARP Assign Gate Time Offset SF3 MSB         -100 – 0 – +100                                                00 – 7F     Chorus Parameter 11 LSB
                            0164      ARP Assign Gate Time Offset SF3 LSB
                                                                                                                                    19    2      00 – 7F     Chorus Parameter 12 MSB                      :
               3D    2     001C –     ARP Assign Velocity Rate Offset SF4 MSB -100 – 0 – +100                                                    00 – 7F     Chorus Parameter 12 LSB
                            0164      ARP Assign Velocity Rate Offset SF4 LSB
                                                                                                                                    1B    2      00 – 7F     Chorus Parameter 13 MSB                      :
               3F    2     001C –     ARP Assign Gate Time Offset SF4 MSB         -100 – 0 – +100                                                00 – 7F     Chorus Parameter 13 LSB
                            0164      ARP Assign Gate Time Offset SF4 LSB
                                                                                                                                    1D    2      00 – 7F     Chorus Parameter 14 MSB                      :
                                                                                                                                                 00 – 7F     Chorus Parameter 14 LSB




64   MOTIF XS Data List

                                                                                                                                                                                         MIDI Data Table




  Address      Size Data Range          Parameter Name              Description        Notes     Address      Size Data Range              Parameter Name               Description              Notes
                      (HEX)                                                                                          (HEX)
          1F    2    00 – 7F     Chorus Parameter 15 MSB                 :                     40   05   00    2      00 – 7F     Insertion-L Type MSB              Refer to “Effect
                     00 – 7F     Chorus Parameter 15 LSB                                                              00 – 7F     Insertion-L Type LSB              Parameter List.”
          21    2    00 – 7F     Chorus Parameter 16 MSB                 :                               02    1      00 – 7F     Template Number
                     00 – 7F     Chorus Parameter 16 LSB                                                 03    2      00 – 7F     Insertion-L Parameter 1 MSB                  :
          23    1    00 – 7F     Chorus Return                  -∞dB – 0dB – +6dB                                     00 – 7F     Insertion-L Parameter 1 LSB
                                                                (0 – 96 – 127)                           05    2      00 – 7F     Insertion-L Parameter 2 MSB                  :
          24    1    01 – 7F     Chorus Pan                     L63 – C – R63                                         00 – 7F     Insertion-L Parameter 2 LSB
          25    1    00 – 7F     Send Chorus To Reverb          -∞dB – 0dB (0 – 127)                     07    2      00 – 7F     Insertion-L Parameter 3 MSB                  :
                                                                                                                      00 – 7F     Insertion-L Parameter 3 LSB
TOTAL SIZE = 38      26 (HEX)
                                                                                                         09    2      00 – 7F     Insertion-L Parameter 4 MSB                  :
                                                                                                                      00 – 7F     Insertion-L Parameter 4 LSB
40   03   00    2    00 – 7F     Insertion-A Type MSB           Refer to “Effect                         0B    2      00 – 7F     Insertion-L Parameter 5 MSB                  :
                     00 – 7F     Insertion-A Type LSB           Parameter List.”                                      00 – 7F     Insertion-L Parameter 5 LSB
          02    1    00 – 7F     Template Number                                                         0D    2      00 – 7F     Insertion-L Parameter 6 MSB                  :
          03    2    00 – 7F     Insertion-A Parameter 1 MSB             :                                            00 – 7F     Insertion-L Parameter 6 LSB
                     00 – 7F     Insertion-A Parameter 1 LSB                                             0F    2      00 – 7F     Insertion-L Parameter 7 MSB                  :
          05    2    00 – 7F     Insertion-A Parameter 2 MSB             :                                            00 – 7F     Insertion-L Parameter 7 LSB
                     00 – 7F     Insertion-A Parameter 2 LSB                                             11    2      00 – 7F     Insertion-L Parameter 8 MSB                  :
          07    2    00 – 7F     Insertion-A Parameter 3 MSB             :                                            00 – 7F     Insertion-L Parameter 8 LSB
                     00 – 7F     Insertion-A Parameter 3 LSB                                             13    2      00 – 7F     Insertion-L Parameter 9 MSB                  :
          09    2    00 – 7F     Insertion-A Parameter 4 MSB             :                                            00 – 7F     Insertion-L Parameter 9 LSB
                     00 – 7F     Insertion-A Parameter 4 LSB                                             15    2      00 – 7F     Insertion-L Parameter 10 MSB                 :
          0B    2    00 – 7F     Insertion-A Parameter 5 MSB             :                                            00 – 7F     Insertion-L Parameter 10 LSB
                     00 – 7F     Insertion-A Parameter 5 LSB                                             17    2      00 – 7F     Insertion-L Parameter 11 MSB                 :
          0D    2    00 – 7F     Insertion-A Parameter 6 MSB             :                                            00 – 7F     Insertion-L Parameter 11 LSB
                     00 – 7F     Insertion-A Parameter 6 LSB                                             19    2      00 – 7F     Insertion-L Parameter 12 MSB                 :
          0F    2    00 – 7F     Insertion-A Parameter 7 MSB             :                                            00 – 7F     Insertion-L Parameter 12 LSB
                     00 – 7F     Insertion-A Parameter 7 LSB                                             1B    2      00 – 7F     Insertion-L Parameter 13 MSB                 :
          11    2    00 – 7F     Insertion-A Parameter 8 MSB             :                                            00 – 7F     Insertion-L Parameter 13 LSB
                     00 – 7F     Insertion-A Parameter 8 LSB                                             1D    2      00 – 7F     Insertion-L Parameter 14 MSB                 :
          13    2    00 – 7F     Insertion-A Parameter 9 MSB             :                                            00 – 7F     Insertion-L Parameter 14 LSB
                     00 – 7F     Insertion-A Parameter 9 LSB                                             1F    2      00 – 7F     Insertion-L Parameter 15 MSB                 :
          15    2    00 – 7F     Insertion-A Parameter 10 MSB            :                                            00 – 7F     Insertion-L Parameter 15 LSB
                     00 – 7F     Insertion-A Parameter 10 LSB                                            21    2      00 – 7F     Insertion-L Parameter 16 MSB                 :
          17    2    00 – 7F     Insertion-A Parameter 11 MSB            :                                            00 – 7F     Insertion-L Parameter 16 LSB
                     00 – 7F     Insertion-A Parameter 11 LSB                                            23    2      00 – 7F     Insertion-L Parameter 17 MSB                 :
          19    2    00 – 7F     Insertion-A Parameter 12 MSB            :                                            00 – 7F     Insertion-L Parameter 17 LSB
                     00 – 7F     Insertion-A Parameter 12 LSB                                            25    2      00 – 7F     Insertion-L Parameter 18 MSB                 :
          1B    2    00 – 7F     Insertion-A Parameter 13 MSB            :                                            00 – 7F     Insertion-L Parameter 18 LSB
                     00 – 7F     Insertion-A Parameter 13 LSB                                            27    2      00 – 7F     Insertion-L Parameter 19 MSB                 :
          1D    2    00 – 7F     Insertion-A Parameter 14 MSB            :                                            00 – 7F     Insertion-L Parameter 19 LSB
                     00 – 7F     Insertion-A Parameter 14 LSB                                            29    2      00 – 7F     Insertion-L Parameter 20 MSB                 :
          1F    2    00 – 7F     Insertion-A Parameter 15 MSB            :                                            00 – 7F     Insertion-L Parameter 20 LSB
                     00 – 7F     Insertion-A Parameter 15 LSB                                            2B    2      00 – 7F     Insertion-L Parameter 21 MSB                 :
          21    2    00 – 7F     Insertion-A Parameter 16 MSB            :                                            00 – 7F     Insertion-L Parameter 21 LSB
                     00 – 7F     Insertion-A Parameter 16 LSB                                            2D    2      00 – 7F     Insertion-L Parameter 22 MSB                 :
TOTAL SIZE = 35      23 (HEX)                                                                                         00 – 7F     Insertion-L Parameter 22 LSB
                                                                                                         2F    2      00 – 7F     Insertion-L Parameter 23 MSB                 :
                                                                                                                      00 – 7F     Insertion-L Parameter 23 LSB
40   04   00    2    00 – 7F     Insertion-B Type MSB           Refer to “Effect
                     00 – 7F     Insertion-B Type LSB           Parameter List.”
                                                                                                         31    2      00 – 7F     Insertion-L Parameter 24 MSB                 :
                                                                                                                      00 – 7F     Insertion-L Parameter 24 LSB
          02    1    00 – 7F     Template Number
                                                                                                         33    2      00 – 7F     Insertion-L Parameter 25 MSB                 :
          03    2    00 – 7F     Insertion-B Parameter 1 MSB             :                                            00 – 7F     Insertion-L Parameter 25 LSB
                     00 – 7F     Insertion-B Parameter 1 LSB
                                                                                                         35    2      00 – 7F     Insertion-L Parameter 26 MSB                 :
          05    2    00 – 7F     Insertion-B Parameter 2 MSB             :                                            00 – 7F     Insertion-L Parameter 26 LSB
                     00 – 7F     Insertion-B Parameter 2 LSB
                                                                                                         37    2      00 – 7F     Insertion-L Parameter 27 MSB                 :
          07    2    00 – 7F     Insertion-B Parameter 3 MSB             :                                            00 – 7F     Insertion-L Parameter 27 LSB
                     00 – 7F     Insertion-B Parameter 3 LSB
                                                                                                         39    2      00 – 7F     Insertion-L Parameter 28 MSB                 :
          09    2    00 – 7F     Insertion-B Parameter 4 MSB             :                                            00 – 7F     Insertion-L Parameter 28 LSB
                     00 – 7F     Insertion-B Parameter 4 LSB
                                                                                                         3B    2      00 – 7F     Insertion-L Parameter 29 MSB                 :
          0B    2    00 – 7F     Insertion-B Parameter 5 MSB             :                                            00 – 7F     Insertion-L Parameter 29 LSB
                     00 – 7F     Insertion-B Parameter 5 LSB
                                                                                                         3D    2      00 – 7F     Insertion-L Parameter 30 MSB                 :
          0D    2    00 – 7F     Insertion-B Parameter 6 MSB             :                                            00 – 7F     Insertion-L Parameter 30 LSB
                     00 – 7F     Insertion-B Parameter 6 LSB
                                                                                                         3F    2      00 – 7F     Insertion-L Parameter 31 MSB                 :
          0F    2    00 – 7F     Insertion-B Parameter 7 MSB             :                                            00 – 7F     Insertion-L Parameter 31 LSB
                     00 – 7F     Insertion-B Parameter 7 LSB
                                                                                                         41    2      00 – 7F     Insertion-L Parameter 32 MSB                 :
          11    2    00 – 7F     Insertion-B Parameter 8 MSB             :                                            00 – 7F     Insertion-L Parameter 32 LSB
                     00 – 7F     Insertion-B Parameter 8 LSB
                                                                                               TOTAL SIZE = 67       43 (HEX)
          13    2    00 – 7F     Insertion-B Parameter 9 MSB             :
                     00 – 7F     Insertion-B Parameter 9 LSB
          15    2    00 – 7F     Insertion-B Parameter 10 MSB            :                       Address      Size    Data             Parameter Name                     Description             Notes
                     00 – 7F     Insertion-B Parameter 10 LSB                                                        Range
          17    2    00 – 7F     Insertion-B Parameter 11 MSB            :
                                                                                                                     (HEX)
                     00 – 7F     Insertion-B Parameter 11 LSB                                  40   06   00    1     00 – 0E    Controller Set 1 Source            0: PB, 1: MW, 3: AT, 4: FC,
          19    2    00 – 7F     Insertion-B Parameter 12 MSB            :                                                                                         5: FS, 6: RB, 7: BC, 8:
                     00 – 7F     Insertion-B Parameter 12 LSB                                                                                                      AS1, 9: AS2, 12: FC2, 13:
                                                                                                                                                                   AF1, 14: AF 2
          1B    2    00 – 7F     Insertion-B Parameter 13 MSB            :
                     00 – 7F     Insertion-B Parameter 13 LSB                                            01    2       00       Controller Set 1 Destination MSB   0 – 101
                                                                                                                     00 – 65    Controller Set 1 Destination LSB
          1D    2    00 – 7F     Insertion-B Parameter 14 MSB            :
                     00 – 7F     Insertion-B Parameter 14 LSB                                            03    1     00 – 7F    Controller Set 1 Depth             -64 – +63

          1F    2    00 – 7F     Insertion-B Parameter 15 MSB            :                               04    1                reserved
                     00 – 7F     Insertion-B Parameter 15 LSB                                            05    1     00 – 0E    Controller Set 2 Source            0: PB, 1: MW, 3: AT, 4: FC,
          21    2    00 – 7F     Insertion-B Parameter 16 MSB            :                                                                                         5: FS, 6: RB, 7: BC, 8:
                     00 – 7F     Insertion-B Parameter 16 LSB                                                                                                      AS1, 9: AS2, 12: FC2, 13:
                                                                                                                                                                   AF1, 14: AF 2
TOTAL SIZE = 35      23 (HEX)
                                                                                                         06    2       00       Controller Set 2 Destination MSB   0 – 101
                                                                                                                     00 – 65    Controller Set 2 Destination LSB
                                                                                                         08    1     00 – 7F    Controller Set 2 Depth             -64 – +63
                                                                                                         09    1                reserved
                                                                                                         0A    1     00 – 0E    Controller Set 3 Source            0: PB, 1: MW, 3: AT, 4: FC,
                                                                                                                                                                   5: FS, 6: RB, 7: BC, 8:
                                                                                                                                                                   AS1, 9: AS2, 12: FC2, 13:
                                                                                                                                                                   AF1, 14: AF 2




                                                                                                                                                                             MOTIF XS Data List           65

 MIDI Data Table


                                                                                                                    MIDI PARAMETER CHANGE TABLE
                                                                                                                    (NORMAL VOICE ELEMENT)
       Address    Size    Data            Parameter Name                        Description            Notes         Address       Size    Data             Parameter Name                      Description             Notes
                         Range                                                                                                            Range
                         (HEX)                                                                                                            (HEX)
             0B    2       00      Controller Set 3 Destination MSB   0 – 101                                       41   ee   00    1     00 – 01   Element Assign                    0: off, 1: on
                         00 – 65   Controller Set 3 Destination LSB                                                           01    1     00 – 01   Wave Select                       0: Preset, 1: User Wave
             0D    1     00 – 7F   Controller Set 3 Depth             -64 – +63                                               02    1     00 – 07   Element Group Number              0–7
             0E    1               reserved                                                                                   03    2     00 – 7F   Wave Number MSB                   1 – 2670
             0F    1     00 – 0E   Controller Set 4 Source            0: PB, 1: MW, 3: AT, 4: FC,                                         00 – 7F   Wave Number LSB                   (User: 1 – 1024)
                                                                      5: FS, 6: RB, 7: BC, 8:                                                                                         1st bit 6-0 → bit 13-7
                                                                      AS1, 9: AS2, 12: FC2, 13:                               05    1       01      Rcv Note Off                      ON
                                                                      AF1, 14: AF 2
                                                                                                                              06    1       01      Key Assign                        MULTI
             10    2       00      Controller Set 4 Destination MSB   0 – 101
                         00 – 65   Controller Set 4 Destination LSB                                                           07    1       00      Alternate Group                   0: OFF
             12    1     00 – 7F   Controller Set 4 Depth             -64 – +63                                               08    1     01 – 7F   Pan                               L63 – C – R63
             13    1               reserved                                                                                   09    1     00 – 7F   Random Pan Depth                  0 – 127
             14    1     00 – 0E   Controller Set 5 Source            0: PB, 1: MW, 3: AT, 4: FC,                             0A    1     00 – 7F   Alternate Pan Depth               L64 – 0 – R63
                                                                      5: FS, 6: RB, 7: BC, 8:                                 0B    1     00 – 7F   Scaling Pan Depth                 -64 – +63
                                                                      AS1, 9: AS2, 12: FC2, 13:
                                                                      AF1, 14: AF 2                                           0C    1     00 – 07   XA Control                        normal, legato, key off
                                                                                                                                                                                      sound, wave cycle, wave
             15    2       00      Controller Set 5 Destination MSB   0 – 101                                                                                                         random, all AF off, AF 1 on,
                         00 – 65   Controller Set 5 Destination LSB                                                                                                                   AF 2 on
             17    1     00 – 7F   Controller Set 5 Depth             -64 – +63                                               0D    1     00 – 7F   Note Limit Low                    0 – 127
             18    1               reserved                                                                                   0E    1     00 – 7F   Note Limit High                   0 – 127
             19    1     00 – 0E   Controller Set 6 Source            0: PB, 1: MW, 3: AT, 4: FC,                             0F    1     01 – 7F   Velocity Limit Low                1 – 127
                                                                      5: FS, 6: RB, 7: BC, 8:
                                                                      AS1, 9: AS2, 12: FC2, 13:                               10    1     01 – 7F   Velocity Limit High               1 – 127
                                                                      AF1, 14: AF 2                                           11    1     00 – 7F   Velocity Cross Fade               0 – 127
             1A    2       00      Controller Set 6 Destination MSB   0 – 101                                                 12    1     00 – 7F   Key On Delay                      0 – 127 (available only
                         00 – 65   Controller Set 6 Destination LSB                                                                                                                   when the Tempo Sync is
             1C    1     00 – 7F   Controller Set 6 Depth             -64 – +63                                                                                                       set to off)

             1D    1               reserved                                                                                   13    1     00 – 01   Key On Delay Tempo Sync           0: off, 1: on

             1E    1     00 – 05   LFO Phase                          0, 90, 120, 180, 240, 270                               14    1       7F      Element Reverb Send Level         127

             1F    1     00 – 0C   LFO Wave                           tri, tri+, saw up, saw                                  15    1       7F      Element Chorus Send Level         127
                                                                      down, squ1/4, squ1/3,                                   16    1       00      reserved                          reserved for Element Var
                                                                      squ, squ2/3, squ3/4,                                                                                            Send
                                                                      trpzd, S/H1, S/H2, user
                                                                                                                              17    1     00 – 02   Insertion Effect Switch           thru, insA, insB
             20    1     00 – 3F   LFO Speed                          0 – 63 (available only
                                                                                                                              18    1       00      Output Select                     0: STEREO OUT
                                                                      when the Tempo Sync is
                                                                      set to off)                                             19    2     00 – 00   Control Box Sw                    bit 0-6: reserved
                                                                                                                                          00 – 3F                                     bit 0-5: Box 1 – Box 6
             21    1     05 – 18   LFO Tempo Speed                    5 – 24 (available only        16th, 8th/3,
                                                                                                                                                                                      bit 6: reserved
                                                                      when the Tempo Sync is        16th., 8th,
                                                                      set to on)                    4th/3, 8th.,              1B    2     00 – 00   LFO Box Sw                        bit 0-6: reserved
                                                                                                    4th, 2th/3,                           00 – 07                                     bit 0-2: Box 1 – Box 3
                                                                                                    4th., 2nd,                                                                        bit 3-6: reserved
                                                                                                    Whole/3,                  1D    1     05 – 15   Key On Delay Tempo                5 – 21 (available only when
                                                                                                    2nd., 4thX4,                                                                      the Tempo Sync is set to
                                                                                                    4thX5, 4thX6,                                                                     on) 16th, 8th/3, 16th., 8th,
                                                                                                    4thX7, 4thX8,                                                                     4th/3, 8th., 4th, 2th/3, 4th.,
                                                                                                    4thX16,                                                                           2nd, Whole/3, 2nd., 4thX4,
                                                                                                    4thX32,                                                                           4thX5, 4thX6, 4thX7, 4thX8
                                                                                                    4thX64
                                                                                                                              1E    1     00 – 01   Half Damper Switch                0: off, 1: on
             22    1     00 – 01   LFO Tempo Sync                     off, on
                                                                                                                              1F    1       00      reserved
             23    1     00 – 7F   LFO Delay Time                     0 – 127
                                                                                                                              20    1     00 – 7F   Element Level                     0 – 127
             24    1     00 – 7F   LFO Fade In Time                   0 – 127
                                                                                                                              21    1     00 – 7F   Level Velocity Sensitivity        -64 – +63
             25    1     00 – 7F   LFO Hold Time                      0 – 127
                                                                                                                              22    1     00 – 7F   Level Velocity Offset             0 – 127
             26    1     00 – 7F   LFO Fade Out Time                  0 – 127
                                                                                                                              23    1     00 – 04   Level Sens Key Curve              00 – 04
             27    1     00 – 02   LFO Key On Reset                   off, each-on, 1st-on
                                                                                                                              24    1       00      reserved
             28    1     00 – 01   LFO Play Mode                      Loop, One Shot
                                                                                                                              25    1     00 – 7F   AEG Attack Time                   0 – 127
             29    1     00 – 45   LFO Box 1 Destination              Refer to Fig 1-2.
                                                                                                                              26    1     00 – 7F   AEG Decay 1 Time                  0 – 127
             2A    1     00 – 7F   LFO Box 1 Depth                    0 – 127
                                                                                                                              27    1     00 – 7F   AEG Decay 2 Time                  0 – 127
             2B    1               reserved
                                                                                                                              28    1     00 – 7F   Half Damper Time                  0 – 127
             2C    1     00 – 45   LFO Box 2 Destination              Refer to Fig 1-2.
                                                                                                                              29    1     00 – 7F   AEG Release Time                  0 – 127
             2D    1     00 – 7F   LFO Box 2 Depth                    0 – 127
                                                                                                                              2A    1     00 – 7F   AEG Init Level                    0 – 127
             2E    1               reserved
                                                                                                                              2B    1     00 – 7F   AEG Attack Level                  0 – 127
             2F    1     00 – 45   LFO Box 3 Destination              Refer to Fig 1-2.
                                                                                                                              2C    1     00 – 7F   AEG Decay 1 Level                 0 – 127
             30    1     00 – 7F   LFO Box 3 Depth                    0 – 127
                                                                                                                              2D    1     00 – 7F   AEG Decay 2 Level                 0 – 127
             31    1               reserved
                                                                                                                              2E    1       00      reserved
             32    1     00 – 06   User Wave Total Step               2, 3, 4, 6, 8, 12, 16
                                                                                                                              2F    1     00 – 04   AEG Time Velocity Segment         ATK, ATK+DCY, DCY,
             33    1     00 – 03   User Wave Slope                    off, up, down, up&down                                                                                          ATK+RLS, ALL
             34    1     00 – 7F   User Wave Step Value 1             0 – 127                                                 30    1     00 – 7F   AEG Time Velocity Sensitivity     -64 – +63
             35    1     00 – 7F   User Wave Step Value 2             0 – 127                                                 31    1     00 – 7F   AEG Time Key Follow Sensitivity   -64 – +63
             36    1     00 – 7F   User Wave Step Value 3             0 – 127                                                 32    1     00 – 7F   AEG Time Key Follow Center Note   C-2 – G8
             37    1     00 – 7F   User Wave Step Value 4             0 – 127                                                 33    1     00 – 7C   Level Scaling Break Point 1       C -2 – E8                        BP1<BP2<
             38    1     00 – 7F   User Wave Step Value 5             0 – 127                                                                                                                                          BP3<BP4
             39    1     00 – 7F   User Wave Step Value 6             0 – 127                                                 34    1     01 – 7D   Level Scaling Break Point 2       C#-2 – F8                        BP1<BP2<
                                                                                                                                                                                                                       BP3<BP4
             3A    1     00 – 7F   User Wave Step Value 7             0 – 127
                                                                                                                              35    1     02 – 7E   Level Scaling Break Point 3       D -2 – F#8                       BP1<BP2<
             3B    1     00 – 7F   User Wave Step Value 8             0 – 127
                                                                                                                                                                                                                       BP3<BP4
             3C    1     00 – 7F   User Wave Step Value 9             0 – 127
```

## 2. Preset Waveform List (MOTIF XS, 2.670 posições)

**Registros extraídos:** 2609 de 2.670. **Posições não recuperadas:** 61.

Categorias conforme abreviaturas originais do manual; números preservados.

### Categoria `Ap` (48 registros)

| No. | Waveform Name |
|---:|---|
| 1 | CF3 Stretch Sw St |
| 2 | CF3 Stretch Sw Mn |
| 3 | CF3 Stretch Soft St |
| 4 | CF3 Stretch Soft Mn |
| 5 | CF3 Stretch Soft St+ |
| 6 | CF3 Stretch Soft Mn+ |
| 7 | CF3 Stretch Soft St- |
| 8 | CF3 Stretch Soft Mn- |
| 9 | CF3 Stretch Med St |
| 10 | CF3 Stretch Med Mn |
| 11 | CF3 Stretch Med St+ |
| 12 | CF3 Stretch Med Mn+ |
| 13 | CF3 Stretch Med St- |
| 14 | CF3 Stretch Med Mn- |
| 15 | CF3 Stretch Hard St |
| 16 | CF3 Stretch Hard Mn |
| 17 | CF3 Stretch Hard St+ |
| 18 | CF3 Stretch Hard Mn+ |
| 19 | CF3 Stretch Hard St- |
| 20 | CF3 Stretch Hard Mn- |
| 21 | CF3 Key Off St |
| 22 | CF3 Key Off L |
| 23 | CF3 Key Off R |
| 24 | CF3 Flat Sw St |
| 25 | CF3 Flat Sw Mn |
| 26 | CF3 Flat Soft St |
| 27 | CF3 Flat Soft Mn |
| 28 | CF3 Flat Soft St+ |
| 29 | CF3 Flat Soft Mn+ |
| 30 | CF3 Flat Soft St- |
| 31 | CF3 Flat Soft Mn- |
| 32 | CF3 Flat Med St |
| 33 | CF3 Flat Med Mn |
| 34 | CF3 Flat Med St+ |
| 35 | CF3 Flat Med Mn+ |
| 36 | CF3 Flat Med St- |
| 37 | CF3 Flat Med Mn- |
| 38 | CF3 Flat Hard St |
| 39 | CF3 Flat Hard Mn |
| 40 | CF3 Flat Hard St+ |
| 41 | CF3 Flat Hard Mn+ |
| 42 | CF3 Flat Hard St- |
| 43 | CF3 Flat Hard Mn- |
| 44 | Brite Piano |
| 45 | Brite Piano- |
| 46 | CP70 |
| 47 | CP70+ |
| 48 | CP70- |

### Categoria `Ba` (47 registros)

| No. | Waveform Name |
|---:|---|
| 339 | Acoustic Med |
| 340 | Acoustic Hard |
| 341 | Acoustic Harmonics |
| 342 | Acoustic Dead |
| 343 | Acoustic FX1 |
| 344 | Acoustic FX2 |
| 345 | Acoustic Med+ |
| 346 | Acoustic Hard+ |
| 347 | Acoustic Med- |
| 348 | Acoustic Hard- |
| 349 | Pick Open |
| 350 | Pick Harmonics |
| 351 | Pick Mute |
| 352 | Pick Dead |
| 353 | Pick Open+ |
| 354 | Pick Mute+ |
| 355 | Pick Open- |
| 356 | Pick Mute- |
| 357 | Finger Med |
| 358 | Finger Hard |
| 359 | Finger Harmonics |
| 360 | Finger Med+ |
| 361 | Finger Hard+ |
| 362 | Finger Med- |
| 363 | Finger Hard- |
| 364 | Finger Dead |
| 365 | P-Bass Rndwound Med |
| 366 | P-Bass Rndwound Hard |
| 367 | P-Bass Rndwound Med+ 467       St   Pizzicato1 St |
| 368 | P-Bass Rndwound Hrd+ |
| 369 | P-Bass Rndwound Med- 469       St   Pizzicato 2 |
| 370 | P-Bass Rndwound Hrd- |
| 371 | P-Bass Flatwound |
| 372 | P-Bass Flatwound+ |
| 373 | P-Bass Flatwound- |
| 374 | Thumb/Pull Hard |
| 375 | Thumb Hard |
| 376 | Thumb Harmonics |
| 377 | Thumb Soft |
| 378 | Thumb Dead |
| 379 | Pull Dead |
| 380 | Fretless |
| 381 | Fretless Harmonics |
| 382 | Fretless+ |
| 383 | Fretless- |
| 384 | Fretless Dead |
| 385 | Electric Bass FX |

### Categoria `Br` (105 registros)

| No. | Waveform Name |
|---:|---|
| 542 | Brass Sect1 St |
| 543 | Brass Sect1 St+ |
| 544 | Brass Sect1 St- |
| 545 | Brass Sect1 L |
| 546 | Brass Sect1 L+ |
| 547 | Brass Sect1 L- |
| 548 | Brass Sect1 R |
| 549 | Brass Sect1 R+ |
| 550 | Brass Sect1 R- |
| 551 | Brass Sect1 St Of |
| 552 | Brass Sect1 St+ Of |
| 553 | Brass Sect1 St- Of |
| 554 | Brass Sect1 L Of |
| 555 | Brass Sect1 L+ Of |
| 556 | Brass Sect1 L- Of |
| 557 | Brass Sect1 R Of |
| 558 | Brass Sect1 R+ Of |
| 559 | Brass Sect1 R- Of |
| 560 | Brass Sect Fall |
| 561 | Brass Sect2 Soft St |
| 562 | Brass Sect2 Soft St+ |
| 563 | Brass Sect2 Soft St- |
| 564 | Brass Sect2 Soft L |
| 565 | Brass Sect2 Soft L+ |
| 566 | Brass Sect2 Soft L- |
| 567 | Brass Sect2 Soft R |
| 568 | Brass Sect2 Soft R+ |
| 569 | Brass Sect2 Soft R- |
| 570 | Brass Sect2 SoftStOf |
| 571 | Brass Sect2 Soft LOf |
| 572 | Brass Sect2 Soft ROf |
| 573 | Brass Sect2 Med St |
| 574 | Brass Sect2 Med St+ |
| 575 | Brass Sect2 Med St- |
| 576 | Brass Sect2 Med L |
| 577 | Brass Sect2 Med L+ |
| 578 | Brass Sect2 Med L- |
| 579 | Brass Sect2 Med R |
| 580 | Brass Sect2 Med R+ |
| 581 | Brass Sect2 Med R- |
| 582 | Brass Sect2 Med StOf |
| 583 | Brass Sect2 Med L Of |
| 584 | Brass Sect2 Med R Of |
| 585 | Brass Sect2 Hard St |
| 586 | Brass Sect2 Hard St+ |
| 587 | Brass Sect2 Hard St- |
| 588 | Brass Sect2 Hard L |
| 589 | Brass Sect2 Hard L+ |
| 590 | Brass Sect2 Hard L- |
| 591 | Brass Sect2 Hard R |
| 592 | Brass Sect2 Hard R+ |
| 593 | Brass Sect2 Hard R- |
| 594 | Brass Sect2 Hrd StOf |
| 595 | Brass Sect2 Hrd L Of |
| 596 | Brass Sect2 Hrd R Of |
| 597 | Trumpet1 Med |
| 598 | Trumpet1 Hard |
| 599 | Trumpet1 Med Of |
| 600 | Trumpet1 Hard Of |
| 601 | Trumpet 2 |
| 602 | Trumpet 2+ |
| 603 | Trumpet 2- |
| 604 | Trumpet 2 Of |
| 605 | Trumpet Mute |
| 606 | Trumpet Mute Of |
| 607 | Trombone1 |
| 608 | Trombone1- |
| 609 | Trombone1 Of |
| 610 | Trombone1- Of |
| 611 | Trombone2 |
| 612 | Trombone2 Of |
| 613 | Soft Trombone |
| 614 | Soft Trombone Of |
| 615 | Soft Flugelhorn |
| 616 | Soft Flugelhorn- |
| 617 | Soft Flugelhorn Of |
| 618 | Soft Flugelhorn- Of |
| 619 | Flugelhorn |
| 620 | Flugelhorn Of |
| 621 | French Horn St |
| 622 | French Horn L |
| 623 | French Horn R |
| 624 | French Horn St+ |
| 625 | French Horn L+ |
| 626 | French Horn R+ |
| 627 | French Horn St- |
| 628 | French Horn L- |
| 629 | French Horn R- |
| 630 | French Horn St Of |
| 631 | French Horn L Of |
| 632 | French Horn R Of |
| 633 | French Horn St+ Of |
| 634 | French Horn L+ Of |
| 635 | French Horn R+ Of |
| 636 | French Horn St- Of |
| 637 | French Horn L- Of |
| 638 | French Horn R- Of |
| 639 | French Horn Solo |
| 640 | French Horn Solo+ |
| 641 | French Horn Solo- |
| 642 | French Horn Solo Of |
| 643 | French Horn Solo+ Of |
| 644 | French Horn Solo- Of |
| 645 | Tuba |
| 646 | Tuba Lp |

### Categoria `Cp` (30 registros)

| No. | Waveform Name |
|---:|---|
| 120 | Vibraphone |
| 121 | Marimba |
| 122 | Glockenspiel |
| 123 | Xylophone |
| 124 | Tubular Bell |
| 125 | Bell |
| 126 | Bell St1 |
| 127 | Bell St2 |
| 128 | Brass Bell |
| 129 | Small Bell |
| 130 | Finger Cymbal |
| 131 | Hand Bell |
| 132 | Hibashi |
| 133 | Stone Hard |
| 134 | Stone Soft |
| 135 | Wood Bell1 |
| 136 | Wood Bell2 |
| 137 | Timpani Sw St |
| 138 | Timpani Soft St |
| 139 | Timpani Hard St |
| 140 | Timpani Sw L |
| 141 | Timpani Soft L |
| 142 | Timpani Hard L |
| 143 | Timpani Sw R |
| 144 | Timpani Soft R |
| 145 | Timpani Hard R |
| 855 | Kalimba |
| 856 | Gamelan1 |
| 857 | Gamelan2 |
| 858 | Steel Drum |

### Categoria `Dr` (996 registros)

| No. | Waveform Name |
|---:|---|
| 1500 | Bd Snap 1-2 |
| 1501 | Bd Snap 1 |
| 1502 | Bd Snap 2 |
| 1503 | Bd Snap L1-2 |
| 1504 | Bd Snap R1-2 |
| 1505 | Bd Snap L1 |
| 1506 | Bd Snap L2 |
| 1507 | Bd Snap R1 |
| 1508 | Bd Snap R2 |
| 1509 | Bd Tight 1-2 |
| 1510 | Bd Tight 1 |
| 1511 | Bd Tight 2 |
| 1512 | Bd Tight L1-2 |
| 1513 | Bd Tight R1-2 |
| 1514 | Bd Tight L1 |
| 1515 | Bd Tight L2 |
| 1516 | Bd Tight R1 |
| 1517 | Bd Tight R2 |
| 1518 | Bd Ambience 1-2 |
| 1519 | Bd Ambience 1 |
| 1520 | Bd Ambience 2 |
| 1521 | Bd Ambience L1-2 |
| 1522 | Bd Ambience R1-2 |
| 1523 | Bd Ambience L1 |
| 1524 | Bd Ambience L2 |
| 1525 | Bd Ambience R1 |
| 1526 | Bd Ambience R2 |
| 1527 | Bd Normal St1-2 |
| 1528 | Bd Normal 1St |
| 1529 | Bd Normal 2St |
| 1530 | Bd Normal L1-2 |
| 1531 | Bd Normal R1-2 |
| 1532 | Bd Normal 1L |
| 1533 | Bd Normal 1R |
| 1534 | Bd Normal 2L |
| 1535 | Bd Normal 2R |
| 1536 | Bd Funk St1-2 |
| 1537 | Bd Funk 1St |
| 1538 | Bd Funk 2St |
| 1539 | Bd Funk L1-2 |
| 1540 | Bd Funk R1-2 |
| 1541 | Bd Funk 1 L |
| 1542 | Bd Funk 1 R |
| 1543 | Bd Funk 2 L |
| 1544 | Bd Funk 2 R |
| 1545 | Bd High St |
| 1546 | Bd High L |
| 1547 | Bd High R |
| 1548 | Bd Low St |
| 1549 | Bd Low L |
| 1550 | Bd Low R |
| 1551 | Bd H Son St |
| 1552 | Bd H Son L |
| 1553 | Bd H Son R |
| 1554 | Bd L Son St |
| 1555 | Bd L Son L |
| 1556 | Bd L Son R |
| 1557 | Bd Funk Son St |
| 1558 | Bd Funk Son L |
| 1559 | Bd Funk Son R |
| 1560 | Bd Rock1 St |
| 1561 | Bd Rock1 L |
| 1562 | Bd Rock1 R |
| 1563 | Bd Rock2 St |
| 1564 | Bd Rock2 L |
| 1565 | Bd Rock2 R |
| 1566 | Bd Dry1 |
| 1567 | Bd Dry2 |
| 1568 | Bd Pop |
| 1569 | Bd Var1 |
| 1570 | Bd Var2 |
| 1571 | Bd Room1 |
| 1572 | Bd Room2 |
| 1573 | Bd Room3 |
| 1574 | Bd Jazz1-2St |
| 1575 | Bd Jazz1-2L |
| 1576 | Bd Jazz1-2R |
| 1577 | Bd Jazz1St |
| 1578 | Bd Jazz1L |
| 1579 | Bd Jazz1R |
| 1580 | Bd Jazz2St |
| 1581 | Bd Jazz2L |
| 1582 | Bd Jazz2R |
| 1583 | Bd FK Jazz St |
| 1584 | Bd FK Jazz L |
| 1585 | Bd FK Jazz R |
| 1586 | Bd PowerA 1-2St |
| 1587 | Bd PowerA 1-2L |
| 1588 | Bd PowerA 1-2R |
| 1589 | Bd PowerA 1St |
| 1590 | Bd PowerA 1L |
| 1591 | Bd PowerA 1R |
| 1592 | Bd PowerA 2St |
| 1593 | Bd PowerA 2L |
| 1594 | Bd PowerA 2R |
| 1595 | Bd PowerB 1-2St |
| 1596 | Bd PowerB 1-2L |
| 1597 | Bd PowerB 1-2R |
| 1598 | Bd PowerB 1St |
| 1599 | Bd PowerB 1L |
| 1600 | Bd PowerB 1R |
| 1601 | Bd PowerB 2St |
| 1602 | Bd PowerB 2L |
| 1603 | Bd PowerB 2R |
| 1604 | Bd Gran Casa Open St |
| 1605 | Bd Gran Casa Open L |
| 1606 | Bd Gran Casa Open R |
| 1607 | Bd Gran Casa Mute St |
| 1608 | Bd Gran Casa Mute L |
| 1609 | Bd Gran Casa Mute R |
| 1610 | Bd Gate |
| 1611 | Bd FX Gate |
| 1612 | Bd T9-1 |
| 1613 | Bd T9-2 |
| 1614 | Bd T9-3 |
| 1615 | Bd T9-4 |
| 1616 | Bd T9 Hd1 |
| 1617 | Bd T9 Hd2 |
| 1618 | Bd T9 Hd3 |
| 1619 | Bd T8-1 |
| 1620 | Bd T8-2 |
| 1621 | Bd T8-3 |
| 1622 | Bd AnSm |
| 1623 | Bd AnCR |
| 1624 | Bd Human1 |
| 1625 | Bd Human2 |
| 1626 | Bd Blip |
| 1627 | Bd BlpHd |
| 1628 | Bd Jungle1 |
| 1629 | Bd Jungle2 |
| 1630 | Bd Jungle3 |
| 1631 | Bd D&B1 |
| 1632 | Bd D&B2 |
| 1633 | Bd R&B1 |
| 1634 | Bd R&B2 |
| 1635 | Bd Hip Deep |
| 1636 | Bd Break Deep |
| 1637 | Bd Break1 |
| 1638 | Bd Break2 |
| 1639 | Bd Break Heavy |
| 1640 | Bd Break Hard |
| 1641 | Bd Distortion1 |
| 1642 | Bd Distortion2 |
| 1643 | Bd Distortion3 |
| 1644 | Bd Distortion4 |
| 1645 | Bd Distortion5 |
| 1646 | Bd Distortion RM |
| 1647 | Bd +HH |
| 1648 | Bd FxHammer |
| 1649 | Bd ZapHard |
| 1650 | Bd ZapMid |
| 1651 | Bd Sustain |
| 1652 | Bd TekPower |
| 1653 | Bd Hard Long |
| 1654 | Bd Analog Tight |
| 1655 | Bd AnaHard |
| 1656 | Bd Lo-Fi |
| 1657 | Bd ThickSkin |
| 1658 | Bd Slimy |
| 1659 | Bd Elec1 |
| 1660 | Bd Elec2 |
| 1661 | Bd Elec3 |
| 1662 | Bd Elec4 |
| 1663 | Bd ElecComp1 |
| 1664 | Bd ElecComp2 |
| 1665 | Bd ElecComp3 |
| 1666 | Bd ElecFX1 |
| 1667 | Bd ElecFX2 |
| 1668 | Bd ElecGate |
| 1669 | Bd ElecClick |
| 1670 | Bd ElecPower1 |
| 1671 | Bd ElecPower2 |
| 1672 | Bd HipHop1 |
| 1673 | Bd HipHop2 |
| 1674 | Bd HipHop3 |
| 1675 | Bd HipHop4 |
| 1676 | Bd HipHop5 |
| 1677 | Bd HipHop6 |
| 1678 | Bd HipHop7 |
| 1679 | Bd HipHop8 |
| 1680 | Bd HipHop9 |
| 1681 | Bd HipHop10 |
| 1682 | Sd Bld St1-4 |
| 1683 | Sd Bld St1-3 |
| 1684 | Sd Bld St2-4 |
| 1685 | Sd Bld St1-2 |
| 1686 | Sd Bld St2-3 |
| 1687 | Sd Bld St3-4 |
| 1688 | Sd Bld St1 |
| 1689 | Sd Bld St2 |
| 1690 | Sd Bld St3 |
| 1691 | Sd Bld St4 |
| 1692 | Sd Bld L1-4 |
| 1693 | Sd Bld R1-4 |
| 1694 | Sd Bld L1 |
| 1695 | Sd Bld L2 |
| 1696 | Sd Bld L3 |
| 1697 | Sd Bld L4 |
| 1698 | Sd Bld R1 |
| 1699 | Sd Bld R2 |
| 1700 | Sd Bld R3 |
| 1701 | Sd Bld R4 |
| 1702 | Sd Soul St1-4 |
| 1703 | Sd Soul St1-3 |
| 1704 | Sd Soul St2-4 |
| 1705 | Sd Soul St1-2 |
| 1706 | Sd Soul St2-3 |
| 1707 | Sd Soul St3-4 |
| 1708 | Sd Soul L1-4 |
| 1709 | Sd Soul R1-4 |
| 1710 | Sd Soul St1 |
| 1711 | Sd Soul St2 |
| 1712 | Sd Soul St3 |
| 1713 | Sd Soul St4 |
| 1714 | Sd Soul L1 |
| 1715 | Sd Soul L2 |
| 1716 | Sd Soul L3 |
| 1717 | Sd Soul L4 |
| 1718 | Sd Soul R1 |
| 1719 | Sd Soul R2 |
| 1720 | Sd Soul R3 |
| 1721 | Sd Soul R4 |
| 1722 | Sd Strong St1-4 |
| 1723 | Sd Strong St1-3 |
| 1724 | Sd Strong St2-4 |
| 1725 | Sd Strong St1-2 |
| 1726 | Sd Strong St2-3 |
| 1727 | Sd Strong St3-4 |
| 1728 | Sd Strong St1 |
| 1729 | Sd Strong St2 |
| 1730 | Sd Strong St3 |
| 1731 | Sd Strong St4 |
| 1732 | Sd Strong L1-4 |
| 1733 | Sd Strong R1-4 |
| 1734 | Sd Strong L1 |
| 1735 | Sd Strong L2 |
| 1736 | Sd Strong L3 |
| 1737 | Sd Strong L4 |
| 1738 | Sd Strong R1 |
| 1739 | Sd Strong R2 |
| 1740 | Sd Strong R3 |
| 1741 | Sd Strong R4 |
| 1742 | Sd Rng St1-4 |
| 1743 | Sd Rng St1-3 |
| 1744 | Sd Rng St2-4 |
| 1745 | Sd Rng St1-2 |
| 1746 | Sd Rng St2-3 |
| 1747 | Sd Rng St3-4 |
| 1748 | Sd Rng St1 |
| 1749 | Sd Rng St2 |
| 1750 | Sd Rng St3 |
| 1751 | Sd Rng St4 |
| 1752 | Sd Rng L1-4 |
| 1753 | Sd Rng R1-4 |
| 1754 | Sd Rng L1 |
| 1755 | Sd Rng L2 |
| 1756 | Sd Rng L3 |
| 1757 | Sd Rng L4 |
| 1758 | Sd Rng R1 |
| 1759 | Sd Rng R2 |
| 1760 | Sd Rng R3 |
| 1761 | Sd Rng R4 |
| 1762 | Sd Normal St1-4 |
| 1763 | Sd Normal St1-3 |
| 1764 | Sd Normal St2-4 |
| 1765 | Sd Normal St1-2 |
| 1766 | Sd Normal St2-3 |
| 1767 | Sd Normal St3-4 |
| 1768 | Sd Normal 1St |
| 1769 | Sd Normal 2St |
| 1770 | Sd Normal 3St |
| 1771 | Sd Normal 4St |
| 1772 | Sd Normal L1-4 |
| 1773 | Sd Normal R1-4 |
| 1774 | Sd Normal 1L |
| 1775 | Sd Normal 1R |
| 1776 | Sd Normal 2L |
| 1777 | Sd Normal 2R |
| 1778 | Sd Normal 3L |
| 1779 | Sd Normal 3R |
| 1780 | Sd Normal 4L |
| 1781 | Sd Normal 4R |
| 1782 | Sd Funk St1-3 |
| 1783 | Sd Funk St1-2 |
| 1784 | Sd Funk St2-3 |
| 1785 | Sd Funk St1/3 |
| 1786 | Sd Funk 1St |
| 1787 | Sd Funk 2St |
| 1788 | Sd Funk 3St |
| 1789 | Sd Funk L1-3 |
| 1790 | Sd Funk R1-3 |
| 1791 | Sd Funk 1L |
| 1792 | Sd Funk 1R |
| 1793 | Sd Funk 2L |
| 1794 | Sd Funk 2R |
| 1795 | Sd Funk 3L |
| 1796 | Sd Funk 3R |
| 1797 | Sd Funk Ay St |
| 1798 | Sd Funk Ay L |
| 1799 | Sd Funk Ay R |
| 1800 | Sd Basic St1-3 |
| 1801 | Sd Basic St1-2 |
| 1802 | Sd Basic St2-3 |
| 1803 | Sd Basic St1/3 |
| 1804 | Sd Basic 1St |
| 1805 | Sd Basic 2St |
| 1806 | Sd Basic 3St |
| 1807 | Sd Basic L1-3 |
| 1808 | Sd Basic R1-3 |
| 1809 | Sd Basic 1L |
| 1810 | Sd Basic 1R |
| 1811 | Sd Basic 2L |
| 1812 | Sd Basic 2R |
| 1813 | Sd Basic 3L |
| 1814 | Sd Basic 3R |
| 1815 | Sd SonA St1-4 |
| 1816 | Sd SonA St1-3 |
| 1817 | Sd SonA St2-4 |
| 1818 | Sd SonA St1-2 |
| 1819 | Sd SonA St2-3 |
| 1820 | Sd SonA St3-4 |
| 1821 | Sd SonA 1St |
| 1822 | Sd SonA 2St |
| 1823 | Sd SonA 3St |
| 1824 | Sd SonA 4St |
| 1825 | Sd SonA L1-4 |
| 1826 | Sd SonA R1-4 |
| 1827 | Sd SonA 1L |
| 1828 | Sd SonA 1R |
| 1829 | Sd SonA 2L |
| 1830 | Sd SonA 2R |
| 1831 | Sd SonA 3L |
| 1832 | Sd SonA 3R |
| 1833 | Sd SonA 4L |
| 1834 | Sd SonA 4R |
| 1835 | Sd Blues St1-3 |
| 1836 | Sd Blues St1-2 |
| 1837 | Sd Blues St2-3 |
| 1838 | Sd Blues St1/3 |
| 1839 | Sd Blues 1St |
| 1840 | Sd Blues 2St |
| 1841 | Sd Blues 3St |
| 1842 | Sd Blues L1-3 |
| 1843 | Sd Blues R1-3 |
| 1844 | Sd Blues 1L |
| 1845 | Sd Blues 1R |
| 1846 | Sd Blues 2L |
| 1847 | Sd Blues 2R |
| 1848 | Sd Blues 3L |
| 1849 | Sd Blues 3R |
| 1850 | Sd BluesHeart St1-3 |
| 1851 | Sd BluesHeart St1-2 |
| 1852 | Sd BluesHeart St2-3 |
| 1853 | Sd BluesHeart St1/3 |
| 1854 | Sd BluesHeart 1St |
| 1855 | Sd BluesHeart 2St |
| 1856 | Sd BluesHeart 3St |
| 1857 | Sd BluesHeart L1-3 |
| 1858 | Sd BluesHeart R1-3 |
| 1859 | Sd BluesHeart 1L |
| 1860 | Sd BluesHeart 1R |
| 1861 | Sd BluesHeart 2L |
| 1862 | Sd BluesHeart 2R |
| 1863 | Sd BluesHeart 3L |
| 1864 | Sd BluesHeart 3R |
| 1865 | Sd Tight St1-4 |
| 1866 | Sd Tight St1-3 |
| 1867 | Sd Tight St2-4 |
| 1868 | Sd Tight St1-2 |
| 1869 | Sd Tight St2-3 |
| 1870 | Sd Tight St3-4 |
| 1871 | Sd Tight 1St |
| 1872 | Sd Tight 2St |
| 1873 | Sd Tight 3St |
| 1874 | Sd Tight 4St |
| 1875 | Sd Tight L1-4 |
| 1876 | Sd Tight R1-4 |
| 1877 | Sd Tight 1L |
| 1878 | Sd Tight 1R |
| 1879 | Sd Tight 2L |
| 1880 | Sd Tight 2R |
| 1881 | Sd Tight 3L |
| 1882 | Sd Tight 3R |
| 1883 | Sd Tight 4L |
| 1884 | Sd Tight 4R |
| 1885 | Sd Hip St1-2 |
| 1886 | Sd Hip 1St |
| 1887 | Sd Hip 2St |
| 1888 | Sd Hip L1-2 |
| 1889 | Sd Hip R1-2 |
| 1890 | Sd Hip 1L |
| 1891 | Sd Hip 1R |
| 1892 | Sd Hip 2L |
| 1893 | Sd Hip 2R |
| 1894 | Sd Rock Open1 St |
| 1895 | Sd Rock Open1 L |
| 1896 | Sd Rock Open1 R |
| 1897 | Sd Rock Mute1 St |
| 1898 | Sd Roc kMute1 L |
| 1899 | Sd Rock Mute1 R |
| 1900 | Sd Rock Rim1 St |
| 1901 | Sd Rock Rim1 L |
| 1902 | Sd Rock Rim1 R |
| 1903 | Sd Rock Open2 St |
| 1904 | Sd Rock Open2 L |
| 1905 | Sd Rock Open2 R |
| 1906 | Sd Rock Mute2 St |
| 1907 | Sd Rock Mute2 L |
| 1908 | Sd Rock Mute2 R |
| 1909 | Sd Rock Rim2 St |
| 1910 | Sd Rock Rim2 L |
| 1911 | Sd Rock Rim2 R |
| 1912 | Sd Rock Flam St |
| 1913 | Sd Rock Flam L |
| 1914 | Sd Rock Flam R |
| 1915 | Sd Piccolo |
| 1916 | Sd Piccolo Rim1 |
| 1917 | Sd Piccolo Rim2 |
| 1918 | Sd Mid |
| 1919 | Sd Mid Rim |
| 1920 | Sd Ambience |
| 1921 | Sd PowerA 1-5St |
| 1922 | Sd PowerA 1-5L |
| 1923 | Sd PowerA 1-5R |
| 1924 | Sd PowerA 1-4St |
| 1925 | Sd PowerA 1-4L |
| 1926 | Sd PowerA 1-4R |
| 1927 | Sd PowerA 1St |
| 1928 | Sd PowerA 1L |
| 1929 | Sd PowerA 1R |
| 1930 | Sd PowerA 2St |
| 1931 | Sd PowerA 2L |
| 1932 | Sd PowerA 2R |
| 1933 | Sd PowerA 3St |
| 1934 | Sd PowerA 3L |
| 1935 | Sd PowerA 3R |
| 1936 | Sd PowerA 4St |
| 1937 | Sd PowerA 4L |
| 1938 | Sd PowerA 4R |
| 1939 | Sd PowerA 5St |
| 1940 | Sd PowerA 5L |
| 1941 | Sd PowerA 5R |
| 1942 | Sd PowerB 1-5St |
| 1943 | Sd PowerB 1-5L |
| 1944 | Sd PowerB 1-5R |
| 1945 | Sd PowerB 1-4St |
| 1946 | Sd PowerB 1-4L |
| 1947 | Sd PowerB 1-4R |
| 1948 | Sd PowerB 1St |
| 1949 | Sd PowerB 1L |
| 1950 | Sd PowerB 1R |
| 1951 | Sd PowerB 2St |
| 1952 | Sd PowerB 2L |
| 1953 | Sd PowerB 2R |
| 1954 | Sd PowerB 3St |
| 1955 | Sd PowerB 3L |
| 1956 | Sd PowerB 3R |
| 1957 | Sd PowerB 4St |
| 1958 | Sd PowerB 4L |
| 1959 | Sd PowerB 4R |
| 1960 | Sd PowerB 5St |
| 1961 | Sd PowerB 5L |
| 1962 | Sd PowerB 5R |
| 1963 | Sd PowerB SSt |
| 1964 | Sd PowerB SL |
| 1965 | Sd PowerB SR |
| 1966 | Sd PowerC 1-5St |
| 1967 | Sd PowerC 1-5L |
| 1968 | Sd PowerC 1-5R |
| 1969 | Sd PowerC 1-4St |
| 1970 | Sd PowerC 1-4L |
| 1971 | Sd PowerC 1-4R |
| 1972 | Sd PowerC 1St |
| 1973 | Sd PowerC 1L |
| 1974 | Sd PowerC 1R |
| 1975 | Sd PowerC 2St |
| 1976 | Sd PowerC 2L |
| 1977 | Sd PowerC 2R |
| 1978 | Sd PowerC 3St |
| 1979 | Sd PowerC 3L |
| 1980 | Sd PowerC 3R |
| 1981 | Sd PowerC 4St |
| 1982 | Sd PowerC 4L |
| 1983 | Sd PowerC 4R |
| 1984 | Sd PowerC 5St |
| 1985 | Sd PowerC 5L |
| 1986 | Sd PowerC 5R |
| 1987 | Sd PowerD 1-5St |
| 1988 | Sd PowerD 1-5L |
| 1989 | Sd PowerD 1-5R |
| 1990 | Sd PowerD 1-4St |
| 1991 | Sd PowerD 1-4L |
| 1992 | Sd PowerD 1-4R |
| 1993 | Sd PowerD 1St |
| 1994 | Sd PowerD 1L |
| 1995 | Sd PowerD 1R |
| 1996 | Sd PowerD 2St |
| 1997 | Sd PowerD 2L |
| 1998 | Sd PowerD 2R |
| 1999 | Sd PowerD 3St |
| 2000 | Sd PowerD 3L |
| 2001 | Sd PowerD 3R |
| 2002 | Sd PowerD 4St |
| 2003 | Sd PowerD 4L |
| 2004 | Sd PowerD 4R |
| 2005 | Sd PowerD 5St |
| 2006 | Sd PowerD 5L |
| 2007 | Sd PowerD 5R |
| 2008 | Sd Gate1 |
| 2009 | Sd Gate2 |
| 2010 | Sd LdwHMono |
| 2011 | Sd BreakRim |
| 2012 | Sd Dry |
| 2013 | Sd Heavy |
| 2014 | Sd GM |
| 2015 | Sd Rock Stick1 St |
| 2016 | Sd Rock Stick1 L |
| 2017 | Sd Rock Stick1 R |
| 2018 | Sd Rock Stick2 St |
| 2019 | Sd Rock Stick2 L |
| 2020 | Sd Rock Stick2 R |
| 2021 | Sd Hip Stick1 |
| 2022 | Sd Hip Stick2 |
| 2023 | Sd Hip Stick3 |
| 2024 | Sd Hip Stick4 |
| 2025 | Sd Hip Stick5 |
| 2026 | Sd Hip Stick6 St |
| 2027 | Sd Hip Stick6 L |
| 2028 | Sd Hip Stick6 R |
| 2029 | Sd Hip Stick7 |
| 2030 | Sd Hip Stick8 |
| 2031 | Sd Closed Rim St |
| 2032 | Sd Closed Rim L |
| 2033 | Sd Closed Rim R |
| 2034 | Sd Closed Rim2 |
| 2035 | Sd Closed Rim3 |
| 2036 | Sd RockRoll St |
| 2037 | Sd RockRoll L |
| 2038 | Sd RockRoll R |
| 2039 | Sd RockRollD St |
| 2040 | Sd RockRollD L |
| 2041 | Sd RockRollD R |
| 2042 | Sd LiveRoll St |
| 2043 | Sd LiveRoll L |
| 2044 | Sd LiveRoll R |
| 2045 | Sd Roll Mono |
| 2046 | Sd Brush Soft St |
| 2047 | Sd Brush Soft L |
| 2048 | Sd Brush Soft R |
| 2049 | Sd Brush Med St |
| 2050 | Sd Brush Med L |
| 2051 | Sd Brush Med R |
| 2052 | Sd Brush vari St |
| 2053 | Sd Brush vari L |
| 2054 | Sd Brush vari R |
| 2055 | Sd Closed Rim4 St |
| 2056 | Sd Closed Rim4 L |
| 2057 | Sd Closed Rim4 R |
| 2058 | Sd Brush Swir St |
| 2059 | Sd Brush Swir L |
| 2060 | Sd Brush Swir R |
| 2061 | Sd Brush SwirAtt St |
| 2062 | Sd Brush SwirAtt L |
| 2063 | Sd Brush SwirAtt R |
| 2064 | Sd Orch1 Sw St |
| 2065 | Sd Orch1 S St |
| 2066 | Sd Orch1 H St |
| 2067 | Sd Orch1 Sw L |
| 2068 | Sd Orch1 Sw R |
| 2069 | Sd Orch1 S L |
| 2070 | Sd Orch1 H L |
| 2071 | Sd Orch1 S R |
| 2072 | Sd Orch1 H R |
| 2073 | Sd Orch2 SwSt |
| 2074 | Sd Orch2 S St |
| 2075 | Sd Orch2 H St |
| 2076 | Sd Orch2 Sw L |
| 2077 | Sd Orch2 Sw R |
| 2078 | Sd Orch2 S L |
| 2079 | Sd Orch2 H L |
| 2080 | Sd Orch2 S R |
| 2081 | Sd Orch2 H R |
| 2082 | Sd Orch Roll St |
| 2083 | Sd Orch Roll L |
| 2084 | Sd Orch Roll R |
| 2085 | Sd Elec1 |
| 2086 | Sd Elec2 |
| 2087 | Sd Elec3 |
| 2088 | Sd Elec4 |
| 2089 | Sd Elec5 |
| 2090 | Sd Elec6 |
| 2091 | Sd Elec7 |
| 2092 | Sd Elec8 |
| 2093 | Sd Elec9 |
| 2094 | Sd Elec10 |
| 2095 | Sd Elec11 |
| 2096 | Sd Elec12 |
| 2097 | Sd T9-1 |
| 2098 | Sd T9-2 |
| 2099 | Sd T9-3 |
| 2100 | Sd T9-4 |
| 2101 | Sd T9-5 |
| 2102 | Sd T9Gate |
| 2103 | Sd T9Rim |
| 2104 | Sd T8-1 |
| 2105 | Sd T8-2 |
| 2106 | Sd T8-3 |
| 2107 | Sd T8-4 |
| 2108 | Sd T8-5 |
| 2109 | Sd T8 Rim |
| 2110 | Sd AnSm |
| 2111 | Sd AnSm Rim |
| 2112 | Sd AnCR |
| 2113 | Sd AnCR Rim |
| 2114 | Sd Human1 |
| 2115 | Sd Human2 |
| 2116 | Sd Jungle1 |
| 2117 | Sd Jungle2 |
| 2118 | Sd Jungle3 |
| 2119 | Sd JungleFX |
| 2120 | Sd D&B1 |
| 2121 | Sd D&B2 |
| 2122 | Sd D&B3 |
| 2123 | Sd D&B4 |
| 2124 | Sd R&B1 |
| 2125 | Sd R&B1 Rim |
| 2126 | Sd R&B2 |
| 2127 | Sd Hip1 |
| 2128 | Sd Hip2 |
| 2129 | Sd Hip3 |
| 2130 | Sd Hip Gate |
| 2131 | Sd Hip Rim1 |
| 2132 | Sd Hip Rim2 |
| 2133 | Sd Hip Rim3 |
| 2134 | Sd Hip Rim4 |
| 2135 | Sd Hip Rim5 |
| 2136 | Sd Break1 |
| 2137 | Sd Break2 |
| 2138 | Sd Break3 |
| 2139 | Sd Break Heavy |
| 2140 | Sd Break Roll |
| 2141 | Sd FX1 |
| 2142 | Sd FX2 |
| 2143 | Sd FX3 |
| 2144 | Sd FX4 |
| 2145 | Sd ClapAna |
| 2146 | Sd Dist |
| 2147 | Sd Cut |
| 2148 | Sd Garg H |
| 2149 | Sd Garg L |
| 2150 | Sd FM |
| 2151 | Sd FM Rim |
| 2152 | Sd Syn |
| 2153 | Sd Clappy |
| 2154 | Sd Timbr |
| 2155 | Sd Wood |
| 2156 | Sd Hammer |
| 2157 | Sd Lo-Fi |
| 2158 | Sd Rim SE |
| 2159 | Sd HipHop1 |
| 2160 | Sd HipHop2 |
| 2161 | Sd HipHop3 |
| 2162 | Sd HipHop5 |
| 2163 | Sd HipHop6 |
| 2164 | Sd HipHop7 |
| 2165 | Sd HipHop9 |
| 2166 | Sd HipHop10 |
| 2167 | Sd HipHop11 |
| 2168 | Sd HipHop Rim1 |
| 2169 | Sd HipHop Rim2 |
| 2170 | Sd HipHop Rim3 |
| 2171 | Sd HipHop Rim4 |
| 2172 | Sd HipHop Rim5 |
| 2173 | Sd HipHop Rim6 |
| 2174 | HH Closed 1-4St |
| 2175 | HH Closed 1St |
| 2176 | HH Closed 2St |
| 2177 | HH Closed 3St |
| 2178 | HH Closed 4St |
| 2179 | HH Closed 1-4L |
| 2180 | HH Closed 1-4R |
| 2181 | HH Closed 1L |
| 2182 | HH Closed 2L |
| 2183 | HH Closed 3L |
| 2184 | HH Closed 4L |
| 2185 | HH Closed 1R |
| 2186 | HH Closed 2R |
| 2187 | HH Closed 3R |
| 2188 | HH Closed 4R |
| 2189 | HH Closed 1-4RL |
| 2190 | HH Closed 1RL |
| 2191 | HH Closed 2RL |
| 2192 | HH Closed 3RL |
| 2193 | HH Closed 4RL |
| 2194 | HH Pedal 1-3St |
| 2195 | HH Pedal 1 St |
| 2196 | HH Pedal 2 St |
| 2197 | HH Pedal 3 St |
| 2198 | HH Pedal 1-3 L |
| 2199 | HH Pedal 1-3 R |
| 2200 | HH Pedal 1 L |
| 2201 | HH Pedal 2 L |
| 2202 | HH Pedal 3 L |
| 2203 | HH Pedal 1 R |
| 2204 | HH Pedal 2 R |
| 2205 | HH Pedal 3 R |
| 2206 | HH Pedal 1-3RL |
| 2207 | HH Pedal 1 RL |
| 2208 | HH Pedal 2 RL |
| 2209 | HH Pedal 3 RL |
| 2210 | HH Open 1-2St |
| 2211 | HH Open 1St |
| 2212 | HH Open 2St |
| 2213 | HH Open 1-2L |
| 2214 | HH Open 1-2R |
| 2215 | HH Open 1L |
| 2216 | HH Open 2L |
| 2217 | HH Open 1R |
| 2218 | HH Open 2R |
| 2219 | HH Open 1-2RL |
| 2220 | HH Open 1RL |
| 2221 | HH Open 2RL |
| 2222 | HH Closed Foot St |
| 2223 | HH Closed Foot L |
| 2224 | HH Closed Foot R |
| 2225 | HH Closed Foot RL |
| 2226 | HH Half Open2 St |
| 2227 | HH Half Open2 L |
| 2228 | HH Half Open2 R |
| 2229 | HH Half Open2 RL |
| 2230 | HH Open2 St |
| 2231 | HH Open2 L |
| 2232 | HH Open2 R |
| 2233 | HH Open2 RL |
| 2234 | HH Closed Rock Sw St |
| 2235 | HH Closed Rock Sw RL 2335       Dr   HH Closed D&B |
| 2236 | HH Closed Rock S St |
| 2237 | HH Closed Rock S RL |
| 2238 | HH Closed Rock H St |
| 2239 | HH Closed Rock H RL |
| 2240 | HH Closed Rock Sw L |
| 2241 | HH Closed Rock Sw R |
| 2242 | HH Closed Rock S L |
| 2243 | HH Closed Rock S R |
| 2244 | HH Closed Rock H L |
| 2245 | HH Closed Rock H R |
| 2246 | HH Pedal Rock Sw St |
| 2247 | HH Pedal Rock Sw RL |
| 2248 | HH Pedal Rock Sw L |
| 2249 | HH Pedal Rock Sw R |
| 2250 | HH Closed Rock 2St |
| 2251 | HH Closed Rock 2L |
| 2252 | HH Closed Rock 2R |
| 2253 | HH Closed Rock 2RL |
| 2254 | HH Pedal Rock St |
| 2255 | HH Pedal Rock L |
| 2256 | HH Pedal Rock R |
| 2257 | HH Pedal Rock RL |
| 2258 | HH Open Rock Sw St |
| 2259 | HH Open Rock Sw RL |
| 2260 | HH Open Rock St |
| 2261 | HH Open Rock RL |
| 2262 | HH Half Open Rock St |
| 2263 | HH Open Rock Sw L |
| 2264 | HH Open Rock Sw R |
| 2265 | HH Open Rock L |
| 2266 | HH Open Rock R |
| 2267 | HH Half Open Rock L |
| 2268 | HH Half Open Rock R |
| 2269 | HH Half Open Rock RL |
| 2270 | HH Closed Mono |
| 2271 | HH Open Mono |
| 2272 | HH Pedal Mono |
| 2273 | HH Power ClTip 1-4St |
| 2274 | HH Power ClTip 1-4L |
| 2275 | HH Power ClTip 1-4R |
| 2276 | HH Power ClTip 1-4RL |
| 2277 | HH Power ClTip 1St |
| 2278 | HH Power ClTip 1L |
| 2279 | HH Power ClTip 1R |
| 2280 | HH Power ClTip 1RL |
| 2281 | HH Power ClTip 2St |
| 2282 | HH Power ClTip 2L |
| 2283 | HH Power ClTip 2R |
| 2284 | HH Power ClTip 2RL |
| 2285 | HH Power ClTip 3St |
| 2286 | HH Power ClTip 3L |
| 2287 | HH Power ClTip 3R |
| 2288 | HH Power ClTip 3RL |
| 2289 | HH Power ClTip 4St |
| 2290 | HH Power ClTip 4L |
| 2291 | HH Power ClTip 4R |
| 2292 | HH Power ClTip 4RL |
| 2293 | HH Power ClEgde1-4St |
| 2294 | HH Power ClEgde1-4L |
| 2295 | HH Power ClEgde1-4R |
| 2296 | HH Power ClEgde1-4RL 2396       Dr   Tom Power03 1L |
| 2297 | HH Power ClEgde 1St |
| 2298 | HH Power ClEgde 1L |
| 2299 | HH Power ClEgde 1R |
| 2300 | HH Power ClEgde 1RL |
| 2301 | HH Power ClEgde 2St |
| 2302 | HH Power ClEgde 2L |
| 2303 | HH Power ClEgde 2R |
| 2304 | HH Power ClEgde 2RL |
| 2305 | HH Power ClEgde 3St |
| 2306 | HH Power ClEgde 3L |
| 2307 | HH Power ClEgde 3R |
| 2308 | HH Power ClEgde 3RL |
| 2309 | HH Power ClEgde 4St |
| 2310 | HH Power ClEgde 4L |
| 2311 | HH Power ClEgde 4R |
| 2312 | HH Power ClEgde 4RL |
| 2313 | HH Power ClPedal St |
| 2314 | HH Power ClPedal L |
| 2315 | HH Power ClPedal R |
| 2316 | HH Power ClPedal RL |
| 2317 | HH Power Open EdgeSt |
| 2318 | HH Power Open EdgeL |
| 2319 | HH Power Open EdgeR |
| 2320 | HH Power Open EdgeRL |
| 2321 | HH Brush Closed |
| 2322 | HH Brush Open |
| 2323 | HH Brush Pedal |
| 2324 | HH Closed T9 |
| 2325 | HH Open T9 |
| 2326 | HH Closed T8-1 |
| 2327 | HH Open T8-1 |
| 2328 | HH Closed T8-2 |
| 2329 | HH Open T8-2 |
| 2330 | HH Closed RX5 |
| 2331 | HH Closed AnCR |
| 2332 | HH Open AnCR |
| 2333 | HH Closed Break |
| 2334 | HH Pedal Break |
| 2336 | HH Pedal D&B |
| 2337 | HH Open D&B |
| 2338 | HH Reverse D&B |
| 2339 | HH Closed Tek |
| 2340 | HH Open Tek |
| 2341 | HH Closed Hip |
| 2342 | HH Pedal Hip |
| 2343 | HH Open Hip |
| 2344 | HH Closed Lo-Fi |
| 2345 | HH Open Lo-Fi |
| 2346 | HH Closed Syn |
| 2347 | HH Open Syn |
| 2348 | HH Closed FX |
| 2349 | HH Open FX |
| 2350 | HH Open Human |
| 2351 | Tom Hi St |
| 2352 | Tom Hi L |
| 2353 | Tom Hi R |
| 2354 | Tom Hi RL |
| 2355 | Tom Mid St |
| 2356 | Tom Mid L |
| 2357 | Tom Mid R |
| 2358 | Tom Mid RL |
| 2359 | Tom Low St |
| 2360 | Tom Low L |
| 2361 | Tom Low R |
| 2362 | Tom Low RL |
| 2363 | Tom Floor St |
| 2364 | Tom Floor L |
| 2365 | Tom Floor R |
| 2366 | Tom Floor RL |
| 2367 | Tom Rock Hi St |
| 2368 | Tom Rock Hi L |
| 2369 | Tom Rock Hi R |
| 2370 | Tom Rock Hi RL |
| 2371 | Tom Rock Mid St |
| 2372 | Tom Rock Mid L |
| 2373 | Tom Rock Mid R |
| 2374 | Tom Rock Mid RL |
| 2375 | Tom Rock Low St |
| 2376 | Tom Rock Low L |
| 2377 | Tom Rock Low R |
| 2378 | Tom Rock Low RL |
| 2379 | Tom Power01 1-2St |
| 2380 | Tom Power01 1-2L |
| 2381 | Tom Power01 1-2R |
| 2382 | Tom Power01 1-2RL |
| 2383 | Tom Power01 1St |
| 2384 | Tom Power01 1L |
| 2385 | Tom Power01 1R |
| 2386 | Tom Power01 1RL |
| 2387 | Tom Power01 2St |
| 2388 | Tom Power01 2L |
| 2389 | Tom Power01 2R |
| 2390 | Tom Power01 2RL |
| 2391 | Tom Power03 1-2St |
| 2392 | Tom Power03 1-2L |
| 2393 | Tom Power03 1-2R |
| 2394 | Tom Power03 1-2RL |
| 2395 | Tom Power03 1St |
| 2397 | Tom Power03 1R |
| 2398 | Tom Power03 1RL |
| 2399 | Tom Power03 2St |
| 2400 | Tom Power03 2L |
| 2401 | Tom Power03 2R |
| 2402 | Tom Power03 2RL |
| 2403 | Tom Power04 1-2St |
| 2404 | Tom Power04 1-2L |
| 2405 | Tom Power04 1-2R |
| 2406 | Tom Power04 1-2RL |
| 2407 | Tom Power04 1St |
| 2408 | Tom Power04 1L |
| 2409 | Tom Power04 1R |
| 2410 | Tom Power04 1RL |
| 2411 | Tom Power04 2St |
| 2412 | Tom Power04 2L |
| 2413 | Tom Power04 2R |
| 2414 | Tom Power04 2RL |
| 2415 | Tom Power05 1-2St |
| 2416 | Tom Power05 1-2L |
| 2417 | Tom Power05 1-2R |
| 2418 | Tom Power05 1-2RL |
| 2419 | Tom Power05 1St |
| 2420 | Tom Power05 1L |
| 2421 | Tom Power05 1R |
| 2422 | Tom Power05 1RL |
| 2423 | Tom Power05 2St |
| 2424 | Tom Power05 2L |
| 2425 | Tom Power05 2R |
| 2426 | Tom Power05 2RL |
| 2427 | Tom Brush Hi St |
| 2428 | Tom Brush Hi L |
| 2429 | Tom Brush Hi R |
| 2430 | Tom Brush Hi RL |
| 2431 | Tom Brush Mid St |
| 2432 | Tom Brush Mid L |
| 2433 | Tom Brush Mid R |
| 2434 | Tom Brush Mid RL |
| 2435 | Tom Brush Low St |
| 2436 | Tom Brush Low L |
| 2437 | Tom Brush Low R |
| 2438 | Tom Brush Low RL |
| 2439 | Tom Brush floor St |
| 2440 | Tom Brush Floor L |
| 2441 | Tom Brush Floor R |
| 2442 | Tom Brush Floor RL |
| 2443 | Tom Mono Hi |
| 2444 | Tom Mono Lo |
| 2445 | Tom Dry Hi |
| 2446 | Tom Dry Lo |
| 2447 | Tom Ambience Hi |
| 2448 | Tom Ambience Lo |
| 2449 | Tom T9 Hi |
| 2450 | Tom T9 Lo |
| 2451 | Tom T8 |
| 2452 | Tom Syn1 |
| 2453 | Tom Syn2 |
| 2454 | Tom AnSm |
| 2455 | Tom Dist Hi |
| 2456 | Tom Dist Lo |
| 2457 | Crash1 St |
| 2458 | Crash1 L |
| 2459 | Crash1 R |
| 2460 | Crash1 RL |
| 2461 | Crash2 St |
| 2462 | Crash2 L |
| 2463 | Crash2 R |
| 2464 | Crash2 RL |
| 2465 | Crash3 |
| 2466 | Crash4 |
| 2467 | Crash Brush1 St |
| 2468 | Crash Brush1 L |
| 2469 | Crash Brush1 R |
| 2470 | Crash Brush1 RL |
| 2471 | Crash Brush Cup St |
| 2472 | Cr |
| 2501 | Ride Brush2 St |
| 2502 | Ride Brush2 L |
| 2503 | Ride Brush2 R |
| 2504 | Ride Brush2 RL |
| 2505 | Ride Cup2 St |
| 2506 | Ride Cup2 L |
| 2507 | Ride Cup2 R |
| 2508 | Ride Cup2 RL |
| 2509 | Ride Mono |
| 2510 | Ride Cup Mono |
| 2511 | Ride Cup Mono2 |
| 2512 | China St |
| 2513 | China L |
| 2514 | China R |
| 2515 | China RL |
| 2516 | China2 |
| 2517 | Splash St |
| 2518 | Splash L |
| 2519 | Splash R |
| 2520 | Splash RL |
| 2521 | Crash T9 |
| 2522 | Crash T8 |
| 2523 | Crash Syn |
| 2524 | Ride T9 |
| 2525 | Reverse Cymbal |

### Categoria `Ep` (59 registros)

| No. | Waveform Name |
|---:|---|
| 49 | EP1 Sw |
| 50 | EP1 Soft |
| 51 | EP1 Soft+ |
| 52 | EP1 Soft- |
| 53 | EP1 Med |
| 54 | EP1 Med+ |
| 55 | EP1 Med- |
| 56 | EP1 Hard |
| 57 | EP1 Hard+ |
| 58 | EP1 Hard- |
| 59 | EP2 Sw |
| 60 | EP2 Soft1 |
| 61 | EP2 Soft1+ |
| 62 | EP2 Soft1- |
| 63 | EP2 Soft2 |
| 64 | EP2 Soft2+ |
| 65 | EP2 Soft2- |
| 66 | EP2 Hard1 |
| 67 | EP2 Hard1+ |
| 68 | EP2 Hard1- |
| 69 | EP2 Hard2 |
| 70 | EP2 Hard2+ |
| 71 | EP2 Hard2- |
| 72 | EP3 Sw |
| 73 | EP3 Soft1 |
| 74 | EP3 Soft1+ |
| 75 | EP3 Soft1- |
| 76 | EP3 Soft2 |
| 77 | EP3 Soft2+ |
| 78 | EP3 Soft2- |
| 79 | EP3 Hard1 |
| 80 | EP3 Hard1+ |
| 81 | EP3 Hard1- |
| 82 | EP3 Hard2 |
| 83 | EP3 Hard2+ |
| 84 | EP3 Hard2- |
| 85 | EP Key Off |
| 86 | Wurli EP Soft |
| 87 | Wurli EP Soft+ |
| 88 | Wurli EP Soft- |
| 89 | Wurli EP Med |
| 90 | Wurli EP Med+ |
| 91 | Wurli EP Med- |
| 92 | Wurli EP Hard |
| 93 | Wurli EP Hard+ |
| 94 | Wurli EP Hard- |
| 95 | Wurli EP Key Off |
| 96 | DX1 |
| 97 | DX2 |
| 98 | DX3 |
| 99 | DX4 |
| 100 | DX Body Soft |
| 101 | DX Body Med |
| 102 | DX Body Hard |
| 103 | DX Attack1 |
| 104 | DX Attack2 |
| 105 | DX Attack3 |
| 106 | DX Attack4 |
| 107 | DX Attack5 |

### Categoria `Gt` (136 registros)

| No. | Waveform Name |
|---:|---|
| 221 | Nylon Open Soft St |
| 222 | Nylon Open Soft L |
| 223 | Nylon Open Soft R |
| 224 | Nylon Open Med St |
| 225 | Nylon Open Med L |
| 226 | Nylon Open Med R |
| 227 | Nylon Open Hard St |
| 228 | Nylon Open Hard L |
| 229 | Nylon Open Hard R |
| 230 | Nylon Open Sw St |
| 231 | Nylon Open Sw L |
| 232 | Nylon Open Sw R |
| 233 | Nylon Open Sw Kb St |
| 234 | Nylon Open Sw Kb L |
| 235 | Nylon Open Sw Kb R |
| 236 | Nylon Dead Notes St |
| 237 | Nylon Dead Notes L |
| 238 | Nylon Dead Notes R |
| 239 | Nylon Mute St |
| 240 | Nylon Mute L |
| 241 | Nylon Mute R |
| 242 | Nylon Hammer St |
| 243 | Nylon Hammer L |
| 244 | Nylon Hammer R |
| 245 | Nylon Slide St |
| 246 | Nylon Slide L |
| 247 | Nylon Slide R |
| 248 | Nylon Harmonics St |
| 249 | Nylon Harmonics L |
| 250 | Nylon Harmonics R |
| 251 | Nylon FX St |
| 252 | Nylon FX L |
| 253 | Nylon FX R |
| 254 | Steel Open Soft St |
| 255 | Steel Open Soft L |
| 256 | Steel Open Soft R |
| 257 | Steel Open Med St |
| 258 | Steel Open Med L |
| 259 | Steel Open Med R |
| 260 | Steel Open Hard St |
| 261 | Steel Open Hard L |
| 262 | Steel Open Hard R |
| 263 | Steel Open Sw St |
| 264 | Steel Open Sw L |
| 265 | Steel Open Sw R |
| 266 | Steel Open Sw Kb St |
| 267 | Steel Open Sw Kb L |
| 268 | Steel Open Sw Kb R |
| 269 | Steel Hammer On St |
| 270 | Steel Hammer On L |
| 271 | Steel Hammer On R |
| 272 | Steel Slide St |
| 273 | Steel Slide L |
| 274 | Steel Slide R |
| 275 | Steel Harmonics St |
| 276 | Steel Harmonics L |
| 277 | Steel Harmonics R |
| 278 | Steel Mute St |
| 279 | Steel Mute L |
| 280 | Steel Mute R |
| 281 | Steel Dead Notes St |
| 282 | Steel Dead Notes L |
| 283 | Steel Dead Notes R |
| 284 | Steel FX St |
| 285 | Steel FX L |
| 286 | Steel FX R |
| 287 | High Strings Soft St |
| 288 | High Strings Soft L |
| 289 | High Strings Soft R |
| 290 | High Strings Hard St |
| 291 | High Strings Hard L |
| 292 | High Strings Hard R |
| 293 | High Strings FX St |
| 294 | High Strings FX L |
| 295 | High Strings FX R |
| 296 | High Strings FX2 St |
| 297 | Clean Open Med |
| 298 | Clean Open Hard |
| 299 | Clean Open Sw |
| 300 | Clean Open Sw Kb |
| 301 | Clean Hammer On |
| 302 | Clean Slap |
| 303 | Clean Slide |
| 304 | Clean Harmonics |
| 305 | Clean Mute |
| 306 | Clean Dead |
| 307 | Clean FX |
| 308 | 60s Clean Open Soft |
| 309 | 60s Clean Open Med |
| 310 | 60s Clean Open Hard |
| 311 | 60s Clean Open Sw |
| 312 | 60s Clean Open Sw Kb |
| 313 | 60s Clean Open Sw2 |
| 314 | 60s Clean Dead |
| 315 | 60s Clean Mute |
| 316 | 60s Clean Hammer On |
| 317 | 60s Clean Slide |
| 318 | 60s Clean Harmonics |
| 319 | 60s Clean FX |
| 320 | 60s Clean Slap |
| 321 | Jazz Guitar |
| 322 | Vintage Amp1 |
| 323 | Vintage Amp2 |
| 324 | Neck Pickup |
| 325 | Distortion Open |
| 326 | Distortion Harmonics |
| 327 | Distortion Mute |
| 328 | Overdrive Open |
| 329 | Overdrive Mute |
| 330 | Distortion FX |
| 331 | Dist/Overdrive FX |
| 332 | Feedback |
| 333 | Power Chord St |
| 334 | Power Chord Mono |
| 335 | Play FX Mix |
| 336 | Power Chord FX St |
| 337 | Power Chord FX Mono |
| 338 | Banjo |
| 837 | Sitar |
| 838 | Sitar Waves1 |
| 839 | Sitar Waves2 |
| 840 | Sitar Waves3 |
| 841 | Sitar Waves4 |
| 842 | Sitar Waves5 |
| 843 | Sitar Waves6 |
| 844 | Tambura |
| 845 | Tambura Waves1 |
| 846 | Tambura Waves2 |
| 847 | Tambura Waves3 |
| 848 | Santur |
| 849 | Ud |
| 850 | Kanun |
| 851 | Baglama |
| 852 | Bouzouki |
| 853 | Shamisen |
| 854 | Koto |

### Categoria `Kb` (12 registros)

| No. | Waveform Name |
|---:|---|
| 108 | Clav1 |
| 109 | Clav1+ |
| 110 | Clav1- |
| 111 | Clav2 |
| 112 | Clav2+ |
| 113 | Clav2- |
| 114 | Clav3 |
| 115 | Clav3+ |
| 116 | Clav3- |
| 117 | Clav Key Off |
| 118 | Harpsichord |
| 119 | Celesta |

### Categoria `Me` (134 registros)

| No. | Waveform Name |
|---:|---|
| 1110 | Birch St |
| 1111 | Birch L |
| 1112 | Birch R |
| 1113 | Willow St |
| 1114 | Willow L |
| 1115 | Willow R |
| 1116 | Anemone St |
| 1117 | Anemone L |
| 1118 | Anemone R |
| 1119 | Magnitude St |
| 1120 | Magnitude L |
| 1121 | Magnitude R |
| 1122 | SabreTone |
| 1123 | String Pad St |
| 1124 | String Pad L |
| 1125 | String Pad R |
| 1126 | VocalRes |
| 1127 | Orchestra Hit1 St |
| 1128 | Orchestra Hit1 L |
| 1129 | Orchestra Hit1 R |
| 1130 | Orchestra Hit2 St |
| 1131 | Orchestra Hit2 L |
| 1132 | Orchestra Hit2 R |
| 1133 | Orchestra Hit3 |
| 1134 | Vox Bell |
| 1135 | Mellow |
| 1136 | FX Chime |
| 1137 | BellAir |
| 1138 | BigSyn |
| 1139 | Trance Choir |
| 1140 | StabOrgan1 |
| 1141 | Eery |
| 1142 | Electer |
| 1143 | HH Hit |
| 1144 | VoxAlk |
| 1145 | MultiPiano |
| 1146 | Bell Choir |
| 1147 | Bell Choir Lp |
| 1148 | Dirty Perc |
| 1149 | Hi-Lo |
| 1150 | AirHose St |
| 1151 | AirHose L |
| 1152 | AirHose R |
| 1153 | Bubble |
| 1154 | Swarm |
| 1155 | Lektronica |
| 1156 | Space Scream |
| 1157 | Radio Noise |
| 1158 | Ooh Feedback |
| 1159 | Fairwave |
| 1160 | Hoo |
| 1161 | Mind Bell |
| 1162 | Loop145 |
| 1163 | X-Fade |
| 1164 | Resonance X-Fade |
| 1165 | Quiek |
| 1166 | LFO Seq |
| 1167 | Hop FX1 |
| 1168 | Hop FX2 |
| 1169 | Sonar1 |
| 1170 | Sonar2 |
| 1171 | Hit Orchestra1 |
| 1172 | Hit Brass |
| 1173 | Stab Orchestra |
| 1174 | Stab Giant |
| 1175 | Stab Hard |
| 1176 | Stab Organ2 |
| 1177 | Stab Aah |
| 1178 | Hit Uhh |
| 1179 | Hit Orchestra2 |
| 1180 | Vox Drum |
| 1181 | Raspberry |
| 1182 | Digi Breath |
| 1183 | Engine Room St |
| 1184 | Engine Room L |
| 1185 | Engine Room R |
| 1186 | DigiHeli |
| 1187 | Shower St |
| 1188 | Shower L |
| 1189 | Shower R |
| 1190 | Computer St |
| 1191 | Computer L |
| 1192 | Computer R |
| 1193 | Chatter |
| 1194 | Fx Cymbals St |
| 1195 | Fx Cymbals L |
| 1196 | Fx Cymbals R |
| 1197 | Moving Chime St |
| 1198 | Moving Chime L |
| 1199 | Moving Chime R |
| 1200 | Neo Seq Em All |
| 1201 | Neo Seq Em-1 |
| 1202 | Neo Seq Em-2 |
| 1203 | Neo Seq Em-3 |
| 1204 | Neo Seq Em-4 |
| 1205 | Neo Seq Em-5 |
| 1206 | Neo Seq Em-6 |
| 1207 | Neo Seq Em-7 |
| 1208 | Neo Seq Em-8 |
| 1209 | Whisper Seq Bb |
| 1210 | Whisper Seq Bb Of |
| 1211 | Woody Seq St |
| 1212 | Woody Seq L |
| 1213 | Woody Seq R |
| 1214 | Motion Beam |
| 1215 | Warning Mod |
| 1216 | Neo Seq2 Em All |
| 1217 | Neo Seq2 Em-1 |
| 1218 | Neo Seq2 Em-2 |
| 1219 | Neo Seq2 Em-3 |
| 1220 | Neo Seq2 Em-4 |
| 1221 | Neo Seq2 Em-5 |
| 1222 | Neo Seq2 Em-6 |
| 1223 | Neo Seq2 Em-7 |
| 1224 | Neo Seq2 Em-8 |
| 1225 | Portamento Lead Seq |
| 1226 | Aero Seq All |
| 1227 | Aero Seq-1 |
| 1228 | Aero Seq-2 |
| 1229 | Aero Seq-3 |
| 1230 | Aero Seq-4 |
| 1231 | Aero Seq-5 |
| 1232 | Aero Seq-6 |
| 1233 | Aero Seq-7 |
| 1234 | Aero Seq-8 |
| 1235 | Aero Seq-9 |
| 1236 | Aero Seq-10 |
| 1237 | Aero Seq-11 |
| 1238 | Aero Seq-12 |
| 1239 | Aero Seq-13 |
| 1240 | Aero Seq-14 |
| 1241 | Aero Seq-15 |
| 1242 | Aero Seq-16 |
| 1243 | FM Tubular Bass |

### Categoria `Or` (75 registros)

| No. | Waveform Name |
|---:|---|
| 146 | Rock Chorus Vibrato |
| 147 | Rock Percussion |
| 148 | Rock2 |
| 149 | Rock2+ |
| 150 | Rock2- |
| 151 | Jazz w/Percussion |
| 152 | Jazz w/Percussion- |
| 153 | Jazz |
| 154 | Jazz+ |
| 155 | Jazz- |
| 156 | Full Draw |
| 157 | Full Draw+ |
| 158 | Full Draw- |
| 159 | Swish |
| 160 | Swish- |
| 161 | Bow |
| 162 | Bow Chorus Vibrato |
| 163 | Gospel |
| 164 | Soul |
| 165 | 1st Four Draw |
| 166 | Draw 16’ |
| 167 | Draw 5 1/3 |
| 168 | Draw 8’ |
| 169 | Draw 4’ |
| 170 | Draw 2 2/3 |
| 171 | Draw 2’ |
| 172 | Draw 1 3/5 |
| 173 | Draw 1 1/3 |
| 174 | Draw 1’ |
| 175 | Draw 16’ Of |
| 176 | Draw 5 1/3 Of |
| 177 | Draw 8’ Of |
| 178 | Draw 4’ Of |
| 179 | Draw 2 2/3 Of |
| 180 | Draw 2’ Of |
| 181 | Draw 1 3/5 Of |
| 182 | Draw 1 1/3 Of |
| 183 | Draw 1’ Of |
| 184 | Draw 1+3 |
| 185 | Draw 1+3+ |
| 186 | Draw 1+3- |
| 187 | Draw 2+4 |
| 188 | Draw 2+4+ |
| 189 | Draw 2+4- |
| 190 | Draw Even |
| 191 | Draw Even+ |
| 192 | Draw Even- |
| 193 | Draw Odd |
| 194 | Draw Odd+ |
| 195 | Draw Odd- |
| 196 | Percussion |
| 197 | Percussion+ |
| 198 | Percussion- |
| 199 | Tonewheel Key Click |
| 200 | Clack 1 |
| 201 | Clack 2 |
| 202 | Rotor |
| 203 | Rotor Whistle |
| 204 | Rotor Grit1 |
| 205 | Rotor Grit2 |
| 206 | Compact Electronic |
| 207 | Compact Electronic- |
| 208 | Portable Electronic |
| 209 | Portable Electronic- |
| 210 | Pipe Organ1 St |
| 211 | Pipe Organ1 L |
| 212 | Pipe Organ1 R |
| 213 | Pipe Organ2 |
| 214 | Pipe Organ3 St |
| 215 | Pipe Organ3 L |
| 216 | Pipe Organ3 R |
| 217 | Pipe Organ4 |
| 218 | Pipe Organ5 |
| 219 | Accordion |
| 220 | Tango Accordion |

### Categoria `Pc` (211 registros)

| No. | Waveform Name |
|---:|---|
| 859 | Log Drum1 |
| 860 | Log Drum2 |
| 861 | Wataiko |
| 862 | Djembe Edge |
| 863 | Djembe Mute |
| 864 | Djembe Open |
| 865 | Djembe Combi |
| 866 | Tabla Bya |
| 867 | Tabla Nah |
| 868 | Tabla Mute |
| 869 | Tabla Combi |
| 870 | Small Tabla Dom |
| 871 | Small Tabla Snap |
| 872 | Small Tabla Sak |
| 873 | Small Tabla Tak |
| 874 | Big Tabla Dom |
| 875 | Big Tabla Tak |
| 876 | Big Tabla Sak |
| 877 | Tabla Dom |
| 878 | Tabla Tak1 |
| 879 | Tabla Tak2 |
| 880 | Tabla Tik1 |
| 881 | Tabla Tik2 |
| 882 | Tabla Tik3 |
| 883 | Tabla Sak1 |
| 884 | Tabla Tremolo |
| 885 | Udu Finger |
| 886 | Udu High |
| 887 | Udu Low |
| 888 | Udu Combi |
| 889 | Dohol Low |
| 890 | Dohol High |
| 891 | Barasim Dom |
| 892 | Barasim Sak |
| 893 | Barasim Tak |
| 894 | Segal Dom |
| 895 | Segal Tak |
| 896 | Twaisat |
| 897 | Twaisat2 |
| 898 | Twaisat3 |
| 899 | Twaisat4 |
| 900 | Lama Cymbal |
| 901 | Mondira |
| 902 | Tibetan Bell |
| 903 | Tibetan Bowl |
| 904 | Ghunghuru |
| 1335 | Conga Hi Tip |
| 1336 | Conga Hi Heel |
| 1337 | Conga Hi Open 1-2 |
| 1338 | Conga Hi Open 1 |
| 1339 | Conga Hi Open 2 |
| 1340 | Conga Hi Mute |
| 1341 | Conga Hi Slp Open |
| 1342 | Conga Hi Slap |
| 1343 | Conga Hi SlapMute1-2 |
| 1344 | Conga Hi SlapMute 1 |
| 1345 | Conga Hi SlapMute 2 |
| 1346 | Conga Lo Tip |
| 1347 | Conga Lo Heel |
| 1348 | Conga Lo Open 1-2 |
| 1349 | Conga Lo Open 1 |
| 1350 | Conga Lo Open 2 |
| 1351 | Conga Lo Mute |
| 1352 | Conga Lo SlapOpen |
| 1353 | Quinto1 Open |
| 1354 | Quinto1 Slap |
| 1355 | Quinto2 Open |
| 1356 | Quinto2 Heel |
| 1357 | Tumba Open |
| 1358 | Tumba Slap |
| 1359 | Tumba Tip |
| 1360 | Tumba Heel |
| 1361 | Cuica Lo |
| 1362 | Cuica Hi |
| 1363 | Bongo Hi 1Finger 1-2 |
| 1364 | Bongo Hi 1Finger 1 |
| 1365 | Bongo Hi 1Finger 2 |
| 1366 | Bongo Hi 3Finger 1-2 |
| 1367 | Bongo Hi 3Finger 1 |
| 1368 | Bongo Hi 3Finger 2 |
| 1369 | Bongo Hi Rim |
| 1370 | Bongo Hi Tip |
| 1371 | Bongo Hi Heel |
| 1372 | Bongo Hi Slap |
| 1373 | Bongo Lo 1Finger 1-2 |
| 1374 | Bongo Lo 1Finger 1 |
| 1375 | Bongo Lo 1Finger 2 |
| 1376 | Bongo Lo 3Finger 1-2 |
| 1377 | Bongo Lo 3Finger 1 |
| 1378 | Bongo Lo 3Finger 2 |
| 1379 | Bongo Lo Rim |
| 1380 | Bongo Lo Tip |
| 1381 | Timbale Hi1-3 |
| 1382 | Timbale Hi1 |
| 1383 | Timbale Hi2 |
| 1384 | Timbale Hi3 |
| 1385 | Timbale Lo1-2 |
| 1386 | Timbale Lo1 |
| 1387 | Timbale Lo2 |
| 1388 | Timbale Rim |
| 1389 | Timbale Paila H |
| 1390 | Timbale Paila L |
| 1391 | Paila L |
| 1392 | Paila H |
| 1393 | Ganza Accent |
| 1394 | Ganza Back |
| 1395 | Ganza Forward |
| 1396 | Maracas Sw |
| 1397 | Maracas Slur |
| 1398 | Maracas Staccato |
| 1399 | Cabasa1-2 |
| 1400 | Cabasa1 |
| 1401 | Cabasa2 |
| 1402 | Caxixi1-2 |
| 1403 | Caxixi1 |
| 1404 | Caxixi2 |
| 1405 | Shaker 1/3 |
| 1406 | Shaker 1 |
| 1407 | Shaker 2 |
| 1408 | Shaker 3 |
| 1409 | Shaker Hip1 |
| 1410 | Shaker Hip2 |
| 1411 | Shaker Hip3 |
| 1412 | Shaker Hip4 |
| 1413 | Shekere Down |
| 1414 | Shekere Up |
| 1415 | Shekere Sap |
| 1416 | Tumbo 1 |
| 1417 | Tumbo 2 |
| 1418 | Tumbo 3 |
| 1419 | Tambourine1 Sw |
| 1420 | Tambourine1 Hit |
| 1421 | Tambourine1 Shake |
| 1422 | Pandeiro Open |
| 1423 | Pandeiro Thump |
| 1424 | Pandeiro Tip |
| 1425 | Pandeiro Heel |
| 1426 | Tmbourim Open |
| 1427 | Tmbourim Finger |
| 1428 | Tmbourim Mute |
| 1429 | Agogo Hi |
| 1430 | Agogo Lo |
| 1431 | Agogo Lo Tap |
| 1432 | Guiro Long |
| 1433 | Guiro Short |
| 1434 | Guiro Swp |
| 1435 | MetalGuiro Short1-2 |
| 1436 | MetalGuiro Short1 |
| 1437 | MetalGuiro Short2 |
| 1438 | MetalGuiro Long |
| 1439 | Surdo Open |
| 1440 | Surdo Mute |
| 1441 | Cajon Kick |
| 1442 | Cajon Slap |
| 1443 | Cajon Tip 1-2 |
| 1444 | Cajon Tip 1 |
| 1445 | Cajon Tip 2 |
| 1446 | Stick1 |
| 1447 | Stick2 |
| 1448 | Castanet |
| 1449 | Clave |
| 1450 | Wood Block |
| 1451 | Vibraslap |
| 1452 | Whistle |
| 1453 | Triangle Sw |
| 1454 | Triangle Open |
| 1455 | Triangle Mute |
| 1456 | HandClap St |
| 1457 | HandClap L |
| 1458 | HandClap R |
| 1459 | Handbell L |
| 1460 | Handbell H |
| 1461 | Cowbell1 |
| 1462 | Cowbell2 |
| 1463 | Mambo Bl1 |
| 1464 | Mambo Bl2 |
| 1465 | Mambo Body |
| 1466 | ChaCha |
| 1467 | Sleigh Bell |
| 1468 | Wind Chime |
| 1469 | Clap T9 |
| 1470 | Clap AnSm |
| 1471 | Electric Clap1 |
| 1472 | Electric Clap2 |
| 1473 | Conga T8 |
| 1474 | Cowbell T8 |
| 1475 | Cowbell RX11 |
| 1476 | Cowbell AnCR |
| 1477 | Electric Cowbell |
| 1478 | Analog Shaker |
| 1479 | Tambourine RX5 |
| 1480 | Tambourine AnCR |
| 1481 | Electric Tambourine1 |
| 1482 | Electric Tambourine2 |
| 1483 | MaracasT8 |
| 1484 | Electric Maracas |
| 1485 | Clave T8 |
| 1486 | Electric Triangle |
| 1487 | Analog Click |
| 1488 | HipHop clap1 |
| 1489 | HipHop clap2 |
| 1490 | HipHop clap3 |
| 1491 | HipHop clap4 |
| 1492 | HipHop clap5 |
| 1493 | HipHop clap6 |
| 1494 | HipHop clap7 |
| 1495 | HipHop clap8 |
| 1496 | HipHop flex1 |
| 1497 | HipHop flex2 |
| 1498 | HipHop Snap1 |
| 1499 | HipHop Snap2 |

### Categoria `Pi` (68 registros)

| No. | Waveform Name |
|---:|---|
| 767 | Flute Non-Vib |
| 768 | Flute Non-Vib Of |
| 769 | Flute1 |
| 770 | Flute1 Of |
| 771 | Flute1 Attack |
| 772 | Flute2 Soft St |
| 773 | Flute2 Soft St+ |
| 774 | Flute2 Soft St- |
| 775 | Flute2 Soft L |
| 776 | Flute2 Soft L+ |
| 777 | Flute2 Soft L- |
| 778 | Flute2 Soft R |
| 779 | Flute2 Soft R+ |
| 780 | Flute2 Soft R- |
| 781 | Flute2 Soft St Of |
| 782 | Flute2 Soft L Of |
| 783 | Flute2 Soft R Of |
| 784 | Flute2 Med St |
| 785 | Flute2 Med St+ |
| 786 | Flute2 Med St- |
| 787 | Flute2 Med L |
| 788 | Flute2 Med L+ |
| 789 | Flute2 Med L- |
| 790 | Flute2 Med R |
| 791 | Flute2 Med R+ |
| 792 | Flute2 Med R- |
| 793 | Flute2 Med St Of |
| 794 | Flute2 Med L Of |
| 795 | Flute2 Med R Of |
| 796 | Flute2 Hard St |
| 797 | Flute2 Hard St+ |
| 798 | Flute2 Hard St- |
| 799 | Flute2 Hard L |
| 800 | Flute2 Hard L+ |
| 801 | Flute2 Hard L- |
| 802 | Flute2 Hard R |
| 803 | Flute2 Hard R+ |
| 804 | Flute2 Hard R- |
| 805 | Flute2 Hard St Of |
| 806 | Flute2 Hard L Of |
| 807 | Flute2 Hard R Of |
| 808 | Piccolo |
| 809 | Piccolo Of |
| 810 | Pan Flute |
| 811 | Pan Flute- |
| 812 | Irish Pipe |
| 813 | Irish Pipe Of |
| 814 | Shakuhachi |
| 815 | Shakuhachi Of |
| 816 | Recorder |
| 817 | Recorder Of |
| 818 | Bottle |
| 819 | Ocarina |
| 820 | Ocarina Of |
| 821 | Human Whistle |
| 822 | Breath One Shot |
| 823 | Didgeridoo 1 |
| 824 | Didgeridoo 2 |
| 825 | Didgeridoo 3 |
| 826 | Didgeridoo Combi1 |
| 827 | Didgeridoo Combi2 |
| 828 | Sho |
| 829 | Shanai |
| 830 | Shanai Of |
| 831 | Ney |
| 832 | Ney Of |
| 833 | Kaval |
| 834 | Kaval Of |

### Categoria `Rd` (120 registros)

| No. | Waveform Name |
|---:|---|
| 647 | Soprano Sax1 |
| 648 | Soprano Sax1 Of |
| 649 | Soprano Sax2 |
| 650 | Soprano Sax2 Of |
| 651 | Alto Sax1 |
| 652 | Alto Sax1 Of |
| 653 | Alto Sax 2 |
| 654 | Alto Sax2 Of |
| 655 | Alto Sax Vb |
| 656 | Alto Sax Vb Of |
| 657 | Tenor Sax1 |
| 658 | Tenor Sax1 Of |
| 659 | Tenor Sax2 Hard |
| 660 | Tenor Sax2 Hard+ |
| 661 | Tenor Sax2 Hard- |
| 662 | Tenor Sax2 Hard Of |
| 663 | Tenor Sax2 Med |
| 664 | Tenor Sax2 Med+ |
| 665 | Tenor Sax2 Med- |
| 666 | Tenor Sax2 Med Of |
| 667 | Tenor Sax2 Growl |
| 668 | Tenor Sax2 Growl+ |
| 669 | Tenor Sax2 Growl- |
| 670 | Tenor Sax2 Growl Of |
| 671 | Baritone Sax |
| 672 | Baritone Sax Of |
| 673 | Clarinet Soft St |
| 674 | Clarinet Soft St+ |
| 675 | Clarinet Soft St- |
| 676 | Clarinet Soft L |
| 677 | Clarinet Soft L+ |
| 678 | Clarinet Soft L- |
| 679 | Clarinet Soft R |
| 680 | Clarinet Soft R+ |
| 681 | Clarinet Soft R- |
| 682 | Clarinet Soft St Of |
| 683 | Clarinet Soft L Of |
| 684 | Clarinet Soft R Of |
| 685 | Clarinet Med St |
| 686 | Clarinet Med St+ |
| 687 | Clarinet Med St- |
| 688 | Clarinet Med L |
| 689 | Clarinet Med L+ |
| 690 | Clarinet Med L- |
| 691 | Clarinet Med R |
| 692 | Clarinet Med R+ |
| 693 | Clarinet Med R- |
| 694 | Clarinet Med St Of |
| 695 | Clarinet Med L Of |
| 696 | Clarinet Med R Of |
| 697 | Clarinet Hard St |
| 698 | Clarinet Hard St+ |
| 699 | Clarinet Hard St- |
| 700 | Clarinet Hard L |
| 701 | Clarinet Hard L+ |
| 702 | Clarinet Hard L- |
| 703 | Clarinet Hard R |
| 704 | Clarinet Hard R+ |
| 705 | Clarinet Hard R- |
| 706 | Clarinet Hard St Of |
| 707 | Clarinet Hard L Of |
| 708 | Clarinet Hard R Of |
| 709 | Oboe1 |
| 710 | Oboe1 Of |
| 711 | Oboe2 Med St |
| 712 | Oboe2 Med St+ |
| 713 | Oboe2 Med St- |
| 714 | Oboe2 Med L |
| 715 | Oboe2 Med L+ |
| 716 | Oboe2 Med L- |
| 717 | Oboe2 Med R |
| 718 | Oboe2 Med R+ |
| 719 | Oboe2 Med R- |
| 720 | Oboe2 Med St Of |
| 721 | Oboe2 Med L Of |
| 722 | Oboe2 Med R Of |
| 723 | Oboe2 Hard St |
| 724 | Oboe2 Hard St+ |
| 725 | Oboe2 Hard St- |
| 726 | Oboe2 Hard L |
| 727 | Oboe2 Hard L+ |
| 728 | Oboe2 Hard L- |
| 729 | Oboe2 Hard R |
| 730 | Oboe2 Hard R+ |
| 731 | Oboe2 Hard R- |
| 732 | Oboe2 Hard St Of |
| 733 | Oboe2 Hard L Of |
| 734 | Oboe2 Hard R Of |
| 735 | English Horn |
| 736 | English Horn Of |
| 737 | Bassoon Med St |
| 738 | Bassoon Med St+ |
| 739 | Bassoon Med St- |
| 740 | Bassoon Med L |
| 741 | Bassoon Med L+ |
| 742 | Bassoon Med L- |
| 743 | Bassoon Med R |
| 744 | Bassoon Med R+ |
| 745 | Bassoon Med R- |
| 746 | Bassoon Med St Of |
| 747 | Bassoon Med L Of |
| 748 | Bassoon Med R Of |
| 749 | Bassoon Hard St |
| 750 | Bassoon Hard St+ |
| 751 | Bassoon Hard St- |
| 752 | Bassoon Hard L |
| 753 | Bassoon Hard L+ |
| 754 | Bassoon Hard L- |
| 755 | Bassoon Hard R |
| 756 | Bassoon Hard R+ |
| 757 | Bassoon Hard R- |
| 758 | Bassoon Hard St Of |
| 759 | Bassoon Hard L Of |
| 760 | Bassoon Hard R Of |
| 761 | Bagpipe1 |
| 762 | Bagpipe2 |
| 763 | Sax Breath |
| 764 | Harmonica |
| 765 | Chromatic Harmonica |
| 766 | Blues Harmonica |

### Categoria `Se` (207 registros)

| No. | Waveform Name |
|---:|---|
| 1244 | Fx Female Voice St |
| 1245 | Fx Female Voice L |
| 1246 | Fx Female Voice R |
| 1247 | Grain1 |
| 1248 | Grain2 St |
| 1249 | Grain2 L |
| 1250 | Grain2 R |
| 1251 | Grain3 St |
| 1252 | Grain3 L |
| 1253 | Grain3 R |
| 1254 | Moving Harp St |
| 1255 | Moving Harp L |
| 1256 | Moving Harp R |
| 1257 | Metal Mod |
| 1258 | Digital Wind |
| 1259 | Digi Voice Mod |
| 1260 | Ethnic Rhythm Rv All |
| 1261 | Ethnic Rhythm Rv-1 |
| 1262 | Ethnic Rhythm Rv-2 |
| 1263 | Ethnic Rhythm Rv-3 |
| 1264 | Ethnic Rhythm Rv-4 |
| 1265 | Ethnic Rhythm Rv-5 |
| 1266 | Ethnic Rhythm Rv-6 |
| 1267 | Ethnic Rhythm Rv-7 |
| 1268 | Ripper |
| 1269 | Glass |
| 1270 | Bell FX1 |
| 1271 | Bell FX2 |
| 1272 | IndusTom |
| 1273 | Noise Burst |
| 1274 | Zap1 |
| 1275 | Zap2 |
| 1276 | Electric Perc1 |
| 1277 | Electric Perc2 |
| 1278 | Electric Perc3 |
| 1279 | Electric Perc4 |
| 1280 | Electric Perc5 |
| 1281 | Electric Perc6 |
| 1282 | Electric Perc7 |
| 1283 | Electric Perc8 |
| 1284 | Electric Perc9 |
| 1285 | Electric Perc10 |
| 1286 | Electric Perc11 |
| 1287 | Electric Perc12 |
| 1288 | Electric Perc13 |
| 1289 | Electric Perc14 |
| 1290 | Electric Perc15 |
| 1291 | Hi Q1 |
| 1292 | Hi Q2 |
| 1293 | Vox Hit Rev |
| 1294 | Bomb |
| 1295 | Tape Rewind |
| 1296 | FxGun1 |
| 1297 | FxGun2 |
| 1298 | Thunder |
| 1299 | TurnTable |
| 1300 | Police |
| 1301 | Door Squeak |
| 1302 | Heart Beat |
| 1303 | Helicopter |
| 1304 | Seashore |
| 1305 | Telephone |
| 1306 | TelRing |
| 1307 | Bird |
| 1308 | Stream |
| 1309 | Gunshot |
| 1310 | Applause |
| 1311 | RainLoop |
| 1312 | Scratch H |
| 1313 | Scratch L |
| 1314 | Scratch Down |
| 1315 | Scratch Hi F |
| 1316 | Scratch Hi R |
| 1317 | Scratch Lo F |
| 1318 | Scratch Lo R |
| 1319 | Scratch Bd F |
| 1320 | Scratch Bd R |
| 1321 | Scratch Sd F |
| 1322 | Scratch Sd R |
| 1323 | Scratch Vo F |
| 1324 | Scratch Vo R |
| 1325 | Scratch Stop |
| 1326 | Scratch Spin |
| 1327 | Scratch Hip |
| 1328 | Scratch Hip2 |
| 1329 | Scratch Attack |
| 1330 | Scratch R&B |
| 1331 | Scratch Combi |
| 1332 | Scratch Combi2 |
| 1333 | Scratch Combi3 |
| 1334 | Scratch Combi4 |
| 2526 | AcousticGtr FX01 St |
| 2527 | AcousticGtr FX01 L |
| 2528 | AcousticGtr FX01 R |
| 2529 | AcousticGtr FX02 St |
| 2530 | AcousticGtr FX02 L |
| 2531 | AcousticGtr FX02 R |
| 2532 | AcousticGtr FX03 St |
| 2533 | AcousticGtr FX03 L |
| 2534 | AcousticGtr FX03 R |
| 2535 | AcousticGtr FX04 St |
| 2536 | AcousticGtr FX04 L |
| 2537 | AcousticGtr FX04 R |
| 2538 | AcousticGtr FX05 St |
| 2539 | AcousticGtr FX05 L |
| 2540 | AcousticGtr FX05 R |
| 2541 | AcousticGtr FX06 St |
| 2542 | AcousticGtr FX06 L |
| 2543 | AcousticGtr FX06 R |
| 2544 | AcousticGtr FX07 St |
| 2545 | AcousticGtr FX07 L |
| 2546 | AcousticGtr FX07 R |
| 2547 | AcousticGtr FX08 St |
| 2548 | AcousticGtr FX08 L |
| 2549 | AcousticGtr FX08 R |
| 2550 | AcousticGtr FX09 St |
| 2551 | AcousticGtr FX09 L |
| 2552 | AcousticGtr FX09 R |
| 2553 | AcousticGtr FX10 St |
| 2554 | AcousticGtr FX10 L |
| 2555 | AcousticGtr FX10 R |
| 2556 | AcousticGtr FX11 St |
| 2557 | AcousticGtr FX11 L |
| 2558 | AcousticGtr FX11 R |
| 2559 | AcousticGtr FX12 St |
| 2560 | AcousticGtr FX12 L |
| 2561 | AcousticGtr FX12 R |
| 2562 | AcousticGtr FX13 St |
| 2563 | AcousticGtr FX13 L |
| 2564 | AcousticGtr FX13 R |
| 2565 | AcousticGtr FX14 St |
| 2566 | AcousticGtr FX14 L |
| 2567 | AcousticGtr FX14 R |
| 2568 | AcousticGtr FX15 St |
| 2569 | AcousticGtr FX15 L |
| 2570 | AcousticGtr FX15 R |
| 2571 | AcousticGtr FX16 St |
| 2601 | AcousticGtr FX26 St |
| 2602 | AcousticGtr FX26 L |
| 2603 | AcousticGtr FX26 R |
| 2604 | AcousticGtr FX27 St |
| 2605 | AcousticGtr FX27 L |
| 2606 | AcousticGtr FX27 R |
| 2607 | AcousticGtr FX28 St |
| 2608 | AcousticGtr FX28 L |
| 2609 | AcousticGtr FX28 R |
| 2610 | AcousticGtr FX29 St |
| 2611 | AcousticGtr FX29 L |
| 2612 | AcousticGtr FX29 R |
| 2613 | AcousticGtr FX30 St |
| 2614 | AcousticGtr FX30 L |
| 2615 | AcousticGtr FX30 R |
| 2616 | ElectricGtr FX01 |
| 2617 | ElectricGtr FX02 |
| 2618 | ElectricGtr FX03 |
| 2619 | ElectricGtr FX04 |
| 2620 | ElectricGtr FX05 |
| 2621 | ElectricGtr FX06 |
| 2622 | ElectricGtr FX07 |
| 2623 | ElectricGtr FX08 |
| 2624 | ElectricGtr FX09 |
| 2625 | ElectricGtr FX10 |
| 2626 | ElectricGtr FX11 |
| 2627 | ElectricGtr FX12 |
| 2628 | ElectricGtr FX13 |
| 2629 | ElectricGtr FX14 |
| 2630 | ElectricGtr FX15 |
| 2631 | ElectricGtr FX16 |
| 2632 | ElectricGtr FX17 |
| 2633 | ElectricGtr FX18 |
| 2634 | ElectricGtr FX19 |
| 2635 | ElectricGtr FX20 |
| 2636 | ElectricGtr FX21 |
| 2637 | ElectricGtr FX22 |
| 2638 | ElectricGtr FX23 |
| 2639 | Acoustic Bass FX01 |
| 2640 | Acoustic Bass FX02 |
| 2641 | Acoustic Bass FX03 |
| 2642 | Acoustic Bass FX04 |
| 2643 | Acoustic Bass FX05 |
| 2644 | Acoustic Bass FX06 |
| 2645 | Acoustic Bass FX07 |
| 2646 | Acoustic Bass FX08 |
| 2647 | Acoustic Bass FX09 |
| 2648 | Electric Bass FX 01 |
| 2649 | Electric Bass FX 02 |
| 2650 | Electric Bass FX 03 |
| 2651 | Electric Bass FX 04 |
| 2652 | Electric Bass FX 05 |
| 2653 | Electric Bass FX 06 |
| 2654 | Electric Bass FX 07 |
| 2655 | Electric Bass FX 08 |
| 2656 | Electric Bass FX 09 |
| 2657 | Electric Bass FX 10 |
| 2658 | Electric Bass FX 11 |
| 2659 | Electric Bass FX 12 |
| 2660 | Electric Bass FX 13 |
| 2661 | Electric Bass FX 14 |
| 2662 | Electric Bass FX 15 |
| 2663 | Electric Bass FX 16 |
| 2664 | Electric Bass FX 17 |
| 2665 | Electric Bass FX 18 |
| 2666 | Electric Bass FX 19 |
| 2667 | Electric Bass FX 20 |
| 2668 | Electric Bass FX 21 |
| 2669 | Electric Bass FX 22 |
| 2670 | Electric Bass FX 23 |

### Categoria `St` (156 registros)

| No. | Waveform Name |
|---:|---|
| 386 | Violin Non-Vib |
| 387 | Violin Non-Vib+ |
| 388 | Violin Non-Vib- |
| 389 | Violin Non-Vib Of |
| 390 | Violin Non-Vib+ Of |
| 391 | Violin Non-Vib- Of |
| 392 | Violin St |
| 393 | Violin L |
| 394 | Violin R |
| 395 | Violin St+ |
| 396 | Violin L+ |
| 397 | Violin R+ |
| 398 | Violin St- |
| 399 | Violin L- |
| 400 | Violin R- |
| 401 | Violin St Of |
| 402 | Violin L Of |
| 403 | Violin R Of |
| 404 | Viola St |
| 405 | Viola L |
| 406 | Viola R |
| 407 | Viola St+ |
| 408 | Viola L+ |
| 409 | Viola R+ |
| 410 | Viola St- |
| 411 | Viola L- |
| 412 | Viola R- |
| 413 | Viola St Of |
| 414 | Viola L Of |
| 415 | Viola R Of |
| 416 | Cello St |
| 417 | Cello L |
| 418 | Cello R |
| 419 | Cello St+ |
| 420 | Cello L+ |
| 421 | Cello R+ |
| 422 | Cello St- |
| 423 | Cello L- |
| 424 | Cello R- |
| 425 | Cello St Of |
| 426 | Cello L Of |
| 427 | Cello R Of |
| 428 | Contrabass St |
| 429 | Contrabass L |
| 430 | Contrabass R |
| 431 | Contrabass St+ |
| 432 | Contrabass L+ |
| 433 | Contrabass R+ |
| 434 | Contrabass St- |
| 435 | Contrabass L- |
| 436 | Contrabass R- |
| 437 | Contrabass St Of |
| 438 | Contrabass L Of |
| 439 | Contrabass R Of |
| 440 | Solo Combi St |
| 441 | Solo Combi L |
| 442 | Solo Combi R |
| 443 | Solo Combi St+ |
| 444 | Solo Combi L+ |
| 445 | Solo Combi R+ |
| 446 | Solo Combi St- |
| 447 | Solo Combi L- |
| 448 | Solo Combi R- |
| 449 | Solo Combi St Of |
| 450 | Solo Combi L Of |
| 451 | Solo Combi R Of |
| 452 | Solo Combi2 St |
| 453 | Solo Combi2 L |
| 454 | Solo Combi2 R |
| 455 | Solo Combi2 St Of |
| 456 | Solo Combi2 L Of |
| 457 | Solo Combi2 R Of |
| 458 | Solo Combi3 St |
| 459 | Solo Combi3 L |
| 460 | Solo Combi3 R |
| 461 | Solo Combi3 St Of |
| 462 | Solo Combi3 L Of |
| 463 | Solo Combi3 R Of |
| 464 | Solo Spiccato Combi |
| 465 | Solo Spiccato Combi+ |
| 466 | Solo Spiccato Combi- |
| 468 | Pizzicato1 Mono |
| 470 | Pop Pizzicato |
| 471 | Large Pizzicato St |
| 472 | Large Pizzicato L |
| 473 | Large Pizzicato R |
| 474 | Large Pizzicato St+ |
| 475 | Large Pizzicato L+ |
| 476 | Large Pizzicato R+ |
| 477 | Large Pizzicato St- |
| 478 | Large Pizzicato L- |
| 479 | Large Pizzicato R- |
| 480 | Ensemble Mix |
| 481 | Ensemble Mix St |
| 482 | Ensemble Mix L |
| 483 | Ensemble Mix R |
| 484 | Ensemble Mix St Of |
| 485 | Ensemble Mix L Of |
| 486 | Ensemble Mix R Of |
| 487 | Ensemble Mute St |
| 488 | Ensemble Mute |
| 489 | Ensemble Mute- |
| 490 | Ensemble Mute St Of |
| 491 | Ensemble Mute Of |
| 492 | Ensemble Mute - Of |
| 493 | Hard Ensemble St |
| 494 | Hard Ensemble St+ |
| 495 | Hard Ensemble St- |
| 496 | Hard Ensemble L |
| 497 | Hard Ensemble L+ |
| 498 | Hard Ensemble L- |
| 499 | Hard Ensemble R |
| 500 | Hard Ensemble R+ |
| 501 | Hard Ensemble R- |
| 502 | Hard Ensemble St Of |
| 503 | Hard Ensemble L Of |
| 504 | Hard Ensemble R Of |
| 505 | OrchStrgs Soft St |
| 506 | OrchStrgs Soft St+ |
| 507 | OrchStrgs Soft St- |
| 508 | OrchStrgs Soft L |
| 509 | OrchStrgs Soft L+ |
| 510 | OrchStrgs Soft L- |
| 511 | OrchStrgs Soft R |
| 512 | OrchStrgs Soft R+ |
| 513 | OrchStrgs Soft R- |
| 514 | OrchStrgs Soft St Of |
| 515 | OrchStrgs Soft L Of |
| 516 | OrchStrgs Soft R Of |
| 517 | OrchStrgs Med St |
| 518 | OrchStrgs Med St+ |
| 519 | OrchStrgs Med St- |
| 520 | OrchStrgs Med L |
| 521 | OrchStrgs Med L+ |
| 522 | OrchStrgs Med L- |
| 523 | OrchStrgs Med R |
| 524 | OrchStrgs Med R+ |
| 525 | OrchStrgs Med R- |
| 526 | OrchStrgs Med St Of |
| 527 | OrchStrgs Med L Of |
| 528 | OrchStrgs Med R Of |
| 529 | OrchStrgs Hard St |
| 530 | OrchStrgs Hard St+ |
| 531 | OrchStrgs Hard St- |
| 532 | OrchStrgs Hard L |
| 533 | OrchStrgs Hard L+ |
| 534 | OrchStrgs Hard L- |
| 535 | OrchStrgs Hard R |
| 536 | OrchStrgs Hard R+ |
| 537 | OrchStrgs Hard R- |
| 538 | OrchStrgs Hard St Of |
| 539 | OrchStrgs Hard L Of |
| 540 | OrchStrgs Hard R Of |
| 541 | Orchestral Harp |
| 835 | Keman |
| 836 | Keman Of |

### Categoria `Vo` (17 registros)

| No. | Waveform Name |
|---:|---|
| 905 | Hah Choir St |
| 906 | Hah Choir L |
| 907 | Hah Choir R |
| 908 | Ooh Choir St |
| 909 | Ooh Choir L |
| 910 | Ooh Choir R |
| 911 | Ooh St |
| 912 | Ooh L |
| 913 | Ooh R |
| 914 | Ooh St Of |
| 915 | Ooh L Of |
| 916 | Ooh R Of |
| 917 | Cho Breath L |
| 918 | Cho Breath R |
| 919 | SynVox |
| 920 | VoxNoiz |
| 921 | Itopia |

### Categoria `Wv` (188 registros)

| No. | Waveform Name |
|---:|---|
| 922 | PWM Strings St |
| 923 | PWM Strings Mn |
| 924 | Long Saw |
| 925 | Fat Saw St |
| 926 | Fat Saw Mn |
| 927 | Fat Saw Mn- |
| 928 | OB Mod Saw |
| 929 | VP Strings St |
| 930 | VP Strings L |
| 931 | VP Strings R |
| 932 | OB Strings |
| 933 | Syzzle Strings |
| 934 | Padd |
| 935 | Dark Light |
| 936 | OB Brass |
| 937 | Trance St |
| 938 | Trance Mn |
| 939 | Ring Mod |
| 940 | Sync Lead1 |
| 941 | Sync Lead2 |
| 942 | Sync Lead3 |
| 943 | Sync Lead4 |
| 944 | Sync Lead5 |
| 945 | Sync LFO |
| 946 | PWM Fast |
| 947 | PWM Slow |
| 948 | CS80 Brass |
| 949 | P5 SawDown 0 dg |
| 950 | P5 SawDown 180 dg |
| 951 | P5 SawDown PhaseRndm |
| 952 | P5 SawUp 0 dg |
| 953 | P5 SawUp 90 dg |
| 954 | P5 SawUp 180 dg |
| 955 | P5 SawUp 270 dg |
| 956 | OB Saw |
| 957 | Saw |
| 958 | 3o3 Saw |
| 959 | 3o3 Saw2 |
| 960 | 3o3 Square |
| 961 | 1o1 Saw |
| 962 | 1o1 Sub |
| 963 | Saw Square |
| 964 | Square Saw |
| 965 | Mini Bass1 |
| 966 | Mini Bass1 Of |
| 967 | Mini Bass2 |
| 968 | Mini Bass2 Of |
| 969 | Mini Bass3a |
| 970 | Mini Bass3b |
| 971 | Mini Bass3c |
| 972 | Q Synbass |
| 973 | Q Synbass Of |
| 974 | Punch |
| 975 | Punch Of |
| 976 | Synth Bass1 |
| 977 | Synth Bass2 |
| 978 | Blip Bass |
| 979 | Blip Bass Of |
| 980 | Klick Bass |
| 981 | Klick Bass Of |
| 982 | Puls Bass |
| 983 | Puls Bass Of |
| 984 | Short Uni |
| 985 | Short Uni Of |
| 986 | Noise Bass |
| 987 | Noise Bass Of |
| 988 | Mg Ramp |
| 989 | Mg Bass1 |
| 990 | Mg Bass1 Of |
| 991 | Mg Bass2 |
| 992 | Mg Bass2 Of |
| 993 | Mg Bass3 |
| 994 | Mg Bass3 Of |
| 995 | Mod Bass |
| 996 | Analog Bass1 |
| 997 | Analog Bass1 Of |
| 998 | Analog Bass2 |
| 999 | Analog Bass2 Of |
| 1000 | Analog Bass3 |
| 1001 | Analog Bass4 |
| 1002 | Analog Bass4 Of |
| 1003 | Analog Bass5 |
| 1004 | Analog Bass5 Of |
| 1005 | Analog Bass6 |
| 1006 | Analog Bass6 Of |
| 1007 | UniBass |
| 1008 | UniBass Of |
| 1009 | T8 Kick Bass |
| 1010 | T8 Kick Bass Of |
| 1011 | FM Bass1 |
| 1012 | FM Bass2 |
| 1013 | FM Bass3 |
| 1014 | FM Bass4 |
| 1015 | FM Bass5 |
| 1016 | FM Bass6 |
| 1017 | Mini Blip1 |
| 1018 | Mini Blip2 |
| 1019 | Mini Blip3 |
| 1020 | Mini Blip4 |
| 1021 | Mini Blip5 |
| 1022 | Mini Blip6 |
| 1023 | FM Square |
| 1024 | FM Shaper |
| 1025 | FM Metal1 |
| 1026 | FM Metal2 |
| 1027 | FM Organ1 |
| 1028 | FM Organ2 |
| 1029 | FM Organ3 |
| 1030 | FM Organ4 |
| 1031 | FM Funk |
| 1032 | FM Guitar |
| 1033 | FS Buzz |
| 1034 | Wet Pluck |
| 1035 | Lately-S |
| 1036 | Lately-L |
| 1037 | P10-1 |
| 1038 | P10-2 |
| 1039 | P10-3 |
| 1040 | P25-1 |
| 1041 | P25-2 |
| 1042 | P50-1 |
| 1043 | P50-2 |
| 1044 | Tri Wave |
| 1045 | Digi 01 |
| 1046 | Digi 02 |
| 1047 | Digi 03 |
| 1048 | Digi 04 |
| 1049 | Digi 05 |
| 1050 | Digi 06 |
| 1051 | Digi 07 |
| 1052 | Digi 08 |
| 1053 | Digi 09 |
| 1054 | Digi 10 |
| 1055 | Digi 11 |
| 1056 | Digi 12 |
| 1057 | Bell1 Wave |
| 1058 | Bell2 Wave |
| 1059 | DigiVox1 |
| 1060 | DigiVox2 |
| 1061 | DigiVox3 |
| 1062 | DigiVox4 |
| 1063 | DigiVox5 |
| 1064 | Vox G2 |
| 1065 | Vox E3 |
| 1066 | DigiOsc1 |
| 1067 | DigiOsc2 |
| 1068 | DigiOsc3 |
| 1069 | DigiOsc4 |
| 1070 | DigiOsc5 |
| 1071 | DigiOsc6 |
| 1072 | DigiOsc7 |
| 1073 | EP Wave 1 |
| 1074 | EP Wave 2 |
| 1075 | EP Wave 3 |
| 1076 | EP Wave 4 |
| 1077 | EP Wave 5 |
| 1078 | EP Wave 6 |
| 1079 | Organ Wave1 |
| 1080 | Organ Wave2 |
| 1081 | Organ Wave3 |
| 1082 | DigiBell1 |
| 1083 | DigiBell2 |
| 1084 | DigiBell3 |
| 1085 | DigiBell4 |
| 1086 | DigiBell5 |
| 1087 | DigiBell6 |
| 1088 | DigiBell7 |
| 1089 | Spectrum1 |
| 1090 | Spectrum2 |
| 1091 | Spectrum3 |
| 1092 | Sine |
| 1093 | Noise |
| 1094 | VibeNP |
| 1095 | Saturation |
| 1096 | Airy Sine |
| 1097 | String Machine |
| 1098 | String Machine+ |
| 1099 | String Machine- |
| 1100 | Med Detuned Pad St |
| 1101 | Med Detuned Pad L |
| 1102 | Med Detuned Pad R |
| 1103 | StrongDetuned Pad St |
| 1104 | StrongDetuned Pad L |
| 1105 | StrongDetuned Pad R |
| 1106 | Med Detuned 3osc |
| 1107 | XP Brass |
| 1108 | XP Brass Lp |
| 1109 | Heterodyning |

### Posições a conferir no PDF

467, 469, 2335, 2396, 2473, 2474, 2475, 2476, 2477, 2478, 2479, 2480, 2481, 2482, 2483, 2484, 2485, 2486, 2487, 2488, 2489, 2490, 2491, 2492, 2493, 2494, 2495, 2496, 2497, 2498, 2499, 2500, 2572, 2573, 2574, 2575, 2576, 2577, 2578, 2579, 2580, 2581, 2582, 2583, 2584, 2585, 2586, 2587, 2588, 2589, 2590, 2591, 2592, 2593, 2594, 2595, 2596, 2597, 2598, 2599, 2600

## 3. Fontes e cuidados

- `motifxs_en_dl_c0 1.pdf`: Waveform List e MIDI Data Table.
- `motifxs_en_dl2_b0.pdf`: material complementar, não substitui a tabela de waveforms ou parâmetros.
- Nomes podem conter abreviações e sinais `+`/`-` que devem ser mantidos.
