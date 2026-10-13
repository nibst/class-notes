Tem que saber passar funcoes logicas para transistors - facil. Muito resumidamente:
 - rede em paralelo -> ORs
 - rede em sequencia -> ANDs
 Entao se quisermos fazer NOR ~(A+B), ou entao ~A.~B. Colocamos rede pull up com 2 pmos em sequencia e a pulldown com 2 nmos em paralelo 
#### Transmission Gate
 Transmission gates transmitem bem a entrada![[Pasted image 20261007094915.png]]
#### Tristate
Tristates buffer prdocues Z when not enable
Transmission gate acts as tristate buffer 

![[Pasted image 20261007095354.png]]
Esses são não restauradores porque input está conectado diretamente com saída
Em circuitos restauradores tipo:
![[Pasted image 20261007095552.png]]
Os inputs são no gate, mas o output são do vcc e gnd. Ou seja o output é restaurado a um nivel padrão. Os não restauradores passam ruido adiante.

Tristate inverter é restaurador
![[Pasted image 20261007100011.png]]

#### Mux
Teve sobre mux na aula

Da pra fazer mux com tranmission gate (mas é nao restaurador/nonrestoring)
![[Pasted image 20261007100822.png]]

![[Pasted image 20261007104202.png]]
#### Latch e FFs
Foi falado de D Latch
Design do D latch
![[Pasted image 20261007104541.png]]
D flip-flop
![[Pasted image 20261007105517.png]]
#### Race Condition
- clock skew (clock chega em tempos diferente em 2 lugares)
- setup e hold time entre 2 flipflops (com combinacional no meio)
Nonoverlapping clocks pode se usar para mitigar essa race condition do clock skew (mas vamos ver os metodos da industria depois)
![[Pasted image 20261007110516.png]]

#### Gate Layout
Usa standard cells (altura igual)
![[Pasted image 20261007112104.png]]
Stick diagrams para esboçar podem ser bons
![[Pasted image 20261007112926.png]]


**Wiring tracks**
A wiring track is the space required for a wire
- 4 λ width, 4 λ spacing from neighbor = 8 λ pitch
- Transistors also consume one wiring track
**Well spacing**
![[Pasted image 20261007113742.png]]

#### Mips
Vamo ter que fazer cpu de 8 bits