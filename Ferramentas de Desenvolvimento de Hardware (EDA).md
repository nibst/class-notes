> [!abstract] Resumo
> Guia rápido para lembrar qual ferramenta utilizar em cada etapa do desenvolvimento de circuitos digitais, FPGAs e ASICs.

## 1. Qual ferramenta usar?

| Quero fazer...                                                               | Ferramenta           |
| ---------------------------------------------------------------------------- | -------------------- |
| Simular código VHDL, Verilog ou SystemVerilog                                | **Xcelium (`xrun`)** |
| Sintetizar RTL para portas lógicas de uma biblioteca ASIC                    | **Genus**            |
| Realizar posicionamento e roteamento de células ASIC                         | **Innovus**          |
| Sintetizar e implementar circuitos em FPGA                                   | **Vivado**           |
| Gerar hardware RTL a partir de algoritmos C/C++                              | **Vitis HLS**        |
| Desenhar esquemáticos e layouts de circuitos integrados                      | **Virtuoso**         |
| Simular circuitos elétricos no nível de transistores                         | **Spectre**          |
| Extrair resistências e capacitâncias parasitas                               | **Quantus**          |
| Verificar regras de fabricação (DRC) e correspondência com esquemático (LVS) | **Pegasus / Assura** |

---

## 2. Descrição das ferramentas

### Xcelium — Simulação Digital

- **Função:** verificar o comportamento funcional de circuitos descritos em HDL.
- **Linguagens:** VHDL, Verilog e SystemVerilog.
- **Uso:** executar testbenches, analisar sinais e identificar erros antes da síntese.
- **Comando principal:** `xrun`.
- **Interface gráfica:** SimVision.

```bash
# Carregar ambiente
module load cadence/xcelium/2309

# Simulação SystemVerilog
xrun -sv circuito.sv circuito_tb.sv -top circuito_tb -gui -access +rwc

# Simulação VHDL
xrun circuito.vhd circuito_tb.vhd -top circuito_tb -gui -access +rwc
```

### Genus — Síntese Lógica ASIC

- **Função:** transformar RTL em uma netlist de células de uma biblioteca tecnológica.
- **Entrada:** VHDL, Verilog ou SystemVerilog.
- **Saída:** netlist de portas lógicas e relatórios de área, timing e utilização de células.
- **Uso:** síntese de circuitos ASIC.
- **Exemplo de biblioteca:** `gsclib045`.

Etapas principais:

1. `read_libs` — carregar biblioteca tecnológica.
2. `read_hdl` — carregar código HDL.
3. `elaborate` — elaborar o circuito.
4. `syn_generic` — síntese genérica.
5. `syn_map` — mapeamento para células da biblioteca.
6. `syn_opt` — otimização.

```bash
module load cadence/genus/231
genus
```

> [!note]
> Diferentemente do Vivado, o Genus não gera bitstream para FPGA. Seu foco é a síntese lógica para ASIC.

### Innovus — Implementação Física ASIC

- **Função:** realizar a implementação física de um circuito digital ASIC.
- **Entrada:** netlist sintetizada, bibliotecas físicas e constraints.
- **Uso:** posicionamento de células (*placement*), árvore de clock (CTS), roteamento (*routing*) e análise física.
- **Saída:** layout físico do circuito.

```bash
module load cadence/innovus/231
```

### Vivado — Desenvolvimento FPGA

- **Função:** sintetizar, implementar e gerar bitstream para FPGAs AMD/Xilinx.
- **Entrada:** VHDL, Verilog ou SystemVerilog.
- **Uso:** síntese RTL, placement, routing, análise de timing e geração de bitstream.
- **Saída:** arquivo `.bit` para configurar a FPGA.

Exemplo de dispositivo: **Nexys A7-100T (Artix-7)**.

### Vitis HLS — Síntese de Alto Nível

- **Função:** transformar algoritmos C/C++ em circuitos RTL.
- **Entrada:** funções C/C++.
- **Saída:** RTL em Verilog/VHDL e relatórios de desempenho e recursos.
- **Uso:** desenvolvimento de hardware sem descrever manualmente toda a lógica RTL.

Permite otimizações como:

- `pipeline` — sobreposição da execução de operações.
- `unroll` — expansão de loops em hardware.
- `array_partition` — particionamento de arrays para maior paralelismo.

> [!note]
> O Vitis HLS gera o RTL, enquanto o Vivado pode sintetizar e implementar esse RTL na FPGA.

### Virtuoso — Projeto de Circuitos Integrados

- **Função:** desenvolver esquemáticos e layouts físicos de circuitos integrados.
- **Uso:** projeto de circuitos analógicos, digitais customizados e transistores CMOS.
- **Integração:** Spectre, Pegasus, Assura e Quantus.

```bash
module load cadence/ic/231
virtuoso
```

### Spectre — Simulação Elétrica

- **Função:** simular o comportamento elétrico de circuitos no nível de transistores.
- **Uso:** análise de tensões, correntes, atrasos e respostas analógicas.
- **Tipo de simulação:** SPICE.

```bash
module load cadence/spectre/231
```

### Quantus — Extração de Parasitas

- **Função:** extrair resistências e capacitâncias parasitas do layout.
- **Uso:** analisar como as interconexões físicas afetam o comportamento elétrico e o timing.
- **Etapa:** após o desenvolvimento do layout.

```bash
module load cadence/quantus/231
```

### Pegasus / Assura — Verificação Física

- **Função:** verificar a correção física do layout de circuitos integrados.
- **DRC (Design Rule Check):** verifica se o layout respeita as regras de fabricação.
- **LVS (Layout Versus Schematic):** verifica se o layout corresponde ao circuito descrito no esquemático.

**Pegasus:** ferramenta mais moderna de verificação física.

**Assura:** ferramenta legada com funcionalidades semelhantes.

```bash
module load cadence/pegasus/232
module load cadence/assura/41-231
```

---

## 3. Principais fluxos de desenvolvimento

### Fluxo FPGA

```text
C/C++ (opcional)
      |
      v
  Vitis HLS
      |
      v
VHDL / Verilog / SystemVerilog
      |
      v
    Vivado
      |
      +-- Síntese lógica
      |
      +-- Implementação física
      |
      +-- Análise de timing
      |
      v
Bitstream (.bit)
      |
      v
     FPGA
```

Se o circuito já estiver descrito em RTL, é possível começar diretamente pelo Vivado.

### Fluxo ASIC Digital

```text
VHDL / Verilog / SystemVerilog
       |
       v
    Xcelium
(Simulação funcional)
       |
       v
     Genus
 (Síntese lógica)
       |
       v
    Netlist
       |
       v
    Innovus
(Implementação física)
       |
       v
  Layout ASIC
```

### Fluxo de Circuitos Customizados / Analógicos

```text
     Virtuoso
   (Esquemático)
         |
         v
      Spectre
 (Simulação elétrica)
         |
         v
     Virtuoso
      (Layout)
         |
         v
 Pegasus / Assura
    (DRC e LVS)
         |
         v
      Quantus
(Extração de parasitas)
         |
         v
      Spectre
 (Simulação pós-layout)
```

---

## 4. Comandos de ambiente — `module`

O comando `module` permite carregar as configurações necessárias para acessar ferramentas instaladas no servidor.

| Comando | Função |
|---|---|
| `module avail` | Listar módulos disponíveis |
| `module list` | Mostrar módulos carregados |
| `module load nome` | Carregar um módulo |
| `module unload nome` | Descarregar um módulo |
| `module purge` | Descarregar todos os módulos |
| `which genus` | Localizar o executável do Genus |
| `which xrun` | Localizar o executável do Xcelium |

> [!important]
> `module load` não executa a ferramenta. Ele configura variáveis de ambiente, caminhos e dependências para permitir sua utilização.

## 5. Resumo para memorizar

- **Xcelium:** simular RTL.
- **Genus:** sintetizar RTL para ASIC.
- **Innovus:** implementar fisicamente ASIC.
- **Vivado:** sintetizar e implementar FPGA.
- **Vitis HLS:** transformar C/C++ em RTL.
- **Virtuoso:** desenhar circuitos e layouts.
- **Spectre:** simular eletricamente.
- **Quantus:** extrair parasitas.
- **Pegasus / Assura:** verificar layouts (DRC/LVS).

> [!tip] Diferença principal
> **Xcelium verifica se o circuito funciona.**
>
> **Genus transforma RTL em células lógicas ASIC.**
>
> **Innovus organiza essas células fisicamente.**
>
> **Vivado realiza síntese e implementação para FPGA.**