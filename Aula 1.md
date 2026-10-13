### Referencias
Site dos slides: cmosvlsi.com
Livro referencia: CMOS VLSI DESIGN: A circuits and system perspective - Neil H. E. Weste - capitulo 1 nessa aula


### Transistor 
nmos: bom gerador de 0
pmos: bom gerador de 1

pmos é um transistor maior que nmos para levar a mesma corrente (menos eficiente) **geralmente 2x um nmos**

Construir transistor tipo n: dopa todo wafer com p, faz as difusoes tipo n (source drain) e fazer o MOS (condutor e insulator)

insulador: geralmente SiO2 (dioxido de silicio)

para transistor pmos precisa de um n well (?)

Porque com tensao tão baixas do capacitor (gate - body) ele tem **campo eletrico alto**? 
**Campo eletrica tem 2 fatores**: Diferença de potencial (pequena) + espessura do isolante
Ou seja, a **espessura da** **camada de silicio é muito pequena** para ter esse campo eletrico grande.

Transistor tem funcionamento com 2 campos eletricos: vertical e horizontal
(Gate - Body e Drain - Source)

circuitos integrados envelhecem (eletrons atravessam o insulador - tunneling). O transistor fica mais lento. Geralmente quando desligar o transistor eles voltam, mas as que ficam atrapalham o transistor. 

n+ é material fortemente dopado, sem o "+" é fracamente dopado

pMOS -> ativa em 0 e desliga em 1

Vdd de transistors tem diminuido com tempo, modernos podem ser de 1V
voltagens altas em transistores modernos podem danificar eles (sao transistors menores)

em computadores atuais pode ser transistores de varios volts. CPUs usam transistores menores que usam menos

em tempos intermediarios de rise time e fall time ele faz um mini curto entre vdd e ground e gasta energia. Gasto dinamico

Metal to lightly-doped semiconductor forms poor connection called Shottky Diode:
- substrate and well tap (**entender melhor**)

**Intro to transistor/IC fabrication**
- p-substrate
- SiO2 layer
- photoresist layer
- remove photoresist with light and place acid to pass through SiO2 in the desired place
- place n-well in it.
.... Multiple others steps, check slides

**Layouts** 
Chips sao especificados como um conjunto de mascaras
Feature size f = distance betweend source and drain
- set by min width of polysillicon

**check how the process went for features sizes below light wave period**
Geralmente nao se mexe na length do transistor, mas na width se mexe ao projetar o IC

DRC - design rules check
regras de design -> espaçamentos, etc
lambda = f/2 (featuresize/2)

**Regras Conservadores**
são regras que são mais gerais (funcionam para diversas tecnologias), mas não tão eficientes quantas regras especificas do fabricador
minimum size -> sometimes called 1 unit:
$$4\lambda/2\lambda$$

![[Pasted image 20261006121726.png]]
