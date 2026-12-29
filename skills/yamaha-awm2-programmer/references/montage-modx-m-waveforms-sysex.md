# MONTAGE M & MODX M - Reference Data (Waveforms & SysEx)

> **Fonte efetivamente analisada:** `MODX-M_data_list_En_B0.pdf`, Yamaha MODX M Data List, firmware 3.00, e `MODX-M_operation_manual_Pt_C0.pdf`.
>
> **Escopo:** os dados tabulados abaixo são do **MODX M**. Não foi fornecido um *MONTAGE M Data List* para comprovar que as listas e endereços sejam idênticos nos dois instrumentos.
>
> **Integridade:** extração automática do PDF. Algumas linhas com quebras ou números no nome não foram recuperadas; não preencha lacunas com dados presumidos. As tabelas MIDI em bloco de texto mantêm o alinhamento aproximado do PDF e exigem conferência visual para automação.

## 1. SysEx Header & Parameter Format (MODX M)

### 1.1 Native Parameter Change

```text
F0 43 1n 7F 1C 0D aa bb cc dd ... F7
```

- `F0` / `F7`: início e fim de System Exclusive.
- `43`: Yamaha Manufacturer ID.
- `1n`: Parameter Change e Device Number (`10` para `n=0`).
- `7F 1C`: Group ID do MODX M.
- **`0D`: Model ID do MODX M**, conforme a seção MIDI Data Format do PDF fornecido.
- `aa bb cc`: três bytes do endereço; `dd ...`: bytes de dados.

**Atenção:** o cabeçalho `F0 43 10 7F 1C 07 ... F7` proposto no modelo da solicitação **não corresponde ao Model ID `0D` documentado no PDF do MODX M**. O Model ID do **MONTAGE M** não foi validado com documentação específica nesta entrega.

### 1.2 Performance, Part e Element

As tabelas oficiais de **MIDI Parameter Change** estão na seção *MIDI Data Table*, começando na página 216:

- **Performance Common**: seção indicada no PDF por `MIDI PARAMETER CHANGE TABLE (PERFORMANCE COMMON)`.
- **Performance Part**: seção `MIDI PARAMETER CHANGE TABLE (PERFORMANCE PART)`.
- **Normal Part Element (AWM2)**: seção `MIDI PARAMETER CHANGE TABLE (NORMAL PART ELEMENT)`.
- Também existem tabelas separadas para Drum Voice Key, FM-X Part e AN-X Part. Não use endereços AWM2 indiscriminadamente para esses motores.

### 1.3 Transcrição textual das tabelas MIDI relevantes

> Trechos de extração `pdftotext -layout`; o documento original usa tabelas de várias colunas. Para determinar endereço, tamanho e faixa de um parâmetro específico, confira a linha no PDF.

#### Performance Common

```text


MIDI PARAMETER CHANGE TABLE (CURVE)                                                                     MIDI PARAMETER CHANGE TABLE (LIVE SET)
                                                                  Group Number =7F 1C, Model ID = 0D                                                                Group Number =7F 1C, Model ID = 0D

                                                                                   Default                                        Range                                               Default
  Address        Size Range (HEX)        Parameter Name           Description                  Notes      Address        Size                   Parameter Name      Description                 Notes
                                                                                   (HEX)                                          (HEX)                                                (HEX)
01 00 nn 00       1     00, 20 – 7E     Curve Name 1        0, 32 – 126 (ASCII) Init Curve              03 00 00 00       1     00, 20 – 7E Live Set Bank Name 0, 32 – 126 (ASCII) User 1-8
            01    1     00, 20 – 7E     Curve Name 2        0, 32 – 126 (ASCII) 1-32                                                        1                                      (same as
                                                                                (same as                            01    1     00, 20 – 7E Live Set Bank Name 0, 32 – 126 (ASCII) the bank
            02    1     00, 20 – 7E     Curve Name 3        0, 32 – 126 (ASCII) the table                                                                                          number)
                                                                                                                                            2
            03    1     00, 20 – 7E     Curve Name 4        0, 32 – 126 (ASCII) number)
                                                                                                                    02    1     00, 20 – 7E Live Set Bank Name 0, 32 – 126 (ASCII)
            04    1     00, 20 – 7E     Curve Name 5        0, 32 – 126 (ASCII)                                                             3
            05    1     00, 20 – 7E     Curve Name 6        0, 32 – 126 (ASCII)                                     03    1     00, 20 – 7E Live Set Bank Name 0, 32 – 126 (ASCII)
            06    1     00, 20 – 7E     Curve Name 7        0, 32 – 126 (ASCII)                                                             4
            07    1     00, 20 – 7E     Curve Name 8        0, 32 – 126 (ASCII)                                     04    1     00, 20 – 7E Live Set Bank Name 0, 32 – 126 (ASCII)
                                                                                                                                            5
            08    1     00, 20 – 7E     Curve Name 9        0, 32 – 126 (ASCII)
                                                                                                                    05    1     00, 20 – 7E Live Set Bank Name 0, 32 – 126 (ASCII)
            09    1     00, 20 – 7E     Curve Name 10       0, 32 – 126 (ASCII)
                                                                                                                                            6
            0A    1     00, 20 – 7E     Curve Name 11       0, 32 – 126 (ASCII)
                                                                                                                    06    1     00, 20 – 7E Live Set Bank Name 0, 32 – 126 (ASCII)
            0B    1     00, 20 – 7E     Curve Name 12       0, 32 – 126 (ASCII)                                                             7
            0C    1     00, 20 – 7E     Curve Name 13       0, 32 – 126 (ASCII)                                     07    1     00, 20 – 7E Live Set Bank Name 0, 32 – 126 (ASCII)
            0D    1     00, 20 – 7E     Curve Name 14       0, 32 – 126 (ASCII)                                                             8

            0E    1     00, 20 – 7E     Curve Name 15       0, 32 – 126 (ASCII)                                     08    1     00, 20 – 7E Live Set Bank Name 0, 32 – 126 (ASCII)
                                                                                                                                            9
            0F    1     00, 20 – 7E     Curve Name 16       0, 32 – 126 (ASCII)
                                                                                                                    09    1     00, 20 – 7E Live Set Bank Name 0, 32 – 126 (ASCII)
            10    1     00, 20 – 7E     Curve Name 17       0, 32 – 126 (ASCII)                                                             10
            11    1     00, 20 – 7E     Curve Name 18       0, 32 – 126 (ASCII)                                     0A    1     00, 20 – 7E Live Set Bank Name 0, 32 – 126 (ASCII)
            12    1     00, 20 – 7E     Curve Name 19       0, 32 – 126 (ASCII)                                                             11
            13    1     00, 20 – 7E     Curve Name 20       0, 32 – 126 (ASCII)                                     0B    1     00, 20 – 7E Live Set Bank Name 0, 32 – 126 (ASCII)
                                                                                                                                            12
   TOTAL SIZE = 20           14 (HEX)
                                                                                                                    0C    1     00, 20 – 7E Live Set Bank Name 0, 32 – 126 (ASCII)
   nn = user curve number                                                                                                                   13
        00 – 1F           User Curve 1 – 32
                                                                                                                    0D    1     00, 20 – 7E Live Set Bank Name 0, 32 – 126 (ASCII)
                                                                                                                                            14
                                                                                                                    0E    1     00, 20 – 7E Live Set Bank Name 0, 32 – 126 (ASCII)
                                                                                  Default
                         Data Range                                                                                                         15
                                                                                   MSB/
  Address        Size     MSB/LSB          Parameter Name          Description                Notes
                                                                                   LSB                              0F    1     00, 20 – 7E Live Set Bank Name 0, 32 – 126 (ASCII)
                           (HEX)                                                  (HEX)                                                     16
01 01 nn 00       2     00 00            Curve Input 1        0                   00 00      Fixed to               10    1     00, 20 – 7E Live Set Bank Name 0, 32 – 126 (ASCII)
                                                                                             “0”                                            17
            02    2     00 01 – 07 79    Curve Input 2        1 – 1017            01 12                             11    1     00, 20 – 7E Live Set Bank Name 0, 32 – 126 (ASCII)
            04    2     00 02 – 07 7A    Curve Input 3        2 – 1018            02 24                                                     18
            06    2     00 03 – 07 7B    Curve Input 4        3 – 1019            03 36                             12    1     00, 20 – 7E Live Set Bank Name 0, 32 – 126 (ASCII)
                                                                                                                                            19
            08    2     00 04 – 07 7C    Curve Input 5        4 – 1020            04 48
                                                                                                                    13    1     00, 20 – 7E Live Set Bank Name 0, 32 – 126 (ASCII)
            0A    2     00 05 – 07 7D    Curve Input 6        5 – 1021            05 5A                                                     20
            0C    2     00 06 – 07 7E    Curve Input 7        6 – 1022            06 6C
                                                                                                           TOTAL SIZE = 20           14 (HEX)
            0E    2     00 07 – 07 7F    Curve Input 8        7 – 1023            07 7F      Fixed to
                                                                                             07 7F in
                                                                                             the
                                                                                             Linear                               Range                                               Default
                                                                                                          Address        Size                   Parameter Name      Description                 Notes
                                                                                             Mode                                 (HEX)                                                (HEX)
            10    2     00 00 – 07 7F    Curve Output 1       0 – 1023            00 00                 03 1p 00 00       1     00, 20 – 7E Live Set Page Name 0, 32 – 126 (ASCII) Live Set
                                                                                                                                            1                                      Page 1-
            12    2     00 00 – 07 7F    Curve Output 2       0 – 1023            01 12
                                                                                                                    01    1     00, 20 – 7E Live Set Page Name 0, 32 – 126 (ASCII) 16 (same
            14    2     00 00 – 07 7F    Curve Output 3       0 – 1023            02 24                                                     2                                      as the
                                                                                                                                                                                   page
            16    2     00 00 – 07 7F    Curve Output 4       0 – 1023            03 36                             02    1     00, 20 – 7E Live Set Page Name 0, 32 – 126 (ASCII) number)
            18    2     00 00 – 07 7F    Curve Output 5       0 – 1023            04 48                                                     3
            1A    2     00 00 – 07 7F    Curve Output 6       0 – 1023            05 5A                             03    1     00, 20 – 7E Live Set Page Name 0, 32 – 126 (ASCII)
                                                                                                                                            4
            1C    2     00 00 – 07 7F    Curve Output 7       0 – 1023            06 6C
                                                                                                                    04    1     00, 20 – 7E Live Set Page Name 0, 32 – 126 (ASCII)
            1E    2     00 00 – 07 7F    Curve Output 8       0 – 1023            07 7F
                                                                                                                                            5
            20    2     00 00 – 00 01    Curve Type           00 = Linear,        00 00
                                                                                                                    05    1     00, 20 – 7E Live Set Page Name 0, 32 – 126 (ASCII)
                                                              01 = Step
                                                                                                                                            6
   TOTAL SIZE = 34           22 (HEX)                                                                               06    1     00, 20 – 7E Live Set Page Name 0, 32 – 126 (ASCII)
                                                                                                                                            7
                                                                                                                    07    1     00, 20 – 7E Live Set Page Name 0, 32 – 126 (ASCII)
                                                                                                                                            8
                                                                                                                    08    1     00, 20 – 7E Live Set Page Name 0, 32 – 126 (ASCII)
                                                                                                                                            9
                                                                                                                    09    1     00, 20 – 7E Live Set Page Name 0, 32 – 126 (ASCII)
                                                                                                                                            10
                                                                                                                    0A    1     00, 20 – 7E Live Set Page Name 0, 32 – 126 (ASCII)
                                                                                                                                            11
                                                                                                                    0B    1     00, 20 – 7E Live Set Page Name 0, 32 – 126 (ASCII)
                                                                                                                                            12
                                                                                                                    0C    1     00, 20 – 7E Live Set Page Name 0, 32 – 126 (ASCII)
                                                                                                                                            13
                                                                                                                    0D    1     00, 20 – 7E Live Set Page Name 0, 32 – 126 (ASCII)
                                                                                                                                            14
                                                                                                                    0E    1     00, 20 – 7E Live Set Page Name 0, 32 – 126 (ASCII)
                                                                                                                                            15
                                                                                                                    0F    1     00, 20 – 7E Live Set Page Name 0, 32 – 126 (ASCII)
                                                                                                                                            16
                                                                                                                    10    1     00, 20 – 7E Live Set Page Name 0, 32 – 126 (ASCII)
                                                                                                                                            17
                                                                                                                    11    1     00, 20 – 7E Live Set Page Name 0, 32 – 126 (ASCII)
                                                                                                                                            18
                                                                                                                    12    1     00, 20 – 7E Live Set Page Name 0, 32 – 126 (ASCII)
                                                                                                                                            19
                                                                                                                    13    1     00, 20 – 7E Live Set Page Name 0, 32 – 126 (ASCII)
                                                                                                                                            20

                                                                                                           TOTAL SIZE = 20           14 (HEX)
                                                                                                           p = Page number
                                                                                                               00 – 0F               Page 1 – 16




                                                                                                                                                                                  MODX M Data List       228

                                                                                                                                                                                       MIDI Data Table




                          Range                                                    Default                                    Range                                                      Default
  Address        Size                   Parameter Name             Description                Notes      Address     Size                   Parameter Name        Description                         Notes
                          (HEX)                                                    (HEX)                                      (HEX)                                                       (HEX)
03 2p 0s 00       1     00, 20 – 7E Live Set Slot Name      0, 32 – 126 (ASCII)                       03 4p 0s 00 256 00, 20 – 7E Audio File Path            0, 32 – 126 (ASCII)             00
                                    1
                                                                                                         TOTAL SIZE = 256        100 (HEX)
            01    1     00, 20 – 7E Live Set Slot Name      0, 32 – 126 (ASCII)
                                                                                                         p = Page number
                                    2
                                                                                                             00 – 0F             Page 1 – 16
            02    1     00, 20 – 7E Live Set Slot Name      0, 32 – 126 (ASCII)
                                    3                                                                    s = Slot number
                                                                                                             00 – 0F             Slot 1 – 16
            03    1     00, 20 – 7E Live Set Slot Name      0, 32 – 126 (ASCII)
                                    4
            04    1     00, 20 – 7E Live Set Slot Name      0, 32 – 126 (ASCII)
                                                                                                                                                                                      Default
                                    5                                                                    Address     Size Range (HEX)       Parameter Name      Description                          Notes
                                                                                                                                                                                      (HEX)
            05    1     00, 20 – 7E Live Set Slot Name      0, 32 – 126 (ASCII)                       03 5p 0s 00     32    00, 30 – 39,   Identifier        ''0' – '9', 'a' – 'f'      00        md5sum for
                                    6                                                                                       61 – 66                                                               the device
            06    1     00, 20 – 7E Live Set Slot Name      0, 32 – 126 (ASCII)                                                                                                                   information
                                    7                                                                                                                                                             of the USB
            07    1     00, 20 – 7E Live Set Slot Name      0, 32 – 126 (ASCII)                                                                                                                   flash drive
                                    8                                                                    TOTAL SIZE = 32         20 (HEX)
            08    1     00, 20 – 7E Live Set Slot Name      0, 32 – 126 (ASCII)
                                                                                                         p = Page number
                                    9
                                                                                                             00 – 0F             Page 1 – 16
            09    1     00, 20 – 7E Live Set Slot Name      0, 32 – 126 (ASCII)
                                                                                                         s = Slot number
                                    10
                                                                                                             00 – 0F             Slot 1 – 16
            0A    1     00, 20 – 7E Live Set Slot Name      0, 32 – 126 (ASCII)
                                    11
            0B    1     00, 20 – 7E Live Set Slot Name      0, 32 – 126 (ASCII)
                                    12
            0C    1     00, 20 – 7E Live Set Slot Name      0, 32 – 126 (ASCII)
                                    13
            0D    1     00, 20 – 7E Live Set Slot Name      0, 32 – 126 (ASCII)
                                    14
            0E    1     00, 20 – 7E Live Set Slot Name      0, 32 – 126 (ASCII)
                                    15
            0F    1     00, 20 – 7E Live Set Slot Name      0, 32 – 126 (ASCII)
                                    16
            10    1     00, 20 – 7E Live Set Slot Name      0, 32 – 126 (ASCII)
                                    17
            11    1     00, 20 – 7E Live Set Slot Name      0, 32 – 126 (ASCII)
                                    18
            12    1     00, 20 – 7E Live Set Slot Name      0, 32 – 126 (ASCII)
                                    19
            13    1     00, 20 – 7E Live Set Slot Name      0, 32 – 126 (ASCII)
                                    20
   TOTAL SIZE = 20           14 (HEX)
   p = Page number
       00 – 0F               Page 1 – 16
   s = Slot number
       00 – 0F               Slot 1 – 16



                         Data                                                     Default
                        Range                                                      MSB/
  Address        Size   MSB/       Parameter Name             Description                    Notes
                                                                                   LSB
                         LSB                                                      (HEX)
                        (HEX)
03 3p 0s 00       2     00 00 – Live Set Slot Color      Black, Red, Yellow,      00 00
                        00 0F                            Green, Blue, Azure,
                                                         Pink, Orange, Purple,
                                                         Sakura, Cream, Lime,
                                                         Aqua, Beige, Mint,
                                                         Lilac
            02    2     00 00 – Bank Select MSB          0 – 127                  00 3F
                        00 7F
            04    2     00 00 – Bank Select LSB          0 – 127                  00 00
                        00 7F
            06    2     00 00 – Performance              1 – 128                  00 00
                        00 7F   Number
            08    2     00 00 – Performance              0 – 127                  00 64
                        00 7F   Volume
            0A    2     00 00 – Slot Switch              OFF, ON                  00 00
                        00 01
            0C    2     00 00 – Slot Type                Performance, Song,       00 00
                        00 03                            Audio, Pattern
            0E    2     00 00 – Content Number           1 – 128                  00 00
                        00 7F
            10    2     00 00 – SSS Time                 0s–30s, Hold, System     00 1F
                        00 20

   TOTAL SIZE = 18           12 (HEX)
   p = Page number
       00 – 0F               Page 1 – 16
   s = Slot number
       00 – 0F               Slot 1 – 16




                                                                                                                                                                                     MODX M Data List           229

                                                                                                                                                                                     MIDI Data Table



MIDI PARAMETER CHANGE TABLE
(PERFORMANCE COMMON)      Group Number =7F 1C, Model ID = 0D

                           Range                                                  Default                                     Range                                                  Default
   Address        Size                   Parameter Name        Description                    Notes     Address        Size               Parameter Name           Description                    Notes
                           (HEX)                                                  (HEX)                                       (HEX)                                                  (HEX)
06 00 00 00        1     00, 20 – 7E Performance Name      0, 32 – 126 (ASCII) Initialized                        18    1     00 – 01 Super Knob Motion         Off, On              00
                                     1                                         Perform                                                Seq Trigger Receive
             01    1     00, 20 – 7E Performance Name      0, 32 – 126 (ASCII)                                    19    1     00 – 01 Super Knob Motion         Off, On              01
                                     2                                                                                                Seq Loop
             02    1     00, 20 – 7E Performance Name      0, 32 – 126 (ASCII)                                    1A    1     00 – 01 reserved                                       00
                                     3                                                                            1B    1     00 – 01 Smart Morph Super         Off, On              00
             03    1     00, 20 – 7E Performance Name      0, 32 – 126 (ASCII)                                                        Knob Link
                                     4                                                                            1C    1     00 – 01 Slider Direction Part 1   Normal, Reverse 00
             04    1     00, 20 – 7E Performance Name      0, 32 – 126 (ASCII)                                                        –8
                                     5
                                                                                                         TOTAL SIZE = 29           1D (HEX)
             05    1     00, 20 – 7E Performance Name      0, 32 – 126 (ASCII)
                                     6
             06    1     00, 20 – 7E Performance Name      0, 32 – 126 (ASCII)                                                 Data
                                     7                                                                                                                                                    Default
                                                                                                                              Range                                                        MSB/
             07    1     00, 20 – 7E Performance Name      0, 32 – 126 (ASCII)                          Address        Size   MSB/         Parameter Name              Description                  Notes
                                                                                                                                                                                           LSB
                                     8                                                                                         LSB                                                        (HEX)
                                                                                                                              (HEX)
             08    1     00, 20 – 7E Performance Name      0, 32 – 126 (ASCII)
                                     9                                                                06 00 02 00       2     00 00 – Performance Main           0 – 16               00 10
                                                                                                                              00 10   Category                   Refer to Performance (NoAsg)
             09    1     00, 20 – 7E Performance Name      0, 32 – 126 (ASCII)                                                                                   Category List
                                     10
                                                                                                                  02    2     00 00 – Performance Sub            0–7                  00 00
             0A    1     00, 20 – 7E Performance Name      0, 32 – 126 (ASCII)                                                00 07   Category                   Refer to Performance (--)
                                     11                                                                                                                          Category List
             0B    1     00, 20 – 7E Performance Name      0, 32 – 126 (ASCII)                                    04    2     00 00 – Selected Part              1 – 16, Common           00 10
                                     12                                                                                       00 10
             0C    1     00, 20 – 7E Performance Name      0, 32 – 126 (ASCII)                                    06    2     00 00 – Performance Volume         0 – 127                  00 7F
                                     13                                                                                       00 7F
             0D    1     00, 20 – 7E Performance Name      0, 32 – 126 (ASCII)                                    08    2     00 01 – Performance Pan            L63 – C – R63            00 40
                                     14                                                                                       00 7F
             0E    1     00, 20 – 7E Performance Name      0, 32 – 126 (ASCII)                                    0A    2     00 00 – AEG Attack Time            −64 – +63                00 40
                                     15                                                                                       00 7F
             0F    1     00, 20 – 7E Performance Name      0, 32 – 126 (ASCII)                                    0C    2     00 00 – AEG Decay Time             −64 – +63                00 40
                                     16                                                                                       00 7F
             10    1     00, 20 – 7E Performance Name      0, 32 – 126 (ASCII)                                    0E    2     00 00 – AEG Sustain Level          −64 – +63                00 40
                                     17                                                                                       00 7F
             11    1     00, 20 – 7E Performance Name      0, 32 – 126 (ASCII)                                    10    2     00 00 – AEG Release Time           −64 – +63                00 40
                                     18                                                                                       00 7F
             12    1     00, 20 – 7E Performance Name      0, 32 – 126 (ASCII)                                    12    2     00 00 – FEG Attack Time            −64 – +63                00 40
                                     19                                                                                       00 7F
             13    1     00, 20 – 7E Performance Name      0, 32 – 126 (ASCII)                                    14    2     00 00 – FEG Decay Time             −64 – +63                00 40
                                     20                                                                                       00 7F
   TOTAL SIZE = 20            14 (HEX)                                                                            16    2     00 00 – FEG Release Time           −64 – +63                00 40
                                                                                                                              00 7F
                                                                                                                  18    2     00 00 – FEG Depth                  −64 – +63                00 40
                         Range                                               Default                                          00 7F
   Address        Size               Parameter Name          Description                    Notes
                         (HEX)                                               (HEX)                                1A    2     00 00 – Cutoff Frequency           −64 – +63                00 40
06 00 01 00        1     00 – 01 Portamento Switch        Off, On            00                                               00 7F
             01    1     00 – 01 Assignable Switch 1      Momentary,         01                                   1C    2     00 00 – Resonance                  −64 – +63                00 40
                                 Mode                     Latch                                                               00 7F
             02    1     00 – 01 Assignable Switch 2      Momentary,         01                                   1E    2     00 05 – Tempo                      5 – 300                  00 78
                                 Mode                     Latch                                                               02 2C
             03    1     00 – 01 Scene Mixing / AEG       Absolute, Offset   01                                   20    2     00 00 – Portamento Time            −64 – +63                00 40
                                 Value Mode                                                                                   00 7F
             04    1     00 – 01 Ribbon Controller        Hold, Reset        01                                   22    2     00 00 – USB Main Monitor           0 – 127                  00 7F
                                 Mode                                                                                         00 7F   Volume
             05    1     00 – 01 Reverb Switch            Off, On            01                                   24    2     00 00 – USB Assign Monitor         0 – 127                  00 7F
             06    1     00 – 01 Variation Switch         Off, On            01                                               00 7F   Volume

             07    1     00 – 01 Master EQ Switch         Off, On            01                                   26    2     00 08 – Swing Offset               −120 – 0 – +120          01 00
                                                                                                                              01 78
             08    1     00 – 01 Master Effect Switch     Off, On            00
                                                                                                                  28    2     00 00 – Unit Multiply              50%, 66%, 75%,           00 03
             09    1     00 – 01 Arpeggio Master          Off, On            00                                               00 09                              100%, 133%, 150%,
                                 Switch                                                                                                                          200%, 266%, 300%,
             0A    1     00 – 01 Motion Seq Master        Off, On            00                                                                                  400%
                                 Switch                                                                           2A    2     00 00 – Scene Select               1–8                      00 00
             0B    1     00 – 01 Assignable Knob1         Off, On            01                                               00 07
                                 Link Switch                                                                      2C    2     00 01 – Audition Phrase            Preset (1 – 2320),     00 01
             0C    1     00 – 01 Assignable Knob2         Off, On            01                                               50 7F   Number                     User, Library (see the
                                 Link Switch                                                                                                                     Audition Number
                                                                                                                                                                 Table)
             0D    1     00 – 01 Assignable Knob3         Off, On            01
                                 Link Switch                                                                      2E    2     00 28 – Audition Note Shift        −24 – 24                 00 40
                                                                                                                              00 58
             0E    1     00 – 01 Assignable Knob4         Off, On            01
                                 Link Switch                                                                      30    2     00 00 – Audition Velocity Shift    −64 – 63                 00 40
                                                                                                                              00 7F
             0F    1     00 – 01 Assignable Knob5         Off, On            01
                                 Link Switch                                                                      32    2     00 00 – Reverb Return              0 – 127                  00 40
                                                                                                                              00 7F
             10    1     00 – 01 Assignable Knob6         Off, On            01
                                 Link Switch                                                                      34    2     00 01 – Reverb Pan                 L63 – C – R63            00 40
                                                                                                                              00 7F
             11    1     00 – 01 Assignable Knob7         Off, On            01
                                 Link Switch                                                                      36    2     00 00 – Variation Side Chain       0: Part 1, 1: Part 2 –   00 7F
                                                                                                                              00 11, Part                        15: Part 16, 16: A/D,
             12    1     00 – 01 Assignable Knob8         Off, On            01
                                                                                                                              00 7F                              17: Master, 127: Off
                                 Link Switch
                                                                                                                  38    2     00 00 – Variation Return           0 – 127                  00 60
             13    1     00 – 01 A/D Part Insertion FX    Off, On            01
                                                                                                                              00 7F
                                 A Switch
                                                                                                                  3A    2     00 01 – Variation Pan              L63 – C – R63            00 40
             14    1     00 – 01 A/D Part Insertion FX    Off, On            01
                                                                                                                              00 7F
                                 B Switch
                                                                                                                  3C    2     00 00 – Send Variation To          0 – 127                  00 00
             15    1     00 – 01 A/D Part Motion Seq      Off, On            01
                                                                                                                              00 7F   Reverb
                                 Part Switch
                                                                                                                  3E    2     00 00 – Insertion-A Side Chain     0: Part 1, 1: Part 2 –   00 7F
             16    1     00 – 01 Super Knob Motion        Off, On            00
                                                                                                                              00 11, Part                        15: Part 16, 16: A/D,
                                 Seq Switch
                                                                                                                              00 7F                              17: Master, 127: Off
             17    1     00 – 01 Super Knob Motion        Off, On            01
                                                                                                                  40    2     00 00 – Insertion-B Side Chain     0: Part 1, 1: Part 2 –   00 7F
                                 Seq FX Receive
                                                                                                                              00 11, Part                        15: Part 16, 16: A/D,
                                                                                                                              00 7F                              17: Master, 127: Off



                                                                                                                                                                                 MODX M Data List           230

                                                                                                                                                                                 MIDI Data Table




                          Data                                                                                               Data
                                                                                    Default                                                                                         Default
                         Range                                                                                              Range
                                                                                     MSB/                                                                                            MSB/
  Address        Size    MSB/        Parameter Name              Description                  Notes   Address        Size   MSB/       Parameter Name           Description                   Notes
                                                                                     LSB                                                                                             LSB
                          LSB                                                                                                LSB
                                                                                    (HEX)                                                                                           (HEX)
                         (HEX)                                                                                              (HEX)
            42    2     00 00 – Master Effect Side         0: Part 1, 1: Part 2 –   00 7F                       16    2     00 00 – Assignable Knob 4     Off,1 – 95                00 14
                        00 11, Chain Part                  15: Part 16, 16: A/D,                                            00 5F   Control Number
                        00 7F                              17: Master, 127: Off                                 18    2     00 00 – Assignable Knob 5     Off,1 – 95                00 15
            44    2     00 10 – Master Effect Envelope     −24dB – 0dB –            00 40                                   00 5F   Control Number
                        00 70   Follower Gain              +24dB                                                1A    2     00 00 – Assignable Knob 6     Off,1 – 95                00 16
            46    2     00 00 – Master Effect Envelope     1ms – 40ms               00 10                                   00 5F   Control Number
                        00 13   Follower Attack                                                                 1C    2     00 00 – Assignable Knob 7     Off,1 – 95                00 17
            48    2     00 00 – Master Effect Envelope     10ms – 680ms             00 07                                   00 5F   Control Number
                        00 0F   Follower Release                                                                1E    2     00 00 – Assignable Knob 8     Off,1 – 95                00 18
            4A    2     00 00 – VCM Rotary Speaker         Off, On                  00 00                                   00 5F   Control Number
                        00 01   Switch                                                                          20    2     00 00 – Assignable Knob 1     0 – 1023                  04 00
            4C    2     00 00 – Split Points               Off, 1, 2, 3             00 00                                   07 7F   Value
                        00 03                                                                                   22    2     00 00 – Assignable Knob 2     0 – 1023                  04 00
            4E    2     00 01 – Split Point 1              C#-2 – F8                00 3C                                   07 7F   Value
                        00 7D                                                                                   24    2     00 00 – Assignable Knob 3     0 – 1023                  04 00
            50    2     00 02 – Split Point 2              D-2 – F#8                00 48                                   07 7F   Value
                        00 7E                                                                                   26    2     00 00 – Assignable Knob 4     0 – 1023                  04 00
            52    2     00 03 – Split Point 3              D#-2 – G8                00 54                                   07 7F   Value
                        00 7F                                                                                   28    2     00 00 – Assignable Knob 5     0 – 1023                  04 00
            54    2     00 10 – Performance Note Shift -48 – +48[semitones] 00 40                                           07 7F   Value
                        00 70                                                                                   2A    2     00 00 – Assignable Knob 6     0 – 1023                  04 00
   TOTAL SIZE = 86             56 (HEX)                                                                                     07 7F   Value
                                                                                                                2C    2     00 00 – Assignable Knob 7     0 – 1023                  04 00
                                                                                                                            07 7F   Value
             Audition Number Table                                                                              2E    2     00 00 – Assignable Knob 8     0 – 1023                  04 00
                                                                                                                            07 7F   Value
                        Bank               Data Range            Description
                                                                                                                30    2     00 00 – reserved                                        00 03
                        User               8192 – 8319           001 – 128
                                                                                                                            00 03
                      Library1             8320 – 8447           001 – 128
                                                                                                                32    2     00 00 – reserved                                        00 01
                      Library2             8448 – 8575           001 – 128                                                  00 0E
                      Library3             8576 – 8703           001 – 128                                      34    2     00 00 – reserved                                        00 00
                      Library4             8704 – 8831           001 – 128                                                  00 04
                      Library5             8832 – 8959           001 – 128                                      36    2     00 00 – reserved                                        00 00
                                                                                                                            00 07
                      Library6             8960 – 9087           001 – 128
                                                                                                                38    2     00 00 – reserved                                        00 00
                      Library7             9088 – 9215           001 – 128                                                  00 11
                      Library8             9216 – 9343           001 – 128                                      3A    2     00 00 – reserved                                        00 00
                      Library9             9344 – 9471           001 – 128                                                  00 0E
                   Library10               9472 – 9599           001 – 128                                      3C    2     00 00 – reserved                                        00 00
                   Library11               9600 – 9727           001 – 128                                                  00 15

                   Library12               9728 – 9855           001 – 128                                      3E    2     00 00 – reserved                                        00 00
                                                                                                                            00 1F
                   Library13               9856 – 9983           001 – 128
                                                                                                                40    2     00 00 – Ribbon Grid Mode      Continuous, 5 steps,      00 00
                   Library14              9984 – 10111           001 – 128                                                  00 02                         3 steps
                   Library15              10112 – 10239          001 – 128                                      42    2     00 00 – Ribbon Grid Control   1 – 16, Common            00 10
                   Library16              10240 – 10367          001 – 128                                                  00 10   Part
                   Library17              10368 – 10495          001 – 128                                      44    2     00 00 – Ribbon Grid Control   Complies with             00 00
                                                                                                                            7F 7F   Destination           Controller Box
                   Library18              10496 – 10623          001 – 128
                                                                                                                                                          Destination
                   Library19              10624 – 10751          001 – 128
                                                                                                                46    2     00 00 – Ribbon Grid Step      Depends on the            00 00
                   Library20              10752 – 10879          001 – 128                                                  7F 7F   Value 1               Destination
                   Library21              10880 – 11007          001 – 128                                      48    2     00 00 – Ribbon Grid Step      Depends on the            00 00
                   Library22              11008 – 11135          001 – 128                                                  7F 7F   Value 2               Destination

                   Library23              11136 – 11263          001 – 128                                      4A    2     00 00 – Ribbon Grid Step      Depends on the            00 00
                                                                                                                            7F 7F   Value 3               Destination
                   Library24              11264 – 11391          001 – 128
                                                                                                                4C    2     00 00 – Ribbon Grid Step      Depends on the            00 00
                                                                                                                            7F 7F   Value 4               Destination
                                                                                                                4E    2     00 00 – Ribbon Grid Step      Depends on the            00 00
                          Data                                                                                              7F 7F   Value 5               Destination
                                                                                    Default
                         Range                                                                                  50    2     00 00 – Slider Mode           Part Control, Elem./      00 00
                                                                                     MSB/
  Address        Size    MSB/        Parameter Name             Description                   Notes                         00 01                         Op./Osc. Control
                                                                                     LSB
                          LSB                                                       (HEX)                       52    2     00 00 – View Mode             Default, Part Info,       00 00
                         (HEX)
                                                                                                                            00 06                         Smart Morph, Motion
06 00 03 00       2     00 00 – Ribbon Controller         Off,1 – 95                00 10                                                                 Seq, Part-Note,
                        00 5F   Control Number                                                                                                            Velocity-Note, Ribbon
            02    2     00 00 – Breath Controller         Off,1 – 95                00 02                       54    2     00 00 – reserved                                        00 00
                        00 5F   Control Number                                                                              7F 7F
            04    2     00 00 – Foot Controller 1         Off,1 – 95, Super Knob 00 0B
                                                                                                      TOTAL SIZE = 84            54 (HEX)
                        00 60   Control Number
            06    2     00 00 – Foot Controller 2         Off,1 – 95, Super Knob 00 60
                        00 60   Control Number
            08    2     00 00 – Assignable Switch 1       Off,1 – 95                00 56
                        00 5F   Control Number
            0A    2     00 00 – Assignable Switch 2       Off,1 – 95                00 57
                        00 5F   Control Number
            0C    2     00 00 – Knob Mode for MODX Tone, FEG, AEG, EQ,              00 00
                        00 07   M                  FX, Arp/MS, Assign 1-
                                                   4, Assign 5-8
            0E    2     00 00 – Motion Seq Trigger        Off,1 – 95                00 59
                        00 5F   Switch Control
                                Number
            10    2     00 00 – Assignable Knob 1         Off,1 – 95                00 11
                        00 5F   Control Number
            12    2     00 00 – Assignable Knob 2         Off,1 – 95                00 12
                        00 5F   Control Number
            14    2     00 00 – Assignable Knob 3         Off,1 – 95                00 13
                        00 5F   Control Number




                                                                                                                                                                           MODX M Data List           231

                                                                                                                                                                                     MIDI Data Table




                         Data                                                                                              Data
                                                                              Default                                                                                                   Default
                        Range                                                                                             Range
                                                                               MSB/                                                                                                      MSB/
  Address        Size   MSB/            Parameter Name          Description              Notes      Address        Size   MSB/            Parameter Name               Description                     Notes
                                                                               LSB                                                                                                        LSB
                         LSB                                                                                               LSB
                                                                              (HEX)                                                                                                      (HEX)
                        (HEX)                                                                                             (HEX)
06 00 04 00       2     00 00 – Insertion-A Type            Refer to Effect   00 00     for A/D               1C    2     00 00 – Insertion-B Parameter 13         〃                    00 00      〃
                        7F 7F                               Parameter List              Part                              7F 7F
            02    2     00 00 – Insertion-A Template                          00 00     〃                     1E    2     00 00 – Insertion-B Parameter 14         〃                    00 00      〃
                        7F 7F   Number                                                                                    7F 7F
            04    2     00 00 – Insertion-A Parameter 1     Refer to Effect   00 00     〃                     20    2     00 00 – Insertion-B Parameter 15         〃                    00 00      〃
                        7F 7F                               Parameter List                                                7F 7F
            06    2     00 00 – Insertion-A Parameter 2     〃                 00 00     〃                     22    2     00 00 – Insertion-B Parameter 16         〃                    00 00      〃
                        7F 7F                                                                                             7F 7F
            08    2     00 00 – Insertion-A Parameter 3     〃                 00 00     〃                     24    2     00 00 – Insertion-B Parameter 17         〃                    00 00      〃
                        7F 7F                                                                                             7F 7F
            0A    2     00 00 – Insertion-A Parameter 4     〃                 00 00     〃                     26    2     00 00 – Insertion-B Parameter 18         〃                    00 00      〃
                        7F 7F                                                                                             7F 7F
            0C    2     00 00 – Insertion-A Parameter 5     〃                 00 00     〃                     28    2     00 00 – Insertion-B Parameter 19         〃                    00 00      〃
                        7F 7F                                                                                             7F 7F
            0E    2     00 00 – Insertion-A Parameter 6     〃                 00 00     〃                     2A    2     00 00 – Insertion-B Parameter 20         〃                    00 00      〃
                        7F 7F                                                                                             7F 7F
            10    2     00 00 – Insertion-A Parameter 7     〃                 00 00     〃                     2C    2     00 00 – Insertion-B Parameter 21         〃                    00 00      〃
                        7F 7F                                                                                             7F 7F
            12    2     00 00 – Insertion-A Parameter 8     〃                 00 00     〃                     2E    2     00 00 – Insertion-B Parameter 22         〃                    00 00      〃
                        7F 7F                                                                                             7F 7F
            14    2     00 00 – Insertion-A Parameter 9     〃                 00 00     〃                     30    2     00 00 – Insertion-B Parameter 23         〃                    00 00      〃
                        7F 7F                                                                                             7F 7F
            16    2     00 00 – Insertion-A Parameter 10    〃                 00 00     〃                     32    2     00 00 – Insertion-B Parameter 24         〃                    00 00      〃
                        7F 7F                                                                                             7F 7F
            18    2     00 00 – Insertion-A Parameter 11    〃                 00 00     〃            TOTAL SIZE = 52           34 (HEX)
                        7F 7F
            1A    2     00 00 – Insertion-A Parameter 12    〃                 00 00     〃
                        7F 7F                                                                                              Data                                                         Default
            1C    2     00 00 – Insertion-A Parameter 13    〃                 00 00     〃                                 Range                                                          MSB/
                        7F 7F                                                                       Address        Size   MSB/       Parameter Name               Description                          Notes
                                                                                                                                                                                          LSB
                                                                                                                           LSB
            1E    2     00 00 – Insertion-A Parameter 14    〃                 00 00     〃                                                                                                (HEX)
                                                                                                                          (HEX)
                        7F 7F
                                                                                                  06 00 06 00       2     00 00 – Arpeggio Select          1–8                          00 00
            20    2     00 00 – Insertion-A Parameter 15    〃                 00 00     〃                                 00 07
                        7F 7F
                                                                                                              02    2     00 00 – Arpeggio Synchro         Off, 60, 80, 120, 160,       00 00
            22    2     00 00 – Insertion-A Parameter 16    〃                 00 00     〃                                 00 07   Quantize Value           240, 320, 480
                        7F 7F
                                                                                                              04    2     00 1C – Arpeggio Quantize        −100 – +100                  01 00
            24    2     00 00 – Insertion-A Parameter 17    〃                 00 00     〃                                 01 64   Strength Offset
                        7F 7F
                                                                                                              06    2     00 1C – Arpeggio Gate Time −100 – 0 – +100                    01 00
            26    2     00 00 – Insertion-A Parameter 18    〃                 00 00     〃                                 01 64   Rate Offset
                        7F 7F
                                                                                                              08    2     00 1C – Arpeggio Velocity        〃                            01 00
            28    2     00 00 – Insertion-A Parameter 19    〃                 00 00     〃                                 01 64   Rate Offset
                        7F 7F
                                                                                                              0A    2     00 3A –   Arpeggio Octave        −6 – +6                      00 40
            2A    2     00 00 – Insertion-A Parameter 20    〃                 00 00     〃                                 00 46     Range Offset
                        7F 7F
                                                                                                              0C    2     00 2C – Arpeggio Output          −20 – +20                    00 40
            2C    2     00 00 – Insertion-A Parameter 21    〃                 00 00     〃                                 00 54   Octave Shift Offset
                        7F 7F
                                                                                                     TOTAL SIZE = 14           0E (HEX)
            2E    2     00 00 – Insertion-A Parameter 22    〃                 00 00     〃
                        7F 7F
            30    2     00 00 – Insertion-A Parameter 23    〃                 00 00     〃
                        7F 7F                                                                                              Data
                                                                                                                          Range
            32    2     00 00 – Insertion-A Parameter 24    〃                 00 00     〃           Address        Size   MSB/       Parameter Name            Description      Default MSB/LSB         Notes
                        7F 7F                                                                                                                                                        (HEX)
                                                                                                                           LSB
   TOTAL SIZE = 52           34 (HEX)                                                                                     (HEX)
                                                                                                  06 00 07 00       2     00 00 – Reverb Type              Refer to Effect      01 00
                                                                                                                          7F 7F                            Parameter List
                         Data                                                                                 02    2     00 00 – Reverb Preset                                 00 00
                                                                              Default
                        Range                                                                                             7F 7F   Number
                                                                               MSB/
  Address        Size   MSB/            Parameter Name          Description              Notes
                                                                               LSB                            04    2     00 00 – Reverb Parameter 1 Refer to Effect            init value for Rev-X
                         LSB                                                  (HEX)                                       7F 7F                      Parameter List             Hall / Basic
                        (HEX)
                                                                                                              06    2     00 00 – Reverb Parameter 2 〃                          init value for Rev-X
06 00 05 00       2     00 00 – Insertion-B Type            Refer to Effect   00 00     for A/D
                                                                                                                          7F 7F                                                 Hall / Basic
                        7F 7F                               Parameter List              Part
                                                                                                              08    2     00 00 – Reverb Parameter 3 〃                          init value for Rev-X
            02    2     00 00 – Insertion-B Preset Number                     00 00     〃
                                                                                                                          7F 7F                                                 Hall / Basic
                        7F 7F
                                                                                                              0A    2     00 00 – Reverb Parameter 4 〃                          init value for Rev-X
            04    2     00 00 – Insertion-B Parameter 1     Refer to Effect   00 00     〃
                                                                                                                          7F 7F                                                 Hall / Basic
                        7F 7F                               Parameter List
                                                                                                              0C    2     00 00 – Reverb Parameter 5 〃                          init value for Rev-X
            06    2     00 00 – Insertion-B Parameter 2     〃                 00 00     〃
                                                                                                                          7F 7F                                                 Hall / Basic
                        7F 7F
                                                                                                              0E    2     00 00 – Reverb Parameter 6 〃                          init value for Rev-X
            08    2     00 00 – Insertion-B Parameter 3     〃                 00 00     〃
                                                                                                                          7F 7F                                                 Hall / Basic
                        7F 7F
                                                                                                              10    2     00 00 – Reverb Parameter 7 〃                          init value for Rev-X
            0A    2     00 00 – Insertion-B Parameter 4     〃                 00 00     〃
                                                                                                                          7F 7F                                                 Hall / Basic
                        7F 7F
                                                                                                              12    2     00 00 – Reverb Parameter 8 〃                          init value for Rev-X
            0C    2     00 00 – Insertion-B Parameter 5     〃                 00 00     〃
                                                                                                                          7F 7F                                                 Hall / Basic
                        7F 7F
                                                                                                              14    2     00 00 – Reverb Parameter 9 〃                          init value for Rev-X
            0E    2     00 00 – Insertion-B Parameter 6     〃                 00 00     〃
                                                                                                                          7F 7F                                                 Hall / Basic
                        7F 7F
                                                                                                              16    2     00 00 – Reverb Parameter         〃                    init value for Rev-X
            10    2     00 00 – Insertion-B Parameter 7     〃                 00 00     〃
                                                                                                                          7F 7F   10                                            Hall / Basic
                        7F 7F
                                                                                                              18    2     00 00 – Reverb Parameter         〃                    init value for Rev-X
            12    2     00 00 – Insertion-B Parameter 8     〃                 00 00     〃
                                                                                                                          7F 7F   11                                            Hall / Basic
                        7F 7F
                                                                                                              1A    2     00 00 – Reverb Parameter         〃                    init value for Rev-X
            14    2     00 00 – Insertion-B Parameter 9     〃                 00 00     〃
                                                                                                                          7F 7F   12                                            Hall / Basic
                        7F 7F
                                                                                                              1C    2     00 00 – Reverb Parameter         〃                    init value for Rev-X
            16    2     00 00 – Insertion-B Parameter 10    〃                 00 00     〃
                                                                                                                          7F 7F   13                                            Hall / Basic
                        7F 7F
                                                                                                              1E    2     00 00 – Reverb Parameter         〃                    init value for Rev-X
            18    2     00 00 – Insertion-B Parameter 11    〃                 00 00     〃
                                                                                                                          7F 7F   14                                            Hall / Basic
                        7F 7F
                                                                                                              20    2     00 00 – Reverb Parameter         〃                    init value for Rev-X
            1A    2     00 00 – Insertion-B Parameter 12    〃                 00 00     〃
                                                                                                                          7F 7F   15                                            Hall / Basic
                        7F 7F



                                                                                                                                                                                 MODX M Data List               232

                                                                                                                                                                                  MIDI Data Table




                         Data                                                                                                   Data
                        Range                                                                                                  Range
                                                                        Default MSB/LSB                                                                                      Default MSB/LSB
  Address        Size   MSB/       Parameter Name         Description                          Notes     Address        Size   MSB/      Parameter Name        Description                        Notes
                                                                             (HEX)                                                                                                (HEX)
                         LSB                                                                                                    LSB
                        (HEX)                                                                                                  (HEX)
            22    2     00 00 – Reverb Parameter      〃                 init value for Rev-X           06 00 09 00       2     06 40 – VCM Rotary          Refer to Effect   06 42
                        7F 7F   16                                      Hall / Basic                                           06 42   Speaker Type        Parameter List
            24    2     00 00 – Reverb Parameter      〃                 init value for Rev-X                       02    2     00 00 – VCM Rotary                            00 00
                        7F 7F   17                                      Hall / Basic                                           7F 7F   Speaker Preset
                                                                                                                                       Number
            26    2     00 00 – Reverb Parameter      〃                 init value for Rev-X
                        7F 7F   18                                      Hall / Basic                               04    2     00 00 – VCM Rotary          Refer to Effect   init value for VCM
                                                                                                                               7F 7F   Speaker Parameter   Parameter List    Rotary Speaker
            28    2     00 00 – Reverb Parameter      〃                 init value for Rev-X
                        7F 7F   19                                      Hall / Basic                                                   1                                     Studio/Basic
                                                                                                                   06    2     00 00 – VCM Rotary          〃                 init value for VCM
            2A    2     00 00 – Reverb Parameter      〃                 init value for Rev-X
                        7F 7F   20                                      Hall / Basic                                           7F 7F   Speaker Parameter                     Rotary Speaker
                                                                                                                                       2                                     Studio/Basic
            2C    2     00 00 – Reverb Parameter      〃                 init value for Rev-X
                        7F 7F   21                                      Hall / Basic                               08    2     00 00 – VCM Rotary          〃                 init value for VCM
                                                                                                                               7F 7F   Speaker Parameter                     Rotary Speaker
            2E    2     00 00 – Reverb Parameter      〃                 init value for Rev-X                                           3                                     Studio/Basic
                        7F 7F   22                                      Hall / Basic
                                                                                                                   0A    2     00 00 – VCM Rotary          〃                 init value for VCM
            30    2     00 00 – Reverb Parameter      〃                 init value for Rev-X                                   7F 7F   Speaker Parameter                     Rotary Speaker
                        7F 7F   23                                      Hall / Basic                                                   4                                     Studio/Basic
            32    2     00 00 – Reverb Parameter      〃                 init value for Rev-X                       0C    2     00 00 – VCM Rotary          〃                 init value for VCM
                        7F 7F   24                                      Hall / Basic                                           7F 7F   Speaker Parameter                     Rotary Speaker
   TOTAL SIZE = 52           34 (HEX)                                                                                                  5                                     Studio/Basic
                                                                                                                   0E    2     00 00 – VCM Rotary          〃                 init value for VCM
                                                                                                                               7F 7F   Speaker Parameter                     Rotary Speaker
                                                                                                                                       6                                     Studio/Basic
                         Data
                        Range                                           Default MSB/LSB                            10    2     00 00 – VCM Rotary          〃                 init value for VCM
  Address        Size   MSB/       Parameter Name         Description                          Notes                           7F 7F   Speaker Parameter                     Rotary Speaker
                                                                             (HEX)
                         LSB                                                                                                           7                                     Studio/Basic
                        (HEX)
                                                                                                                   12    2     00 00 – VCM Rotary          〃                 init value for VCM
06 00 08 00       2     00 00 – Variation Type        Refer to Effect   03 00                                                  7F 7F   Speaker Parameter                     Rotary Speaker
                        7F 7F                         Parameter List                                                                   8                                     Studio/Basic
            02    2     00 00 – Variation Preset                        00 00                                      14    2     00 00 – VCM Rotary          〃                 init value for VCM
                        7F 7F   Number                                                                                         7F 7F   Speaker Parameter                     Rotary Speaker
            04    2     00 00 – Variation Parameter   Refer to Effect   init value for G                                               9                                     Studio/Basic
                        7F 7F   1                     Parameter List    Chorus / Baisc                             16    2     00 00 – VCM Rotary          〃                 init value for VCM
            06    2     00 00 – Variation Parameter   〃                 init value for G                                       7F 7F   Speaker Parameter                     Rotary Speaker
                        7F 7F   2                                       Chorus / Baisc                                                 10                                    Studio/Basic
            08    2     00 00 – Variation Parameter   〃                 init value for G                           18    2     00 00 – VCM Rotary          〃                 init value for VCM
                        7F 7F   3                                       Chorus / Baisc                                         7F 7F   Speaker Parameter                     Rotary Speaker
                                                                                                                                       11                                    Studio/Basic
            0A    2     00 00 – Variation Parameter   〃                 init value for G
                        7F 7F   4                                       Chorus / Baisc                             1A    2     00 00 – VCM Rotary          〃                 init value for VCM
                                                                                                                               7F 7F   Speaker Parameter                     Rotary Speaker
            0C    2     00 00 – Variation Parameter   〃                 init value for G
                                                                                                                                       12                                    Studio/Basic
                        7F 7F   5                                       Chorus / Baisc
                                                                                                                   1C    2     00 00 – VCM Rotary          〃                 init value for VCM
            0E    2     00 00 – Variation Parameter   〃                 init value for G
                                                                                                                               7F 7F   Speaker Parameter                     Rotary Speaker
                        7F 7F   6                                       Chorus / Baisc
                                                                                                                                       13                                    Studio/Basic
            10    2     00 00 – Variation Parameter   〃                 init value for G
                                                                                                                   1E    2     00 00 – VCM Rotary          〃                 init value for VCM
                        7F 7F   7                                       Chorus / Baisc
                                                                                                                               7F 7F   Speaker Parameter                     Rotary Speaker
            12    2     00 00 – Variation Parameter   〃                 init value for G                                               14                                    Studio/Basic
                        7F 7F   8                                       Chorus / Baisc
                                                                                                                   20    2     00 00 – VCM Rotary          〃                 init value for VCM
            14    2     00 00 – Variation Parameter   〃                 init value for G                                       7F 7F   Speaker Parameter                     Rotary Speaker
                        7F 7F   9                                       Chorus / Baisc                                                 15                                    Studio/Basic
            16    2     00 00 – Variation Parameter   〃                 init value for G                           22    2     00 00 – VCM Rotary          〃                 init value for VCM
                        7F 7F   10                                      Chorus / Baisc                                         7F 7F   Speaker Parameter                     Rotary Speaker
            18    2     00 00 – Variation Parameter   〃                 init value for G                                               16                                    Studio/Basic
                        7F 7F   11                                      Chorus / Baisc                             24    2     00 00 – VCM Rotary          〃                 init value for VCM
            1A    2     00 00 – Variation Parameter   〃                 init value for G                                       7F 7F   Speaker Parameter                     Rotary Speaker
                        7F 7F   12                                      Chorus / Baisc                                                 17                                    Studio/Basic

            1C    2     00 00 – Variation Parameter   〃                 init value for G                           26    2     00 00 – VCM Rotary          〃                 init value for VCM
                        7F 7F   13                                      Chorus / Baisc                                         7F 7F   Speaker Parameter                     Rotary Speaker
                                                                                                                                       18                                    Studio/Basic
            1E    2     00 00 – Variation Parameter   〃                 init value for G
                        7F 7F   14                                      Chorus / Baisc                             28    2     00 00 – VCM Rotary          〃                 init value for VCM
                                                                                                                               7F 7F   Speaker Parameter                     Rotary Speaker
            20    2     00 00 – Variation Parameter   〃                 init value for G                                               19                                    Studio/Basic
                        7F 7F   15                                      Chorus / Baisc
                                                                                                                   2A    2     00 00 – VCM Rotary          〃                 init value for VCM
            22    2     00 00 – Variation Parameter   〃                 init value for G                                       7F 7F   Speaker Parameter                     Rotary Speaker
                        7F 7F   16                                      Chorus / Baisc                                                 20                                    Studio/Basic
            24    2     00 00 – Variation Parameter   〃                 init value for G                           2C    2     00 00 – VCM Rotary          〃                 init value for VCM
                        7F 7F   17                                      Chorus / Baisc                                         7F 7F   Speaker Parameter                     Rotary Speaker
            26    2     00 00 – Variation Parameter   〃                 init value for G                                               21                                    Studio/Basic
                        7F 7F   18                                      Chorus / Baisc                             2E    2     00 00 – VCM Rotary          〃                 init value for VCM
            28    2     00 00 – Variation Parameter   〃                 init value for G                                       7F 7F   Speaker Parameter                     Rotary Speaker
                        7F 7F   19                                      Chorus / Baisc                                                 22                                    Studio/Basic
            2A    2     00 00 – Variation Parameter   〃                 init value for G                           30    2     00 00 – VCM Rotary          〃                 init value for VCM
                        7F 7F   20                                      Chorus / Baisc                                         7F 7F   Speaker Parameter                     Rotary Speaker
                                                                                                                                       23                                    Studio/Basic
            2C    2     00 00 – Variation Parameter   〃                 init value for G
                        7F 7F   21                                      Chorus / Baisc                             32    2     00 00 – VCM Rotary          〃                 init value for VCM
                                                                                                                               7F 7F   Speaker Parameter                     Rotary Speaker
            2E    2     00 00 – Variation Parameter   〃                 init value for G
                                                                                                                                       24                                    Studio/Basic
                        7F 7F   22                                      Chorus / Baisc
                                                                                                                   34    2     00 00 – VCM Rotary          〃                 init value for VCM
            30    2     00 00 – Variation Parameter   〃                 init value for G
                                                                                                                               7F 7F   Speaker Parameter                     Rotary Speaker
                        7F 7F   23                                      Chorus / Baisc
                                                                                                                                       25                                    Studio/Basic
            32    2     00 00 – Variation Parameter   〃                 init value for G
                                                                                                                   36    2     00 00 – VCM Rotary          〃                 init value for VCM
                        7F 7F   24                                      Chorus / Baisc
                                                                                                                               7F 7F   Speaker Parameter                     Rotary Speaker
   TOTAL SIZE = 52           34 (HEX)                                                                                                  26                                    Studio/Basic
                                                                                                                   38    2     00 00 – VCM Rotary          〃                 init value for VCM
                                                                                                                               7F 7F   Speaker Parameter                     Rotary Speaker
                                                                                                                                       27                                    Studio/Basic
                                                                                                                   3A    2     00 00 – VCM Rotary          〃                 init value for VCM
                                                                                                                               7F 7F   Speaker Parameter                     Rotary Speaker
                                                                                                                                       28                                    Studio/Basic
                                                                                                                   3C    2     00 00 – VCM Rotary          〃                 init value for VCM
                                                                                                                               7F 7F   Speaker Parameter                     Rotary Speaker
                                                                                                                                       29                                    Studio/Basic




                                                                                                                                                                              MODX M Data List            233

                                                                                                                                                                                       MIDI Data Table




                         Data                                                                                                    Data
                        Range                                                                                                   Range
                                                                           Default MSB/LSB                                                                                         Default MSB/
  Address        Size   MSB/      Parameter Name           Description                          Notes     Address        Size   MSB/      Parameter Name          Description                       Notes
                                                                                (HEX)                                                                                               LSB (HEX)
                         LSB                                                                                                     LSB
                        (HEX)                                                                                                   (HEX)
            3E    2     00 00 – VCM Rotary             〃                   init value for VCM                       12    2     00 00 – Master Effect         〃                 init value for
                        7F 7F   Speaker Parameter                          Rotary Speaker                                       7F 7F   Parameter 8                             Multi Band
                                30                                         Studio/Basic                                                                                         Comp / Basic
            40    2     00 00 – VCM Rotary             〃                   init value for VCM                       14    2     00 00 – Master Effect         〃                 init value for
                        7F 7F   Speaker Parameter                          Rotary Speaker                                       7F 7F   Parameter 9                             Multi Band
                                31                                         Studio/Basic                                                                                         Comp / Basic
            42    2     00 00 – VCM Rotary             〃                   init value for VCM                       16    2     00 00 – Master Effect         〃                 init value for
                        7F 7F   Speaker Parameter                          Rotary Speaker                                       7F 7F   Parameter 10                            Multi Band
                                32                                         Studio/Basic                                                                                         Comp / Basic
   TOTAL SIZE = 68           44 (HEX)                                                                               18    2     00 00 – Master Effect         〃                 init value for
                                                                                                                                7F 7F   Parameter 11                            Multi Band
                                                                                                                                                                                Comp / Basic
                         Data                                                                                       1A    2     00 00 – Master Effect         〃                 init value for
                                                                              Default                                           7F 7F   Parameter 12                            Multi Band
                        Range                                                  MSB/                                                                                             Comp / Basic
  Address        Size   MSB/       Parameter Name           Description                     Notes
                                                                               LSB
                         LSB                                                                                        1C    2     00 00 – Master Effect         〃                 init value for
                                                                              (HEX)
                        (HEX)                                                                                                   7F 7F   Parameter 13                            Multi Band
06 00 0A 00       2     00 34 – Master EQ Low Gain      −12 – +12 [dB]       00 40                                                                                              Comp / Basic
                        00 4C                                                                                       1E    2     00 00 – Master Effect         〃                 init value for
            02    2     00 04 – Master EQ Low           32 – 2000 [Hz]       00 0C                                              7F 7F   Parameter 14                            Multi Band
                        00 28   Frequency                                                                                                                                       Comp / Basic
            04    2     00 01 – Master EQ Low Q         0. 1 – 12.0          00 07      This is not                 20    2     00 00 – Master Effect         〃                 init value for
                        00 78                                                           available                               7F 7F   Parameter 15                            Multi Band
                                                                                        when                                                                                    Comp / Basic
                                                                                        “shelving” is               22    2     00 00 – Master Effect         〃                 init value for
                                                                                        selected.                               7F 7F   Parameter 16                            Multi Band
            06    2     00 00 – Master EQ Low           Shelf, Peak          00 00                                                                                              Comp / Basic
                        00 01   Shape                                                                               24    2     00 00 – Master Effect         〃                 init value for
            08    2     00 34 – Master EQ Low Mid       −12 – +12 [dB]       00 40                                              7F 7F   Parameter 17                            Multi Band
                        00 4C Gain                                                                                                                                              Comp / Basic
            0A    2     00 0E – Master EQ Low Mid       100 – 10.0 [kHz] 00 14                                      26    2     00 00 – Master Effect         〃                 init value for
                        00 36   Frequency                                                                                       7F 7F   Parameter 18                            Multi Band
            0C    2     00 01 – Master EQ Low Mid       0.1 – 12.0           00 07                                                                                              Comp / Basic
                        00 78   Q                                                                                   28    2     00 00 – Master Effect         〃                 init value for
            0E    2     00 34 – Master EQ Mid Gain      −12 – +12 [dB]       00 40                                              7F 7F   Parameter 19                            Multi Band
                        00 4C                                                                                                                                                   Comp / Basic

            10    2     00 0E – Master EQ Mid           100 – 10.0 [kHz] 00 1C                                      2A    2     00 00 – Master Effect         〃                 init value for
                        00 36   Frequency                                                                                       7F 7F   Parameter 20                            Multi Band
                                                                                                                                                                                Comp / Basic
            12    2     00 01 – Master EQ Mid Q         0.1 – 12.0           00 07
                        00 78                                                                                       2C    2     00 00 – Master Effect         〃                 init value for
                                                                                                                                7F 7F   Parameter 21                            Multi Band
            14    2     00 34 – Master EQ High Mid      −12 – +12 [dB]       00 40                                                                                              Comp / Basic
                        00 4C Gain
                                                                                                                    2E    2     00 00 – Master Effect         〃                 init value for
            16    2     00 0E – Master EQ High Mid      100 – 10.0 [kHz] 00 2C                                                  7F 7F   Parameter 22                            Multi Band
                        00 36   Frequency                                                                                                                                       Comp / Basic
            18    2     00 01 – Master EQ High Mid      0.1 – 12.0           00 07                                  30    2     00 00 – Master Effect         〃                 init value for
                        00 78   Q                                                                                               7F 7F   Parameter 23                            Multi Band
            1A    2     00 34 – Master EQ High Gain −12 – +12 [dB]           00 40                                                                                              Comp / Basic
                        00 4C                                                                                       32    2     00 00 – Master Effect         〃                 init value for
            1C    2     00 1C – Master EQ High          0.5 – 16.0 [kHz]     00 34                                              7F 7F   Parameter 24                            Multi Band
                        00 3A   Frequency                                                                                                                                       Comp / Basic
            1E    2     00 01 – Master EQ High Q        0.1 – 12.0           00 07      This is not        TOTAL SIZE = 52           34 (HEX)
                        00 78                                                           available
                                                                                        when
                                                                                        “shelving” is
                                                                                                                                 Data
                                                                                        selected.                                                                                         Default
                                                                                                                                Range                                                      MSB/
            20    2     00 00 – Master EQ High          Shelf, Peak          00 00                        Address        Size   MSB/         Parameter Name              Description                Notes
                                                                                                                                                                                           LSB
                        00 01   Shape                                                                                            LSB                                                      (HEX)
                                                                                                                                (HEX)
   TOTAL SIZE = 34           22 (HEX)
                                                                                                        06 00 0C 00       2     00 00 – Motion Seq Select            1–8                  00 00
                                                                                                                                00 07
                                                                                                                    02    2     00 01 – Motion Seq Amplitude         −127 – +127          01 00
                         Data                                                                                                   01 7F   Performance Offset
                        Range                                               Default MSB/                            04    2     00 0E – Motion Seq Pulse Shape       −100, −98, – 0, –    00 40
  Address        Size   MSB/      Parameter Name           Description                          Notes
                                                                             LSB (HEX)                                          00 72   Performance Offset           +98, +100
                         LSB
                        (HEX)                                                                                       06    2     00 01 – Motion Seq Smoothness        −127 – +127          01 00
06 00 0B 00       2     00 00 – Master Effect Type     Refer to Effect     08 20                                                01 7F   Performance Offset
                        7F 7F                          Parameter List                                               08    2     00 01 – Motion Seq Random            −127 – +127          01 00
            02    2     00 00 – Master Effect Preset                       00 00                                                01 7F   Performance Offset
                        7F 7F   Number                                                                              0A    2     00 00 – Motion Seq View Lane         Super Knob, 1, 2,    00 00
            04    2     00 00 – Master Effect          Refer to Effect     init value for                                       00 04   Common                       3, 4
                        7F 7F   Parameter 1            Parameter List      Multi Band
                                                                           Comp / Basic                    TOTAL SIZE = 12           0C (HEX)

            06    2     00 00 – Master Effect          〃                   init value for
                        7F 7F   Parameter 2                                Multi Band
                                                                           Comp / Basic
            08    2     00 00 – Master Effect          〃                   init value for
                        7F 7F   Parameter 3                                Multi Band
                                                                           Comp / Basic
            0A    2     00 00 – Master Effect          〃                   init value for
                        7F 7F   Parameter 4                                Multi Band
                                                                           Comp / Basic
            0C    2     00 00 – Master Effect          〃                   init value for
                        7F 7F   Parameter 5                                Multi Band
                                                                           Comp / Basic
            0E    2     00 00 – Master Effect          〃                   init value for
                        7F 7F   Parameter 6                                Multi Band
                                                                           Comp / Basic
            10    2     00 00 – Master Effect          〃                   init value for
                        7F 7F   Parameter 7                                Multi Band
                                                                           Comp / Basic




                                                                                                                                                                                   MODX M Data List         234

                                                                                                                                                                             MIDI Data Table




                         Data                                                                                              Data
                                                                                Default                                                                                          Default
                        Range                                                                                             Range
                                                                                 MSB/                                                                                             MSB/
  Address        Size   MSB/        Parameter Name              Description               Notes     Address        Size   MSB/        Parameter Name           Description                 Notes
                                                                                 LSB                                                                                              LSB
                         LSB                                                                                               LSB
                                                                                (HEX)                                                                                            (HEX)
                        (HEX)                                                                                             (HEX)
06 00 0D 00       2     00 00 – Super Knob Value          0 – 1023              04 00                         46    2     00 00 – Waypoint 2 X            1 – 32                 00 17
                        07 7F                                                                                             00 1F
            02    2     00 00 – Super Knob Mid            Off, 1 – 1022         00 00                         48    2     00 00 – Waypoint 2 Y            1 – 32                 00 07
                        07 7E   Position                                                                                  00 1F
            04    2     00 00 – Assignable Knob 1         0 – 1023              00 00                         4A    2     00 00 – Waypoint 3 X            1 – 32                 00 17
                        07 7F   Destination Left Value                                                                    00 1F
            06    2     00 00 – Assignable Knob 1         0 – 1023              04 00                         4C    2     00 00 – Waypoint 3 Y            1 – 32                 00 0F
                        07 7F   Destination Mid Value                                                                     00 1F
            08    2     00 00 – Assignable Knob 1         0 – 1023              07 7F                         4E    2     00 00 – Waypoint 4 X            1 – 32                 00 0F
                        07 7F   Destination Right Value                                                                   00 1F
            0A    2     00 00 – Assignable Knob 2         0 – 1023              00 00                         50    2     00 00 – Waypoint 4 Y            1 – 32                 00 17
                        07 7F   Destination Left Value                                                                    00 1F
            0C    2     00 00 – Assignable Knob 2         0 – 1023              04 00                         52    2     00 00 – Waypoint 5 X            1 – 32                 00 07
                        07 7F   Destination Mid Value                                                                     00 1F
            0E    2     00 00 – Assignable Knob 2         0 – 1023              07 7F                         54    2     00 00 – Waypoint 5 Y            1 – 32                 00 17
                        07 7F   Destination Right Value                                                                   00 1F
            10    2     00 00 – Assignable Knob 3         0 – 1023              00 00                         56    2     00 00 – Waypoint 6 X            1 – 32                 00 07
                        07 7F   Destination Left Value                                                                    00 1F
            12    2     00 00 – Assignable Knob 3         0 – 1023              04 00                         58    2     00 00 – Waypoint 6 Y            1 – 32                 00 0F
                        07 7F   Destination Mid Value                                                                     00 1F
            14    2     00 00 – Assignable Knob 3         0 – 1023              07 7F                TOTAL SIZE = 90           5A (HEX)
                        07 7F   Destination Right Value
            16    2     00 00 – Assignable Knob 4         0 – 1023              00 00
                        07 7F   Destination Left Value                                                                     Data                                                  Default
            18    2     00 00 – Assignable Knob 4         0 – 1023              04 00                                     Range                                                   MSB/
                        07 7F   Destination Mid Value                                               Address        Size   MSB/        Parameter Name           Description                 Notes
                                                                                                                                                                                  LSB
                                                                                                                           LSB
            1A    2     00 00 – Assignable Knob 4         0 – 1023              07 7F                                                                                            (HEX)
                                                                                                                          (HEX)
                        07 7F   Destination Right Value
                                                                                                  06 00 0E 00       2     00 00 – A/D Part Input Mode    L Mono, R Mono, L+R     00 03
            1C    2     00 00 – Assignable Knob 5         0 – 1023              00 00                                     00 03                          Mono, Stereo
                        07 7F   Destination Left Value
                                                                                                              02    2     00 00 – A/D Part Volume        0 – 127                 00 64
            1E    2     00 00 – Assignable Knob 5         0 – 1023              04 00                                     00 7F
                        07 7F   Destination Mid Value
                                                                                                              04    2     00 01 – A/D Part Pan           L63 – C – R63           00 40
            20    2     00 00 – Assignable Knob 5         0 – 1023              07 7F                                     00 7F
                        07 7F   Destination Right Value
                                                                                                              06    2     00 00 – A/D Part Reverb Send   0 – 127                 00 00
            22    2     00 00 – Assignable Knob 6         0 – 1023              00 00                                     00 7F
                        07 7F   Destination Left Value
                                                                                                              08    2     00 00 – A/D Part Variation     0 – 127                 00 00
            24    2     00 00 – Assignable Knob 6         0 – 1023              04 00                                     00 7F   Send
                        07 7F   Destination Mid Value
                                                                                                              0A    2     00 01 – A/D Part Insertion     Ins AB, Ins BA        00 01
            26    2     00 00 – Assignable Knob 6         0 – 1023              07 7F                                     00 02   Connect Type
                        07 7F   Destination Right Value
                                                                                                              0C    2     00 00 – A/D Part Output Select 0: MainL&R,            00 00
            28    2     00 00 – Assignable Knob 7         0 – 1023              00 00                                     00 5F,                         8: AsgnL&R (=Off),
                        07 7F   Destination Left Value                                                                    00 7D                          9 – 23: USB1&2 –
            2A    2     00 00 – Assignable Knob 7         0 – 1023              04 00                                                                    USB29&30 (USB9&10
                        07 7F   Destination Mid Value                                                                                                    – USB29&30 =Off),
                                                                                                                                                         64 – 95: AsgnL (=Off),
            2C    2     00 00 – Assignable Knob 7         0 – 1023              07 7F
                                                                                                                                                         AsgnR (=Off), USB1 –
                        07 7F   Destination Right Value
                                                                                                                                                         USB30 (USB9 –
            2E    2     00 00 – Assignable Knob 8         0 – 1023              00 00                                                                    USB30 =Off), 125: Off
                        07 7F   Destination Left Value
                                                                                                              0E    2     00 00 – A/D Part Dry Level     0 – 127                 00 7F
            30    2     00 00 – Assignable Knob 8         0 – 1023              04 00                                     00 7F
                        07 7F   Destination Mid Value
                                                                                                              10    2     00 10 – A/D Part Envelope      −24dB – 0dB – +24dB 00 40
            32    2     00 00 – Assignable Knob 8         0 – 1023              07 7F                                     00 70   Follower Gain
                        07 7F   Destination Right Value
                                                                                                              12    2     00 00 – A/D Part Envelope      1ms – 40ms              00 10
            34    2     00 00 – Super Knob LED            Off, Type 1, Type 2-1, 00 01                                    00 13   Follower Attack
                        00 2C Pattern                     Type 2-2, Type 3-1,
                                                                                                              14    2     00 00 – A/D Part Envelope      10ms – 680ms            00 07
                                                          Type 3-2, Type 4-1,
                                                                                                                          00 0F   Follower Release
                                                          Type 4-2, Type 5-1,
                                                          Type 5-2, Type 6,                                   16    2     00 00 – A/D Part 2-band EQ 1   Thru, LPF, HPF, Low     00 00
                                                          Type 7-1, Type 7-2,                                             00 05   Type                   Shelf Hi Shelf, Peak/
                                                          Type 8-1, Type 8-2,                                                                            Dip
                                                          Type 9, Type 10,                                    18    2     00 30 – A/D Part 2-band EQ 1   63.0 – 18.0k            00 30
                                                          Type 11, Type 1B,                                               01 74   Frequency
                                                          Type 2-1B, Type 2-
                                                          2B, Type 3-1B, Type                                 1A    2     00 28 – A/D Part 2-band EQ 1   −12.00dB – +12.00dB 00 40
                                                          3-2B, Type 4-1B,                                                00 58   Gain
                                                          Type 4-2B, Type 5-                                  1C    2     00 01 – A/D Part 2-band EQ 1   0.1 – 12.0              00 01
                                                          1B, Type 5-2B, Type                                             00 78   Q
                                                          6B, Type 7-1B, Type                                 1E    2     00 00 – A/D Part 2-band EQ 2   Thru, LPF, HPF, Low     00 00
                                                          7-2B, Type 8-1B,                                                00 05   Type                   Shelf Hi Shelf, Peak/
                                                          Type 8-2B, Type 9B,                                                                            Dip
                                                          Type 10B, Type 11B,
                                                          Rotary 1, Rotary 2,                                 20    2     00 30 – A/D Part 2-band EQ 2   63.0 – 18.0k            00 30
                                                          Rotary 3, Rotary 4,                                             01 74   Frequency
                                                          Rotary 5, Rotary 6,                                 22    2     00 28 – A/D Part 2-band EQ 2   −12.00dB – +12.00dB 00 40
                                                          Rotary 7, Rotary 8,                                             00 58   Gain
                                                          Rotary 9, Rotary 10
                                                                                                              24    2     00 01 – A/D Part 2-band EQ 2   0.1 – 12.0              00 01
            36    2     00 00 – Super Knob Motion Seq 0 – 127                   00 00                                     00 78   Q
                        00 7F   Random
                                                                                                              26    2     00 28 – A/D Part 2-band EQ     −12.00dB – +12.00dB 00 40
            38    2     00 00 – Number of Waypoints       0–6                   00 00                                     00 58   Output Level
                        00 06
                                                                                                              28    2     00 00 – A/D Part Motion Seq    0 – 127                 00 00
            3A    2     00 00 – Start X                   1 – 32                00 00                                     00 7F   Random
                        00 1F
                                                                                                     TOTAL SIZE = 42           2A
            3C    2     00 00 – Start Y                   1 – 32                00 00
                        00 1F
            3E    2     00 00 – End X                     1 – 32                00 1F
                        00 1F
            40    2     00 00 – End Y                     1 – 32                00 1F
                        00 1F
            42    2     00 00 – Waypoint 1 X              1 – 32                00 0F
                        00 1F
            44    2     00 00 – Waypoint 1 Y              1 – 32                00 07
                        00 1F



                                                                                                                                                                         MODX M Data List          235

                                                                                                                                                                                 MIDI Data Table




                         Data                                                                                                Range                                                Default
                                                                             Default                   Address        Size             Parameter Name          Description                    Notes
                        Range                                                                                                (HEX)                                                 (HEX)
                                                                              MSB/
  Address        Size   MSB/       Parameter Name           Description                  Notes
                                                                              LSB                    06 00 21 00       -             AN-X Smart Morph     File Dump of AN-X
                         LSB                                                 (HEX)                                                   PNG Data             Smart Morph PNG
                        (HEX)
                                                                                                                                                          Data
06 00 0F 00       2     00 00 – Digital Part Input    L Mono, R Mono, L+R   00 03
                        00 03   Mode                  Mono, Stereo
            02    2     00 00 – Digital Part Volume   0 – 127               00 64
                                                                                                                              Data
                        00 7F                                                                                                                                                     Default
                                                                                                                             Range                                                 MSB/
            04    2     00 01 – Digital Part Pan      L63 – C – R63         00 40                      Address        Size   MSB/        Parameter Name          Description                  Notes
                                                                                                                                                                                    LSB
                        00 7F                                                                                                 LSB                                                  (HEX)
                                                                                                                             (HEX)
            06    2     00 00 – Digital Part Reverb   0 – 127               00 00
                        00 7F   Send                                                                 06 01 0m 00       2     00 00 – Super Knob Motion Seq 0 – 127                00 7F
                                                                                                                             00 7F   Amplitude
            08    2     00 00 – Digital Part Variation 0 – 127              00 00
                        00 7F   Send                                                                             02    2     00 00 – Super Knob Motion Seq 0 – 127                00 00
                                                                                                                             00 7F   Smoothness
            0A    2     00 00 – Digital Part Dry      0 – 127               00 7F
                        00 7F   Level                                                                            04    2     00 00 – Super Knob Motion Seq 1 – 16                 00 0F
                                                                                                                             00 0F   Length
            0C    2     00 00 – Digital Part Output   0: MainL&R,            00 00
                        00 5F, Select                 8: AsgnL&R (=Off),                                         06    2     00 00 – Super Knob Motion Seq Unipolar, Bipolar      00 00
                        00 7D                         9 – 23: USB1&2 –                                                       00 01   Polarity
                                                      USB29&30 (USB9&10                                          08    2     00 01 – Motion Seq Grid         60, 80, 120, 160,    00 03
                                                      – USB29&30 =Off),                                                      00 07                           240, 320, 480
                                                      64 – 95: AsgnL (=Off),
                                                                                                                 0A    2     00 00 – Super Knob Motion Seq 1 – 16                 00 00     This is
                                                      AsgnR (=Off), USB1 –
                                                                                                                             00 0F   Loop Start                                             not
                                                      USB30 (USB9 –
                                                                                                                                                                                            available
                                                      USB30 =Off), 125: Off
                                                                                                                                                                                            when
   TOTAL SIZE = 14           0E (HEX)                                                                                                                                                       Loop is
                                                                                                                                                                                            set to Off.
                                                                                                                                                                                            Loop
                                                                                                                                                                                            Start is
                        Range                                                Default
  Address        Size              Parameter Name           Description                  Notes                                                                                              less than
                        (HEX)                                                (HEX)
                                                                                                                                                                                            or equal
06 00 10 00       -              FM-X Smart Morph     File Dump of FM-X                                                                                                                     to
                                 Data                 Smart Morph Data                                                                                                                      Length.
                                                                                                                 0C    2     00 00   reserved                                     00 00
                                                                                                                 0E    2     00 00 – Super Knob Motion Seq 0 – 127                00 40
                        Range                                                Default                                         00 7F   Step 1 Value
  Address        Size              Parameter Name           Description                  Notes
                        (HEX)                                                (HEX)
                                                                                                                 10    2     00 00 – Super Knob Motion Seq 0 – 127                00 40
06 00 11 00       -              FM-X Smart Morph     File Dump of FM-X                                                      00 7F   Step 2 Value
                                 PNG Data             Smart Morph PNG
                                                                                                                 12    2     00 00 – Super Knob Motion Seq 0 – 127                00 40
                                                      Data
                                                                                                                             00 7F   Step 3 Value
                                                                                                                 14    2     00 00 – Super Knob Motion Seq 0 – 127                00 40
                                                                                                                             00 7F   Step 4 Value
                         Data                                                                                    16    2     00 00 – Super Knob Motion Seq 0 – 127                00 40
                                                                             Default
                        Range                                                 MSB/                                           00 7F   Step 5 Value
  Address        Size   MSB/        Parameter Name           Description                 Notes
                                                                              LSB
                         LSB                                                                                     18    2     00 00 – Super Knob Motion Seq 0 – 127                00 40
                                                                             (HEX)
                        (HEX)                                                                                                00 7F   Step 6 Value
06 00 12 00       2     00 00 – Super Knob Motion        Off, Tempo, Beat   00 00                                1A    2     00 00 – Super Knob Motion Seq 0 – 127                00 40
                        00 02   Seq Sync                                                                                     00 7F   Step 7 Value
            02    2     00 00 – Super Knob Motion        0 – 127            00 3F      This is                   1C    2     00 00 – Super Knob Motion Seq 0 – 127                00 40
                        00 7F   Seq Speed                                              available                             00 7F   Step 8 Value
                                                                                       only                      1E    2     00 00 – Super Knob Motion Seq 0 – 127                00 40
                                                                                       when                                  00 7F   Step 9 Value
                                                                                       Sync is
                                                                                       set to Off.               20    2     00 00 – Super Knob Motion Seq 0 – 127                00 40
                                                                                                                             00 7F   Step 10 Value
            04    2     00 00 – Super Knob Motion        50%, 66%, 75%,    00 03       This is
                        00 11   Seq Unit Multiply        100%, 133%, 150%,             not                       22    2     00 00 – Super Knob Motion Seq 0 – 127                00 40
                                                         200%, 266%, 300%,             available                             00 7F   Step 11 Value
                                                         400%, 600%, 800%,             when                      24    2     00 00 – Super Knob Motion Seq 0 – 127                00 40
                                                         1200%, 1600%,                 Sync is                               00 7F   Step 12 Value
                                                         2400%, 3200%,                 set to Off.
                                                                                                                 26    2     00 00 – Super Knob Motion Seq 0 – 127                00 40
                                                         6400%, Common
                                                                                                                             00 7F   Step 13 Value
            06    2     00 00 – Super Knob Motion        Off, Each-On,      00 00      This is
                                                                                                                 28    2     00 00 – Super Knob Motion Seq 0 – 127                00 40
                        00 02   Seq Key On Reset         1st-On                        not
                                                                                                                             00 7F   Step 14 Value
                                                                                       available
                                                                                       when                      2A    2     00 00 – Super Knob Motion Seq 0 – 127                00 40
                                                                                       Sync is                               00 7F   Step 15 Value
                                                                                       set to                    2C    2     00 00 – Super Knob Motion Seq 0 – 127                00 40
                                                                                       Arp.                                  00 7F   Step 16 Value
            08    2     00 01 – Super Knob Motion      1 – 127              00 01                                2E    2     00 00 – Super Knob Motion Seq A, B, Reverse A,       00 00
                        00 7F   Seq Velocity Limit Low                                                                       00 03   Step 1 Type           Reverse B
            0A    2     00 01 – Super Knob Motion        1 – 127            00 7F                                30    2     00 00 – Super Knob Motion Seq A, B, Reverse A,       00 00
                        00 7F   Seq Velocity Limit                                                                           00 03   Step 2 Type           Reverse B
                                High
                                                                                                                 32    2     00 00 – Super Knob Motion Seq A, B, Reverse A,       00 00
            0C    2     00 00 – Super Knob Motion        0 – 127            00 00                                            00 03   Step 3 Type           Reverse B
                        00 7F   Seq Lane Key On
                                Delay Time Length                                                                34    2     00 00 – Super Knob Motion Seq A, B, Reverse A,       00 00
                                                                                                                             00 03   Step 4 Type           Reverse B
            0E    2     00 00 – Super Knob Motion        0 – 32             00 00
                        00 20   Seq Lane Key On                                                                  36    2     00 00 – Super Knob Motion Seq A, B, Reverse A,       00 00
                                Delay Step Length                                                                            00 03   Step 5 Type           Reverse B

            10    2     00 00 – Super Knob Motion        0 – 127            00 00                                38    2     00 00 – Super Knob Motion Seq A, B, Reverse A,       00 00
                        00 7F   Seq Lane Fade In                                                                             00 03   Step 6 Type           Reverse B
                                Time Length                                                                      3A    2     00 00 – Super Knob Motion Seq A, B, Reverse A,       00 00
            12    2     00 00 – Super Knob Motion        0 – 32             00 00                                            00 03   Step 7 Type           Reverse B
                        00 20   Seq Lane Fade In                                                                 3C    2     00 00 – Super Knob Motion Seq A, B, Reverse A,       00 00
                                Step Length                                                                                  00 03   Step 8 Type           Reverse B

   TOTAL SIZE = 20           14 (HEX)                                                                            3E    2     00 00 – Super Knob Motion Seq A, B, Reverse A,       00 00
                                                                                                                             00 03   Step 9 Type           Reverse B
                                                                                                                 40    2     00 00 – Super Knob Motion Seq A, B, Reverse A,       00 00
                                                                                                                             00 03   Step 10 Type          Reverse B
                        Range                                                Default
  Address        Size              Parameter Name           Description                  Notes
                        (HEX)                                                (HEX)                               42    2     00 00 – Super Knob Motion Seq A, B, Reverse A,       00 00
                                                                                                                             00 03   Step 11 Type          Reverse B
06 00 20 00       -              AN-X Smart Morph     File Dump of AN-X
                                 Data                 Smart Morph Data                                           44    2     00 00 – Super Knob Motion Seq A, B, Reverse A,       00 00
                                                                                                                             00 03   Step 12 Type          Reverse B
                                                                                                                 46    2     00 00 – Super Knob Motion Seq A, B, Reverse A,       00 00
                                                                                                                             00 03   Step 13 Type          Reverse B




                                                                                                                                                                               MODX M Data List           236

                                                                                                                                                                                 MIDI Data Table




                         Data                                                                                                Data
                                                                               Default                                                                                              Default
                        Range                                                                                               Range
                                                                                MSB/                                                                                                 MSB/
  Address        Size   MSB/        Parameter Name          Description                    Notes      Address        Size   MSB/          Parameter Name           Description                Notes
                                                                                LSB                                                                                                  LSB
                         LSB                                                                                                 LSB
                                                                               (HEX)                                                                                                (HEX)
                        (HEX)                                                                                               (HEX)
            48    2     00 00 – Super Knob Motion Seq A, B, Reverse A,     00 00                    06 03 0c 00       2     00 00 – Scene Arpeggio Select      1–8                  00 00
                        00 03   Step 14 Type          Reverse B                                                             00 07
            4A    2     00 00 – Super Knob Motion Seq A, B, Reverse A,     00 00                                02    2     00 00 – Scene Motion Seq Select    1–8                  00 00
                        00 03   Step 15 Type          Reverse B                                                             00 07
            4C    2     00 00 – Super Knob Motion Seq A, B, Reverse A,     00 00                                04    2     00 00 – Scene Super Knob Value     0 – 1023             04 00
                        00 03   Step 16 Type          Reverse B                                                             07 7F
            4E    2     00 00 – Super Knob Motion Seq 0 = Preset, 1 =     00 00                                 06    2     00 00     reserved                                      00 00
                        00 19   Step Curve A Bank     User, 2 = Library1,                                       08    2     00 01 – Pan                        L63 – C – R63        00 40
                                                      – 17 = Library16, –                                                   00 7F
                                                      25 = Library24
                                                                                                                0A    2     00 00 – Reverb Return              0 – 127              00 40
            50    2     00 00 – Super Knob Motion Seq 0 – 31 (0 – 17 when 00 00                                             00 7F
                        00 1F   Step Curve A Type     Bank is set to
                                                      Preset)                                                   0C    2     00 00 – Variation Return           0 – 127              00 60
                                                                                                                            00 7F
            52    2     00 00 – Super Knob Motion Seq 0 – 127              00 05
                        00 7F   Step Curve A                                                                    0E    2     00 00 – Filter Cutoff Frequency    −64 – +63            00 40
                                Parameter 1                                                                                 00 7F
            54    2     00 00 – Super Knob Motion Seq 0 – 127              00 00                                10    2     00 00 – Filter Resonance/Width     −64 – +63            00 40
                        00 7F   Step Curve A                                                                                00 7F
                                Parameter 2                                                                     12    2     00 00 – FEG Depth                  −64 – +63            00 40
            56    2     00 00 – Super Knob Motion Seq Off, On              00 01                                            00 7F
                        00 01   Step Curve A Shape                                                              14    2     00 00 – AEG Attack Time            −64 – +63            00 40
                                Control SW1                                                                                 00 7F
            58    2     00 00 – Super Knob Motion Seq Off, On              00 00                                16    2     00 00 – AEG Decay Time             −64 – +63            00 40
                        00 01   Step Curve A Shape                                                                          00 7F
```

#### Performance Part

```text
                                Control SW2
                                                                                                                18    2     00 00 – AEG Sustain Level          −64 – +63            00 40
            5A    2     00 00 – Super Knob Motion Seq 0 = Preset, 1 =     00 00                                             00 7F
                        00 19   Step Curve B Bank     User, 2 = Library1,
                                                                                                                1A    2     00 00 – AEG Release Time           −64 – +63            00 40
                                                      – 17= Library16, –
                                                                                                                            00 7F
                                                      25=Library24
                                                                                                                1C    2     00 08 – Swing                      −120 – 0 – +120      01 00
            5C    2     00 00 – Super Knob Motion Seq 0 – 31 (0 – 17 when 00 00
                                                                                                                            01 78
                        00 1F   Step Curve B Type     Bank is set to
                                                      Preset)                                                   1E    2     00 00 – Unit Multiply              50%, 66%, 75%,       00 03
                                                                                                                            00 09                              100%, 133%,
            5E    2     00 00 – Super Knob Motion Seq 0 – 127              00 05
                                                                                                                                                               150%, 200%,
                        00 7F   Step Curve B
                                                                                                                                                               266%, 300%,
                                Parameter 1
                                                                                                                                                               400%
            60    2     00 00 – Super Knob Motion Seq 0 – 127              00 00
                                                                                                                20    2     00 1C – Arpeggio Gate Time Rate    −100 – 0 – +100      01 00
                        00 7F   Step Curve B
                                                                                                                            01 64   Offset
                                Parameter 2
                                                                                                                22    2     00 1C – Arpeggio Velocity Rate     −100 – 0 – +100      01 00
            62    2     00 00 – Super Knob Motion Seq Off, On              00 01
                                                                                                                            01 64   Offset
                        00 01   Step Curve B Shape
                                Control SW1                                                                     24    2     00 01 – Motion Seq Amplitude       −127 – +127          01 00
                                                                                                                            01 7F   Performance Offset
            64    2     00 00 – Super Knob Motion Seq Off, On              00 00
                        00 01   Step Curve B Shape                                                              26    2     00 0E – Motion Seq Pulse Shape     −100, −98, – 0, –    00 40
                                Control SW2                                                                                 00 72   Performance Offset         +98, +100
   TOTAL SIZE = 102     66 (HEX)                                                                                28    2     00 01 – Motion Seq Smoothness      −127 – +127          01 00
   m = motionSeq number                                                                                                     01 7F   Performance Offset
       0–7              MotionSeq 1 – 8                                                                         2A    2     00 01 – Motion Seq Random          −127 – +127          01 00
                                                                                                                            01 7F   Performance Offset
                                                                                                       TOTAL SIZE = 44           2C (HEX)
                        Range                                                    Default               c = scene number
  Address        Size                      Parameter Name        Description                Notes
                        (HEX)                                                     (HEX)                    0–7                   Scene 1 – 8
06 02 0c 00       1     00 – 01 Scene Arpeggio Master Switch     Off, On        00
            01    1     00 – 01 Scene Motion Seq Master Switch Off, On           00
                                                                                                                              Range                                                 Default
            02    1     00 – 01 Scene Arpeggio Memorize          Off, On        00                    Address        Size                   Parameter Name        Description                 Notes
                                                                                                                              (HEX)                                                 (HEX)
                                Switch
                                                                                                    06 04 0k 00       1     00, 20 – 7E Assignable Knob       0, 32 – 126 (ASCII) Assign
            03    1     00 – 01 Scene Motion Seq Memorize        Off, On        00                                                      Name 1                                    1-8
                                Switch
                                                                                                                01    1     00, 20 – 7E Assignable Knob       0, 32 – 126 (ASCII) (same
            04    1     00 – 01 Scene Super Knob Memorize        Off, On        00                                                      Name 2                                    as the
                                Switch                                                                                                                                            knob
                                                                                                                02    1     00, 20 – 7E Assignable Knob       0, 32 – 126 (ASCII) number)
            05    1     00 – 01 Scene Mixing Memorize Switch     Off, On        00                                                      Name 3
            06    1     00 – 01 Scene AEG Memorize Switch        Off, On        00                              03    1     00, 20 – 7E Assignable Knob       0, 32 – 126 (ASCII)
            07    1     00 – 01 Scene Arp/MS FX Memorize         Off, On        00                                                      Name 4
                                Switch                                                                          04    1     00, 20 – 7E Assignable Knob       0 ,32 – 126 (ASCII)
            08    1     00 – 01 Scene Super Knob Link            Off, On        00                                                      Name 5
                                Memorize Switch                                                                 05    1     00, 20 – 7E Assignable Knob       0, 32 – 126 (ASCII)
            09    1     00 – 01 Scene Super Knob Link Switch1    Off, On        01                                                      Name 6
            0A    1     00 – 01 Scene Super Knob Link Switch2    Off, On        01                              06    1     00, 20 – 7E Assignable Knob       0, 32 – 126 (ASCII)
            0B    1     00 – 01 Scene Super Knob Link Switch3    Off, On        01                                                      Name 7

            0C    1     00 – 01 Scene Super Knob Link Switch4    Off, On        01                              07    1     00, 20 – 7E Assignable Knob       0, 32 – 126 (ASCII)
                                                                                                                                        Name 8
            0D    1     00 – 01 Scene Super Knob Link Switch5    Off, On        01
                                                                                                                08    1     00, 20 – 7E Assignable Knob       0, 32 – 126 (ASCII)
            0E    1     00 – 01 Scene Super Knob Link Switch6    Off, On        01                                                      Name 9
            0F    1     00 – 01 Scene Super Knob Link Switch7    Off, On        01                              09    1     00, 20 – 7E Assignable Knob       0, 32 – 126 (ASCII)
            10    1     00 – 01 Scene Super Knob Link Switch8    Off, On        01                                                      Name 10
            11    1     00 – 01 Scene Keyboard Control Switch    Off, On        00                              0A    1     00, 20 – 7E Assignable Knob       0, 32 – 126 (ASCII)
                                Memorize Switch                                                                                         Name 11
            12    1     00 – 01 Scene Note Range Memorize        Off, On        00                              0B    1     00, 20 – 7E Assignable Knob       0, 32 – 126 (ASCII)
                                Switch                                                                                                  Name 12

   TOTAL SIZE = 19           13 (HEX)                                                                           0C    1     00, 20 – 7E Assignable Knob       0, 32 – 126 (ASCII)
                                                                                                                                        Name 13
   c = scene number
       0–7                   Scene 1 – 8                                                                        0D    1     00, 20 – 7E Assignable Knob       0, 32 – 126 (ASCII)
                                                                                                                                        Name 14
                                                                                                                0E    1     00, 20 – 7E Assignable Knob       0, 32 – 126 (ASCII)
                                                                                                                                        Name 15
                                                                                                                0F    1     00, 20 – 7E Assignable Knob       0, 32 – 126 (ASCII)
                                                                                                                                        Name 16
                                                                                                       TOTAL SIZE = 16           10 (HEX)
                                                                                                       k = knob number
                                                                                                           0–7                   Knob 1 – 8



                                                                                                                                                                             MODX M Data List         237

                                                                                                                                                                                  MIDI Data Table




                         Data                                                                                                    Data
                                                                                Default                                                                                             Default
                        Range                                                                                                   Range
                                                                                 MSB/                                                                                                MSB/
  Address        Size   MSB/       Parameter Name            Description                    Notes         Address        Size   MSB/         Parameter Name         Description                 Notes
                                                                                 LSB                                                                                                  LSB
                         LSB                                                                                                     LSB
                                                                                (HEX)                                                                                                (HEX)
                        (HEX)                                                                                                   (HEX)
06 05 bb 00       2     00 00 – Controller Set         Off, On                  00 00                               12    2     00 00 – AD Part Motion Seq Lane   0 – 32           00 00
                        00 01   Switch                                                                                          00 20   Fade In Step Length
            02    2     00 08 – Controller Set         8 – 15, 18 – 39 (Refer 00 08                        TOTAL SIZE = 20           14 (HEX)
                        00 0F, Source                  to Controller Box
                                                                                                           L = lane number
                        00 12 –                        Source of Control List)
                                                                                                                0–3                  Lane 1 – 4
                        00 27
            04    2     00 01 – Controller Set         1 – 393 (Refer to        00 01
                        02 76   Destination            Controller Box
                                                       Destination of Control                                                    Data                                               Default
                                                       List)                                                                    Range                                                MSB/
                                                                                                          Address        Size   MSB/         Parameter Name         Description                 Notes
            06    2     00 00 – Controller Set Curve 0 = Preset, 1 = User, 2 00 00                                                                                                    LSB
                                                                                                                                 LSB                                                 (HEX)
                        00 19   Bank                 = Library1, – 17=                                                          (HEX)
                                                     Library16, –
                                                                                                        06 08 Lm 00       2     00 00 – AD Part Motion Seq        0 – 127          00 40
                                                     25=Library24
                                                                                                                                00 7F   Amplitude
            08    2     00 00 – Controller Set Curve 0 – 31 (0 – 17 when        00 00
                                                                                                                    02    2     00 00 – AD Part Motion Seq        0 – 127          00 00
                        00 1F   Type                 Bank is set to Preset)
                                                                                                                                00 7F   Smoothness
            0A    2     00 00 – Controller Set Curve 0 – 127                    00 05     Fixed to
                                                                                                                    04    2     00 00 – AD Part Motion Seq        1 – 16           00 0F
                        00 7F   Parameter 1                                               “0”
                                                                                                                                00 0F   Length
                                                                                          except
                                                                                          when                      06    2     00 00 – AD Part Motion Seq        Unipolar, Bipolar 00 00
                                                                                          Bank is                               00 01   Polarity
                                                                                          set to                    08    2     00 01 – Motion Seq Grid           60, 80, 120, 160, 00 03
                                                                                          Preset                                00 07                             240, 320, 480
            0C    2     00 00 – Controller Set Curve 0 – 127                    00 00     Fixed to                  0A    2     00 00 – Lane Motion Seq Loop      1 – 16           00 00      This is
                        00 7F   Parameter 2                                               “0”                                   00 0F   Start                                                 not
                                                                                          except                                                                                              available
                                                                                          when                                                                                                when
                                                                                          Bank is                                                                                             Loop is
                                                                                          set to                                                                                              set to Off.
                                                                                          Preset                                                                                              Loop
            0E    2     00 00 – Controller Set         Unipolar, Bipolar        00 00                                                                                                         Start is
                        00 01   Polarity                                                                                                                                                      less than
                                                                                                                                                                                              or equal
            10    2     00 00 – Controller Set Ratio   −128 – +127              01 40
                                                                                                                                                                                              to
                        01 7F
                                                                                                                                                                                              Length.
   TOTAL SIZE = 18           12 (HEX)                                                                               0C    2     00 00   reserved                                   00 00
   bb = box number                                                                                                  0E    2     00 00 – AD Part Motion Seq Step   0 – 127          00 40
        0 – 31               Box 1 – 32                                                                                         00 7F   1 Value
                                                                                                                    10    2     00 00 – AD Part Motion Seq Step   0 – 127          00 40
                                                                                                                                00 7F   2 Value
                        Range                                                     Default
  Address        Size               Parameter Name               Description                 Notes                  12    2     00 00 – AD Part Motion Seq Step   0 – 127          00 40
                        (HEX)                                                      (HEX)
                                                                                                                                00 7F   3 Value
06 06 L0 00       1     00 – 01 AD Part Motion Seq       Off, On                  00
                                                                                                                    14    2     00 00 – AD Part Motion Seq Step   0 – 127          00 40
                                Lane Switch
                                                                                                                                00 7F   4 Value
            01    1     00 – 01 AD Part Motion Seq       Off, On                  01
                                                                                                                    16    2     00 00 – AD Part Motion Seq Step   0 – 127          00 40
                                Lane FX Receive
                                                                                                                                00 7F   5 Value
            02    1     00 – 01 AD Part Motion Seq       Off, On                  00
                                                                                                                    18    2     00 00 – AD Part Motion Seq Step   0 – 127          00 40
                                Lane Trigger Receive
                                                                                                                                00 7F   6 Value
            03    1     00 – 01 AD Part Motion Seq       Off, On                  01
                                                                                                                    1A    2     00 00 – AD Part Motion Seq Step   0 – 127          00 40
                                Lane Loop
                                                                                                                                00 7F   7 Value
   TOTAL SIZE = 4            04 (HEX)                                                                               1C    2     00 00 – AD Part Motion Seq Step   0 – 127          00 40
   L = lane number                                                                                                              00 7F   8 Value
        0–3                  Lane 1 – 4                                                                             1E    2     00 00 – AD Part Motion Seq Step   0 – 127          00 40
                                                                                                                                00 7F   9 Value
                                                                                                                    20    2     00 00 – AD Part Motion Seq Step   0 – 127          00 40
                         Data                                                                                                   00 7F   10 Value
                                                                                Default
                        Range                                                    MSB/                               22    2     00 00 – AD Part Motion Seq Step   0 – 127          00 40
  Address        Size   MSB/          Parameter Name             Description                Notes
                                                                                 LSB                                            00 7F   11 Value
                         LSB                                                    (HEX)
                        (HEX)                                                                                       24    2     00 00 – AD Part Motion Seq Step   0 – 127          00 40
06 07 L0 00       2     00 00 – AD Part Motion Seq Lane     Off, Tempo,         00 00     Lane 1 is                             00 7F   12 Value
                        00 03   Sync                        Beat, Lane1                   not                       26    2     00 00 – AD Part Motion Seq Step   0 – 127          00 40
                                                                                          available                             00 7F   13 Value
                                                                                          for Lane
                                                                                                                    28    2     00 00 – AD Part Motion Seq Step   0 – 127          00 40
                                                                                          1.
                                                                                                                                00 7F   14 Value
            02    2     00 00 – AD Part Motion Seq Lane     0 – 127             00 3F     This is
                                                                                                                    2A    2     00 00 – AD Part Motion Seq Step   0 – 127          00 40
                        00 7F   Speed                                                     available
                                                                                                                                00 7F   15 Value
                                                                                          only
                                                                                          when                      2C    2     00 00 – AD Part Motion Seq Step   0 – 127          00 40
                                                                                          Sync is                               00 7F   16 Value
                                                                                          set to Off.               2E    2     00 00 – AD Part Motion Seq Step   A, B, Reverse A, 00 00
            04    2     00 00 – AD Part Motion Seq Lane     50%, 66%, 75%, 00 03          This is                               00 03   1 Type                    Reverse B
                        00 11   Unit                        100%, 133%,                   not                       30    2     00 00 – AD Part Motion Seq Step   A, B, Reverse A, 00 00
                                                            150%, 200%,                   available                             00 03   2 Type                    Reverse B
                                                            266%, 300%,                   when
                                                            400%, 600%,                   Sync is                   32    2     00 00 – AD Part Motion Seq Step   A, B, Reverse A, 00 00
                                                            800%, 1200%,                  set to Off.                           00 03   3 Type                    Reverse B
                                                            1600%, 2400%,                                           34    2     00 00 – AD Part Motion Seq Step   A, B, Reverse A, 00 00
                                                            3200%, 6400%,                                                       00 03   4 Type                    Reverse B
                                                            Common                                                  36    2     00 00 – AD Part Motion Seq Step   A, B, Reverse A, 00 00
            06    2     00 00 – AD Part Motion Seq Lane     Off, Each-On,       00 00                                           00 03   5 Type                    Reverse B
                        00 02   Key On Reset                1st-On                                                  38    2     00 00 – AD Part Motion Seq Step   A, B, Reverse A, 00 00
            08    2     00 01 – AD Part Motion Seq Lane     1 – 127             00 01                                           00 03   6 Type                    Reverse B
                        00 7F   Velocity Limit Low                                                                  3A    2     00 00 – AD Part Motion Seq Step   A, B, Reverse A, 00 00
            0A    2     00 01 – AD Part Motion Seq Lane     1 – 127             00 7F                                           00 03   7 Type                    Reverse B
                        00 7F   Velocity Limit High                                                                 3C    2     00 00 – AD Part Motion Seq Step   A, B, Reverse A, 00 00
            0C    2     00 00 – AD Part Motion Seq Lane     0 – 127             00 00                                           00 03   8 Type                    Reverse B
                        00 7F   Key On Delay Time                                                                   3E    2     00 00 – AD Part Motion Seq Step   A, B, Reverse A, 00 00
                                Length                                                                                          00 03   9 Type                    Reverse B
            0E    2     00 00 – AD Part Motion Seq Lane     0 – 32              00 00                               40    2     00 00 – AD Part Motion Seq Step   A, B, Reverse A, 00 00
                        00 20   Key On Delay Step                                                                               00 03   10 Type                   Reverse B
                                Length
                                                                                                                    42    2     00 00 – AD Part Motion Seq Step   A, B, Reverse A, 00 00
            10    2     00 00 – AD Part Motion Seq Lane     0 – 127             00 00                                           00 03   11 Type                   Reverse B
                        00 7F   Fade In Time Length



                                                                                                                                                                              MODX M Data List              238

                                                                                                                                                                                MIDI Data Table



                                                                                              MIDI PARAMETER CHANGE TABLE
                                                                                              (PERFORMANCE PART)        Group Number =7F 1C, Model ID = 0D

                         Data                                                                                            Range                                                    Default
                                                                            Default              Address        Size                   Parameter Name          Description                      Notes
                        Range                                                                                            (HEX)                                                     (HEX)
                                                                             MSB/
  Address        Size   MSB/         Parameter Name         Description               Notes
                                                                             LSB              1p 00 00 00        1     00, 20 – 7E Part Name 1             0, 32 – 126 (ASCII) Initialized
                         LSB                                                (HEX)
                        (HEX)                                                                              01    1     00, 20 – 7E Part Name 2             0, 32 – 126 (ASCII) Part
            44    2     00 00 – AD Part Motion Seq Step   A, B, Reverse A, 00 00                           02    1     00, 20 – 7E Part Name 3             0, 32 – 126 (ASCII)
                        00 03   12 Type                   Reverse B                                        03    1     00, 20 – 7E Part Name 4             0, 32 – 126 (ASCII)
            46    2     00 00 – AD Part Motion Seq Step   A, B, Reverse A, 00 00                           04    1     00, 20 – 7E Part Name 5             0, 32 – 126 (ASCII)
                        00 03   13 Type                   Reverse B
                                                                                                           05    1     00, 20 – 7E Part Name 6             0, 32 – 126 (ASCII)
            48    2     00 00 – AD Part Motion Seq Step   A, B, Reverse A, 00 00
                        00 03   14 Type                   Reverse B                                        06    1     00, 20 – 7E Part Name 7             0, 32 – 126 (ASCII)
            4A    2     00 00 – AD Part Motion Seq Step   A, B, Reverse A, 00 00                           07    1     00, 20 – 7E Part Name 8             0, 32 – 126 (ASCII)
                        00 03   15 Type                   Reverse B                                        08    1     00, 20 – 7E Part Name 9             0, 32 – 126 (ASCII)
            4C    2     00 00 – AD Part Motion Seq Step   A, B, Reverse A, 00 00                           09    1     00, 20 – 7E Part Name 10            0, 32 – 126 (ASCII)
                        00 03   16 Type                   Reverse B
                                                                                                           0A    1     00, 20 – 7E Part Name 11            0, 32 – 126 (ASCII)
            4E    2     00 00 – AD Part Motion Seq Step   0 = Preset, 1 =   00 00
                                                                                                           0B    1     00, 20 – 7E Part Name 12            0, 32 – 126 (ASCII)
                        00 19   Curve A Bank              User, 2 =
                                                          Library1, – 17=                                  0C    1     00, 20 – 7E Part Name 13            0, 32 – 126 (ASCII)
                                                          Library16, –                                     0D    1     00, 20 – 7E Part Name 14            0, 32 – 126 (ASCII)
                                                          25=Library24
                                                                                                           0E    1     00, 20 – 7E Part Name 15            0, 32 – 126 (ASCII)
            50    2     00 00 – AD Part Motion Seq Step   0 – 31 (0 – 17   00 00
                        00 1F   Curve A Type              when Bank is set                                 0F    1     00, 20 – 7E Part Name 16            0, 32 – 126 (ASCII)
                                                          to Preset)                                       10    1     00, 20 – 7E Part Name 17            0, 32 – 126 (ASCII)
            52    2     00 00 – AD Part Motion Seq Step   0 – 127           00 05                          11    1     00, 20 – 7E Part Name 18            0, 32 – 126 (ASCII)
                        00 7F   Curve A Parameter 1
                                                                                                           12    1     00, 20 – 7E Part Name 19            0, 32 – 126 (ASCII)
            54    2     00 00 – AD Part Motion Seq Step   0 – 127           00 00
                                                                                                           13    1     00, 20 – 7E Part Name 20            0, 32 – 126 (ASCII)
                        00 7F   Curve A Parameter 2
                                                                                                 TOTAL SIZE = 20            14 (HEX)
            56    2     00 00 – AD Part Motion Seq Step   Off, On           00 01
                        00 01   Curve A Shape Control                                            p = Part number
                                SW1                                                                  0–F                    Part 1 – 16 (Normal, Drum, FM-X, AN-X)
            58    2     00 00 – AD Part Motion Seq Step   Off, On           00 00
                        00 01   Curve A Shape Control
                                SW2                                                                                    Range                                                     Default
                                                                                                 Address        Size                    Parameter Name            Description                 Notes
            5A    2     00 00 – AD Part Motion Seq Step   0 = Preset, 1 =   00 00                                      (HEX)                                                      (HEX)
                        00 19   Curve B Bank              User, 2 =                           1p 00 01 00        1     00 – 01 Part Switch                        Off, On        01
                                                          Library1, – 17=
                                                                                                           01    1     00 – 01 Part Mode                          Internal,      00
                                                          Library16, –
                                                                                                                                                                  External
                                                          25=Library24
                                                                                                           02    1     00 – 01 Keyboard Control Switch            Off, On        01          Fixed to
            5C    2     00 00 – AD Part Motion Seq Step   0 – 31 (0 – 17   00 00
                                                                                                                                                                                             “Off” for
                        00 1F   Curve B Type              when Bank is set
                                                                                                                                                                                             Part 9 or
                                                          to Preset)
                                                                                                                                                                                             later.
            5E    2     00 00 – AD Part Motion Seq Step   0 – 127           00 05
                                                                                                           03    1     00 – 01 Mute Switch                        Off, On        00
                        00 7F   Curve B Parameter 1
                                                                                                           04    1     00 – 01 Insertion FX A Switch              Off, On        01
            60    2     00 00 – AD Part Motion Seq Step   0 – 127           00 00
                        00 7F   Curve B Parameter 2                                                        05    1     00 – 01 Insertion FX B Switch              Off, On        01
            62    2     00 00 – AD Part Motion Seq Step   Off, On           00 01                          06    1     00 – 01 Element Pan Switch                 Off, On        01
                        00 01   Curve B Shape Control                                                      07    1     00 – 01 Motion Seq Part Switch             Off, On        01
                                SW1
                                                                                                           08    1     00 – 01 Key Assign Mode                    Single, Multi 01           Not
            64    2     00 00 – AD Part Motion Seq Step   Off, On           00 00                                                                                                            available
                        00 01   Curve B Shape Control                                                                                                                                        for Drum
                                SW2                                                                                                                                                          Part
   TOTAL SIZE = 102          66 (HEX)                                                                      09    1     00 – 01 Mono/Poly Mode                     Mono, Poly     01          Not
   L = lane number                                                                                                                                                                           available
        0–3                  Lane 1 – 4                                                                                                                                                      for Drum
                                                                                                                                                                                             Part
   m = motionSeq number
       0–7              MotionSeq 1 – 8                                                                    0A    1     00 – 01 Portamento Switch                  Off, On        01          Not
                                                                                                                                                                                             available
                                                                                                                                                                                             for Drum
                                                                                                                                                                                             Part
                        Range                                               Default
  Address        Size                Parameter Name         Description               Notes                0B    1     00 – 01 Receive Pitch Bend                 Off, On        01
                        (HEX)                                               (HEX)
                                                                                                           0C    1     00 – 01 Receive After Touch                Off, On        01
06 09 00 00       2     00 – 01 Motion Control Flag       Off, On           00
                                                                                                           0D    1     00 – 01 Receive PAT                        Off, On        01
            02    2             Reserved
                                                                                                           0E    1     00 – 01 Receive Program Change             Off, On        01
            04    2             Reserved
                                                                                                           0F    1     00 – 01 Receive Bank Select                Off, On        01
            06    2             Reserved
                                                                                                           10    1     00 – 01 Receive Control Change             Off, On        01
   TOTAL SIZE = 8            08 (HEX)
                                                                                                           11    1     00 – 01 Receive Assignable Knob 1          Off, On        01
                                                                                                           12    1     00 – 01 Receive Assignable Knob 2          Off, On        01
                                                                                                           13    1     00 – 01 Receive Assignable Knob 3          Off, On        01
                                                                                                           14    1     00 – 01 Receive Assignable Knob 4          Off, On        01
                                                                                                           15    1     00 – 01 Receive Assignable Knob 5          Off, On        01
                                                                                                           16    1     00 – 01 Receive Assignable Knob 6          Off, On        01
                                                                                                           17    1     00 – 01 Receive Assignable Knob 7          Off, On        01
                                                                                                           18    1     00 – 01 Receive Assignable Knob 8          Off, On        01
                                                                                                           19    1     00 – 01 Receive Foot Controller 1          Off, On        01
                                                                                                           1A    1     00 – 01 Receive Foot Controller 2          Off, On        01
                                                                                                           1B    1     00 – 01 Receive Modulation Wheel           Off, On        01
                                                                                                           1C    1     00 – 01 Receive Sustain / Sostenuto        Off, On        01
                                                                                                           1D    1     00 – 01 Receive Pan                        Off, On        01
                                                                                                           1E    1     00 – 01 Receive Volume / Expression        Off, On        01
                                                                                                           1F    1     00 – 01 Receive Ribbon Controller          Off, On        01
                                                                                                           20    1     00 – 01 Receive Breath Controller          Off, On        01
                                                                                                           21    1     00 – 01 Receive Foot Switch                Off, On        01
                                                                                                           22    1     00 – 01 Receive Assignable Function 1      Off, On        01
                                                                                                           23    1     00 – 01 Receive Assignable Function 2      Off, On        01




                                                                                                                                                                              MODX M Data List           239

                                                                                                                                                                                  MIDI Data Table




                        Range                                                    Default                                      Data
  Address        Size                     Parameter Name           Description              Notes                                                                                Default
                        (HEX)                                                    (HEX)                                       Range                                                MSB/
                                                                                                       Address        Size   MSB/        Parameter Name        Description                    Notes
            24    1     00 – 01 Insertion Effect Assign Sw for     Off, On       01        Part 1-8                                                                               LSB
                                                                                                                              LSB
                                MODX M                                           (part9-   are fixed                                                                             (HEX)
                                                                                                                             (HEX)
                                                                                 16: 00)   On, Part
                                                                                           9-16 can              0C    2     00 00 – Velocity Sensitivity   0 – 127              00 40
                                                                                           be turned                         00 7F   Depth
                                                                                           On up to              0E    2     00 00 – Velocity Sensitivity   0 – 127              00 40
                                                                                           4parts at                         00 7F   Offset
                                                                                           the same
                                                                                                                 10    2     00 00 – Volume                 0 – 127              00 64
                                                                                           time.
                                                                                                                             00 7F
            25    1     00 – 01 Receive Motion Seq Trigger         Off, On       01
                                                                                                                 12    2     00 01 – Pan                    L63 – C – R63        00 40
            26    1     00 – 01 Receive Portamento Switch          Off, On       01                                          00 7F
            27    1     00 – 01 Receive Portamento Time            Off, On       01                              14    2     00 00 – Reverb Send            0 – 127              00 00
            28    1     00 – 01 LFO Tempo Sync                     Off, On       00                                          00 7F
            29    1     00 – 01 LFO Loop Switch                    On, Off       00                              16    2     00 00 – Variation Send         0 – 127              00 00
                                                                                                                             00 7F
            2A    1     00 – 01 Transmit Pitch Bend                Off, On       01
                                                                                                                 18    2     00 00 – Dry Level              0 – 127              00 7F
            2B    1     00 – 01 Transmit After Touch               Off, On       01                                          00 7F
            2C    1     00 – 01 Transmit PAT                       Off, On       01                              1A    2     00 10 – Envelope Follower      −24dB – 0dB –        00 40
            2D    1     00 – 01 Transmit Program Change            Off, On       01                                          00 70   Gain                   +24dB
            2E    1     00 – 01 Transmit Bank Select               Off, On       01                              1C    2     00 00 – Envelope Follower      1ms – 40ms           00 10
            2F    1     00 – 01 Transmit Control Change            Off, On       01                                          00 13   Attack

            30    1     00 – 01 Transmit Assignable Knob 1         Off, On       01                              1E    2     00 00 – Envelope Follower      10ms – 680ms         00 07
                                                                                                                             00 0F   Release
            31    1     00 – 01 Transmit Assignable Knob 2         Off, On       01
                                                                                                                 20    2     00 00 – Part Output Select     0: MainL&R,          00 00     For parts
            32    1     00 – 01 Transmit Assignable Knob 3         Off, On       01                                          00 7F                          8: AsgnL&R                     other than
            33    1     00 – 01 Transmit Assignable Knob 4         Off, On       01                                                                         (=Off),                        the Drum
                                                                                                                                                            9 – 23: USB1&2 –               Part, “Drum”
            34    1     00 – 01 Transmit Assignable Knob 5         Off, On       01
                                                                                                                                                            USB29&30                       is displayed
            35    1     00 – 01 Transmit Assignable Knob 6         Off, On       01                                                                         (USB9&10 –                     as
            36    1     00 – 01 Transmit Assignable Knob 7         Off, On       01                                                                         USB29&30 =Off),                “MainL&R.”
                                                                                                                                                            64 – 95: AsgnL
            37    1     00 – 01 Transmit Assignable Knob 8         Off, On       01                                                                         (=Off), AsgnR
            38    1     00 – 01 Transmit Foot Controller 1         Off, On       01                                                                         (=Off), USB1 –
                                                                                                                                                            USB30 (USB9 –
            39    1     00 – 01 Transmit Foot Controller 2         Off, On       01
                                                                                                                                                            USB30 =Off),
            3A    1     00 – 01 Transmit Modulation Wheel          Off, On       01                                                                         125: Off,
            3B    1     00 – 01 Transmit Sustain/Sostenuto         Off, On       01                                                                         127: Drum
            3C    1     00 – 01 Transmit Pan                       Off, On       01                              22    2     00 00 – AEG Attack Time        −64 – +63            00 40
                                                                                                                             00 7F
            3D    1     00 – 01 Transmit Volume/Expression         Off, On       01
                                                                                                                 24    2     00 00 – AEG Decay Time         −64 – +63            00 40
            3E    1     00 – 01 Transmit Ribbon Controller         Off, On       01                                          00 7F
            3F    1     00 – 01 Transmit Breath Controller         Off, On       01                              26    2     00 00 – AEG Sustain Level      −64 – +63            00 40     Not available
            40    1     00 – 01 Transmit Foot Switch               Off, On       01                                          00 7F                                                         for Drum Part
            41    1     00 – 01 Transmit Assignable Function 1     Off, On       01                              28    2     00 00 – AEG Release Time       −64 – +63            00 40     Not available
            42    1     00 – 01 Transmit Assignable Function 2     Off, On       01                                          00 7F                                                         for Drum Part

            43    1       00      reserved                                       00                              2A    2     00 00 – FEG Attack Time        −64 – +63            00 40     Available
                                                                                                                             00 7F                                                         only for AWM
            44    1     00 – 01 Transmit Motion Seq Trigger        Off, On       01                                                                                                        Normal Part
            45    1     00 – 01 Transmit Portamento Switch         Off, On       01                              2C    2     00 00 – FEG Decay Time         −64 – +63            00 40     Available
            46    1     00 – 01 Transmit Portamento Time           Off, On       01                                          00 7F                                                         only for AWM
                                                                                                                                                                                           Normal Part
            47    1     00 – 01 Part Arp Switch                    Off, On       01
                                                                                                                 2E    2     00 00 – FEG Sustain Level      −64 – +63            00 40     Available
            48    1     00 – 01 Arp Play Only                      Off, On       00
                                                                                                                             00 7F                                                         only for AWM
            49    1     00 – 01 Arp Fixed SD/BD                    Off, On       00        Not                                                                                             Normal Part
                                                                                           available
                                                                                                                 30    2     00 00 – FEG Release Time       −64 – +63            00 40     Available
                                                                                           expect
                                                                                                                             00 7F                                                         only for AWM
                                                                                           for Drum
                                                                                                                                                                                           Normal Part
                                                                                           Part
                                                                                                                 32    2     00 00 – FEG Depth              −64 – +63            00 40     Not available
            4A    1     00 – 01 Arp Loop                           Off, On       01
                                                                                                                             00 7F                                                         for Drum Part
            4B    1     00 – 01 Arp Accent Start Quantize          Off, On       01
                                                                                                                 34    2     00 00 – Filter Cutoff          −64 – +63            00 40
            4C    1     00 – 01 Arp Random SFX                     Off, On       01                                          00 7F   Frequency
            4D    1     00 – 01 Arp Random SFX Key On              Off, On       01                              36    2     00 00 – Filter Resonance/      −64 – +63            00 40
                                Control                                                                                      00 7F   Width
            4E    1     00 – 01 Slider Direction                   Normal,       00                              38    2     00 00 – Assignable Knob 1      0 – 1023             04 00
                                                                   Reverse                                                   07 7F   Value
            4F    1     00 – 01 Expression Type                    Normal,       00                              3A    2     00 00 – Assignable Knob 2      0 – 1023             04 00
                                                                   Pre FX                                                    07 7F   Value
            50    1     00 – 01 Extended Element Switch            Off, On       00                              3C    2     00 00 – Assignable Knob 3      0 – 1023             04 00
   TOTAL SIZE = 81             51 (HEX)                                                                                      07 7F   Value
                                                                                                                 3E    2     00 00 – Assignable Knob 4      0 – 1023             04 00
   p = Part number
                                                                                                                             07 7F   Value
       0–F                     Part 1 – 16 (Normal, Drum, FM-X, AN-X)
                                                                                                                 40    2     00 00 – Assignable Knob 5      0 – 1023             04 00
                                                                                                                             07 7F   Value
                         Data                                                                                    42    2     00 00 – Assignable Knob 6      0 – 1023             04 00
                                                                             Default                                         07 7F   Value
                        Range                                                 MSB/
  Address        Size   MSB/         Parameter Name          Description                   Notes                 44    2     00 00 – Assignable Knob 7      0 – 1023             04 00
                                                                              LSB
                         LSB                                                                                                 07 7F   Value
                                                                             (HEX)
                        (HEX)
                                                                                                                 46    2     00 00 – Assignable Knob 8      0 – 1023             04 00
1p 00 02 00       2     00 00 – Part Main Category      0 – 16               00 10   Refer to Per-                           07 7F   Value
                        00 10                           Refer to             (NoAsg) formance
                                                        Performance                  Category                    48    2     00 08 – Swing                  −120 – 0 – +120      01 00
                                                        Category List                List.                                   01 78
            02    2     00 00 – Part Sub Category       0–7                  00 00     Refer to Per-             4A    2     00 01 – Motion Seq             −127 – +127          01 00
                        00 07                           Refer to             (--)      formance                              01 7F   Amplitude
                                                        Performance                    Category                  4C    2     00 0E – Motion Seq Pulse       −100, −98, – 0, –    00 40
                                                        Category List                  List.                                 00 72   Shape                  +98, +100
            04    2     00 01 – Velocity Limit Low      1 – 127              00 01                               4E    2     00 01 – Motion Seq Smooth      −127 – +127          01 00
                        00 7F                                                                                                01 7F
            06    2     00 01 – Velocity Limit High     1 – 127              00 7F                               50    2     00 00 – Motion Seq Random      0 – 127              00 00
                        00 7F                                                                                                00 7F
            08    2     00 00 – Note Limit Low          C-2 – G8             00 00                               52    2     00 00 – MotionSeq View         1–4                  00 00
                        00 7F                                                                                                00 03   Lane
            0A    2     00 00 – Note Limit High         C-2 – G8             00 7F                               54    2     00 00 – Expression Curve       Normal, Organ        00 00
                        00 7F                                                                                                00 01



                                                                                                                                                                                MODX M Data List           240

                                                                                                                                                                                          MIDI Data Table




                         Data                                                                                                      Data
                                                                                Default                                                                                                    Default
                        Range                                                                                                     Range
                                                                                 MSB/                                                                                                       MSB/
  Address        Size   MSB/        Parameter Name          Description                      Notes          Address        Size   MSB/       Parameter Name            Description                    Notes
                                                                                 LSB                                                                                                        LSB
                         LSB                                                                                                       LSB
                                                                                (HEX)                                                                                                      (HEX)
                        (HEX)                                                                                                     (HEX)
            56    2     00 08 – Element Count            8 – 128               00 08                                  2A    2     00 30 – 2-band EQ 1              63.0 – 18.0k           00 30
                        01 00                                                                                                     01 74   Frequency
            58    2     00 00 – Pitch Control Group      Off, A, B, – P        00 00                                  2C    2     00 28 – 2-band EQ 1 Gain         −12.00dB –             00 40
                        00 10                                                                                                     00 58                            +12.00dB
            5A    2     00 00 – Arpeggio Group           Off, A, B, – P        00 00                                  2E    2     00 01 – 2-band EQ 1 Q            0.1 – 12.0             00 01
                        00 10                                                                                                     00 78
            5C    2     00 00 – Note Range Group         bit 3: OFF, ON        00 00                                  30    2     00 00 – 2-band EQ 2 Type         Thru, LPF, HPF, Low 00 00
                        00 0F                            Group D                                                                  00 05                            Shelf Hi Shelf, Peak/
                                                         bit 2: OFF, ON                                                                                            Dip
                                                         Group C                                                      32    2     00 30 – 2-band EQ 2              63.0 – 18.0k           00 30
                                                         bit 1: OFF, ON                                                           01 74   Frequency
                                                         Group B
                                                         bit 0: OFF, ON                                               34    2     00 28 – 2-band EQ 2 Gain         −12.00dB –             00 40
                                                         Group A                                                                  00 58                            +12.00dB

   TOTAL SIZE = 94           5E (HEX)                                                                                 36    2     00 01 – 2-band EQ 2 Q            0.1 – 12.0             00 01
                                                                                                                                  00 78
   p = Part number
       0–F                   Part 1 – 16 (Normal, Drum, FM-X, AN-X)                                                   38    2     00 28 – 2-band EQ Output         −12.00dB –             00 40
                                                                                                                                  00 58   Level                    +12.00dB
                                                                                                                      3A    2     00 00 – Insertion-A Side         0: Part 1, 1: Part 2 – 00 7F
                                                                                                                                  00 11, Chain Part                15: Part 16, 16: A/D,
                         Data                                                     Default                                         00 7F                            17:Master 127: Off
                        Range                                                      MSB/
  Address        Size   MSB/        Parameter Name            Description                     Notes                   3C    2     00 00 – Insertion-B Side         0: Part 1, 1: Part 2 – 00 7F
                                                                                   LSB
                         LSB                                                                                                      00 11, Chain Part                15: Part 16, 16: A/D,
                                                                                  (HEX)
                        (HEX)                                                                                                     00 7F                            17:Master 127: Off
1p 00 03 00       2     00 10 – Pitch Bend Range         −48 – +24               00 42                       TOTAL SIZE = 62           3E (HEX)
                        00 58   Upper                                                                        p = Part number
            02    2     00 10 – Pitch Bend Range         −48 – +24               00 3E                           0–F                   Part 1 – 16 (Normal, Drum, FM-X, AN-X)
                        00 58   Lower
            04    2     00 00 – Detune                   −12.8 – +12.7 [Hz]      01 00
                        01 7F                                                                                                      Data                                                     Default
            06    2     00 10 – Note Shift               −48 – +48               00 40                                            Range                                                      MSB/
                                                                                                            Address        Size   MSB/            Parameter Name            Description               Notes
                        00 70                            [semitones]                                                                                                                          LSB
                                                                                                                                   LSB                                                       (HEX)
            08    2     00 00 – Portamento Time          0 – 127                 00 40      Not                                   (HEX)
                        00 7F                                                               available
                                                                                                          1p 00 04 00       2     00 00 – Insertion-A Type              Refer to Effect    00 00
                                                                                            for Drum
                                                                                                                                  7F 7F                                 Parameter List
                                                                                            Part
                                                                                                                      02    2     00 00 – Insertion-A Preset Number                        00 00
            0A    2     00 00 – Portamento Mode          Fingered, Full-time     00 01      Not
                                                                                                                                  7F 7F
                        00 01                                                               available
                                                                                            for Drum                  04    2     00 00 – Insertion-A Parameter 1       Refer to Effect    00 00
                                                                                            Part                                  7F 7F                                 Parameter List
            0C    2     00 00 – Portamento Time          Rate 1, Time 1,         00 00      Not                       06    2     00 00 – Insertion-A Parameter 2       〃                  00 00
                        00 03   Mode                     Rate 2, Time 2                     available                             7F 7F
                                                                                            for Drum                  08    2     00 00 – Insertion-A Parameter 3       〃                  00 00
                                                                                            Part                                  7F 7F
            0E    2     00 00 – Micro Tuning Scale       Equal                   00 00      Not                       0A    2     00 00 – Insertion-A Parameter 4       〃                  00 00
                        01 54                            Temperament, Pure                  available                             7F 7F
                                                         Major, Pure Minor,                 for Drum
                                                         Werckmeister,                      Part                      0C    2     00 00 – Insertion-A Parameter 5       〃                  00 00
                                                         Kirnberger,                                                              7F 7F
                                                         Valloti&Young, 1/4                                           0E    2     00 00 – Insertion-A Parameter 6       〃                  00 00
                                                         Shift, 1/4 tone, 1/8                                                     7F 7F
                                                         tone, Indian, Arabic                                         10    2     00 00 – Insertion-A Parameter 7       〃                  00 00
                                                         1, Arabic 2, Arabic                                                      7F 7F
                                                         3, User1 – 8,
                                                         Library1-1 – 16-8,                                           12    2     00 00 – Insertion-A Parameter 8       〃                  00 00
                                                         Library17-1 –                                                            7F 7F
                                                         Library24-8                                                  14    2     00 00 – Insertion-A Parameter 9       〃                  00 00
            10    2     00 00 – Micro Tuning Root        C–B                     00 00      Not                                   7F 7F
                        00 0B                                                               available                 16    2     00 00 – Insertion-A Parameter 10      〃                  00 00
                                                                                            for Drum                              7F 7F
                                                                                            Part
                                                                                                                      18    2     00 00 – Insertion-A Parameter 11      〃                  00 00
            12    2     00 00 – Legato Slope             0–7                     00 00      Not                                   7F 7F
                        00 07                                                               available
                                                                                                                      1A    2     00 00 – Insertion-A Parameter 12      〃                  00 00
                                                                                            for Drum,
                                                                                                                                  7F 7F
                                                                                            FM-X and
                                                                                            AN-X                      1C    2     00 00 – Insertion-A Parameter 13      〃                  00 00
                                                                                                                                  7F 7F
            14    2     00 00 – Insertion Connection     Parallel, Ins AB,      00 01      Parallel is
                        00 02   Type                     Ins BA                            not                       1E    2     00 00 – Insertion-A Parameter 14      〃                  00 00
                                                                                            available                             7F 7F
                                                                                            for FM-X                  20    2     00 00 – Insertion-A Parameter 15      〃                  00 00
                                                                                            and AN-X                              7F 7F
            16    2     00 00 – Insertion to Reverb      0 – 127                 00 00      Drum Part                 22    2     00 00 – Insertion-A Parameter 16      〃                  00 00
                        00 7F   Send Level                                                  only.                                 7F 7F
            18    2     00 00 – Insertion to Variation   0 – 127                 00 00      Drum Part                 24    2     00 00 – Insertion-A Parameter 17      〃                  00 00
                        00 7F   Send Level                                                  only.                                 7F 7F
            1A    2     00 2E – 3-band EQ Low            50.1 – 2.00k            00 36                                26    2     00 00 – Insertion-A Parameter 18      〃                  00 00
                        01 36   Frequency                                                                                         7F 7F
            1C    2     00 20 – 3-band EQ Low Gain −12.00dB –                    00 40                                28    2     00 00 – Insertion-A Parameter 19      〃                  00 00
                        00 60                      +12.00dB                                                                       7F 7F
            1E    2     00 53 – 3-band EQ Mid            139.7 – 10.1k           01 0D                                2A    2     00 00 – Insertion-A Parameter 20      〃                  00 00
                        01 71   Frequency                                                                                         7F 7F
            20    2     00 20 – 3-band EQ Mid Gain       −12.00dB –              00 40                                2C    2     00 00 – Insertion-A Parameter 21      〃                  00 00
                        00 60                            +12.00dB                                                                 7F 7F
            22    2     00 00 – 3-band EQ Mid Q          0.7 – 10.3              00 00                                2E    2     00 00 – Insertion-A Parameter 22      〃                  00 00
                        00 1F                                                                                                     7F 7F
            24    2     01 03 – 3-band EQ High           503.8 – 14.0k           01 67                                30    2     00 00 – Insertion-A Parameter 23      〃                  00 00
                        01 7F   Frequency                                                                                         7F 7F
            26    2     00 20 – 3-band EQ High Gain −12.00dB –                   00 40                                32    2     00 00 – Insertion-A Parameter 24      〃                  00 00
                        00 60                       +12.00dB                                                                      7F 7F
            28    2     00 00 – 2-band EQ 1 Type         Thru, LPF, HPF, Low 00 00
                        00 05                            Shelf Hi Shelf, Peak/                               TOTAL SIZE = 52           34 (HEX)
                                                         Dip                                                 p = Part number
                                                                                                                 00 – 0F               Part 1 – 16 (Normal, Drum, FM-X, AN-X)




                                                                                                                                                                                     MODX M Data List         241

                                                                                                                                                                                 MIDI Data Table




                         Data                                                                                                  Data
                                                                                   Default                                                                                           Default
                        Range                                                                                                 Range
                                                                                    MSB/                                                                                              MSB/
  Address        Size   MSB/            Parameter Name            Description                  Notes    Address        Size   MSB/       Parameter Name            Description                 Notes
                                                                                    LSB                                                                                               LSB
                         LSB                                                                                                   LSB
                                                                                   (HEX)                                                                                             (HEX)
                        (HEX)                                                                                                 (HEX)
1p 00 05 00       2     00 00 – Insertion-B Type              Refer to Effect      00 00                          18    2     00 00 – Arp Gate Time Rate     0 – 200%                00 64
                        7F 7F                                 Parameter List                                                  01 48
            02    2     00 00 – Insertion-B Preset Number                          00 00                          1A    2     00 00 – Arp Accent Velocity    Off, 1 – 127            00 40
                        7F 7F                                                                                                 00 7F   Threshold
            04    2     00 00 – Insertion-B Parameter 1       Refer to Effect      00 00                          1C    2     00 3D – Arp Octave Range       −3 – 0 – +3             00 40
                        7F 7F                                 Parameter List                                                  00 43
            06    2     00 00 – Insertion-B Parameter 2       〃                    00 00                          1E    2     00 36 – Arp Output Octave      −10 – 0 – +10           00 40
                        7F 7F                                                                                                 00 4A   Shift
            08    2     00 00 – Insertion-B Parameter 3       〃                    00 00                          20    2     00 00 – Arp Trigger Mode       Gate, Toggle            00 00
                        7F 7F                                                                                                 00 01
            0A    2     00 00 – Insertion-B Parameter 4       〃                    00 00                          22    2     00 00 – Arp Random SFX         −64 – 0 – +63           00 40
                        7F 7F                                                                                                 00 7F   Velocity Offset
            0C    2     00 00 – Insertion-B Parameter 5       〃                    00 00                          24    2     00 1C – Arp 1 Velocity Rate    −100 – 0 – +100         01 00
                        7F 7F                                                                                                 01 64   Offset
            0E    2     00 00 – Insertion-B Parameter 6       〃                    00 00                          26    2     00 1C – Arp 1 Gate Time Rate   〃                       01 00
                        7F 7F                                                                                                 01 64   Offset
            10    2     00 00 – Insertion-B Parameter 7       〃                    00 00                          28    2     00 1C – Arp 2 Velocity Rate    〃                       01 00
                        7F 7F                                                                                                 01 64   Offset
            12    2     00 00 – Insertion-B Parameter 8       〃                    00 00                          2A    2     00 1C – Arp 2 Gate Time Rate   〃                       01 00
                        7F 7F                                                                                                 01 64   Offset
            14    2     00 00 – Insertion-B Parameter 9       〃                    00 00                          2C    2     00 1C – Arp 3 Velocity Rate    〃                       01 00
                        7F 7F                                                                                                 01 64   Offset
            16    2     00 00 – Insertion-B Parameter 10      〃                    00 00                          2E    2     00 1C – Arp 3 Gate Time Rate   〃                       01 00
                        7F 7F                                                                                                 01 64   Offset
            18    2     00 00 – Insertion-B Parameter 11      〃                    00 00                          30    2     00 1C – Arp 4 Velocity Rate    〃                       01 00
                        7F 7F                                                                                                 01 64   Offset
            1A    2     00 00 – Insertion-B Parameter 12      〃                    00 00                          32    2     00 1C – Arp 4 Gate Time Rate   〃                       01 00
                        7F 7F                                                                                                 01 64   Offset
            1C    2     00 00 – Insertion-B Parameter 13      〃                    00 00                          34    2     00 1C – Arp 5 Velocity Rate    〃                       01 00
                        7F 7F                                                                                                 01 64   Offset
            1E    2     00 00 – Insertion-B Parameter 14      〃                    00 00                          36    2     00 1C – Arp 5 Gate Time Rate   〃                       01 00
                        7F 7F                                                                                                 01 64   Offset
            20    2     00 00 – Insertion-B Parameter 15      〃                    00 00                          38    2     00 1C – Arp 6 Velocity Rate    〃                       01 00
                        7F 7F                                                                                                 01 64   Offset
            22    2     00 00 – Insertion-B Parameter 16      〃                    00 00                          3A    2     00 1C – Arp 6 Gate Time Rate   〃                       01 00
                        7F 7F                                                                                                 01 64   Offset
            24    2     00 00 – Insertion-B Parameter 17      〃                    00 00                          3C    2     00 1C – Arp 7 Velocity Rate    〃                       01 00
                        7F 7F                                                                                                 01 64   Offset
            26    2     00 00 – Insertion-B Parameter 18      〃                    00 00                          3E    2     00 1C – Arp 7 Gate Time Rate   〃                       01 00
                        7F 7F                                                                                                 01 64   Offset
            28    2     00 00 – Insertion-B Parameter 19      〃                    00 00                          40    2     00 1C – Arp 8 Velocity Rate    〃                       01 00
                        7F 7F                                                                                                 01 64   Offset
            2A    2     00 00 – Insertion-B Parameter 20      〃                    00 00                          42    2     00 1C – Arp 8 Gate Time Rate   〃                       01 00
                        7F 7F                                                                                                 01 64   Offset
            2C    2     00 00 – Insertion-B Parameter 21      〃                    00 00                          44    2     00 00 – Arp 1 Number           Preset (0=Off, 1 –      00 00
                        7F 7F                                                                                                 7F 7F                          10239), User, Library
                                                                                                                                                             (see the Arpeggio
            2E    2     00 00 – Insertion-B Parameter 22      〃                    00 00
                        7F 7F                                                                                                                                Number Table)
                                                                                                                  46    2     00 00 – Arp 2 Number           Preset (0=Off, 1 –      00 00
            30    2     00 00 – Insertion-B Parameter 23      〃                    00 00
                        7F 7F                                                                                                 7F 7F                          10239), User, Library
                                                                                                                                                             (see the Arpeggio
            32    2     00 00 – Insertion-B Parameter 24      〃                    00 00                                                                     Number Table)
                        7F 7F
                                                                                                                  48    2     00 00 – Arp 3 Number           Preset (0=Off, 1 –      00 00
   TOTAL SIZE = 52           34 (HEX)                                                                                         7F 7F                          10239), User, Library
   p = Part number                                                                                                                                           (see the Arpeggio
       00 – 0F               Part 1 – 16 (Normal, Drum, FM-X, AN-X)                                                                                          Number Table)
                                                                                                                  4A    2     00 00 – Arp 4 Number           Preset (0=Off, 1 –      00 00
                                                                                                                              7F 7F                          10239), User, Library
                                                                                                                                                             (see the Arpeggio
                         Data                                                        Default                                                                 Number Table)
                        Range                                                         MSB/
  Address        Size   MSB/        Parameter Name              Description                     Notes             4C    2     00 00 – Arp 5 Number           Preset (0=Off, 1 –      00 00
                                                                                      LSB
                         LSB                                                                                                  7F 7F                          10239), User, Library
                                                                                     (HEX)
                        (HEX)                                                                                                                                (see the Arpeggio
1p 00 06 00       2     00 00 – Arp Hold                  Sync-Off, Off, On          00 01                                                                   Number Table)
                        00 02                                                                                     4E    2     00 00 – Arp 6 Number           Preset (0=Off, 1 –      00 00
            02    2     00 00 – Arp Unit Multiply         50%, 66%, 75%,             00 03                                    7F 7F                          10239), User, Library
                        00 0A                             100%, 133%, 150%,                                                                                  (see the Arpeggio
                                                          200%, 266%, 300%,                                                                                  Number Table
                                                          400%, common                                            50    2     00 00 – Arp 7 Number           Preset (0=Off, 1 –      00 00
            04    2     00 00 – Arp Note Limit Low        C-2 – G8                   00 00                                    7F 7F                          10239), User, Library
                        00 7F                                                                                                                                (see the Arpeggio
                                                                                                                                                             Number Table)
            06    2     00 00 – Arp Note Limit High       C-2 – G8                   00 7F
                        00 7F                                                                                     52    2     00 00 – Arp 8 Number           Preset (0=Off, 1 –      00 00
                                                                                                                              7F 7F                          10239), User, Library
            08    2     00 01 – Arp Velocity Limit Low    1 – 127                    00 01                                                                   (see the Arpeggio
                        00 7F                                                                                                                                Number Table)
            0A    2     00 01 – Arp Velocity Limit High 1 – 127                      00 7F                        54    2     00 00 – Arp 1 Number Extra     0=Library16-256, 1 …    00 00
                        00 7F                                                                                                 10 00                          2048=Library17-1 …
            0C    2     00 00 – Arp Key Mode              Sort, Thru, Direct,        00 00                                                                   Library24-256
                        00 04                             Sort+Drct, Thru+Drct                                    56    2     00 00 – Arp 2 Number Extra     0=Library16-256, 1 …    00 00
            0E    2     00 00 – Arp Velocity Mode         Original, Thru             00 00                                    10 00                          2048=Library17-1 …
                        00 01                                                                                                                                Library24-256
            10    2     00 00 – Arp Change Timing         Real-time, Measure         00 01                        58    2     00 00 – Arp 3 Number Extra     0=Library16-256, 1 …    00 00
                        00 01                                                                                                 10 00                          2048=Library17-1 …
            12    2     00 01 – Arp Quantize Value        60, 80, 120, 160, 240,     00 03                                                                   Library24-256
                        00 07                             320, 480                                                5A    2     00 00 – Arp 4 Number Extra     0=Library16-256, 1 …    00 00
            14    2     00 00 – Arp Quantize Strength 0 – 100%                       00 00                                    10 00                          2048=Library17-1 …
                        00 64                                                                                                                                Library24-256

            16    2     00 00 – Arp Velocity Rate         0 – 200%                   00 64                        5C    2     00 00 – Arp 5 Number Extra     0=Library16-256, 1 …    00 00
                        01 48                                                                                                 10 00                          2048=Library17-1 …
                                                                                                                                                             Library24-256



                                                                                                                                                                             MODX M Data List          242

                                                                                                                                                                                         MIDI Data Table




                          Data                                                                                                        Data
                                                                                      Default                                                                                            Default
                         Range                                                                                                       Range
                                                                                       MSB/                                                                                               MSB/
  Address         Size   MSB/        Parameter Name              Description                       Notes       Address        Size   MSB/      Parameter Name          Description                    Notes
                                                                                       LSB                                                                                                LSB
                          LSB                                                                                                         LSB
                                                                                      (HEX)                                                                                              (HEX)
                         (HEX)                                                                                                       (HEX)
             5E      2   00 00 – Arp 6 Number Extra      0=Library16-256, 1 …        00 00                               10    2     00 00 – LFO Key On Reset     Off, Each-On,1st-On 00 02
                         10 00                           2048=Library17-1 …                                                          00 02
                                                         Library24-256                                                   12    2     00 00 – LFO Destination 1    0 – 69 (Refer to LFO 00 02
             60      2   00 00 – Arp 7 Number Extra      0=Library16-256, 1 …        00 00                                           00 45                        Box Destination of
                         10 00                           2048=Library17-1 …                                                                                       Control List)
                                                         Library24-256                                                   14    2     00 00 – LFO Depth 1          0 – 127                00 00
             62      2   00 00 – Arp 8 Number Extra      0=Library16-256, 1 …        00 00                                           00 7F
                         10 00                           2048=Library17-1 …                                              16    2     00 00 – LFO Destination 2    0 – 69 (Refer to LFO 00 04
                                                         Library24-256                                                               00 45                        Box Destination of
   TOTAL SIZE = 100          64 (HEX)                                                                                                                             Control List)
   p = Part number                                                                                                       18    2     00 00 – LFO Depth 2          0 – 127                00 00
       00 – 0F               Part 1 – 16 (Normal, Drum, FM-X, AN-X)                                                                  00 7F
                                                                                                                         1A    2     00 00 – LFO Destination 3    0 – 69 (Refer to LFO 00 04
                                                                                                                                     00 45                        Box Destination of
                                                                                                                                                                  Control List)
      Arpeggio Number Table
                                                                                                                         1C    2     00 00 – LFO Depth 3          0 – 127                00 00
                             Arp 1-8 Number       Arp 1-8 Number Extra                                                               00 7F
              Bank                                                             Description
                                 Data Range           Data Range                                                         1E    2     00 00 – User LFO Cycle       2 steps, 3 steps,      00 06
                                                                                                                                     00 06                        4 steps, 6 steps,
              User            12032 – 12287                0                   001 – 256
                                                                                                                                                                  8 steps, 12 steps,
            Library1          12288 – 12543                0                   001 – 256                                                                          16 steps
            Library2          12544 – 12799                0                   001 – 256                                 20    2     00 00 – User LFO Slope       Off, Up, Down,         00 00
            Library3          12800 – 13055                0                   001 – 256                                             00 03                        Up&Down
            Library4          13056 – 13311                0                   001 – 256                                 22    2     00 00 – User LFO Step        −64 – +63              00 40
                                                                                                                                     00 7F   Value 1
            Library5          13312 – 13567                0                   001 – 256
                                                                                                                         24    2     00 00 – User LFO Step        −64 – +63              00 40
            Library6          13568 – 13823                0                   001 – 256                                             00 7F   Value 2
            Library7          13824 – 14079                0                   001 – 256                                 26    2     00 00 – User LFO Step        −64 – +63              00 40
            Library8          14080 – 14335                0                   001 – 256                                             00 7F   Value 3
            Library9          14336 – 14591                0                   001 – 256                                 28    2     00 00 – User LFO Step        −64 – +63              00 40
            Library10         14592 – 14847                0                   001 – 256                                             00 7F   Value 4

            Library11         14848 – 15103                0                   001 – 256                                 2A    2     00 00 – User LFO Step        −64 – +63              00 40
                                                                                                                                     00 7F   Value 5
            Library12         15104 – 15359                0                   001 – 256
                                                                                                                         2C    2     00 00 – User LFO Step        −64 – +63              00 40
            Library13         15360 – 15615                0                   001 – 256                                             00 7F   Value 6
            Library14         15616 – 15871                0                   001 – 256                                 2E    2     00 00 – User LFO Step        −64 – +63              00 40
            Library15         15872 – 16127                0                   001 – 256                                             00 7F   Value 7
            Library16         16128 – 16382                0                   001 – 255                                 30    2     00 00 – User LFO Step        −64 – +63              00 40
                                                                                                                                     00 7F   Value 8
            Library16              16383                   0                      256
                                                                                                                         32    2     00 00 – User LFO Step        −64 – +63              00 40
            Library17              16383                1 – 256                001 – 256
                                                                                                                                     00 7F   Value 9
            Library18              16383               257 – 512               001 – 256
                                                                                                                         34    2     00 00 – User LFO Step        −64 – +63              00 40
            Library19              16383               513 – 768               001 – 256                                             00 7F   Value 10
            Library20              16383              769 – 1024               001 – 256                                 36    2     00 00 – User LFO Step        −64 – +63              00 40
            Library21              16383              1025 – 1280              001 – 256                                             00 7F   Value 11

            Library22              16383              1281 – 1536              001 – 256                                 38    2     00 00 – User LFO Step        −64 – +63              00 40
                                                                                                                                     00 7F   Value 12
            Library23              16383              1537 – 1792              001 – 256
                                                                                                                         3A    2     00 00 – User LFO Step        −64 – +63              00 40
            Library24              16383              1793 – 2048              001 – 256                                             00 7F   Value 13
                                                                                                                         3C    2     00 00 – User LFO Step        −64 – +63              00 40
                                                                                                                                     00 7F   Value 14
                          Data                                                                                           3E    2     00 00 – User LFO Step        −64 – +63              00 40
                                                                                 Default                                             00 7F   Value 15
                         Range                                                    MSB/
  Address         Size   MSB/       Parameter Name         Description                          Notes                    40    2     00 00 – User LFO Step        −64 – +63              00 40
                                                                                  LSB
                          LSB                                                                                                        00 7F   Value 16
                                                                                 (HEX)
                         (HEX)
                                                                                                                         42    2     00 00 – Part LFO Random      0 – 127                00 00     This is
1p 00 07 00          2   00 00 – LFO Phase             0, 90, 120, 180, 240, 00 00           LFO-related                             00 7F   Speed Depth                                           available
                         00 05                         270                                   parameters                                                                                            only when
                                                                                             hereinafter                                                                                           Tempo
                                                                                             are not                                                                                               Sync is set
                                                                                             available for                                                                                         to Off.
                                                                                             Drum Part.
                                                                                                                TOTAL SIZE = 68           44 (HEX)
             02      2   00 00 – LFO Wave              Triangle, Triangle+, 00 00
                         00 0C                         Saw Up, Saw Down,                                        p = Part number
                                                       Squ1/4, Squ1/3,                                              00 – 0F               Part 1 – 16 (Normal, Drum, FM-X, AN-X)
                                                       Square, Squ2/3,
                                                       Squ3/4, Trapezoid,
                                                       S/H1, S/H2, User
                                                                                                                                      Data                                               Default
             04      2   00 00 – LFO Speed             0 – 63                    00 20       This is                                 Range                                                MSB/
                         00 3F                                                               available         Address        Size   MSB/      Parameter Name          Description                    Notes
                                                                                                                                                                                          LSB
                                                                                             only when                                LSB                                                (HEX)
                                                                                             Tempo                                   (HEX)
                                                                                             Sync is set     1p 00 08 00       2     00 00 – MIDI Transmit        Ch1 – 16               00 0p     This is
                                                                                             to Off.                                 00 0F   Channel                                               available
             06      2   00 05 – LFO Tempo Speed       5 – 24                 00 0B          This is                                                                                               only when
                         00 18                         (16th, 8th/3, 16th.,                  available                                                                                             Part Mode
                                                       8th, 4th/3, 8th., 4th,                only when                                                                                             is set to
                                                       2th/3, 4th., 2nd,                     Tempo                                                                                                 External.
                                                       Whole/3, 2nd.,                        Sync is set                       2     00 00 – MIDI Tx/Rx Channel Ch1 – 16, Off            00 0p     This is
                                                       4thX4, 4thX5, 4thX6,                  to On.                                  00 0F,                                                        available
                                                       4thX7, 4thX8,                                                                 00 7F                                                         only when
                                                       4thX16, 4thX32,                                                                                                                             Part Mode
                                                       4thX64)                                                                                                                                     is set to
             08      2   00 00 – LFO Delay Time        0 – 127                   00 00                                                                                                             Internal
                         00 7F                                                                                                                                                                     and
                                                                                                                                                                                                   Keyboard
             0A      2   00 00 – LFO Fade In Time      0 – 127                   00 00
                                                                                                                                                                                                   Control
                         00 7F
                                                                                                                                                                                                   Switch is
             0C      2   00 00 – LFO Hold Time         0 – 126, Hold             00 7F                                                                                                             set to Off.
                         00 7F
                                                                                                                         04    2     00 3D – Zone Octave Shift    −3 – +3                00 40
             0E      2   00 00 – LFO Fade Out Time     0 – 127                   00 40                                               00 43
                         00 7F




                                                                                                                                                                                       MODX M Data List          243

                                                                                                                                                                                 MIDI Data Table




                         Data                                                                                                Data
                                                                             Default                                                                                              Default
                        Range                                                                                               Range
                                                                              MSB/                                                                                                 MSB/
  Address        Size   MSB/       Parameter Name          Description                   Notes        Address        Size   MSB/       Parameter Name          Description                      Notes
                                                                              LSB                                                                                                  LSB
                         LSB                                                                                                 LSB
                                                                             (HEX)                                                                                                (HEX)
                        (HEX)                                                                                               (HEX)
            06    2     00 35 – Zone Transpose         −11 – +11             00 40                              28    2     00 00 – Key Controller Set 3   0 – 127                00 05      Fixed to
                        00 4B                          (semitones)                                                          00 7F   Curve Parameter 1                                        “0” except
            08    2     00 01 – Zone Velocity Limit    1 – 127               00 01                                                                                                           when Bank
                        00 7F   Low                                                                                                                                                          is set to
                                                                                                                                                                                             Preset.
            0A    2     00 01 – Zone Velocity Limit    1 – 127               00 7F
                        00 7F   High                                                                            2A    2     00 00 – Key Controller Set 3   0 – 127                00 00      Fixed to
                                                                                                                            00 7F   Curve Parameter 2                                        “0” except
            0C    2     00 00 – Zone Note Limit        C-2 – G8              00 00                                                                                                           when Bank
                        00 7F   Low                                                                                                                                                          is set to
            0E    2     00 00 – Zone Note Limit        C-2 – G8              00 7F                                                                                                           Preset.
                        00 7F   High                                                                            2C    2     00 00 – Key Controller Set 3   Unipolar, Bipolar      00 00
            10    2     00 00 – MIDI Volume            0 – 127               00 64                                          00 01   Polarity
                        00 7F                                                                                   2E    2     00 00 – Key Controller Set 3   −128 – +127            01 40
            12    2     00 00 – MIDI Pan               L64 – C – R63         00 40                                          01 7F   Ratio
                        00 7F                                                                                   00    2     00 00 – Key Controller Set 4   Off, On                00 00
            14    2     00 00 – MIDI Bank              0 – 127               00 00                                          00 01   Switch
                        00 7F                                                                                   32    2     00 01 – Key Controller Set 4   1 – 58                 00 01
            16    2     00 00 – MIDI Bank LSB          0 – 127               00 00                                          00 3A   Destination
                        00 7F                                                                                   34    2     00 00 – Key Controller Set 4   0 = Preset, 1 = User, 00 00
            18    2     00 00 – MIDI Program           1 – 128               00 00                                          00 19   Curve Bank             2 = Library1, – 17=
                        00 7F   Number                                                                                                                     Library16, –
                                                                                                                                                           25=Library24
   TOTAL SIZE = 26           1A (HEX)
                                                                                                                36    2     00 00 – Key Controller Set 4   0 – 31 (0 – 17 when    00 00
   p = Part number                                                                                                          00 1F   Curve Type             Bank is set to
       0–F                   Part 1 – 16 (Normal, Drum, FM-X, AN-X)                                                                                        Preset)
                                                                                                                38    2     00 00 – Key Controller Set 4   0 – 127                00 05      Fixed to
                                                                                                                            00 7F   Curve Parameter 1                                        “0” except
                         Data                                                                                                                                                                when Bank
                                                                             Default
                        Range                                                                                                                                                                is set to
                                                                              MSB/
  Address        Size   MSB/       Parameter Name          Description                   Notes                                                                                               Preset.
                                                                              LSB
                         LSB                                                 (HEX)                              3A    2     00 00 – Key Controller Set 4   0 – 127                00 00      Fixed to
                        (HEX)
                                                                                                                            00 7F   Curve Parameter 2                                        “0” except
1p 00 09 00       2     00 00 – Key Controller Set 1   Off, On               00 00                                                                                                           when Bank
                        00 01   Switch                                                                                                                                                       is set to
            02    2     00 01 – Key Controller Set 1   1 – 58                00 01                                                                                                           Preset.
                        00 3A   Destination                                                                     3C    2     00 00 – Key Controller Set 4   Unipolar, Bipolar      00 00
            04    2     00 00 – Key Controller Set 1   0 = Preset, 1 = User, 00 00                                          00 01   Polarity
                        00 19   Curve Bank             2 = Library1, – 17=                                      3E    2     00 00 – Key Controller Set 4   −128 – +127            01 40
                                                       Library16, –                                                         01 7F   Ratio
                                                       25=Library24
                                                                                                       TOTAL SIZE = 64           40 (HEX)
            06    2     00 00 – Key Controller Set 1   0 – 31 (0 – 17 when   00 00
                        00 1F   Curve Type             Bank is set to                                  p = Part number
                                                       Preset)                                             0–F                   Part 1 – 16 (Normal, Drum, FM-X, AN-X)
            08    2     00 00 – Key Controller Set 1   0 – 127               00 05     Fixed to
                        00 7F   Curve Parameter 1                                      “0” except
                                                                                       when Bank                             Data                                                Default
                                                                                       is set to                            Range                                                 MSB/
                                                                                       Preset.        Address        Size   MSB/       Parameter Name          Description                     Notes
                                                                                                                                                                                  LSB
                                                                                                                             LSB
            0A    2     00 00 – Key Controller Set 1   0 – 127               00 00     Fixed to                                                                                  (HEX)
                                                                                                                            (HEX)
                        00 7F   Curve Parameter 2                                      “0” except
                                                                                       when Bank    1p 03 0c 00       2     00 00 – Part Mute              Off, On               00 00
                                                                                       is set to                            00 01
                                                                                       Preset.                  02    2     00 00 – Volume                 0 – 127               00 64      Available
            0C    2     00 00 – Key Controller Set 1   Unipolar, Bipolar     00 00                                          00 7F                                                           for Internal
                        00 01   Polarity                                                                        04    2     00 01 – Pan                    L63 – C – R63         00 40      Available
            0E    2     00 00 – Key Controller Set 1   −128 – +127           01 40                                          00 7F                                                           for Internal
                        01 7F   Ratio                                                                           06    2     00 00 – Reverb Send            0 – 127               00 00
            00    2     00 00 – Key Controller Set 2   Off, On               00 00                                          00 7F
                        00 01   Switch                                                                          08    2     00 00 – Variation Send         0 – 127               00 00
            12    2     00 01 – Key Controller Set 2   1 – 58                00 01                                          00 7F
                        00 3A   Destination                                                                     0A    2     00 00 – Dry Level              0 – 127               00 7F
            14    2     00 00 – Key Controller Set 2   0 = Preset, 1 = User, 00 00                                          00 7F
                        00 19   Curve Bank             2 = Library1, – 17=                                      0C    2     00 00 – Filter Cutoff          −64 – +63             00 40      This is not
                                                       Library16, –                                                         00 7F   Frequency                                               available for
                                                       25=Library24                                                                                                                         FM-X or AN-X
            16    2     00 00 – Key Controller Set 2   0 – 31 (0 – 17 when   00 00                                                                                                          when “Scene
                        00 1F   Curve Type             Bank is set to                                                                                                                       Mixing / AEG
                                                       Preset)                                                                                                                              Value Mode”
                                                                                                                                                                                            is set to
            18    2     00 00 – Key Controller Set 2   0 – 127               00 05     Fixed to
                                                                                                                                                                                            “Offset.”
                        00 7F   Curve Parameter 1                                      “0” except
                                                                                       when Bank                0E    2     00 00 – Filter Resonance/      −64 – +63             00 40      This is not
                                                                                       is set to                            00 7F   Width                                                   available for
                                                                                       Preset.                                                                                              FM-X or AN-X
                                                                                                                                                                                            when “Scene
            1A    2     00 00 – Key Controller Set 2   0 – 127               00 00     Fixed to
                                                                                                                                                                                            Mixing / AEG
                        00 7F   Curve Parameter 2                                      “0” except
                                                                                                                                                                                            Value Mode”
                                                                                       when Bank
                                                                                                                                                                                            is set to
                                                                                       is set to
                                                                                                                                                                                            “Offset.”
                                                                                       Preset.
                                                                                                                10    2     00 00 – FEG Depth              −64 – +63             00 40      This is not
            1C    2     00 00 – Key Controller Set 2   Unipolar, Bipolar     00 00
                                                                                                                            00 7F                                                           available for
                        00 01   Polarity
                                                                                                                                                                                            FM-X or AN-X
            1E    2     00 00 – Key Controller Set 2   −128 – +127           01 40                                                                                                          when “Scene
                        01 7F   Ratio                                                                                                                                                       Mixing / AEG
            00    2     00 00 – Key Controller Set 3   Off, On               00 00                                                                                                          Value Mode”
                        00 01   Switch                                                                                                                                                      is set to
                                                                                                                                                                                            “Offset.”
            22    2     00 01 – Key Controller Set 3   1 – 58                00 01
                        00 3A   Destination                                                                     12    2     00 00 – AEG Attack Time        −64 – +63             00 40      This is not
                                                                                                                            00 7F                                                           available for
            24    2     00 00 – Key Controller Set 3   0 = Preset, 1 = User, 00 00                                                                                                          AN-X when
                        00 19   Curve Bank             2 = Library1, – 17=                                                                                                                  “Scene
                                                       Library16, –                                                                                                                         Mixing / AEG
                                                       25=Library24                                                                                                                         Value Mode”
            26    2     00 00 – Key Controller Set 3   0 – 31 (0 – 17 when   00 00                                                                                                          is set to
                        00 1F   Curve Type             Bank is set to                                                                                                                       “Offset.”
                                                       Preset)




                                                                                                                                                                               MODX M Data List             244

                                                                                                                                                                           MIDI Data Table




                       Data                                                                                              Data
                                                                       Default                                                                                            Default
                      Range                                                                                             Range
                                                                        MSB/                                                                                               MSB/
Address        Size   MSB/       Parameter Name        Description                  Notes         Address        Size   MSB/       Parameter Name        Description                   Notes
                                                                        LSB                                                                                                LSB
                       LSB                                                                                               LSB
                                                                       (HEX)                                                                                              (HEX)
                      (HEX)                                                                                             (HEX)
          14    2     00 00 – AEG Decay Time       −64 – +63           00 40     This is not                2C    2     00 00 – AN-X AEG Release     1 [ms] – 62 [s]      01 20     This is
                      00 7F                                                      available for                          01 7F   Time                                                available only
                                                                                 AN-X when                                                                                          for AN-X
                                                                                 “Scene                                                                                             when “Scene
                                                                                 Mixing / AEG                                                                                       Mixing / AEG
                                                                                 Value Mode”                                                                                        Value Mode”
                                                                                 is set to                                                                                          is set to
                                                                                 “Offset.”                                                                                          “Absolute.”
          16    2     00 00 – AEG Sustain Level    −64 – +63           00 40     This is not                2E    2     00 00 – Keyboard Control     Off, On              00 00     Fixed to
                      00 7F                                                      available for                          00 01   Switch                                              “Off” for
                                                                                 AN-X when                                                                                          Part 9 or
                                                                                 “Scene                                                                                             later.
                                                                                 Mixing / AEG               30    2     00 08 – Swing                −120 – 0 – +120      01 00
                                                                                 Value Mode”                            01 78
                                                                                 is set to
                                                                                 “Offset.”                  32    2     00 00 – Arp Unit Multiply    50%, 66%, 75%,       00 03
                                                                                                                        00 0A                        100%, 133%,
          18    2     00 00 – AEG Release Time     −64 – +63           00 40     This is not                                                         150%, 200%,
                      00 7F                                                      available for                                                       266%, 300%,
                                                                                 AN-X when                                                           400%, common
                                                                                 “Scene
                                                                                 Mixing / AEG               34    2     00 00 – Arp Gate Time Rate 0 – 200%               00 64
                                                                                 Value Mode”                            01 48
                                                                                 is set to                  36    2     00 00 – Arp Velocity Rate    0 – 200%             00 64
                                                                                 “Offset.”                              01 48
          1A    2     00 00 – FM-X Filter Cutoff   0 – 1023            07 7F     This is                    38    2     00 01 – Motion Seq           −127 – +127          01 00
                      07 7F   Frequency                                          available only                         01 7F   Amplitude Part
                                                                                 for FM-X                                       Offset
                                                                                 when “Scene
                                                                                                            3A    2     00 0E – Motion Seq Pulse     −100, −98, – 0, –    00 40
                                                                                 Mixing / AEG
                                                                                                                        00 72   Shape Part Offset    +98, +100
                                                                                 Value Mode”
                                                                                 is set to                  3C    2     00 01 – Motion Seq           −127 – +127          01 00
                                                                                 “Absolute.”                            01 7F   Smoothness Part
                                                                                                                                Offset
          1C    2     00 00 – FM-X Filter          0 – 127             00 0A     This is
                      00 7F   Resonance/Width                                    available only             3E    2     00 00 – Motion Seq Random 0 – 127                 00 00
                                                                                 for FM-X                               00 7F
                                                                                 when “Scene                40    2     00 00 – MIDI Volume          0 – 127              00 64     Available
                                                                                 Mixing / AEG                           00 7F                                                       for External
                                                                                 Value Mode”
                                                                                 is set to                  42    2     00 00 – MIDI Pan             L64 – C – R63        00 40     Available
                                                                                 “Absolute.”                            00 7F                                                       for External

          1E    2     00 00 – FM-X FEG Depth       −64 – +63           00 68     This is                    44    2     00 00 – Note Limit Low       C-2 – G8             00 00     Available
                      00 7F                                                      available only                         00 7F                                                       for External
                                                                                 for FM-X                   46    2     00 00 – Note Limit High      C-2 – G8             00 7F     Available
                                                                                 when “Scene                            00 7F                                                       for External
                                                                                 Mixing / AEG
                                                                                                            48    2     00 00 – Note Shift           −48 – +48            00 40     Available
                                                                                 Value Mode”
                                                                                                                        00 70                        [semitones]                    for External
                                                                                 is set to
                                                                                 “Absolute.”                4A    2     00 00 – Zone Note Limit      C-2 – G8             00 00     Available
                                                                                                                        00 7F   Low                                                 for External
          20    2     00 00 – AN-X Filter Cutoff   14.3 – 21172.5      07 7F     This is
                      07 7F   Frequency            [Hz]                          available only             4C    2     00 00 – Zone Note Limit      C-2 – G8             00 7F     Available
                                                                                 for AN-X                               00 7F   High                                                for External
                                                                                 when “Scene                4E    2     00 00 – Zone Note Shift      −47 – +47            00 40     Available
                                                                                 Mixing / AEG                           00 6F                        [semitones]                    for External
                                                                                 Value Mode”
                                                                                 is set to        TOTAL SIZE = 80            50 (HEX)
                                                                                 “Absolute.”      p = Part number
          22    2     00 00 – AN-X Filter          −6 – +42 [dB],      00 00     This is              0–F                    Part 1 – 16 (Normal, Drum, FM-X, AN-X)
                      01 7F   Resonance            0.1875 [dB] step              available only   c = Scene number
                                                                                 for AN-X             0–7                    Scene 1 – 8
                                                                                 when “Scene
                                                                                 Mixing / AEG
                                                                                 Value Mode”
                                                                                 is set to
                                                                                 “Absolute.”
          24    2     00 40 – AN-X FEG Depth       −9600 – +9600       02 00     This is
                      03 40                        [cent], 50 [cent]             available only
                                                   step                          for AN-X
                                                                                 when “Scene
                                                                                 Mixing / AEG
                                                                                 Value Mode”
                                                                                 is set to
                                                                                 “Absolute.”
          26    2     00 00 – AN-X AEG Attack      1 [ms] – 62 [s]     00 00     This is
                      01 7F   Time                                               available only
                                                                                 for AN-X
                                                                                 when “Scene
                                                                                 Mixing / AEG
                                                                                 Value Mode”
                                                                                 is set to
                                                                                 “Absolute.”
          28    2     00 00 – AN-X AEG Decay       1 [ms] – 62 [s]     01 20     This is
                      01 7F   Time                                               available only
                                                                                 for AN-X
                                                                                 when “Scene
                                                                                 Mixing / AEG
                                                                                 Value Mode”
                                                                                 is set to
                                                                                 “Absolute.”
          2A    2     00 00 – AN-X AEG Sustain     0 – 511             03 7F     This is
                      03 7F   Level                                              available only
                                                                                 for AN-X
```

#### Normal Part Element

```text
                                                                                 when “Scene
                                                                                 Mixing / AEG
                                                                                 Value Mode”
                                                                                 is set to
                                                                                 “Absolute.”




                                                                                                                                                                         MODX M Data List            245

                                                                                                                                                                                   MIDI Data Table




                          Range                                                   Default                                      Range                                                 Default
  Address        Size                   Parameter Name             Description                Notes      Address        Size               Parameter Name          Description                    Notes
                          (HEX)                                                   (HEX)                                        (HEX)                                                  (HEX)
1p 04 0k 00       1     00, 20 – 7E Assignable Knob 1       0, 32 – 126 (ASCII) Assign                 1p 06 L0 00       1     00 – 01 Lane Switch            Off, On                00
                                    Name 1                                      1-8                                01    1     00 – 01 Lane FX Receive        Off, On                01
            01    1     00, 20 – 7E Assignable Knob 1       0, 32 – 126 (ASCII) (same                              02    1     00 – 01 Lane Trigger Receive   Off, On                00
                                    Name 2                                      as the
                                                                                knob                               03    1     00 – 01 Lane Loop              Off, On                01
            02    1     00, 20 – 7E Assignable Knob 1       0, 32 – 126 (ASCII) number)
                                    Name 3                                                                TOTAL SIZE = 4
            03    1     00, 20 – 7E Assignable Knob 1       0, 32 – 126 (ASCII)                           p = Part number
                                    Name 4                                                                    00 – 0F               Part 1 – 16 (Normal, Drum, FM-X, AN-X)
            04    1     00, 20 – 7E Assignable Knob 1       0, 32 – 126 (ASCII)                           L = Lane number
                                    Name 5                                                                    00 – 03               Lane 1 – 4
            05    1     00, 20 – 7E Assignable Knob 1       0, 32 – 126 (ASCII)
                                    Name 6
            06    1     00, 20 – 7E Assignable Knob 1       0, 32 – 126 (ASCII)                                                 Data                                               Default
                                    Name 7                                                                                     Range                                                MSB/
                                                                                                         Address        Size   MSB/        Parameter Name         Description                   Notes
            07    1     00, 20 – 7E Assignable Knob 1       0, 32 – 126 (ASCII)                                                                                                     LSB
                                                                                                                                LSB
                                    Name 8                                                                                                                                         (HEX)
                                                                                                                               (HEX)
            08    1     00, 20 – 7E Assignable Knob 1       0, 32 – 126 (ASCII)                        1p 07 L0 00       2     00 00 – Lane Sync               Off, Tempo,      00 00        Lane 1 is
                                    Name 9                                                                                     00 04                           Beat, Arp, Lane1              not
            09    1     00, 20 – 7E Assignable Knob 1       0, 32 – 126 (ASCII)                                                                                                              available for
                                    Name 10                                                                                                                                                  Lane 1.
            0A    1     00, 20 – 7E Assignable Knob 1       0, 32 – 126 (ASCII)                                    02    2     00 00 – Lane Speed              0 – 127             00 3F     This is
                                    Name 11                                                                                    00 7F                                                         available
                                                                                                                                                                                             only when
            0B    1     00, 20 – 7E Assignable Knob 1       0, 32 – 126 (ASCII)                                                                                                              Sync is set
                                    Name 12                                                                                                                                                  to Off.
            0C    1     00, 20 – 7E Assignable Knob 1       0, 32 – 126 (ASCII)                                    04    2     00 00 – Lane Unit Multiply      50%, 66%, 75%, 00 03          This is not
                                    Name 13                                                                                    00 12                           100%, 133%,                   available
            0D    1     00, 20 – 7E Assignable Knob 1       0, 32 – 126 (ASCII)                                                                                150%, 200%,                   when Sync
                                    Name 14                                                                                                                    266%, 300%,                   is set to Off.
            0E    1     00, 20 – 7E Assignable Knob 1       0, 32 – 126 (ASCII)                                                                                400%, 600%,
                                    Name 15                                                                                                                    800%, 1200%,
                                                                                                                                                               1600%, 2400%,
            0F    1     00, 20 – 7E Assignable Knob 1       0, 32 – 126 (ASCII)                                                                                3200%, 6400%,
                                    Name 16                                                                                                                    Common, Arp
   TOTAL SIZE = 16           10 (HEX)                                                                              06    2     00 00 – Lane Key On Reset       Off, Each-On,       00 00     This is not
   p = Part number                                                                                                             00 02                           1st-On                        available
       00 – 0F               Part 1 – 16 (Normal, Drum, FM-X, AN-X)                                                                                                                          when Sync
                                                                                                                                                                                             is set to
   k = knob number                                                                                                                                                                           Arp.
       00 – 07               Knob 1 – 8
                                                                                                                   08    2     00 01 – Lane Velocity Limit Low 1 – 127             00 01
                                                                                                                               00 7F
                                                                                                                   0A    2     00 01 – Lane Velocity Limit     1 – 127             00 7F
                         Data                                                     Default                                      00 7F   High
                        Range                                                      MSB/
  Address        Size   MSB/       Parameter Name              Description                   Notes                 0C    2     00 00 – Lane Key On Delay       0 – 127             00 00
                                                                                   LSB
                         LSB                                                                                                   00 7F   Time Length
                                                                                  (HEX)
                        (HEX)
                                                                                                                   0E    2     00 00 – Lane Key On Delay       0 – 32              00 00
1p 05 bb 00       2     00 00 – Controller Set           Off, On                  00 00                                        00 20   Step Length
                        00 01   Switch
                                                                                                                   10    2     00 00 – Lane Fade In Time       0 – 127             00 00
            02    2     00 00 – Controller Set           0 – 39 (Refer to         00 01                                        00 7F   Length
                        00 27   Source                   Controller Box Source
                                                                                                                   12    2     00 00 – Lane Fade In Step       0 – 32              00 00
                                                         of Control List)
                                                                                                                               00 20   Length
            04    2     00 01 – Controller Set           1 – 413 (Refer to        00 01
                        03 1D Destination                Controller Box                                   TOTAL SIZE = 20           14 (HEX)
                                                         Destination of Control                           p = Part number
                                                         List)                                                00 – 0F               Part 1 – 16 (Normal, Drum, FM-X, AN-X)
            06    2     00 00 – Controller Set Curve 0 = Preset, 1 = User, 2 00 00                        L = Lane number
                        00 19   Bank                 = Library1, – 17=                                        00 – 03               Lane 1 – 4
                                                     Library16, –
                                                     25=Library24
            08    2     00 00 – Controller Set Curve 0 – 31 (0 – 17 when          00 00
                                                                                                                                Data
                        00 1F   Type                 Bank is set to Preset)                                                                                                        Default
                                                                                                                               Range                                                MSB/
            0A    2     00 00 – Controller Set Curve 0 – 127                      00 05     Fixed to     Address        Size   MSB/        Parameter Name         Description                   Notes
                                                                                                                                                                                    LSB
                        00 7F   Parameter 1                                                 “0”                                 LSB                                                (HEX)
                                                                                            except                             (HEX)
                                                                                            when       1p 08 Lm 00       2     00 00 – Lane Motion Seq         0 – 127             00 7F
                                                                                            Bank is                            00 7F   Amplitude
                                                                                            set to
                                                                                            Preset.                02    2     00 00 – Lane Motion Seq         0 – 127             00 00
                                                                                                                               00 7F   Smoothness
            0C    2     00 00 – Controller Set Curve 0 – 127                      00 00     Fixed to
                        00 7F   Parameter 2                                                 “0”                    04    2     00 00 – Lane Motion Seq         1 – 16              00 0F
                                                                                            except                             00 0F   Length
                                                                                            when                   06    2     00 00 – Lane Motion Seq         Unipolar, Bipolar 00 00
                                                                                            Bank is                            00 01   Polarity
                                                                                            set to
                                                                                                                   08    2     00 01 – Motion Seq Grid         60, 80, 120, 160, 00 03
                                                                                            Preset.
                                                                                                                               00 07                           240, 320, 480
            0E    2     00 00 – Controller Set           Unipolar, Bipolar        00 00
                                                                                                                   0A    2     00 00 – Lane Motion Seq Loop    1 – 16              00 00     This is not
                        00 01   Polarity
                                                                                                                               00 0F   Start                                                 available
            10    2     00 00 – Controller Set Ratio     −128 – +127              01 40                                                                                                      when Loop
                        01 7F                                                                                                                                                                is set to Off.
                                                                                                                                                                                             Loop Start
   TOTAL SIZE = 18           12 (HEX)                                                                                                                                                        is less than
   p = Part number                                                                                                                                                                           or equal to
       00 – 0F               Part 1 – 16 (Normal, Drum, FM-X, AN-X)                                                                                                                          Length.
   bb = box number                                                                                                 0C    2     00 00   reserved                                    00 00
       00 – 7F               Controller Box 1 – 32                                                                 0E    2     00 00 – Lane Motion Seq Step 1 0 – 127              00 40
                                                                                                                               00 7F   Value
                                                                                                                   10    2     00 00 – Lane Motion Seq Step 2 0 – 127              00 40
                                                                                                                               00 7F   Value
                                                                                                                   12    2     00 00 – Lane Motion Seq Step 3 0 – 127              00 40
                                                                                                                               00 7F   Value
                                                                                                                   14    2     00 00 – Lane Motion Seq Step 4 0 – 127              00 40
                                                                                                                               00 7F   Value
                                                                                                                   16    2     00 00 – Lane Motion Seq Step 5 0 – 127              00 40
                                                                                                                               00 7F   Value




                                                                                                                                                                                 MODX M Data List             246

                                                                                                                                                                  MIDI Data Table




                       Data                                                                                      Data
                                                                        Default                                                                                   Default
                      Range                                                                                     Range
                                                                         MSB/                                                                                      MSB/
Address        Size   MSB/       Parameter Name         Description               Notes   Address        Size   MSB/       Parameter Name         Description               Notes
                                                                         LSB                                                                                       LSB
                       LSB                                                                                       LSB
                                                                        (HEX)                                                                                     (HEX)
                      (HEX)                                                                                     (HEX)
          18    2     00 00 – Lane Motion Seq Step 6 0 – 127            00 40                       64    2     00 00 – Lane Motion Seq Step    Off, On           00 00
                      00 7F   Value                                                                             00 01   Curve B Shape Control
          1A    2     00 00 – Lane Motion Seq Step 7 0 – 127            00 40                                           SW2
                      00 7F   Value                                                       TOTAL SIZE = 102           66 (HEX)
          1C    2     00 00 – Lane Motion Seq Step 8 0 – 127            00 40             p = Part number
                      00 7F   Value                                                           00 – 0F               Part 1 – 16 (Normal, Drum, FM-X, AN-X)
          1E    2     00 00 – Lane Motion Seq Step 9 0 – 127            00 40             L = Lane number
                      00 7F   Value                                                           00 – 03               Lane 1 – 4
          20    2     00 00 – Lane Motion Seq Step    0 – 127           00 40             m = sequence number
                      00 7F   10 Value                                                        0–7             Sequence 1 – 8
          22    2     00 00 – Lane Motion Seq Step    0 – 127           00 40
                      00 7F   11 Value
          24    2     00 00 – Lane Motion Seq Step    0 – 127           00 40
                      00 7F   12 Value
          26    2     00 00 – Lane Motion Seq Step    0 – 127           00 40
                      00 7F   13 Value
          28    2     00 00 – Lane Motion Seq Step    0 – 127           00 40
                      00 7F   14 Value
          2A    2     00 00 – Lane Motion Seq Step    0 – 127           00 40
                      00 7F   15 Value
          2C    2     00 00 – Lane Motion Seq Step    0 – 127           00 40
                      00 7F   16 Value
          2E    2     00 00 – Lane Motion Seq Step 1 A, B, Reverse A, 00 00
                      00 03   Type                   Reverse B
          30    2     00 00 – Lane Motion Seq Step 2 A, B, Reverse A, 00 00
                      00 03   Type                   Reverse B
          32    2     00 00 – Lane Motion Seq Step 3 A, B, Reverse A, 00 00
                      00 03   Type                   Reverse B
          34    2     00 00 – Lane Motion Seq Step 4 A, B, Reverse A, 00 00
                      00 03   Type                   Reverse B
          36    2     00 00 – Lane Motion Seq Step 5 A, B, Reverse A, 00 00
                      00 03   Type                   Reverse B
          38    2     00 00 – Lane Motion Seq Step 6 A, B, Reverse A, 00 00
                      00 03   Type                   Reverse B
          3A    2     00 00 – Lane Motion Seq Step 7 A, B, Reverse A, 00 00
                      00 03   Type                   Reverse B
          3C    2     00 00 – Lane Motion Seq Step 8 A, B, Reverse A, 00 00
                      00 03   Type                   Reverse B
          3E    2     00 00 – Lane Motion Seq Step 9 A, B, Reverse A, 00 00
                      00 03   Type                   Reverse B
          40    2     00 00 – Lane Motion Seq Step    A, B, Reverse A, 00 00
                      00 03   10 Type                 Reverse B
          42    2     00 00 – Lane Motion Seq Step    A, B, Reverse A, 00 00
                      00 03   11 Type                 Reverse B
          44    2     00 00 – Lane Motion Seq Step    A, B, Reverse A, 00 00
                      00 03   12 Type                 Reverse B
          46    2     00 00 – Lane Motion Seq Step    A, B, Reverse A, 00 00
                      00 03   13 Type                 Reverse B
          48    2     00 00 – Lane Motion Seq Step    A, B, Reverse A, 00 00
                      00 03   14 Type                 Reverse B
          4A    2     00 00 – Lane Motion Seq Step    A, B, Reverse A, 00 00
                      00 03   15 Type                 Reverse B
          4C    2     00 00 – Lane Motion Seq Step    A, B, Reverse A, 00 00
                      00 03   16 Type                 Reverse B
          4E    2     00 00 – Lane Motion Seq Step    0 = Preset, 1 =   00 00
                      00 19   Curve A Bank            User, 2 =
                                                      Library1, – 17=
                                                      Library16, –
                                                      25=Library24
          50    2     00 00 – Lane Motion Seq Step    0 – 31 (0 – 17   00 00
                      00 1F   Curve A Type            when Bank is set
                                                      to Preset)
          52    2     00 00 – Lane Motion Seq Step    0 – 127           00 05
                      00 7F   Curve A Parameter 1
          54    2     00 00 – Lane Motion Seq Step    0 – 127           00 00
                      00 7F   Curve A Parameter 2
          56    2     00 00 – Lane Motion Seq Step    Off, On           00 01
                      00 01   Curve A Shape Control
                              SW1
          58    2     00 00 – Lane Motion Seq Step    Off, On           00 00
                      00 01   Curve A Shape Control
                              SW2
          5A    2     00 00 – Lane Motion Seq Step    0 = Preset, 1 =   00 00
                      00 19   Curve B Bank            User, 2 =
                                                      Library1, – 17=
                                                      Library16, –
                                                      25=Library24
          5C    2     00 00 – Lane Motion Seq Step    0 – 31 (0 – 17   00 00
                      00 1F   Curve B Type            when Bank is set
                                                      to Preset)
          5E    2     00 00 – Lane Motion Seq Step    0 – 127           00 05
                      00 7F   Curve B Parameter 1
          60    2     00 00 – Lane Motion Seq Step    0 – 127           00 00
                      00 7F   Curve B Parameter 2
          62    2     00 00 – Lane Motion Seq Step    Off, On           00 01
                      00 01   Curve B Shape Control
                              SW1




                                                                                                                                                                MODX M Data List    247

                                                                                                                                                                                          MIDI Data Table



MIDI PARAMETER CHANGE TABLE
(NORMAL PART ELEMENT)     Group Number =7F 1C, Model ID = 0D

                         Range                                                        Default                                      Data
   Address        Size                   Parameter Name              Description                  Notes                                                                                    Default
                         (HEX)                                                         (HEX)                                      Range                                                     MSB/
                                                                                                            Address        Size   MSB/       Parameter Name            Description                      Notes
2p 00 ee 00        1     00 – 01 Element Switch                    Off, On            01                                                                                                    LSB
```

## 2. Preset Waveform List (AWM2)

**Correção da contagem:** o PDF fornecido enumera waveforms até **7.647**, e não apenas 6.347. A lista abaixo contém 7224 registros extraídos; 423 números requerem revisão manual.

### Bass (136 registros extraídos)

| No. | Waveform Name | Subcategory |
|---:|---|---|
| 849 | Acoustic1 Med | ABass |
| 850 | Acoustic1 Hard | ABass |
| 851 | Acoustic1 Harmonics | ABass |
| 852 | Acoustic1 Dead | ABass |
| 853 | Acoustic1 FX1 | ABass |
| 854 | Acoustic1 FX2 | ABass |
| 855 | Acoustic1 Med+ | ABass |
| 856 | Acoustic1 Hard+ | ABass |
| 857 | Acoustic1 Med- | ABass |
| 858 | Acoustic1 Hard- | ABass |
| 859 | Acoustic2 Soft | ABass |
| 860 | Acoustic2 Hard | ABass |
| 861 | Acoustic2 Soft Offset | ABass |
| 862 | Acoustic2 Hard Offset | ABass |
| 863 | Acoustic2 Dead | ABass |
| 864 | Pick Open | EBass |
| 865 | Pick Harmonics | EBass |
| 866 | Pick Mute | EBass |
| 867 | Pick Dead | EBass |
| 868 | Pick Open+ | EBass |
| 869 | Pick Mute+ | EBass |
| 870 | Pick Open- | EBass |
| 871 | Pick Mute- | EBass |
| 872 | Pick Rndwound1 Med | EBass |
| 873 | Pick Rndwound1 Hard | EBass |
| 874 | Pick Rndwound1 Med+ | EBass |
| 875 | Pick Rndwound1 Hard+ | EBass |
| 876 | Pick Rndwound1 Med- | EBass |
| 877 | Pick Rndwound1 Hard- | EBass |
| 878 | Pick Rndwound2 Open | EBass |
| 879 | Pick Rndwound2 Open+ | EBass |
| 880 | Pick Rndwound2 Open- | EBass |
| 881 | Pick Rndwound2 Mute | EBass |
| 882 | Pick Rndwound2 Mute+ | EBass |
| 883 | Pick Rndwound2 Mute- | EBass |
| 884 | Pick Rndwound2 Dead | EBass |
| 885 | Pick Rndwound2 Harm | EBass |
| 886 | Pick Rndwound2 FX | EBass |
| 887 | Pick Flatwound | EBass |
| 888 | Pick Flatwound+ | EBass |
| 889 | Pick Flatwound- | EBass |
| 890 | Finger Med | EBass |
| 891 | Finger Hard | EBass |
| 892 | Finger Harmonics | EBass |
| 893 | Finger Med+ | EBass |
| 894 | Finger Hard+ | EBass |
| 895 | Finger Med- | EBass |
| 896 | Finger Hard- | EBass |
| 897 | Finger Dead | EBass |
| 898 | Finger Rndwound Soft | EBass |
| 899 | Finger Rndwound Soft+ | EBass |
| 900 | Finger Rndwound Soft- | EBass |
| 901 | Finger Rndwound Hard | EBass |
| 902 | Finger Rndwound Hard+ | EBass |
| 903 | Finger Rndwound Hard- | EBass |
| 904 | Finger Rndwound Dead | EBass |
| 905 | Finger Rndwound Harm | EBass |
| 906 | Thumb Pull Hard | EBass |
| 907 | Thumb Hard | EBass |
| 908 | Thumb Harmonics | EBass |
| 909 | Thumb Soft | EBass |
| 910 | Thumb Dead | EBass |
| 911 | Pull Dead | EBass |
| 912 | Fretless | EBass |
| 913 | Fretless Harmonics | EBass |
| 914 | Fretless+ | EBass |
| 915 | Fretless- | EBass |
| 916 | Fretless Dead | EBass |
| 917 | Electric Bass FX | EBass |
| 2403 | 3o3 Saw | SynBs |
| 2404 | 3o3 Saw2 | SynBs |
| 2405 | 3o3 Square | SynBs |
| 2406 | Mini Bass1 | SynBs |
| 2407 | Mini Bass1 Offset | SynBs |
| 2408 | Mini Bass2 | SynBs |
| 2409 | Mini Bass2 Offset | SynBs |
| 2410 | Mini Bass3a | SynBs |
| 2411 | Mini Bass3b | SynBs |
| 2412 | Mini Bass3c | SynBs |
| 2413 | Q Synbass | SynBs |
| 2414 | Q Synbass Offset | SynBs |
| 2415 | Punch | SynBs |
| 2416 | Punch Offset | SynBs |
| 2417 | Synth Bass1 | SynBs |
| 2418 | Synth Bass2 | SynBs |
| 2419 | Brip Bass | SynBs |
| 2420 | Brip Bass Offset | SynBs |
| 2421 | Klick Bass | SynBs |
| 2422 | Klick Bass Offset | SynBs |
| 2423 | Puls Bass | SynBs |
| 2424 | Puls Bass Offset | SynBs |
| 2425 | Dirty Perc | SynBs |
| 2426 | Short Uni | SynBs |
| 2427 | Short Uni Offset | SynBs |
| 2428 | Noise Bass | SynBs |
| 2429 | Noise Bass Offset | SynBs |
| 2430 | Mg Bass1 | SynBs |
| 2431 | Mg Bass1 Offset | SynBs |
| 2432 | Mg Bass2 | SynBs |
| 2433 | Mg Bass2 Offset | SynBs |
| 2434 | Mg Bass3 | SynBs |
| 2435 | Mg Bass3 Offset | SynBs |
| 2436 | Mod Bass | SynBs |
| 2437 | Analog Bass1 | SynBs |
| 2438 | Analog Bass1 Offset | SynBs |
| 2439 | Analog Bass2 | SynBs |
| 2440 | Analog Bass2 Offset | SynBs |
| 2441 | Analog Bass3 | SynBs |
| 2442 | Analog Bass4 | SynBs |
| 2443 | Analog Bass4 Offset | SynBs |
| 2444 | Analog Bass5 | SynBs |
| 2445 | Analog Bass5 Offset | SynBs |
| 2446 | Analog Bass6 | SynBs |
| 2447 | Analog Bass6 Offset | SynBs |
| 2448 | UniBass | SynBs |
| 2449 | UniBass Offset | SynBs |
| 2450 | T8 Kick Bass | SynBs |
| 2451 | T8 Kick Bass Offset | SynBs |
| 2452 | FM Bass1 | SynBs |
| 2453 | FM Bass2 | SynBs |
| 2454 | FM Bass3 | SynBs |
| 2455 | FM Bass4 | SynBs |
| 2456 | FM Bass5 | SynBs |
| 2457 | FM Bass6 | SynBs |
| 2458 | Lately-S | SynBs |
| 2459 | Lately-L | SynBs |
| 2460 | Seq Bass | SynBs |
| 2461 | JP Short Seq St | SynBs |
| 2462 | JP Short Seq L | SynBs |
| 2463 | JP Short Seq R | SynBs |
| 2464 | Sharp Perc St | SynBs |
| 2465 | Sharp Perc L | SynBs |
| 2466 | Sharp Perc R | SynBs |
| 2467 | Short Stepper St | SynBs |
| 2468 | Short Stepper L | SynBs |
| 2469 | Short Stepper R | SynBs |

### Brass (279 registros extraídos)

| No. | Waveform Name | Subcategory |
|---:|---|---|
| 1292 | Trumpet1 Med | Solo |
| 1293 | Trumpet1 Hard | Solo |
| 1294 | Trumpet1 Med Offset | Solo |
| 1295 | Trumpet1 Hard Offset | Solo |
| 1296 | Trumpet2 | Solo |
| 1297 | Trumpet2+ | Solo |
| 1298 | Trumpet2- | Solo |
| 1299 | Trumpet2 Offset | Solo |
| 1300 | Trumpet3 p | Solo |
| 1301 | Trumpet3 p Offset | Solo |
| 1302 | Trumpet3 mp | Solo |
| 1303 | Trumpet3 mp Offset | Solo |
| 1304 | Trumpet3 mf | Solo |
| 1305 | Trumpet3 mf Offset | Solo |
| 1306 | Trumpet3 f | Solo |
| 1307 | Trumpet3 f Offset | Solo |
| 1308 | Trumpet3 ff | Solo |
| 1309 | Trumpet3 ff Offset | Solo |
| 1310 | Trumpet3 Sw | Solo |
| 1311 | Trumpet3 Sw Offset | Solo |
| 1312 | Trumpet Mute | Solo |
| 1313 | Trumpet Mute Offset | Solo |
| 1314 | Soft Trumpet Soft | Solo |
| 1315 | Soft Trumpet Soft+ | Solo |
| 1316 | Soft Trumpet Soft- | Solo |
| 1317 | Soft Trumpet Soft Offset | Solo |
| 1318 | Soft Trumpet Med | Solo |
| 1319 | Soft Trumpet Med+ | Solo |
| 1320 | Soft Trumpet Med- | Solo |
| 1321 | Soft Trumpet Med Offset | Solo |
| 1322 | Trumpet Vib Soft | Solo |
| 1323 | Trumpet Vib Soft+ | Solo |
| 1324 | Trumpet Vib Soft- | Solo |
| 1325 | Trumpet Vib Soft Offset | Solo |
| 1326 | Trumpet Vib Med | Solo |
| 1327 | Trumpet Vib Med+ | Solo |
| 1328 | Trumpet Vib Med- | Solo |
| 1329 | Trumpet Vib Med Offset | Solo |
| 1330 | Trumpet Vib Hard | Solo |
| 1331 | Trumpet Vib Hard+ | Solo |
| 1332 | Trumpet Vib Hard- | Solo |
| 1333 | Trumpet Vib Hard Offset | Solo |
| 1334 | Trumpet Shake | Solo |
| 1335 | Trumpet Shake+ | Solo |
| 1336 | Trumpet Shake- | Solo |
| 1337 | Trumpet Shake Offset | Solo |
| 1338 | Piccolo Tp pp | Solo |
| 1339 | Piccolo Tp pp Offset | Solo |
| 1340 | Piccolo Tp p | Solo |
| 1341 | Piccolo Tp p Offset | Solo |
| 1342 | Piccolo Tp mp | Solo |
| 1343 | Piccolo Tp mp Offset | Solo |
| 1344 | Piccolo Tp mf | Solo |
| 1345 | Piccolo Tp mf Offset | Solo |
| 1346 | Piccolo Tp f | Solo |
| 1347 | Piccolo Tp f Offset | Solo |
| 1348 | Piccolo Tp Sw | Solo |
| 1349 | Piccolo Tp Sw Offset | Solo |
| 1350 | Trombone1 | Solo |
| 1351 | Trombone1- | Solo |
| 1352 | Trombone1 Offset | Solo |
| 1353 | Trombone1- Offset | Solo |
| 1354 | Trombone2 | Solo |
| 1355 | Trombone2 Offset | Solo |
| 1356 | Trombone3 p | Solo |
| 1357 | Trombone3 p Offset | Solo |
| 1358 | Trombone3 mp | Solo |
| 1359 | Trombone3 mp Offset | Solo |
| 1360 | Trombone3 mf | Solo |
| 1361 | Trombone3 mf Offset | Solo |
| 1362 | Trombone3 f | Solo |
| 1363 | Trombone3 f Offset | Solo |
| 1364 | Trombone3 ff | Solo |
| 1365 | Trombone3 ff Offset | Solo |
| 1366 | Trombone3 Sw | Solo |
| 1367 | Trombone3 Sw Offset | Solo |
| 1368 | Soft Trombone | Solo |
| 1369 | Soft Trombone Offset | Solo |
| 1370 | Bass Trombone mp | Solo |
| 1371 | Bass Trombone mp Offset | Solo |
| 1372 | Bass Trombone mf | Solo |
| 1373 | Bass Trombone mf Offset | Solo |
| 1374 | Bass Trombone f | Solo |
| 1375 | Bass Trombone f Offset | Solo |
| 1376 | Bass Trombone ff | Solo |
| 1377 | Bass Trombone ff Offset | Solo |
| 1378 | Bass Trombone fff | Solo |
| 1379 | Bass Trombone fff Offset | Solo |
| 1380 | Bass Trombone Sw | Solo |
| 1381 | Bass Trombone Sw Offset | Solo |
| 1382 | Soft Flugelhorn | Solo |
| 1383 | Soft Flugelhorn- | Solo |
| 1384 | Soft Flugelhorn Offset | Solo |
| 1385 | Soft Flugelhorn- Offset | Solo |
| 1386 | Flugelhorn1 | Solo |
| 1387 | Flugelhorn1 Offset | Solo |
| 1388 | Flugelhorn2 | Solo |
| 1389 | Flugelhorn2+ | Solo |
| 1390 | Flugelhorn2- | Solo |
| 1391 | Flugelhorn2 Offset | Solo |
| 1392 | French Horn1 | Solo |
| 1393 | French Horn1+ | Solo |
| 1394 | French Horn1- | Solo |
| 1395 | French Horn1 Offset | Solo |
| 1396 | French Horn1+ Offset | Solo |
| 1397 | French Horn1- Offset | Solo |
| 1398 | French Horn2 mp | Solo |
| 1399 | French Horn2 mp Offset | Solo |
| 1400 | French Horn2 mf | Solo |
| 1401 | French Horn2 mf Offset | Solo |
| 1402 | French Horn2 f | Solo |
| 1403 | French Horn2 f Offset | Solo |
| 1404 | French Horn2 ff | Solo |
| 1405 | French Horn2 ff Offset | Solo |
| 1406 | French Horn2 fff | Solo |
| 1407 | French Horn2 fff Offset | Solo |
| 1408 | French Horn2 Sw | Solo |
| 1409 | French Horn2 Sw Offset | Solo |
| 1410 | Euphonium p St | Solo |
| 1411 | Euphonium p St Offset | Solo |
| 1412 | Euphonium mp St | Solo |
| 1413 | Euphonium mp St Offset | Solo |
| 1414 | Euphonium mf St | Solo |
| 1415 | Euphonium mf St Offset | Solo |
| 1416 | Euphonium f St | Solo |
| 1417 | Euphonium f St Offset | Solo |
| 1418 | Euphonium ff St | Solo |
| 1419 | Euphonium ff St Offset | Solo |
| 1420 | Euphonium Sw St | Solo |
| 1421 | Euphonium Sw St Offset | Solo |
| 1422 | Tuba | Solo |
| 1423 | Tuba Lp | Solo |
| 1424 | SectionHorns p St | Ensem |
| 1425 | SectionHorns p St Offset | Ensem |
| 1426 | SectionHorns mp St | Ensem |
| 1427 | SectionHorns mp St Offset | Ensem |
| 1428 | SectionHorns mf St | Ensem |
| 1429 | SectionHorns mf St Offset | Ensem |
| 1430 | SectionHorns f St | Ensem |
| 1431 | SectionHorns f St Offset | Ensem |
| 1432 | SectionHorns ff St | Ensem |
| 1433 | SectionHorns ff St Offset | Ensem |
| 1434 | Brass Sect1 St | Ensem |
| 1435 | Brass Sect1 St+ | Ensem |
| 1436 | Brass Sect1 St- | Ensem |
| 1437 | Brass Sect1 L | Ensem |
| 1438 | Brass Sect1 L+ | Ensem |
| 1439 | Brass Sect1 L- | Ensem |
| 1440 | Brass Sect1 R | Ensem |
| 1441 | Brass Sect1 R+ | Ensem |
| 1442 | Brass Sect1 R- | Ensem |
| 1443 | Brass Sect1 St Offset | Ensem |
| 1444 | Brass Sect1 St+ Offset | Ensem |
| 1445 | Brass Sect1 St- Offset | Ensem |
| 1446 | Brass Sect1 L Offset | Ensem |
| 1447 | Brass Sect1 L+ Offset | Ensem |
| 1448 | Brass Sect1 L- Offset | Ensem |
| 1449 | Brass Sect1 R Offset | Ensem |
| 1450 | Brass Sect1 R+ Offset | Ensem |
| 1451 | Brass Sect1 R- Offset | Ensem |
| 1452 | Brass Sect Fall | Ensem |
| 1453 | Brass Sect2 Soft St | Ensem |
| 1454 | Brass Sect2 Soft St+ | Ensem |
| 1455 | Brass Sect2 Soft St- | Ensem |
| 1456 | Brass Sect2 Soft L | Ensem |
| 1457 | Brass Sect2 Soft L+ | Ensem |
| 1458 | Brass Sect2 Soft L- | Ensem |
| 1459 | Brass Sect2 Soft R | Ensem |
| 1460 | Brass Sect2 Soft R+ | Ensem |
| 1461 | Brass Sect2 Soft R- | Ensem |
| 1462 | Brass Sect2 Soft St Offset | Ensem |
| 1463 | Brass Sect2 Soft L Offset | Ensem |
| 1464 | Brass Sect2 Soft R Offset | Ensem |
| 1465 | Brass Sect2 Med St | Ensem |
| 1466 | Brass Sect2 Med St+ | Ensem |
| 1467 | Brass Sect2 Med St- | Ensem |
| 1468 | Brass Sect2 Med L | Ensem |
| 1469 | Brass Sect2 Med L+ | Ensem |
| 1470 | Brass Sect2 Med L- | Ensem |
| 1471 | Brass Sect2 Med R | Ensem |
| 1472 | Brass Sect2 Med R+ | Ensem |
| 1473 | Brass Sect2 Med R- | Ensem |
| 1474 | Brass Sect2 Med St Offset | Ensem |
| 1475 | Brass Sect2 Med L Offset | Ensem |
| 1476 | Brass Sect2 Med R Offset | Ensem |
| 1477 | Brass Sect2 Hard St | Ensem |
| 1478 | Brass Sect2 Hard St+ | Ensem |
| 1479 | Brass Sect2 Hard St- | Ensem |
| 1480 | Brass Sect2 Hard L | Ensem |
| 1481 | Brass Sect2 Hard L+ | Ensem |
| 1482 | Brass Sect2 Hard L- | Ensem |
| 1483 | Brass Sect2 Hard R | Ensem |
| 1484 | Brass Sect2 Hard R+ | Ensem |
| 1485 | Brass Sect2 Hard R- | Ensem |
| 1486 | Brass Sect2 Hard St Offset | Ensem |
| 1487 | Brass Sect2 Hard L Offset | Ensem |
| 1488 | Brass Sect2 Hard R Offset | Ensem |
| 1489 | BrassSect3 Acc p | Ensem |
| 1490 | BrassSect3 Acc p Offset | Ensem |
| 1491 | BrassSect3 Acc mp | Ensem |
| 1492 | BrassSect3 Acc mp Offset | Ensem |
| 1493 | BrassSect3 Acc mf | Ensem |
| 1494 | BrassSect3 Acc mf Offset | Ensem |
| 1495 | BrassSect3 Sus ff | Ensem |
| 1496 | BrassSect3 Doits | Ensem |
| 1497 | BrassSect3 Shake | Ensem |
| 1498 | BrassSect3 Fall | Ensem |
| 1499 | Trumpets1 pp St | Ensem |
| 1500 | Trumpets1 mp St | Ensem |
| 1501 | Trumpets1 mf St | Ensem |
| 1502 | Trumpets1 f St | Ensem |
| 1503 | Trumpets1 ff St | Ensem |
| 1504 | Trumpets1 5Sw St | Ensem |
| 1505 | Trumpets1 4Sw St | Ensem |
| 1506 | Trumpets2 pp St | Ensem |
| 1507 | Trumpets2 mp St | Ensem |
| 1508 | Trumpets2 mf St | Ensem |
| 1509 | Trumpets2 ff St | Ensem |
| 1510 | Trumpets2 Sw St | Ensem |
| 1511 | Trombones1 pp St | Ensem |
| 1512 | Trombones1 mp St | Ensem |
| 1513 | Trombones1 mf St | Ensem |
| 1514 | Trombones1 f St | Ensem |
| 1515 | Trombones1 ff St | Ensem |
| 1516 | Trombones1 5Sw St | Ensem |
| 1517 | Trombones1 4Sw St | Ensem |
| 1518 | Trombones2 pp St | Ensem |
| 1519 | Trombones2 mp St | Ensem |
| 1520 | Trombones2 mf St | Ensem |
| 1521 | Trombones2 ff St | Ensem |
| 1522 | Trombones2 Sw St | Ensem |
| 1523 | FrHorns1 Soft St | Ensem |
| 1524 | FrHorns1 Soft L | Ensem |
| 1525 | FrHorns1 Soft R | Ensem |
| 1526 | FrHorns1 Soft St+ | Ensem |
| 1527 | FrHorns1 Soft L+ | Ensem |
| 1528 | FrHorns1 Soft R+ | Ensem |
| 1529 | FrHorns1 Soft St- | Ensem |
| 1530 | FrHorns1 Soft L- | Ensem |
| 1531 | FrHorns1 Soft R- | Ensem |
| 1532 | FrHorns1 Soft St Offset | Ensem |
| 1533 | FrHorns1 Soft L Offset | Ensem |
| 1534 | FrHorns1 Soft R Offset | Ensem |
| 1535 | FrHorns1 Soft St+ Offset | Ensem |
| 1536 | FrHorns1 Soft L+ Offset | Ensem |
| 1537 | FrHorns1 Soft R+ Offset | Ensem |
| 1538 | FrHorns1 Soft St- Offset | Ensem |
| 1539 | FrHorns1 Soft L- Offset | Ensem |
| 1540 | FrHorns1 Soft R- Offset | Ensem |
| 1541 | FrHorns1 Med St | Ensem |
| 1542 | FrHorns1 Med L | Ensem |
| 1543 | FrHorns1 Med R | Ensem |
| 1544 | FrHorns1 Med St+ | Ensem |
| 1545 | FrHorns1 Med L+ | Ensem |
| 1546 | FrHorns1 Med R+ | Ensem |
| 1547 | FrHorns1 Med St- | Ensem |
| 1548 | FrHorns1 Med L- | Ensem |
| 1549 | FrHorns1 Med R- | Ensem |
| 1550 | FrHorns1 Med St Offset | Ensem |
| 1551 | FrHorns1 Med L Offset | Ensem |
| 1552 | FrHorns1 Med R Offset | Ensem |
| 1553 | FrHorns1 Med St+ Offset | Ensem |
| 1554 | FrHorns1 Med L+ Offset | Ensem |
| 1555 | FrHorns1 Med R+ Offset | Ensem |
| 1556 | FrHorns1 Med St- Offset | Ensem |
| 1557 | FrHorns1 Med L- Offset | Ensem |
| 1558 | FrHorns1 Med R- Offset | Ensem |
| 1559 | FrHorns2 p St | Ensem |
| 1560 | FrHorns2 mp St | Ensem |
| 1561 | FrHorns2 mf St | Ensem |
| 1562 | FrHorns2 f St | Ensem |
| 1563 | FrHorns2 ff St | Ensem |
| 1564 | FrHorns2 5Sw St | Ensem |
| 1565 | FrHorns2 4Sw St | Ensem |
| 1566 | FrHorns3 p St | Ensem |
| 1567 | FrHorns3 mp St | Ensem |
| 1568 | FrHorns3 mf St | Ensem |
| 1569 | FrHorns3 f St | Ensem |
| 1570 | FrHorns3 Sw St | Ensem |

### CPerc (103 registros extraídos)

| No. | Waveform Name | Subcategory |
|---:|---|---|
| 2194 | Vibraphone1 | Malet |
| 2195 | Vibraphone2 Med | Malet |
| 2196 | Vibraphone2 Med+ | Malet |
| 2197 | Vibraphone2 Med- | Malet |
| 2198 | Vibraphone2 Hard | Malet |
| 2199 | Vibraphone2 Hard+ | Malet |
| 2200 | Vibraphone2 Hard- | Malet |
| 2201 | Vibraphone3 p | Malet |
| 2202 | Vibraphone3 mf | Malet |
| 2203 | Vibraphone3 ff | Malet |
| 2204 | Vibraphone3 Sw | Malet |
| 2205 | Motor Vibes mf | Malet |
| 2206 | Motor Vibes f | Malet |
| 2209 | Glockenspiel | Malet |
| 2210 | Xylophone1 | Malet |
| 2211 | Xylophone2 | Malet |
| 2212 | Timpani1 Sw St | Malet |
| 2213 | Timpani1 Soft St | Malet |
| 2214 | Timpani1 Hard St | Malet |
| 2215 | Timpani1 Sw L | Malet |
| 2216 | Timpani1 Soft L | Malet |
| 2217 | Timpani1 Hard L | Malet |
| 2218 | Timpani1 Sw R | Malet |
| 2219 | Timpani1 Soft R | Malet |
| 2220 | Timpani1 Hard R | Malet |
| 2221 | Timpani2 Soft St | Malet |
| 2222 | Timpani2 Soft L | Malet |
| 2223 | Timpani2 Soft R | Malet |
| 2224 | Timpani2 Soft St+ | Malet |
| 2225 | Timpani2 Soft L+ | Malet |
| 2226 | Timpani2 Soft R+ | Malet |
| 2227 | Timpani2 Soft St- | Malet |
| 2228 | Timpani2 Soft L- | Malet |
| 2229 | Timpani2 Soft R- | Malet |
| 2230 | Timpani2 Med St | Malet |
| 2231 | Timpani2 Med L | Malet |
| 2232 | Timpani2 Med R | Malet |
| 2233 | Timpani2 Med St+ | Malet |
| 2234 | Timpani2 Med L+ | Malet |
| 2235 | Timpani2 Med R+ | Malet |
| 2236 | Timpani2 Med St- | Malet |
| 2237 | Timpani2 Med L- | Malet |
| 2238 | Timpani2 Med R- | Malet |
| 2239 | Timpani2 Hard St | Malet |
| 2240 | Timpani2 Hard L | Malet |
| 2241 | Timpani2 Hard R | Malet |
| 2242 | Timpani2 Hard St+ | Malet |
| 2243 | Timpani2 Hard L+ | Malet |
| 2244 | Timpani2 Hard R+ | Malet |
| 2245 | Timpani2 Hard St- | Malet |
| 2246 | Timpani2 Hard L- | Malet |
| 2247 | Timpani2 Hard R- | Malet |
| 2248 | Timpani2 Muffl St | Malet |
| 2249 | Timpani2 Muffl L | Malet |
| 2250 | Timpani2 Muffl R | Malet |
| 2251 | Timpani2 Oct Soft St | Malet |
| 2252 | Timpani2 Oct Soft L | Malet |
| 2253 | Timpani2 Oct Soft R | Malet |
| 2254 | Timpani2 Oct Soft St+ | Malet |
| 2255 | Timpani2 Oct Soft L+ | Malet |
| 2256 | Timpani2 Oct Soft R+ | Malet |
| 2257 | Timpani2 Oct Soft St- | Malet |
| 2258 | Timpani2 Oct Soft L- | Malet |
| 2259 | Timpani2 Oct Soft R- | Malet |
| 2260 | Timpani2 Oct Med St | Malet |
| 2261 | Timpani2 Oct Med L | Malet |
| 2262 | Timpani2 Oct Med R | Malet |
| 2263 | Timpani2 Oct Med St+ | Malet |
| 2264 | Timpani2 Oct Med L+ | Malet |
| 2265 | Timpani2 Oct Med R+ | Malet |
| 2266 | Timpani2 Oct Med St- | Malet |
| 2267 | Timpani2 Oct Med L- | Malet |
| 2268 | Timpani2 Oct Med R- | Malet |
| 2269 | Timpani2 Oct Hard St | Malet |
| 2270 | Timpani2 Oct Hard L | Malet |
| 2271 | Timpani2 Oct Hard R | Malet |
| 2272 | Timpani2 Oct Hard St+ | Malet |
| 2273 | Timpani2 Oct Hard L+ | Malet |
| 2274 | Timpani2 Oct Hard R+ | Malet |
| 2275 | Timpani2 Oct Hard St- | Malet |
| 2276 | Timpani2 Oct Hard L- | Malet |
| 2277 | Timpani2 Oct Hard R- | Malet |
| 2278 | Timpani2 Oct Muffl St | Malet |
| 2279 | Timpani2 Oct Muffl L | Malet |
| 2280 | Timpani2 Oct Muffl R | Malet |
| 2281 | Tubular Bell1 | Other |
| 2282 | Tubular Bell2 | Other |
| 2283 | Bell | Other |
| 2284 | Bell St1 | Other |
| 2285 | Bell St2 | Other |
| 2286 | Brass Bell | Other |
| 2287 | Small Bell | Other |
| 2288 | Finger Cymbal | Other |
| 2289 | Hand Bell | Other |
| 2290 | Hibashi | Other |
| 2291 | Stone Hard | Other |
| 2292 | Stone Soft | Other |
| 2293 | Wood Bell1 | Other |
| 2294 | Wood Bell2 | Other |
| 2295 | Kalimba | Other |
| 2296 | Gamelan1 | Other |
| 2297 | Gamelan2 | Other |
| 2298 | Steel Drum | Other |

### Dr/Pc (4093 registros extraídos)

| No. | Waveform Name | Subcategory |
|---:|---|---|
| 2785 | House FX Sw | PC |
| 3010 | OP SusC20 Bow Lo St | PC |
| 3011 | OP Paiste Tam St | PC |
| 3012 | OP TamTam small St | PC |
| 3013 | OP TamTam Lo St | PC |
| 3014 | OP Wuhan Tam Lo St | PC |
| 3015 | OP Wuhan Orient 1 St | PC |
| 3016 | OP Gong 2Sw St | PC |
| 3017 | OP Crash18 Top 3Sw St | PC |
| 3018 | OP Splash Top 3Sw St | PC |
| 3019 | OP Splash Chk 3Sw St | PC |
| 3020 | OP Ride18 Top 2Sw St | PC |
| 3021 | OP Ride18 Cup 2Sw St | PC |
| 3022 | OP SusC20 Rll Low St | PC |
| 3023 | OP SusC20 Top Low 3Sw St | PC |
| 3024 | OP SusC18 Rll Med St | PC |
| 3025 | OP SusC18 Top Med 3Sw St | PC |
| 3026 | OP SusC14 Rll Hi St | PC |
| 3027 | OP SusC14 Top Hi 2Sw St | PC |
| 3028 | OP Piat20 Top Low 2Sw St | PC |
| 3029 | OP Piat20 Chk Low 2Sw St | PC |
| 3030 | OP Piat18 Top Med 3Sw St | PC |
| 3031 | OP Piat18 Chk Med 2Sw St | PC |
| 3032 | OP Piat16 Top Hi 3Sw St | PC |
| 3033 | OP Piat16 Chk Hi 2Sw St | PC |
| 3034 | OP WoSht C0 2Sw St | PC |
| 3035 | OP Taiko Gong Fro 3Sw St | PC |
| 3036 | OP Taiko Gong Bac 3Sw St | PC |
| 3037 | OP Taiko Top Lo 3Sw St | PC |
| 3038 | OP Taiko Top Med 3Sw St | PC |
| 3039 | OP Taiko Top Hi 3Sw St | PC |
| 3040 | OP GrCa32 OpSoft 5Sw St | PC |
| 3041 | OP GrCa32 OpLd 5Sw St | PC |
| 3042 | OP GrCa32 OpWood 5Sw St | PC |
| 3043 | OP GrCa30 OpSoft 5Sw St | PC |
| 3044 | OP GrCa30 OpLd 5Sw St | PC |
| 3045 | OP GrCa26 MuSoft 5Sw St | PC |
| 3046 | OP GrCa26 OpLd 5Sw St | PC |
| 3047 | OP GrCa26 OpSoft 5Sw St | PC |
| 3048 | OP Tom TimpStck 5 5Sw St | PC |
| 3049 | OP Tom TimpStck 4 5Sw St | PC |
| 3050 | OP Tom TimpStck 3 5Sw St | PC |
| 3051 | OP Tom TimpStck 2 5Sw St | PC |
| 3052 | OP Tom TimpStck 1 5Sw St | PC |
| 3053 | OP Rotot Top 5 3Sw St | PC |
| 3054 | OP Rotot Top 4 3Sw St | PC |
| 3055 | OP Rotot Top 3 3Sw St | PC |
| 3056 | OP Rotot Top 2 3Sw St | PC |
| 3057 | OP Rotot Top 1 3Sw St | PC |
| 3058 | OP SnTop Lan D Lh 5Sw St | PC |
| 3059 | OP SnTop Lan D Rh 5Sw St | PC |
| 3060 | OP SnRll Lan D St | PC |
| 3061 | OP SnRbd Lan D 2Sw St | PC |
| 3062 | OP SnSdstk Lan D 3Sw St | PC |
| 3063 | OP SnTop Mar C Lh 5Sw St | PC |
| 3064 | OP SnTop Mar C Rh 5Sw St | PC |
| 3065 | OP SnRll Mar C St | PC |
| 3066 | OP SnRbd Mar C 2Sw St | PC |
| 3067 | OP SnSdstk Mar C 3Sw St | PC |
| 3068 | OP SnTop Dre A Lh 5Sw St | PC |
| 3069 | OP SnTop Dre A Rh 5Sw St | PC |
| 3070 | OP SnRll Dre A St | PC |
| 3071 | OP SnRbd Dre A 2Sw St | PC |
| 3072 | OP SnSdstk Dre A 3Sw St | PC |
| 3073 | OP SnTop Pic B Lh 5Sw St | PC |
| 3074 | OP SnTop Pic B Rh 5Sw St | PC |
| 3075 | OP SnRll Pic B St | PC |
| 3076 | OP SnRbd Pic B 2Sw St | PC |
| 3077 | OP SnSdstk Pic B 3Sw St | PC |
| 3078 | OP SnTop Ensemble 5Sw St | PC |
| 3079 | OP SnTopFlam Ensemble 3Sw St | PC |
| 3080 | OP SnRll loud St | PC |
| 3081 | OP SnTop crescend St | PC |
| 3082 | OP Whip Top Lo 3Sw St | PC |
| 3083 | OP Whip Top Hi 3Sw St | PC |
| 3084 | OP WoBlo Top Lo 3Sw St | PC |
| 3085 | OP WoBlo Top Hi 3Sw St | PC |
| 3086 | OP TempB Top Lo 3Sw St | PC |
| 3087 | OP BOBA Gis rim 3Sw Alt1 St | PC |
| 3088 | OP BOBA Gis rim 3Sw Alt2 St | PC |
| 3089 | OP BOBA Gis rim 3Sw Alt3 St | PC |
| 3090 | OP BOBA A rim 3Sw Alt1 St | PC |
| 3091 | OP BOBA A rim 3Sw Alt2 St | PC |
| 3092 | OP BOBA A rim 3Sw Alt3 St | PC |
| 3093 | OP BOBA Bb rim 3Sw Alt1 St | PC |
| 3094 | OP BOBA Bb rim 3Sw Alt2 St | PC |
| 3095 | OP BOBA Bb rim 3Sw Alt3 St | PC |
| 3096 | OP BOBA H rim 3Sw Alt1 St | PC |
| 3097 | OP BOBA H rim 3Sw Alt2 St | PC |
| 3098 | OP BOBA H rim 3Sw Alt3 St | PC |
| 3099 | OP BOBA C rim 3Sw Alt1 St | PC |
| 3100 | OP BOBA C rim 3Sw Alt2 St | PC |
| 3101 | OP BOBA C rim 3Sw Alt3 St | PC |
| 3102 | OP BOBA Cis rim 3Sw Alt1 St | PC |
| 3103 | OP BOBA Cis rim 3Sw Alt2 St | PC |
| 3104 | OP BOBA Cis rim 3Sw Alt3 St | PC |
| 3105 | OP BOBA D rim 3Sw Alt1 St | PC |
| 3106 | OP BOBA D rim 3Sw Alt2 St | PC |
| 3107 | OP BOBA D rim 3Sw Alt3 St | PC |
| 3108 | OP BOBA Dis rim 3Sw Alt1 St | PC |
| 3109 | OP BOBA Dis rim 3Sw Alt2 St | PC |
| 3110 | OP BOBA Dis rim 3Sw Alt3 St | PC |
| 3111 | OP BOBA E rim 3Sw Alt1 St | PC |
| 3112 | OP BOBA E rim 3Sw Alt2 St | PC |
| 3113 | OP BOBA E rim 3Sw Alt3 St | PC |
| 3114 | OP Bongo Top Hi 3Sw St | PC |
| 3115 | OP Bongo Top Lo 3Sw St | PC |
| 3116 | OP Conga Hi 5Sw St | PC |
| 3117 | OP Conga Lo 5Sw St | PC |
| 3118 | OP Triang Dyn 1 3Sw St | PC |
| 3119 | OP Triang Dyn Mtd 3Sw St | PC |
| 3120 | OP Triang Rll 2 St | PC |
| 3121 | OP Triang Rll 1 St | PC |
| 3122 | OP WiChi Rll DoM St | PC |
| 3123 | OP WiChi Rll DoF St | PC |
| 3124 | OP BeTree Rll Do St | PC |
| 3125 | OP BeTree Rll Up St | PC |
| 3126 | OP SlBells Top 3Sw St | PC |
| 3127 | OP FiCym Top 2Sw St | PC |
| 3128 | OP FiCym Rub Tip 2Sw St | PC |
| 3129 | OP FiCym Top Ham 2Sw St | PC |
| 3130 | OP FiCym Rll Ham St | PC |
| 3131 | OP TamTr Top 5Sw St | PC |
| 3132 | OP TamTr Rll 1 St | PC |
| 3133 | OP JRTam Top 5Sw St | PC |
| 3134 | OP TamTr Rll 2 St | PC |
| 3135 | OP Casta Top 5Sw St | PC |
| 3136 | OP Casta Rll Do St | PC |
| 3137 | OP Anveil Top 2Sw St | PC |
| 3138 | OP Cowbell Top 2Sw St | PC |
| 3139 | OP Cowbell Tip 2Sw St | PC |
| 3140 | OP Cuica Top Alt 1 St | PC |
| 3141 | OP Cuica Top Alt 2 St | PC |
| 3142 | OP Cuica Top Alt 3 St | PC |
| 3143 | OP Cuica Top Alt 4 St | PC |
| 3144 | OP Cuica Top Alt 5 St | PC |
| 3145 | OP Lion Top St | PC |
| 3146 | OP Shake1 Top Alt 1 St | PC |
| 3147 | OP Shake1 Top Alt 2 St | PC |
| 3148 | OP Shake1 Top Alt 3 St | PC |
| 3149 | OP Shake2 Top Alt 2 St | PC |
| 3150 | OP Shake2 Top Alt 3 St | PC |
| 3151 | OP Shake2 Top Alt 5 St | PC |
| 3152 | OP MeShak Top Alt 1 St | PC |
| 3153 | OP MeShak Top Alt 3 St | PC |
| 3154 | OP MeShak Top Alt 5 St | PC |
| 3155 | OP Rainm Top Fast St | PC |
| 3156 | OP Rainm Top Slow St | PC |
| 3157 | OP Spira Top St | PC |
| 3162 | ShakerB Sw | PC |
| 3163 | ShakerB Shake | PC |
| 3164 | ShakerB Hit | PC |
| 3165 | ShakerC 1 Sw | PC |
| 3166 | ShakerC 2 Sw | PC |
| 3167 | Shaker Hip1 | PC |
| 3168 | Shaker Hip2 | PC |
| 3169 | Shaker Hip3 | PC |
| 3170 | Shaker Hip4 | PC |
| 3171 | Std Shaker | PC |
| 3175 | Shaker Muffled 1 St | PC |
| 3176 | Shaker Muffled 2 St | PC |
| 3177 | HipHop Shaker1 Mn | PC |
| 3178 | HipHop Shaker2 Mn | PC |
| 3179 | HipHop Shaker Sw | PC |
| 3180 | HipHop Shaker Lng Mn | PC |
| 3181 | House Shaker1 Mn | PC |
| 3182 | House Shaker2 Mn | PC |
| 3183 | House Shaker St | PC |
| 3184 | House Shaker Long Mn | PC |
| 3185 | Tambourine1 Sw | PC |
| 3186 | Tambourine1 Shake | PC |
| 3187 | Tambourine1 Hit | PC |
| 3188 | Tambourine2 Sw | PC |
| 3189 | Tambourine2 Shake | PC |
| 3190 | Tambourine2 Hit | PC |
| 3191 | Tambourine3 | PC |
| 3194 | HipHop Tamb1 Mn | PC |
| 3195 | HipHop Tamb2 Mn | PC |
| 3196 | HipHop Tamb3 Sw | PC |
| 3197 | Stick1 | PC |
| 3198 | Stick2 | PC |
| 3199 | HipHop Stick1 Mn | PC |
| 3200 | HipHop Stick2 Mn | PC |
| 3201 | HipHop Stick Sw | PC |
| 3202 | Castanet1 | PC |
| 3203 | Castanet2 Sw | PC |
| 3204 | Castanet2 Soft | PC |
| 3205 | Castanet2 Hard | PC |
| 3206 | Castanet3 Flam1 | Ethnc |
| 3207 | Castanet3 Flam2 | Ethnc |
| 3208 | Castanet3 LH Normal | Ethnc |
| 3209 | Castanet3 LH Mute | Ethnc |
| 3210 | Castanet3 LH&RH Normal | Ethnc |
| 3211 | Castanet3 LH&RH Mute | Ethnc |
| 3212 | Castanet3 RH Normal | Ethnc |
| 3213 | Castanet3 RH Mute | Ethnc |
| 3214 | Wood Block | PC |
| 3215 | HipHop WB1 Mn | PC |
| 3216 | HipHop WB2 Mn | PC |
| 3217 | HipHop WB3 Mn | PC |
| 3218 | House WB1 Mn | PC |
| 3219 | House WB2 Mn | PC |
| 3220 | House WB3 Mn | PC |
| 3221 | Vibraslap1 | PC |
| 3222 | Vibraslap2 | PC |
| 3223 | Vibraslap3 | PC |
| 3224 | Triangle1 Sw | PC |
| 3225 | Triangle1 Open | PC |
| 3226 | Triangle1 Mute | PC |
| 3227 | Triangle2 Open | PC |
| 3228 | Triangle2 Mute | PC |
| 3229 | Triangle3 Open | PC |
| 3230 | Triangle3 Mute | PC |
| 3231 | Hand Clap1 St | PC |
| 3232 | Hand Clap1 L | PC |
| 3233 | Hand Clap1 R | PC |
| 3234 | Hand Clap2 Sw | PC |
| 3235 | Hand Clap2 Close | PC |
| 3236 | Hand Clap2 Open | PC |
| 3237 | Hand Clap3 Sw | PC |
| 3238 | Hand Clap4 | PC |
| 3239 | Arabic Hand Clap | Ethnc |
| 3240 | Khaligi Hand Clap1 | Ethnc |
| 3241 | Khaligi Hand Clap2 | Ethnc |
| 3242 | Khaligi Hand Clap3 | Ethnc |
| 3243 | Khaligi Hand Clap4 | Ethnc |
| 3244 | Iran Hand Clap | Ethnc |
| 3245 | Finger Snap1 | PC |
| 3246 | Finger Snap2 | PC |
| 3247 | Finger Snap3 | PC |
| 3248 | Handbell L | PC |
| 3249 | Handbell H | PC |
| 3250 | Sleigh Bell1 | PC |
| 3251 | Sleigh Bell2 | PC |
| 3252 | Ghunghuru | PC |
| 3253 | Chocal Forward | PC |
| 3255 | Wind Chime 2 St | PC |
| 3256 | Resin Block Small | PC |
| 3257 | Resin Block Large | PC |
| 3258 | OrchTamb Shake-Hit | PC |
| 3259 | OrchTamb Shake 1-2 | PC |
| 3262 | OrchTamb Hit Close | PC |
| 3263 | OrchTamb Hit Open | PC |
| 3264 | Conga1 Hi Tip | PC |
| 3265 | Conga1 Hi Heel | PC |
| 3266 | Conga1 Hi Open 1-2 | PC |
| 3269 | Conga1 Hi Mute | PC |
| 3270 | Conga1 Hi Slap Open | PC |
| 3271 | Conga1 Hi Slap | PC |
| 3272 | Conga1 Hi SlpMute1-2 | PC |
| 3275 | Conga1 Lo Tip | PC |
| 3276 | Conga1 Lo Heel | PC |
| 3277 | Conga1 Lo Open 1-2 | PC |
| 3280 | Conga1 Lo Mute | PC |
| 3281 | Conga1 Lo Slap Open | PC |
| 3282 | Conga2 Hi Heel | PC |
| 3283 | Conga2 Hi Tip | PC |
| 3284 | Conga2 Hi Slap 1-2 | PC |
| 3287 | Conga2 Hi Open 1-2 | PC |
| 3290 | Conga2 Hi Mute | PC |
| 3291 | Conga2 Lo Open 1-2 | PC |
| 3294 | Conga2 Lo Slide | PC |
| 3295 | Conga3 Hi Open | PC |
| 3296 | Conga3 Hi Mute | PC |
| 3297 | Conga3 Lo Open | PC |
| 3298 | Conga Fine 1 St | PC |
| 3299 | Conga Fine 2 St | PC |
| 3300 | Conga FX | PC |
| 3301 | Khalg Conga1 Hi Sak1 | Ethnc |
| 3302 | Khalg Conga1 Hi Sak2 | Ethnc |
| 3303 | Khalg Conga1 Lo Dom1 | Ethnc |
| 3304 | Khalg Conga1 Lo Dom2 | Ethnc |
| 3305 | Khalg Conga1 Lo Sak1 | Ethnc |
| 3306 | Khalg Conga2 Hi Dom | Ethnc |
| 3307 | Khalg Conga2 Hi Sak | Ethnc |
| 3308 | Quinto1 Open | PC |
| 3309 | Quinto1 Slap | PC |
| 3310 | Quinto2 Open | PC |
| 3311 | Quinto2 Heel | PC |
| 3312 | Tumba Open | PC |
| 3313 | Tumba Slap | PC |
| 3314 | Tumba Tip | PC |
| 3315 | Tumba Heel | PC |
| 3316 | Cuica1 Lo | PC |
| 3317 | Cuica1 Hi | PC |
| 3318 | Cuica2 Low | PC |
| 3319 | Cuica2 Med | PC |
| 3320 | Cuica2 Hi | PC |
| 3321 | Bongo1 Hi 1Fingr 1-2 | PC |
| 3324 | Bongo1 Hi 3Fingr 1-2 | PC |
| 3327 | Bongo1 Hi Rim | PC |
| 3328 | Bongo1 Hi Tip | PC |
| 3329 | Bongo1 Hi Heel | PC |
| 3330 | Bongo1 Hi Slap | PC |
| 3331 | Bongo1 Lo 1Fingr 1-2 | PC |
| 3334 | Bongo1 Lo 3Fingr 1-2 | PC |
| 3337 | Bongo1 Lo Rim | PC |
| 3338 | Bongo1 Lo Tip | PC |
| 3339 | Bongo2 Hi Mute | PC |
| 3340 | Bongo2 Hi Open 1-2 | PC |
| 3343 | Bongo2 Lo Mute | PC |
| 3344 | Bongo2 Lo Open 1-2 | PC |
| 3347 | Bongo3 Hi Open | PC |
| 3348 | Bongo3 Lo Open | PC |
| 3349 | Bongo Extent 1 St | PC |
| 3350 | Bongo Extent 2 St | PC |
| 3351 | Bongo Extent 3 St | PC |
| 3352 | HipHop Bongo1 Mn | PC |
| 3353 | HipHop Bongo2 Mn | PC |
| 3354 | Khalg Bongo Lo Dom | Ethnc |
| 3355 | Khalg Bongo Lo Sak | Ethnc |
| 3356 | Khalg Bongo Lo Tak | Ethnc |
| 3357 | Khalg Bongo Hi Snap1 | Ethnc |
| 3358 | Khalg Bongo Hi Snap2 | Ethnc |
| 3359 | Khalg Bongo Hi Sak | Ethnc |
| 3360 | Iran Bongo Lo Tom | Ethnc |
| 3361 | Iran Bongo Lo Flm Tm | Ethnc |
| 3362 | Iran Bongo Lo Roll | Ethnc |
| 3363 | Iran Bongo Hi Bk LH | Ethnc |
| 3364 | Iran Bongo Hi Bk RH | Ethnc |
| 3365 | Iran Bongo Hi Mt RH | Ethnc |
| 3366 | Iran Bongo Hi Flm Bk | Ethnc |
| 3367 | Iran Bongo Hi Roll | Ethnc |
| 3368 | Timbale1 Hi 1-3 | PC |
| 3372 | Timbale1 Lo 1-2 | PC |
| 3375 | Timbale1 Rim | PC |
| 3376 | Timbale1 Paila H | PC |
| 3377 | Timbale1 Paila L | PC |
| 3378 | Timbale2 Hi Sw | PC |
| 3381 | Timbale2 Hi Rim | PC |
| 3382 | Timbale2 Lo Sw | PC |
| 3385 | Timbale2 Lo Rim | PC |
| 3386 | Timbale3 Lo | PC |
| 3387 | Timbale3 Hi | PC |
| 3388 | Timbale3 Lo Rim | PC |
| 3389 | Timbale3 Hi Rim | PC |
| 3390 | Timbale4 Lo | PC |
| 3391 | Tanak Dom1 | Ethnc |
| 3392 | Tanak Dom2 | Ethnc |
| 3393 | Paila L | PC |
| 3394 | Paila H | PC |
| 3395 | Ganza1 Accent | PC |
| 3396 | Ganza1 Back | PC |
| 3397 | Ganza1 Forward | PC |
| 3398 | Ganza2 Forward1 | PC |
| 3399 | Ganza2 Forward2 | PC |
| 3400 | Maracas1 Sw | PC |
| 3401 | Maracas1 Slur | PC |
| 3402 | Maracas1 Staccato | PC |
| 3403 | Maracas2 | PC |
| 3404 | Cabasa1A 1-2 | PC |
| 3407 | Cabasa1B 1-4 | PC |
| 3412 | Cabasa2 | PC |
| 3413 | Cabasa3 | PC |
| 3414 | Cabasa4 | PC |
| 3415 | Caxixi 1-2 | PC |
| 3419 | Afoxe Open | PC |
| 3423 | Tumbo4 Up | PC |
| 3424 | Tumbo4 Down | PC |
| 3425 | Tumbo5 Finger Back | PC |
| 3426 | Tumbo5 Center Open | PC |
| 3427 | Tumbo5 Rim Close | PC |
| 3428 | Pandeiro1 Open | PC |
| 3429 | Pandeiro1 Thump | PC |
| 3430 | Pandeiro1 Tip | PC |
| 3431 | Pandeiro1 Heel | PC |
| 3432 | Pandeiro2 LHeel | PC |
| 3433 | Pandeiro2 LToe Rim | PC |
| 3434 | Pandeiro2 LSlap | PC |
| 3435 | Pandeiro2 LThmb Opn | PC |
| 3436 | Pandeiro2 LThmb Cls | PC |
| 3437 | Pandeiro2 LRoll | PC |
| 3438 | Pandeiro2 CHeel | PC |
| 3439 | Pandeiro2 CToLo Opn | PC |
| 3440 | Pandeiro2 CSlap | PC |
| 3441 | Pandeiro2 CThmb Opn | PC |
| 3442 | Pandeiro2 CThmb Cls | PC |
| 3443 | Pandeiro2 CRoll Lng | PC |
| 3444 | Tmbourim Open | PC |
| 3445 | Tmbourim Finger | PC |
| 3446 | Tmbourim Mute | PC |
| 3447 | Agogo1 Hi | PC |
| 3448 | Agogo1 Lo | PC |
| 3449 | Agogo1 Lo1 Tap | PC |
| 3450 | Agogo2 Bell1 | PC |
| 3451 | Agogo2 Bell2 | PC |
| 3452 | Agogo3 Click | PC |
| 3453 | Agogo4 Click | PC |
| 3454 | Guiro1 Long | PC |
| 3455 | Guiro1 Short | PC |
| 3456 | Guiro1 Swp | PC |
| 3457 | Guiro2 Long | PC |
| 3458 | HipHop Guiro Mn | PC |
| 3459 | House Guiro Mn | PC |
| 3460 | MetalGuiro Short 1-2 | PC |
| 3463 | MetalGuiro Long | PC |
| 3464 | Reco1 | PC |
| 3465 | Reco2 | PC |
| 3466 | Surdo1 Open | PC |
| 3467 | Surdo1 Mute | PC |
| 3468 | Surdo2 Open | PC |
| 3469 | Surdo2 Mute | PC |
| 3470 | Surdo3 Stop | PC |
| 3471 | Surdo3 Open | PC |
| 3472 | Surdo3 Mute | PC |
| 3473 | Surdo4 Stop | PC |
| 3474 | Surdo4 Open | PC |
| 3475 | Surdo4 Mute | PC |
| 3476 | Surdo5-1 Stop | PC |
| 3477 | Surdo5-1 Open | PC |
| 3478 | Surdo5-1 Mute | PC |
| 3479 | Surdo5-2 Sdstck | PC |
| 3480 | Tntan1 Body | PC |
| 3481 | Tntan1 Slap RH | PC |
| 3482 | Tntan1 Thmb Open RH | PC |
| 3483 | Tntan1 Open RH | PC |
| 3484 | Tntan2 Body LH | PC |
| 3485 | Tntan2 Slap RH | PC |
| 3486 | Tntan2 Open RH | PC |
| 3487 | Tntan2 Close RH | PC |
| 3488 | Zabmba STick LH | PC |
| 3489 | Zabmba Open RH | PC |
| 3490 | Zabmba Mute RH | PC |
| 3491 | Cajon1 Kick | PC |
| 3492 | Cajon1 Slap | PC |
| 3493 | Cajon1 Tip 1-2 | PC |
| 3496 | Cajon2 Foot | PC |
| 3497 | Cajon2 Lo | PC |
| 3498 | Cajon2 Slap | PC |
| 3499 | Cajon2 Mute | PC |
| 3500 | Cajon2 Tip | PC |
| 3501 | Cajon2 Ghost1 | PC |
| 3502 | Cajon2 Ghost2 | PC |
| 3559 | Claves1 | PC |
| 3560 | Claves2 | PC |
| 3561 | Claves3 | PC |
| 3562 | Whistle | PC |
| 3563 | Apito Lo Short | PC |
| 3564 | Apito Hi Short | PC |
| 3565 | Cowbell1 | PC |
| 3566 | Cowbell2 | PC |
| 3567 | Cowbell3 Sw | PC |
| 3568 | Cowbell3 Mute | PC |
| 3569 | Cowbell3 Open | PC |
| 3570 | Cowbell4 | PC |
| 3571 | Cowbell5 | PC |
| 3572 | HipHop Cowbell 1 Mn | PC |
| 3573 | HipHop Cowbell 2 Mn | PC |
| 3574 | HipHop Cowbell Sw | PC |
| 3575 | Mambo Bell Sw | PC |
| 3576 | Mambo Bell1 | PC |
| 3577 | Mambo Bell2 | PC |
| 3578 | Mambo Bell Body | PC |
| 3579 | ChaCha Bell Sw | PC |
| 3580 | ChaCha Bell | PC |
| 3581 | Samba Tambourim Open | PC |
| 3582 | Samba Tambourim Slap | PC |
| 3583 | Samba Tambourim Mute | PC |
| 3584 | Repique Mute | PC |
| 3585 | Repique1 Open 1-2 | PC |
| 3588 | Repique2 St Centr | PC |
| 3589 | Repique2 St Hd Slap | PC |
| 3590 | Repique2 St Rim | PC |
| 3591 | Repique2 St RmSht | PC |
| 3592 | Repique3 St Centr | PC |
| 3593 | Repique3 St RmSht | PC |
| 3594 | Repique4 Anel Open | PC |
| 3595 | Repique4 Anel Mute | PC |
| 3596 | Repique4 Anel Rim RH | PC |
| 3597 | Repique4 Anel Rim LH | PC |
| 3598 | Repique5 Mao Open | PC |
| 3599 | Repique5 Mao Rim | PC |
| 3600 | Repique5 Mao Slap | PC |
| 3601 | Berimbau Med | PC |
| 3602 | Berimbau Hard | PC |
| 3603 | Stomp St | PC |
| 3612 | Log Drum1 | Ethnc |
| 3613 | Log Drum2 | Ethnc |
| 3614 | Djembe1 Edge | Ethnc |
| 3615 | Djembe1 Mute | Ethnc |
| 3616 | Djembe1 Open | Ethnc |
| 3617 | Djembe1 Combi | Ethnc |
| 3618 | Djembe2 Lo | Ethnc |
| 3619 | Djembe2 Slap | Ethnc |
| 3620 | Djembe2 Mute | Ethnc |
| 3621 | Djembe3 Lo | Ethnc |
| 3622 | Djembe3 Slap | Ethnc |
| 3623 | Djembe3 Mute | Ethnc |
| 3624 | Djembe4 Dom1 | Ethnc |
| 3625 | Djembe4 Dom2 | Ethnc |
| 3626 | Djembe4 Tak1 | Ethnc |
| 3627 | Djembe4 Tak2 | Ethnc |
| 3628 | Djembe4 Flame | Ethnc |
| 3629 | Djembe4 Flame & Tak | Ethnc |
| 3630 | Tabla1 Bya | Ethnc |
| 3631 | Tabla1 Nah | Ethnc |
| 3632 | Tabla1 Mute | Ethnc |
| 3633 | Tabla1 Combi | Ethnc |
| 3634 | Tabla2 Dom & Tak | Ethnc |
| 3635 | Tabla2 Dom | Ethnc |
| 3636 | Tabla2 Tak1 | Ethnc |
| 3637 | Tabla2 Tak2 | Ethnc |
| 3638 | Tabla2 Tak3 | Ethnc |
| 3639 | Tabla2 Tak4 | Ethnc |
| 3640 | Tabla2 Sak | Ethnc |
| 3641 | Tabla2 Rak1 | Ethnc |
| 3642 | Tabla2 Rak2 | Ethnc |
| 3643 | Tabla2 Flam1 | Ethnc |
| 3644 | Tabla2 Flam2 | Ethnc |
| 3645 | Tabla2 Tak Roll | Ethnc |
| 3646 | Tabla3 Dom | Ethnc |
| 3647 | Tabla3 Tak | Ethnc |
| 3648 | Tabla3 Sak | Ethnc |
| 3649 | Tabla4 Dom | Ethnc |
| 3650 | Tabla4 Tak | Ethnc |
| 3651 | Tabla4 Tik | Ethnc |
| 3652 | Tabla4 Sak | Ethnc |
| 3653 | Tunisian Tabla Dom | Ethnc |
| 3654 | Tunisian Tabla Tak1 | Ethnc |
| 3655 | Tunisian Tabla Tak2 | Ethnc |
| 3656 | Tunisian Tabla Sak | Ethnc |
| 3657 | Tunisian Tabla TakMt | Ethnc |
| 3658 | Tablah Small Dom | Ethnc |
| 3659 | Tablah Small Snap | Ethnc |
| 3660 | Tablah Small Sak | Ethnc |
| 3661 | Tablah Small Tik | Ethnc |
| 3662 | Tablah Dom | Ethnc |
| 3663 | Tablah Tak1 | Ethnc |
| 3664 | Tablah Tak2 | Ethnc |
| 3665 | Tablah Tik1 | Ethnc |
| 3666 | Tablah Tik2 | Ethnc |
| 3667 | Tablah Tik3 | Ethnc |
| 3668 | Tablah Sak | Ethnc |
| 3669 | Tablah Big Dom | Ethnc |
| 3670 | Tablah Big Tak | Ethnc |
| 3671 | Tablah Big Sak | Ethnc |
| 3672 | Tablah Tremolo | Ethnc |
| 3673 | Tabol Low Dom | Ethnc |
| 3674 | Tabol Low Tak | Ethnc |
| 3675 | Tabol Low Sak | Ethnc |
| 3676 | Tabol High Dom | Ethnc |
| 3677 | Tabol High Tak | Ethnc |
| 3678 | Tabol High Sak | Ethnc |
| 3679 | Tabel Saaidi Dom | Ethnc |
| 3680 | Tabel Saaidi Tak | Ethnc |
| 3681 | Tabel Saaidi Rim | Ethnc |
| 3682 | Tabel Dom | Ethnc |
| 3683 | Tabel Tak | Ethnc |
| 3684 | Tabel Tak Wood | Ethnc |
| 3685 | Tunisian Tabel Dom1 | Ethnc |
| 3686 | Tunisian Tabel Dom2 | Ethnc |
| 3687 | Tunisian Tabel Dom3 | Ethnc |
| 3688 | Tunisian Tabel Tak1 | Ethnc |
| 3689 | Tunisian Tabel Tak2 | Ethnc |
| 3690 | Tunisian Tabel Tak3 | Ethnc |
| 3691 | Moroccan Tamtam Lo | Ethnc |
| 3692 | Moroccan Tamtam Hi | Ethnc |
| 3693 | Dohol Low | Ethnc |
| 3694 | Dohol High | Ethnc |
| 3695 | Dohol Gorz | Ethnc |
| 3696 | Dohol Gorz & Tarkeh | Ethnc |
| 3697 | Dohol Tarkeh1 | Ethnc |
| 3698 | Dohol Tarkeh2 | Ethnc |
| 3699 | Kurdish Dohol1 Lo | Ethnc |
| 3700 | Kurdish Dohol1 Hi | Ethnc |
| 3701 | Kurdish Dohol2 Lo | Ethnc |
| 3702 | Kurdish Dohol2 Hi | Ethnc |
| 3703 | Kurdish Dohol2LoBuzz | Ethnc |
| 3704 | Lurish Dohol Lo | Ethnc |
| 3705 | Lurish Dohol Lo Buzz | Ethnc |
| 3706 | Lurish Dohol Hi | Ethnc |
| 3707 | Nakrazan Dom | Ethnc |
| 3708 | Nakrazan Flam | Ethnc |
| 3712 | Nakrazan GlisDn pppp | Ethnc |
| 3713 | Nakrazan GlisDn ppp | Ethnc |
| 3714 | Nakrazan GlisDn pp | Ethnc |
| 3715 | Nakrazan GlisDn p | Ethnc |
| 3716 | Nakrazan Noise FX | Ethnc |
| 3717 | Nakrazan Roll1 | Ethnc |
| 3718 | Nakrazan Roll2 | Ethnc |
| 3719 | Merjaf Group1 Dom | Ethnc |
| 3720 | Merjaf Group1 Sak | Ethnc |
| 3721 | Merjaf Group2 Dom | Ethnc |
| 3722 | Merjaf Group2 Tak | Ethnc |
| 3723 | Merjaf Group2 Sak | Ethnc |
| 3724 | Zeer1 Dom | Ethnc |
| 3725 | Zeer1 Flam | Ethnc |
| 3726 | Zeer2 Dom1 | Ethnc |
| 3727 | Zeer2 Dom2 | Ethnc |
| 3728 | Zeer2 Flam | Ethnc |
| 3729 | Zeer3 Dom1 | Ethnc |
| 3730 | Zeer3 Dom2 | Ethnc |
| 3731 | Zeer3 Tak1 | Ethnc |
| 3732 | Zeer3 Tak2 | Ethnc |
| 3733 | Merwas Group Dom | Ethnc |
| 3734 | Merwas Group Sak | Ethnc |
| 3735 | Merwas Group Tak | Ethnc |
| 3736 | Merwas Dom | Ethnc |
| 3737 | Merwas Sak | Ethnc |
| 3738 | Merwas Tak | Ethnc |
| 3739 | Kaser Flam | Ethnc |
| 3740 | Kaser Dom1 | Ethnc |
| 3741 | Kaser Dom2 | Ethnc |
| 3742 | Kaser Sak1 | Ethnc |
| 3743 | Kaser Sak2 | Ethnc |
| 3744 | Rana Low1 Dom | Ethnc |
| 3745 | Rana Low2 Dom | Ethnc |
| 3746 | Rana Low1 Tak | Ethnc |
| 3747 | Rana Low2 Tak | Ethnc |
| 3748 | Rana Low1 Sak | Ethnc |
| 3749 | Rana Low2 Sak | Ethnc |
| 3750 | Rana High1 Dom | Ethnc |
| 3751 | Rana High2 Dom | Ethnc |
| 3752 | Rana High1 Tak | Ethnc |
| 3753 | Rana High2 Tak | Ethnc |
| 3754 | Rana High1 Sak | Ethnc |
| 3755 | Rana High2 Sak | Ethnc |
| 3756 | Medando1 Dom | Ethnc |
| 3757 | Medando1 Sak | Ethnc |
| 3758 | Medando2 Dom | Ethnc |
| 3759 | Medando2 Sak | Ethnc |
| 3760 | Medando Flam | Ethnc |
| 3761 | Mesando Dom | Ethnc |
| 3762 | Mesando Sak1 | Ethnc |
| 3763 | Mesando Sak2 | Ethnc |
| 3764 | Schekanka Dom | Ethnc |
| 3767 | Ras Low Dom | Ethnc |
| 3768 | Ras Low Sak | Ethnc |
| 3769 | Ras High Dom | Ethnc |
| 3770 | Lama Cymbal | Ethnc |
| 3771 | Mondira | Ethnc |
| 3772 | Tibetan Bell | Ethnc |
| 3773 | Tibetan Bowl | Ethnc |
| 3774 | Finger Cymbal Opn LH | Ethnc |
| 3775 | Finger Cymbal Mt LH | Ethnc |
| 3776 | Finger Cymbal Opn RH | Ethnc |
| 3777 | Finger Cymbal Mt RH | Ethnc |
| 3778 | Finger Cymbal Mt L&R | Ethnc |
| 3779 | Zangooreh Roll | Ethnc |
| 3780 | Zangooreh Shot | Ethnc |
| 3781 | Shekere Shake Sw | Ethnc |
| 3782 | Shekere Down | Ethnc |
| 3783 | Shekere Up | Ethnc |
| 3784 | Shekere Slap | Ethnc |
| 3785 | TalkingDrum Open | Ethnc |
| 3786 | TalkingDrum Slap | Ethnc |
| 3787 | TalkingDrum Mute | Ethnc |
| 3788 | TalkingDrum Bend 1-4 | Ethnc |
| 3793 | Kasoor Dom | Ethnc |
| 3794 | Kasoor Sak | Ethnc |
| 3795 | Kheshba Dom | Ethnc |
| 3796 | Kheshba Sak | Ethnc |
| 3797 | Kenkeni Sw | Ethnc |
| 3798 | Kenkeni Close | Ethnc |
| 3799 | Kenkeni Open | Ethnc |
| 3800 | Neghareh Tom | Ethnc |
| 3801 | Neghareh Chap | Ethnc |
| 3802 | Neghareh Back | Ethnc |
| 3803 | Neghareh Snap | Ethnc |
| 3804 | Neghareh Eshareh | Ethnc |
| 3805 | Neghareh Roll | Ethnc |
| 3806 | Gosha Naghareh Lo | Ethnc |
| 3807 | Gosha Naghareh LoRim | Ethnc |
| 3808 | Gosha Naghareh LoFlm | Ethnc |
| 3809 | Gosha Naghareh Hi1 | Ethnc |
| 3810 | Gosha Naghareh Hi2 | Ethnc |
| 3811 | Gosha Naghareh HiRim | Ethnc |
| 3812 | Gosha Naghareh HiFlm | Ethnc |
| 3813 | Sangban Sw | Ethnc |
| 3814 | Sangban Close | Ethnc |
| 3815 | Sangban Open | Ethnc |
| 3816 | Dundun Bell Sw | Ethnc |
| 3817 | Dundun Bell Close | Ethnc |
| 3818 | Dundun Bell Open | Ethnc |
| 3821 | Chanchiki Chan | Ethnc |
| 3822 | Chanchiki Ki | Ethnc |
| 3823 | Atarigane Con | Ethnc |
| 3824 | Atarigane Chi | Ethnc |
| 3825 | Wa Taiko | Ethnc |
| 3826 | Oo Taiko1 Don | Ethnc |
| 3827 | Oo Taiko1 Ka | Ethnc |
| 3828 | Oo Taiko2 Don Soft | Ethnc |
| 3829 | Oo Taiko2 Don Hard | Ethnc |
| 3830 | Oo Taiko2 Zu | Ethnc |
| 3831 | Oo Taiko2 Ka | Ethnc |
| 3832 | Yagura Taiko1 Don | Ethnc |
| 3833 | Yagura Taiko1 Zu | Ethnc |
| 3834 | Yagura Taiko1 Ka | Ethnc |
| 3835 | Yagura Taiko2 Don | Ethnc |
| 3836 | Yagura Taiko2 Zu | Ethnc |
| 3837 | Yagura Taiko2 Ka | Ethnc |
| 3838 | Shime Taiko1 Ten | Ethnc |
| 3839 | Shime Taiko1 Tsu | Ethnc |
| 3840 | Shime Taiko1 Ku | Ethnc |
| 3841 | Shime Taiko2 Ten | Ethnc |
| 3842 | Shime Taiko2 Tsu | Ethnc |
| 3843 | Shime Taiko2 Ku | Ethnc |
| 3844 | Tsuzumi Pon | Ethnc |
| 3845 | Tsuzumi Pu | Ethnc |
| 3846 | Tsuzumi Chi | Ethnc |
| 3847 | Tsuzumi Ta | Ethnc |
| 3848 | Oo Kawa Chon | Ethnc |
| 3849 | Oo Kawa Tsu | Ethnc |
| 3850 | Oo Kawa Ton | Ethnc |
| 3851 | Small Tabla Dom | Ethnc |
| 3852 | Small Tabla Snap | Ethnc |
| 3853 | Small Tabla Sak | Ethnc |
| 3854 | Small Tabla Tak | Ethnc |
| 3855 | Big Tabla Dom | Ethnc |
| 3856 | Big Tabla Tak | Ethnc |
| 3857 | Big Tabla Sak | Ethnc |
| 3858 | Tabla Dom | Ethnc |
| 3859 | Tabla Tak1 | Ethnc |
| 3860 | Tabla Tak2 | Ethnc |
| 3861 | Tabla Tik1 | Ethnc |
| 3862 | Tabla Tik2 | Ethnc |
| 3863 | Tabla Tik3 | Ethnc |
| 3864 | Tabla Sak1 | Ethnc |
| 3865 | Tabla Tremolo | Ethnc |
| 3866 | Udu Finger | Ethnc |
| 3867 | Udu High | Ethnc |
| 3868 | Udu Low | Ethnc |
| 3869 | Udu Combi | Ethnc |
| 3870 | Udho Tom Hole | Ethnc |
| 3871 | Udho Tom Hole Stop | Ethnc |
| 3872 | Udho Back1 | Ethnc |
| 3873 | Udho Back2 | Ethnc |
| 3874 | Udho Chap Body | Ethnc |
| 3875 | Udho Chap Skin | Ethnc |
| 3876 | Udho Chap Top Hole | Ethnc |
| 3877 | Udho Flam Skin | Ethnc |
| 3878 | Udho Flam Body | Ethnc |
| 3879 | Udho Roll Body | Ethnc |
| 3880 | Udho Roll Skin | Ethnc |
| 3881 | Jahla Group Dom | Ethnc |
| 3882 | Jahla Group Sak | Ethnc |
| 3883 | Jahla Dom | Ethnc |
| 3884 | Jahla Sak | Ethnc |
| 3885 | Barasim Dom | Ethnc |
| 3886 | Barasim Sak | Ethnc |
| 3887 | Barasim Tak | Ethnc |
| 3888 | Taar Barashim1 Dom | Ethnc |
| 3889 | Taar Barashim1 Sak | Ethnc |
| 3890 | Taar Barashim1 Tak | Ethnc |
| 3891 | Taar Barashim2 Dom | Ethnc |
| 3892 | Taar Barashim2 Sak | Ethnc |
| 3893 | Taar Barashim2 Tak | Ethnc |
| 3894 | Taar Barashim3 Dom | Ethnc |
| 3895 | Taar Barashim3 Sak | Ethnc |
| 3896 | Taar Barashim4 Dom | Ethnc |
| 3897 | Taar Barashim4 Sak | Ethnc |
| 3898 | Taar Barashim Shake | Ethnc |
| 3899 | Sgl TaarBarashim Dom | Ethnc |
| 3900 | Sgl TaarBarashim Sak | Ethnc |
| 3901 | Sgl TaarBarashim Tak | Ethnc |
| 3902 | Tar Barashim Dom | Ethnc |
| 3903 | Tar Barashim Sak | Ethnc |
| 3904 | Tar Barashim Tak | Ethnc |
| 3905 | Segal Dom | Ethnc |
| 3906 | Segal Tak | Ethnc |
| 3907 | Twaisat1 | Ethnc |
| 3908 | Twaisat2 | Ethnc |
| 3909 | Twaisat3 | Ethnc |
| 3910 | Twaisat4 | Ethnc |
| 3911 | Twaisat5 | Ethnc |
| 3912 | AsmaDavulSideBdy 1-2 | Ethnc |
| 3915 | AsmaDavul L Side 1-2 | Ethnc |
| 3918 | AsmaDavul Both Sides | Ethnc |
| 3919 | AsmaDavul R Side 1-2 | Ethnc |
| 3922 | Koltuk Davul Dum 1-2 | Ethnc |
| 3925 | KoltukDavulTekeOp1-3 | Ethnc |
| 3929 | KoltukDavulTekOp 1-3 | Ethnc |
| 3933 | KoltukDavulOpenFlam | Ethnc |
| 3934 | Bodhran Opn Center | Ethnc |
| 3935 | Bodhran Opn Mid | Ethnc |
| 3936 | Bodhran Opn Edge | Ethnc |
| 3937 | Bodhran Stck Mt Cent | Ethnc |
| 3938 | Bodhran Stck Mt Mid | Ethnc |
| 3939 | Bodhran Stck Mt Edge | Ethnc |
| 3940 | Bodhran Finger Mt | Ethnc |
| 3941 | Bodhran Palm Mt | Ethnc |
| 3942 | Bodhran Op Rim Clk | Ethnc |
| 3943 | Bodhran Mt Rim Clk | Ethnc |
| 3944 | Bodhran Mt Rm Clk Rs | Ethnc |
| 3945 | Bodhran OpRimClk Rs | Ethnc |
| 3946 | Bodhran Grace Note | Ethnc |
| 3947 | Bodhran Harmonics | Ethnc |
| 3948 | Bodhran Drags | Ethnc |
| 3949 | Bodhran Mute Bend | Ethnc |
| 3950 | Bodhran Palm Slide1 | Ethnc |
| 3951 | Bodhran Palm Slide2 | Ethnc |
| 3952 | Bodhran Palm Slide3 | Ethnc |
| 3953 | Bodhran Palm Slide4 | Ethnc |
| 3954 | Bodhran Stck SldStrt | Ethnc |
| 3955 | Bodhran Stck Sld Mid | Ethnc |
| 3956 | Bodhran Stck Sld End | Ethnc |
| 3957 | Bendir Dum 1-2 | Ethnc |
| 3960 | Bendir Tek 1-3 | Ethnc |
| 3964 | Bendir Teke 1-3 | Ethnc |
| 3968 | Bendir Teke OpenFlam | Ethnc |
| 3969 | Bendir Slap 1-2 | Ethnc |
| 3972 | Bendir1 Tek Dead1-2 | Ethnc |
| 3973 | Bendir1 Tek Dead1 | Ethnc |
| 3974 | Bendir1 Tek Dead2 | Ethnc |
| 3975 | Bendir1 Teke Dead1-2 | Ethnc |
| 3976 | Bendir1 Teke Dead1 | Ethnc |
| 3977 | Bendir1 Teke Dead2 | Ethnc |
| 3978 | Bendir2 Lrg Dom Opn1 | Ethnc |
| 3979 | Bendir2 Lrg Dom Opn2 | Ethnc |
| 3980 | Bendir2 Lrg Dom Cls | Ethnc |
| 3981 | Bendir2 Lrg Sak1 | Ethnc |
| 3982 | Bendir2 Lrg Sak2 | Ethnc |
| 3983 | Bendir2 Lrg Tak Opn1 | Ethnc |
| 3984 | Bendir2 Lrg Tak Opn2 | Ethnc |
| 3988 | Bendir2 Lrg Flam | Ethnc |
| 3989 | Bendir2 Lrg Flam&Tak | Ethnc |
| 3990 | Tnsn Bendir1 Dom1 | Ethnc |
| 3991 | Tnsn Bendir1 Dom2 | Ethnc |
| 3992 | Tnsn Bendir1 TakOpn1 | Ethnc |
| 3993 | Tnsn Bendir1 TakOpn2 | Ethnc |
| 3994 | Tnsn Bendir1 TakOpn3 | Ethnc |
| 3995 | Tnsn Bendir1 TakCls1 | Ethnc |
| 3996 | Tnsn Bendir1 TakCls2 | Ethnc |
| 3997 | Tnsn Bendir1 TakCls3 | Ethnc |
| 3998 | Tnsn Bendir1 TakCls4 | Ethnc |
| 3999 | Tnsn Bendir1 TakMute | Ethnc |
| 4000 | Tnsn Bendir1 Roll | Ethnc |
| 4001 | Tnsn Bendir2 Dom Opn | Ethnc |
| 4002 | Tnsn Bendir2 Dom Cls | Ethnc |
| 4003 | Tnsn Bendir2 TakSml | Ethnc |
| 4004 | Tnsn Bendir2 TakOpn1 | Ethnc |
| 4005 | Tnsn Bendir2 TakOpn2 | Ethnc |
| 4006 | Tnsn Bendir2 TakOpn3 | Ethnc |
| 4007 | Tnsn Bendir2 TakOpn4 | Ethnc |
| 4008 | Tnsn Bendir2 TakCls1 | Ethnc |
| 4009 | Tnsn Bendir2 TakCls2 | Ethnc |
| 4010 | Tnsn Bendir2 TakCls3 | Ethnc |
| 4011 | Tnsn Bendir2 TakMute | Ethnc |
| 4012 | Tnsn Bendir2 DomRoll | Ethnc |
| 4013 | Mrcn Bendir1 Dom Opn | Ethnc |
| 4014 | Mrcn Bendir1 Dom Cls | Ethnc |
| 4015 | Mrcn Bendir1 Tik Opn | Ethnc |
| 4016 | Mrcn Bendir1 TikCls1 | Ethnc |
| 4017 | Mrcn Bendir1 TikCls2 | Ethnc |
| 4018 | Mrcn Bendir1 Zim | Ethnc |
| 4019 | Mrcn Bendir2 Dom Opn | Ethnc |
| 4020 | Mrcn Bendir2 Dom Cls | Ethnc |
| 4021 | Mrcn Bendir2 Tik Opn | Ethnc |
| 4022 | Mrcn Bendir2 TikCls1 | Ethnc |
| 4023 | Mrcn Bendir2 TikCls2 | Ethnc |
| 4024 | Mrcn Bendir2 Zim | Ethnc |
| 4025 | Mrcn Bendir3 Dom Opn | Ethnc |
| 4026 | Mrcn Bendir3 Edg Opn | Ethnc |
| 4027 | Mrcn Bendir3 Tik Opn | Ethnc |
| 4028 | Mrcn Bendir3 Tik Cls | Ethnc |
| 4029 | Mrcn Bendir3 Tik Stp | Ethnc |
| 4030 | AlgrnBendir Deza | Ethnc |
| 4031 | AlgrnBendir TakDroit | Ethnc |
| 4032 | AlgrnBendir TakGuche | Ethnc |
| 4033 | AlgrnBendir Kaf | Ethnc |
| 4034 | Iran Bendir1 Tom | Ethnc |
| 4035 | Iran Bendir1 Slap | Ethnc |
| 4036 | Iran Bendir1 Chap1 | Ethnc |
| 4037 | Iran Bendir1 Chap2 | Ethnc |
| 4038 | Iran Bendir1 Rim | Ethnc |
| 4039 | Iran Bendir1 Bck&Chp | Ethnc |
| 4040 | Iran Bendir1 Back | Ethnc |
| 4041 | Iran Bendir1 Roll | Ethnc |
| 4042 | Iran Bendir2 Tom | Ethnc |
| 4043 | Iran Bendir2 Slap | Ethnc |
| 4044 | Iran Bendir2 Chap1 | Ethnc |
| 4045 | Iran Bendir2 Chap2 | Ethnc |
| 4046 | Iran Bendir2 Chap Mt | Ethnc |
| 4047 | Iran Bendir2 Back | Ethnc |
| 4048 | Iran Bendir2 Bak Rim | Ethnc |
| 4049 | Iran Bendir2 Flam | Ethnc |
| 4050 | Iran Bendir2 FlamTom | Ethnc |
| 4051 | Iran Bendir2 FlamBck | Ethnc |
| 4052 | Iran Bendir2 Roll | Ethnc |
| 4053 | Iran Bendir2 RimRoll | Ethnc |
| 4054 | Sagat1 R Open | Ethnc |
| 4055 | Sagat1 R Close 1-2 | Ethnc |
| 4058 | Sagat1 L Open | Ethnc |
| 4059 | Sagat1 L Close 1-2 | Ethnc |
| 4062 | Sagat2 Close | Ethnc |
| 4063 | Sagat3 Open | Ethnc |
| 4064 | Sagat3 Close | Ethnc |
| 4065 | Sagat4 Open | Ethnc |
| 4066 | Sagat4 Close | Ethnc |
| 4067 | Sajat1 Open | Ethnc |
| 4068 | Sajat1 Close | Ethnc |
| 4069 | Sajat2 Open | Ethnc |
| 4070 | Sajat2 Close | Ethnc |
| 4071 | Sajat2 Hawan | Ethnc |
| 4072 | Riq1 Dum Mute | Ethnc |
| 4073 | Riq1 Dum Open 1-2 | Ethnc |
| 4076 | Riq1 Tek Open 1-2 | Ethnc |
| 4079 | Riq1 Tek Mute 1-2 | Ethnc |
| 4082 | Riq1 Teke Damped 1-2 | Ethnc |
| 4085 | Riq1 Teke Flam | Ethnc |
| 4086 | Riq1 TekMtMed 1-2 | Ethnc |
| 4089 | Riq1 TekOpnShrt 1-2 | Ethnc |
| 4092 | Riq1 TekeOpnShrt 1-2 | Ethnc |
| 4095 | Riq1 Tek Flam | Ethnc |
| 4096 | Riq1 Cymbal 1-2 | Ethnc |
| 4099 | Riq1 Cymbal Mute 1-2 | Ethnc |
| 4102 | Riq1 Full Open | Ethnc |
| 4103 | Riq1 ShakeA 1-2 | Ethnc |
| 4106 | Riq1 ShakeB 1-2 | Ethnc |
| 4109 | Riq1 Tremolo | Ethnc |
| 4110 | Riq2 Sak | Ethnc |
| 4111 | Riq3 Dom Open | Ethnc |
| 4112 | Riq3 Dom Close | Ethnc |
| 4113 | Riq3 Tak Open | Ethnc |
| 4114 | Riq3 Tak Close1 | Ethnc |
| 4115 | Riq3 Tak Close2 | Ethnc |
| 4116 | Riq3 Tak Snouj | Ethnc |
| 4117 | Riq3 Snouj Close1 | Ethnc |
| 4118 | Riq3 Snouj Close2 | Ethnc |
| 4119 | Riq3 Sak | Ethnc |
| 4120 | Riq3 Flam | Ethnc |
| 4121 | Riq3 Snouj Roll | Ethnc |
| 4122 | Req Sak | Ethnc |
| 4123 | Req Dom1 | Ethnc |
| 4124 | Req Dom2 | Ethnc |
| 4125 | Req Open | Ethnc |
| 4126 | Req Slap | Ethnc |
| 4127 | Req Sajat | Ethnc |
| 4128 | Req Tom & Zang | Ethnc |
| 4129 | Req Chap Zang Open | Ethnc |
| 4130 | Req Roll | Ethnc |
| 4131 | Req Sak SW | Ethnc |
| 4132 | Daf Tom | Ethnc |
| 4133 | Daf Tom bb | Ethnc |
| 4134 | Daf Slap Open | Ethnc |
| 4135 | Daf Slap Mute | Ethnc |
| 4136 | Daf Chap | Ethnc |
| 4137 | Daf Back1 | Ethnc |
| 4138 | Daf Back2 | Ethnc |
| 4139 | Daf Chain Up1 | Ethnc |
| 4140 | Daf Chain Down1 | Ethnc |
| 4141 | Daf Chain Up2 | Ethnc |
| 4142 | Daf Chain Down2 | Ethnc |
| 4143 | Daf Chap No Chain | Ethnc |
| 4144 | Daf Roll | Ethnc |
| 4145 | Daf Roll Chain | Ethnc |
| 4146 | Daf Roll Rim | Ethnc |
| 4147 | Daf Full Roll | Ethnc |
| 4148 | Daf Chain Roll | Ethnc |
| 4149 | Daf Whipping Roll | Ethnc |
| 4150 | Dayereh1 Tom | Ethnc |
| 4151 | Dayereh1 Tom Mute | Ethnc |
| 4152 | Dayereh1 Back | Ethnc |
| 4153 | Dayereh1 Back Mute1 | Ethnc |
| 4154 | Dayereh1 Back Mute2 | Ethnc |
| 4155 | Dayereh1 Snap | Ethnc |
| 4156 | Dayereh1 Chap | Ethnc |
| 4157 | Dayereh1 Soft Roll | Ethnc |
| 4158 | Dayereh1 Tom Roll | Ethnc |
| 4159 | Dayereh1 Rim Roll | Ethnc |
| 4160 | Dayereh1 Roll | Ethnc |
| 4161 | Dayereh2 Tom | Ethnc |
| 4162 | Dayereh2 Eshareh | Ethnc |
| 4163 | Dayereh2 Back | Ethnc |
| 4164 | Dayereh2 Snap | Ethnc |
| 4165 | Dayereh2 Flam Tom | Ethnc |
| 4166 | Dayereh2 Flam Back | Ethnc |
| 4167 | Dayereh2 Edge Roll | Ethnc |
| 4168 | Mazhar Dom Open | Ethnc |
| 4169 | Mazhar Dom Close | Ethnc |
| 4170 | Mazhar Tak Open | Ethnc |
| 4171 | Mazhar Tak Close | Ethnc |
| 4172 | Mazhar Sak Close | Ethnc |
| 4173 | Hollo Dum 1-2 | Ethnc |
| 4176 | Hollo Slap 1-2 | Ethnc |
| 4179 | Hollo FingerDead 1-2 | Ethnc |
| 4182 | Tombek Dum 1-2 | Ethnc |
| 4185 | Tombek Slap 1-2 | Ethnc |
| 4188 | Tombek Tek 1-3 | Ethnc |
| 4192 | TombekTekeIndFng 1-3 | Ethnc |
| 4196 | TombekTekeOthFng 1-3 | Ethnc |
| 4200 | Tombek Tek Dead Sw | Ethnc |
| 4201 | Tombek Tek Dead | Ethnc |
| 4202 | Tombek Tek Flam | Ethnc |
| 4203 | Tombek Slap Med 1-2 | Ethnc |
| 4206 | Tombek Teke 1-3 | Ethnc |
| 4210 | Tombak Tom1 | Ethnc |
| 4211 | Tombak Tom2 | Ethnc |
| 4212 | Tombak Back | Ethnc |
| 4213 | Tombak Snap | Ethnc |
| 4214 | Tombak Eshareh Left | Ethnc |
| 4215 | Tombak Eshareh Right | Ethnc |
| 4216 | Tombak Full Roll | Ethnc |
| 4217 | Tombak Timapni Roll | Ethnc |
| 4218 | Tombak Slap | Ethnc |
| 4219 | Tombak Chap1 | Ethnc |
| 4220 | Tombak Chap2 | Ethnc |
| 4221 | Tombak Back1 | Ethnc |
| 4222 | Tombak Back2 | Ethnc |
| 4223 | Tombak Pelang | Ethnc |
| 4224 | Tombak Nail Swish | Ethnc |
| 4225 | Tombak Flam1 | Ethnc |
| 4226 | Tombak Flam2 | Ethnc |
| 4227 | Tombak Flam & Back | Ethnc |
| 4228 | Tombak Roll 8fingers | Ethnc |
| 4229 | Tombak Tempo Tom | Ethnc |
| 4230 | Tombak Tempo Slap | Ethnc |
| 4231 | Tombak Tempo Chap | Ethnc |
| 4232 | Tombak Tempo Chap Mt | Ethnc |
| 4233 | Tombak Tempo Back | Ethnc |
| 4234 | Tombak Tempo Back Mt | Ethnc |
| 4235 | Tombak Tempo ChapFlm | Ethnc |
| 4236 | Tombak Tempo Roll | Ethnc |
| 4237 | Tempo Tom | Ethnc |
| 4238 | Tempo Tom Mute | Ethnc |
| 4239 | Tempo Tom Slap | Ethnc |
| 4240 | Tempo Chap Tom | Ethnc |
| 4241 | Tempo Chap1 | Ethnc |
| 4242 | Tempo Chap2 | Ethnc |
| 4243 | Tempo Chap Rim | Ethnc |
| 4244 | Tempo Chap Rim Mute | Ethnc |
| 4245 | Tempo Back1 | Ethnc |
| 4246 | Tempo Back2 | Ethnc |
| 4247 | Tempo Back Rim | Ethnc |
| 4248 | Tempo Snap Nail | Ethnc |
| 4249 | Tempo Flam | Ethnc |
| 4250 | Tempo Flam Tom | Ethnc |
| 4251 | Tempo Flam Bak | Ethnc |
| 4252 | Tempo Roll | Ethnc |
| 4253 | Tempo Rim Roll | Ethnc |
| 4254 | Tempo Gliss Up | Ethnc |
| 4255 | Tempo Gliss Down | Ethnc |
| 4256 | Darbuka1 Dum 1-2 | Ethnc |
| 4259 | Darbuka1 Teka1 1-3 | Ethnc |
| 4263 | Darbuka1 TekB 1-3 | Ethnc |
| 4267 | Darb1TekeIndFngA 1-3 | Ethnc |
| 4271 | Darb1TekeIndFngB 1-3 | Ethnc |
| 4275 | Darb1TekeOthFngA 1-3 | Ethnc |
| 4279 | Darb1TekeOthFngB 1-3 | Ethnc |
| 4283 | Darbuka1 Slap 1-2 | Ethnc |
| 4286 | Darbuka1 SlapMed 1-2 | Ethnc |
| 4289 | Darbuka1 TekeOpnFlam | Ethnc |
| 4290 | Darbuka1 RollOpen | Ethnc |
| 4291 | Darbuka1 TekeDmpFlam | Ethnc |
| 4292 | Darbuka1 Roll Close | Ethnc |
| 4293 | Darbuka1 TekDead 1-3 | Ethnc |
| 4297 | Darbuka1 TekDampd1-3 | Ethnc |
| 4301 | Darbuka1 TekeOpen1-3 | Ethnc |
| 4305 | Darbuka2 Dom LH | Ethnc |
| 4306 | Darbuka2 Dom RH | Ethnc |
| 4307 | Darbuka2 Sak1 | Ethnc |
| 4308 | Darbuka2 TakLIndxFng | Ethnc |
| 4309 | Darbuka2 TakRIndxFng | Ethnc |
| 4310 | Darbuka2 TakLRingFng | Ethnc |
| 4311 | Darbuka2 TakRRingFng | Ethnc |
| 4312 | Darbuka2 Tap1 | Ethnc |
| 4313 | Darbuka2 Tap2 | Ethnc |
| 4314 | Darbuka2 Flam1 | Ethnc |
| 4315 | Darbuka2 Flam2 | Ethnc |
| 4316 | Darbuka2 Tak Roll | Ethnc |
| 4317 | Darbuka3 Dom & Tak | Ethnc |
| 4318 | Darbuka3 Tak Finger | Ethnc |
| 4319 | Darbuka3 Tak BothHnd | Ethnc |
| 4320 | Darbuka3 Tak Close | Ethnc |
| 4321 | Darbuka3 Tak Mute | Ethnc |
| 4322 | Darbuka3 Sak1 | Ethnc |
| 4323 | Darbuka3 Sak2 | Ethnc |
| 4324 | Darbuka3 Sak3 | Ethnc |
| 4325 | Darbuka3 Rak1 | Ethnc |
| 4326 | Darbuka3 Rak2 | Ethnc |
| 4327 | Darbuka3 Gliss Down | Ethnc |
| 4328 | Darbuka3 Gliss Up | Ethnc |
| 4329 | Darbuka3 Feel Heel | Ethnc |
| 4330 | Darbuka3 Noise FX1 | Ethnc |
| 4331 | Darbuka3 Noise FX2 | Ethnc |
| 4332 | Darbuka3 Noise FX3 | Ethnc |
| 4333 | Darbuka3 Noise FX4 | Ethnc |
| 4334 | Darbuka3 Noise FX5 | Ethnc |
| 4335 | Darbuka3 Noise FX6 | Ethnc |
| 4336 | Darbuka3 Noise FX7 | Ethnc |
| 4337 | Darbuka3 Dom Roll | Ethnc |
| 4338 | Darbuka3 Sak Roll | Ethnc |
| 4339 | Darbuka3 RllTakToDom | Ethnc |
| 4340 | Darbouka Dom | Ethnc |
| 4341 | Darbouka Tak Close1 | Ethnc |
| 4342 | Darbouka Tak Close2 | Ethnc |
| 4343 | Darbouka Tak Close3 | Ethnc |
| 4344 | Darbouka Tak Close4 | Ethnc |
| 4345 | Darbouka Tak Open1 | Ethnc |
| 4346 | Darbouka Tak Open2 | Ethnc |
| 4347 | Darbouka Tak Open3 | Ethnc |
| 4348 | Darbouka Tak Open4 | Ethnc |
| 4349 | Darbouka Tak Open5 | Ethnc |
| 4350 | Darbouka Tak Open6 | Ethnc |
| 4351 | Darbouka Finger Roll | Ethnc |
| 4352 | Darbouka Hand Roll | Ethnc |
| 4353 | Zarb1 Slap | Ethnc |
| 4354 | Zarb1 Chap | Ethnc |
| 4355 | Zarb1 Back | Ethnc |
| 4356 | Zarb1 Flam Open | Ethnc |
| 4357 | Zarb1 Roll | Ethnc |
| 4358 | Zarb2 Tom | Ethnc |
| 4359 | Zarb2 Eshareh | Ethnc |
| 4360 | Zarb2 Chap | Ethnc |
| 4361 | Zarb2 Back | Ethnc |
| 4362 | Zarb2 Whipping | Ethnc |
| 4363 | Zarb2 Snap | Ethnc |
| 4364 | Zarb2 Full Roll | Ethnc |
| 4365 | Zarb2 Whipping Roll | Ethnc |
| 4366 | Daholla1 Dom LH | Ethnc |
| 4367 | Daholla1 Dom RH | Ethnc |
| 4368 | Daholla1 Tak1 | Ethnc |
| 4369 | Daholla1 Tak2 | Ethnc |
| 4370 | Daholla1 Tak3 | Ethnc |
| 4371 | Daholla1 Tak4 | Ethnc |
| 4372 | Daholla1 Sak | Ethnc |
| 4373 | Daholla1 Rak1 | Ethnc |
| 4374 | Daholla1 Rak2 | Ethnc |
| 4375 | Daholla1 Flam1 | Ethnc |
| 4376 | Daholla1 Flam2 | Ethnc |
| 4377 | Daholla1 Tak Roll | Ethnc |
| 4378 | Daholla2 Dom | Ethnc |
| 4381 | Daholla2 Sak | Ethnc |
| 4382 | Doholla1 Dom | Ethnc |
| 4383 | Doholla1 Tak | Ethnc |
| 4384 | Doholla1 Sak | Ethnc |
| 4385 | Doholla2 Dom | Ethnc |
| 4386 | Doholla2 Tak | Ethnc |
| 4387 | Doholla2 Sak | Ethnc |
| 4388 | Naghareh Tom | Ethnc |
| 4389 | Naghareh Roll | Ethnc |
| 4390 | Naghareh Chap | Ethnc |
| 4391 | Naghareh Snap | Ethnc |
| 4392 | Naghareh Back | Ethnc |
| 4393 | Naghareh Flam 3Fing | Ethnc |
| 4394 | Katem1 Dom1 | Ethnc |
| 4395 | Katem1 Dom2 | Ethnc |
| 4396 | Katem1 Tak Open1 | Ethnc |
| 4397 | Katem1 Tak Open2 | Ethnc |
| 4398 | Katem1 Sak1 | Ethnc |
| 4399 | Katem1 Sak2 | Ethnc |
| 4400 | Katem2 Dom1 | Ethnc |
| 4401 | Katem2 Dom2 | Ethnc |
| 4402 | Katem2 Tak Open1 | Ethnc |
| 4403 | Katem2 Tak Open2 | Ethnc |
| 4404 | Katem2 Tak Close1 | Ethnc |
| 4405 | Katem2 Tak Close2 | Ethnc |
| 4406 | Katem2 Sak | Ethnc |
| 4407 | Katem2 Sak Close1 | Ethnc |
| 4408 | Katem2 Sak Close2 | Ethnc |
| 4409 | Katem2 Flam1 | Ethnc |
| 4410 | Katem2 Flam2 | Ethnc |
| 4411 | Katem2 Trem Dom | Ethnc |
| 4412 | Katem2 Med Dom Opn1 | Ethnc |
| 4413 | Katem2 Med Dom Opn2 | Ethnc |
| 4414 | Katem2 Med Dom Opn3 | Ethnc |
| 4415 | Katem2 Med Dom Close | Ethnc |
| 4416 | Katem2 Med Tak1 | Ethnc |
| 4417 | Katem2 Med Tak2 | Ethnc |
| 4418 | Katem2 Med Sak1 | Ethnc |
| 4419 | Katem2 Med Sak2 | Ethnc |
| 4420 | Katem2 Med1 | Ethnc |
| 4421 | Katem2 Med2 | Ethnc |
| 4422 | Katem2 Med Flam | Ethnc |
| 4423 | Katem2 Med Flam&Tak | Ethnc |
| 4424 | Katem2 Sml Dom Opn | Ethnc |
| 4425 | Katem2 Sml Dom Cls1 | Ethnc |
| 4426 | Katem2 Sml Dom Cls2 | Ethnc |
| 4427 | Katem2 Sml Tak1 | Ethnc |
| 4428 | Katem2 Sml Tak2 | Ethnc |
| 4429 | Katem2 Sml Sak | Ethnc |
| 4430 | Katem2 Sml1 | Ethnc |
| 4431 | Katem2 Sml2 | Ethnc |
| 4432 | Katem2 Sml3 | Ethnc |
| 4433 | Katem2 Sml Flam | Ethnc |
| 4434 | Katem2 Sml Flam&Tak | Ethnc |
| 4435 | Katem2 Sml Fing Tak | Ethnc |
| 4436 | MoroccanTaarija1 Dom | Ethnc |
| 4437 | MoroccanTaarija1 Tik | Ethnc |
| 4438 | MoroccanTaarija2 Dom | Ethnc |
| 4439 | MoroccanTaarija2 Tik | Ethnc |
| 4440 | MoroccanTaarija3 Dom | Ethnc |
| 4441 | Marad Group1 Dom | Ethnc |
| 4442 | Marad Group1 Tak | Ethnc |
| 4443 | Marad Group1 Sak | Ethnc |
| 4444 | Marad Group2 Dom | Ethnc |
| 4445 | Marad Group2 Tak | Ethnc |
| 4446 | Marad Group2 Sak | Ethnc |
| 4447 | Marad1 Dom | Ethnc |
| 4448 | Marad1 Tak | Ethnc |
| 4449 | Marad1 Sak | Ethnc |
| 4450 | Marad2 Dom | Ethnc |
| 4451 | Marad2 Tak | Ethnc |
| 4452 | Marad2 Sak | Ethnc |
| 4453 | Sigal Marad Dom | Ethnc |
| 4454 | Sigal Marad Tak | Ethnc |
| 4455 | Sigal Marad Sak | Ethnc |
| 4456 | Kasik 1-2 | Ethnc |
| 4459 | Kasik Flam Dead | Ethnc |
| 4460 | Kasik Flam | Ethnc |
| 4461 | Bonges Dum 1-2 | Ethnc |
| 4464 | Bonges Tek 1-2 | Ethnc |
| 4467 | Bonges Slap | Ethnc |
| 4468 | Bonges Tek Flam | Ethnc |
| 4469 | Bonges Tek Roll | Ethnc |
| 4470 | Bonges Flam | Ethnc |
| 4471 | Bonges Flam Hi | Ethnc |
| 4472 | AlgrnGalal Daza | Ethnc |
| 4473 | AlgrnGalal Daza Gch | Ethnc |
| 4474 | AlgrnGalal Taka Drt | Ethnc |
| 4475 | AlgrnGalal Taka Gch | Ethnc |
| 4488 | Bones Triplet | Ethnc |
| 4518 | Manjoor Normal | Ethnc |
| 4519 | Arabic Zalgouta Opn | Ethnc |
| 4520 | Arabic Zalgouta Cls | Ethnc |
| 4521 | Clap T9-1 | PC |
| 4522 | Clap T9-2 | PC |
| 4523 | T9 ClapSD | PC |
| 4524 | Hard T9 Clap | PC |
| 4525 | T8 Clap Ac | PC |
| 4526 | T8 Clap NA | PC |
| 4527 | S&H T8 Clap | PC |
| 4528 | Elec T8 Clap | PC |
| 4529 | Clap AnSm | PC |
| 4530 | Electric Clap1 | PC |
| 4531 | Electric Clap2 | PC |
| 4532 | RX11 Clap | PC |
| 4533 | Clap Long Ambi St | PC |
| 4534 | Clap Short Ambi St | PC |
| 4537 | Dub Clap St | PC |
| 4538 | Trap Clap 1 St | PC |
| 4539 | Trap Clap 2 Mn | PC |
| 4540 | Trap Clap 3 St | PC |
| 4541 | Trap Clap 4 Mn | PC |
| 4542 | Trap Clap 5 Mn | PC |
| 4543 | Trap Clap Sw | PC |
| 4544 | HipHop Clap 1 St | PC |
| 4545 | HipHop Clap 2 St | PC |
| 4546 | EDM Clap St | PC |
| 4547 | House Clap 1 St | PC |
| 4548 | House Clap 2 St | PC |
| 4549 | House Clap 3 St | PC |
| 4550 | House Clap 4 St | PC |
| 4551 | Electro Clap 1 St | PC |
| 4552 | Electro Clap 2 St | PC |
| 4553 | HipHop Clap1 | PC |
| 4554 | HipHop Clap2 | PC |
| 4555 | HipHop Clap3 | PC |
| 4556 | HipHop Clap4 | PC |
| 4557 | HipHop Clap5 | PC |
| 4558 | HipHop Clap6 | PC |
| 4559 | HipHop Clap7 | PC |
| 4560 | HipHop Clap8 | PC |
| 4561 | HipHop Clap9 | PC |
| 4562 | HipHop Clap10 | PC |
| 4563 | HipHop Clap11 | PC |
| 4564 | HipHop Clap12 | PC |
| 4565 | HipHop Clap13 | PC |
| 4566 | HipHop Clap14 | PC |
| 4567 | Snap Digital St | PC |
| 4568 | Snap & Clap St | PC |
| 4569 | Snap Long Ambi St | PC |
| 4570 | Snap Smith Snap St | PC |
| 4571 | HipHop Snap1 | PC |
| 4572 | HipHop Snap2 | PC |
| 4573 | Conga T8 | PC |
| 4574 | T8 Conga Ac H | PC |
| 4575 | T8 Conga Ac M | PC |
| 4576 | T8 Conga Ac L | PC |
| 4577 | T8 Conga NA H | PC |
| 4578 | T8 Conga NA M | PC |
| 4579 | T8 Conga NA L | PC |
| 4580 | S&H T8 CongaH | PC |
| 4581 | S&H T8 CongaM | PC |
| 4582 | S&H T8 CongaL | PC |
| 4583 | Analog Conga | PC |
| 4584 | Cowbell T8 | PC |
| 4585 | T8 Cowbell Ac | PC |
| 4586 | T8 Cowbell NA | PC |
| 4587 | S&H T8 Cowbell | PC |
| 4588 | Elec T8 Cowbell | PC |
| 4589 | Cowbell RX11 | PC |
| 4590 | Cowbell AnCR | PC |
| 4591 | Electric Cowbell | PC |
| 4592 | Analog Shaker | PC |
| 4593 | PC Shaker1 | PC |
| 4594 | PC Shaker2 | PC |
| 4595 | Elec Shaker1 St | PC |
| 4596 | Elec Shaker2 St | PC |
| 4597 | Elec Shaker3 St | PC |
| 4598 | Elec Shaker4 St | PC |
| 4599 | Elec Shaker5 St | PC |
| 4600 | Tambourine RX5 | PC |
| 4601 | Tambourine AnCR | PC |
| 4602 | Electric Tambourine1 | PC |
| 4603 | Electric Tambourine2 | PC |
| 4604 | Electric Tambourine3 | PC |
| 4605 | Electric Tambourine4 | PC |
| 4606 | Elec Stick1 Mn | PC |
| 4607 | Elec Stick2 Mn | PC |
| 4608 | Elec Stick Sw | PC |
| 4609 | Elec Wood Block1 St | PC |
| 4610 | Elec Wood Block2 St | PC |
| 4611 | Elec Wood Block3 St | PC |
| 4612 | Elec Wood Block4 St | PC |
| 4613 | WB Fresh Elec St | PC |
| 4614 | MaracasT8-1 | PC |
| 4615 | MaracasT8-2 | PC |
| 4616 | MaracasT8-3 | PC |
| 4617 | Electric Maracas | PC |
| 4618 | Claves T8-1 | PC |
| 4619 | Claves T8-2 | PC |
| 4620 | Elec T8 Claves | PC |
| 4621 | Electric Triangle | PC |
| 4622 | HipHop Triangle Mn | PC |
| 4623 | House Triangle Mn | PC |
| 4624 | Elec Cabasa1 Mn | PC |
| 4625 | Elec Cabasa2 Mn | PC |
| 4626 | House Cabasa1 Mn | PC |
| 4627 | House Cabasa2 Mn | PC |
| 4628 | Analog Click | PC |
| 4629 | HipHop Flex1 | PC |
| 4630 | HipHop Flex2 | PC |
| 4631 | Trap Perc 1 St | PC |
| 4632 | Trap Perc 2 St | PC |
| 4633 | EDM Perc St | PC |
| 4634 | House Perc St | PC |
| 4635 | Electro Perc 1 St | PC |
| 4636 | Electro Perc 2 St | PC |
| 4637 | Electro Perc 3 St | PC |
| 4638 | Brip 1 St | PC |
| 4639 | Brip 2 St | PC |
| 4640 | HipHop Clunk St | PC |
| 4641 | Lipp Flex 1 Mn | PC |
| 4642 | Lipp Flex 2 Mn | PC |
| 4643 | Lipp Flex 3 Mn | PC |
| 4644 | Lipp Flex 4 Mn | PC |
| 4645 | Lipp Flex Sw1 | PC |
| 4646 | Lipp Flex Sw2 | PC |
| 4647 | Dub Misc 01 St | PC |
| 4648 | Dub Misc 02 St | PC |
| 4649 | Dub Misc 03 St | PC |
| 4650 | Dub Misc 04 St | PC |
| 4651 | Dub Misc 05 St | PC |
| 4652 | Dub Misc 06 St | PC |
| 4653 | Dub Misc 07 St | PC |
| 4654 | Dub Misc 08 St | PC |
| 4655 | Dub Misc 09 St | PC |
| 4656 | Dub Misc 10 St | PC |
| 4657 | Trap Misc 1 St | PC |
| 4658 | Trap Misc 2 St | PC |
| 4659 | Trap Misc 3 St | PC |
| 4660 | Trap Misc 4 St | PC |
| 4661 | Trap Misc 5 St | PC |
| 4662 | Trap Misc 6 St | PC |
| 4663 | Trap Misc 7 Mn | PC |
| 4664 | Trap Misc 8 St | PC |
| 4665 | Trap Misc 9 St | PC |
| 4666 | Trap Misc Sw | PC |
| 4667 | HipHop Misc Mn | PC |
| 4668 | EDM Misc 01 St | PC |
| 4669 | EDM Misc 02 St | PC |
| 4670 | EDM Misc 03 St | PC |
| 4671 | EDM Misc 04 St | PC |
| 4672 | EDM Misc 05 St | PC |
| 4673 | EDM Misc 06 St | PC |
| 4674 | EDM Misc 07 St | PC |
| 4675 | EDM Misc 08 St | PC |
| 4676 | EDM Misc 09 St | PC |
| 4677 | EDM Misc 10 St | PC |
| 4678 | EDM Misc 11 St | PC |
| 4679 | EDM Misc 12 Mn | PC |
| 4680 | House Misc 1 St | PC |
| 4681 | House Misc 2 St | PC |
| 4682 | House Misc 3 St | PC |
| 4683 | House Misc 4 St | PC |
| 4684 | House Misc 5 St | PC |
| 4685 | House Misc 6 Mn | PC |
| 4686 | Electro Misc 01 M | PC |
| 4687 | Electro Misc 02 St | PC |
| 4688 | Electro Misc 03 St | PC |
| 4689 | Electro Misc 04 St | PC |
| 4690 | Electro Misc 05 St | PC |
| 4691 | Electro Misc 06 St | PC |
| 4692 | Electro Misc 07 St | PC |
| 4693 | Electro Misc 08 St | PC |
| 4694 | Electro Misc 09 St | PC |
| 4695 | Electro Misc 10 St | PC |
| 4696 | Electro Misc 11 St | PC |
| 4697 | Electro Misc 12 St | PC |
| 4698 | Electro Misc 13 St | PC |
| 4699 | Rattle Mn | PC |
| 4700 | HipHop Smack St | PC |
| 4701 | HipHop Thock St | PC |
| 4702 | Tick 01 St | PC |
| 4703 | Tick 02 St | PC |
| 4704 | T8 Sub-1 M | PC |
| 4705 | T8 Sub-2 M | PC |
| 4706 | T8 Sub-3 M | PC |
| 4707 | T8 Sub-4 M | PC |
| 4708 | T8 Sub-5 M | PC |
| 4709 | Bd Snap 1-2 | Kick |
| 4712 | Bd Snap L1-2 | Kick |
| 4713 | Bd Snap R1-2 | Kick |
| 4714 | Bd Snap L1 | Kick |
| 4715 | Bd Snap L2 | Kick |
| 4716 | Bd Snap R1 | Kick |
| 4717 | Bd Snap R2 | Kick |
| 4718 | Bd Tight 1-2 | Kick |
| 4721 | Bd Tight L1-2 | Kick |
| 4722 | Bd Tight R1-2 | Kick |
| 4723 | Bd Tight L1 | Kick |
| 4724 | Bd Tight L2 | Kick |
| 4725 | Bd Tight R1 | Kick |
| 4726 | Bd Tight R2 | Kick |
| 4727 | Bd Ambience 1-2 | Kick |
| 4730 | Bd Ambience L1-2 | Kick |
| 4731 | Bd Ambience R1-2 | Kick |
| 4732 | Bd Ambience L1 | Kick |
| 4733 | Bd Ambience L2 | Kick |
| 4734 | Bd Ambience R1 | Kick |
| 4735 | Bd Ambience R2 | Kick |
| 4736 | Bd Normal St1-2 | Kick |
| 4737 | Bd Normal 1St | Kick |
| 4738 | Bd Normal 2St | Kick |
| 4739 | Bd Normal L1-2 | Kick |
| 4740 | Bd Normal R1-2 | Kick |
| 4741 | Bd Normal 1L | Kick |
| 4742 | Bd Normal 1R | Kick |
| 4743 | Bd Normal 2L | Kick |
| 4744 | Bd Normal 2R | Kick |
| 4745 | Bd Funk St1-2 | Kick |
| 4746 | Bd Funk 1St | Kick |
| 4747 | Bd Funk 2St | Kick |
| 4748 | Bd Funk L1-2 | Kick |
| 4749 | Bd Funk R1-2 | Kick |
| 4750 | Bd Funk 1 L | Kick |
| 4751 | Bd Funk 1 R | Kick |
| 4752 | Bd Funk 2 L | Kick |
| 4753 | Bd Funk 2 R | Kick |
| 4754 | Bd High St | Kick |
| 4755 | Bd High L | Kick |
| 4756 | Bd High R | Kick |
| 4757 | Bd Low St | Kick |
| 4758 | Bd Low L | Kick |
| 4759 | Bd Low R | Kick |
| 4760 | Bd H Son St | Kick |
| 4761 | Bd H Son L | Kick |
| 4762 | Bd H Son R | Kick |
| 4763 | Bd L Son St | Kick |
| 4764 | Bd L Son L | Kick |
| 4765 | Bd L Son R | Kick |
| 4766 | Bd Funk Son St | Kick |
| 4767 | Bd Funk Son L | Kick |
| 4768 | Bd Funk Son R | Kick |
| 4769 | Bd Rock1 St | Kick |
| 4770 | Bd Rock1 L | Kick |
| 4771 | Bd Rock1 R | Kick |
| 4772 | Bd Rock2 St | Kick |
| 4773 | Bd Rock2 L | Kick |
| 4774 | Bd Rock2 R | Kick |
| 4775 | Bd Dry1 | Kick |
| 4776 | Bd Dry2 | Kick |
| 4777 | Bd Pop | Kick |
| 4778 | Bd Var1 | Kick |
| 4779 | Bd Var2 | Kick |
| 4780 | Bd Room1 | Kick |
| 4781 | Bd Room2 | Kick |
| 4782 | Bd Room3 | Kick |
| 4783 | Bd Jazz1-2St | Kick |
| 4784 | Bd Jazz1-2L | Kick |
| 4785 | Bd Jazz1-2R | Kick |
| 4786 | Bd Jazz1St | Kick |
| 4787 | Bd Jazz1L | Kick |
| 4788 | Bd Jazz1R | Kick |
| 4789 | Bd Jazz2St | Kick |
| 4790 | Bd Jazz2L | Kick |
| 4791 | Bd Jazz2R | Kick |
| 4792 | Bd FK Jazz St | Kick |
| 4793 | Bd FK Jazz L | Kick |
| 4794 | Bd FK Jazz R | Kick |
| 4795 | Bd PL Jazz HiSna Sw | Kick |
| 4796 | Bd PowerA 1-2St | Kick |
| 4797 | Bd PowerA 1-2L | Kick |
| 4798 | Bd PowerA 1-2R | Kick |
| 4799 | Bd PowerA 1St | Kick |
| 4800 | Bd PowerA 1L | Kick |
| 4801 | Bd PowerA 1R | Kick |
| 4802 | Bd PowerA 2St | Kick |
| 4803 | Bd PowerA 2L | Kick |
| 4804 | Bd PowerA 2R | Kick |
| 4805 | Bd PowerB 1-2St | Kick |
| 4806 | Bd PowerB 1-2L | Kick |
| 4807 | Bd PowerB 1-2R | Kick |
| 4808 | Bd PowerB 1St | Kick |
| 4809 | Bd PowerB 1L | Kick |
| 4810 | Bd PowerB 1R | Kick |
| 4811 | Bd PowerB 2St | Kick |
| 4812 | Bd PowerB 2L | Kick |
| 4813 | Bd PowerB 2R | Kick |
| 4814 | Bd Maple Close 1-2St | Kick |
| 4815 | Bd Maple Close 1-2 L | Kick |
| 4816 | Bd Maple Close 1-2 R | Kick |
| 4817 | Bd Maple Close 1 St | Kick |
| 4818 | Bd Maple Close 1 L | Kick |
| 4819 | Bd Maple Close 1 R | Kick |
| 4820 | Bd Maple Close 2 St | Kick |
| 4821 | Bd Maple Close 2 L | Kick |
| 4822 | Bd Maple Close 2 R | Kick |
| 4823 | Bd Maple Open 1-2 St | Kick |
| 4824 | Bd Maple Open 1-2 L | Kick |
| 4825 | Bd Maple Open 1-2 R | Kick |
| 4826 | Bd Maple Open 1 St | Kick |
| 4827 | Bd Maple Open 1 L | Kick |
| 4828 | Bd Maple Open 1 R | Kick |
| 4829 | Bd Maple Open 2 St | Kick |
| 4830 | Bd Maple Open 2 L | Kick |
| 4831 | Bd Maple Open 2 R | Kick |
| 4832 | Bd Oak Open 1-2 St | Kick |
| 4833 | Bd Oak Open 1-2 L | Kick |
| 4834 | Bd Oak Open 1-2 R | Kick |
| 4835 | Bd Oak Open 1 St | Kick |
| 4836 | Bd Oak Open 1 L | Kick |
| 4837 | Bd Oak Open 1 R | Kick |
| 4838 | Bd Oak Open 2 St | Kick |
| 4839 | Bd Oak Open 2 L | Kick |
| 4840 | Bd Oak Open 2 R | Kick |
| 4841 | Bd Oak Close 1-2 St | Kick |
| 4842 | Bd Oak Close 1-2 L | Kick |
| 4843 | Bd Oak Close 1-2 R | Kick |
| 4844 | Bd Oak Close 1 St | Kick |
| 4845 | Bd Oak Close 1 L | Kick |
| 4846 | Bd Oak Close 1 R | Kick |
| 4847 | Bd Oak Close 2 St | Kick |
| 4848 | Bd Oak Close 2 L | Kick |
| 4849 | Bd Oak Close 2 R | Kick |
| 4850 | Bd NJz Closed 1-2 St | Kick |
| 4851 | Bd NJz Closed 1-2 L | Kick |
| 4852 | Bd NJz Closed 1-2 R | Kick |
| 4853 | Bd NJz Closed 1 St | Kick |
| 4854 | Bd NJz Closed 1 L | Kick |
| 4855 | Bd NJz Closed 1 R | Kick |
| 4856 | Bd NJz Closed 2 St | Kick |
| 4857 | Bd NJz Closed 2 L | Kick |
| 4858 | Bd NJz Closed 2 R | Kick |
| 4859 | Bd NJz Open 1-2 St | Kick |
| 4860 | Bd NJz Open 1-2 L | Kick |
| 4861 | Bd NJz Open 1-2 R | Kick |
| 4862 | Bd NJz Open 1 St | Kick |
| 4863 | Bd NJz Open 1 L | Kick |
| 4864 | Bd NJz Open 1 R | Kick |
| 4865 | Bd NJz Open 2 St | Kick |
| 4866 | Bd NJz Open 2 L | Kick |
| 4867 | Bd NJz Open 2 R | Kick |
| 4868 | Bd GranCasaA Open St | Kick |
| 4869 | Bd GranCasaA Open L | Kick |
| 4870 | Bd GranCasaA Open R | Kick |
| 4871 | Bd GranCasaA Mute St | Kick |
| 4872 | Bd GranCasaA Mute L | Kick |
| 4873 | Bd GranCasaA Mute R | Kick |
| 4874 | Bd GranCasaB 1-3 St | Kick |
| 4875 | Bd GranCasaB 1-3 L | Kick |
| 4876 | Bd GranCasaB 1-3 R | Kick |
| 4877 | Bd GranCasaB 1 St | Kick |
| 4878 | Bd GranCasaB 1 L | Kick |
| 4879 | Bd GranCasaB 1 R | Kick |
| 4880 | Bd GranCasaB 2 St | Kick |
| 4881 | Bd GranCasaB 2 L | Kick |
| 4882 | Bd GranCasaB 2 R | Kick |
| 4883 | Bd GranCasaB 3 St | Kick |
| 4884 | Bd GranCasaB 3 L | Kick |
| 4885 | Bd GranCasaB 3 R | Kick |
| 4886 | Bd GranCasaB Hoop St | Kick |
| 4887 | Bd GranCasaB Hoop L | Kick |
| 4888 | Bd GranCasaB Hoop R | Kick |
| 4889 | Bd GranCasaB Mfl St | Kick |
| 4890 | Bd GranCasaB Mfl L | Kick |
| 4891 | Bd GranCasaB Mfl R | Kick |
| 4892 | Bd Std Kick | Kick |
| 4893 | AT Kick Sw | Kick |
| 4894 | GT Kick1 Sw | Kick |
| 4895 | GT Kick2 Sw | Kick |
| 4896 | PL Kick1 Sw | Kick |
| 4897 | PL Kick2 Sw | Kick |
| 4898 | Bd Gate | Kick |
| 4899 | Bd FX Gate | Kick |
| 4900 | Bd DanceGate1 | Kick |
| 4901 | Bd DanceGate2 | Kick |
| 4902 | Bd T9-1 | Kick |
| 4903 | Bd T9-2 | Kick |
| 4904 | Bd T9-3 | Kick |
| 4905 | Bd T9-4 | Kick |
| 4906 | Bd T9 Hd1 | Kick |
| 4907 | Bd T9 Hd2 | Kick |
| 4908 | Bd T9 Hd3 | Kick |
| 4909 | T9 BD 1-1 | Kick |
| 4910 | T9 BD 1-2 | Kick |
| 4911 | T9 BD 1-3 | Kick |
| 4912 | T9 BD 1-4 | Kick |
| 4913 | T9 BD 2-1 | Kick |
| 4914 | T9 BD 2-2 | Kick |
| 4915 | T9 BD 2-3 | Kick |
| 4916 | T9 BD 2-4 | Kick |
| 4919 | Hard T9 BD | Kick |
| 4920 | Hard T9 BD Revrese | Kick |
| 4921 | Elec T9 BD | Kick |
| 4922 | Bd T8-1 | Kick |
| 4923 | Bd T8-2 | Kick |
| 4924 | Bd T8-3 | Kick |
| 4930 | S&H T8 BD | Kick |
| 4931 | Elec T8 BD | Kick |
| 4932 | Bd AnSm | Kick |
| 4933 | Bd AnCR | Kick |
| 4934 | Bd RX11 | Kick |
| 4935 | Bd Human1 | Kick |
| 4936 | Bd Human2 | Kick |
| 4937 | Bd Brip | Kick |
| 4938 | Bd BlpHd | Kick |
| 4939 | Bd Jungle1 | Kick |
| 4940 | Bd Jungle2 | Kick |
| 4941 | Bd Jungle3 | Kick |
| 4942 | Bd D&B1 | Kick |
| 4943 | Bd D&B2 | Kick |
| 4944 | Bd R&B1 | Kick |
| 4945 | Bd R&B2 | Kick |
| 4946 | Bd Hip Deep | Kick |
| 4947 | Bd Break Deep | Kick |
| 4948 | Bd Break1 | Kick |
| 4949 | Bd Break2 | Kick |
| 4950 | Bd Break Heavy | Kick |
| 4951 | Bd Break Hard | Kick |
| 4952 | Bd Distortion1 | Kick |
| 4953 | Bd Distortion2 | Kick |
| 4954 | Bd Distortion3 | Kick |
| 4955 | Bd Distortion4 | Kick |
| 4956 | Bd Distortion5 | Kick |
| 4957 | Bd Distortion RM | Kick |
| 4958 | Bd + HH | Kick |
| 4959 | Artifact BD St | Kick |
| 4960 | Kindle BD St | Kick |
| 4961 | Biting BD | Kick |
| 4962 | Fresh BD St | Kick |
| 4963 | Smith BD St | Kick |
| 4964 | Light BD | Kick |
| 4965 | Crackle BD St | Kick |
| 4966 | Electric BD St | Kick |
| 4967 | Clink BD St | Kick |
| 4968 | Bd FxHammer | Kick |
| 4969 | Bd ZapHard | Kick |
| 4970 | Bd ZapMid | Kick |
| 4971 | Bd Sustain | Kick |
| 4972 | Bd TekPower | Kick |
| 4973 | Bd Hard Long | Kick |
| 4974 | Bd Analog Tight | Kick |
| 4975 | Bd Analog Hard | Kick |
| 4976 | Bd Lo-Fi | Kick |
| 4977 | Bd ThickSkin | Kick |
| 4978 | Bd Slimy | Kick |
| 4979 | Bd Elec1 | Kick |
| 4980 | Bd Elec2 | Kick |
| 4981 | Bd Elec3 | Kick |
| 4982 | Bd Elec4 | Kick |
| 4983 | Bd ElecComp1 | Kick |
| 4984 | Bd ElecComp2 | Kick |
| 4985 | Bd ElecComp3 | Kick |
| 4986 | Bd ElecFX1 | Kick |
| 4987 | Bd ElecFX2 | Kick |
| 4988 | Bd ElecGate | Kick |
| 4989 | Bd ElecClick | Kick |
| 4990 | Bd ElecPower1 | Kick |
| 4991 | Bd ElecPower2 | Kick |
| 4992 | Bd Techno L | Kick |
| 4993 | Bd Techno Q | Kick |
| 4994 | Bd NeoKick | Kick |
| 4995 | Bd HrdSpecial | Kick |
| 4996 | Bd Hybrid1 | Kick |
| 4997 | Bd Hybrid2 | Kick |
| 4998 | Bd NewPop1 | Kick |
| 4999 | Bd NewPop2 | Kick |
| 5000 | Bd NewPop3 | Kick |
| 5001 | Bd NewPop4 | Kick |
| 5002 | Bd Stack1 | Kick |
| 5003 | Bd Stack2 | Kick |
| 5004 | Bd Stack3 | Kick |
| 5005 | Bd Stack4 | Kick |
| 5006 | Bd Stack5 | Kick |
| 5007 | Bd Stack6 | Kick |
| 5008 | Bd Stack7 | Kick |
| 5009 | Bd TB Basic | Kick |
| 5010 | Bd TB Comp | Kick |
| 5011 | Bd TB PDist1 | Kick |
| 5012 | Bd TB PDist2 | Kick |
| 5013 | Bd EDM01 | Kick |
| 5014 | Bd EDM02 | Kick |
| 5015 | Bd EDM03 | Kick |
| 5016 | Bd EDM04 | Kick |
| 5017 | Bd EDM05 | Kick |
| 5018 | Bd EDM06 | Kick |
| 5019 | Bd EDM07 | Kick |
| 5020 | Bd EDM08 | Kick |
| 5021 | Bd EDM09 | Kick |
| 5022 | Bd EDM10 | Kick |
| 5023 | Bd EDM Gate | Kick |
| 5024 | Bd LongBass | Kick |
| 5025 | Bd Body1 Hard | Kick |
| 5026 | Bd Body1 Soft | Kick |
| 5027 | Bd Body2 | Kick |
| 5028 | Bd Body3 | Kick |
| 5029 | Dub BD 1 Mn | Kick |
| 5030 | Dub BD 2 St | Kick |
| 5031 | Dub BD 3 Mn | Kick |
| 5032 | Dub BD 4 Mn | Kick |
| 5033 | Dub BD 5 St | Kick |
| 5034 | Dub BD 6 St | Kick |
| 5035 | Trap BD 1 Mn | Kick |
| 5036 | Trap BD 2 Mn | Kick |
| 5037 | EDM BD 1 Mn | Kick |
| 5038 | EDM BD 2 St | Kick |
| 5039 | EDM BD 3 Mn | Kick |
| 5040 | EDM BD 4 Mn | Kick |
| 5041 | EDM BD 5 Mn | Kick |
| 5042 | House BD 1 St | Kick |
| 5043 | House BD 2 St | Kick |
| 5044 | House BD 3 St | Kick |
| 5045 | House BD 4 Mn | Kick |
| 5046 | Electro BD 1 Mn | Kick |
| 5047 | Electro BD 2 Mn | Kick |
| 5048 | Electro BD 3 Mn | Kick |
| 5049 | Electro BD 4 St | Kick |
| 5050 | Bd HipHop1 | Kick |
| 5051 | Bd HipHop2 | Kick |
| 5052 | Bd HipHop3 | Kick |
| 5053 | Bd HipHop4 | Kick |
| 5054 | Bd HipHop5 | Kick |
| 5055 | Bd HipHop6 | Kick |
| 5056 | Bd HipHop7 | Kick |
| 5057 | Bd HipHop8 | Kick |
| 5058 | Bd HipHop9 | Kick |
| 5059 | Bd HipHop10 | Kick |
| 5060 | Bd HipHop11 | Kick |
| 5061 | Bd HipHop12 | Kick |
| 5062 | Bd HipHop13 | Kick |
| 5063 | HipHop BD 1 St | Kick |
| 5064 | HipHop BD 2 Mn | Kick |
| 5065 | HipHop BD 3 Mn | Kick |
| 5066 | HipHop BD 4 Mn | Kick |
| 5067 | HipHop BD 5 Mn | Kick |
| 5068 | Sd Bld St1-4 | Snare |
| 5069 | Sd Bld St1-3 | Snare |
| 5070 | Sd Bld St2-4 | Snare |
| 5071 | Sd Bld St1-2 | Snare |
| 5072 | Sd Bld St2-3 | Snare |
| 5073 | Sd Bld St3-4 | Snare |
| 5074 | Sd Bld St1 | Snare |
| 5075 | Sd Bld St2 | Snare |
| 5076 | Sd Bld St3 | Snare |
| 5077 | Sd Bld St4 | Snare |
| 5078 | Sd Bld L1-4 | Snare |
| 5079 | Sd Bld R1-4 | Snare |
| 5080 | Sd Bld L1 | Snare |
| 5081 | Sd Bld L2 | Snare |
| 5082 | Sd Bld L3 | Snare |
| 5083 | Sd Bld L4 | Snare |
| 5084 | Sd Bld R1 | Snare |
| 5085 | Sd Bld R2 | Snare |
| 5086 | Sd Bld R3 | Snare |
| 5087 | Sd Bld R4 | Snare |
| 5088 | Sd Soul St1-4 | Snare |
| 5089 | Sd Soul St1-3 | Snare |
| 5090 | Sd Soul St2-4 | Snare |
| 5091 | Sd Soul St1-2 | Snare |
| 5092 | Sd Soul St2-3 | Snare |
| 5093 | Sd Soul St3-4 | Snare |
| 5094 | Sd Soul L1-4 | Snare |
| 5095 | Sd Soul R1-4 | Snare |
| 5096 | Sd Soul St1 | Snare |
| 5097 | Sd Soul St2 | Snare |
| 5098 | Sd Soul St3 | Snare |
| 5099 | Sd Soul St4 | Snare |
| 5100 | Sd Soul L1 | Snare |
| 5101 | Sd Soul L2 | Snare |
| 5102 | Sd Soul L3 | Snare |
| 5103 | Sd Soul L4 | Snare |
| 5104 | Sd Soul R1 | Snare |
| 5105 | Sd Soul R2 | Snare |
| 5106 | Sd Soul R3 | Snare |
| 5107 | Sd Soul R4 | Snare |
| 5108 | Sd Strong St1-4 | Snare |
| 5109 | Sd Strong St1-3 | Snare |
| 5110 | Sd Strong St2-4 | Snare |
| 5111 | Sd Strong St1-2 | Snare |
| 5112 | Sd Strong St2-3 | Snare |
| 5113 | Sd Strong St3-4 | Snare |
| 5114 | Sd Strong St1 | Snare |
| 5115 | Sd Strong St2 | Snare |
| 5116 | Sd Strong St3 | Snare |
| 5117 | Sd Strong St4 | Snare |
| 5118 | Sd Strong L1-4 | Snare |
| 5119 | Sd Strong R1-4 | Snare |
| 5120 | Sd Strong L1 | Snare |
| 5121 | Sd Strong L2 | Snare |
| 5122 | Sd Strong L3 | Snare |
| 5123 | Sd Strong L4 | Snare |
| 5124 | Sd Strong R1 | Snare |
| 5125 | Sd Strong R2 | Snare |
| 5126 | Sd Strong R3 | Snare |
| 5127 | Sd Strong R4 | Snare |
| 5128 | Sd Rng St1-4 | Snare |
| 5129 | Sd Rng St1-3 | Snare |
| 5130 | Sd Rng St2-4 | Snare |
| 5131 | Sd Rng St1-2 | Snare |
| 5132 | Sd Rng St2-3 | Snare |
| 5133 | Sd Rng St3-4 | Snare |
| 5134 | Sd Rng St1 | Snare |
| 5135 | Sd Rng St2 | Snare |
| 5136 | Sd Rng St3 | Snare |
| 5137 | Sd Rng St4 | Snare |
| 5138 | Sd Rng L1-4 | Snare |
| 5139 | Sd Rng R1-4 | Snare |
| 5140 | Sd Rng L1 | Snare |
| 5141 | Sd Rng L2 | Snare |
| 5142 | Sd Rng L3 | Snare |
| 5143 | Sd Rng L4 | Snare |
| 5144 | Sd Rng R1 | Snare |
| 5145 | Sd Rng R2 | Snare |
| 5146 | Sd Rng R3 | Snare |
| 5147 | Sd Rng R4 | Snare |
| 5148 | Sd Normal St1-4 | Snare |
| 5149 | Sd Normal St1-3 | Snare |
| 5150 | Sd Normal St2-4 | Snare |
| 5151 | Sd Normal St1-2 | Snare |
| 5152 | Sd Normal St2-3 | Snare |
| 5153 | Sd Normal St3-4 | Snare |
| 5154 | Sd Normal 1St | Snare |
| 5155 | Sd Normal 2St | Snare |
| 5156 | Sd Normal 3St | Snare |
| 5157 | Sd Normal 4St | Snare |
| 5158 | Sd Normal L1-4 | Snare |
| 5159 | Sd Normal R1-4 | Snare |
| 5160 | Sd Normal 1L | Snare |
| 5161 | Sd Normal 1R | Snare |
| 5162 | Sd Normal 2L | Snare |
| 5163 | Sd Normal 2R | Snare |
| 5164 | Sd Normal 3L | Snare |
| 5165 | Sd Normal 3R | Snare |
| 5166 | Sd Normal 4L | Snare |
| 5167 | Sd Normal 4R | Snare |
| 5168 | Sd Funk St1-3 | Snare |
| 5169 | Sd Funk St1-2 | Snare |
| 5170 | Sd Funk St2-3 | Snare |
| 5171 | Sd Funk St13 | Snare |
| 5172 | Sd Funk 1St | Snare |
| 5173 | Sd Funk 2St | Snare |
| 5174 | Sd Funk 3St | Snare |
| 5175 | Sd Funk L1-3 | Snare |
| 5176 | Sd Funk R1-3 | Snare |
| 5177 | Sd Funk 1L | Snare |
| 5178 | Sd Funk 1R | Snare |
| 5179 | Sd Funk 2L | Snare |
| 5180 | Sd Funk 2R | Snare |
| 5181 | Sd Funk 3L | Snare |
| 5182 | Sd Funk 3R | Snare |
| 5183 | Sd Funk Ay St | Snare |
| 5184 | Sd Funk Ay L | Snare |
| 5185 | Sd Funk Ay R | Snare |
| 5186 | Sd Basic St1-3 | Snare |
| 5187 | Sd Basic St1-2 | Snare |
| 5188 | Sd Basic St2-3 | Snare |
| 5189 | Sd Basic St13 | Snare |
| 5190 | Sd Basic 1St | Snare |
| 5191 | Sd Basic 2St | Snare |
| 5192 | Sd Basic 3St | Snare |
| 5193 | Sd Basic L1-3 | Snare |
| 5194 | Sd Basic R1-3 | Snare |
| 5195 | Sd Basic 1L | Snare |
| 5196 | Sd Basic 1R | Snare |
| 5197 | Sd Basic 2L | Snare |
| 5198 | Sd Basic 2R | Snare |
| 5199 | Sd Basic 3L | Snare |
| 5200 | Sd Basic 3R | Snare |
| 5201 | Sd SonA St1-4 | Snare |
| 5202 | Sd SonA St1-3 | Snare |
| 5203 | Sd SonA St2-4 | Snare |
| 5204 | Sd SonA St1-2 | Snare |
| 5205 | Sd SonA St2-3 | Snare |
| 5206 | Sd SonA St3-4 | Snare |
| 5207 | Sd SonA 1St | Snare |
| 5208 | Sd SonA 2St | Snare |
| 5209 | Sd SonA 3St | Snare |
| 5210 | Sd SonA 4St | Snare |
| 5211 | Sd SonA L1-4 | Snare |
| 5212 | Sd SonA R1-4 | Snare |
| 5213 | Sd SonA 1L | Snare |
| 5214 | Sd SonA 1R | Snare |
| 5215 | Sd SonA 2L | Snare |
| 5216 | Sd SonA 2R | Snare |
| 5217 | Sd SonA 3L | Snare |
| 5218 | Sd SonA 3R | Snare |
| 5219 | Sd SonA 4L | Snare |
| 5220 | Sd SonA 4R | Snare |
| 5221 | Sd Blues St1-3 | Snare |
| 5222 | Sd Blues St1-2 | Snare |
| 5223 | Sd Blues St2-3 | Snare |
| 5224 | Sd Blues St13 | Snare |
| 5225 | Sd Blues 1St | Snare |
| 5226 | Sd Blues 2St | Snare |
| 5227 | Sd Blues 3St | Snare |
| 5228 | Sd Blues L1-3 | Snare |
| 5229 | Sd Blues R1-3 | Snare |
| 5230 | Sd Blues 1L | Snare |
| 5231 | Sd Blues 1R | Snare |
| 5232 | Sd Blues 2L | Snare |
| 5233 | Sd Blues 2R | Snare |
| 5234 | Sd Blues 3L | Snare |
| 5235 | Sd Blues 3R | Snare |
| 5236 | Sd BluesHeart St1-3 | Snare |
| 5237 | Sd BluesHeart St1-2 | Snare |
| 5238 | Sd BluesHeart St2-3 | Snare |
| 5239 | Sd BluesHeart St13 | Snare |
| 5240 | Sd BluesHeart 1St | Snare |
| 5241 | Sd BluesHeart 2St | Snare |
| 5242 | Sd BluesHeart 3St | Snare |
| 5243 | Sd BluesHeart L1-3 | Snare |
| 5244 | Sd BluesHeart R1-3 | Snare |
| 5245 | Sd BluesHeart 1L | Snare |
| 5246 | Sd BluesHeart 1R | Snare |
| 5247 | Sd BluesHeart 2L | Snare |
| 5248 | Sd BluesHeart 2R | Snare |
| 5249 | Sd BluesHeart 3L | Snare |
| 5250 | Sd BluesHeart 3R | Snare |
| 5251 | Sd Tight St1-4 | Snare |
| 5252 | Sd Tight St1-3 | Snare |
| 5253 | Sd Tight St2-4 | Snare |
| 5254 | Sd Tight St1-2 | Snare |
| 5255 | Sd Tight St2-3 | Snare |
| 5256 | Sd Tight St3-4 | Snare |
| 5257 | Sd Tight 1St | Snare |
| 5258 | Sd Tight 2St | Snare |
| 5259 | Sd Tight 3St | Snare |
| 5260 | Sd Tight 4St | Snare |
| 5261 | Sd Tight L1-4 | Snare |
| 5262 | Sd Tight R1-4 | Snare |
| 5263 | Sd Tight 1L | Snare |
| 5264 | Sd Tight 1R | Snare |
| 5265 | Sd Tight 2L | Snare |
| 5266 | Sd Tight 2R | Snare |
| 5267 | Sd Tight 3L | Snare |
| 5268 | Sd Tight 3R | Snare |
| 5269 | Sd Tight 4L | Snare |
| 5270 | Sd Tight 4R | Snare |
| 5271 | Sd Hip St1-2 | Snare |
| 5272 | Sd Hip 1St | Snare |
| 5273 | Sd Hip 2St | Snare |
| 5274 | Sd Hip L1-2 | Snare |
| 5275 | Sd Hip R1-2 | Snare |
| 5276 | Sd Hip 1L | Snare |
| 5277 | Sd Hip 1R | Snare |
| 5278 | Sd Hip 2L | Snare |
| 5279 | Sd Hip 2R | Snare |
| 5280 | Sd Rock Open1 St | Snare |
| 5281 | Sd Rock Open1 L | Snare |
| 5282 | Sd Rock Open1 R | Snare |
| 5283 | Sd Rock Mute1 St | Snare |
| 5284 | Sd Rock Mute1 L | Snare |
| 5285 | Sd Rock Mute1 R | Snare |
| 5286 | Sd Rock Rim1 St | Snare |
| 5287 | Sd Rock Rim1 L | Snare |
| 5288 | Sd Rock Rim1 R | Snare |
| 5289 | Sd Rock Open2 St | Snare |
| 5290 | Sd Rock Open2 L | Snare |
| 5291 | Sd Rock Open2 R | Snare |
| 5292 | Sd Rock Mute2 St | Snare |
| 5293 | Sd Rock Mute2 L | Snare |
| 5294 | Sd Rock Mute2 R | Snare |
| 5295 | Sd Rock Rim2 St | Snare |
| 5296 | Sd Rock Rim2 L | Snare |
| 5297 | Sd Rock Rim2 R | Snare |
| 5298 | Sd Rock Flam St | Snare |
| 5299 | Sd Rock Flam L | Snare |
| 5300 | Sd Rock Flam R | Snare |
| 5301 | Sd Piccolo | Snare |
| 5302 | Sd Piccolo Rim1 | Snare |
| 5303 | Sd Piccolo Rim2 | Snare |
| 5304 | Sd Mid | Snare |
| 5305 | Sd Mid Rim | Snare |
| 5306 | Sd Ambience | Snare |
| 5307 | Sd PowerA 1-5St | Snare |
| 5308 | Sd PowerA 1-5L | Snare |
| 5309 | Sd PowerA 1-5R | Snare |
| 5310 | Sd PowerA 1-4St | Snare |
| 5311 | Sd PowerA 1-4L | Snare |
| 5312 | Sd PowerA 1-4R | Snare |
| 5313 | Sd PowerA 1St | Snare |
| 5314 | Sd PowerA 1L | Snare |
| 5315 | Sd PowerA 1R | Snare |
| 5316 | Sd PowerA 2St | Snare |
| 5317 | Sd PowerA 2L | Snare |
| 5318 | Sd PowerA 2R | Snare |
| 5319 | Sd PowerA 3St | Snare |
| 5320 | Sd PowerA 3L | Snare |
| 5321 | Sd PowerA 3R | Snare |
| 5322 | Sd PowerA 4St | Snare |
| 5323 | Sd PowerA 4L | Snare |
| 5324 | Sd PowerA 4R | Snare |
| 5325 | Sd PowerA 5St | Snare |
| 5326 | Sd PowerA 5L | Snare |
| 5327 | Sd PowerA 5R | Snare |
| 5328 | Sd PowerB 1-5St | Snare |
| 5329 | Sd PowerB 1-5L | Snare |
| 5330 | Sd PowerB 1-5R | Snare |
| 5331 | Sd PowerB 1-4St | Snare |
| 5332 | Sd PowerB 1-4L | Snare |
| 5333 | Sd PowerB 1-4R | Snare |
| 5334 | Sd PowerB 1St | Snare |
| 5335 | Sd PowerB 1L | Snare |
| 5336 | Sd PowerB 1R | Snare |
| 5337 | Sd PowerB 2St | Snare |
| 5338 | Sd PowerB 2L | Snare |
| 5339 | Sd PowerB 2R | Snare |
| 5340 | Sd PowerB 3St | Snare |
| 5341 | Sd PowerB 3L | Snare |
| 5342 | Sd PowerB 3R | Snare |
| 5343 | Sd PowerB 4St | Snare |
| 5344 | Sd PowerB 4L | Snare |
| 5345 | Sd PowerB 4R | Snare |
| 5346 | Sd PowerB 5St | Snare |
| 5347 | Sd PowerB 5L | Snare |
| 5348 | Sd PowerB 5R | Snare |
| 5349 | Sd PowerB SSt | Snare |
| 5350 | Sd PowerB SL | Snare |
| 5351 | Sd PowerB SR | Snare |
| 5352 | Sd PowerC 1-5St | Snare |
| 5353 | Sd PowerC 1-5L | Snare |
| 5354 | Sd PowerC 1-5R | Snare |
| 5355 | Sd PowerC 1-4St | Snare |
| 5356 | Sd PowerC 1-4L | Snare |
| 5357 | Sd PowerC 1-4R | Snare |
| 5358 | Sd PowerC 1St | Snare |
| 5359 | Sd PowerC 1L | Snare |
| 5360 | Sd PowerC 1R | Snare |
| 5361 | Sd PowerC 2St | Snare |
| 5362 | Sd PowerC 2L | Snare |
| 5363 | Sd PowerC 2R | Snare |
| 5364 | Sd PowerC 3St | Snare |
| 5365 | Sd PowerC 3L | Snare |
| 5366 | Sd PowerC 3R | Snare |
| 5367 | Sd PowerC 4St | Snare |
| 5368 | Sd PowerC 4L | Snare |
| 5369 | Sd PowerC 4R | Snare |
| 5370 | Sd PowerC 5St | Snare |
| 5371 | Sd PowerC 5L | Snare |
| 5372 | Sd PowerC 5R | Snare |
| 5373 | Sd PowerD 1-5St | Snare |
| 5374 | Sd PowerD 1-5L | Snare |
| 5375 | Sd PowerD 1-5R | Snare |
| 5376 | Sd PowerD 1-4St | Snare |
| 5377 | Sd PowerD 1-4L | Snare |
| 5378 | Sd PowerD 1-4R | Snare |
| 5379 | Sd PowerD 1St | Snare |
| 5380 | Sd PowerD 1L | Snare |
| 5381 | Sd PowerD 1R | Snare |
| 5382 | Sd PowerD 2St | Snare |
| 5383 | Sd PowerD 2L | Snare |
| 5384 | Sd PowerD 2R | Snare |
| 5385 | Sd PowerD 3St | Snare |
| 5386 | Sd PowerD 3L | Snare |
| 5387 | Sd PowerD 3R | Snare |
| 5388 | Sd PowerD 4St | Snare |
| 5389 | Sd PowerD 4L | Snare |
| 5390 | Sd PowerD 4R | Snare |
| 5391 | Sd PowerD 5St | Snare |
| 5392 | Sd PowerD 5L | Snare |
| 5393 | Sd PowerD 5R | Snare |
| 5394 | Sd Oak 1-4 St | Snare |
| 5395 | Sd Oak 1-4 L | Snare |
| 5396 | Sd Oak 1-4 R | Snare |
| 5397 | Sd Oak 1-OpRm St | Snare |
| 5398 | Sd Oak 1-OpRm L | Snare |
| 5399 | Sd Oak 1-OpRm R | Snare |
| 5400 | Sd Oak 1 St | Snare |
| 5401 | Sd Oak 1 L | Snare |
| 5402 | Sd Oak 1 R | Snare |
| 5403 | Sd Oak 2 St | Snare |
| 5404 | Sd Oak 2 L | Snare |
| 5405 | Sd Oak 2 R | Snare |
| 5406 | Sd Oak 3 St | Snare |
| 5407 | Sd Oak 3 L | Snare |
| 5408 | Sd Oak 3 R | Snare |
| 5409 | Sd Oak 4 St | Snare |
| 5410 | Sd Oak 4 L | Snare |
| 5411 | Sd Oak 4 R | Snare |
| 5412 | Sd Oak OpRm 1-2 St | Snare |
| 5413 | Sd Oak OpRm 1-2 L | Snare |
| 5414 | Sd Oak OpRm 1-2 R | Snare |
| 5415 | Sd Oak OpRm 1 St | Snare |
| 5416 | Sd Oak OpRm 1 L | Snare |
| 5417 | Sd Oak OpRm 1 R | Snare |
| 5418 | Sd Oak OpRm 2 St | Snare |
| 5419 | Sd Oak OpRm 2 L | Snare |
| 5420 | Sd Oak OpRm 2 R | Snare |
| 5421 | Sd Oak ClRm St | Snare |
| 5422 | Sd Oak ClRm L | Snare |
| 5423 | Sd Oak ClRm R | Snare |
| 5424 | Sd Beech 1-4 St | Snare |
| 5425 | Sd Beech 1-4 L | Snare |
| 5426 | Sd Beech 1-4 R | Snare |
| 5427 | Sd Beech 1-OpRm St | Snare |
| 5428 | Sd Beech 1-OpRm L | Snare |
| 5429 | Sd Beech 1-OpRm R | Snare |
| 5430 | Sd Beech 1 St | Snare |
| 5431 | Sd Beech 1 L | Snare |
| 5432 | Sd Beech 1 R | Snare |
| 5433 | Sd Beech 2 St | Snare |
| 5434 | Sd Beech 2 L | Snare |
| 5435 | Sd Beech 2 R | Snare |
| 5436 | Sd Beech 3 St | Snare |
| 5437 | Sd Beech 3 L | Snare |
| 5438 | Sd Beech 3 R | Snare |
| 5439 | Sd Beech 4 St | Snare |
| 5440 | Sd Beech 4 L | Snare |
| 5441 | Sd Beech 4 R | Snare |
| 5442 | Sd Beech OpRm 1-2 St | Snare |
| 5443 | Sd Beech OpRm 1-2 L | Snare |
| 5444 | Sd Beech OpRm 1-2 R | Snare |
| 5445 | Sd Beech OpRm 1 St | Snare |
| 5446 | Sd Beech OpRm 1 L | Snare |
| 5447 | Sd Beech OpRm 1 R | Snare |
| 5448 | Sd Beech OpRm 2 St | Snare |
| 5449 | Sd Beech OpRm 2 L | Snare |
| 5450 | Sd Beech OpRm 2 R | Snare |
| 5451 | Sd Beech ClRm St | Snare |
| 5452 | Sd Beech ClRm L | Snare |
| 5453 | Sd Beech ClRm R | Snare |
| 5454 | Sd Metal 1-4 St | Snare |
| 5455 | Sd Metal 1-4 L | Snare |
| 5456 | Sd Metal 1-4 R | Snare |
| 5457 | Sd Metal 1-OpRm St | Snare |
| 5458 | Sd Metal 1-OpRm L | Snare |
| 5459 | Sd Metal 1-OpRm R | Snare |
| 5460 | Sd Metal 1 St | Snare |
| 5461 | Sd Metal 1 L | Snare |
| 5462 | Sd Metal 1 R | Snare |
| 5463 | Sd Metal 2 St | Snare |
| 5464 | Sd Metal 2 L | Snare |
| 5465 | Sd Metal 2 R | Snare |
| 5466 | Sd Metal 3 St | Snare |
| 5467 | Sd Metal 3 L | Snare |
| 5468 | Sd Metal 3 R | Snare |
| 5469 | Sd Metal 4 St | Snare |
| 5470 | Sd Metal 4 L | Snare |
| 5471 | Sd Metal 4 R | Snare |
| 5472 | Sd Metal OpRm 1-2 St | Snare |
| 5473 | Sd Metal OpRm 1-2 L | Snare |
| 5474 | Sd Metal OpRm 1-2 R | Snare |
| 5475 | Sd Metal OpRm 1 St | Snare |
| 5476 | Sd Metal OpRm 1 L | Snare |
| 5477 | Sd Metal OpRm 1 R | Snare |
| 5478 | Sd Metal OpRm 2 St | Snare |
| 5479 | Sd Metal OpRm 2 L | Snare |
| 5480 | Sd Metal OpRm 2 R | Snare |
| 5481 | Sd Metal ClRm St | Snare |
| 5482 | Sd Metal ClRm L | Snare |
| 5483 | Sd Metal ClRm R | Snare |
| 5484 | Sd Metal SnRoll St | Snare |
| 5485 | Sd Metal SnRoll L | Snare |
| 5486 | Sd Metal SnRoll R | Snare |
| 5487 | Sd NJz 1-4 St | Snare |
| 5488 | Sd NJz 1-4 L | Snare |
| 5489 | Sd NJz 1-4 R | Snare |
| 5490 | Sd NJz 1-OpRm St | Snare |
| 5491 | Sd NJz 1-OpRm L | Snare |
| 5492 | Sd NJz 1-OpRm R | Snare |
| 5493 | Sd NJz 1 St | Snare |
| 5494 | Sd NJz 1 L | Snare |
| 5495 | Sd NJz 1 R | Snare |
| 5496 | Sd NJz 2 St | Snare |
| 5497 | Sd NJz 2 L | Snare |
| 5498 | Sd NJz 2 R | Snare |
| 5499 | Sd NJz 3 St | Snare |
| 5500 | Sd NJz 3 L | Snare |
| 5501 | Sd NJz 3 R | Snare |
| 5502 | Sd NJz 4 St | Snare |
| 5503 | Sd NJz 4 L | Snare |
| 5504 | Sd NJz 4 R | Snare |
| 5505 | Sd NJz OpRm 1-2 St | Snare |
| 5506 | Sd NJz OpRm 1-2 L | Snare |
| 5507 | Sd NJz OpRm 1-2 R | Snare |
| 5508 | Sd NJz OpRm 1 St | Snare |
| 5509 | Sd NJz OpRm 1 L | Snare |
| 5510 | Sd NJz OpRm 1 R | Snare |
| 5511 | Sd NJz OpRm 2 St | Snare |
| 5512 | Sd NJz OpRm 2 L | Snare |
| 5513 | Sd NJz OpRm 2 R | Snare |
| 5514 | Sd NJz ClRm St | Snare |
| 5515 | Sd NJz ClRm L | Snare |
| 5516 | Sd NJz ClRm R | Snare |
| 5517 | Sd Gate1 | Snare |
| 5518 | Sd Gate2 | Snare |
| 5519 | Sd LdwHMn | Snare |
| 5520 | Sd BreakRim | Snare |
| 5521 | Sd Dry | Snare |
| 5522 | Sd Heavy | Snare |
| 5523 | Sd GM | Snare |
| 5524 | Sd Rock Stick1 St | Snare |
| 5525 | Sd Rock Stick1 L | Snare |
| 5526 | Sd Rock Stick1 R | Snare |
| 5527 | Sd Rock Stick2 St | Snare |
| 5528 | Sd Rock Stick2 L | Snare |
| 5529 | Sd Rock Stick2 R | Snare |
| 5530 | Sd Hip Stick1 | Snare |
| 5531 | Sd Hip Stick2 | Snare |
| 5532 | Sd Hip Stick3 | Snare |
| 5533 | Sd Hip Stick4 | Snare |
| 5534 | Sd Hip Stick5 | Snare |
| 5535 | Sd Hip Stick6 St | Snare |
| 5536 | Sd Hip Stick6 L | Snare |
| 5537 | Sd Hip Stick6 R | Snare |
| 5538 | Sd Hip Stick7 | Snare |
| 5539 | Sd Hip Stick8 | Snare |
| 5540 | Sd Closed Rim St | Snare |
| 5541 | Sd Closed Rim L | Snare |
| 5542 | Sd Closed Rim R | Snare |
| 5543 | Sd Closed Rim2 | Snare |
| 5544 | Sd Closed Rim3 | Snare |
| 5545 | Sd Closed Rim4 | Snare |
| 5546 | Sd Closed Rim5 | Snare |
| 5547 | Sd Closed Rim6 | Snare |
| 5548 | Sd RockRoll St | Snare |
| 5549 | Sd RockRoll L | Snare |
| 5550 | Sd RockRoll R | Snare |
| 5551 | Sd RockRollD St | Snare |
| 5552 | Sd RockRollD L | Snare |
| 5553 | Sd RockRollD R | Snare |
| 5554 | Sd LiveRoll St | Snare |
| 5555 | Sd LiveRoll L | Snare |
| 5556 | Sd LiveRoll R | Snare |
| 5557 | Sd Roll Mn | Snare |
| 5558 | Std Snare | Snare |
| 5559 | Std Snare Tight | Snare |
| 5560 | Std Open Rimshot | Snare |
| 5561 | LW Snare Sw | Snare |
| 5562 | DG Snare1 Sw | Snare |
| 5563 | DG Snare2 Sw | Snare |
| 5564 | TM Snare Sw | Snare |
| 5565 | Bright Snare Roll | Snare |
| 5566 | Sd Brush Soft St | Snare |
| 5567 | Sd Brush Soft L | Snare |
| 5568 | Sd Brush Soft R | Snare |
| 5569 | Sd Brush Med St | Snare |
| 5570 | Sd Brush Med L | Snare |
| 5571 | Sd Brush Med R | Snare |
| 5572 | Sd Brush vari St | Snare |
| 5573 | Sd Brush vari L | Snare |
| 5574 | Sd Brush vari R | Snare |
| 5575 | Sd Closed Rim4 St | Snare |
| 5576 | Sd Closed Rim4 L | Snare |
| 5577 | Sd Closed Rim4 R | Snare |
| 5578 | Sd Brush Swir St | Snare |
| 5579 | Sd Brush Swir L | Snare |
| 5580 | Sd Brush Swir R | Snare |
| 5581 | Sd Brush SwirAtt St | Snare |
| 5582 | Sd Brush SwirAtt L | Snare |
| 5583 | Sd Brush SwirAtt R | Snare |
| 5584 | Sd LW Brush Tap1 Sw | Snare |
| 5585 | Sd LW Brush Tap2 Sw | Snare |
| 5586 | Sd LW Brush Slap Sw | Snare |
| 5587 | Sd LW Brush Combi Sw | Snare |
| 5588 | Sd LW Brush Rim1 Sw | Snare |
| 5589 | Sd LW Brush Rim2 Sw | Snare |
| 5590 | Sd LW Brush Swir1 | Snare |
| 5591 | Sd LW Brush Swir2 Sw | Snare |
| 5592 | Sd LW Brush Swir3 | Snare |
| 5593 | Sd LW Brush Swir4 | Snare |
| 5594 | Sd LW Brush Swir5 | Snare |
| 5595 | Sd LW Brush Swir6 | Snare |
| 5596 | Sd OrchA 1-2 St | Snare |
| 5597 | Sd OrchA 1 St | Snare |
| 5598 | Sd OrchA 2 St | Snare |
| 5599 | Sd OrchA 1-2 L | Snare |
| 5600 | Sd OrchA 1-2 R | Snare |
| 5601 | Sd OrchA 1 L | Snare |
| 5602 | Sd OrchA 2 L | Snare |
| 5603 | Sd OrchA 1 R | Snare |
| 5604 | Sd OrchA 2 R | Snare |
| 5605 | Sd OrchB 1-2 St | Snare |
| 5606 | Sd OrchB 1 St | Snare |
| 5607 | Sd OrchB 2 St | Snare |
| 5608 | Sd OrchB 1-2 L | Snare |
| 5609 | Sd OrchB 1-2 R | Snare |
| 5610 | Sd OrchB 1 L | Snare |
| 5611 | Sd OrchB 2 L | Snare |
| 5612 | Sd OrchB 1 R | Snare |
| 5613 | Sd OrchB 2 R | Snare |
| 5614 | Sd OrchC 1-4 St | Snare |
| 5615 | Sd OrchC 1-4 L | Snare |
| 5616 | Sd OrchC 1-4 R | Snare |
| 5617 | Sd OrchC 1 St | Snare |
| 5618 | Sd OrchC 1 L | Snare |
| 5619 | Sd OrchC 1 R | Snare |
| 5620 | Sd OrchC 2 St | Snare |
| 5621 | Sd OrchC 2 L | Snare |
| 5622 | Sd OrchC 2 R | Snare |
| 5623 | Sd OrchC 3 St | Snare |
| 5624 | Sd OrchC 3 L | Snare |
| 5625 | Sd OrchC 3 R | Snare |
| 5626 | Sd OrchC 4 St | Snare |
| 5627 | Sd OrchC 4 L | Snare |
| 5628 | Sd OrchC 4 R | Snare |
| 5629 | Sd Orch Roll St | Snare |
| 5630 | Sd Orch Roll L | Snare |
| 5631 | Sd Orch Roll R | Snare |
| 5632 | Sd Field 1-4 St | Snare |
| 5633 | Sd Field 1-4 L | Snare |
| 5634 | Sd Field 1-4 R | Snare |
| 5635 | Sd Field 1 St | Snare |
| 5636 | Sd Field 1 L | Snare |
| 5637 | Sd Field 1 R | Snare |
| 5638 | Sd Field 2 St | Snare |
| 5639 | Sd Field 2 L | Snare |
| 5640 | Sd Field 2 R | Snare |
| 5641 | Sd Field 3 St | Snare |
| 5642 | Sd Field 3 L | Snare |
| 5643 | Sd Field 3 R | Snare |
| 5644 | Sd Field 4 St | Snare |
| 5645 | Sd Field 4 L | Snare |
| 5646 | Sd Field 4 R | Snare |
| 5647 | Hiland Snare | Ethnc |
| 5648 | Hiland Snare Rim | Ethnc |
| 5649 | Hiland Snare Open | Ethnc |
| 5650 | Hiland Snare Flam | Ethnc |
| 5651 | Hiland Snare ShtRll | Ethnc |
| 5652 | Hiland Snare Sfz | Ethnc |
| 5653 | Hiland Snare Roll | Ethnc |
| 5654 | Caixa1 Center | Ethnc |
| 5655 | Caixa1 RimShot | Ethnc |
| 5656 | Caixa2 Center | Ethnc |
| 5657 | Caixa2 RimShot | Ethnc |
| 5658 | Sd Elec1 | Snare |
| 5659 | Sd Elec2 | Snare |
| 5660 | Sd Elec3 | Snare |
| 5661 | Sd Elec4 | Snare |
| 5662 | Sd Elec5 | Snare |
| 5663 | Sd Elec6 | Snare |
| 5664 | Sd Elec7 | Snare |
| 5665 | Sd Elec8 | Snare |
| 5666 | Sd Elec9 | Snare |
| 5667 | Sd Elec10 | Snare |
| 5668 | Sd Elec11 | Snare |
| 5669 | Sd Elec12 | Snare |
| 5670 | Crisp Snare St | Snare |
| 5671 | Digital Snare St | Snare |
| 5672 | Elec Small Snare St | Snare |
| 5673 | Echo Snare St | Snare |
| 5678 | Shrill Snare St | Snare |
| 5679 | Strong Snare Wire | Snare |
| 5680 | Elec Jazz Snare St | Snare |
| 5681 | Elec Tight Snare St | Snare |
| 5682 | Electric Snare | Snare |
| 5683 | Clang Snare St | Snare |
| 5684 | Ambi Snare | Snare |
| 5685 | Snare Roll OneShot | Snare |
| 5686 | Fine Snare St | Snare |
| 5687 | Elec Light Snare St | Snare |
| 5688 | Crackle Snare St | Snare |
| 5689 | Sd HandClap | Snare |
| 5690 | Sd Long Snare Wire | Snare |
| 5691 | Sd T9-1 | Snare |
| 5692 | Sd T9-2 | Snare |
| 5693 | Sd T9-3 | Snare |
| 5694 | Sd T9-4 | Snare |
| 5695 | Sd T9-5 | Snare |
| 5696 | Sd T9Gate | Snare |
| 5697 | Sd T9Rim | Snare |
| 5698 | T9 SD 1-1 | Snare |
| 5699 | T9 SD 1-2 | Snare |
| 5700 | T9 SD 1-3 | Snare |
| 5701 | T9 SD 2-1 | Snare |
| 5702 | T9 SD 2-2 | Snare |
| 5703 | T9 SD 2-3 | Snare |
| 5704 | T9 SD 3-1 | Snare |
| 5705 | T9 SD 3-2 | Snare |
| 5706 | T9 SD 3-3 | Snare |
| 5707 | T9 SD 4-1 | Snare |
| 5708 | T9 SD 4-2 | Snare |
| 5709 | T9 SD 4-3 | Snare |
| 5710 | T9 SD 5-1 | Snare |
| 5711 | T9 SD 5-2 | Snare |
| 5712 | T9 SD 5-3 | Snare |
| 5713 | S&H T9 SD | Snare |
| 5714 | Hard T9 SD | Snare |
| 5715 | Elec T8 SD | Snare |
| 5716 | T9 SD RimShot | Snare |
| 5717 | Elec T9 RimShot | Snare |
| 5718 | Sd T8-1 | Snare |
| 5719 | Sd T8-2 | Snare |
| 5720 | Sd T8-3 | Snare |
| 5721 | Sd T8-4 | Snare |
| 5722 | Sd T8-5 | Snare |
| 5723 | Sd T8 Rim | Snare |
| 5730 | T8 RimShot | Snare |
| 5731 | Sd RX11 A | Snare |
| 5732 | Sd RX11 B | Snare |
| 5733 | Sd AnSm | Snare |
| 5734 | Sd AnSm Rim | Snare |
| 5735 | Sd AnCR | Snare |
| 5736 | Sd AnCR Rim | Snare |
| 5737 | Sd Human1 | Snare |
| 5738 | Sd Human2 | Snare |
| 5739 | Sd Jungle1 | Snare |
| 5740 | Sd Jungle2 | Snare |
| 5741 | Sd Jungle3 | Snare |
| 5742 | Sd JungleFX | Snare |
| 5743 | Sd D&B1 | Snare |
| 5744 | Sd D&B2 | Snare |
| 5745 | Sd D&B3 | Snare |
| 5746 | Sd D&B4 | Snare |
| 5747 | Sd R&B1 | Snare |
| 5748 | Sd R&B1 Rim | Snare |
| 5749 | Sd R&B2 | Snare |
| 5750 | Sd Hip1 | Snare |
| 5751 | Sd Hip2 | Snare |
| 5752 | Sd Hip3 | Snare |
| 5753 | Sd Hip Gate | Snare |
| 5754 | Sd Hip Rim1 | Snare |
| 5755 | Sd Hip Rim2 | Snare |
| 5756 | Sd Hip Rim3 | Snare |
| 5757 | Sd Hip Rim4 | Snare |
| 5758 | Sd Hip Rim5 | Snare |
| 5759 | Sd Break1 | Snare |
| 5760 | Sd Break2 | Snare |
| 5761 | Sd Break3 | Snare |
| 5762 | Sd Break Heavy | Snare |
| 5763 | Sd Break Roll | Snare |
| 5764 | Sd FX1 | Snare |
| 5765 | Sd FX2 | Snare |
| 5766 | Sd FX3 | Snare |
| 5767 | Sd FX4 | Snare |
| 5768 | Sd Clap Analog | Snare |
| 5769 | Sd Dist | Snare |
| 5770 | Sd Cut | Snare |
| 5771 | Sd Garg H | Snare |
| 5772 | Sd Garg L | Snare |
| 5773 | Sd FM | Snare |
| 5774 | Sd FM Rim | Snare |
| 5775 | Sd Syn | Snare |
| 5776 | Sd Clappy | Snare |
| 5777 | Sd Timbr | Snare |
| 5778 | Sd Wood | Snare |
| 5779 | Sd Hammer | Snare |
| 5780 | Sd Lo-Fi | Snare |
| 5781 | Sd Rim SE | Snare |
| 5782 | Side Stick Analog | Snare |
| 5783 | Snare Techno | Snare |
| 5784 | NeoSnare1 | Snare |
| 5785 | NeoSnare2 | Snare |
| 5786 | NeoSnare3 | Snare |
| 5787 | Sd Clap1 | Snare |
| 5788 | Sd Clap2 | Snare |
| 5789 | Sd Clap3 | Snare |
| 5790 | Sd LongGate | Snare |
| 5791 | Sd NineComp | Snare |
| 5792 | Sd ShortDry1 | Snare |
| 5793 | Sd ShortDry2 | Snare |
| 5794 | Sd ShortGate1 | Snare |
| 5795 | Sd ShortGate2 | Snare |
| 5796 | Sd ShortGate3 | Snare |
| 5797 | Sd TB Gate | Snare |
| 5798 | Sd TB Q | Snare |
| 5799 | Sd TB Comp1 | Snare |
| 5800 | Sd TB Comp2 | Snare |
| 5801 | Dub SD 1 St | Snare |
| 5802 | Dub SD 2 St | Snare |
| 5803 | Dub SD 3 Mn | Snare |
| 5804 | Dub SD 4 Mn | Snare |
| 5805 | Dub SD 5 St | Snare |
| 5806 | Trap SD 1 St | Snare |
| 5807 | Trap SD 2 Mn | Snare |
| 5808 | Trap SD 3 Mn | Snare |
| 5809 | Trap SD 4 Mn | Snare |
| 5810 | Trap SD 5 St | Snare |
| 5811 | Trap SD 6 Mn | Snare |
| 5812 | EDM SD 1 St | Snare |
| 5813 | EDM SD 2 St | Snare |
| 5814 | EDM SD 3 St | Snare |
| 5815 | EDM SD 4 St | Snare |
| 5816 | EDM SD 5 St | Snare |
| 5817 | EDM SD 6 Mn | Snare |
| 5818 | House SD 1 St | Snare |
| 5819 | House SD 2 Mn | Snare |
| 5820 | House SD 3 St | Snare |
| 5821 | House SD 4 St | Snare |
| 5822 | House SD 5 St | Snare |
| 5823 | Electro SD 1 Mn | Snare |
| 5824 | Electro SD 2 Mn | Snare |
| 5825 | Electro SD 3 Mn | Snare |
| 5826 | Electro SD 4 Mn | Snare |
| 5827 | Electro SD 5 Mn | Snare |
| 5828 | Flam Mn | Snare |
| 5829 | Electro SD Sw | Snare |
| 5830 | Trap SD Sw | Snare |
| 5831 | Sd HipHop1 | Snare |
| 5832 | Sd HipHop2 | Snare |
| 5833 | Sd HipHop3 | Snare |
| 5834 | Sd HipHop4 | Snare |
| 5835 | Sd HipHop5 | Snare |
| 5836 | Sd HipHop6 | Snare |
| 5837 | Sd HipHop7 | Snare |
| 5838 | Sd HipHop8 | Snare |
| 5839 | Sd HipHop9 | Snare |
| 5840 | Sd HipHop10 | Snare |
| 5841 | Sd HipHop11 | Snare |
| 5842 | Sd HipHop12 | Snare |
| 5843 | Sd HipHop13 | Snare |
| 5844 | Sd HipHop14 | Snare |
| 5845 | Sd HipHop15 | Snare |
| 5846 | Sd HipHop16 | Snare |
| 5847 | Sd HipHop Rim1 | Snare |
| 5848 | Sd HipHop Rim2 | Snare |
| 5849 | Sd HipHop Rim3 | Snare |
| 5850 | Sd HipHop Rim4 | Snare |
| 5851 | Sd HipHop Rim5 | Snare |
| 5852 | Sd HipHop Rim6 | Snare |
| 5853 | HipHop SD 1 St | Snare |
| 5854 | HipHop SD 2 Mn | Snare |
| 5855 | HipHop SD 3 Mn | Snare |
| 5856 | HipHop Rim St | Snare |
| 5857 | HH Closed 1-4St | HHat |
| 5858 | HH Closed 1St | HHat |
| 5859 | HH Closed 2St | HHat |
| 5860 | HH Closed 3St | HHat |
| 5861 | HH Closed 4St | HHat |
| 5862 | HH Closed 1-4L | HHat |
| 5863 | HH Closed 1-4R | HHat |
| 5864 | HH Closed 1L | HHat |
| 5865 | HH Closed 2L | HHat |
| 5866 | HH Closed 3L | HHat |
| 5867 | HH Closed 4L | HHat |
| 5868 | HH Closed 1R | HHat |
| 5869 | HH Closed 2R | HHat |
| 5870 | HH Closed 3R | HHat |
| 5871 | HH Closed 4R | HHat |
| 5872 | HH Closed 1-4RL | HHat |
| 5873 | HH Closed 1RL | HHat |
| 5874 | HH Closed 2RL | HHat |
| 5875 | HH Closed 3RL | HHat |
| 5876 | HH Closed 4RL | HHat |
| 5877 | HH Pedal 1-3St | HHat |
| 5878 | HH Pedal 1 St | HHat |
| 5879 | HH Pedal 2 St | HHat |
| 5880 | HH Pedal 3 St | HHat |
| 5881 | HH Pedal 1-3 L | HHat |
| 5882 | HH Pedal 1-3 R | HHat |
| 5883 | HH Pedal 1 L | HHat |
| 5884 | HH Pedal 2 L | HHat |
| 5885 | HH Pedal 3 L | HHat |
| 5886 | HH Pedal 1 R | HHat |
| 5887 | HH Pedal 2 R | HHat |
| 5888 | HH Pedal 3 R | HHat |
| 5889 | HH Pedal 1-3RL | HHat |
| 5890 | HH Pedal 1 RL | HHat |
| 5891 | HH Pedal 2 RL | HHat |
| 5892 | HH Pedal 3 RL | HHat |
| 5893 | HH Open 1-2St | HHat |
| 5894 | HH Open 1St | HHat |
| 5895 | HH Open 2St | HHat |
| 5896 | HH Open 1-2L | HHat |
| 5897 | HH Open 1-2R | HHat |
| 5898 | HH Open 1L | HHat |
| 5899 | HH Open 2L | HHat |
| 5900 | HH Open 1R | HHat |
| 5901 | HH Open 2R | HHat |
| 5902 | HH Open 1-2RL | HHat |
| 5903 | HH Open 1RL | HHat |
| 5904 | HH Open 2RL | HHat |
| 5905 | HH Closed Foot St | HHat |
| 5906 | HH Closed Foot L | HHat |
| 5907 | HH Closed Foot R | HHat |
| 5908 | HH Closed Foot RL | HHat |
| 5909 | HH Half Open2 St | HHat |
| 5910 | HH Half Open2 L | HHat |
| 5911 | HH Half Open2 R | HHat |
| 5912 | HH Half Open2 RL | HHat |
| 5913 | HH Open2 St | HHat |
| 5914 | HH Open2 L | HHat |
| 5915 | HH Open2 R | HHat |
| 5916 | HH Open2 RL | HHat |
| 5917 | HH Closed Rock Sw St | HHat |
| 5918 | HH Closed Rock Sw RL | HHat |
| 5919 | HH Closed Rock S St | HHat |
| 5920 | HH Closed Rock S RL | HHat |
| 5921 | HH Closed Rock H St | HHat |
| 5922 | HH Closed Rock H RL | HHat |
| 5923 | HH Closed Rock Sw L | HHat |
| 5924 | HH Closed Rock Sw R | HHat |
| 5925 | HH Closed Rock S L | HHat |
| 5926 | HH Closed Rock S R | HHat |
| 5927 | HH Closed Rock H L | HHat |
| 5928 | HH Closed Rock H R | HHat |
| 5929 | HH Pedal Rock Sw St | HHat |
| 5930 | HH Pedal Rock Sw RL | HHat |
| 5931 | HH Pedal Rock Sw L | HHat |
| 5932 | HH Pedal Rock Sw R | HHat |
| 5933 | HH Closed Rock 2St | HHat |
| 5934 | HH Closed Rock 2L | HHat |
| 5935 | HH Closed Rock 2R | HHat |
| 5936 | HH Closed Rock 2RL | HHat |
| 5937 | HH Pedal Rock St | HHat |
| 5938 | HH Pedal Rock L | HHat |
| 5939 | HH Pedal Rock R | HHat |
| 5940 | HH Pedal Rock RL | HHat |
| 5941 | HH Open Rock Sw St | HHat |
| 5942 | HH Open Rock Sw RL | HHat |
| 5943 | HH Open Rock St | HHat |
| 5944 | HH Open Rock RL | HHat |
| 5945 | HH Half Open Rock St | HHat |
| 5946 | HH Open Rock Sw L | HHat |
| 5947 | HH Open Rock Sw R | HHat |
| 5948 | HH Open Rock L | HHat |
| 5949 | HH Open Rock R | HHat |
| 5950 | HH Half Open Rock L | HHat |
| 5951 | HH Half Open Rock R | HHat |
| 5952 | HH Half Open Rock RL | HHat |
| 5953 | HH Closed Mn | HHat |
| 5954 | HH Open Mn | HHat |
| 5955 | HH Pedal Mn | HHat |
| 5956 | HH Power ClTip 1-4St | HHat |
| 5957 | HH Power ClTip 1-4L | HHat |
| 5958 | HH Power ClTip 1-4R | HHat |
| 5959 | HH Power ClTip 1-4RL | HHat |
| 5960 | HH Power ClTip 1St | HHat |
| 5961 | HH Power ClTip 1L | HHat |
| 5962 | HH Power ClTip 1R | HHat |
| 5963 | HH Power ClTip 1RL | HHat |
| 5964 | HH Power ClTip 2St | HHat |
| 5965 | HH Power ClTip 2L | HHat |
| 5966 | HH Power ClTip 2R | HHat |
| 5967 | HH Power ClTip 2RL | HHat |
| 5968 | HH Power ClTip 3St | HHat |
| 5969 | HH Power ClTip 3L | HHat |
| 5970 | HH Power ClTip 3R | HHat |
| 5971 | HH Power ClTip 3RL | HHat |
| 5972 | HH Power ClTip 4St | HHat |
| 5973 | HH Power ClTip 4L | HHat |
| 5974 | HH Power ClTip 4R | HHat |
| 5975 | HH Power ClTip 4RL | HHat |
| 5976 | HH Power ClEgde1-4St | HHat |
| 5977 | HH Power ClEgde1-4L | HHat |
| 5978 | HH Power ClEgde1-4R | HHat |
| 5979 | HH Power ClEgde1-4RL | HHat |
| 5980 | HH Power ClEgde 1St | HHat |
| 5981 | HH Power ClEgde 1L | HHat |
| 5982 | HH Power ClEgde 1R | HHat |
| 5983 | HH Power ClEgde 1RL | HHat |
| 5984 | HH Power ClEgde 2St | HHat |
| 5985 | HH Power ClEgde 2L | HHat |
| 5986 | HH Power ClEgde 2R | HHat |
| 5987 | HH Power ClEgde 2RL | HHat |
| 5988 | HH Power ClEgde 3St | HHat |
| 5989 | HH Power ClEgde 3L | HHat |
| 5990 | HH Power ClEgde 3R | HHat |
| 5991 | HH Power ClEgde 3RL | HHat |
| 5992 | HH Power ClEgde 4St | HHat |
| 5993 | HH Power ClEgde 4L | HHat |
| 5994 | HH Power ClEgde 4R | HHat |
| 5995 | HH Power ClEgde 4RL | HHat |
| 5996 | HH Power ClPedal St | HHat |
| 5997 | HH Power ClPedal L | HHat |
| 5998 | HH Power ClPedal R | HHat |
| 5999 | HH Power ClPedal RL | HHat |
| 6000 | HH Power Open EdgeSt | HHat |
| 6001 | HH Power Open EdgeL | HHat |
| 6002 | HH Power Open EdgeR | HHat |
| 6003 | HH Power Open EdgeRL | HHat |
| 6004 | HH Dark Closed 1-4St | HHat |
| 6005 | HH Dark Closed 1-4 L | HHat |
| 6006 | HH Dark Closed 1-4 R | HHat |
| 6007 | HH Dark Closed 1-4RL | HHat |
| 6008 | HH Dark Closed 1 St | HHat |
| 6009 | HH Dark Closed 1 L | HHat |
| 6010 | HH Dark Closed 1 R | HHat |
| 6011 | HH Dark Closed 1 RL | HHat |
| 6012 | HH Dark Closed 2 St | HHat |
| 6013 | HH Dark Closed 2 L | HHat |
| 6014 | HH Dark Closed 2 R | HHat |
| 6015 | HH Dark Closed 2 RL | HHat |
| 6016 | HH Dark Closed 3 St | HHat |
| 6017 | HH Dark Closed 3 L | HHat |
| 6018 | HH Dark Closed 3 R | HHat |
| 6019 | HH Dark Closed 3 RL | HHat |
| 6020 | HH Dark Closed 4 St | HHat |
| 6021 | HH Dark Closed 4 L | HHat |
| 6022 | HH Dark Closed 4 R | HHat |
| 6023 | HH Dark Closed 4 RL | HHat |
| 6024 | HH Dark Pedal 1-2 St | HHat |
| 6025 | HH Dark Pedal 1-2 L | HHat |
| 6026 | HH Dark Pedal 1-2 R | HHat |
| 6027 | HH Dark Pedal 1-2 RL | HHat |
| 6028 | HH Dark Pedal 1 St | HHat |
| 6029 | HH Dark Pedal 1 L | HHat |
| 6030 | HH Dark Pedal 1 R | HHat |
| 6031 | HH Dark Pedal 1 RL | HHat |
| 6032 | HH Dark Pedal 2 St | HHat |
| 6033 | HH Dark Pedal 2 L | HHat |
| 6034 | HH Dark Pedal 2 R | HHat |
| 6035 | HH Dark Pedal 2 RL | HHat |
| 6036 | HH Dark Open 1-2 St | HHat |
| 6037 | HH Dark Open 1-2 L | HHat |
| 6038 | HH Dark Open 1-2 R | HHat |
| 6039 | HH Dark Open 1-2 RL | HHat |
| 6040 | HH Dark Open 1 St | HHat |
| 6041 | HH Dark Open 1 L | HHat |
| 6042 | HH Dark Open 1 R | HHat |
| 6043 | HH Dark Open 1 RL | HHat |
| 6044 | HH Dark Open 2 St | HHat |
| 6045 | HH Dark Open 2 L | HHat |
| 6046 | HH Dark Open 2 R | HHat |
| 6047 | HH Dark Open 2 RL | HHat |
| 6048 | HH NJz Closed 1-4 St | HHat |
| 6049 | HH NJz Closed 1-4 L | HHat |
| 6050 | HH NJz Closed 1-4 R | HHat |
| 6051 | HH NJz Closed 1-4 RL | HHat |
| 6052 | HH NJz Closed 1 St | HHat |
| 6053 | HH NJz Closed 1 L | HHat |
| 6054 | HH NJz Closed 1 R | HHat |
| 6055 | HH NJz Closed 1 RL | HHat |
| 6056 | HH NJz Closed 2 St | HHat |
| 6057 | HH NJz Closed 2 L | HHat |
| 6058 | HH NJz Closed 2 R | HHat |
| 6059 | HH NJz Closed 2 RL | HHat |
| 6060 | HH NJz Closed 3 St | HHat |
| 6061 | HH NJz Closed 3 L | HHat |
| 6062 | HH NJz Closed 3 R | HHat |
| 6063 | HH NJz Closed 3 RL | HHat |
| 6064 | HH NJz Closed 4 St | HHat |
| 6065 | HH NJz Closed 4 L | HHat |
| 6066 | HH NJz Closed 4 R | HHat |
| 6067 | HH NJz Closed 4 RL | HHat |
| 6068 | HH NJz Pedal 1-2 St | HHat |
| 6069 | HH NJz Pedal 1-2 L | HHat |
| 6070 | HH NJz Pedal 1-2 R | HHat |
| 6071 | HH NJz Pedal 1-2 RL | HHat |
| 6072 | HH NJz Pedal 1 St | HHat |
| 6073 | HH NJz Pedal 1 L | HHat |
| 6074 | HH NJz Pedal 1 R | HHat |
| 6075 | HH NJz Pedal 1 RL | HHat |
| 6076 | HH NJz Pedal 2 St | HHat |
| 6077 | HH NJz Pedal 2 L | HHat |
| 6078 | HH NJz Pedal 2 R | HHat |
| 6079 | HH NJz Pedal 2 RL | HHat |
| 6080 | HH NJz Open 1-2 St | HHat |
| 6081 | HH NJz Open 1-2 L | HHat |
| 6082 | HH NJz Open 1-2 R | HHat |
| 6083 | HH NJz Open 1-2 RL | HHat |
| 6084 | HH NJz Open 1 St | HHat |
| 6085 | HH NJz Open 1 L | HHat |
| 6086 | HH NJz Open 1 R | HHat |
| 6087 | HH NJz Open 1 RL | HHat |
| 6088 | HH NJz Open 2 St | HHat |
| 6089 | HH NJz Open 2 L | HHat |
| 6090 | HH NJz Open 2 R | HHat |
| 6091 | HH NJz Open 2 RL | HHat |
| 6092 | HH Std Closed | HHat |
| 6093 | HH Std Open | HHat |
| 6094 | HH Std Pedal | HHat |
| 6095 | Neo HiHat Closed | HHat |
| 6096 | Neo HiHat HalfOpen | HHat |
| 6097 | Neo HiHat Open | HHat |
| 6098 | Dance HiHat Open | HHat |
| 6099 | PT HiHat Closed | HHat |
| 6100 | PT HiHat Open | HHat |
| 6101 | PT HiHat Pedal | HHat |
| 6102 | HH Brush Closed | HHat |
| 6103 | HH Brush Open | HHat |
| 6104 | HH Brush Pedal | HHat |
| 6105 | HH IB Brush Cls | HHat |
| 6106 | HH IB Brush Opn | HHat |
| 6107 | HH IB Brush Pdl | HHat |
| 6108 | HH Closed T9 | HHat |
| 6109 | HH Open T9 | HHat |
| 6120 | Hard T9 HHCl | HHat |
| 6121 | Elec T9 HHOp | HHat |
| 6122 | HH Closed T8-1 | HHat |
| 6123 | HH Open T8-1 | HHat |
| 6124 | HH Closed T8-2 | HHat |
| 6125 | HH Open T8-2 | HHat |
| 6126 | T8 HHCl | HHat |
| 6127 | T8 HHClLp | HHat |
| 6132 | S&H T8 HHCl | HHat |
| 6135 | Elec T8 HHCl | HHat |
| 6136 | HH Closed RX5 | HHat |
| 6137 | HH Closed RX11 | HHat |
| 6138 | HH Open RX11 | HHat |
| 6139 | HH Closed AnCR | HHat |
| 6140 | HH Open AnCR | HHat |
| 6141 | HH Closed Break | HHat |
| 6142 | HH Pedal Break | HHat |
| 6143 | HH Closed D&B | HHat |
| 6144 | HH Pedal D&B | HHat |
| 6145 | HH Open D&B | HHat |
| 6146 | HH Reverse D&B | HHat |
| 6147 | HH Closed Tek | HHat |
| 6148 | HH Open Tek | HHat |
| 6149 | HH Closed Hip | HHat |
| 6150 | HH Pedal Hip | HHat |
| 6151 | HH Open Hip | HHat |
| 6152 | HH Closed Lo-Fi | HHat |
| 6153 | HH Open Lo-Fi | HHat |
| 6154 | HH Closed Syn | HHat |
| 6155 | HH Open Syn | HHat |
| 6156 | HH Closed FX | HHat |
| 6157 | HH Open FX | HHat |
| 6158 | HH Open Human | HHat |
| 6159 | HH ClosedNine | HHat |
| 6160 | HH PedalNine | HHat |
| 6161 | HH OpenNine | HHat |
| 6162 | HH TecClosed1 | HHat |
| 6163 | HH TecOpen1 | HHat |
| 6164 | HH TecClosed2 | HHat |
| 6165 | HH TecOpen2 | HHat |
| 6166 | Dub HH 1 Mn | HHat |
| 6167 | Dub HH 2 Mn | HHat |
| 6168 | Dub OHH 1 St | HHat |
| 6169 | Dub OHH 2 Mn | HHat |
| 6170 | Trap HH 1 St | HHat |
| 6171 | Trap HH 2 St | HHat |
| 6172 | Trap HH 3 St | HHat |
| 6173 | Trap HH 4 St | HHat |
| 6174 | Trap HH 5 St | HHat |
| 6175 | Trap HH 6 St | HHat |
| 6176 | Trap HH 7 St | HHat |
| 6177 | Trap HH 8 St | HHat |
| 6178 | Trap HH 9 St | HHat |
| 6179 | Trap OHH 1 St | HHat |
| 6180 | Trap OHH 2 St | HHat |
| 6181 | Trap OHH 3 St | HHat |
| 6182 | HH 14inch St | HHat |
| 6183 | HipHop HH 1 Mn | HHat |
| 6184 | HipHop HH 2 Mn | HHat |
| 6185 | EDM HH 1 St | HHat |
| 6186 | EDM HH 2 Mn | HHat |
| 6187 | EDM HH 3 Mn | HHat |
| 6188 | EDM HH 4 St | HHat |
| 6189 | EDM HH 5 St | HHat |
| 6190 | EDM OHH 1 Mn | HHat |
| 6191 | EDM OHH 2 St | HHat |
| 6192 | EDM OHH 3 St | HHat |
| 6193 | EDM OHH 4 St | HHat |
| 6194 | House HH 1 St | HHat |
| 6195 | House HH 2 Mn | HHat |
| 6196 | House HH 3 Mn | HHat |
| 6197 | House OHH 1 St | HHat |
| 6198 | House OHH 2 St | HHat |
| 6199 | Electro HH 1 St | HHat |
| 6200 | Electro HH 2 St | HHat |
| 6201 | Electro HH 3 St | HHat |
| 6202 | Electro HH 4 St | HHat |
| 6203 | Electro OHH 1 St | HHat |
| 6204 | Electro OHH 2 St | HHat |
| 6205 | Electro OHH 3 Mn | HHat |
| 6206 | Open HH Oneshot | HHat |
| 6207 | Opeh HH 14inch | HHat |
| 6208 | Trap HH Sw | HHat |
| 6209 | Tight HH Closed | HHat |
| 6210 | Fresh HH Closed | HHat |
| 6211 | Elec HH 1 Closed | HHat |
| 6212 | Elec HH 1 Open | HHat |
| 6213 | Elec HH 2 Closed | HHat |
| 6214 | Powerful HH Closed | HHat |
| 6215 | Powerful HH Open | HHat |
| 6216 | Crackle HH Open | HHat |
| 6217 | Tom Hi St | Tom |
| 6218 | Tom Hi L | Tom |
| 6219 | Tom Hi R | Tom |
| 6220 | Tom Hi RL | Tom |
| 6221 | Tom Mid St | Tom |
| 6222 | Tom Mid L | Tom |
| 6223 | Tom Mid R | Tom |
| 6224 | Tom Mid RL | Tom |
| 6225 | Tom Low St | Tom |
| 6226 | Tom Low L | Tom |
| 6227 | Tom Low R | Tom |
| 6228 | Tom Low RL | Tom |
| 6229 | Tom Floor St | Tom |
| 6230 | Tom Floor L | Tom |
| 6231 | Tom Floor R | Tom |
| 6232 | Tom Floor RL | Tom |
| 6233 | Tom Rock Hi St | Tom |
| 6234 | Tom Rock Hi L | Tom |
| 6235 | Tom Rock Hi R | Tom |
| 6236 | Tom Rock Hi RL | Tom |
| 6237 | Tom Rock Mid St | Tom |
| 6238 | Tom Rock Mid L | Tom |
| 6239 | Tom Rock Mid R | Tom |
| 6240 | Tom Rock Mid RL | Tom |
| 6241 | Tom Rock Low St | Tom |
| 6242 | Tom Rock Low L | Tom |
| 6243 | Tom Rock Low R | Tom |
| 6244 | Tom Rock Low RL | Tom |
| 6245 | Tom Power01 1-2St | Tom |
| 6246 | Tom Power01 1-2L | Tom |
| 6247 | Tom Power01 1-2R | Tom |
| 6248 | Tom Power01 1-2RL | Tom |
| 6249 | Tom Power01 1St | Tom |
| 6250 | Tom Power01 1L | Tom |
| 6251 | Tom Power01 1R | Tom |
| 6252 | Tom Power01 1RL | Tom |
| 6253 | Tom Power01 2St | Tom |
| 6254 | Tom Power01 2L | Tom |
| 6255 | Tom Power01 2R | Tom |
| 6256 | Tom Power01 2RL | Tom |
| 6257 | Tom Power02 1-2St | Tom |
| 6258 | Tom Power02 1-2L | Tom |
| 6259 | Tom Power02 1-2R | Tom |
| 6260 | Tom Power02 1-2RL | Tom |
| 6261 | Tom Power02 1St | Tom |
| 6262 | Tom Power02 1L | Tom |
| 6263 | Tom Power02 1R | Tom |
| 6264 | Tom Power02 1RL | Tom |
| 6265 | Tom Power02 2St | Tom |
| 6266 | Tom Power02 2L | Tom |
| 6267 | Tom Power02 2R | Tom |
| 6268 | Tom Power02 2RL | Tom |
| 6269 | Tom Power03 1-2St | Tom |
| 6270 | Tom Power03 1-2L | Tom |
| 6271 | Tom Power03 1-2R | Tom |
| 6272 | Tom Power03 1-2RL | Tom |
| 6273 | Tom Power03 1St | Tom |
| 6274 | Tom Power03 1L | Tom |
| 6275 | Tom Power03 1R | Tom |
| 6276 | Tom Power03 1RL | Tom |
| 6277 | Tom Power03 2St | Tom |
| 6278 | Tom Power03 2L | Tom |
| 6279 | Tom Power03 2R | Tom |
| 6280 | Tom Power03 2RL | Tom |
| 6281 | Tom Power04 1-2St | Tom |
| 6282 | Tom Power04 1-2L | Tom |
| 6283 | Tom Power04 1-2R | Tom |
| 6284 | Tom Power04 1-2RL | Tom |
| 6285 | Tom Power04 1St | Tom |
| 6286 | Tom Power04 1L | Tom |
| 6287 | Tom Power04 1R | Tom |
| 6288 | Tom Power04 1RL | Tom |
| 6289 | Tom Power04 2St | Tom |
| 6290 | Tom Power04 2L | Tom |
| 6291 | Tom Power04 2R | Tom |
| 6292 | Tom Power04 2RL | Tom |
| 6293 | Tom Maple Hi 1-2 St | Tom |
| 6294 | Tom Maple Hi 1-2 L | Tom |
| 6295 | Tom Maple Hi 1-2 R | Tom |
| 6296 | Tom Maple Hi 1-2 RL | Tom |
| 6297 | Tom Maple Hi 1 St | Tom |
| 6298 | Tom Maple Hi 1 L | Tom |
| 6299 | Tom Maple Hi 1 R | Tom |
| 6300 | Tom Maple Hi 1 RL | Tom |
| 6301 | Tom Maple Hi 2 St | Tom |
| 6302 | Tom Maple Hi 2 L | Tom |
| 6303 | Tom Maple Hi 2 R | Tom |
| 6304 | Tom Maple Hi 2 RL | Tom |
| 6305 | Tom Maple Mid 1-2 St | Tom |
| 6306 | Tom Maple Mid 1-2 L | Tom |
| 6307 | Tom Maple Mid 1-2 R | Tom |
| 6308 | Tom Maple Mid 1-2 RL | Tom |
| 6309 | Tom Maple Mid 1 St | Tom |
| 6310 | Tom Maple Mid 1 L | Tom |
| 6311 | Tom Maple Mid 1 R | Tom |
| 6312 | Tom Maple Mid 1 RL | Tom |
| 6313 | Tom Maple Mid 2 St | Tom |
| 6314 | Tom Maple Mid 2 L | Tom |
| 6315 | Tom Maple Mid 2 R | Tom |
| 6316 | Tom Maple Mid 2 RL | Tom |
| 6317 | Tom Maple Flr 1-2 St | Tom |
| 6318 | Tom Maple Flr 1-2 L | Tom |
| 6319 | Tom Maple Flr 1-2 R | Tom |
| 6320 | Tom Maple Flr 1-2 RL | Tom |
| 6321 | Tom Maple Flr 1 St | Tom |
| 6322 | Tom Maple Flr 1 L | Tom |
| 6323 | Tom Maple Flr 1 R | Tom |
| 6324 | Tom Maple Flr 1 RL | Tom |
| 6325 | Tom Maple Flr 2 St | Tom |
| 6326 | Tom Maple Flr 2 L | Tom |
| 6327 | Tom Maple Flr 2 R | Tom |
| 6328 | Tom Maple Flr 2 RL | Tom |
| 6329 | Tom Oak Hi 1-2 St | Tom |
| 6330 | Tom Oak Hi 1-2 L | Tom |
| 6331 | Tom Oak Hi 1-2 R | Tom |
| 6332 | Tom Oak Hi 1-2 RL | Tom |
| 6333 | Tom Oak Hi 1 St | Tom |
| 6334 | Tom Oak Hi 1 L | Tom |
| 6335 | Tom Oak Hi 1 R | Tom |
| 6336 | Tom Oak Hi 1 RL | Tom |
| 6337 | Tom Oak Hi 2 St | Tom |
| 6338 | Tom Oak Hi 2 L | Tom |
| 6339 | Tom Oak Hi 2 R | Tom |
| 6340 | Tom Oak Hi 2 RL | Tom |
| 6341 | Tom Oak Mid 1-2 St | Tom |
| 6342 | Tom Oak Mid 1-2 L | Tom |
| 6343 | Tom Oak Mid 1-2 R | Tom |
| 6344 | Tom Oak Mid 1-2 RL | Tom |
| 6345 | Tom Oak Mid 1 St | Tom |
| 6346 | Tom Oak Mid 1 L | Tom |
| 6347 | Tom Oak Mid 1 R | Tom |
| 6348 | Tom Oak Mid 1 RL | Tom |
| 6349 | Tom Oak Mid 2 St | Tom |
| 6350 | Tom Oak Mid 2 L | Tom |
| 6351 | Tom Oak Mid 2 R | Tom |
| 6352 | Tom Oak Mid 2 RL | Tom |
| 6353 | Tom Oak Floor 1-2 St | Tom |
| 6354 | Tom Oak Floor 1-2 L | Tom |
| 6355 | Tom Oak Floor 1-2 R | Tom |
| 6356 | Tom Oak Floor 1-2 RL | Tom |
| 6357 | Tom Oak Floor 1 St | Tom |
| 6358 | Tom Oak Floor 1 L | Tom |
| 6359 | Tom Oak Floor 1 R | Tom |
| 6360 | Tom Oak Floor 1 RL | Tom |
| 6361 | Tom Oak Floor 2 St | Tom |
| 6362 | Tom Oak Floor 2 L | Tom |
| 6363 | Tom Oak Floor 2 R | Tom |
| 6364 | Tom Oak Floor 2 RL | Tom |
| 6365 | Tom NJz Mid 1-2 St | Tom |
| 6366 | Tom NJz Mid 1-2 L | Tom |
| 6367 | Tom NJz Mid 1-2 R | Tom |
| 6368 | Tom NJz Mid 1-2 RL | Tom |
| 6369 | Tom NJz Mid 1 St | Tom |
| 6370 | Tom NJz Mid 1 L | Tom |
| 6371 | Tom NJz Mid 1 R | Tom |
| 6372 | Tom NJz Mid 1 RL | Tom |
| 6373 | Tom NJz Mid 2 St | Tom |
| 6374 | Tom NJz Mid 2 L | Tom |
| 6375 | Tom NJz Mid 2 R | Tom |
| 6376 | Tom NJz Mid 2 RL | Tom |
| 6377 | Tom NJz Low 1-2 St | Tom |
| 6378 | Tom NJz Low 1-2 L | Tom |
| 6379 | Tom NJz Low 1-2 R | Tom |
| 6380 | Tom NJz Low 1-2 RL | Tom |
| 6381 | Tom NJz Low 1 St | Tom |
| 6382 | Tom NJz Low 1 L | Tom |
| 6383 | Tom NJz Low 1 R | Tom |
| 6384 | Tom NJz Low 1 RL | Tom |
| 6385 | Tom NJz Low 2 St | Tom |
| 6386 | Tom NJz Low 2 L | Tom |
| 6387 | Tom NJz Low 2 R | Tom |
| 6388 | Tom NJz Low 2 RL | Tom |
| 6389 | Tom NJz Floor 1-2 St | Tom |
| 6390 | Tom NJz Floor 1-2 L | Tom |
| 6391 | Tom NJz Floor 1-2 R | Tom |
| 6392 | Tom NJz Floor 1-2 RL | Tom |
| 6393 | Tom NJz Floor 1 St | Tom |
| 6394 | Tom NJz Floor 1 L | Tom |
| 6395 | Tom NJz Floor 1 R | Tom |
| 6396 | Tom NJz Floor 1 RL | Tom |
| 6397 | Tom NJz Floor 2 St | Tom |
| 6398 | Tom NJz Floor 2 L | Tom |
| 6399 | Tom NJz Floor 2 R | Tom |
| 6400 | Tom NJz Floor 2 RL | Tom |
| 6401 | Std Tom High | Tom |
| 6402 | Std Tom Mid | Tom |
| 6403 | Std Tom Low H | Tom |
| 6404 | Std Tom Low L | Tom |
| 6405 | Std Tom Floor H | Tom |
| 6406 | Std Tom Floor M | Tom |
| 6407 | Std Tom Floor L | Tom |
| 6408 | CP Tom High Sw | Tom |
| 6409 | CP Tom Mid Sw | Tom |
| 6410 | CP Tom Low Sw | Tom |
| 6411 | CP Tom Floor Sw | Tom |
| 6412 | Tom Brush Hi St | Tom |
| 6413 | Tom Brush Hi L | Tom |
| 6414 | Tom Brush Hi R | Tom |
| 6415 | Tom Brush Hi RL | Tom |
| 6416 | Tom Brush Mid St | Tom |
| 6417 | Tom Brush Mid L | Tom |
| 6418 | Tom Brush Mid R | Tom |
| 6419 | Tom Brush Mid RL | Tom |
| 6420 | Tom Brush Low St | Tom |
| 6421 | Tom Brush Low L | Tom |
| 6422 | Tom Brush Low R | Tom |
| 6423 | Tom Brush Low RL | Tom |
| 6424 | Tom Brush Floor St | Tom |
| 6425 | Tom Brush Floor L | Tom |
| 6426 | Tom Brush Floor R | Tom |
| 6427 | Tom Brush Floor RL | Tom |
| 6428 | Tom Jazz H Sw | Tom |
| 6429 | Tom Jazz M Sw | Tom |
| 6430 | Tom Jazz LH Sw | Tom |
| 6431 | Tom Jazz LL Sw | Tom |
| 6432 | Tom Jazz FLR Sw | Tom |
| 6433 | Tom Mn Hi | Tom |
| 6434 | Tom Mn Lo | Tom |
| 6435 | Tom Dry Hi | Tom |
| 6436 | Tom Dry Lo | Tom |
| 6437 | Rotary Tom Hi 1-2 | Tom |
| 6440 | Rotary Tom Mid 1-2 | Tom |
| 6443 | Rotary Tom Lo 1-2 | Tom |
| 6446 | Tom Ambience Hi | Tom |
| 6447 | Tom Ambience Lo | Tom |
| 6448 | Tom T9 Hi | Tom |
| 6449 | Tom T9 Lo | Tom |
| 6450 | T9 TomH 1 High | Tom |
| 6451 | T9 TomH 1 Mid H | Tom |
| 6452 | T9 TomH 1 Mid L | Tom |
| 6453 | T9 TomH 1 Low H | Tom |
| 6454 | T9 TomH 1 Lo L | Tom |
| 6455 | T9 TomH 2 High | Tom |
| 6456 | T9 TomH 2 Mid H | Tom |
| 6457 | T9 TomH 2 Mid L | Tom |
| 6458 | T9 TomH 2 Low H | Tom |
| 6459 | T9 TomH 2 Lo L | Tom |
| 6460 | T9 TomH 3 High | Tom |
| 6461 | T9 TomH 3 Mid H | Tom |
| 6462 | T9 TomH 3 Mid L | Tom |
| 6463 | T9 TomH 3 Low H | Tom |
| 6464 | T9 TomH 3 Lo L | Tom |
| 6465 | Tom T8 | Tom |
| 6466 | T8 Tom High Ac | Tom |
| 6467 | T8 Tom High NA | Tom |
| 6468 | T8 Tom Low Ac | Tom |
| 6469 | T8 Tom Low NA | Tom |
| 6470 | Elec T8 Tom High | Tom |
| 6471 | Elec T8 Tom Mid | Tom |
| 6472 | Elec T8 Tom Low | Tom |
| 6473 | Tom Syn1 | Tom |
| 6474 | Tom Syn2 | Tom |
| 6475 | Tom AnSm | Tom |
| 6476 | Tom Dist Hi | Tom |
| 6477 | Tom Dist Lo | Tom |
| 6478 | Tom RX11 | Tom |
| 6479 | Comp EleTom High | Tom |
| 6480 | Comp EleTom Low | Tom |
| 6481 | Dub Tom Mn | Tom |
| 6482 | EDM Tom High Mn | Tom |
| 6483 | EDM Tom Mid Mn | Tom |
| 6484 | EDM Tom Low Mn | Tom |
| 6485 | Zap Tom H Mn | Tom |
| 6486 | Zap Tom M Mn | Tom |
| 6487 | Zap Tom L Mn | Tom |
| 6488 | House Tom Hi H Mn | Tom |
| 6489 | House Tom Hi L Mn | Tom |
| 6490 | House Tom Mid H Mn | Tom |
| 6491 | House Tom Mid M Mn | Tom |
| 6492 | House Tom Mid L Mn | Tom |
| 6493 | House Tom Lo H Mn | Tom |
| 6494 | House Tom Lo L Mn | Tom |
| 6495 | Electro Tom Hi H Mn | Tom |
| 6496 | Electro Tom Hi L Mn | Tom |
| 6497 | Electro Tom Mid H Mn | Tom |
| 6498 | Electro Tom Mid L Mn | Tom |
| 6499 | Electro Tom Lo H Mn | Tom |
| 6500 | Electro Tom Lo L Mn | Tom |
| 6501 | Digital Tom High St | Tom |
| 6502 | Digital Tom Low St | Tom |
| 6503 | Light Tom High St | Tom |
| 6504 | Light Tom Low St | Tom |
| 6505 | Powerful Tom High St | Tom |
| 6506 | Powerful Tom Mid St | Tom |
| 6507 | Powerful Tom Low St | Tom |
| 6508 | Elec SE Tom St | Tom |
| 6509 | Fine Light Tom St | Tom |
| 6510 | HipHop Tom High Mn | Tom |
| 6511 | HipHop Tom Mid Mn | Tom |
| 6512 | HipHop Tom Floor Mn | Tom |
| 6513 | Crash1 St | Cymbl |
| 6514 | Crash1 L | Cymbl |
| 6515 | Crash1 R | Cymbl |
| 6516 | Crash1 RL | Cymbl |
| 6517 | Crash2 St | Cymbl |
| 6518 | Crash2 L | Cymbl |
| 6519 | Crash2 R | Cymbl |
| 6520 | Crash2 RL | Cymbl |
| 6521 | Crash3 | Cymbl |
| 6522 | Crash4 | Cymbl |
| 6523 | Crash Brite St | Cymbl |
| 6524 | Crash Brite L | Cymbl |
| 6525 | Crash Brite R | Cymbl |
| 6526 | Crash Brite RL | Cymbl |
| 6527 | Crash Dark St | Cymbl |
| 6528 | Crash Dark L | Cymbl |
| 6529 | Crash Dark R | Cymbl |
| 6530 | Crash Dark RL | Cymbl |
| 6531 | Crash NJzA St | Cymbl |
| 6532 | Crash NJzA L | Cymbl |
| 6533 | Crash NJzA R | Cymbl |
| 6534 | Crash NJzA RL | Cymbl |
| 6535 | Crash NJzB St | Cymbl |
| 6536 | Crash NJzB L | Cymbl |
| 6537 | Crash NJzB R | Cymbl |
| 6538 | Crash NJzB RL | Cymbl |
| 6539 | Std Crash1 | Cymbl |
| 6540 | Std Crash2 | Cymbl |
| 6543 | ZJ Crash1 Sw | Cymbl |
| 6544 | ZJ Crash2 Sw | Cymbl |
| 6545 | ZJ Crash3 Sw | Cymbl |
| 6546 | Jazz Crash1 Sw | Cymbl |
| 6547 | Jazz Crash2 Sw | Cymbl |
| 6548 | Crash Brush1 St | Cymbl |
| 6549 | Crash Brush1 L | Cymbl |
| 6550 | Crash Brush1 R | Cymbl |
| 6551 | Crash Brush1 RL | Cymbl |
| 6552 | Crash Brush Cup St | Cymbl |
| 6553 | Crash Brush Cup L | Cymbl |
| 6554 | Crash Brush Cup R | Cymbl |
| 6555 | Crash Brush Cup RL | Cymbl |
| 6556 | Crash Brush2 St | Cymbl |
| 6557 | Crash Brush2 L | Cymbl |
| 6558 | Crash Brush2 R | Cymbl |
| 6559 | Crash Brush2 RL | Cymbl |
| 6560 | ZJ Crash Brush Sw | Cymbl |
| 6561 | Hand Cymbal Open St | Cymbl |
| 6562 | Hand Cymbal Open L | Cymbl |
| 6563 | Hand Cymbal Open R | Cymbl |
| 6564 | Hand Cymbal Mute St | Cymbl |
| 6565 | Hand Cymbal Mute L | Cymbl |
| 6566 | Hand Cymbal Mute R | Cymbl |
| 6567 | Ride1 St | Cymbl |
| 6568 | Ride1 L | Cymbl |
| 6569 | Ride1 R | Cymbl |
| 6570 | Ride1 RL | Cymbl |
| 6571 | Ride2 St | Cymbl |
| 6572 | Ride2 L | Cymbl |
| 6573 | Ride2 R | Cymbl |
| 6574 | Ride2 RL | Cymbl |
| 6575 | Ride Brite St | Cymbl |
| 6576 | Ride Brite L | Cymbl |
| 6577 | Ride Brite R | Cymbl |
| 6578 | Ride Brite RL | Cymbl |
| 6579 | Ride Brite Cup St | Cymbl |
| 6580 | Ride Brite Cup L | Cymbl |
| 6581 | Ride Brite Cup R | Cymbl |
| 6582 | Ride Brite Cup RL | Cymbl |
| 6583 | Ride Warm St | Cymbl |
| 6584 | Ride Warm L | Cymbl |
| 6585 | Ride Warm R | Cymbl |
| 6586 | Ride Warm RL | Cymbl |
| 6587 | Ride NJz St | Cymbl |
| 6588 | Ride NJz L | Cymbl |
| 6589 | Ride NJz R | Cymbl |
| 6590 | Ride NJz RL | Cymbl |
| 6591 | Ride NJz Cup St | Cymbl |
| 6592 | Ride NJz Cup L | Cymbl |
| 6593 | Ride NJz Cup R | Cymbl |
| 6594 | Ride NJz Cup RL | Cymbl |
| 6595 | Ride Cup1 St | Cymbl |
| 6596 | Ride Cup1 L | Cymbl |
| 6597 | Ride Cup1 R | Cymbl |
| 6598 | Ride Cup1 RL | Cymbl |
| 6599 | Dynamic Ride | Cymbl |
| 6600 | ZJ Ride1 Tip Sw | Cymbl |
| 6601 | ZJ Ride1 Cup Sw | Cymbl |
| 6602 | ZJ Ride2 Tip Sw | Cymbl |
| 6603 | Std Ride | Cymbl |
| 6604 | Fine Ride Bow | Cymbl |
| 6605 | Fine Ride Edge | Cymbl |
| 6606 | Fine Ride Cup | Cymbl |
| 6607 | Ride Brush1 St | Cymbl |
| 6608 | Ride Brush1 L | Cymbl |
| 6609 | Ride Brush1 R | Cymbl |
| 6610 | Ride Brush1 RL | Cymbl |
| 6611 | Ride Brush2 St | Cymbl |
| 6612 | Ride Brush2 L | Cymbl |
| 6613 | Ride Brush2 R | Cymbl |
| 6614 | Ride Brush2 RL | Cymbl |
| 6615 | Ride Brush3 Tip Sw | Cymbl |
| 6616 | Ride Brush3 Cup Sw | Cymbl |
| 6617 | Ride Brush4 Cup Sw | Cymbl |
| 6618 | Ride Cup2 St | Cymbl |
| 6619 | Ride Cup2 L | Cymbl |
| 6620 | Ride Cup2 R | Cymbl |
| 6621 | Ride Cup2 RL | Cymbl |
| 6622 | Ride Mn | Cymbl |
| 6623 | Ride Cup Mn | Cymbl |
| 6624 | Ride Cup Mn2 | Cymbl |
| 6625 | China1 St | Cymbl |
| 6626 | China1 L | Cymbl |
| 6627 | China1 R | Cymbl |
| 6628 | China1 RL | Cymbl |
| 6629 | China2 | Cymbl |
| 6630 | China3 St | Cymbl |
| 6631 | China3 L | Cymbl |
| 6632 | China3 R | Cymbl |
| 6633 | China3 RL | Cymbl |
| 6634 | China4 | Cymbl |
| 6635 | Splash1 St | Cymbl |
| 6636 | Splash1 L | Cymbl |
| 6637 | Splash1 R | Cymbl |
| 6638 | Splash1 RL | Cymbl |
| 6639 | Splash2 St | Cymbl |
| 6640 | Splash2 L | Cymbl |
| 6641 | Splash2 R | Cymbl |
| 6642 | Splash2 RL | Cymbl |
| 6643 | ZJ Splash1 | Cymbl |
| 6644 | ZJ Splash2 Sw | Cymbl |
| 6645 | Crash T9-1 | Cymbl |
| 6646 | Crash T9-2 | Cymbl |
| 6647 | Crash T8-1 | Cymbl |
| 6648 | Crash T8-2-1 | Cymbl |
| 6649 | Crash T8-2-2 | Cymbl |
| 6650 | Crash T8-2-3 | Cymbl |
| 6651 | S&H T8 Crash | Cymbl |
| 6652 | Crash Syn | Cymbl |
| 6653 | Crash RX11 | Cymbl |
| 6654 | Dub Crash Mn | Cymbl |
| 6655 | Trap Crash 1 Mn | Cymbl |
| 6656 | Trap Crash 2 St | Cymbl |
| 6657 | HipHop Crash 1 St | Cymbl |
| 6658 | HipHop Crash 2 St | Cymbl |
| 6659 | HipHop Crash 3 St | Cymbl |
| 6660 | HipHop Crash 4 Mn | Cymbl |
| 6661 | House Crash St | Cymbl |
| 6662 | Electro Crash 1 St | Cymbl |
| 6663 | Electro Crash 2 St | Cymbl |
| 6664 | EDM Crash St | Cymbl |
| 6665 | Novelty Crash | Cymbl |
| 6666 | Flange Crash St | Cymbl |
| 6667 | Crackle Crash St | Cymbl |
| 6668 | Electric Crash St | Cymbl |
| 6669 | FX Crash St | Cymbl |
| 6670 | Phase Crash St | Cymbl |
| 6671 | Ride T9-1 | Cymbl |
| 6672 | Ride T9-2 | Cymbl |
| 6673 | Hard T9 CymRide | Cymbl |
| 6674 | Elec T9 CymRide | Cymbl |
| 6675 | Ride RX11 | Cymbl |
| 6676 | Dub Ride St | Cymbl |
| 6677 | Trap Ride St | Cymbl |
| 6678 | EDM Ride St | Cymbl |
| 6679 | House Ride St | Cymbl |
| 6680 | Electro Ride Mn | Cymbl |
| 6681 | Live Ride St | Cymbl |
| 6682 | Fresh Ride St | Cymbl |
| 6683 | Fine Ride St | Cymbl |
| 6684 | Clang Ride St | Cymbl |
| 6685 | Smith Ride St | Cymbl |
| 6686 | HipHop Ride St | Cymbl |
| 6687 | Ride Hip Hop St | Cymbl |
| 6688 | Reverse Cymbal1 | Cymbl |
| 6689 | Reverse Cymbal2 | Cymbl |
| 6690 | Bd Trendy 1 Mn | Kick |
| 6691 | Bd Trendy 2 Mn | Kick |
| 6692 | Bd Trendy 3 St | Kick |
| 6693 | Bd Trendy 4 St | Kick |
| 6694 | Bd Trendy 5 St | Kick |
| 6695 | Bd Trendy 6 St | Kick |
| 6696 | Bd Trendy 7 Mn | Kick |
| 6697 | Bd Trendy 8 Mn | Kick |
| 6698 | Bd Trendy 9 Mn | Kick |
| 6699 | Bd Trendy 10 Mn | Kick |
| 6700 | Bd Trendy 11 Mn | Kick |
| 6701 | Bd Trendy 12 Mn | Kick |
| 6702 | Bd Trendy 13 Mn | Kick |
| 6703 | Bd Trendy 14 Mn | Kick |
| 6704 | Bd Trendy 15 Mn | Kick |
| 6705 | Bd Trendy 16 Mn | Kick |
| 6706 | Bd Trendy 17 St | Kick |
| 6707 | Bd Trendy 18 St | Kick |
| 6708 | Bd Trendy 19 St | Kick |
| 6709 | Bd Trendy 20 St | Kick |
| 6710 | Bd Trendy 21 St | Kick |
| 6711 | Bd Trendy 22 St | Kick |
| 6712 | Bd Trendy 23 St | Kick |
| 6713 | Bd Trendy 24 St | Kick |
| 6714 | Bd Trendy 25 St | Kick |
| 6715 | Bd Trendy 26 St | Kick |
| 6716 | Bd Trendy 27 St | Kick |
| 6717 | Bd Trendy 28 St | Kick |
| 6718 | Bd Trendy 29 Mn | Kick |
| 6719 | Bd Trendy 30 St | Kick |
| 6720 | Bd Trendy 31 St | Kick |
| 6721 | Bd Trendy 32 Mn | Kick |
| 6722 | Bd Trendy 33 St | Kick |
| 6723 | Bd Trendy 34 St | Kick |
| 6724 | Bd Trendy 35 St | Kick |
| 6725 | Bd Trendy 36 St | Kick |
| 6726 | Bd Trendy 37 St | Kick |
| 6727 | Bd Trendy 38 St | Kick |
| 6728 | Bd Trendy 39 St | Kick |
| 6729 | Bd Trendy 40 St | Kick |
| 6730 | Bd Trendy 41 St | Kick |
| 6731 | Bd Trendy 42 St | Kick |
| 6732 | Bd Trendy 43 St | Kick |
| 6733 | Bd Trendy 44 St | Kick |
| 6734 | Bd Trendy 45 Mn | Kick |
| 6735 | Bd Trendy 46 St | Kick |
| 6736 | Bd Trendy 47 St | Kick |
| 6737 | Bd Trendy 48 St | Kick |
| 6738 | Bd Trendy 49 St | Kick |
| 6739 | Bd Trendy 50 St | Kick |
| 6740 | Bd Trendy 51 St | Kick |
| 6741 | Bd Trendy 52 Mn | Kick |
| 6742 | Bd Trendy 53 Mn | Kick |
| 6743 | Bd Trendy 54 St | Kick |
| 6744 | Bd Trendy 55 Mn | Kick |
| 6745 | Bd Trendy 56 Mn | Kick |
| 6746 | Bd Trendy 57 Mn | Kick |
| 6747 | Bd Trendy 58 St | Kick |
| 6748 | Bd Trendy 59 St | Kick |
| 6749 | Bd Trendy 60 Mn | Kick |
| 6750 | Bd Trendy 61 St | Kick |
| 6751 | Bd Trendy 62 Mn | Kick |
| 6752 | Bd Trendy 63 Mn | Kick |
| 6753 | Bd Trendy 64 Mn | Kick |
| 6754 | Bd Trendy 65 Mn | Kick |
| 6755 | Bd Trendy 66 Mn | Kick |
| 6756 | Bd Trendy 67 St | Kick |
| 6757 | Bd Trendy 68 St | Kick |
| 6758 | Bd Trendy 69 St | Kick |
| 6759 | Bd Trendy 70 St | Kick |
| 6760 | Bd Trendy 71 St | Kick |
| 6761 | Bd Trendy 72 St | Kick |
| 6762 | Bd Trendy 73 St | Kick |
| 6763 | Bd Trendy 74 St | Kick |
| 6764 | Bd Trendy 75 St | Kick |
| 6765 | Bd Trendy 76 Mn | Kick |
| 6766 | Bd Trendy 77 Mn | Kick |
| 6767 | Bd Trendy 78 Mn | Kick |
| 6768 | Bd Trendy 79 St | Kick |
| 6769 | Bd Trendy 80 St | Kick |
| 6770 | Bd Trendy 81 St | Kick |
| 6771 | Bd Trendy 82 St | Kick |
| 6772 | Bd Trendy 83 St | Kick |
| 6773 | Bd Trendy 84 St | Kick |
| 6774 | Bd Trendy 85 St | Kick |
| 6775 | Bd Trendy 86 Mn | Kick |
| 6776 | Bd Trendy 87 St | Kick |
| 6777 | Bd Trendy 88 Mn | Kick |
| 6778 | Bd Trendy 89 St | Kick |
| 6779 | Bd Trendy 90 St | Kick |
| 6780 | Bd Trendy 91 St | Kick |
| 6781 | Bd Trendy 92 St | Kick |
| 6782 | Bd Trendy 93 St | Kick |
| 6783 | Bd Trendy 94 St | Kick |
| 6784 | Bd Trendy 95 St | Kick |
| 6785 | Bd Trendy 96 St | Kick |
| 6786 | Bd Trendy 97 St | Kick |
| 6787 | Bd Trendy 98 St | Kick |
| 6788 | Bd Trendy 99 St | Kick |
| 6789 | Bd Trendy 100 St | Kick |
| 6790 | Bd Trendy 101 St | Kick |
| 6791 | Bd Trendy 102 St | Kick |
| 6792 | Bd Trendy 103 St | Kick |
| 6793 | Bd Trendy 104 St | Kick |
| 6794 | Bd Trendy 105 St | Kick |
| 6795 | Bd Trendy 106 St | Kick |
| 6796 | Bd Trendy 107 St | Kick |
| 6797 | Bd Trendy 108 St | Kick |
| 6798 | Bd Trendy 109 St | Kick |
| 6799 | Bd Trendy 110 Mn | Kick |
| 6800 | Bd Trendy 111 St | Kick |
| 6801 | Bd Trendy 112 St | Kick |
| 6802 | Bd Trendy 113 St | Kick |
| 6803 | Bd Trendy 114 St | Kick |
| 6804 | Bd Trendy 115 St | Kick |
| 6805 | Bd Trendy 116 St | Kick |
| 6806 | Bd Trendy 117 St | Kick |
| 6807 | Bd Trendy 118 St | Kick |
| 6808 | Bd Trendy 119 St | Kick |
| 6809 | Bd Trendy 120 St | Kick |
| 6810 | Bd Trendy 121 St | Kick |
| 6811 | Bd Trendy 122 Mn | Kick |
| 6812 | Bd Trendy 123 St | Kick |
| 6813 | Bd Trendy 124 St | Kick |
| 6814 | Bd Trendy 125 St | Kick |
| 6815 | Bd Trendy 126 St | Kick |
| 6816 | Bd Trendy 127 St | Kick |
| 6817 | Bd Trendy 128 St | Kick |
| 6818 | Bd Trendy 129 St | Kick |
| 6819 | Bd Trendy 130 Mn | Kick |
| 6820 | Bd Trendy 131 Mn | Kick |
| 6821 | Bd Trendy 132 Mn | Kick |
| 6822 | Bd Trendy 133 St | Kick |
| 6823 | Bd Trendy 134 Mn | Kick |
| 6824 | Bd Trendy 135 Mn | Kick |
| 6825 | Bd Trendy 136 St | Kick |
| 6826 | Bd Trendy 137 Mn | Kick |
| 6827 | Bd Trendy 138 Mn | Kick |
| 6828 | Bd Trendy 139 St | Kick |
| 6829 | Bd Trendy 140 Mn | Kick |
| 6830 | Bd Trendy 141 Mn | Kick |
| 6831 | Bd Trendy 142 Mn | Kick |
| 6832 | Bd Trendy 143 Mn | Kick |
| 6833 | Sd Trendy 1 Mn | Snare |
| 6834 | Sd Trendy 2 Mn | Snare |
| 6835 | Sd Trendy 3 St | Snare |
| 6836 | Sd Trendy 4 St | Snare |
| 6837 | Sd Trendy 5 St | Snare |
| 6838 | Sd Trendy 6 St | Snare |
| 6839 | Sd Trendy 7 St | Snare |
| 6840 | Sd Trendy 8 St | Snare |
| 6841 | Sd Trendy 9 St | Snare |
| 6842 | Sd Trendy 10 St | Snare |
| 6843 | Sd Trendy 11 St | Snare |
| 6844 | Sd Trendy 12 St | Snare |
| 6845 | Sd Trendy 13 St | Snare |
| 6846 | Sd Trendy 14 St | Snare |
| 6847 | Sd Trendy 15 St | Snare |
| 6848 | Sd Trendy 16 St | Snare |
| 6849 | Sd Trendy 17 St | Snare |
| 6850 | Sd Trendy 18 St | Snare |
| 6851 | Sd Trendy 19 St | Snare |
| 6852 | Sd Trendy 20 St | Snare |
| 6853 | Sd Trendy 21 St | Snare |
| 6854 | Sd Trendy 22 St | Snare |
| 6855 | Sd Trendy 23 St | Snare |
| 6856 | Sd Trendy 24 St | Snare |
| 6857 | Sd Trendy 25 St | Snare |
| 6858 | Sd Trendy 26 St | Snare |
| 6859 | Sd Trendy 27 St | Snare |
| 6860 | Sd Trendy 28 St | Snare |
| 6861 | Sd Trendy 29 St | Snare |
| 6862 | Sd Trendy 30 St | Snare |
| 6863 | Sd Trendy 31 St | Snare |
| 6864 | Sd Trendy 32 St | Snare |
| 6865 | Sd Trendy 33 St | Snare |
| 6866 | Sd Trendy 34 St | Snare |
| 6867 | Sd Trendy 35 St | Snare |
| 6868 | Sd Trendy 36 St | Snare |
| 6869 | Sd Trendy 37 St | Snare |
| 6870 | Sd Trendy 38 St | Snare |
| 6871 | Sd Trendy 39 St | Snare |
| 6872 | Sd Trendy 40 St | Snare |
| 6873 | Sd Trendy 41 Mn | Snare |
| 6874 | Sd Trendy 42 Mn | Snare |
| 6875 | Sd Trendy 43 St | Snare |
| 6876 | Sd Trendy 44 Mn | Snare |
| 6877 | Sd Trendy 45 Mn | Snare |
| 6878 | Sd Trendy 46 Mn | Snare |
| 6879 | Sd Trendy 47 St | Snare |
| 6880 | Sd Trendy 48 St | Snare |
| 6881 | Sd Trendy 49 St | Snare |
| 6882 | Sd Trendy 50 St | Snare |
| 6883 | Sd Trendy 51 St | Snare |
| 6884 | Sd Trendy 52 St | Snare |
| 6885 | Sd Trendy 53 St | Snare |
| 6886 | Sd Trendy 54 St | Snare |
| 6887 | Sd Trendy 55 St | Snare |
| 6888 | Sd Trendy 56 Mn | Snare |
| 6889 | Sd Trendy 57 St | Snare |
| 6890 | Sd Trendy 58 St | Snare |
| 6891 | Sd Trendy 59 St | Snare |
| 6892 | Sd Trendy 60 St | Snare |
| 6893 | Sd Trendy 61 St | Snare |
| 6894 | Sd Trendy 62 St | Snare |
| 6895 | Sd Trendy 63 St | Snare |
| 6896 | Sd Trendy 64 Mn | Snare |
| 6897 | Sd Trendy 65 Mn | Snare |
| 6898 | Sd Trendy 66 Mn | Snare |
| 6899 | Sd Trendy 67 Mn | Snare |
| 6900 | Sd Trendy 68 St | Snare |
| 6901 | Sd Trendy 69 Mn | Snare |
| 6902 | Sd Trendy 70 Mn | Snare |
| 6903 | Sd Trendy 71 Mn | Snare |
| 6904 | Sd Trendy 72 St | Snare |
| 6905 | Sd Trendy 73 Mn | Snare |
| 6906 | Sd Trendy 74 St | Snare |
| 6907 | Sd Trendy 75 St | Snare |
| 6908 | Sd Trendy 76 St | Snare |
| 6909 | Sd Trendy 77 St | Snare |
| 6910 | Sd Trendy 78 St | Snare |
| 6911 | Sd Trendy 79 St | Snare |
| 6912 | Sd Trendy 80 St | Snare |
| 6913 | Sd Trendy 81 St | Snare |
| 6914 | Sd Trendy 82 St | Snare |
| 6915 | Sd Trendy 83 St | Snare |
| 6916 | Sd Trendy 84 St | Snare |
| 6917 | Sd Trendy 85 St | Snare |
| 6918 | Sd Trendy 86 Mn | Snare |
| 6919 | Sd Trendy 87 St | Snare |
| 6920 | Sd Trendy 88 St | Snare |
| 6921 | Sd Trendy 89 St | Snare |
| 6922 | Sd Trendy 90 St | Snare |
| 6923 | Sd Trendy 91 Mn | Snare |
| 6924 | Sd Trendy 92 St | Snare |
| 6925 | Sd Trendy 93 St | Snare |
| 6926 | Sd Trendy 94 St | Snare |
| 6927 | Sd Trendy 95 St | Snare |
| 6928 | Sd Trendy 96 St | Snare |
| 6929 | Sd Trendy 97 Mn | Snare |
| 6930 | Sd Trendy 98 Mn | Snare |
| 6931 | Sd Trendy 99 St | Snare |
| 6932 | Sd Trendy 100 Mn | Snare |
| 6933 | Sd Trendy 101 St | Snare |
| 6934 | Sd Trendy 102 St | Snare |
| 6935 | Sd Trendy 103 St | Snare |
| 6936 | Sd Trendy 104 St | Snare |
| 6937 | Sd Trendy 105 St | Snare |
| 6938 | Sd Trendy 106 St | Snare |
| 6939 | Sd Trendy 107 St | Snare |
| 6940 | Sd Trendy 108 St | Snare |
| 6941 | Sd Trendy 109 St | Snare |
| 6942 | Sd Trendy 110 St | Snare |
| 6943 | Sd Trendy 111 St | Snare |
| 6944 | Sd Trendy 112 St | Snare |
| 6945 | Sd Trendy 113 St | Snare |
| 6946 | Sd Trendy 114 St | Snare |
| 6947 | Sd Trendy 115 St | Snare |
| 6948 | Sd Trendy 116 St | Snare |
| 6949 | Sd Trendy 117 Mn | Snare |
| 6950 | Sd Trendy 118 St | Snare |
| 6951 | Sd Trendy 119 St | Snare |
| 6952 | Sd Trendy 120 St | Snare |
| 6953 | Sd Trendy 121 St | Snare |
| 6954 | Sd Trendy 122 St | Snare |
| 6955 | Sd Trendy 123 St | Snare |
| 6956 | Sd Trendy 124 St | Snare |
| 6957 | Sd Trendy 125 St | Snare |
| 6958 | Sd Trendy 126 Mn | Snare |
| 6959 | Sd Trendy 127 St | Snare |
| 6960 | Sd Trendy 128 Mn | Snare |
| 6961 | Sd Trendy 129 St | Snare |
| 6962 | Sd Trendy 130 St | Snare |
| 6963 | Sd Trendy 131 St | Snare |
| 6964 | Sd Trendy 132 Mn | Snare |
| 6965 | Sd Trendy 133 Mn | Snare |
| 6966 | Sd Trendy 134 Mn | Snare |
| 6967 | Sd Trendy 135 Mn | Snare |
| 6968 | Sd Trendy 136 St | Snare |
| 6969 | Sd Trendy 137 St | Snare |
| 6970 | Sd Trendy 138 St | Snare |
| 6971 | Sd Trendy 139 St | Snare |
| 6972 | Sd Trendy 140 St | Snare |
| 6973 | Sd Trendy 141 Mn | Snare |
| 6974 | Sd Trendy 142 St | Snare |
| 6975 | Sd Trendy 143 Mn | Snare |
| 6976 | Sd Trendy 144 Mn | Snare |
| 6977 | Sd Trendy 145 St | Snare |
| 6978 | Sd Trendy 146 Mn | Snare |
| 6979 | Sd Trendy 147 St | Snare |
| 6980 | Sd Trendy 148 St | Snare |
| 6981 | Sd Trendy 149 St | Snare |
| 6982 | Sd Trendy 150 Mn | Snare |
| 6983 | Sd Trendy 151 St | Snare |
| 6984 | Sd Trendy 152 Mn | Snare |
| 6985 | Sd Trendy 153 St | Snare |
| 6986 | Sd Trendy 154 St | Snare |
| 6987 | Sd Trendy 155 Mn | Snare |
| 6988 | Sd Trendy 156 St | Snare |
| 6989 | Sd Trendy 157 St | Snare |
| 6990 | HH Trendy 1 St | HHat |
| 6991 | HH Trendy 2 St | HHat |
| 6992 | HH Trendy 3 St | HHat |
| 6993 | HH Trendy 4 St | HHat |
| 6994 | HH Trendy 5 St | HHat |
| 6995 | HH Trendy 6 St | HHat |
| 6996 | HH Trendy 7 St | HHat |
| 6997 | HH Trendy 8 St | HHat |
| 6998 | HH Trendy 9 St | HHat |
| 6999 | HH Trendy 10 Mn | HHat |
| 7000 | HH Trendy 11 Mn | HHat |
| 7001 | HH Trendy 12 St | HHat |
| 7002 | HH Trendy 13 St | HHat |
| 7003 | HH Trendy 14 St | HHat |
| 7004 | HH Trendy 15 St | HHat |
| 7005 | HH Trendy 16 St | HHat |
| 7006 | HH Trendy 17 St | HHat |
| 7007 | HH Trendy 18 St | HHat |
| 7008 | HH Trendy 19 St | HHat |
| 7009 | HH Trendy 20 St | HHat |
| 7010 | HH Trendy 21 St | HHat |
| 7011 | HH Trendy 22 St | HHat |
| 7012 | HH Trendy 23 St | HHat |
| 7013 | HH Trendy 24 St | HHat |
| 7014 | HH Trendy 25 St | HHat |
| 7015 | HH Trendy 26 Mn | HHat |
| 7016 | HH Trendy 27 St | HHat |
| 7017 | HH Trendy 28 St | HHat |
| 7018 | HH Trendy 29 St | HHat |
| 7019 | HH Trendy 30 St | HHat |
| 7020 | HH Trendy 31 St | HHat |
| 7021 | HH Trendy 32 St | HHat |
| 7022 | HH Trendy 33 St | HHat |
| 7023 | HH Trendy 34 St | HHat |
| 7024 | HH Trendy 35 St | HHat |
| 7025 | HH Trendy 36 St | HHat |
| 7026 | HH Trendy 37 St | HHat |
| 7027 | HH Trendy 38 St | HHat |
| 7028 | HH Trendy 39 Mn | HHat |
| 7029 | HH Trendy 40 Mn | HHat |
| 7030 | HH Trendy 41 Mn | HHat |
| 7031 | HH Trendy 42 St | HHat |
| 7032 | HH Trendy 43 Mn | HHat |
| 7033 | HH Trendy 44 Mn | HHat |
| 7034 | HH Trendy 45 St | HHat |
| 7035 | HH Trendy 46 Mn | HHat |
| 7036 | HH Trendy 47 St | HHat |
| 7037 | HH Trendy 48 St | HHat |
| 7038 | HH Trendy 49 St | HHat |
| 7039 | HH Trendy 50 St | HHat |
| 7040 | HH Trendy 51 St | HHat |
| 7041 | HH Trendy 52 St | HHat |
| 7042 | HH Trendy 53 St | HHat |
| 7043 | HH Trendy 54 St | HHat |
| 7044 | HH Trendy 55 St | HHat |
| 7045 | HH Trendy 56 St | HHat |
| 7046 | HH Trendy 57 Mn | HHat |
| 7047 | HH Trendy 58 Mn | HHat |
| 7048 | HH Trendy 59 St | HHat |
| 7049 | HH Trendy 60 St | HHat |
| 7050 | HH Trendy 61 St | HHat |
| 7051 | HH Trendy 62 St | HHat |
| 7052 | HH Trendy 63 St | HHat |
| 7053 | HH Trendy 64 St | HHat |
| 7054 | HH Trendy 65 St | HHat |
| 7055 | HH Trendy 66 St | HHat |
| 7056 | HH Trendy 67 St | HHat |
| 7057 | HH Trendy 68 St | HHat |
| 7058 | HH Trendy 69 St | HHat |
| 7059 | Tom Trendy 1 Hi Mn | Tom |
| 7060 | Tom Trendy 1 Mid Mn | Tom |
| 7061 | Tom Trendy 1 Lo Mn | Tom |
| 7062 | Tom Trendy 2 Mn | Tom |
| 7063 | Tom Trendy 3 Mn | Tom |
| 7064 | Tom Trendy 4 St | Tom |
| 7065 | Tom Trendy 5 St | Tom |
| 7066 | Tom Trendy 6 Mn | Tom |
| 7067 | Tom Trendy 7 Mn | Tom |
| 7068 | Tom Trendy 8 St | Tom |
| 7069 | Tom Trendy 9 St | Tom |
| 7070 | Tom Trendy 10 Hi H St | Tom |
| 7071 | Tom Trendy 10 Hi L St | Tom |
| 7072 | Tom Trendy 10 Mid St | Tom |
| 7073 | Tom Trendy 10 Lo H St | Tom |
| 7074 | Tom Trendy 10 Lo L St | Tom |
| 7075 | Tom Trendy 11 St | Tom |
| 7076 | Tom Trendy 11 Loop St | Tom |
| 7077 | Tom Trendy 12 St | Tom |
| 7078 | Tom Trendy 13 Hi St | Tom |
| 7079 | Tom Trendy 13 Mid St | Tom |
| 7080 | Tom Trendy 13 Lo St | Tom |
| 7081 | Tom Trendy 14 Hi Mn | Tom |
| 7082 | Tom Trendy 14 Mid Mn | Tom |
| 7083 | Tom Trendy 14 Lo Mn | Tom |
| 7084 | Tom Trendy 15 Hi St | Tom |
| 7085 | Tom Trendy 15 Mid St | Tom |
| 7086 | Tom Trendy 15 Lo St | Tom |
| 7087 | Tom Trendy 16 Mn | Tom |
| 7088 | Tom Trendy 17 Hi Mn | Tom |
| 7089 | Tom Trendy 17 Lo Mn | Tom |
| 7090 | Tom Trendy 18 Lo L Mn | Tom |
| 7091 | Tom Trendy 18 Lo H Mn | Tom |
| 7092 | Tom Trendy 18 Mid L Mn | Tom |
| 7093 | Tom Trendy 18 Mid H Mn | Tom |
| 7094 | Tom Trendy 18 Hi L Mn | Tom |
| 7095 | Tom Trendy 18 Hi H Mn | Tom |
| 7096 | Tom Trendy 19 Hi St | Tom |
| 7097 | Tom Trendy 19 Lo St | Tom |
| 7098 | Tom Trendy 20 St | Tom |
| 7099 | Tom Trendy 21 Hi St | Tom |
| 7100 | Tom Trendy 21 Mid St | Tom |
| 7101 | Tom Trendy 21 Lo St | Tom |
| 7102 | Tom Trendy 22 Mn | Tom |
| 7103 | Tom Trendy 23 St | Tom |
| 7104 | Tom Trendy 24 St | Tom |
| 7105 | Tom Trendy 25 St | Tom |
| 7106 | Tom Trendy 26 St | Tom |
| 7107 | Tom Trendy 27 Mn | Tom |
| 7108 | Tom Trendy 28 Mn | Tom |
| 7109 | Tom Trendy 29 St | Tom |
| 7110 | Tom Trendy 30 St | Tom |
| 7111 | Tom Trendy 31 Mn | Tom |
| 7112 | Tom Trendy 32 St | Tom |
| 7113 | Cym Trendy 1 Mn | Cymbl |
| 7114 | Cym Trendy 2 Mn | Cymbl |
| 7115 | Cym Trendy 3 St | Cymbl |
| 7116 | Cym Trendy 4 St | Cymbl |
| 7117 | Cym Trendy 5 Mn | Cymbl |
| 7118 | Cym Trendy 6 Mn | Cymbl |
| 7119 | Cym Trendy 7 Mn | Cymbl |
| 7120 | Cym Trendy 8 Mn | Cymbl |
| 7121 | Cym Trendy 9 Mn | Cymbl |
| 7122 | Cym Trendy 10 Mn | Cymbl |
| 7123 | Cym Trendy 11 St | Cymbl |
| 7124 | Cym Trendy 12 St | Cymbl |
| 7125 | Cym Trendy 13 St | Cymbl |
| 7126 | Cym Trendy 14 St | Cymbl |
| 7127 | Cym Trendy 15 St | Cymbl |
| 7128 | Cym Trendy 16 St | Cymbl |
| 7129 | Cym Trendy 17 St | Cymbl |
| 7130 | Cym Trendy 18 St | Cymbl |
| 7131 | Cym Trendy 19 Mn | Cymbl |
| 7132 | Cym Trendy 20 St | Cymbl |
| 7133 | Cym Trendy 21 St | Cymbl |
| 7134 | Cym Trendy 22 St | Cymbl |
| 7135 | Cym Trendy 23 St | Cymbl |
| 7136 | Cym Trendy 24 St | Cymbl |
| 7137 | Cym Trendy 25 St | Cymbl |
| 7138 | Cym Trendy 26 St | Cymbl |
| 7139 | Cym Trendy 27 St | Cymbl |
| 7140 | Cym Trendy 28 St | Cymbl |
| 7141 | Cym Trendy 29 St | Cymbl |
| 7142 | Cym Trendy 30 St | Cymbl |
| 7143 | Cym Trendy 31 Mn | Cymbl |
| 7144 | Cym Trendy 32 Mn | Cymbl |
| 7145 | Cym Trendy 33 Mn | Cymbl |
| 7146 | Cym Trendy 34 Mn | Cymbl |
| 7147 | Cym Trendy 35 St | Cymbl |
| 7148 | Cym Trendy 36 St | Cymbl |
| 7149 | Cym Trendy 37 St | Cymbl |
| 7150 | Cym Trendy 38 St | Cymbl |
| 7151 | Cym Trendy 39 Mn | Cymbl |
| 7152 | Cym Trendy 40 Mn | Cymbl |
| 7153 | Cym Trendy 41 St | Cymbl |
| 7154 | Cym Trendy 42 Mn | Cymbl |
| 7155 | Cym Trendy 43 Mn | Cymbl |
| 7156 | Cym Trendy 44 Mn | Cymbl |
| 7157 | Cym Trendy 45 St | Cymbl |
| 7158 | Cym Trendy 46 St | Cymbl |
| 7159 | Cym Trendy 47 St | Cymbl |
| 7160 | Cym Trendy 48 St | Cymbl |
| 7161 | Cym Trendy 49 St | Cymbl |
| 7162 | Cym Trendy 50 St | Cymbl |
| 7163 | Cym Trendy 51 St | Cymbl |
| 7164 | Cym Trendy 52 St | Cymbl |
| 7165 | Cym Trendy 53 St | Cymbl |
| 7166 | Cym Trendy 54 St | Cymbl |
| 7167 | Cym Trendy 55 St | Cymbl |
| 7168 | Cym Trendy 56 St | Cymbl |
| 7169 | Cym Trendy 57 Mn | Cymbl |
| 7170 | Cym Trendy 58 Mn | Cymbl |
| 7171 | Cym Trendy 59 St | Cymbl |
| 7172 | Cym Trendy 60 St | Cymbl |
| 7173 | Cym Trendy 61 Mn | Cymbl |
| 7174 | Cym Trendy 62 St | Cymbl |
| 7175 | Cym Trendy 63 St | Cymbl |
| 7176 | Cym Trendy 64 St | Cymbl |
| 7177 | Cym Trendy 65 St | Cymbl |
| 7178 | Cym Trendy 66 St | Cymbl |
| 7179 | Cym Trendy 67 St | Cymbl |
| 7180 | Cym Trendy 68 St | Cymbl |
| 7181 | Clap Trendy 1 St | PC |
| 7182 | Clap Trendy 2 St | PC |
| 7183 | Clap Trendy 3 St | PC |
| 7184 | Clap Trendy 4 St | PC |
| 7185 | Clap Trendy 5 St | PC |
| 7186 | Clap Trendy 6 St | PC |
| 7187 | Clap Trendy 7 St | PC |
| 7188 | Clap Trendy 8 St | PC |
| 7189 | Clap Trendy 9 Mn | PC |
| 7190 | Clap Trendy 10 St | PC |
| 7191 | Clap Trendy 11 St | PC |
| 7192 | Clap Trendy 12 Mn | PC |
| 7193 | Clap Trendy 13 Mn | PC |
| 7194 | Clap Trendy 14 St | PC |
| 7195 | Clap Trendy 15 Mn | PC |
| 7196 | Clap Trendy 16 St | PC |
| 7197 | Clap Trendy 17 St | PC |
| 7198 | Clap Trendy 18 Mn | PC |
| 7199 | Clap Trendy 19 St | PC |
| 7200 | Clap Trendy 20 St | PC |
| 7201 | Clap Trendy 21 St | PC |
| 7202 | Clap Trendy 22 Mn | PC |
| 7203 | Clap Trendy 23 St | PC |
| 7204 | Clap Trendy 24 St | PC |
| 7205 | Clap Trendy 25 St | PC |
| 7206 | Clap Trendy 26 Mn | PC |
| 7207 | Clap Trendy 27 St | PC |
| 7208 | Clap Trendy 28 St | PC |
| 7209 | Clap Trendy 29 Mn | PC |
| 7210 | Clap Trendy 30 St | PC |
| 7211 | Clap Trendy 31 St | PC |
| 7212 | Clap Trendy 32 St | PC |
| 7213 | Clap Trendy 33 St | PC |
| 7214 | Clap Trendy 34 St | PC |
| 7215 | Clap Trendy 35 St | PC |
| 7216 | Clap Trendy 36 St | PC |
| 7217 | Clap Trendy 37 St | PC |
| 7218 | Clap Trendy 38 St | PC |
| 7219 | Clap Trendy 39 St | PC |
| 7220 | Clap Trendy 40 St | PC |
| 7221 | Clap Trendy 41 St | PC |
| 7222 | Clap Trendy 42 Mn | PC |
| 7223 | Clap Trendy 43 St | PC |
| 7224 | Clap Trendy 44 St | PC |
| 7225 | Clap Trendy 45 St | PC |
| 7226 | Clap Trendy 46 St | PC |
| 7227 | Clap Trendy 47 St | PC |
| 7228 | Snap Trendy 1 St | PC |
| 7229 | Snap Trendy 2 St | PC |
| 7230 | Snap Trendy 3 St | PC |
| 7231 | Snap Trendy 4 St | PC |
| 7232 | Snap Trendy 5 St | PC |
| 7233 | Snap Trendy 6 St | PC |
| 7234 | Snap Trendy 7 St | PC |
| 7235 | Snap Trendy 8 St | PC |
| 7236 | Snap Trendy 9 St | PC |
| 7237 | Snap Trendy 10 St | PC |
| 7238 | Snap Trendy 11 St | PC |
| 7239 | Snap Trendy 12 St | PC |
| 7240 | Snap Trendy 13 St | PC |
| 7241 | Snap Trendy 14 St | PC |
| 7242 | Snap Trendy 15 St | PC |
| 7243 | Snap Trendy 16 St | PC |
| 7244 | Snap Trendy 17 St | PC |
| 7245 | Snap Trendy 18 St | PC |
| 7246 | Snap Trendy 19 St | PC |
| 7247 | Snap Trendy 20 St | PC |
| 7248 | Snap Trendy 21 St | PC |
| 7249 | PC Trendy 1 St | PC |
| 7250 | PC Trendy 2 St | PC |
| 7251 | PC Trendy 3 St | PC |
| 7252 | PC Trendy 4 Mn | PC |
| 7253 | PC Trendy 5 St | PC |
| 7254 | PC Trendy 6 Mn | PC |
| 7255 | PC Trendy 7 St | PC |
| 7256 | PC Trendy 8 St | PC |
| 7257 | PC Trendy 9 Mn | PC |
| 7258 | PC Trendy 10 St | PC |
| 7259 | PC Trendy 11 St | PC |
| 7260 | PC Trendy 12 St | PC |
| 7261 | PC Trendy 13 St | PC |
| 7262 | PC Trendy 14 St | PC |
| 7263 | PC Trendy 15 St | PC |
| 7264 | PC Trendy 16 St | PC |
| 7265 | PC Trendy 17 St | PC |
| 7266 | PC Trendy 18 Mn | PC |
| 7267 | PC Trendy 19 St | PC |
| 7268 | PC Trendy 20 Mn | PC |
| 7269 | PC Trendy 21 St | PC |
| 7270 | PC Trendy 22 St | PC |
| 7271 | PC Trendy 23 St | PC |
| 7272 | PC Trendy 24 St | PC |
| 7273 | PC Trendy 25 Mn | PC |
| 7274 | PC Trendy 26 St | PC |
| 7275 | PC Trendy 27 St | PC |
| 7276 | PC Trendy 28 St | PC |
| 7277 | PC Trendy 29 St | PC |
| 7278 | PC Trendy 30 St | PC |
| 7279 | PC Trendy 31 St | PC |
| 7280 | PC Trendy 32 St | PC |
| 7281 | PC Trendy 33 St | PC |
| 7282 | PC Trendy 34 St | PC |
| 7283 | PC Trendy 35 Mn | PC |
| 7284 | PC Trendy 36 St | PC |
| 7285 | PC Trendy 37 St | PC |
| 7286 | PC Trendy 38 St | PC |
| 7287 | PC Trendy 39 St | PC |
| 7288 | PC Trendy 40 St | PC |
| 7289 | PC Trendy 41 St | PC |
| 7290 | PC Trendy 42 St | PC |
| 7291 | PC Trendy 43 St | PC |
| 7292 | PC Trendy 44 St | PC |
| 7293 | PC Trendy 45 St | PC |
| 7294 | PC Trendy 46 St | PC |
| 7295 | PC Trendy 47 St | PC |
| 7296 | PC Trendy 48 St | PC |
| 7297 | PC Trendy 49 Mn | PC |
| 7298 | PC Trendy 50 St | PC |
| 7299 | PC Trendy 51 St | PC |
| 7300 | PC Trendy 52 St | PC |
| 7301 | PC Trendy 53 St | PC |
| 7302 | PC Trendy 54 Mn | PC |
| 7303 | PC Trendy 55 St | PC |
| 7304 | PC Trendy 56 St | PC |
| 7305 | PC Trendy 57 St | PC |
| 7306 | PC Trendy 58 St | PC |
| 7307 | PC Trendy 59 Mn | PC |
| 7308 | PC Trendy 60 St | PC |
| 7309 | PC Trendy 61 St | PC |
| 7310 | PC Trendy 62 St | PC |
| 7311 | PC Trendy 63 St | PC |
| 7312 | PC Trendy 64 St | PC |
| 7313 | PC Trendy 65 Mn | PC |
| 7314 | PC Trendy 66 St | PC |
| 7315 | PC Trendy 67 St | PC |
| 7316 | PC Trendy 68 St | PC |
| 7317 | PC Trendy 69 St | PC |
| 7318 | PC Trendy 70 Mn | PC |
| 7319 | PC Trendy 71 St | PC |
| 7320 | PC Trendy 72 St | PC |
| 7321 | PC Trendy 73 St | PC |
| 7322 | PC Trendy 74 Mn | PC |
| 7323 | PC Trendy 75 St | PC |
| 7324 | PC Trendy 76 St | PC |
| 7325 | PC Trendy 77 St | PC |
| 7326 | PC Trendy 78 St | PC |
| 7327 | PC Trendy 79 St | PC |
| 7328 | PC Trendy 80 Mn | PC |
| 7329 | PC Trendy 81 St | PC |
| 7330 | PC Trendy 82 St | PC |
| 7331 | PC Trendy 83 Mn | PC |
| 7332 | PC Trendy 84 St | PC |
| 7333 | PC Trendy 85 St | PC |
| 7334 | PC Trendy 86 St | PC |
| 7335 | PC Trendy 87 St | PC |
| 7336 | PC Trendy 88 St | PC |
| 7337 | PC Trendy 89 Mn | PC |
| 7338 | PC Trendy 90 St | PC |
| 7339 | PC Trendy 91 St | PC |
| 7340 | PC Trendy 92 St | PC |
| 7341 | PC Trendy 93 Mn | PC |
| 7342 | PC Trendy 94 St | PC |
| 7343 | PC Trendy 95 St | PC |
| 7344 | PC Trendy 96 St | PC |
| 7345 | PC Trendy 97 St | PC |
| 7346 | PC Trendy 98 St | PC |
| 7347 | PC Trendy 99 St | PC |
| 7348 | PC Trendy 100 St | PC |
| 7349 | PC Trendy 101 St | PC |
| 7350 | PC Trendy 102 St | PC |
| 7351 | PC Trendy 103 Mn | PC |
| 7352 | PC Trendy 104 St | PC |
| 7353 | PC Trendy 105 Mn | PC |
| 7354 | PC Trendy 106 St | PC |
| 7355 | PC Trendy 107 St | PC |
| 7356 | PC Trendy 108 St | PC |
| 7357 | PC Trendy 109 St | PC |
| 7358 | PC Trendy 110 Mn | PC |
| 7359 | PC Trendy 111 Mn | PC |
| 7360 | PC Trendy 112 St | PC |
| 7361 | PC Trendy 113 St | PC |
| 7362 | PC Trendy 114 St | PC |
| 7363 | PC Trendy 115 Mn | PC |
| 7364 | PC Trendy 116 Mn | PC |
| 7365 | PC Trendy 117 St | PC |
| 7366 | PC Trendy 118 St | PC |
| 7367 | PC Trendy 119 St | PC |
| 7368 | PC Trendy 120 St | PC |
| 7369 | PC Trendy 121 St | PC |
| 7370 | PC Trendy 122 St | PC |
| 7371 | PC Trendy 123 St | PC |
| 7372 | PC Trendy 124 Mn | PC |
| 7373 | PC Trendy 125 St | PC |
| 7374 | PC Trendy 126 St | PC |
| 7375 | PC Trendy 127 St | PC |
| 7376 | PC Trendy 128 St | PC |
| 7377 | PC Trendy 129 St | PC |
| 7378 | PC Trendy 130 St | PC |
| 7379 | PC Trendy 131 St | PC |
| 7380 | PC Trendy 132 St | PC |
| 7381 | PC Trendy 133 St | PC |
| 7382 | PC Trendy 134 St | PC |
| 7383 | PC Trendy 135 St | PC |
| 7384 | PC Trendy 136 St | PC |
| 7385 | PC Trendy 137 St | PC |
| 7386 | PC Trendy 138 St | PC |
| 7387 | PC Trendy 139 St | PC |
| 7388 | PC Trendy 140 St | PC |
| 7389 | PC Trendy 141 St | PC |
| 7390 | PC Trendy 142 St | PC |
| 7391 | PC Trendy 143 St | PC |
| 7392 | PC Trendy 144 St | PC |
| 7393 | PC Trendy 145 St | PC |
| 7394 | PC Trendy 146 St | PC |
| 7395 | PC Trendy 147 Mn | PC |
| 7396 | PC Trendy 148 St | PC |
| 7397 | PC Trendy 149 St | PC |
| 7398 | PC Trendy 150 St | PC |
| 7399 | PC Trendy 151 St | PC |
| 7400 | PC Trendy 152 St | PC |
| 7401 | PC Trendy 153 St | PC |
| 7402 | PC Trendy 154 St | PC |
| 7403 | PC Trendy 155 St | PC |
| 7404 | PC Trendy 156 St | PC |
| 7405 | PC Trendy 157 St | PC |
| 7406 | PC Trendy 158 Mn | PC |
| 7407 | PC Trendy 159 Mn | PC |
| 7408 | PC Trendy 160 St | PC |
| 7409 | PC Trendy 161 Mn | PC |
| 7410 | PC Trendy 162 St | PC |
| 7411 | PC Trendy 163 St | PC |
| 7412 | PC Trendy 164 Mn | PC |
| 7413 | PC Trendy 165 St | PC |
| 7414 | PC Trendy 166 St | PC |
| 7415 | PC Trendy 167 Mn | PC |
| 7416 | PC Trendy 168 St | PC |
| 7417 | PC Trendy 169 St | PC |
| 7418 | PC Trendy 170 St | PC |
| 7419 | PC Trendy 171 St | PC |
| 7420 | PC Trendy 172 St | PC |
| 7421 | PC Trendy 173 St | PC |
| 7422 | PC Trendy 174 St | PC |
| 7423 | PC Trendy 175 St | PC |
| 7424 | PC Trendy 176 St | PC |
| 7425 | PC Trendy 177 St | PC |
| 7426 | PC Trendy 178 St | PC |
| 7427 | PC Trendy 179 St | PC |
| 7428 | PC Trendy 180 St | PC |
| 7429 | PC Trendy 181 St | PC |
| 7430 | PC Trendy 182 St | PC |
| 7431 | PC Trendy 183 Mn | PC |
| 7432 | PC Trendy 184 St | PC |
| 7433 | PC Trendy 185 St | PC |
| 7434 | PC Trendy 186 St | PC |
| 7435 | PC Trendy 187 St | PC |
| 7436 | PC Trendy 188 St | PC |
| 7437 | PC Trendy 189 St | PC |
| 7438 | PC Trendy 190 St | PC |
| 7439 | PC Trendy 191 St | PC |
| 7440 | PC Trendy 192 St | PC |
| 7441 | PC Trendy 193 St | PC |
| 7442 | PC Trendy 194 St | PC |
| 7443 | PC Trendy 195 St | PC |
| 7444 | PC Trendy 196 St | PC |
| 7445 | PC Trendy 197 St | PC |
| 7446 | PC Trendy 198 St | PC |
| 7447 | PC Trendy 199 Mn | PC |

### Ethnc (88 registros extraídos)

| No. | Waveform Name | Subcategory |
|---:|---|---|
| 579 | SctAcc Mussete | Blown |
| 580 | SctAcc Mussete KeyOff | Blown |
| 582 | SctAcc 1 KeyOff | Blown |
| 584 | SctAcc Bass Splt | Blown |
| 585 | SctAcc Bass Splt KeyOff | Blown |
| 586 | Acc Key On RH A | Blown |
| 587 | Acc Key On RH B | Blown |
| 588 | Acc KeyOff RH | Blown |
| 589 | Acc Key On Chords A | Blown |
| 590 | Acc Key On Chords B | Blown |
| 591 | Acc KeyOff Chords | Blown |
| 592 | Acc Key On Bass A | Blown |
| 593 | Acc Key On Bass B | Blown |
| 594 | Acc KeyOff Bass | Blown |
| 822 | Sitar1 | Pluk |
| 823 | Sitar2 Soft | Pluk |
| 824 | Sitar2 Soft+ | Pluk |
| 825 | Sitar2 Soft- | Pluk |
| 826 | Sitar2 Med | Pluk |
| 827 | Sitar2 Med+ | Pluk |
| 828 | Sitar2 Med- | Pluk |
| 829 | Sitar2 Hard | Pluk |
| 830 | Sitar2 Hard+ | Pluk |
| 831 | Sitar2 Hard- | Pluk |
| 832 | Sitar Waves1 | Pluk |
| 833 | Sitar Waves2 | Pluk |
| 834 | Sitar Waves3 | Pluk |
| 835 | Sitar Waves4 | Pluk |
| 836 | Sitar Waves5 | Pluk |
| 837 | Sitar Waves6 | Pluk |
| 838 | Tambura | Pluk |
| 839 | Tambura Waves1 | Pluk |
| 840 | Tambura Waves2 | Pluk |
| 841 | Tambura Waves3 | Pluk |
| 842 | Santur | Pluk |
| 843 | Ud | Pluk |
| 844 | Kanun | Pluk |
| 845 | Baglama | Pluk |
| 846 | Bouzouki | Pluk |
| 847 | Shamisen | Pluk |
| 848 | Koto | Pluk |
| 1007 | Celtic Violin mf | Bowed |
| 1008 | Celtic Violin mf Offset | Bowed |
| 1009 | Celtic Violin f | Bowed |
| 1010 | Celtic Violin f Offset | Bowed |
| 1011 | Celtic Violin Sw | Bowed |
| 1012 | Celtic Violin Sw Offset | Bowed |
| 1013 | Keman | Bowed |
| 1014 | Keman Offset | Bowed |
| 1286 | CelticHarp p | Pluk |
| 1287 | CelticHarp mf | Pluk |
| 1288 | CelticHarp f | Pluk |
| 1289 | CelticHarp NoteOff | Pluk |
| 1290 | CelticHarp Gliss1 | Pluk |
| 1291 | CelticHarp Gliss2 | Pluk |
| 1963 | Pan Flute | Blown |
| 1964 | Pan Flute- | Blown |
| 1965 | Irish Pipe | Blown |
| 1966 | Irish Pipe Offset | Blown |
| 1967 | LowWhistle Soft Vb | Blown |
| 1968 | LowWhistle Soft Vb Offset | Blown |
| 1969 | LowWhistle Hard Vb | Blown |
| 1970 | LowWhistle Hard Vb Offset | Blown |
| 1971 | LowWhistle Soft | Blown |
| 1972 | LowWhistle Soft Offset | Blown |
| 1973 | LowWhistle Hard | Blown |
| 1974 | LowWhistle Hard Offset | Blown |
| 1975 | LowWhistle Mordent | Blown |
| 1976 | LowWhistle Grace | Blown |
| 1977 | LowWhistle KeyNoise | Blown |
| 1978 | LowWhitsle KeyOff | Blown |
| 1979 | HighWhistle Soft | Blown |
| 1980 | HighWhistle Soft Offset | Blown |
| 1981 | HighWhistle Hard | Blown |
| 1982 | HighWhistle Hard Offset | Blown |
| 1983 | HighWhistle OctDispl | Blown |
| 1984 | HighWhistle KeyNoise | Blown |
| 1985 | Shakuhachi | Blown |
| 1986 | Shakuhachi Offset | Blown |
| 1996 | Didgeridoo Combi1 | Blown |
| 1997 | Didgeridoo Combi2 | Blown |
| 1998 | Sho | Blown |
| 1999 | Shanai | Blown |
| 2000 | Shanai Offset | Blown |
| 2001 | Ney | Blown |
| 2002 | Ney Offset | Blown |
| 2003 | Kaval | Blown |
| 2004 | Kaval Offset | Blown |

### Guitr (201 registros extraídos)

| No. | Waveform Name | Subcategory |
|---:|---|---|
| 595 | Nylon1 Open Soft St | A.Gtr |
| 596 | Nylon1 Open Soft L | A.Gtr |
| 597 | Nylon1 Open Soft R | A.Gtr |
| 598 | Nylon1 Open Med St | A.Gtr |
| 599 | Nylon1 Open Med L | A.Gtr |
| 600 | Nylon1 Open Med R | A.Gtr |
| 601 | Nylon1 Open Hard St | A.Gtr |
| 602 | Nylon1 Open Hard L | A.Gtr |
| 603 | Nylon1 Open Hard R | A.Gtr |
| 604 | Nylon1 Open Sw St | A.Gtr |
| 605 | Nylon1 Open Sw L | A.Gtr |
| 606 | Nylon1 Open Sw R | A.Gtr |
| 607 | Nylon1 Open Sw Kb St | A.Gtr |
| 608 | Nylon1 Open Sw Kb L | A.Gtr |
| 609 | Nylon1 Open Sw Kb R | A.Gtr |
| 610 | Nylon1 Dead Notes St | A.Gtr |
| 611 | Nylon1 Dead Notes L | A.Gtr |
| 612 | Nylon1 Dead Notes R | A.Gtr |
| 613 | Nylon1 Mute St | A.Gtr |
| 614 | Nylon1 Mute L | A.Gtr |
| 615 | Nylon1 Mute R | A.Gtr |
| 616 | Nylon1 Hammer On St | A.Gtr |
| 617 | Nylon1 Hammer On L | A.Gtr |
| 618 | Nylon1 Hammer On R | A.Gtr |
| 619 | Nylon1 Slide St | A.Gtr |
| 620 | Nylon1 Slide L | A.Gtr |
| 621 | Nylon1 Slide R | A.Gtr |
| 622 | Nylon1 Harmonics St | A.Gtr |
| 623 | Nylon1 Harmonics L | A.Gtr |
| 624 | Nylon1 Harmonics R | A.Gtr |
| 628 | Nylon2 Open Soft | A.Gtr |
| 629 | Nylon2 Open Medium | A.Gtr |
| 630 | Nylon2 Open Hard | A.Gtr |
| 631 | Nylon2 Open Sw | A.Gtr |
| 632 | Nylon2 Dead Notes | A.Gtr |
| 633 | Nylon2 Hammer On | A.Gtr |
| 634 | Nylon2 Slide | A.Gtr |
| 635 | Nylon2 Harmonics | A.Gtr |
| 637 | Flamenco Finger p | A.Gtr |
| 638 | Flamenco Finger mp | A.Gtr |
| 639 | Flamenco Finger mf | A.Gtr |
| 640 | Flamenco Finger f | A.Gtr |
| 641 | Flamenco Finger Sw | A.Gtr |
| 642 | Flamenco Slide Up | A.Gtr |
| 643 | Flamenco Slide Down | A.Gtr |
| 644 | Flamenco Damp KeyOff | A.Gtr |
| 648 | Steel1 Open Soft St | A.Gtr |
| 649 | Steel1 Open Soft L | A.Gtr |
| 650 | Steel1 Open Soft R | A.Gtr |
| 651 | Steel1 Open Med St | A.Gtr |
| 652 | Steel1 Open Med L | A.Gtr |
| 653 | Steel1 Open Med R | A.Gtr |
| 654 | Steel1 Open Hard St | A.Gtr |
| 655 | Steel1 Open Hard L | A.Gtr |
| 656 | Steel1 Open Hard R | A.Gtr |
| 657 | Steel1 Open Sw St | A.Gtr |
| 658 | Steel1 Open Sw L | A.Gtr |
| 659 | Steel1 Open Sw R | A.Gtr |
| 660 | Steel1 Open Sw Kb St | A.Gtr |
| 661 | Steel1 Open Sw Kb L | A.Gtr |
| 662 | Steel1 Open Sw Kb R | A.Gtr |
| 663 | Steel1 Hammer On St | A.Gtr |
| 664 | Steel1 Hammer On L | A.Gtr |
| 665 | Steel1 Hammer On R | A.Gtr |
| 666 | Steel1 Slide St | A.Gtr |
| 667 | Steel1 Slide L | A.Gtr |
| 668 | Steel1 Slide R | A.Gtr |
| 669 | Steel1 Harmonics St | A.Gtr |
| 670 | Steel1 Harmonics L | A.Gtr |
| 671 | Steel1 Harmonics R | A.Gtr |
| 672 | Steel1 Mute St | A.Gtr |
| 673 | Steel1 Mute L | A.Gtr |
| 674 | Steel1 Mute R | A.Gtr |
| 675 | Steel1 Dead Notes St | A.Gtr |
| 676 | Steel1 Dead Notes L | A.Gtr |
| 677 | Steel1 Dead Notes R | A.Gtr |
| 681 | Steel2 Open p | A.Gtr |
| 682 | Steel2 Open mp | A.Gtr |
| 683 | Steel2 Open mf | A.Gtr |
| 684 | Steel2 Open f | A.Gtr |
| 685 | Steel2 Open Sw | A.Gtr |
| 686 | Steel2 Slide mp | A.Gtr |
| 687 | Steel2 Slide mf | A.Gtr |
| 688 | Steel2 Slide Sw | A.Gtr |
| 689 | Steel2 Harmonics mp | A.Gtr |
| 690 | Steel2 Harmonics mf | A.Gtr |
| 691 | Steel2 Harmonics Sw | A.Gtr |
| 692 | Steel2 Mute mp | A.Gtr |
| 693 | Steel2 Mute mf | A.Gtr |
| 694 | Steel2 Mute Sw | A.Gtr |
| 695 | Steel2 Dead p | A.Gtr |
| 696 | Steel2 Dead mp | A.Gtr |
| 697 | Steel2 Dead mf | A.Gtr |
| 698 | Steel2 Dead f | A.Gtr |
| 699 | Steel2 Dead Sw | A.Gtr |
| 701 | Steel3 Pick Open p | A.Gtr |
| 702 | Steel3 Pick Open mf | A.Gtr |
| 703 | Steel3 Pick Open f | A.Gtr |
| 704 | Steel3 Pick Open Sw | A.Gtr |
| 705 | Steel3 Pick Slides | A.Gtr |
| 706 | Steel3 Hammer | A.Gtr |
| 707 | Steel3 Pick Harmnics | A.Gtr |
| 708 | Steel3 Pick Mute Soft | A.Gtr |
| 709 | Steel3 Pick Mute Hard | A.Gtr |
| 710 | Steel3 Pick Dead p | A.Gtr |
| 711 | Steel3 Pick Dead f | A.Gtr |
| 713 | Steel3 Finger Open p | A.Gtr |
| 714 | Steel3 Finger Open mf | A.Gtr |
| 715 | Steel3 Finger Open f | A.Gtr |
| 716 | Steel3 Finger Slp Soft | A.Gtr |
| 717 | Steel3 Finger Slp Hard | A.Gtr |
| 719 | Steel3 Finger Hrmncs | A.Gtr |
| 720 | Steel3 Finger Dead p | A.Gtr |
| 721 | Steel3 Finger Dead f | A.Gtr |
| 722 | Steel3 Finger FX | A.Gtr |
| 723 | High Strings Soft St | A.Gtr |
| 724 | High Strings Soft L | A.Gtr |
| 725 | High Strings Soft R | A.Gtr |
| 726 | High Strings Hard St | A.Gtr |
| 727 | High Strings Hard L | A.Gtr |
| 728 | High Strings Hard R | A.Gtr |
| 733 | Clean Open Med | E.Cln |
| 734 | Clean Open Hard | E.Cln |
| 735 | Clean Open Sw | E.Cln |
| 736 | Clean Open Sw Kb | E.Cln |
| 737 | Clean Hammer On | E.Cln |
| 738 | Clean Slap | E.Cln |
| 739 | Clean Slide | E.Cln |
| 740 | Clean Harmonics | E.Cln |
| 741 | Clean Mute | E.Cln |
| 742 | Clean Dead | E.Cln |
| 744 | 60s Clean Open Soft | E.Cln |
| 745 | 60s Clean Open Med | E.Cln |
| 746 | 60s Clean Open Hard | E.Cln |
| 747 | 60s Clean Open Sw | E.Cln |
| 748 | 60s Clean Open Sw Kb | E.Cln |
| 749 | 60s Clean Open Sw2 | E.Cln |
| 750 | 60s Clean Dead | E.Cln |
| 751 | 60s Clean Mute | E.Cln |
| 752 | 60s Clean Hammer On | E.Cln |
| 753 | 60s Clean Slide | E.Cln |
| 754 | 60s Clean Harmonics | E.Cln |
| 756 | 60s Clean Slap | E.Cln |
| 757 | 1Coil Open Sw | E.Cln |
| 758 | 1Coil Open Soft | E.Cln |
| 759 | 1Coil Open Med | E.Cln |
| 760 | 1Coil Open Hard | E.Cln |
| 761 | 1Coil Dead | E.Cln |
| 762 | 1Coil Mute | E.Cln |
| 763 | 1Coil Hammer On | E.Cln |
| 764 | 1Coil Slide | E.Cln |
| 765 | 1Coil Harmonics | E.Cln |
| 767 | Jazz Guitar | E.Cln |
| 768 | Jazz Open Soft | E.Cln |
| 769 | Jazz Open Med | E.Cln |
| 770 | Jazz Open Hard | E.Cln |
| 771 | Jazz Open Sw | E.Cln |
| 772 | Jazz Dead Med | E.Cln |
| 773 | Jazz Dead Hard | E.Cln |
| 774 | Jazz Hammer On | E.Cln |
| 775 | Jazz Slide | E.Cln |
| 776 | Jazz Harmonics | E.Cln |
| 778 | Vintage Amp1 | E.Cln |
| 779 | Vintage Amp2 | E.Cln |
| 780 | Neck Pickup | E.Cln |
| 781 | TC Cln Pick Open pp | E.Cln |
| 782 | TC Cln Pick Open mf | E.Cln |
| 783 | TC Cln Pick Open ff | E.Cln |
| 784 | TC Cln Pick Open Sw | E.Cln |
| 785 | TC Cln Pick Slide f | E.Cln |
| 786 | TC Cln Pick Mute mp | E.Cln |
| 787 | TC Cln Pick Mute mf | E.Cln |
| 788 | TC Cln Pick Mute Sw | E.Cln |
| 789 | TC Cln Pick Dead mp | E.Cln |
| 790 | TC Cln Pick Dead mf | E.Cln |
| 791 | TC Cln Pick Dead Sw | E.Cln |
| 792 | TC Cln Fing p | E.Cln |
| 793 | TC Cln Fing mf | E.Cln |
| 794 | TC Cln Fing f | E.Cln |
| 795 | TC Cln Fing Sw | E.Cln |
| 796 | TC Cln Fing Slap Amp | E.Cln |
| 797 | TC Cln Fing Slap Lin | E.Cln |
| 798 | TC Cln Fing Slides | E.Cln |
| 799 | TC Cln Fing Dead mp | E.Cln |
| 800 | TC Cln Fing Dead mf | E.Cln |
| 801 | TC Cln Fing Dead Sw | E.Cln |
| 802 | Distortion Open | E.Dst |
| 803 | Distortion Harmonics | E.Dst |
| 804 | Distortion Mute | E.Dst |
| 805 | Overdrive Open | E.Dst |
| 806 | Overdrive Mute | E.Dst |
| 809 | Feedback | E.Dst |
| 810 | Power Chord St | E.Dst |
| 811 | Power Chord Mn | E.Dst |
| 815 | Banjo1 | A.Gtr |
| 816 | Banjo2 Med | A.Gtr |
| 817 | Banjo2 Med+ | A.Gtr |
| 818 | Banjo2 Med- | A.Gtr |
| 819 | Banjo2 Hard | A.Gtr |
| 820 | Banjo2 Hard+ | A.Gtr |
| 821 | Banjo2 Hard- | A.Gtr |

### Keys (259 registros extraídos)

| No. | Waveform Name | Subcategory |
|---:|---|---|
| 213 | CP80-2 Body | Other |
| 214 | CP80-2 Attack mp | Other |
| 215 | CP80-2 Attack mf | Other |
| 216 | CP80-2 Attack f | Other |
| 217 | CP80-2 Attack ff | Other |
| 218 | CP80-2 KeyOff | Other |
| 219 | CP80 p | Other |
| 220 | CP80 mp | Other |
| 221 | CP80 mf | Other |
| 222 | CP80 f | Other |
| 223 | CP80 ff | Other |
| 224 | CP80 5Sw | Other |
| 225 | CP80 4Sw Soft | Other |
| 226 | CP80 4Sw Hard | Other |
| 227 | CP80 3Sw | Other |
| 228 | CP80 KeyOff p | Other |
| 229 | CP80 KeyOff mf | Other |
| 230 | CP80 KeyOff f | Other |
| 231 | CP80 KeyOff 3Sw | Other |
| 232 | CP80 KeyOff 2Sw | Other |
| 233 | CP70 | Other |
| 234 | CP70+ | Other |
| 235 | CP70- | Other |
| 236 | 67Rd v01 | Rd |
| 237 | 67Rd v02 | Rd |
| 238 | 67Rd v03 | Rd |
| 239 | 67Rd v04 | Rd |
| 240 | 67Rd v05 | Rd |
| 241 | 67Rd v06 | Rd |
| 242 | 67Rd v07 | Rd |
| 243 | 67Rd v08 | Rd |
| 244 | 67Rd v09 | Rd |
| 245 | 67Rd KeyOff | Rd |
| 246 | 67Rd Pedal On | Rd |
| 247 | 67Rd Pedal Off | Rd |
| 248 | 73Rd Studio v01 Body | Rd |
| 249 | 73Rd Studio v01 Atk | Rd |
| 250 | 73Rd Studio v02 | Rd |
| 251 | 73Rd Studio v03 | Rd |
| 252 | 73Rd Studio v04 | Rd |
| 253 | 73Rd Studio v05 | Rd |
| 254 | 73Rd Studio v06 | Rd |
| 255 | 73Rd Studio v07 | Rd |
| 256 | 73Rd Studio v08 | Rd |
| 257 | 73Rd Studio KeyOff | Rd |
| 258 | 74Rd Stage v01 | Rd |
| 259 | 74Rd Stage v02 | Rd |
| 260 | 74Rd Stage v03 | Rd |
| 261 | 74Rd Stage v04 | Rd |
| 262 | 74Rd Stage v05 | Rd |
| 263 | 74Rd Stage v06 | Rd |
| 264 | 74Rd Stage v07 | Rd |
| 265 | 74Rd Stage v08 | Rd |
| 266 | 74Rd Stage v09 | Rd |
| 267 | 74Rd Stage v10 | Rd |
| 268 | 74Rd Stage KeyOff | Rd |
| 269 | 78Rd Studio v01 Body | Rd |
| 270 | 78Rd Studio v01 Atk | Rd |
| 271 | 78Rd Studio v02 | Rd |
| 272 | 78Rd Studio v03 | Rd |
| 273 | 78Rd Studio v04 | Rd |
| 274 | 78Rd Studio v05 | Rd |
| 275 | 78Rd Studio v06 | Rd |
| 276 | 78Rd Studio v07 | Rd |
| 277 | 78Rd Studio v08 | Rd |
| 278 | 78Rd Studio v09 | Rd |
| 279 | 78Rd Studio v10 | Rd |
| 280 | 78Rd Studio KeyOff | Rd |
| 281 | EP1 Sw | Rd |
| 282 | EP1 Soft | Rd |
| 283 | EP1 Soft+ | Rd |
| 284 | EP1 Soft- | Rd |
| 285 | EP1 Med | Rd |
| 286 | EP1 Med+ | Rd |
| 287 | EP1 Med- | Rd |
| 288 | EP1 Hard | Rd |
| 289 | EP1 Hard+ | Rd |
| 290 | EP1 Hard- | Rd |
| 291 | EP2 Sw | Rd |
| 292 | EP2 Soft1 | Rd |
| 293 | EP2 Soft1+ | Rd |
| 294 | EP2 Soft1- | Rd |
| 295 | EP2 Soft2 | Rd |
| 296 | EP2 Soft2+ | Rd |
| 297 | EP2 Soft2- | Rd |
| 298 | EP2 Hard1 | Rd |
| 299 | EP2 Hard1+ | Rd |
| 300 | EP2 Hard1- | Rd |
| 301 | EP2 Hard2 | Rd |
| 302 | EP2 Hard2+ | Rd |
| 303 | EP2 Hard2- | Rd |
| 304 | EP3 Sw | Rd |
| 305 | EP3 Soft1 | Rd |
| 306 | EP3 Soft1+ | Rd |
| 307 | EP3 Soft1- | Rd |
| 308 | EP3 Soft2 | Rd |
| 309 | EP3 Soft2+ | Rd |
| 310 | EP3 Soft2- | Rd |
| 311 | EP3 Hard1 | Rd |
| 312 | EP3 Hard1+ | Rd |
| 313 | EP3 Hard1- | Rd |
| 314 | EP3 Hard2 | Rd |
| 315 | EP3 Hard2+ | Rd |
| 316 | EP3 Hard2- | Rd |
| 317 | EP4 p | Rd |
| 318 | EP4 mp | Rd |
| 319 | EP4 mf | Rd |
| 320 | EP4 f | Rd |
| 321 | EP4 ff | Rd |
| 322 | EP4 KeyOff | Rd |
| 323 | EP KeyOff | Rd |
| 324 | Rd Soft p | Rd |
| 325 | Rd Soft mp | Rd |
| 326 | Rd Soft mf | Rd |
| 327 | Rd Soft f | Rd |
| 328 | Rd Soft ff | Rd |
| 329 | Rd Soft KeyOff | Rd |
| 330 | Rd Hard mp | Rd |
| 331 | Rd Hard mf | Rd |
| 332 | Rd Hard f | Rd |
| 333 | Rd Hard ff | Rd |
| 334 | Rd Hard KeyOff | Rd |
| 335 | 73Rd p | Rd |
| 336 | 73Rd mp | Rd |
| 337 | 73Rd mf | Rd |
| 338 | 73Rd f | Rd |
| 339 | 73Rd ff | Rd |
| 340 | 73Rd KeyOff | Rd |
| 341 | 78Rd p | Rd |
| 342 | 78Rd mp | Rd |
| 343 | 78Rd mf | Rd |
| 344 | 78Rd f | Rd |
| 345 | 78Rd ff | Rd |
| 346 | 78Rd KeyOff | Rd |
| 347 | Rd KeyNoise p | Rd |
| 348 | Rd KeyNoise mf | Rd |
| 349 | Rd KeyNoise f | Rd |
| 350 | Rd KeyOff mf | Rd |
| 351 | Rd KeyOff f | Rd |
| 352 | Wr Warm v01 | Wr |
| 353 | Wr Warm v02 | Wr |
| 354 | Wr Warm v03 | Wr |
| 355 | Wr Warm v04 | Wr |
| 356 | Wr Warm v05 | Wr |
| 357 | Wr Warm v06 | Wr |
| 358 | Wr Warm v07 | Wr |
| 359 | Wr Warm v08 | Wr |
| 360 | Wr Warm v09 | Wr |
| 361 | Wr Warm v10 | Wr |
| 362 | Wr Warm v11 | Wr |
| 363 | Wr Warm v12 | Wr |
| 364 | Wr Warm KeyOff | Wr |
| 365 | Wr Wide v01 | Wr |
| 366 | Wr Wide v02 | Wr |
| 367 | Wr Wide v03 | Wr |
| 368 | Wr Wide v04 | Wr |
| 369 | Wr Wide v05 | Wr |
| 370 | Wr Wide v06 | Wr |
| 371 | Wr Wide v07 | Wr |
| 372 | Wr Wide v08 | Wr |
| 373 | Wr Wide v09 | Wr |
| 374 | Wr Wide v10 | Wr |
| 375 | Wr Wide KeyOff | Wr |
| 376 | Wr1 Soft | Wr |
| 377 | Wr1 Soft+ | Wr |
| 378 | Wr1 Soft- | Wr |
| 379 | Wr1 Med | Wr |
| 380 | Wr1 Med+ | Wr |
| 381 | Wr1 Med- | Wr |
| 382 | Wr1 Hard | Wr |
| 383 | Wr1 Hard+ | Wr |
| 384 | Wr1 Hard- | Wr |
| 385 | Wr1 KeyOff | Wr |
| 386 | Wr2 p | Wr |
| 387 | Wr2 mf | Wr |
| 388 | Wr2 f | Wr |
| 389 | Wr2 ff | Wr |
| 390 | Wr2 3Sw | Wr |
| 391 | Wr2 KeyOff | Wr |
| 392 | Wr2 SinLayer | Wr |
| 393 | Wr3 p | Wr |
| 394 | Wr3 mp | Wr |
| 395 | Wr3 mf | Wr |
| 396 | Wr3 f | Wr |
| 397 | Wr3 ff | Wr |
| 398 | Wr3 KeyOff | Wr |
| 399 | Wr KeyNoise p | Wr |
| 400 | Wr KeyNoise mf | Wr |
| 401 | Wr KeyNoise f | Wr |
| 402 | Wr KeyOff mf | Wr |
| 403 | Wr KeyOff f | Wr |
| 404 | DX1 | FM |
| 405 | DX2 | FM |
| 406 | DX3 | FM |
| 407 | DX4 | FM |
| 408 | DX Body Soft | FM |
| 409 | DX Body Med | FM |
| 410 | DX Body Hard | FM |
| 411 | DX Attack1 | FM |
| 412 | DX Attack2 | FM |
| 413 | DX Attack3 | FM |
| 414 | DX Attack4 | FM |
| 415 | DX Attack5 | FM |
| 416 | Clavi B pp | Clavi |
| 417 | Clavi B mp | Clavi |
| 418 | Clavi B mf | Clavi |
| 419 | Clavi B ff | Clavi |
| 420 | Clavi B KeyOff | Clavi |
| 421 | Clavi S pp | Clavi |
| 422 | Clavi S mp | Clavi |
| 423 | Clavi S mf | Clavi |
| 424 | Clavi S ff | Clavi |
| 425 | Clavi S KeyOff | Clavi |
| 426 | Clav1 | Clavi |
| 427 | Clav1+ | Clavi |
| 428 | Clav1- | Clavi |
| 429 | Clav2 | Clavi |
| 430 | Clav2+ | Clavi |
| 431 | Clav2- | Clavi |
| 432 | Clav3 | Clavi |
| 433 | Clav3+ | Clavi |
| 434 | Clav3- | Clavi |
| 435 | Clav4 Med | Clavi |
| 436 | Clav4 Med+ | Clavi |
| 437 | Clav4 Med- | Clavi |
| 438 | Clav4 Hard | Clavi |
| 439 | Clav4 Hard+ | Clavi |
| 440 | Clav4 Hard- | Clavi |
| 443 | Clav5 mp | Clavi |
| 444 | Clav5 mf | Clavi |
| 445 | Clav5 f | Clavi |
| 446 | Clav5 KeyOff | Clavi |
| 447 | Clav KeyNoise p | Clavi |
| 448 | Clav KeyNoise mf | Clavi |
| 449 | Clav KeyNoise f | Clavi |
| 450 | Clav KeyOff mf | Clavi |
| 451 | Clav KeyOff f | Clavi |
| 452 | Harpsichord1 | Other |
| 453 | Harpsichord2 St | Other |
| 454 | Harpsichord2 L | Other |
| 455 | Harpsichord2 R | Other |
| 456 | Harpsichord2 St+ | Other |
| 457 | Harpsichord2 L+ | Other |
| 458 | Harpsichord2 R+ | Other |
| 459 | Harpsichord2 St- | Other |
| 460 | Harpsichord2 L- | Other |
| 461 | Harpsichord2 R- | Other |
| 462 | Harpsichord2 KeyOff St | Other |
| 463 | Harpsichord2 KeyOff L | Other |
| 464 | Harpsichord2 KeyOff R | Other |
| 465 | Harpsichord3 St | Other |
| 466 | Harpsichord3 KeyOff St | Other |
| 467 | ToyEP p | Other |
| 468 | ToyEP f | Other |
| 469 | ToyEP KeyOff | Other |
| 470 | Celesta | Other |
| 7635 | CP80 Stage KeyOff | Other |
| 7641 | ClavD6 CA Red KOff | Clavi |
| 7647 | ClavD6 DA Red KOff | Clavi |

### M.EFX (158 registros extraídos)

| No. | Waveform Name | Subcategory |
|---:|---|---|
| 2498 | Birch St | Ambie |
| 2499 | Birch L | Ambie |
| 2500 | Birch R | Ambie |
| 2501 | Willow St | Ambie |
| 2502 | Willow L | Ambie |
| 2503 | Willow R | Ambie |
| 2504 | Anemone St | Ambie |
| 2505 | Anemone L | Ambie |
| 2506 | Anemone R | Ambie |
| 2507 | Magnitude St | Ambie |
| 2508 | Magnitude L | Ambie |
| 2509 | Magnitude R | Ambie |
| 2510 | SabreTone | Ambie |
| 2511 | Vox Bell | Ambie |
| 2512 | Mellow | Ambie |
| 2513 | BellAir | Ambie |
| 2514 | BigSyn | Ambie |
| 2515 | Trance Choir | Ambie |
| 2516 | Eery | Ambie |
| 2517 | VoxAlk | Ambie |
| 2518 | Hi-Lo | Ambie |
| 2519 | AirHose St | Ambie |
| 2520 | AirHose L | Ambie |
| 2521 | AirHose R | Ambie |
| 2522 | Space Scream | Ambie |
| 2523 | Ooh Feedback | Ambie |
| 2524 | Fairwave | Ambie |
| 2525 | Mind Bell | Ambie |
| 2526 | Sonar1 | Ambie |
| 2527 | Sonar2 | Ambie |
| 2528 | Digi Breath | Ambie |
| 2529 | Engine Room St | Ambie |
| 2530 | Engine Room L | Ambie |
| 2531 | Engine Room R | Ambie |
| 2532 | Moving Chime St | Ambie |
| 2533 | Moving Chime L | Ambie |
| 2534 | Moving Chime R | Ambie |
| 2535 | Motion Beam | Ambie |
| 2536 | Bell Spectrum St | Ambie |
| 2537 | Bell Spectrum L | Ambie |
| 2538 | Bell Spectrum R | Ambie |
| 2539 | Hybrid Pad St | Ambie |
| 2540 | Hybrid Pad L | Ambie |
| 2541 | Hybrid Pad R | Ambie |
| 2542 | Wavedance St | Ambie |
| 2543 | Wavedance L | Ambie |
| 2544 | Wavedance R | Ambie |
| 2545 | Leftpitch St | Ambie |
| 2546 | Leftpitch L | Ambie |
| 2547 | Leftpitch R | Ambie |
| 2548 | Pitchomat St | Ambie |
| 2549 | Pitchomat L | Ambie |
| 2550 | Pitchomat R | Ambie |
| 2551 | Reflecting St | Ambie |
| 2552 | Reflecting L | Ambie |
| 2553 | Reflecting R | Ambie |
| 2554 | Spectrals St | Ambie |
| 2555 | Spectrals L | Ambie |
| 2556 | Spectrals R | Ambie |
| 2557 | The Fog St | Ambie |
| 2558 | The Fog L | Ambie |
| 2559 | The Fog R | Ambie |
| 2560 | Orchestra Hit1 St | Hit |
| 2561 | Orchestra Hit1 L | Hit |
| 2562 | Orchestra Hit1 R | Hit |
| 2563 | Orchestra Hit2 St | Hit |
| 2564 | Orchestra Hit2 L | Hit |
| 2565 | Orchestra Hit2 R | Hit |
| 2566 | Orchestra Hit3 | Hit |
| 2567 | StabOrgan1 | Hit |
| 2568 | HH Hit | Hit |
| 2569 | Hit Orchestra1 | Hit |
| 2570 | Hit Brass | Hit |
| 2571 | Stab Orchestra | Hit |
| 2572 | Stab Giant | Hit |
| 2573 | Stab Hard | Hit |
| 2574 | Stab Organ2 | Hit |
| 2575 | Stab Aah | Hit |
| 2576 | Hit Uhh | Hit |
| 2577 | Hit Orchestra2 | Hit |
| 2578 | Vox Drum | Hit |
| 2579 | FX Chime | EFX |
| 2580 | Bubble | EFX |
| 2581 | Lektronica | EFX |
| 2582 | Loop145 | EFX |
| 2583 | X-Fade | EFX |
| 2584 | Resonance X-Fade | EFX |
| 2585 | Quiek | EFX |
| 2586 | Hop FX1 | EFX |
| 2587 | Hop FX2 | EFX |
| 2588 | Neo Seq Em All | EFX |
| 2589 | Neo Seq Em-1 | EFX |
| 2590 | Neo Seq Em-2 | EFX |
| 2591 | Neo Seq Em-3 | EFX |
| 2592 | Neo Seq Em-4 | EFX |
| 2593 | Neo Seq Em-5 | EFX |
| 2594 | Neo Seq Em-6 | EFX |
| 2595 | Neo Seq Em-7 | EFX |
| 2596 | Neo Seq Em-8 | EFX |
| 2597 | Whisper Seq Bb | EFX |
| 2598 | Whisper Seq Bb Offset | EFX |
| 2599 | Woody Seq St | EFX |
| 2600 | Woody Seq L | EFX |
| 2601 | Woody Seq R | EFX |
| 2602 | Neo Seq2 Em All | EFX |
| 2603 | Neo Seq2 Em-1 | EFX |
| 2604 | Neo Seq2 Em-2 | EFX |
| 2605 | Neo Seq2 Em-3 | EFX |
| 2606 | Neo Seq2 Em-4 | EFX |
| 2607 | Neo Seq2 Em-5 | EFX |
| 2608 | Neo Seq2 Em-6 | EFX |
| 2609 | Neo Seq2 Em-7 | EFX |
| 2610 | Neo Seq2 Em-8 | EFX |
| 2611 | Portamento Lead Seq | EFX |
| 2612 | Aero Seq All | EFX |
| 2613 | Aero Seq-1 | EFX |
| 2614 | Aero Seq-2 | EFX |
| 2615 | Aero Seq-3 | EFX |
| 2616 | Aero Seq-4 | EFX |
| 2617 | Aero Seq-5 | EFX |
| 2618 | Aero Seq-6 | EFX |
| 2619 | Aero Seq-7 | EFX |
| 2620 | Aero Seq-8 | EFX |
| 2621 | Aero Seq-9 | EFX |
| 2622 | Aero Seq-10 | EFX |
| 2623 | Aero Seq-11 | EFX |
| 2624 | Aero Seq-12 | EFX |
| 2625 | Aero Seq-13 | EFX |
| 2626 | Aero Seq-14 | EFX |
| 2627 | Aero Seq-15 | EFX |
| 2628 | Aero Seq-16 | EFX |
| 2629 | Epic FX Loop1 | EFX |
| 2630 | Epic FX Loop2 | EFX |
| 2631 | Epic FX Loop3 | EFX |
| 2632 | Epic FX Loop4 | EFX |
| 2633 | Epic FX Loop5 | EFX |
| 2634 | Epic FX Loop6 | EFX |
| 2635 | Epic FX Loop7 | EFX |
| 2636 | Epic FX Loop8 | EFX |
| 2637 | Electer | Other |
| 2638 | Multi Piano | Other |
| 2639 | Radio Noise | Other |
| 2640 | LFO Seq | Other |
| 2641 | Raspberry | Other |
| 2642 | Digi Heli | Other |
| 2643 | Computer St | Other |
| 2644 | Computer L | Other |
| 2645 | Computer R | Other |
| 2646 | Chatter | Other |
| 2647 | Fx Cymbals St | Other |
| 2648 | Fx Cymbals L | Other |
| 2649 | Fx Cymbals R | Other |
| 2650 | Warning Mod | Other |
| 2651 | Vocal Res | Other |
| 2652 | Hoo | Other |
| 2653 | Bell Choir | Other |
| 2654 | Bell Choir Lp | Other |
| 2655 | VibeNP | Other |

### Organ (106 registros extraídos)

| No. | Waveform Name | Subcategory |
|---:|---|---|
| 471 | Rock Chorus Vibrato | TnWhl |
| 472 | Rock Percussion | TnWhl |
| 473 | Rock2 | TnWhl |
| 474 | Rock2+ | TnWhl |
| 475 | Rock2- | TnWhl |
| 476 | Jazz wPercussion | TnWhl |
| 477 | Jazz wPercussion- | TnWhl |
| 478 | Jazz | TnWhl |
| 479 | Jazz+ | TnWhl |
| 480 | Jazz- | TnWhl |
| 481 | Full Draw | TnWhl |
| 482 | Full Draw+ | TnWhl |
| 483 | Full Draw- | TnWhl |
| 484 | Swish | TnWhl |
| 485 | Swish- | TnWhl |
| 486 | Bow | TnWhl |
| 487 | Bow Chorus Vibrato | TnWhl |
| 488 | Gospel | TnWhl |
| 489 | Soul | TnWhl |
| 490 | 1st Four Draw | TnWhl |
| 491 | Draw 16' | TnWhl |
| 492 | Draw 5 1/3' | TnWhl |
| 493 | Draw 8' | TnWhl |
| 494 | Draw 4' | TnWhl |
| 495 | Draw 2 2/3' | TnWhl |
| 496 | Draw 2' | TnWhl |
| 497 | Draw 1 3/5' | TnWhl |
| 498 | Draw 1 1/3' | TnWhl |
| 499 | Draw 1' | TnWhl |
| 500 | Draw 16' Offset | TnWhl |
| 501 | Draw 5 1/3' Offset | TnWhl |
| 502 | Draw 8' Offset | TnWhl |
| 503 | Draw 4' Offset | TnWhl |
| 504 | Draw 2 2/3' Offset | TnWhl |
| 505 | Draw 2' Offset | TnWhl |
| 506 | Draw 1 3/5' Offset | TnWhl |
| 507 | Draw 1 1/3' Offset | TnWhl |
| 508 | Draw 1' Offset | TnWhl |
| 509 | Draw 1+3 | TnWhl |
| 510 | Draw 1+3+ | TnWhl |
| 511 | Draw 1+3- | TnWhl |
| 512 | Draw 2+4 | TnWhl |
| 513 | Draw 2+4+ | TnWhl |
| 514 | Draw 2+4- | TnWhl |
| 515 | Draw Even | TnWhl |
| 516 | Draw Even+ | TnWhl |
| 517 | Draw Even- | TnWhl |
| 518 | Draw Odd | TnWhl |
| 519 | Draw Odd+ | TnWhl |
| 520 | Draw Odd- | TnWhl |
| 521 | Percussion | TnWhl |
| 522 | Percussion+ | TnWhl |
| 523 | Percussion- | TnWhl |
| 524 | Tonewheel Key Click | TnWhl |
| 525 | Tonewheel1 Fast | TnWhl |
| 526 | Tonewheel1 Slow | TnWhl |
| 527 | Tonewheel2 Fast | TnWhl |
| 528 | Tonewheel2 Slow | TnWhl |
| 529 | Tonewheel3 Fast L | TnWhl |
| 530 | Tonewheel3 Fast R | TnWhl |
| 531 | Tonewheel3 Fast St | TnWhl |
| 532 | Tonewheel3 Slow L | TnWhl |
| 533 | Tonewheel3 Slow R | TnWhl |
| 534 | Tonewheel3 Slow St | TnWhl |
| 535 | Tonewheel4 Fast | TnWhl |
| 536 | Tonewheel5 Fast | TnWhl |
| 537 | Tonewheel6 Fast | TnWhl |
| 540 | Rotor | TnWhl |
| 541 | Rotor Whistle | TnWhl |
| 542 | Rotor Grit1 | TnWhl |
| 543 | Rotor Grit2 | TnWhl |
| 544 | Compact Electronic | Other |
| 545 | Compact Electronic- | Other |
| 546 | Portable Electronic | Other |
| 547 | Portable Electronic- | Other |
| 548 | Fr All Tabs | Other |
| 549 | Fr Bright Boost | Other |
| 550 | Fr Flute | Other |
| 551 | Fr String Lo | Other |
| 552 | Fr String Hi | Other |
| 553 | Fr Trumpet | Other |
| 554 | Fr Piccolo | Other |
| 555 | Fr Pedal | Other |
| 556 | Fr KeyOff | Other |
| 557 | Vx Drawbar1-3 | Other |
| 558 | Vx DrawbarIV | Other |
| 559 | Vx KeyOff | Other |
| 560 | Pipe Organ1 St | Other |
| 561 | Pipe Organ1 L | Other |
| 562 | Pipe Organ1 R | Other |
| 563 | Pipe Organ2 | Other |
| 564 | Pipe Organ3 St | Other |
| 565 | Pipe Organ3 L | Other |
| 566 | Pipe Organ3 R | Other |
| 567 | Pipe Organ4 | Other |
| 568 | Pipe Organ5 | Other |
| 569 | Harmonium Side | Other |
| 570 | Harmonium Main | Other |
| 571 | Accordion1 | Other |
| 572 | Accordion2 | Other |
| 573 | Accordion3 | Other |
| 574 | Tango Accordion1 | Other |
| 575 | Tango Accordion2 | Other |
| 576 | Tango Accordion Bass | Other |
| 577 | Mussete Accordion | Other |
| 578 | Steirisch Accordion | Other |

### Pads (199 registros extraídos)

| No. | Waveform Name | Subcategory |
|---:|---|---|
| 2005 | Hah Choir St | Voice |
| 2006 | Hah Choir L | Voice |
| 2007 | Hah Choir R | Voice |
| 2008 | Ooh Choir St | Voice |
| 2009 | Ooh Choir L | Voice |
| 2010 | Ooh Choir R | Voice |
| 2011 | Ooh St | Voice |
| 2012 | Ooh L | Voice |
| 2013 | Ooh R | Voice |
| 2014 | Ooh St Offset | Voice |
| 2015 | Ooh L Offset | Voice |
| 2016 | Ooh R Offset | Voice |
| 2017 | Cho Breath L | Voice |
| 2018 | Cho Breath R | Voice |
| 2019 | Syn Vox | Voice |
| 2020 | Vox Noise | Voice |
| 2021 | Itopia | Voice |
| 2022 | Granu Vox | Voice |
| 2023 | Day | Voice |
| 2024 | So Long | Voice |
| 2025 | Vocal Osc | Voice |
| 2026 | Boys Choir Oh p | Voice |
| 2027 | Boys Choir Oh mf | Voice |
| 2028 | Boys Choir Ah p | Voice |
| 2029 | Boys Choir Ah mf | Voice |
| 2030 | Gospel Choir Hmm f | Voice |
| 2031 | Gospel Choir Wow f | Voice |
| 2032 | Gospel Choir Hey f | Voice |
| 2033 | M Bah Soft | Voice |
| 2034 | F Bah Soft | Voice |
| 2035 | Mix Bah Soft | Voice |
| 2036 | M Bah Loud | Voice |
| 2037 | F Bah Loud | Voice |
| 2038 | Mix Bah Loud | Voice |
| 2039 | M Hah Soft | Voice |
| 2040 | F Hah Soft | Voice |
| 2041 | Mix Hah Soft | Voice |
| 2042 | M Hah Loud | Voice |
| 2043 | F Hah Loud | Voice |
| 2044 | Mix Hah Loud | Voice |
| 2045 | M Yah Soft | Voice |
| 2046 | F Yah Soft | Voice |
| 2047 | Mix Yah Soft | Voice |
| 2048 | M Huh Soft | Voice |
| 2049 | F Huh Soft | Voice |
| 2050 | Mix Huh Soft | Voice |
| 2051 | M Huh Loud | Voice |
| 2052 | F Huh Loud | Voice |
| 2053 | Mix Huh Loud | Voice |
| 2054 | M Huh Vib Soft | Voice |
| 2055 | F Huh Vib Soft | Voice |
| 2056 | Mix Huh Vib Soft | Voice |
| 2057 | M Huh Vib Loud | Voice |
| 2058 | F Huh Vib Loud | Voice |
| 2059 | Mix Huh Vib Loud | Voice |
| 2060 | M Dooh Soft | Voice |
| 2061 | F Dooh Soft | Voice |
| 2062 | Mix Dooh Soft | Voice |
| 2063 | M Dooh Loud | Voice |
| 2064 | F Dooh Loud | Voice |
| 2065 | Mix Dooh Loud | Voice |
| 2066 | M Shoo Soft | Voice |
| 2067 | F Shoo Soft | Voice |
| 2068 | Mix Shoo Soft | Voice |
| 2069 | M Whee | Voice |
| 2070 | F Whee | Voice |
| 2071 | Mix Whee | Voice |
| 2072 | M Eeh Vib | Voice |
| 2073 | F Eeh Vib | Voice |
| 2074 | Mix Eeh Vib | Voice |
| 2075 | M Bee | Voice |
| 2076 | F Bee | Voice |
| 2077 | Mix Bee | Voice |
| 2078 | M Dah Soft | Voice |
| 2079 | F Dah Soft | Voice |
| 2080 | Mix Dah Soft | Voice |
| 2081 | M Dah Loud | Voice |
| 2082 | F Dah Loud | Voice |
| 2083 | Mix Dah Loud | Voice |
| 2084 | Vocal Breathing | Voice |
| 2085 | F Bah Soft -12 | Voice |
| 2086 | F Bah Loud -12 | Voice |
| 2087 | F Hah Soft -12 | Voice |
| 2088 | F Hah Loud -12 | Voice |
| 2089 | F Yah Soft -12 | Voice |
| 2090 | F Huh Soft -12 | Voice |
| 2091 | F Huh Loud -12 | Voice |
| 2092 | F Huh Vib Soft -12 | Voice |
| 2093 | F Huh Vib Loud -12 | Voice |
| 2094 | F Dooh Soft -12 | Voice |
| 2095 | F Dooh Loud -12 | Voice |
| 2096 | F Shoo Soft -12 | Voice |
| 2097 | F Whee -12 | Voice |
| 2098 | F Eeh Vib -12 | Voice |
| 2099 | F Bee -12 | Voice |
| 2100 | F Dah Soft -12 | Voice |
| 2101 | F Dah Loud -12 | Voice |
| 2102 | Bah Soft Split | Voice |
| 2103 | Bah Vib Loud Split | Voice |
| 2104 | Hah Soft Split | Voice |
| 2105 | Hah Loud Split | Voice |
| 2106 | Yah Soft Split | Voice |
| 2107 | Huh Soft Split | Voice |
| 2108 | Huh Loud Split | Voice |
| 2109 | Huh Vib Soft Split | Voice |
| 2110 | Huh Vib Loud Split | Voice |
| 2111 | Dooh Soft Split | Voice |
| 2112 | Dooh Loud Split | Voice |
| 2113 | Shoo Soft Split | Voice |
| 2114 | Whee Split | Voice |
| 2115 | Eeh Vib Split | Voice |
| 2116 | Bee Split | Voice |
| 2117 | Dah Soft Split | Voice |
| 2118 | Dah Loud Split | Voice |
| 2119 | ScatCycle1-1 | Voice |
| 2120 | ScatCycle1-2 | Voice |
| 2121 | ScatCycle2-1 | Voice |
| 2122 | ScatCycle2-2 | Voice |
| 2123 | ScatCycle3-1 | Voice |
| 2124 | ScatCycle3-2 | Voice |
| 2125 | ScatCycle4-1 | Voice |
| 2126 | ScatCycle4-2 | Voice |
| 2127 | LatinCycle1 | Voice |
| 2128 | LatinCycle2 | Voice |
| 2129 | LatinCycle3 | Voice |
| 2130 | ScatCycle Split1-1 | Voice |
| 2131 | ScatCycle Split1-2 | Voice |
| 2132 | ScatCycle Split2-1 | Voice |
| 2133 | ScatCycle Split2-2 | Voice |
| 2134 | ScatCycle Split3-1 | Voice |
| 2135 | ScatCycle Split3-2 | Voice |
| 2136 | ScatCycle Split4-1 | Voice |
| 2137 | ScatCycle Split4-2 | Voice |
| 2138 | LatinCycle Split1 | Voice |
| 2139 | LatinCycle Split2 | Voice |
| 2140 | LatinCycle Split3 | Voice |
| 2141 | PWM Strings St | Str |
| 2142 | PWM Strings Mn | Str |
| 2143 | Long Saw | Other |
| 2144 | Fat Saw St | Other |
| 2145 | Fat Saw Mn | Other |
| 2146 | Fat Saw Mn- | Other |
| 2147 | OB Mod Saw | Other |
| 2148 | Uni Six St | Other |
| 2149 | Trance ABS St | Other |
| 2150 | Hyper Trance St | Other |
| 2151 | Phat Stack St | Other |
| 2152 | Saw Eight Detune St | Other |
| 2153 | Chorus Pad St | Other |
| 2154 | Dance Fat St | Other |
| 2155 | Monster Pad St | Other |
| 2156 | VP Strings St | Str |
| 2157 | VP Strings L | Str |
| 2158 | VP Strings R | Str |
| 2159 | OB Strings | Str |
| 2160 | Syzzle Strings | Str |
| 2161 | Padd | Other |
| 2162 | Dark Light | Other |
| 2163 | OB Brass | Brass |
| 2164 | Trance St | Other |
| 2165 | Trance Mn | Other |
| 2166 | PWM Fast | Other |
| 2167 | PWM Slow | Other |
| 2168 | CS80 Brass | Brass |
| 2169 | Airy Sine | Other |
| 2170 | String Machine | Str |
| 2171 | String Machine+ | Str |
| 2172 | String Machine- | Str |
| 2173 | Med Detuned Pad St | Other |
| 2174 | Med Detuned Pad L | Other |
| 2175 | Med Detuned Pad R | Other |
| 2176 | StrongDetuned Pad St | Other |
| 2177 | StrongDetuned Pad L | Other |
| 2178 | StrongDetuned Pad R | Other |
| 2179 | Med Detuned 3osc | Other |
| 2180 | XP Brass | Brass |
| 2181 | XP Brass Lp | Brass |
| 2182 | String Pad St | Str |
| 2183 | String Pad L | Str |
| 2184 | String Pad R | Str |
| 2185 | OB Brassy Pad St | Brass |
| 2186 | OB Brassy Pad L | Brass |
| 2187 | OB Brassy Pad R | Brass |
| 2188 | Fat PWM St | Other |
| 2189 | Fat PWM L | Other |
| 2190 | Fat PWM R | Other |
| 2191 | Soft Ensemble St | Str |
| 2192 | Soft Ensemble L | Str |
| 2193 | Soft Ensemble R | Str |
| 2343 | FM Organ1 | Other |
| 2344 | FM Organ2 | Other |
| 2345 | FM Organ3 | Other |
| 2346 | FM Organ4 | Other |
| 2386 | Organ Wave1 | Other |
| 2387 | Organ Wave2 | Other |
| 2388 | Organ Wave3 | Other |
| 2400 | Spectrum1 | Other |
| 2401 | Spectrum2 | Other |
| 2402 | Spectrum3 | Other |

### Piano (221 registros extraídos)

| No. | Waveform Name | Subcategory |
|---:|---|---|
| 1 | CFX v01 St | Piano |
| 2 | CFX v02 St | Piano |
| 3 | CFX v03 St | Piano |
| 4 | CFX v04 St | Piano |
| 5 | CFX v05 St | Piano |
| 6 | CFX v06 St | Piano |
| 7 | CFX v07 St | Piano |
| 8 | CFX v08 St | Piano |
| 9 | CFX v09 St | Piano |
| 10 | CFX KeyOff St | Piano |
| 11 | C7 pp St | Piano |
| 12 | C7 mp St | Piano |
| 13 | C7 mf St | Piano |
| 14 | C7 f St | Piano |
| 15 | C7 ff St | Piano |
| 16 | C7 KeyOff St | Piano |
| 17 | Nashville C3 p St | Piano |
| 18 | Nashville C3 mp St | Piano |
| 19 | Nashville C3 mf St | Piano |
| 20 | Nashville C3 f St | Piano |
| 21 | Nashville C3 ff St | Piano |
| 22 | Nashville C3 KeyOff St | Piano |
| 23 | CF3-2 mf St | Piano |
| 24 | CF3-2 f St | Piano |
| 25 | CF3-2 ff St | Piano |
| 26 | CF3-2 KeyOff St | Piano |
| 27 | CF3 Stretch Sw St | Piano |
| 28 | CF3 Stretch Sw Mn | Piano |
| 29 | CF3 Stretch Soft St | Piano |
| 30 | CF3 Stretch Soft Mn | Piano |
| 31 | CF3 Stretch Soft St+ | Piano |
| 32 | CF3 Stretch Soft Mn+ | Piano |
| 33 | CF3 Stretch Soft St- | Piano |
| 34 | CF3 Stretch Soft Mn- | Piano |
| 35 | CF3 Stretch Med St | Piano |
| 36 | CF3 Stretch Med Mn | Piano |
| 37 | CF3 Stretch Med St+ | Piano |
| 38 | CF3 Stretch Med Mn+ | Piano |
| 39 | CF3 Stretch Med St- | Piano |
| 40 | CF3 Stretch Med Mn- | Piano |
| 41 | CF3 Stretch Hard St | Piano |
| 42 | CF3 Stretch Hard Mn | Piano |
| 43 | CF3 Stretch Hard St+ | Piano |
| 44 | CF3 Stretch Hard Mn+ | Piano |
| 45 | CF3 Stretch Hard St- | Piano |
| 46 | CF3 Stretch Hard Mn- | Piano |
| 47 | CF3 KeyOff St | Piano |
| 48 | CF3 KeyOff L | Piano |
| 49 | CF3 KeyOff R | Piano |
| 50 | CF3 Flat Sw St | Piano |
| 51 | CF3 Flat Sw Mn | Piano |
| 52 | CF3 Flat Soft St | Piano |
| 53 | CF3 Flat Soft Mn | Piano |
| 54 | CF3 Flat Soft St+ | Piano |
| 55 | CF3 Flat Soft Mn+ | Piano |
| 56 | CF3 Flat Soft St- | Piano |
| 57 | CF3 Flat Soft Mn- | Piano |
| 58 | CF3 Flat Med St | Piano |
| 59 | CF3 Flat Med Mn | Piano |
| 60 | CF3 Flat Med St+ | Piano |
| 61 | CF3 Flat Med Mn+ | Piano |
| 62 | CF3 Flat Med St- | Piano |
| 63 | CF3 Flat Med Mn- | Piano |
| 64 | CF3 Flat Hard St | Piano |
| 65 | CF3 Flat Hard Mn | Piano |
| 66 | CF3 Flat Hard St+ | Piano |
| 67 | CF3 Flat Hard Mn+ | Piano |
| 68 | CF3 Flat Hard St- | Piano |
| 69 | CF3 Flat Hard Mn- | Piano |
| 70 | S6 Stretch pp St | Piano |
| 71 | S6 Stretch pp Mn | Piano |
| 72 | S6 Stretch pp L | Piano |
| 73 | S6 Stretch pp R | Piano |
| 74 | S6 Stretch pp St Pan | Piano |
| 75 | S6 Stretch pp St+ | Piano |
| 76 | S6 Stretch pp Mn+ | Piano |
| 77 | S6 Stretch pp St- | Piano |
| 78 | S6 Stretch pp Mn- | Piano |
| 79 | S6 Stretch mp St | Piano |
| 80 | S6 Stretch mp Mn | Piano |
| 81 | S6 Stretch mp L | Piano |
| 82 | S6 Stretch mp R | Piano |
| 83 | S6 Stretch mp St Pan | Piano |
| 84 | S6 Stretch mp St+ | Piano |
| 85 | S6 Stretch mp Mn+ | Piano |
| 86 | S6 Stretch mp St- | Piano |
| 87 | S6 Stretch mp Mn- | Piano |
| 88 | S6 Stretch mf St | Piano |
| 89 | S6 Stretch mf Mn | Piano |
| 90 | S6 Stretch mf L | Piano |
| 91 | S6 Stretch mf R | Piano |
| 92 | S6 Stretch mf St Pan | Piano |
| 93 | S6 Stretch mf St+ | Piano |
| 94 | S6 Stretch mf Mn+ | Piano |
| 95 | S6 Stretch mf St- | Piano |
| 96 | S6 Stretch mf Mn- | Piano |
| 97 | S6 Stretch ff St | Piano |
| 98 | S6 Stretch ff Mn | Piano |
| 99 | S6 Stretch ff L | Piano |
| 100 | S6 Stretch ff R | Piano |
| 101 | S6 Stretch ff St Pan | Piano |
| 102 | S6 Stretch ff St+ | Piano |
| 103 | S6 Stretch ff Mn+ | Piano |
| 104 | S6 Stretch ff St- | Piano |
| 105 | S6 Stretch ff Mn- | Piano |
| 106 | S6 Stretch Sw St | Piano |
| 107 | S6 Stretch Sw Mn | Piano |
| 108 | S6 Stretch Sw L | Piano |
| 109 | S6 Stretch Sw R | Piano |
| 110 | S6 Stretch Sw St Pan | Piano |
| 111 | S6 Stretch Sw St2 | Piano |
| 112 | S6 Stretch Sw St+ | Piano |
| 113 | S6 Stretch Sw Mn+ | Piano |
| 114 | S6 Stretch Sw St- | Piano |
| 115 | S6 Stretch Sw Mn- | Piano |
| 116 | S6 Stretch KeyOff St | Piano |
| 117 | S6 Stretch KeyOff Mn | Piano |
| 118 | S6 Stretch KeyOff L | Piano |
| 119 | S6 Stretch KeyOff R | Piano |
| 120 | S6 Stretch KeyOff St Pn | Piano |
| 121 | S6 Flat pp St | Piano |
| 122 | S6 Flat pp Mn | Piano |
| 123 | S6 Flat pp L | Piano |
| 124 | S6 Flat pp R | Piano |
| 125 | S6 Flat pp St Pan | Piano |
| 126 | S6 Flat pp St+ | Piano |
| 127 | S6 Flat pp Mn+ | Piano |
| 128 | S6 Flat pp St- | Piano |
| 129 | S6 Flat pp Mn- | Piano |
| 130 | S6 Flat mp St | Piano |
| 131 | S6 Flat mp Mn | Piano |
| 132 | S6 Flat mp L | Piano |
| 133 | S6 Flat mp R | Piano |
| 134 | S6 Flat mp St Pan | Piano |
| 135 | S6 Flat mp St+ | Piano |
| 136 | S6 Flat mp Mn+ | Piano |
| 137 | S6 Flat mp St- | Piano |
| 138 | S6 Flat mp Mn- | Piano |
| 139 | S6 Flat mf St | Piano |
| 140 | S6 Flat mf Mn | Piano |
| 141 | S6 Flat mf L | Piano |
| 142 | S6 Flat mf R | Piano |
| 143 | S6 Flat mf St Pan | Piano |
| 144 | S6 Flat mf St+ | Piano |
| 145 | S6 Flat mf Mn+ | Piano |
| 146 | S6 Flat mf St- | Piano |
| 147 | S6 Flat mf Mn- | Piano |
| 148 | S6 Flat ff St | Piano |
| 149 | S6 Flat ff Mn | Piano |
| 150 | S6 Flat ff L | Piano |
| 151 | S6 Flat ff R | Piano |
| 152 | S6 Flat ff St Pan | Piano |
| 153 | S6 Flat ff St+ | Piano |
| 154 | S6 Flat ff Mn+ | Piano |
| 155 | S6 Flat ff St- | Piano |
| 156 | S6 Flat ff Mn- | Piano |
| 157 | S6 Flat Sw St | Piano |
| 158 | S6 Flat Sw Mn | Piano |
| 159 | S6 Flat Sw L | Piano |
| 160 | S6 Flat Sw R | Piano |
| 161 | S6 Flat Sw St Pan | Piano |
| 162 | S6 Flat Sw St2 | Piano |
| 163 | S6 Flat Sw St+ | Piano |
| 164 | S6 Flat Sw Mn+ | Piano |
| 165 | S6 Flat Sw St- | Piano |
| 166 | S6 Flat Sw Mn- | Piano |
| 167 | S6 Flat KeyOff St | Piano |
| 168 | S6 Flat KeyOff Mn | Piano |
| 169 | S6 Flat KeyOff L | Piano |
| 170 | S6 Flat KeyOff R | Piano |
| 171 | S6 Flat KeyOff St Pan | Piano |
| 172 | S700 pp St | Piano |
| 173 | S700 mf St | Piano |
| 174 | S700 ff St | Piano |
| 175 | Brite Piano | Piano |
| 176 | Brite Piano- | Piano |
| 177 | Imperial ppp St | Piano |
| 178 | Imperial pp St | Piano |
| 179 | Imperial p St | Piano |
| 180 | Imperial mp St | Piano |
| 181 | Imperial mf St | Piano |
| 182 | Imperial f St | Piano |
| 183 | Imperial ff St | Piano |
| 184 | Imperial fff St | Piano |
| 185 | Imperial KeyOff St | Piano |
| 186 | Hamburg Grand v01 St | Piano |
| 187 | Hamburg Grand v02 St | Piano |
| 188 | Hamburg Grand v03 St | Piano |
| 189 | Hamburg Grand v04 St | Piano |
| 190 | Hamburg Grand v05 St | Piano |
| 191 | Hamburg Grand v06 St | Piano |
| 192 | Hamburg Grand v07 St | Piano |
| 193 | Hamburg Grand v08 St | Piano |
| 194 | Hamburg Grand v09 St | Piano |
| 195 | Hamburg Grand v10 St | Piano |
| 196 | Hamburg Grand KeyOff St | Piano |
| 197 | U1 Upright p St | Piano |
| 198 | U1 Upright mp St | Piano |
| 199 | U1 Upright mf St | Piano |
| 200 | U1 Upright f St | Piano |
| 201 | U1 Upright ff St | Piano |
| 202 | U1 Upright KeyOff St | Piano |
| 203 | Felt Piano p St | Piano |
| 204 | Felt Piano mp St | Piano |
| 205 | Felt Piano mf St | Piano |
| 206 | Felt Piano f St | Piano |
| 207 | Felt Piano KeyOff St | Piano |
| 208 | Upright Piano Sw | Piano |
| 209 | Upright Piano mp | Piano |
| 210 | Upright Piano f | Piano |
| 211 | Upright Piano ff | Piano |
| 212 | Upright Piano KeyOff | Piano |
| 7621 | CFX 2022 v01 | Piano |
| 7622 | CFX 2022 v02 | Piano |
| 7623 | CFX 2022 v03 | Piano |
| 7624 | CFX 2022 v04 | Piano |
| 7625 | CFX 2022 v05 | Piano |
| 7626 | CFX 2022 v06 | Piano |
| 7627 | CFX 2022 v07 | Piano |
| 7628 | CFX 2022 v08 | Piano |
| 7629 | CFX 2022 KeyOff | Piano |

### S.EFX (519 registros extraídos)

| No. | Waveform Name | Subcategory |
|---:|---|---|
| 625 | Nylon1 FX St | MgFX |
| 626 | Nylon1 FX L | MgFX |
| 627 | Nylon1 FX R | MgFX |
| 636 | Nylon2 Strum Noises | MgFX |
| 645 | Flamenco FX1 | MgFX |
| 646 | Flamenco FX2 | MgFX |
| 647 | Flamenco Shout | SE |
| 678 | Steel1 FX St | MgFX |
| 679 | Steel1 FX L | MgFX |
| 680 | Steel1 FX R | MgFX |
| 700 | Steel2 FX | MgFX |
| 712 | Steel3 Pick FX | MgFX |
| 718 | Steel3 Finger Slide | MgFX |
| 729 | High Strings FX St | MgFX |
| 730 | High Strings FX L | MgFX |
| 731 | High Strings FX R | MgFX |
| 732 | High Strings FX2 St | MgFX |
| 743 | Clean FX | MgFX |
| 755 | 60s Clean FX | MgFX |
| 766 | 1Coil FX | MgFX |
| 777 | Jazz FX | MgFX |
| 807 | Distortion FX | MgFX |
| 808 | DistOverdrive FX | MgFX |
| 812 | Play FX Mix | MgFX |
| 813 | Power Chord FX St | MgFX |
| 814 | Power Chord FX Mn | MgFX |
| 2656 | Shower St | SE |
| 2657 | Shower L | SE |
| 2658 | Shower R | SE |
| 2659 | Fx Female Voice St | SE |
| 2660 | Fx Female Voice L | SE |
| 2661 | Fx Female Voice R | SE |
| 2662 | Grain1 | SE |
| 2663 | Grain2 St | SE |
| 2664 | Grain2 L | SE |
| 2665 | Grain2 R | SE |
| 2666 | Grain3 St | SE |
| 2667 | Grain3 L | SE |
| 2668 | Grain3 R | SE |
| 2669 | Moving Harp St | SE |
| 2670 | Moving Harp L | SE |
| 2671 | Moving Harp R | SE |
| 2672 | Metal Mod | SE |
| 2673 | Digital Wind | SE |
| 2674 | Digi Voice Mod | SE |
| 2675 | Ethnic Rhythm Rv All | SE |
| 2676 | Ethnic Rhythm Rv-1 | SE |
| 2677 | Ethnic Rhythm Rv-2 | SE |
| 2678 | Ethnic Rhythm Rv-3 | SE |
| 2679 | Ethnic Rhythm Rv-4 | SE |
| 2680 | Ethnic Rhythm Rv-5 | SE |
| 2681 | Ethnic Rhythm Rv-6 | SE |
| 2682 | Ethnic Rhythm Rv-7 | SE |
| 2683 | Ripper | SE |
| 2684 | Glass | SE |
| 2685 | Bell FX1 | SE |
| 2686 | Bell FX2 | SE |
| 2687 | Indus Tom | SE |
| 2688 | Noise Burst | SE |
| 2689 | Zap1 | SE |
| 2690 | Zap2 | SE |
| 2691 | Electric Perc1 | SE |
| 2692 | Electric Perc2 | SE |
| 2693 | Electric Perc3 | SE |
| 2694 | Electric Perc4 | SE |
| 2695 | Electric Perc5 | SE |
| 2696 | Electric Perc6 | SE |
| 2697 | Electric Perc7 | SE |
| 2698 | Electric Perc8 | SE |
| 2699 | Electric Perc9 | SE |
| 2700 | Electric Perc10 | SE |
| 2701 | Electric Perc11 | SE |
| 2702 | Electric Perc12 | SE |
| 2703 | Electric Perc13 | SE |
| 2704 | Electric Perc14 | SE |
| 2705 | Electric Perc15 | SE |
| 2706 | Hi Q1 | SE |
| 2707 | Hi Q2 | SE |
| 2708 | Vox Hit Rev | SE |
| 2709 | Mega Complextro1 | SE |
| 2710 | Mega Complextro2 | SE |
| 2711 | Mega Complextro3 | SE |
| 2712 | Mega Complextro4 | SE |
| 2713 | Mega Complextro5 | SE |
| 2714 | Mega Complextro6 | SE |
| 2715 | Mega Complextro7 | SE |
| 2716 | Mega Complextro8 | SE |
| 2717 | Granular Loop1 | SE |
| 2718 | Granular Loop2 | SE |
| 2719 | Granular Loop3 | SE |
| 2720 | Granular Loop4 | SE |
| 2721 | Granular Loop5 | SE |
| 2722 | Granular Loop6 | SE |
| 2723 | Granular Loop7 | SE |
| 2724 | Granular Loop8 | SE |
| 2725 | Abstract Fx1 | SE |
| 2726 | Abstract Fx2 | SE |
| 2727 | Abstract Fx3 | SE |
| 2728 | Abstract Fx4 | SE |
| 2729 | Abstract Fx5 | SE |
| 2730 | Bazer Fx | SE |
| 2731 | Damage Fx1 | SE |
| 2732 | Damage Fx2 | SE |
| 2733 | Damage Fx3 | SE |
| 2734 | Damage Fx4 | SE |
| 2735 | Damage Fx5 | SE |
| 2736 | Damage Fx6 | SE |
| 2737 | Damage Fx7 | SE |
| 2738 | Damage Fx8 | SE |
| 2739 | Damage Fx9 | SE |
| 2740 | Damage Fx10 | SE |
| 2741 | Damage Fx11 | SE |
| 2742 | Dist Synth Fx | SE |
| 2743 | HiQ Rize | SE |
| 2744 | Noize Fx1 | SE |
| 2745 | Noize Fx2 | SE |
| 2746 | Noize Rize1 | SE |
| 2747 | Noize Rize2 | SE |
| 2748 | Shimmer Fx | SE |
| 2749 | XMod Loop | SE |
| 2750 | Electric FX Perc1 | SE |
| 2751 | Electric FX Perc2 | SE |
| 2752 | Electric FX Perc3 | SE |
| 2753 | Electric FX Perc4 | SE |
| 2754 | Electric FX Perc5 | SE |
| 2755 | Electric FX Perc6 | SE |
| 2756 | Electric FX Perc7 | SE |
| 2757 | Electric FX Perc8 | SE |
| 2758 | Electric FX Perc9 | SE |
| 2759 | Electric FX Perc10 | SE |
| 2760 | Electric FX Perc11 | SE |
| 2761 | Electric FX Perc12 | SE |
| 2762 | Electric FX Perc13 | SE |
| 2763 | Electric FX Perc14 | SE |
| 2764 | Electric FX Perc15 | SE |
| 2765 | Electric FX Perc16 | SE |
| 2766 | White Noise | SE |
| 2767 | Pink Noise | SE |
| 2768 | Dub Fx1 Mn | SE |
| 2769 | Dub Fx2 St | SE |
| 2770 | Trap Fx1 St | SE |
| 2771 | Trap Fx2 St | SE |
| 2772 | Trap Fx3 St | SE |
| 2773 | Trap Fx4 St | SE |
| 2774 | Trap Fx5 St | SE |
| 2775 | Trap Fx6 St | SE |
| 2776 | HipHop Fx1 St | SE |
| 2777 | HipHop Fx2 St | SE |
| 2778 | HipHop Fx3 St | SE |
| 2779 | EDM Fx1 St | SE |
| 2780 | EDM Fx2 St | SE |
| 2781 | EDM Fx3 St | SE |
| 2782 | House Fx1 Mn | SE |
| 2783 | House Fx2 St | SE |
| 2784 | House Fx3 St | SE |
| 2786 | Electro FX St | SE |
| 2787 | Vocal Snare St | SE |
| 2788 | Vocal Ambi SE St | SE |
| 2789 | Vocal Shout Yeah St | SE |
| 2790 | Vocal Shout Go St | SE |
| 2791 | Rainmaker St | SE |
| 2802 | T8 Bend | SE |
| 2803 | T8 Bass SE St | SE |
| 2804 | Bomb | SE |
| 2805 | Tape Rewind | SE |
| 2806 | FxGun1 | SE |
| 2807 | FxGun2 | SE |
| 2808 | Thunder | SE |
| 2809 | Swarm | SE |
| 2810 | TurnTable | SE |
| 2811 | Police | SE |
| 2812 | Door Squeak | SE |
| 2813 | Heart Beat | SE |
| 2814 | Helicopter | SE |
| 2815 | Seashore | SE |
| 2816 | Telephone | SE |
| 2817 | TelRing | SE |
| 2818 | Bird | SE |
| 2819 | Stream | SE |
| 2820 | Gunshot | SE |
| 2821 | Applause | SE |
| 2822 | RainLoop | SE |
| 2823 | Scratch H | Scrtc |
| 2824 | Scratch L | Scrtc |
| 2825 | Scratch Down | Scrtc |
| 2826 | Scratch Hi F | Scrtc |
| 2827 | Scratch Hi R | Scrtc |
| 2828 | Scratch Lo F | Scrtc |
| 2829 | Scratch Lo R | Scrtc |
| 2830 | Scratch Bd F | Scrtc |
| 2831 | Scratch Bd R | Scrtc |
| 2832 | Scratch Sd F | Scrtc |
| 2833 | Scratch Sd R | Scrtc |
| 2834 | Scratch Vo F | Scrtc |
| 2835 | Scratch Vo R | Scrtc |
| 2836 | Scratch Stop | Scrtc |
| 2837 | Scratch Spin | Scrtc |
| 2838 | Scratch Hip | Scrtc |
| 2839 | Scratch Hip2 | Scrtc |
| 2840 | Scratch Attack | Scrtc |
| 2841 | Scratch R&B | Scrtc |
| 2842 | Scratch Combi | Scrtc |
| 2843 | Scratch Combi2 | Scrtc |
| 2844 | Scratch Combi3 | Scrtc |
| 2845 | Scratch Combi4 | Scrtc |
| 2846 | HipHop Scratch1 St | Scrtc |
| 2847 | HipHop Scratch2 St | Scrtc |
| 2848 | AcousticGtr FX01 St | MgFX |
| 2849 | AcousticGtr FX01 L | MgFX |
| 2850 | AcousticGtr FX01 R | MgFX |
| 2851 | AcousticGtr FX02 St | MgFX |
| 2852 | AcousticGtr FX02 L | MgFX |
| 2853 | AcousticGtr FX02 R | MgFX |
| 2854 | AcousticGtr FX03 St | MgFX |
| 2855 | AcousticGtr FX03 L | MgFX |
| 2856 | AcousticGtr FX03 R | MgFX |
| 2857 | AcousticGtr FX04 St | MgFX |
| 2858 | AcousticGtr FX04 L | MgFX |
| 2859 | AcousticGtr FX04 R | MgFX |
| 2860 | AcousticGtr FX05 St | MgFX |
| 2861 | AcousticGtr FX05 L | MgFX |
| 2862 | AcousticGtr FX05 R | MgFX |
| 2863 | AcousticGtr FX06 St | MgFX |
| 2864 | AcousticGtr FX06 L | MgFX |
| 2865 | AcousticGtr FX06 R | MgFX |
| 2866 | AcousticGtr FX07 St | MgFX |
| 2867 | AcousticGtr FX07 L | MgFX |
| 2868 | AcousticGtr FX07 R | MgFX |
| 2869 | AcousticGtr FX08 St | MgFX |
| 2870 | AcousticGtr FX08 L | MgFX |
| 2871 | AcousticGtr FX08 R | MgFX |
| 2872 | AcousticGtr FX09 St | MgFX |
| 2873 | AcousticGtr FX09 L | MgFX |
| 2874 | AcousticGtr FX09 R | MgFX |
| 2875 | AcousticGtr FX10 St | MgFX |
| 2876 | AcousticGtr FX10 L | MgFX |
| 2877 | AcousticGtr FX10 R | MgFX |
| 2878 | AcousticGtr FX11 St | MgFX |
| 2879 | AcousticGtr FX11 L | MgFX |
| 2880 | AcousticGtr FX11 R | MgFX |
| 2881 | AcousticGtr FX12 St | MgFX |
| 2882 | AcousticGtr FX12 L | MgFX |
| 2883 | AcousticGtr FX12 R | MgFX |
| 2884 | AcousticGtr FX13 St | MgFX |
| 2885 | AcousticGtr FX13 L | MgFX |
| 2886 | AcousticGtr FX13 R | MgFX |
| 2887 | AcousticGtr FX14 St | MgFX |
| 2888 | AcousticGtr FX14 L | MgFX |
| 2889 | AcousticGtr FX14 R | MgFX |
| 2890 | AcousticGtr FX15 St | MgFX |
| 2891 | AcousticGtr FX15 L | MgFX |
| 2892 | AcousticGtr FX15 R | MgFX |
| 2893 | AcousticGtr FX16 St | MgFX |
| 2894 | AcousticGtr FX16 L | MgFX |
| 2895 | AcousticGtr FX16 R | MgFX |
| 2896 | AcousticGtr FX17 St | MgFX |
| 2897 | AcousticGtr FX17 L | MgFX |
| 2898 | AcousticGtr FX17 R | MgFX |
| 2899 | AcousticGtr FX18 St | MgFX |
| 2900 | AcousticGtr FX18 L | MgFX |
| 2901 | AcousticGtr FX18 R | MgFX |
| 2902 | AcousticGtr FX19 St | MgFX |
| 2903 | AcousticGtr FX19 L | MgFX |
| 2904 | AcousticGtr FX19 R | MgFX |
| 2905 | AcousticGtr FX20 St | MgFX |
| 2906 | AcousticGtr FX20 L | MgFX |
| 2907 | AcousticGtr FX20 R | MgFX |
| 2908 | AcousticGtr FX21 St | MgFX |
| 2909 | AcousticGtr FX21 L | MgFX |
| 2910 | AcousticGtr FX21 R | MgFX |
| 2911 | AcousticGtr FX22 St | MgFX |
| 2912 | AcousticGtr FX22 L | MgFX |
| 2913 | AcousticGtr FX22 R | MgFX |
| 2914 | AcousticGtr FX23 St | MgFX |
| 2915 | AcousticGtr FX23 L | MgFX |
| 2916 | AcousticGtr FX23 R | MgFX |
| 2917 | AcousticGtr FX24 St | MgFX |
| 2918 | AcousticGtr FX24 L | MgFX |
| 2919 | AcousticGtr FX24 R | MgFX |
| 2920 | AcousticGtr FX25 St | MgFX |
| 2921 | AcousticGtr FX25 L | MgFX |
| 2922 | AcousticGtr FX25 R | MgFX |
| 2923 | AcousticGtr FX26 St | MgFX |
| 2924 | AcousticGtr FX26 L | MgFX |
| 2925 | AcousticGtr FX26 R | MgFX |
| 2926 | AcousticGtr FX27 St | MgFX |
| 2927 | AcousticGtr FX27 L | MgFX |
| 2928 | AcousticGtr FX27 R | MgFX |
| 2929 | AcousticGtr FX28 St | MgFX |
| 2930 | AcousticGtr FX28 L | MgFX |
| 2931 | AcousticGtr FX28 R | MgFX |
| 2932 | AcousticGtr FX29 St | MgFX |
| 2933 | AcousticGtr FX29 L | MgFX |
| 2934 | AcousticGtr FX29 R | MgFX |
| 2935 | AcousticGtr FX30 St | MgFX |
| 2936 | AcousticGtr FX30 L | MgFX |
| 2937 | AcousticGtr FX30 R | MgFX |
| 2938 | AcousticGtr FX31 St | MgFX |
| 2939 | AcousticGtr FX32 St | MgFX |
| 2940 | AcousticGtr FX33 St | MgFX |
| 2941 | AcousticGtr FX34 St | MgFX |
| 2942 | AcousticGtr FX35 St | MgFX |
| 2943 | Flamenco SlideNoise1 | MgFX |
| 2944 | Flamenco SlideNoise2 | MgFX |
| 2945 | Flamenco SlideNoise3 | MgFX |
| 2946 | Flamenco TapClick | MgFX |
| 2947 | ElectricGtr FX01 | MgFX |
| 2948 | ElectricGtr FX02 | MgFX |
| 2949 | ElectricGtr FX03 | MgFX |
| 2950 | ElectricGtr FX04 | MgFX |
| 2951 | ElectricGtr FX05 | MgFX |
| 2952 | ElectricGtr FX06 | MgFX |
| 2953 | ElectricGtr FX07 | MgFX |
| 2954 | ElectricGtr FX08 | MgFX |
| 2955 | ElectricGtr FX09 | MgFX |
| 2956 | ElectricGtr FX10 | MgFX |
| 2957 | ElectricGtr FX11 | MgFX |
| 2958 | ElectricGtr FX12 | MgFX |
| 2959 | ElectricGtr FX13 | MgFX |
| 2960 | ElectricGtr FX14 | MgFX |
| 2961 | ElectricGtr FX15 | MgFX |
| 2962 | ElectricGtr FX16 | MgFX |
| 2963 | ElectricGtr FX17 | MgFX |
| 2964 | ElectricGtr FX18 | MgFX |
| 2965 | ElectricGtr FX19 | MgFX |
| 2966 | ElectricGtr FX20 | MgFX |
| 2967 | ElectricGtr FX21 | MgFX |
| 2968 | ElectricGtr FX22 | MgFX |
| 2969 | ElectricGtr FX23 | MgFX |
| 2970 | TC FX01 | MgFX |
| 2971 | TC FX02 | MgFX |
| 2972 | TC FX03 | MgFX |
| 2973 | TC FX04 | MgFX |
| 2974 | TC FX05 | MgFX |
| 2975 | TC FX06 | MgFX |
| 2976 | TC FX07 | MgFX |
| 2977 | TC FX08 | MgFX |
| 2978 | Acoustic Bass FX01 | MgFX |
| 2979 | Acoustic Bass FX02 | MgFX |
| 2980 | Acoustic Bass FX03 | MgFX |
| 2981 | Acoustic Bass FX04 | MgFX |
| 2982 | Acoustic Bass FX05 | MgFX |
| 2983 | Acoustic Bass FX06 | MgFX |
| 2984 | Acoustic Bass FX07 | MgFX |
| 2985 | Acoustic Bass FX08 | MgFX |
| 2986 | Acoustic Bass FX09 | MgFX |
| 7448 | FX Trendy 1 St | SE |
| 7449 | FX Trendy 2 Mn | SE |
| 7450 | FX Trendy 3 Mn | SE |
| 7451 | FX Trendy 4 Mn | SE |
| 7452 | FX Trendy 5 Mn | SE |
| 7453 | FX Trendy 6 Mn | SE |
| 7454 | FX Trendy 7 Mn | SE |
| 7455 | FX Trendy 8 Mn | SE |
| 7456 | FX Trendy 9 Mn | SE |
| 7457 | FX Trendy 10 St | SE |
| 7458 | FX Trendy 11 St | SE |
| 7459 | FX Trendy 12 St | SE |
| 7460 | FX Trendy 13 Mn | SE |
| 7461 | FX Trendy 14 St | SE |
| 7462 | FX Trendy 15 Mn | SE |
| 7463 | FX Trendy 16 Mn | SE |
| 7464 | FX Trendy 17 Mn | SE |
| 7465 | FX Trendy 18 Mn | SE |
| 7466 | FX Trendy 19 Mn | SE |
| 7467 | FX Trendy 20 Mn | SE |
| 7468 | FX Trendy 21 Mn | SE |
| 7469 | FX Trendy 22 Mn | SE |
| 7470 | FX Trendy 23 Mn | SE |
| 7471 | FX Trendy 24 Mn | SE |
| 7472 | FX Trendy 25 St | SE |
| 7473 | FX Trendy 26 Mn | SE |
| 7474 | FX Trendy 27 St | SE |
| 7475 | FX Trendy 28 St | SE |
| 7476 | FX Trendy 29 St | SE |
| 7477 | FX Trendy 30 St | SE |
| 7478 | FX Trendy 31 St | SE |
| 7479 | FX Trendy 32 St | SE |
| 7480 | FX Trendy 33 St | SE |
| 7481 | FX Trendy 34 St | SE |
| 7482 | FX Trendy 35 St | SE |
| 7483 | FX Trendy 36 St | SE |
| 7484 | FX Trendy 37 St | SE |
| 7485 | FX Trendy 38 St | SE |
| 7486 | FX Trendy 39 St | SE |
| 7487 | FX Trendy 40 St | SE |
| 7488 | FX Trendy 41 St | SE |
| 7489 | FX Trendy 42 St | SE |
| 7490 | FX Trendy 43 St | SE |
| 7491 | FX Trendy 44 Mn | SE |
| 7492 | FX Trendy 45 Mn | SE |
| 7493 | FX Trendy 46 Mn | SE |
| 7494 | FX Trendy 47 Mn | SE |
| 7495 | FX Trendy 48 St | SE |
| 7496 | FX Trendy 49 Mn | SE |
| 7497 | FX Trendy 50 St | SE |
| 7498 | FX Trendy 51 St | SE |
| 7499 | FX Trendy 52 St | SE |
| 7500 | FX Trendy 53 Mn | SE |
| 7501 | FX Trendy 54 Mn | SE |
| 7502 | FX Trendy 55 Mn | SE |
| 7503 | FX Trendy 56 Mn | SE |
| 7504 | FX Trendy 57 Mn | SE |
| 7505 | FX Trendy 58 Mn | SE |
| 7506 | FX Trendy 59 Mn | SE |
| 7507 | FX Trendy 60 St | SE |
| 7508 | FX Trendy 61 St | SE |
| 7509 | FX Trendy 62 St | SE |
| 7510 | FX Trendy 63 St | SE |
| 7511 | FX Trendy 64 St | SE |
| 7512 | FX Trendy 65 St | SE |
| 7513 | FX Trendy 66 St | SE |
| 7514 | FX Trendy 67 St | SE |
| 7515 | FX Trendy 68 St | SE |
| 7516 | FX Trendy 69 St | SE |
| 7517 | FX Trendy 70 St | SE |
| 7518 | FX Trendy 71 St | SE |
| 7519 | FX Trendy 72 St | SE |
| 7520 | FX Trendy 73 St | SE |
| 7521 | FX Trendy 74 St | SE |
| 7522 | FX Trendy 75 St | SE |
| 7523 | FX Trendy 76 St | SE |
| 7524 | FX Trendy 77 St | SE |
| 7525 | FX Trendy 78 St | SE |
| 7526 | FX Trendy 79 St | SE |
| 7527 | FX Trendy 80 St | SE |
| 7528 | FX Trendy 81 St | SE |
| 7529 | FX Trendy 82 St | SE |
| 7530 | FX Trendy 83 St | SE |
| 7531 | FX Trendy 84 St | SE |
| 7532 | FX Trendy 85 Mn | SE |
| 7533 | FX Trendy 86 St | SE |
| 7534 | FX Trendy 87 Mn | SE |
| 7535 | FX Trendy 88 Mn | SE |
| 7536 | FX Trendy 89 Mn | SE |
| 7537 | FX Trendy 90 Mn | SE |
| 7538 | FX Trendy 91 Mn | SE |
| 7539 | FX Trendy 92 St | SE |
| 7540 | FX Trendy 93 St | SE |
| 7541 | FX Trendy 94 Mn | SE |
| 7542 | FX Trendy 95 Mn | SE |
| 7543 | FX Trendy 96 St | SE |
| 7544 | FX Trendy 97 Mn | SE |
| 7545 | FX Trendy 98 Mn | SE |
| 7546 | FX Trendy 99 Mn | SE |
| 7547 | FX Trendy 100 St | SE |
| 7548 | FX Trendy 101 St | SE |
| 7549 | FX Trendy 102 St | SE |
| 7550 | FX Trendy 103 St | SE |
| 7551 | FX Trendy 104 St | SE |
| 7552 | FX Trendy 105 St | SE |
| 7553 | FX Trendy 106 St | SE |
| 7554 | FX Trendy 107 St | SE |
| 7555 | FX Trendy 108 St | SE |
| 7556 | FX Trendy 109 St | SE |
| 7557 | FX Trendy 110 St | SE |
| 7558 | FX Trendy 111 St | SE |
| 7559 | FX Trendy 112 St | SE |
| 7560 | FX Trendy 113 St | SE |
| 7561 | FX Trendy 114 St | SE |
| 7562 | FX Trendy 115 St | SE |
| 7563 | FX Trendy 116 St | SE |
| 7564 | FX Trendy 117 St | SE |
| 7565 | FX Trendy 118 St | SE |
| 7566 | FX Trendy 119 Mn | SE |
| 7567 | FX Trendy 120 St | SE |
| 7568 | FX Trendy 121 St | SE |
| 7569 | FX Trendy 122 St | SE |
| 7570 | FX Trendy 123 Mn | SE |
| 7571 | FX Trendy 124 St | SE |
| 7572 | FX Trendy 125 St | SE |
| 7573 | FX Trendy 126 St | SE |
| 7574 | FX Trendy 127 St | SE |
| 7575 | FX Trendy 128 St | SE |
| 7576 | FX Trendy 129 St | SE |
| 7577 | FX Trendy 130 St | SE |
| 7578 | FX Trendy 131 St | SE |
| 7579 | FX Trendy 132 St | SE |
| 7580 | FX Trendy 133 Mn | SE |
| 7581 | FX Trendy 134 St | SE |
| 7582 | FX Trendy 135 St | SE |
| 7583 | FX Trendy 136 St | SE |
| 7584 | FX Trendy 137 St | SE |
| 7585 | FX Trendy 138 Mn | SE |
| 7586 | FX Trendy 139 Mn | SE |
| 7587 | FX Trendy 140 St | SE |
| 7588 | FX Trendy 141 Mn | SE |
| 7589 | FX Trendy 142 St | SE |
| 7590 | FX Trendy 143 St | SE |
| 7591 | FX Trendy 144 St | SE |
| 7592 | FX Trendy 145 St | SE |
| 7593 | FX Trendy 146 St | SE |
| 7594 | FX Trendy 147 Mn | SE |
| 7595 | FX Trendy 148 Mn | SE |
| 7596 | FX Trendy 149 Mn | SE |
| 7597 | FX Trendy 150 St | SE |
| 7598 | FX Trendy 151 St | SE |
| 7599 | FX Trendy 152 St | SE |
| 7600 | FX Trendy 153 St | SE |
| 7601 | FX Trendy 154 St | SE |
| 7602 | FX Trendy 155 St | SE |
| 7603 | FX Trendy 156 St | SE |
| 7604 | FX Trendy 157 St | SE |
| 7605 | FX Trendy 158 St | SE |
| 7606 | FX Trendy 159 St | SE |
| 7607 | FX Trendy 160 St | SE |
| 7608 | FX Trendy 161 St | SE |
| 7609 | FX Trendy 162 Mn | SE |
| 7610 | FX Trendy 163 St | SE |
| 7611 | FX Trendy 164 St | SE |
| 7612 | FX Trendy 165 St | SE |
| 7613 | FX Trendy 166 St | SE |
| 7614 | FX Trendy 167 St | SE |
| 7615 | FX Trendy 168 St | SE |
| 7616 | FX Trendy 169 St | SE |
| 7617 | FX Trendy 170 St | SE |
| 7618 | FX Trendy 171 St | SE |
| 7619 | FX Trendy 172 St | SE |
| 7620 | FX Trendy 173 St | SE |

### SaxWW (398 registros extraídos)

| No. | Waveform Name | Subcategory |
|---:|---|---|
| 1571 | Soprano Sax1 | Sax |
| 1572 | Soprano Sax1 Offset | Sax |
| 1573 | Soprano Sax2 | Sax |
| 1574 | Soprano Sax2 Offset | Sax |
| 1575 | Soprano Sax3 | Sax |
| 1576 | Soprano Sax3+ | Sax |
| 1577 | Soprano Sax3- | Sax |
| 1578 | Soprano Sax3 Offset | Sax |
| 1579 | Alto Sax1 | Sax |
| 1580 | Alto Sax1 Offset | Sax |
| 1581 | Alto Sax2 | Sax |
| 1582 | Alto Sax2 Offset | Sax |
| 1583 | Alto Sax Vb | Sax |
| 1584 | Alto Sax Vb Offset | Sax |
| 1585 | Alto Sax3 | Sax |
| 1586 | Alto Sax3+ | Sax |
| 1587 | Alto Sax3- | Sax |
| 1588 | Alto Sax3 Offset | Sax |
| 1589 | Tenor Sax1 | Sax |
| 1590 | Tenor Sax1 Offset | Sax |
| 1591 | Tenor Sax2 Soft | Sax |
| 1592 | Tenor Sax2 Soft+ | Sax |
| 1593 | Tenor Sax2 Soft- | Sax |
| 1594 | Tenor Sax2 Soft Offset | Sax |
| 1595 | Tenor Sax2 Med | Sax |
| 1596 | Tenor Sax2 Med+ | Sax |
| 1597 | Tenor Sax2 Med- | Sax |
| 1598 | Tenor Sax2 Med Offset | Sax |
| 1599 | Tenor Sax2 Hard | Sax |
| 1600 | Tenor Sax2 Hard+ | Sax |
| 1601 | Tenor Sax2 Hard- | Sax |
| 1602 | Tenor Sax2 Hard Offset | Sax |
| 1603 | Tenor Sax2 Growl | Sax |
| 1604 | Tenor Sax2 Growl+ | Sax |
| 1605 | Tenor Sax2 Growl- | Sax |
| 1606 | Tenor Sax2 Growl Offset | Sax |
| 1607 | Tenor Sax2 Falls | Sax |
| 1608 | Tenor Sax2 Falls+ | Sax |
| 1609 | Tenor Sax2 Falls- | Sax |
| 1610 | Baritone Sax | Sax |
| 1611 | Baritone Sax Offset | Sax |
| 1612 | Sax Breath | Sax |
| 1613 | Clarinet1 Soft St | Orche |
| 1614 | Clarinet1 Soft St+ | Orche |
| 1615 | Clarinet1 Soft St- | Orche |
| 1616 | Clarinet1 Soft L | Orche |
| 1617 | Clarinet1 Soft L+ | Orche |
| 1618 | Clarinet1 Soft L- | Orche |
| 1619 | Clarinet1 Soft R | Orche |
| 1620 | Clarinet1 Soft R+ | Orche |
| 1621 | Clarinet1 Soft R- | Orche |
| 1622 | Clarinet1 Soft St Offset | Orche |
| 1623 | Clarinet1 Soft L Offset | Orche |
| 1624 | Clarinet1 Soft R Offset | Orche |
| 1625 | Clarinet1 Med St | Orche |
| 1626 | Clarinet1 Med St+ | Orche |
| 1627 | Clarinet1 Med St- | Orche |
| 1628 | Clarinet1 Med L | Orche |
| 1629 | Clarinet1 Med L+ | Orche |
| 1630 | Clarinet1 Med L- | Orche |
| 1631 | Clarinet1 Med R | Orche |
| 1632 | Clarinet1 Med R+ | Orche |
| 1633 | Clarinet1 Med R- | Orche |
| 1634 | Clarinet1 Med St Offset | Orche |
| 1635 | Clarinet1 Med L Offset | Orche |
| 1636 | Clarinet1 Med R Offset | Orche |
| 1637 | Clarinet1 Hard St | Orche |
| 1638 | Clarinet1 Hard St+ | Orche |
| 1639 | Clarinet1 Hard St- | Orche |
| 1640 | Clarinet1 Hard L | Orche |
| 1641 | Clarinet1 Hard L+ | Orche |
| 1642 | Clarinet1 Hard L- | Orche |
| 1643 | Clarinet1 Hard R | Orche |
| 1644 | Clarinet1 Hard R+ | Orche |
| 1645 | Clarinet1 Hard R- | Orche |
| 1646 | Clarinet1 Hard St Offset | Orche |
| 1647 | Clarinet1 Hard L Offset | Orche |
| 1648 | Clarinet1 Hard R Offset | Orche |
| 1649 | Clarinet2 pp St | Orche |
| 1650 | Clarinet2 pp St Offset | Orche |
| 1651 | Clarinet2 mp St | Orche |
| 1652 | Clarinet2 mp St Offset | Orche |
| 1653 | Clarinet2 mf St | Orche |
| 1654 | Clarinet2 mf St Offset | Orche |
| 1655 | Clarinet2 ff St | Orche |
| 1656 | Clarinet2 ff St Offset | Orche |
| 1657 | Clarinet2 Sw St | Orche |
| 1658 | Clarinet2 Sw St Offset | Orche |
| 1659 | Clarinet3 pp St | Orche |
| 1660 | Clarinet3 pp St Offset | Orche |
| 1661 | Clarinet3 mp St | Orche |
| 1662 | Clarinet3 mp St Offset | Orche |
| 1663 | Clarinet3 mf St | Orche |
| 1664 | Clarinet3 mf St Offset | Orche |
| 1665 | Clarinet3 ff St | Orche |
| 1666 | Clarinet3 ff St Offset | Orche |
| 1667 | Clarinet3 Sw St | Orche |
| 1668 | Clarinet3 Sw St Offset | Orche |
| 1669 | Clarinet3 Stac pp St | Orche |
| 1670 | Clarinet3 Stac mp St | Orche |
| 1671 | Clarinet3 Stac mf St | Orche |
| 1672 | Clarinet3 Stac ff St | Orche |
| 1673 | Clarinet3 Stac Sw St | Orche |
| 1674 | Oboe1 | Orche |
| 1675 | Oboe1 Offset | Orche |
| 1676 | Oboe2 Med St | Orche |
| 1677 | Oboe2 Med St+ | Orche |
| 1678 | Oboe2 Med St- | Orche |
| 1679 | Oboe2 Med L | Orche |
| 1680 | Oboe2 Med L+ | Orche |
| 1681 | Oboe2 Med L- | Orche |
| 1682 | Oboe2 Med R | Orche |
| 1683 | Oboe2 Med R+ | Orche |
| 1684 | Oboe2 Med R- | Orche |
| 1685 | Oboe2 Med St Offset | Orche |
| 1686 | Oboe2 Med L Offset | Orche |
| 1687 | Oboe2 Med R Offset | Orche |
| 1688 | Oboe2 Hard St | Orche |
| 1689 | Oboe2 Hard St+ | Orche |
| 1690 | Oboe2 Hard St- | Orche |
| 1691 | Oboe2 Hard L | Orche |
| 1692 | Oboe2 Hard L+ | Orche |
| 1693 | Oboe2 Hard L- | Orche |
| 1694 | Oboe2 Hard R | Orche |
| 1695 | Oboe2 Hard R+ | Orche |
| 1696 | Oboe2 Hard R- | Orche |
| 1697 | Oboe2 Hard St Offset | Orche |
| 1698 | Oboe2 Hard L Offset | Orche |
| 1699 | Oboe2 Hard R Offset | Orche |
| 1700 | Oboe3 pp St | Orche |
| 1701 | Oboe3 pp St Offset | Orche |
| 1702 | Oboe3 mp St | Orche |
| 1703 | Oboe3 mp St Offset | Orche |
| 1704 | Oboe3 mf St | Orche |
| 1705 | Oboe3 mf St Offset | Orche |
| 1706 | Oboe3 ff St | Orche |
| 1707 | Oboe3 ff St Offset | Orche |
| 1708 | Oboe3 Sw St | Orche |
| 1709 | Oboe3 Sw St Offset | Orche |
| 1710 | Oboe4 pp St | Orche |
| 1711 | Oboe4 pp St Offset | Orche |
| 1712 | Oboe4 mp St | Orche |
| 1713 | Oboe4 mp St Offset | Orche |
| 1714 | Oboe4 mf St | Orche |
| 1715 | Oboe4 mf St Offset | Orche |
| 1716 | Oboe4 ff St | Orche |
| 1717 | Oboe4 ff St Offset | Orche |
| 1718 | Oboe4 Sw St | Orche |
| 1719 | Oboe4 Sw St Offset | Orche |
| 1720 | Oboe4 NV pp St | Orche |
| 1721 | Oboe4 NV pp St Offset | Orche |
| 1722 | Oboe4 NV mp St | Orche |
| 1723 | Oboe4 NV mp St Offset | Orche |
| 1724 | Oboe4 NV mf St | Orche |
| 1725 | Oboe4 NV mf St Offset | Orche |
| 1726 | Oboe4 NV ff St | Orche |
| 1727 | Oboe4 NV ff St Offset | Orche |
| 1728 | Oboe4 NV Sw St | Orche |
| 1729 | Oboe4 NV Sw St Offset | Orche |
| 1730 | Oboe4 Stac pp St | Orche |
| 1731 | Oboe4 Stac mp St | Orche |
| 1732 | Oboe4 Stac mf St | Orche |
| 1733 | Oboe4 Stac ff St | Orche |
| 1734 | Oboe4 Stac Sw St | Orche |
| 1735 | English Horn | Orche |
| 1736 | English Horn Offset | Orche |
| 1737 | Bassoon1 Med St | Orche |
| 1738 | Bassoon1 Med St+ | Orche |
| 1739 | Bassoon1 Med St- | Orche |
| 1740 | Bassoon1 Med L | Orche |
| 1741 | Bassoon1 Med L+ | Orche |
| 1742 | Bassoon1 Med L- | Orche |
| 1743 | Bassoon1 Med R | Orche |
| 1744 | Bassoon1 Med R+ | Orche |
| 1745 | Bassoon1 Med R- | Orche |
| 1746 | Bassoon1 Med St Offset | Orche |
| 1747 | Bassoon1 Med L Offset | Orche |
| 1748 | Bassoon1 Med R Offset | Orche |
| 1749 | Bassoon1 Hard St | Orche |
| 1750 | Bassoon1 Hard St+ | Orche |
| 1751 | Bassoon1 Hard St- | Orche |
| 1752 | Bassoon1 Hard L | Orche |
| 1753 | Bassoon1 Hard L+ | Orche |
| 1754 | Bassoon1 Hard L- | Orche |
| 1755 | Bassoon1 Hard R | Orche |
| 1756 | Bassoon1 Hard R+ | Orche |
| 1757 | Bassoon1 Hard R- | Orche |
| 1758 | Bassoon1 Hard St Offset | Orche |
| 1759 | Bassoon1 Hard L Offset | Orche |
| 1760 | Bassoon1 Hard R Offset | Orche |
| 1761 | Bassoon2 pp St | Orche |
| 1762 | Bassoon2 pp St Offset | Orche |
| 1763 | Bassoon2 mp St | Orche |
| 1764 | Bassoon2 mp St Offset | Orche |
| 1765 | Bassoon2 mf St | Orche |
| 1766 | Bassoon2 mf St Offset | Orche |
| 1767 | Bassoon2 ff St | Orche |
| 1768 | Bassoon2 ff St Offset | Orche |
| 1769 | Bassoon2 Sw St | Orche |
| 1770 | Bassoon2 Sw St Offset | Orche |
| 1771 | Bassoon3 pp St | Orche |
| 1772 | Bassoon3 pp St Offset | Orche |
| 1773 | Bassoon3 mp St | Orche |
| 1774 | Bassoon3 mp St Offset | Orche |
| 1775 | Bassoon3 mf St | Orche |
| 1776 | Bassoon3 mf St Offset | Orche |
| 1777 | Bassoon3 ff St | Orche |
| 1778 | Bassoon3 ff St Offset | Orche |
| 1779 | Bassoon3 Sw St | Orche |
| 1780 | Bassoon3 Sw St Offset | Orche |
| 1781 | Bassoon3 NV pp St | Orche |
| 1782 | Bassoon3 NV pp St Offset | Orche |
| 1783 | Bassoon3 NV mp St | Orche |
| 1784 | Bassoon3 NV mp St Offset | Orche |
| 1785 | Bassoon3 NV mf St | Orche |
| 1786 | Bassoon3 NV mf St Offset | Orche |
| 1787 | Bassoon3 NV ff St | Orche |
| 1788 | Bassoon3 NV ff St Offset | Orche |
| 1789 | Bassoon3 NV Sw St | Orche |
| 1790 | Bassoon3 NV Sw St Offset | Orche |
| 1791 | Bassoon3 Stac pp St | Orche |
| 1792 | Bassoon3 Stac mp St | Orche |
| 1793 | Bassoon3 Stac mf St | Orche |
| 1794 | Bassoon3 Stac ff St | Orche |
| 1795 | Bassoon3 Stac Sw St | Orche |
| 1796 | CBassoon1 pp St | Orche |
| 1797 | CBassoon1 pp Offset | Orche |
| 1798 | CBassoon1 mp St | Orche |
| 1799 | CBassoon1 mp Offset | Orche |
| 1800 | CBassoon1 mf St | Orche |
| 1801 | CBassoon1 mf Offset | Orche |
| 1802 | CBassoon1 ff St | Orche |
| 1803 | CBassoon1 ff Offset | Orche |
| 1804 | CBassoon1 Sw St | Orche |
| 1805 | CBassoon1 Sw Offset | Orche |
| 1806 | CBassoon2 pp St | Orche |
| 1807 | CBassoon2 pp Offset | Orche |
| 1808 | CBassoon2 mp St | Orche |
| 1809 | CBassoon2 mp Offset | Orche |
| 1810 | CBassoon2 mf St | Orche |
| 1811 | CBassoon2 mf Offset | Orche |
| 1812 | CBassoon2 ff St | Orche |
| 1813 | CBassoon2 ff Offset | Orche |
| 1814 | CBassoon2 Sw St | Orche |
| 1815 | CBassoon2 Sw Offset | Orche |
| 1816 | CBassoon2 Vib pp St | Orche |
| 1817 | CBassoon2 Vib pp Offset | Orche |
| 1818 | CBassoon2 Vib mp St | Orche |
| 1819 | CBassoon2 Vib mp Offset | Orche |
| 1820 | CBassoon2 Vib mf St | Orche |
| 1821 | CBassoon2 Vib mf Offset | Orche |
| 1822 | CBassoon2 Vib ff St | Orche |
| 1823 | CBassoon2 Vib ff Offset | Orche |
| 1824 | CBassoon2 Vib Sw St | Orche |
| 1825 | CBassoon2 Vib Sw Offset | Orche |
| 1826 | CBassoon2 Stac pp St | Orche |
| 1827 | CBassoon2 Stac mp St | Orche |
| 1828 | CBassoon2 Stac mf St | Orche |
| 1829 | CBassoon2 Stac ff St | Orche |
| 1830 | CBassoon2 Stac Sw St | Orche |
| 1831 | Bagpipe1 | Other |
| 1832 | Bagpipe2 | Other |
| 1833 | Harmonica | Other |
| 1834 | Chromatic Harmonica | Other |
| 1835 | Blues Harmonica | Other |
| 1836 | Flute Non-Vib | Orche |
| 1837 | Flute Non-Vib Offset | Orche |
| 1838 | Flute1 | Orche |
| 1839 | Flute1 Offset | Orche |
| 1840 | Flute1 Attack | Orche |
| 1841 | Flute2 Soft St | Orche |
| 1842 | Flute2 Soft St+ | Orche |
| 1843 | Flute2 Soft St- | Orche |
| 1844 | Flute2 Soft L | Orche |
| 1845 | Flute2 Soft L+ | Orche |
| 1846 | Flute2 Soft L- | Orche |
| 1847 | Flute2 Soft R | Orche |
| 1848 | Flute2 Soft R+ | Orche |
| 1849 | Flute2 Soft R- | Orche |
| 1850 | Flute2 Soft St Offset | Orche |
| 1851 | Flute2 Soft L Offset | Orche |
| 1852 | Flute2 Soft R Offset | Orche |
| 1853 | Flute2 Med St | Orche |
| 1854 | Flute2 Med St+ | Orche |
| 1855 | Flute2 Med St- | Orche |
| 1856 | Flute2 Med L | Orche |
| 1857 | Flute2 Med L+ | Orche |
| 1858 | Flute2 Med L- | Orche |
| 1859 | Flute2 Med R | Orche |
| 1860 | Flute2 Med R+ | Orche |
| 1861 | Flute2 Med R- | Orche |
| 1862 | Flute2 Med St Offset | Orche |
| 1863 | Flute2 Med L Offset | Orche |
| 1864 | Flute2 Med R Offset | Orche |
| 1865 | Flute2 Hard St | Orche |
| 1866 | Flute2 Hard St+ | Orche |
| 1867 | Flute2 Hard St- | Orche |
| 1868 | Flute2 Hard L | Orche |
| 1869 | Flute2 Hard L+ | Orche |
| 1870 | Flute2 Hard L- | Orche |
| 1871 | Flute2 Hard R | Orche |
| 1872 | Flute2 Hard R+ | Orche |
| 1873 | Flute2 Hard R- | Orche |
| 1874 | Flute2 Hard St Offset | Orche |
| 1875 | Flute2 Hard L Offset | Orche |
| 1876 | Flute2 Hard R Offset | Orche |
| 1877 | Flute3 pp St | Orche |
| 1878 | Flute3 pp St Offset | Orche |
| 1879 | Flute3 mp St | Orche |
| 1880 | Flute3 mp St Offset | Orche |
| 1881 | Flute3 mf St | Orche |
| 1882 | Flute3 mf St Offset | Orche |
| 1883 | Flute3 ff St | Orche |
| 1884 | Flute3 ff St Offset | Orche |
| 1885 | Flute3 Sw St | Orche |
| 1886 | Flute3 Sw St Offset | Orche |
| 1887 | Flute4 pp St | Orche |
| 1888 | Flute4 pp St Offset | Orche |
| 1889 | Flute4 mp St | Orche |
| 1890 | Flute4 mp St Offset | Orche |
| 1891 | Flute4 mf St | Orche |
| 1892 | Flute4 mf St Offset | Orche |
| 1893 | Flute4 ff St | Orche |
| 1894 | Flute4 ff St Offset | Orche |
| 1895 | Flute4 Sw St | Orche |
| 1896 | Flute4 Sw St Offset | Orche |
| 1897 | Flute4 NV pp St | Orche |
| 1898 | Flute4 NV pp St Offset | Orche |
| 1899 | Flute4 NV mp St | Orche |
| 1900 | Flute4 NV mp St Offset | Orche |
| 1901 | Flute4 NV mf St | Orche |
| 1902 | Flute4 NV mf St Offset | Orche |
| 1903 | Flute4 NV ff St | Orche |
| 1904 | Flute4 NV ff St Offset | Orche |
| 1905 | Flute4 NV Sw St | Orche |
| 1906 | Flute4 NV Sw St Offset | Orche |
| 1907 | Flute4 Stac pp St | Orche |
| 1908 | Flute4 Stac mp St | Orche |
| 1909 | Flute4 Stac mf St | Orche |
| 1910 | Flute4 Stac ff St | Orche |
| 1911 | Flute4 Stac Sw St | Orche |
| 1912 | Flute4 Flutter St | Orche |
| 1913 | Piccolo1 | Orche |
| 1914 | Piccolo1 Offset | Orche |
| 1915 | Piccolo2 St | Orche |
| 1916 | Piccolo2 L | Orche |
| 1917 | Piccolo2 R | Orche |
| 1918 | Piccolo2 St+ | Orche |
| 1919 | Piccolo2 L+ | Orche |
| 1920 | Piccolo2 R+ | Orche |
| 1921 | Piccolo2 St- | Orche |
| 1922 | Piccolo2 L- | Orche |
| 1923 | Piccolo2 R- | Orche |
| 1924 | Piccolo2 St Offset | Orche |
| 1925 | Piccolo2 L Offset | Orche |
| 1926 | Piccolo2 R Offset | Orche |
| 1927 | Piccolo3 pp St | Orche |
| 1928 | Piccolo3 pp St Offset | Orche |
| 1929 | Piccolo3 mp St | Orche |
| 1930 | Piccolo3 mp St Offset | Orche |
| 1931 | Piccolo3 mf St | Orche |
| 1932 | Piccolo3 mf St Offset | Orche |
| 1933 | Piccolo3 ff St | Orche |
| 1934 | Piccolo3 ff St Offset | Orche |
| 1935 | Piccolo3 Sw St | Orche |
| 1936 | Piccolo3 Sw St Offset | Orche |
| 1937 | Piccolo4 pp St | Orche |
| 1938 | Piccolo4 pp St Offset | Orche |
| 1939 | Piccolo4 mp St | Orche |
| 1940 | Piccolo4 mp St Offset | Orche |
| 1941 | Piccolo4 mf St | Orche |
| 1942 | Piccolo4 mf St Offset | Orche |
| 1943 | Piccolo4 ff St | Orche |
| 1944 | Piccolo4 ff St Offset | Orche |
| 1945 | Piccolo4 Sw St | Orche |
| 1946 | Piccolo4 Sw St Offset | Orche |
| 1947 | Piccolo4 NV pp St | Orche |
| 1948 | Piccolo4 NV pp St Offset | Orche |
| 1949 | Piccolo4 NV mp St | Orche |
| 1950 | Piccolo4 NV mp St Offset | Orche |
| 1951 | Piccolo4 NV mf St | Orche |
| 1952 | Piccolo4 NV mf St Offset | Orche |
| 1953 | Piccolo4 NV ff St | Orche |
| 1954 | Piccolo4 NV ff St Offset | Orche |
| 1955 | Piccolo4 NV Sw St | Orche |
| 1956 | Piccolo4 NV Sw St Offset | Orche |
| 1957 | Piccolo4 Stac pp St | Orche |
| 1958 | Piccolo4 Stac mp St | Orche |
| 1959 | Piccolo4 Stac mf St | Orche |
| 1960 | Piccolo4 Stac ff St | Orche |
| 1961 | Piccolo4 Stac Sw St | Orche |
| 1962 | Breath One Shot | Orche |
| 1987 | Recorder | Other |
| 1988 | Recorder Offset | Other |
| 1989 | Bottle | Other |
| 1990 | Ocarina | Other |
| 1991 | Ocarina Offset | Other |
| 1992 | Human Whistle | Other |

### Strng (360 registros extraídos)

| No. | Waveform Name | Subcategory |
|---:|---|---|
| 918 | Violin1 Non-Vib | Solo |
| 919 | Violin1 Non-Vib+ | Solo |
| 920 | Violin1 Non-Vib- | Solo |
| 921 | Violin1 Non-Vib Offset | Solo |
| 922 | Violin1 Non-Vib+ Offset | Solo |
| 923 | Violin1 Non-Vib- Offset | Solo |
| 924 | Violin1 St | Solo |
| 925 | Violin1 L | Solo |
| 926 | Violin1 R | Solo |
| 927 | Violin1 St+ | Solo |
| 928 | Violin1 L+ | Solo |
| 929 | Violin1 R+ | Solo |
| 930 | Violin1 St- | Solo |
| 931 | Violin1 L- | Solo |
| 932 | Violin1 R- | Solo |
| 933 | Violin1 St Offset | Solo |
| 934 | Violin1 L Offset | Solo |
| 935 | Violin1 R Offset | Solo |
| 936 | Violin2 1st St | Solo |
| 937 | Violin2 1st St Offset | Solo |
| 938 | Violin2 2nd St | Solo |
| 939 | Violin2 2nd St Offset | Solo |
| 940 | Viola1 St | Solo |
| 941 | Viola1 L | Solo |
| 942 | Viola1 R | Solo |
| 943 | Viola1 St+ | Solo |
| 944 | Viola1 L+ | Solo |
| 945 | Viola1 R+ | Solo |
| 946 | Viola1 St- | Solo |
| 947 | Viola1 L- | Solo |
| 948 | Viola1 R- | Solo |
| 949 | Viola1 St Offset | Solo |
| 950 | Viola1 L Offset | Solo |
| 951 | Viola1 R Offset | Solo |
| 952 | Viola2 St | Solo |
| 953 | Viola2 St Offset | Solo |
| 954 | Cello1 St | Solo |
| 955 | Cello1 L | Solo |
| 956 | Cello1 R | Solo |
| 957 | Cello1 St+ | Solo |
| 958 | Cello1 L+ | Solo |
| 959 | Cello1 R+ | Solo |
| 960 | Cello1 St- | Solo |
| 961 | Cello1 L- | Solo |
| 962 | Cello1 R- | Solo |
| 963 | Cello1 St Offset | Solo |
| 964 | Cello1 L Offset | Solo |
| 965 | Cello1 R Offset | Solo |
| 966 | Cello2 St | Solo |
| 967 | Cello2 St Offset | Solo |
| 968 | Contrabass St | Solo |
| 969 | Contrabass L | Solo |
| 970 | Contrabass R | Solo |
| 971 | Contrabass St+ | Solo |
| 972 | Contrabass L+ | Solo |
| 973 | Contrabass R+ | Solo |
| 974 | Contrabass St- | Solo |
| 975 | Contrabass L- | Solo |
| 976 | Contrabass R- | Solo |
| 977 | Contrabass St Offset | Solo |
| 978 | Contrabass L Offset | Solo |
| 979 | Contrabass R Offset | Solo |
| 980 | Solo Combi1 St | Solo |
| 981 | Solo Combi1 L | Solo |
| 982 | Solo Combi1 R | Solo |
| 983 | Solo Combi1 St+ | Solo |
| 984 | Solo Combi1 L+ | Solo |
| 985 | Solo Combi1 R+ | Solo |
| 986 | Solo Combi1 St- | Solo |
| 987 | Solo Combi1 L- | Solo |
| 988 | Solo Combi1 R- | Solo |
| 989 | Solo Combi1 St Offset | Solo |
| 990 | Solo Combi1 L Offset | Solo |
| 991 | Solo Combi1 R Offset | Solo |
| 992 | Solo Combi2 St | Solo |
| 993 | Solo Combi2 L | Solo |
| 994 | Solo Combi2 R | Solo |
| 995 | Solo Combi2 St Offset | Solo |
| 996 | Solo Combi2 L Offset | Solo |
| 997 | Solo Combi2 R Offset | Solo |
| 998 | Solo Combi3 St | Solo |
| 999 | Solo Combi3 L | Solo |
| 1000 | Solo Combi3 R | Solo |
| 1001 | Solo Combi3 St Offset | Solo |
| 1002 | Solo Combi3 L Offset | Solo |
| 1003 | Solo Combi3 R Offset | Solo |
| 1004 | Solo Spiccato Combi | Solo |
| 1005 | Solo Spiccato Combi+ | Solo |
| 1006 | Solo Spiccato Combi- | Solo |
| 1015 | CinemaStr Vn p St | Ensem |
| 1016 | CinemaStr Vn mf St | Ensem |
| 1017 | CinemaStr Vn f St | Ensem |
| 1018 | CinemaStr Vn Legato p St | Ensem |
| 1019 | CinemaStr Vn Legato mf St | Ensem |
| 1020 | CinemaStr Vn Legato f St | Ensem |
| 1021 | CinemaStr Vn Spic mf St | Ensem |
| 1022 | CinemaStr Vn Spic mf St Offset | Ensem |
| 1023 | CinemaStr Vn Spic f St | Ensem |
| 1024 | CinemaStr Vn Spic f St Offset | Ensem |
| 1025 | CinemaStr Vn Trem St | Ensem |
| 1026 | CinemaStr Va p St | Ensem |
| 1027 | CinemaStr Va mf St | Ensem |
| 1028 | CinemaStr Va f St | Ensem |
| 1029 | CinemaStr Va Legato p St | Ensem |
| 1030 | CinemaStr Va Legato mf St | Ensem |
| 1031 | CinemaStr Va Legato f St | Ensem |
| 1032 | CinemaStr Va Spic mf St | Ensem |
| 1033 | CinemaStr Va Spic mf St Offset | Ensem |
| 1034 | CinemaStr Va Spic f St | Ensem |
| 1035 | CinemaStr Va Spic f St Offset | Ensem |
| 1036 | CinemaStr Va Trem St | Ensem |
| 1037 | CinemaStr Va Trem Legato St | Ensem |
| 1038 | CinemaStr Vc p St | Ensem |
| 1039 | CinemaStr Vc mf St | Ensem |
| 1040 | CinemaStr Vc f St | Ensem |
| 1041 | CinemaStr Vc Legato p St | Ensem |
| 1042 | CinemaStr Vc Legato mf St | Ensem |
| 1043 | CinemaStr Vc Legato f St | Ensem |
| 1044 | CinemaStr Vc Spic mf St | Ensem |
| 1045 | CinemaStr Vc Spic mf St Offset | Ensem |
| 1046 | CinemaStr Vc Spic f St | Ensem |
| 1047 | CinemaStr Vc Spic f St Offset | Ensem |
| 1048 | CinemaStr Vc Trem St | Ensem |
| 1049 | CinemaStr Vc Trem Legato St | Ensem |
| 1050 | CinemaStr Cb mf St | Ensem |
| 1051 | CinemaStr Cb f St | Ensem |
| 1052 | CinemaStr Cb Legato mf St | Ensem |
| 1053 | CinemaStr Cb Legato f St | Ensem |
| 1054 | CinemaStr Cb Spic f St | Ensem |
| 1055 | CinemaStr Cb Spic f St Offset | Ensem |
| 1056 | CinemaStr Cb Spic ff St | Ensem |
| 1057 | CinemaStr Cb Spic ff St Offset | Ensem |
| 1058 | Ensemble Mix | Ensem |
| 1059 | Ensemble Mix St | Ensem |
| 1060 | Ensemble Mix L | Ensem |
| 1061 | Ensemble Mix R | Ensem |
| 1062 | Ensemble Mix St Offset | Ensem |
| 1063 | Ensemble Mix L Offset | Ensem |
| 1064 | Ensemble Mix R Offset | Ensem |
| 1065 | Ensemble Mute St | Ensem |
| 1066 | Ensemble Mute | Ensem |
| 1067 | Ensemble Mute- | Ensem |
| 1068 | Ensemble Mute St Offset | Ensem |
| 1069 | Ensemble Mute Offset | Ensem |
| 1070 | Ensemble Mute- Offset | Ensem |
| 1071 | Hard Ensemble St | Ensem |
| 1072 | Hard Ensemble St+ | Ensem |
| 1073 | Hard Ensemble St- | Ensem |
| 1074 | Hard Ensemble L | Ensem |
| 1075 | Hard Ensemble L+ | Ensem |
| 1076 | Hard Ensemble L- | Ensem |
| 1077 | Hard Ensemble R | Ensem |
| 1078 | Hard Ensemble R+ | Ensem |
| 1079 | Hard Ensemble R- | Ensem |
| 1080 | Hard Ensemble St Offset | Ensem |
| 1081 | Hard Ensemble L Offset | Ensem |
| 1082 | Hard Ensemble R Offset | Ensem |
| 1083 | OrchStrgs Soft St | Ensem |
| 1084 | OrchStrgs Soft St+ | Ensem |
| 1085 | OrchStrgs Soft St- | Ensem |
| 1086 | OrchStrgs Soft L | Ensem |
| 1087 | OrchStrgs Soft L+ | Ensem |
| 1088 | OrchStrgs Soft L- | Ensem |
| 1089 | OrchStrgs Soft R | Ensem |
| 1090 | OrchStrgs Soft R+ | Ensem |
| 1091 | OrchStrgs Soft R- | Ensem |
| 1092 | OrchStrgs Soft St Offset | Ensem |
| 1093 | OrchStrgs Soft L Offset | Ensem |
| 1094 | OrchStrgs Soft R Offset | Ensem |
| 1095 | OrchStrgs Med St | Ensem |
| 1096 | OrchStrgs Med St+ | Ensem |
| 1097 | OrchStrgs Med St- | Ensem |
| 1098 | OrchStrgs Med L | Ensem |
| 1099 | OrchStrgs Med L+ | Ensem |
| 1100 | OrchStrgs Med L- | Ensem |
| 1101 | OrchStrgs Med R | Ensem |
| 1102 | OrchStrgs Med R+ | Ensem |
| 1103 | OrchStrgs Med R- | Ensem |
| 1104 | OrchStrgs Med St Offset | Ensem |
| 1105 | OrchStrgs Med L Offset | Ensem |
| 1106 | OrchStrgs Med R Offset | Ensem |
| 1107 | OrchStrgs Hard St | Ensem |
| 1108 | OrchStrgs Hard St+ | Ensem |
| 1109 | OrchStrgs Hard St- | Ensem |
| 1110 | OrchStrgs Hard L | Ensem |
| 1111 | OrchStrgs Hard L+ | Ensem |
| 1112 | OrchStrgs Hard L- | Ensem |
| 1113 | OrchStrgs Hard R | Ensem |
| 1114 | OrchStrgs Hard R+ | Ensem |
| 1115 | OrchStrgs Hard R- | Ensem |
| 1116 | OrchStrgs Hard St Offset | Ensem |
| 1117 | OrchStrgs Hard L Offset | Ensem |
| 1118 | OrchStrgs Hard R Offset | Ensem |
| 1119 | Sect Strgs Soft St | Ensem |
| 1120 | Sect Strgs Soft L | Ensem |
| 1121 | Sect Strgs Soft R | Ensem |
| 1122 | Sect Strgs Soft St+ | Ensem |
| 1123 | Sect Strgs Soft L+ | Ensem |
| 1124 | Sect Strgs Soft R+ | Ensem |
| 1125 | Sect Strgs Soft St- | Ensem |
| 1126 | Sect Strgs Soft L- | Ensem |
| 1127 | Sect Strgs Soft R- | Ensem |
| 1128 | Sect Strgs Soft St Offset | Ensem |
| 1129 | Sect Strgs Soft L Offset | Ensem |
| 1130 | Sect Strgs Soft R Offset | Ensem |
| 1131 | Sect Strgs Med St | Ensem |
| 1132 | Sect Strgs Med L | Ensem |
| 1133 | Sect Strgs Med R | Ensem |
| 1134 | Sect Strgs Med St+ | Ensem |
| 1135 | Sect Strgs Med L+ | Ensem |
| 1136 | Sect Strgs Med R+ | Ensem |
| 1137 | Sect Strgs Med St- | Ensem |
| 1138 | Sect Strgs Med L- | Ensem |
| 1139 | Sect Strgs Med R- | Ensem |
| 1140 | Sect Strgs Med St Offset | Ensem |
| 1141 | Sect Strgs Med L Offset | Ensem |
| 1142 | Sect Strgs Med R Offset | Ensem |
| 1143 | Sect Strgs Hard St | Ensem |
| 1144 | Sect Strgs Hard L | Ensem |
| 1145 | Sect Strgs Hard R | Ensem |
| 1146 | Sect Strgs Hard St+ | Ensem |
| 1147 | Sect Strgs Hard L+ | Ensem |
| 1148 | Sect Strgs Hard R+ | Ensem |
| 1149 | Sect Strgs Hard St- | Ensem |
| 1150 | Sect Strgs Hard L- | Ensem |
| 1151 | Sect Strgs Hard R- | Ensem |
| 1152 | Sect Strgs Hard St Offset | Ensem |
| 1153 | Sect Strgs Hard L Offset | Ensem |
| 1154 | Sect Strgs Hard R Offset | Ensem |
| 1155 | Sect Strgs Gliss St | Ensem |
| 1156 | Sect Strgs Gliss L | Ensem |
| 1157 | Sect Strgs Gliss R | Ensem |
| 1158 | Sect Strgs Gliss St+ | Ensem |
| 1159 | Sect Strgs Gliss L+ | Ensem |
| 1160 | Sect Strgs Gliss R+ | Ensem |
| 1161 | Sect Strgs Gliss St- | Ensem |
| 1162 | Sect Strgs Gliss L- | Ensem |
| 1163 | Sect Strgs Gliss R- | Ensem |
| 1164 | Sect Strgs Spicc St | Ensem |
| 1165 | Sect Strgs Spicc L | Ensem |
| 1166 | Sect Strgs Spicc R | Ensem |
| 1167 | Sect Strgs Spicc St+ | Ensem |
| 1168 | Sect Strgs Spicc L+ | Ensem |
| 1169 | Sect Strgs Spicc R+ | Ensem |
| 1170 | Sect Strgs Spicc St- | Ensem |
| 1171 | Sect Strgs Spicc L- | Ensem |
| 1172 | Sect Strgs Spicc R- | Ensem |
| 1173 | Tremolo Strings St | Ensem |
| 1174 | Tremolo Strings L | Ensem |
| 1175 | Tremolo Strings R | Ensem |
| 1176 | Tremolo Strings St+ | Ensem |
| 1177 | Tremolo Strings L+ | Ensem |
| 1178 | Tremolo Strings R+ | Ensem |
| 1179 | Tremolo Strings St- | Ensem |
| 1180 | Tremolo Strings L- | Ensem |
| 1181 | Tremolo Strings R- | Ensem |
| 1182 | Tremolo Strings St Offset | Ensem |
| 1183 | Tremolo Strings L Offset | Ensem |
| 1184 | Tremolo Strings R Offset | Ensem |
| 1185 | US Strings p St | Ensem |
| 1186 | US Strings p St Offset | Ensem |
| 1187 | US Strings mf St | Ensem |
| 1188 | US Strings mf St Offset | Ensem |
| 1189 | US Strings f St | Ensem |
| 1190 | US Strings f St Offset | Ensem |
| 1191 | US Strings Sw St | Ensem |
| 1192 | US Strings Sw St Offset | Ensem |
| 1193 | US Strings Spic St | Ensem |
| 1194 | Violins 1st p St | Ensem |
| 1195 | Violins 1st p St Offset | Ensem |
| 1196 | Violins 1st mf St | Ensem |
| 1197 | Violins 1st mf St Offset | Ensem |
| 1198 | Violins 1st f St | Ensem |
| 1199 | Violins 1st f St Offset | Ensem |
| 1200 | Violins 1st Sw St | Ensem |
| 1201 | Violins 1st Sw St Offset | Ensem |
| 1202 | Violins 2nd p St | Ensem |
| 1203 | Violins 2nd p St Offset | Ensem |
| 1204 | Violins 2nd mf St | Ensem |
| 1205 | Violins 2nd mf St Offset | Ensem |
| 1206 | Violins 2nd f St | Ensem |
| 1207 | Violins 2nd f St Offset | Ensem |
| 1208 | Violins 2nd Sw St | Ensem |
| 1209 | Violins 2nd Sw St Offset | Ensem |
| 1210 | Violas mp St | Ensem |
| 1211 | Violas mp St Offset | Ensem |
| 1212 | Violas mf St | Ensem |
| 1213 | Violas mf St Offset | Ensem |
| 1214 | Violas f St | Ensem |
| 1215 | Violas f St Offset | Ensem |
| 1216 | Violas Sw St | Ensem |
| 1217 | Violas Sw St Offset | Ensem |
| 1218 | Cellos p St | Ensem |
| 1219 | Cellos p St Offset | Ensem |
| 1220 | Cellos mf St | Ensem |
| 1221 | Cellos mf St Offset | Ensem |
| 1222 | Cellos f St | Ensem |
| 1223 | Cellos f St Offset | Ensem |
| 1224 | Cellos Sw St | Ensem |
| 1225 | Cellos Sw St Offset | Ensem |
| 1226 | ContBasses p St | Ensem |
| 1227 | ContBasses p St Offset | Ensem |
| 1228 | ContBasses mf St | Ensem |
| 1229 | ContBasses mf St Offset | Ensem |
| 1230 | ContBasses f St | Ensem |
| 1231 | ContBasses f St Offset | Ensem |
| 1232 | ContBasses Sw St | Ensem |
| 1233 | ContBasses Sw St Offset | Ensem |
| 1234 | Pizzicato1 St | Pizz |
| 1235 | Pizzicato1 Mn | Pizz |
| 1236 | Pizzicato2 | Pizz |
| 1237 | Pop Pizzicato | Pizz |
| 1238 | Large Pizzicato St | Pizz |
| 1239 | Large Pizzicato L | Pizz |
| 1240 | Large Pizzicato R | Pizz |
| 1241 | Large Pizzicato St+ | Pizz |
| 1242 | Large Pizzicato L+ | Pizz |
| 1243 | Large Pizzicato R+ | Pizz |
| 1244 | Large Pizzicato St- | Pizz |
| 1245 | Large Pizzicato L- | Pizz |
| 1246 | Large Pizzicato R- | Pizz |
| 1247 | Live Pizzct Soft St | Pizz |
| 1248 | Live Pizzct Soft L | Pizz |
| 1249 | Live Pizzct Soft R | Pizz |
| 1250 | Live Pizzct Soft St+ | Pizz |
| 1251 | Live Pizzct Soft L+ | Pizz |
| 1252 | Live Pizzct Soft R+ | Pizz |
| 1253 | Live Pizzct Soft St- | Pizz |
| 1254 | Live Pizzct Soft L- | Pizz |
| 1255 | Live Pizzct Soft R- | Pizz |
| 1256 | Live Pizzct Hard St | Pizz |
| 1257 | Live Pizzct Hard L | Pizz |
| 1258 | Live Pizzct Hard R | Pizz |
| 1259 | Live Pizzct Hard St+ | Pizz |
| 1260 | Live Pizzct Hard L+ | Pizz |
| 1261 | Live Pizzct Hard R+ | Pizz |
| 1262 | Live Pizzct Hard St- | Pizz |
| 1263 | Live Pizzct Hard L- | Pizz |
| 1264 | Live Pizzct Hard R- | Pizz |
| 1265 | Orchestral Harp1 | Pizz |
| 1266 | Orch Harp2 Soft St | Pizz |
| 1267 | Orch Harp2 Soft L | Pizz |
| 1268 | Orch Harp2 Soft R | Pizz |
| 1269 | Orch Harp2 Soft St+ | Pizz |
| 1270 | Orch Harp2 Soft L+ | Pizz |
| 1271 | Orch Harp2 Soft R+ | Pizz |
| 1272 | Orch Harp2 Soft St- | Pizz |
| 1273 | Orch Harp2 Soft L- | Pizz |
| 1274 | Orch Harp2 Soft R- | Pizz |
| 1275 | Orch Harp2 Med St | Pizz |
| 1276 | Orch Harp2 Med L | Pizz |
| 1277 | Orch Harp2 Med R | Pizz |
| 1278 | Orch Harp2 Med St+ | Pizz |
| 1279 | Orch Harp2 Med L+ | Pizz |
| 1280 | Orch Harp2 Med R+ | Pizz |
| 1281 | Orch Harp2 Med St- | Pizz |
| 1282 | Orch Harp2 Med L- | Pizz |
| 1283 | Orch Harp2 Med R- | Pizz |
| 1284 | Orch Harp3 p | Pizz |
| 1285 | Orch Harp3 mf | Pizz |

### SyCmp (31 registros extraídos)

| No. | Waveform Name | Subcategory |
|---:|---|---|
| 2389 | DigiBell1 | Other |
| 2390 | DigiBell2 | Other |
| 2391 | DigiBell3 | Other |
| 2392 | DigiBell4 | Other |
| 2393 | DigiBell5 | Other |
| 2394 | DigiBell6 | Other |
| 2395 | DigiBell7 | Other |
| 2396 | Trance Attack St | Stab |
| 2397 | Mini Short Attack | Stab |
| 2398 | VA Attacks1 | Stab |
| 2399 | VA Attacks2 | Stab |
| 2478 | Voc Beat The Band | Voice |
| 2479 | Voc Born Happy | Voice |
| 2480 | Voc Close Eyes | Voice |
| 2481 | Voc Complication | Voice |
| 2482 | Voc Day Life | Voice |
| 2483 | Voc DeepWater | Voice |
| 2484 | Voc Desperation | Voice |
| 2485 | Voc Destiny | Voice |
| 2486 | Voc Dreamin Offset U | Voice |
| 2487 | Voc Enjoying This | Voice |
| 2488 | Voc Feel Good | Voice |
| 2489 | Voc Forbidden Dreams | Voice |
| 2490 | Voc Freezing Cold | Voice |
| 2491 | Voc Infinity | Voice |
| 2492 | Voc Love Is Blind | Voice |
| 2493 | Voc Mystery | Voice |
| 2494 | Voc Reality | Voice |
| 2495 | Voc Revolution | Voice |
| 2496 | Voc Sweeping | Voice |
| 2497 | Voc Yesterday | Voice |

### SynLd (73 registros extraídos)

| No. | Waveform Name | Subcategory |
|---:|---|---|
| 2299 | CS80 Saw | Analg |
| 2300 | CS80 Square | Analg |
| 2301 | CS80 Sine | Analg |
| 2302 | CS15 Saw | Analg |
| 2303 | CS15 Square | Analg |
| 2304 | CS15 Triangle | Analg |
| 2305 | Sync Lead1 | Analg |
| 2306 | Sync Lead2 | Analg |
| 2307 | Sync Lead3 | Analg |
| 2308 | Sync Lead4 | Analg |
| 2309 | Sync Lead5 | Analg |
| 2310 | Sync LFO | Analg |
| 2311 | P5 SawDown 0 dg | Analg |
| 2312 | P5 SawDown 180 dg | Analg |
| 2313 | P5 SawDown PhaseRndm | Analg |
| 2314 | P5 SawUp 0 dg | Analg |
| 2315 | P5 SawUp 90 dg | Analg |
| 2316 | P5 SawUp 180 dg | Analg |
| 2317 | P5 SawUp 270 dg | Analg |
| 2318 | OB Saw | Analg |
| 2319 | Saw | Analg |
| 2320 | 1o1 Saw | Analg |
| 2321 | 1o1 Sub | Analg |
| 2322 | Saw Square | Analg |
| 2323 | Square Saw | Analg |
| 2324 | Mg Ramp | Analg |
| 2325 | P10-1 | Analg |
| 2326 | P10-2 | Analg |
| 2327 | P10-3 | Analg |
| 2328 | P25-1 | Analg |
| 2329 | P25-2 | Analg |
| 2330 | P50-1 | Analg |
| 2331 | P50-2 | Analg |
| 2332 | Tri Wave | Analg |
| 2333 | Sine | Analg |
| 2334 | Heterodyning | Analg |
| 2335 | Ring Mod | Digi |
| 2336 | FM Square | Digi |
| 2337 | FM Shaper | Digi |
| 2338 | FM Metal1 | Digi |
| 2339 | FM Metal2 | Digi |
| 2340 | Formant Ring Osc | Digi |
| 2341 | Log Spectrum1 | Digi |
| 2342 | Log Spectrum2 | Digi |
| 2347 | FM Tubular Bass | Digi |
| 2348 | FM Funk | Digi |
| 2349 | FM Guitar | Digi |
| 2350 | FS Buzz | Digi |
| 2351 | Wet Pluck | Digi |
| 2364 | Bell1 Wave | Digi |
| 2365 | Bell2 Wave | Digi |
| 2366 | DigiVox1 | Voice |
| 2367 | DigiVox2 | Voice |
| 2368 | DigiVox3 | Voice |
| 2369 | DigiVox4 | Voice |
| 2370 | DigiVox5 | Voice |
| 2371 | Vox G2 | Voice |
| 2372 | Vox E3 | Voice |
| 2373 | DigiOsc1 | Digi |
| 2374 | DigiOsc2 | Digi |
| 2375 | DigiOsc3 | Digi |
| 2376 | DigiOsc4 | Digi |
| 2377 | DigiOsc5 | Digi |
| 2378 | DigiOsc6 | Digi |
| 2379 | DigiOsc7 | Digi |
| 2470 | Mini Brip1 | Other |
| 2471 | Mini Brip2 | Other |
| 2472 | Mini Brip3 | Other |
| 2473 | Mini Brip4 | Other |
| 2474 | Mini Brip5 | Other |
| 2475 | Mini Brip6 | Other |
| 2476 | Noise | Other |
| 2477 | Saturation | Other |

### Numeração não recuperada com segurança

441, 442, 538, 539, 581, 583, 1993, 1994, 1995, 2207, 2208, 2352, 2353, 2354, 2355, 2356, 2357, 2358, 2359, 2360, 2361, 2362, 2363, 2380, 2381, 2382, 2383, 2384, 2385, 2792, 2793, 2794, 2795, 2796, 2797, 2798, 2799, 2800, 2801, 2987, 2988, 2989, 2990, 2991, 2992, 2993, 2994, 2995, 2996, 2997, 2998, 2999, 3000, 3001, 3002, 3003, 3004, 3005, 3006, 3007, 3008, 3009, 3158, 3159, 3160, 3161, 3172, 3173, 3174, 3192, 3193, 3254, 3260, 3261, 3267, 3268, 3273, 3274, 3278, 3279, 3285, 3286, 3288, 3289, 3292, 3293, 3322, 3323, 3325, 3326, 3332, 3333, 3335, 3336, 3341, 3342, 3345, 3346, 3369, 3370, 3371, 3373, 3374, 3379, 3380, 3383, 3384, 3405, 3406, 3408, 3409, 3410, 3411, 3416, 3417, 3418, 3420, 3421, 3422, 3461, 3462, 3494, 3495, 3503, 3504, 3505, 3506, 3507, 3508, 3509, 3510, 3511, 3512, 3513, 3514, 3515, 3516, 3517, 3518, 3519, 3520, 3521, 3522, 3523, 3524, 3525, 3526, 3527, 3528, 3529, 3530, 3531, 3532, 3533, 3534, 3535, 3536, 3537, 3538, 3539, 3540, 3541, 3542, 3543, 3544, 3545, 3546, 3547, 3548, 3549, 3550, 3551, 3552, 3553, 3554, 3555, 3556, 3557, 3558, 3586, 3587, 3604, 3605, 3606, 3607, 3608, 3609, 3610, 3611, 3709, 3710, 3711, 3765, 3766, 3789, 3790, 3791, 3792, 3819, 3820, 3913, 3914, 3916, 3917, 3920, 3921, 3923, 3924, 3926, 3927, 3928, 3930, 3931, 3932, 3958, 3959, 3961, 3962, 3963, 3965, 3966, 3967, 3970, 3971, 3985, 3986, 3987, 4056, 4057, 4060, 4061, 4074, 4075, 4077, 4078, 4080, 4081, 4083, 4084, 4087, 4088, 4090, 4091, 4093, 4094, 4097, 4098, 4100, 4101, 4104, 4105, 4107, 4108, 4174, 4175, 4177, 4178, 4180, 4181, 4183, 4184, 4186, 4187, 4189, 4190, 4191, 4193, 4194, 4195, 4197, 4198, 4199, 4204, 4205, 4207, 4208, 4209, 4257, 4258, 4260, 4261, 4262, 4264, 4265, 4266, 4268, 4269, 4270, 4272, 4273, 4274, 4276, 4277, 4278, 4280, 4281, 4282, 4284, 4285, 4287, 4288, 4294, 4295, 4296, 4298, 4299, 4300, 4302, 4303, 4304, 4379, 4380, 4457, 4458, 4462, 4463, 4465, 4466, 4476, 4477, 4478, 4479, 4480, 4481, 4482, 4483, 4484, 4485, 4486, 4487, 4489, 4490, 4491, 4492, 4493, 4494, 4495, 4496, 4497, 4498, 4499, 4500, 4501, 4502, 4503, 4504, 4505, 4506, 4507, 4508, 4509, 4510, 4511, 4512, 4513, 4514, 4515, 4516, 4517, 4535, 4536, 4710, 4711, 4719, 4720, 4728, 4729, 4917, 4918, 4925, 4926, 4927, 4928, 4929, 5674, 5675, 5676, 5677, 5724, 5725, 5726, 5727, 5728, 5729, 6110, 6111, 6112, 6113, 6114, 6115, 6116, 6117, 6118, 6119, 6128, 6129, 6130, 6131, 6133, 6134, 6438, 6439, 6441, 6442, 6444, 6445, 6541, 6542, 7630, 7631, 7632, 7633, 7634, 7636, 7637, 7638, 7639, 7640, 7642, 7643, 7644, 7645, 7646

## 3. Notas de implementação

1. Use o número original da waveform, não o índice da linha Markdown.
2. Preserve os nomes conforme o PDF e valide qualquer linha truncada.
3. Confirme offsets e limites de valores no PDF antes de enviar SysEx.
4. Não presuma compatibilidade integral de tabelas MODX M e MONTAGE M sem consultar os respectivos Data Lists.

## 4. Fontes

- Yamaha, `MODX-M_data_list_En_B0.pdf`, firmware 3.00: Waveform List (p. 66–90), MIDI Data Format (p. 212 em diante), MIDI Data Table (p. 216 em diante).
- Yamaha, `MODX-M_operation_manual_Pt_C0.pdf`: manual de operação, material complementar.
