# Montagem na protoboard — roteiro de bancada, etapa por etapa

Doc novo (não extraído), complementa [Instalação no carro](instalacao-carro.md) §3.
Aquele doc diz **o que** é cada circuito e **por quê**; este diz **em que ordem
montar, como testar cada pedaço isolado e como juntar tudo**, com os conceitos de
eletrônica de cada etapa e a lista do que não fazer.

Os valores de componente aqui são os mesmos do `instalacao-carro.md`. Se um dia
divergirem, **o `instalacao-carro.md` vence** e este roteiro é corrigido.

---

## Como usar este roteiro

- **Uma etapa por vez, e só avança com o teste da etapa passando.** É a lógica de
  teste unitário: quando a integração falhar (e vai falhar alguma coisa), você
  sabe que cada peça funcionava sozinha, e o problema está na junção.
- Cada etapa tem o mesmo formato:
  - **Conceito**: a teoria que vale lembrar, curta
  - **Monta**: a lista de ligações
  - **Testa**: o que medir e o valor esperado
  - **Se der errado**: sintoma → causa provável
  - **❌ Não faça**: os erros clássicos daquela etapa
- Os testes com firmware usam **sketches pequenos** (Apêndice A) num projeto
  PlatformIO separado, não o firmware do P-OBC. Só nas etapas de integração (18 e
  19) entra o firmware de verdade.
- **Protoboard é bancada, não carro.** Contato de mola solta com vibração e oxida.
  Tudo que passar aqui vai pra placa perfurada soldada (§3.6 do
  `instalacao-carro.md`) antes de chegar perto do painel.

### O que a bancada prova e o que ela não prova

| A bancada prova | Só o carro prova (`instalacao-carro.md` §1.3) |
|---|---|
| Ligação certa, polaridade, pinagem | Pinagem real do chicote do TID |
| Limiar de comutação de cada circuito | Se o pino 27 da ECU é injetor cru ou saída de consumo |
| Firmware lendo cada sinal | Curva real da boia e do NTC |
| Auto-retenção ligando, segurando e soltando | Kl.15 caindo ou não na partida |
| Ripple e dropout das fontes | Load dump, picos de 70 V, ruído de alternador |

---

## 0. Antes de começar

### 0.1 Material na bancada

- 4 protoboards de 830 furos: potência, interfaces, e duas encostadas pra DevKit
  atravessar (§0.7)
- Fonte de bancada 12 V. **Ideal: ajustável com limite de corrente.** Sem limite,
  ver a dica da lâmpada em §0.4
- Multímetro, osciloscópio
- Jumpers: cores separadas pra 12 V, 5 V, 3,3 V e GND (§0.8)
- 2 chaves alavanca (toggle) — fazem o papel de **Kl.15** e de **lanterna**
- 2 pulsadores (botões R e S)
- 1 LED qualquer (carga de teste)
- Os componentes do `instalacao-carro.md` §2 — o que é de fase carro (Posi-Tap,
  conector do painel, TID usado) não entra aqui
- Uma DevKit de 38 pinos. A do protótipo serve (§4.8 do `instalacao-carro.md`), e
  as duas novas ficam guardadas pro carro

### 0.2 A protoboard por dentro

```
   + ─────────────────────────────   ─────────────────────────  trilho (rail)
   − ─────────────────────────────   ─────────────────────────  trilho
                                  ↑
            em muitas placas o trilho é CORTADO no meio — medir!

     a b c d e     f g h i j
 1   ● ● ● ● ●     ● ● ● ● ●     cada fileira de 5 (a-e) é um nó só
 2   ● ● ● ● ●     ● ● ● ● ●     a-e e f-j NÃO se ligam: o canal do meio
 3   ● ● ● ● ●     ● ● ● ● ●     separa — é onde vão os CIs DIP (PC817)
```

- **Trilho cortado no meio** é a pegadinha nº 1. Antes de usar, continuidade de
  ponta a ponta de cada trilho. Se for cortado, uma ponte de jumper no meio.
- O contato aceita perna de até ~0,8 mm. **O 1N5822 tem perna de ~1,3 mm**: forçar
  alarga o contato pra sempre. Solde dois pedaços de perna de resistor cortada nos
  terminais dele e use esses "adaptadores". Mesma coisa pro potenciômetro de 10k
  se a perna for chata e larga.
- A DevKit de 38 pinos é larga demais pra uma placa só (não sobra furo de um dos
  lados). **Atravesse a DevKit sobre duas protoboards encostadas**, cada fileira de
  pinos numa placa.
- Os módulos (LM2596, ADS1115, DS3231, GPS) vêm com furos ou pads. Solde barra de
  pinos macho neles antes de começar.

### 0.3 Lembretes de multímetro e osciloscópio

- **Tensão em paralelo, corrente em série.** Amperímetro em paralelo é curto: queima
  o fusível do multímetro (ou a trilha).
- **Ponta vermelha esquecida no borne de 10 A/mA** e a próxima medida de tensão
  vira curto. Mediu corrente → volta a ponta pro borne V/Ω na hora.
- **Não gire o seletor com as pontas no circuito.**
- **Resistência e continuidade só com o circuito desligado.** O multímetro injeta
  corrente própria; com o circuito energizado a leitura é lixo, e pode danificar.
- **Teste de diodo** (o símbolo ▷|): mostra a queda direta em volts. Silício
  ~0,6-0,7 V, Schottky ~0,2-0,3 V, LED do opto ~1,0-1,1 V, invertido = `OL`.
- **Garra de terra do osciloscópio só no GND.** A garra é ligada ao terra da
  tomada. Se o circuito também tiver referência ao terra (USB do notebook ligado na
  tomada), prender a garra num nó que não é GND é curto direto por dentro do
  osciloscópio.
- **Medindo ripple**, use a molinha de terra curta da ponta em vez da garra
  comprida: o fio longo da garra faz um laço que funciona como antena e capta o
  chaveamento do buck, e você mede ruído que não existe no circuito.

### 0.4 Ritual de energização — vale pra toda etapa

É o *smoke test* — e o nome vem literalmente daqui: ligar e ver se sai fumaça.
Repita a cada etapa, sem pular:

1. **Inspeção visual**: polaridade de cada diodo, eletrolítico, PC817 (pino 1),
   transistor (C-B-E). Confira contra o diagrama, não de memória.
2. **Teste de curto a frio**: fonte desligada, multímetro em resistência entre
   cada trilho de alimentação e o GND. Esperado: centenas de Ω pra cima (sobe
   conforme os capacitores carregam). **Perto de 0 Ω = curto, não energize.**
3. **Limite de corrente baixo** na fonte (o valor de cada etapa está nela).
4. Energiza **olhando o amperímetro da fonte**, não o circuito. Se a corrente for
   muito acima do esperado, ou a fonte entrar em limitação (CC), desliga na hora.
5. Mede as **tensões de nó esperadas** da etapa.
6. **Dedo nos componentes** (com 12 V é seguro): algo morno que não devia estar é
   sinal de curto parcial.
7. Só então segue pro teste funcional.

> **Fonte sem limite de corrente?** Ponha uma **lâmpada de 12 V 5 W** (de lanterna
> ou de placa, W5W) em série com o positivo. Com o circuito consumindo pouco, ela
> fica apagada e quase não derruba tensão. Num curto, ela acende e segura a
> corrente em ~0,4 A — você vê o defeito em vez de ouvir. É o mesmo truque da
> "lâmpada série" de bancada de eletrônica, em 12 V.

### 0.5 Regras de ouro (❌ não faça, em qualquer etapa)

- ❌ **Montar ou mexer com a fonte ligada.** Desliga, mexe, faz o ritual, liga.
- ❌ **Alimentar o display (ou qualquer periférico) pelo pino 3V3 da DevKit.** O
  AMS1117 dela não tem margem térmica pra isso (etapa 2). O 3V3 da DevKit alimenta
  **só pull-ups**.
- ❌ **USB e 5 V do buck no VIN ao mesmo tempo.** Nem toda DevKit tem diodo entre
  o 5 V do USB e o VIN: as duas fontes brigam, e uma alimenta a outra ao contrário.
  Nas etapas com USB, o jumper `5V buck → VIN` fica **fora** (§0.7).
- ❌ **12 V e 3,3 V em trilhos da mesma protoboard.** Um jumper na fileira errada e
  o ESP32 recebe 12 V. Cada protoboard tem um "mundo" só (§0.7).
- ❌ **Esquecer o GND comum.** Tensão é sempre *entre dois pontos*. Um sinal de
  12 V cuja fonte não divide o GND com o ESP32 não tem referência, e o GPIO lê
  qualquer coisa. Todo GND da bancada se encontra num ponto só.
- ❌ **Entrada flutuando.** GPIO 34, 35, 36 e 39 **não têm pull interno**. Sem o
  resistor externo, o pino é um fio solto: lê 0 e 1 aleatórios, ao sabor do ruído
  e do seu dedo. É o equivalente elétrico de variável não inicializada.
- ❌ **Confiar na pinagem de memória.** BC547 muda de fabricante pra fabricante.
  Confira cada lote (§0.6).

### 0.6 Identificar componentes antes de montar

**Pinagens** (componente de frente pra você, escrita visível, pernas pra baixo):

```
 BC547 (TO-92, face plana)        IRF9540N (TO-220)
      ┌─────┐                       ┌───────┐
      │     │                       │   ○   │ ← aba metálica = D
      └┬─┬─┬┘                       │IRF9540│   (não deixe encostar em nada)
       C B E  ← o MAIS COMUM,       └┬──┬──┬┘
                conferir abaixo      G  D  S

 PC817 (DIP-4, vista de cima; ● ou chanfro = pino 1)
             ┌─────┐
  ânodo   1 ─┤●    ├─ 4   coletor
  cátodo  2 ─┤     ├─ 3   emissor
             └─────┘
   (lado do LED)   (lado do fototransistor)
```

- **Diodos** (1N4148, 1N5822, P6KE22A, zener 1N4744A): **a faixa é o cátodo.**
- **Eletrolítico**: a faixa com "−" é o negativo; a perna longa é o positivo.
- **Cerâmico 100 nF**: marcado `104` (10 × 10⁴ pF).

**Confirmar o BC547 no multímetro** (modo diodo). Um NPN são dois diodos com o
ânodo comum na base:

| Vermelha em | Preta em | Lê |
|---|---|---|
| B | C | ~0,6-0,7 V |
| B | E | ~0,6-0,7 V (alguns mV **acima** do B-C) |
| qualquer outra combinação | | `OL` |

A perna comum às duas leituras é a base; a de leitura um pouco maior é o emissor.

**Outros testes rápidos:**

| Componente | Teste | Esperado |
|---|---|---|
| PC817 | Modo diodo, vermelha no 1, preta no 2 | ~1,0-1,1 V (multímetro de tensão de teste baixa pode dar `OL`) |
| IRF9540N | Modo diodo, vermelha no **D**, preta no **S** | ~0,5-0,6 V (o diodo de corpo). Invertido `OL`. G contra qualquer pino: `OL` |
| 1N5822 | Modo diodo | ~0,2-0,3 V — é como você distingue Schottky de silício |
| Zener 15 V / TVS | Modo diodo | ~0,7 V direto, `OL` reverso (o multímetro não chega a 15-22 V) |
| ADS1115 vs ADS1015 | Só no firmware | Etapa 11 |

**Resistores 1 % (5 faixas)** — tabela de cola, mas **o multímetro é a palavra
final** (marrom, vermelho e laranja se confundem fácil sob luz amarela):

| Valor | Faixas | Valor | Faixas |
|---|---|---|---|
| 470 Ω | amarelo violeta preto preto | 47k | amarelo violeta preto vermelho |
| 1k | marrom preto preto marrom | 100k | marrom preto preto laranja |
| 2k2 | vermelho vermelho preto marrom | 180k | marrom cinza preto laranja |
| 4k7 | amarelo violeta preto marrom | 820k | cinza vermelho preto laranja |
| 10k | marrom preto preto vermelho | 1M | marrom preto preto amarelo |
| 22k | vermelho vermelho preto vermelho | (5ª faixa marrom = 1 %, fica separada das outras) | |

### 0.7 Layout das protoboards e código de cores

Três "mundos", um por protoboard:

```
┌─ PB1 — POTÊNCIA ──────────┐  ┌─ PB2 — INTERFACES ─────────┐  ┌─ PB3+PB4 — ESP32 ──────────┐
│ trilhos: +12 V / GND       │  │ esquerda: 12 V do "carro"  │  │ DevKit atravessada nas     │
│                            │  │   (2k2, 100k, LED do opto, │  │ duas placas                │
│ fusível → 1N5822 → TVS     │  │    diodos de proteção)     │  │ trilhos: 3V3 do buck / GND │
│ → gatilho + MOSFET         │  │ canal do meio: PC817       │  │                            │
│ → 470µF → LM2596 ×2        │  │ direita: 3V3 da DevKit     │  │ ADS1115, DS3231, FRAM, GPS │
│                            │  │   (pull-ups 10k, GPIOs)    │  │ display (etapa 17)         │
└────────────────────────────┘  └────────────────────────────┘  └────────────────────────────┘
```

É a mesma regra da placa perfurada (`instalacao-carro.md` §3.6): **lado do carro
numa borda, ESP32 na outra**, e o PC817 atravessando a divisa.

| Cor do jumper | Uso |
|---|---|
| Vermelho | 12 V (Kl.30, depois do MOSFET) |
| Laranja | Kl.15 e sinais de 12 V do "carro" |
| Amarelo | 5 V |
| Branco | 3,3 V |
| Preto | GND |
| Outras | Sinais de GPIO |

**O jumper `5V buck → VIN`** fica marcado com fita (ou outra cor única). Ele só
entra nas etapas 5 e 19. Em todas as outras o ESP32 vive do USB.

**O jumper `HOLD manual`** (etapa 4 em diante): liga o ramo de HOLD do gatilho ao
3V3 da DevKit e faz o papel do firmware segurando a energia. Assim a chave Kl.15
pode ser desligada pra testar a ignição sem apagar os periféricos. Na etapa 19 ele
é trocado pelo GPIO 27 de verdade.

### 0.8 Sketches de teste — como rodar

Os sketches do Apêndice A ficam num **projeto PlatformIO separado**, pra não mexer
no firmware:

```ini
; pobc-bancada/platformio.ini
[env:esp32dev]
platform = espressif32
board = esp32dev
framework = arduino
monitor_speed = 115200
```

Cole o sketch da etapa em `pobc-bancada/src/main.cpp`, depois
`pio run -t upload && pio device monitor`.

---

## Parte A — Potência (PB1, lado 12 V)

Visão geral do que esta parte monta, de ponta a ponta
(`instalacao-carro.md` §3.5):

```
 +12 V bancada ("Kl.30") ── fusível 1A ── 1N5822 ──●── S  IRF9540N  D ──●──────────●── LM2596 5 V
                                                   │   (gatilho)        │          └── LM2596 3,3 V
                                                P6KE22A          470µF/50V + 100nF
 GND ──────────────────────────────────────────────●────────────────────●
```

### Etapa 1 — Proteção de entrada: fusível, 1N5822, TVS

**Conceito**

- **Fusível protege o fio, não o circuito.** Ele existe pra que um curto não vire
  incêndio no chicote. Quando ele abre, o estrago no circuito geralmente já
  aconteceu. Por isso é o primeiro componente depois da bateria.
- **Diodo em série contra inversão.** Diodo conduz num sentido só: bateria ao
  contrário, ele bloqueia. O preço é a queda direta. O Schottky (junção
  metal-semicondutor) cai ~0,35 V contra ~0,7-1 V de um retificador de silício.
  O contra do Schottky é a fuga reversa maior (alguns mA quente), que aqui não
  importa.
- **TVS é um zener robusto feito pra pulsos.** Três tensões no datasheet:
  - *standoff* (V_RWM, 18,8 V): abaixo dela, não conduz — os 14,4 V do alternador
    passam sem perceber;
  - *breakdown* (V_BR, ~22 V): começa a conduzir;
  - *clamping* (V_C, ≤ 30,6 V): o teto no pior pulso que ele aguenta.
  Ele fica **em paralelo** com a linha, polarizado reverso, e "desvia" o excesso
  pro GND. Se morrer, morre em curto e o fusível abre: falha segura.

**Monta (PB1)**

```
 + fonte ── porta-fusível 1A ── ânodo 1N5822 cátodo ──●── nó "S" (trilho +12 V da PB1)
                                                      │
                                         cátodo (faixa) P6KE22A
                                                      │ ânodo
 − fonte ─────────────────────────────────────────────●── trilho GND da PB1
```

**Testa** — limite da fonte: **100 mA**

Multímetro em tensão DC. "GND" é sempre o **trilho GND da PB1** (ânodo do TVS), não
o borne negativo da fonte: na inversão os dois deixam de ser a mesma coisa. Os
valores supõem a fonte em 12 V; com outra tensão, desloque junto.

*1. Polaridade certa, sem carga* — corrente da fonte ~0 (só fuga, µA):

| Ponta vermelha | Ponta preta | Esperado |
|---|---|---|
| Ânodo do 1N5822 | GND | Tensão da fonte |
| Nó S | GND | Quase igual à fonte: sem corrente, a queda do Schottky quase some (medido na bancada: 13,82 V → 13,77 V) |

*2. Polaridade certa, com carga* — resistor de 1k entre o nó S e o GND (~12 mA):

| Ponta vermelha | Ponta preta | Esperado |
|---|---|---|
| Nó S | GND | ~0,2 V a menos que a fonte |
| Ânodo do 1N5822 | Cátodo (faixa) | ~0,15-0,25 V. ~0,6 V ou mais = diodo de silício comum, não Schottky |

*3. Inversão* — desligue a fonte, **tire o resistor de 1k**, confirme que não há mais
nada ligado no nó S, troque os cabos da fonte (+ no trilho GND, − na entrada do
fusível) e ligue. Corrente esperada: ~0.

| Ponta vermelha | Ponta preta | Esperado |
|---|---|---|
| Ânodo do 1N5822 | GND | Tensão da fonte, **negativa** (~−12 V): confirma que inverteu |
| **Nó S** | **GND** | **~−0,2 a −0,5 V** |
| Ânodo do 1N5822 | Cátodo (faixa) | Quase toda a tensão da fonte, negativa: é o 1N5822 bloqueando |

O nó S não dá 0 V cravado porque a fuga do Schottky (µA) passa pelo TVS, que na
inversão fica polarizado direto. Com o resistor de 1k no lugar, a leitura cai pra
quase 0 V.

Este é o único dos três testes que prova que o **TVS está conectado**: na polaridade
certa o nó S lê o mesmo valor com ou sem ele. O grampo em ~22 V só aparece no teste
opcional abaixo.

**Ao terminar, desligue, volte os cabos pra posição certa e confira o nó S positivo**
antes de seguir. Da etapa 4 em diante há eletrolítico no circuito, e ele não tolera
inversão.

**Opcional, se a fonte passa de 22 V e tem limite de corrente:** limite em
**20 mA**, sem nada depois do nó S, suba devagar até 25 V. A tensão no nó trava em
~22 V e a fonte entra em limitação: é o TVS grampeando. Volte pra 12 V. Não faça
isso com os bucks ligados nem com limite maior: o TVS aguenta pulso, não
dissipação contínua.

**Se der errado**

| Sintoma | Causa provável |
|---|---|
| Fonte entra em limitação logo ao ligar, nó S ~0,7 V | TVS invertido (conduzindo direto) |
| Nó S em 0 V com a polaridade certa | 1N5822 invertido, ou fusível aberto/mal encaixado |
| Na inversão, nó S em ~−0,7 V ou mais negativo e fonte limitando/desarmando | 1N5822 em curto |
| Na inversão, nó S perto de −12 V, sem corrente | TVS aberto ou com mau contato |

**❌ Não faça**

- ❌ Pular o fusível "porque é só bancada". O hábito que você treina na bancada é
  o que você repete no carro.
- ❌ TVS antes do fusível: se ele entrar em curto, nada abre.
- ❌ Enfiar a perna grossa do 1N5822 na protoboard (§0.2).

---

### Etapa 2 — Ajustar os dois LM2596, fora do circuito

**Conceito**

- **Regulador linear vs chaveado.** O linear (AMS1117) é um resistor variável: a
  diferença de tensão vira calor, `P = (Vin − Vout) × I`. O AMS1117 da DevKit
  levando 5 V → 3,3 V com display + ESP32 (~0,4 A) dissipa
  `1,7 V × 0,4 A ≈ 0,7 W` num encapsulamento sem dissipador: esquenta demais.
  O **buck** (chaveado) liga e desliga a entrada em alta frequência (150 kHz no
  LM2596) e um indutor + capacitor fazem a média. Eficiência ~80-90 %: quase nada
  vira calor.
- **Conservação de energia no buck:** potência entra ≈ potência sai. 5 V × 100 mA
  na saída, a partir de 12 V, puxa ~50 mA da entrada, não 100. A corrente de
  entrada de um buck é **menor** que a de saída.
- **Dropout:** o buck precisa de entrada acima da saída com folga (~1,5-2 V no
  LM2596). Na partida (bateria a 9 V) o de 5 V ainda regula.

**Monta** — cada módulo **sozinho**, direto na fonte de bancada (fora da PB1),
**sem nada na saída**.

**Testa** — limite da fonte: **100 mA**

1. Multímetro na saída, gire o trimpot multivoltas. Costuma precisar de várias
   voltas pra mexer; se nada muda depois de ~10 voltas, gire pro outro lado.
2. Ajuste: **5,00-5,10 V** num, **3,30-3,33 V** no outro.
3. Etiquete os módulos: **5 V** e **3,3 V**, com caneta permanente na placa.
4. Teste de carga: 220 Ω na saída de 5 V (~23 mA) e 100 Ω na de 3,3 V (~33 mA).
   A tensão não deve mexer mais que alguns mV.
5. Com o osciloscópio (acoplamento AC, 20 mV/div, molinha de terra): o ripple na
   saída deve ficar na casa das dezenas de mV, em ~150 kHz.
6. Se a fonte for ajustável: baixe a entrada pra 9 V (partida) e suba pra 16 V.
   As saídas não podem mexer. Ache o ponto onde o de 5 V começa a cair (~6,5-7 V
   de entrada) — esse é o dropout.

**❌ Não faça**

- ❌ **Ligar qualquer carga antes de ajustar.** O módulo sai de fábrica com tensão
  aleatória, às vezes quase igual à entrada. 12 V no ESP32 é morte instantânea.
- ❌ Ajustar com carga ligada "pra ver funcionando". Ajuste sem carga, confirme,
  depois carregue.
- ❌ 3,3 V acima de 3,4 V "pra ter folga": o ESP32 tem máximo absoluto de 3,6 V e o
  display também é 3,3 V nominal.

---

### Etapa 3 — Auto-retenção (MOSFET + gatilho) com carga de teste

**Conceito**

- **MOSFET canal P em high-side.** Ele chaveia o lado positivo. Conduz quando a
  porta (G) fica **mais negativa que a fonte (S)**: V_GS negativo. Com V_GS = 0 ele
  está desligado. O limiar (V_th) do IRF9540N fica entre −2 e −4 V; ele está
  totalmente ligado em −10 V.
- **Por que P e não N:** um N no lado positivo precisaria da porta *acima* dos
  12 V pra conduzir (exige bomba de carga). O P só precisa da porta puxada pra
  baixo, e um transistor comum faz isso.
- **Porta é capacitor, não carga.** Em DC a porta não consome nada. Por isso
  precisa de um resistor (47k de G pra S) que *defina* o estado desligado: sem
  ele, a porta flutua com a carga que sobrou e o MOSFET fica meio ligado.
- **Por que o BC547, e não o GPIO direto na porta?** Porque com 3,3 V direto o
  MOSFET **nunca desligaria**. O que conta é a tensão da porta em relação ao S, que
  está em 12 V:

  | Porta ligada em | V_GS | MOSFET |
  |---|---|---|
  | GPIO em 0 V | −12 V | ligado |
  | GPIO em 3,3 V | −8,7 V | **ligado também** |
  | 12 V (igual ao S) | 0 V | desligado |

  E os 12 V chegariam ao GPIO pelo 47k; o pino não foi feito pra passar de ~3,6 V.
  O BC547 é uma chave pro GND comandada por pouca tensão: base em alto, ele puxa a
  porta pra baixo e o MOSFET liga; base em 0 V, ele abre, o 47k leva a porta até o S
  e o MOSFET desliga. O ESP32 só enxerga a base (~0,65 V), atrás do 10k e do diodo;
  os 12 V ficam no coletor. Em software seria um *adapter* entre o mundo de 3,3 V e
  o de 12 V.
- **O BC547 também resolve quem liga primeiro.** Ao girar a chave o ESP32 ainda está
  sem energia e não aciona nada: o Kl.15 liga o BC547 sozinho, o ESP32 acorda e
  assume pelo HOLD.
- **Divisor na porta:** com o BC547 saturado, a porta fica entre S (por 47k) e
  ~0 V (por 10k): `V_GS = −V_S × 47/57 ≈ −0,82 × V_S`. A 12 V dá −9,9 V; a 9 V
  (partida) dá −7,4 V. Ainda conduz bem.
- **Zener G-S de 15 V (1N4744A):** o máximo absoluto de V_GS é ±20 V. Num load dump a
  bateria vai a 30 V e o divisor levaria a porta a −25 V. O zener grampeia em
  15 V. A 12-14 V ele nunca conduz.
- **Diodo de corpo:** todo MOSFET de potência tem um diodo entre D e S, embutido
  na estrutura. No canal P ele aponta de D pra S. **S do lado da bateria** é o
  que mantém esse diodo reverso; invertido, ele conduz sempre e a chave nunca
  desliga.
- **Transistor como chave — saturação.** O BC547 tem três regiões: corte (sem
  corrente de base), ativa (I_C = hFE × I_B, amplificador) e saturação (I_B
  "sobrando": V_CE cai pra ~0,1-0,2 V e ele vira uma chave fechada). Pra chave,
  sempre saturação: corrente de base com folga de 5-10× sobre `I_C / hFE`. Aqui
  a base recebe ~0,2 mA e o coletor só precisa de ~0,21 mA. Satura com qualquer
  hFE.
- **"OU" de diodos na base:** Kl.15 e HOLD chegam à base cada um pelo seu
  1N4148. Qualquer um em alto liga o transistor, e um não alimenta o outro. É uma
  porta OR feita de diodos. O 100k da base pro GND garante que, sem nenhum dos
  dois, a base vá a 0 V. É ele que faz o **fail-safe** (etapa 19).

**Antes de montar: quem é quem**

*IRF9540N* — texto virado pra você, pernas pra baixo:

```
      ┌─────────┐
      │    ○    │  ← aba metálica = D
      ├─────────┤
      │ IRF9540N│  ← texto de frente
      └─┬──┬──┬─┘
        │  │  │
        1  2  3
        G  D  S
```

| Perna | Nome | Liga em |
|---|---|---|
| 1, esquerda | **G** (gate, porta) | 47k, lado **sem** faixa do zener e 10k |
| 2, meio | **D** (dreno) | Nó D: a carga |
| 3, direita | **S** (source, fonte) | Nó S (+12 V), outro lado do 47k e **faixa** do zener |

Olhando pelas costas (lado da aba) a ordem inverte: S, D, G. É o erro mais comum.

Confirme no multímetro, com o MOSFET fora da placa. Antes, encoste as três pernas
entre si por um instante: carga acumulada na porta falseia a leitura.

| Teste | Ponta vermelha | Ponta preta | Esperado |
|---|---|---|---|
| Continuidade | Aba | Meio (D) | Apita |
| Modo diodo | Meio (D) | Direita (S) | ~0,5 V: o diodo de corpo. É o que diferencia S de G |
| Modo diodo | Direita (S) | Meio (D) | `OL` |
| Modo diodo | Esquerda (G) | Meio ou direita | `OL` |

Na protoboard, cada perna vai numa **fileira numerada diferente**: as três na mesma
fileira de 5 furos ficam em curto (§0.2).

*Zener de 15 V = **1N4744A*** (1 W; o BZX55C15 é equivalente). Vidro, em geral
alaranjado, parecido com o 1N4148 só que maior. Separe pela **marcação**
(`4744A` × `4148`): no modo diodo os dois leem ~0,7 V. **Faixa no S**, outro lado no
G, em paralelo com o 47k.

*BC547* (NPN) — face plana (a do texto) virada pra você, pernas pra baixo:

```
      ┌───────┐
      │ BC547 │  ← face plana, texto de frente
      └┬──┬──┬┘
       │  │  │
       1  2  3
       C  B  E
```

| Perna | Nome | Liga em |
|---|---|---|
| 1, esquerda | **C** (coletor) | Ponta livre do 10k que vem do G do MOSFET |
| 2, meio | **B** (base) | **Faixa** dos dois 1N4148 (Kl.15 e HOLD) e 100k pro GND |
| 3, direita | **E** (emissor) | GND |

Essa ordem é a mais comum, mas há fabricante que inverte C e E: confirme cada lote,
com o transistor fora da placa.

| Teste | Ponta vermelha | Ponta preta | Esperado |
|---|---|---|---|
| Modo diodo | Meio (B) | Esquerda (C) | ~0,6-0,7 V |
| Modo diodo | Meio (B) | Direita (E) | ~0,6-0,7 V, alguns mV **acima** do B-C |
| Modo diodo | C ou E | B | `OL` |
| Modo diodo | C e E entre si, nos dois sentidos | | `OL` |

- A leitura **maior** é a do emissor. Se ela aparecer na perna esquerda, o seu é
  E-B-C: ligue pelo nome da perna, não pela posição.
- Diferença pequena demais pra decidir? Se o multímetro tem soquete **hFE**, use o
  lado NPN: na posição certa dá ~110-800; com C e E trocados, cai muito.
- Conduz com a **preta** no meio em vez da vermelha: é um PNP (BC557), não serve.
- ~0 V em qualquer par: transistor em curto, descarte.

**Monta (PB1)**

```
 nó S (+12 V) ──●──────●──────── S ┐
                │      │           IRF9540N
              [47k]  1N4744A       D ──── nó "D" (por enquanto: LED + 1k pro GND)
                │   (faixa no S)
                ●──────●──────── G ┘
                │
              [10k]
                │
                └──── coletor BC547 ── emissor ── GND

 Kl.15 (chave) ──[47k]──▷|── 1N4148 ──●──── base BC547
                                      │
 HOLD (jumper) ──[10k]──▷|── 1N4148 ──●
                                      │
                                   [100k]
                                      │
 GND ─────────────────────────────────●
```

- **Chave Kl.15:** chave alavanca ligada no **+ da fonte de bancada** (antes do
  fusível do Kl.30, como no carro, onde o Kl.15 vem por outro fusível).
- **HOLD**: por enquanto um jumper solto. Nesta etapa você o encosta num 3,3 V pra
  simular o firmware: o 3V3 da DevKit ligada no USB, com o GND da DevKit no GND da
  PB1.
- **Carga de teste** no nó D: LED + 1k pro GND (~10 mA).
- A aba do MOSFET é o D: fica em ~12 V quando ele conduz. Não deixe encostar em
  jumper.

**Testa** — limite da fonte: **100 mA**

| Situação | Nó G | V_GS (G − S) | Nó D | LED |
|---|---|---|---|---|
| Kl.15 off, HOLD solto | ≈ S | ~0 V | ~0 V | apagado |
| Kl.15 on | ~2 V | ~−9,8 V | ≈ S | aceso |
| Kl.15 off, HOLD em 3,3 V | ~2 V | ~−9,8 V | ≈ S | aceso |
| Kl.15 on → off com HOLD em 3,3 V | — | — | continua ≈ S | **continua aceso** ← é a auto-retenção |
| Solta o HOLD com Kl.15 off | ≈ S | ~0 V | cai a 0 | apaga |

Corrente da fonte com tudo ligado: ~10 mA do LED + ~0,5 mA do gatilho.

*BC547 no circuito* — ponta preta no GND, vermelha na perna:

| Situação | Base | Coletor | O que significa |
|---|---|---|---|
| Kl.15 off, HOLD solto | ~0 V | ≈ S | Cortado: chave aberta |
| Kl.15 on, ou HOLD em 3,3 V | ~0,6-0,7 V | ~0,1-0,2 V | Saturado: chave fechada |

**Se der errado**

| Sintoma | Causa provável |
|---|---|
| LED sempre aceso, mesmo sem Kl.15 nem HOLD; D ≈ S − 0,6 V | S e D trocados (diodo de corpo conduzindo) |
| LED nunca acende; V_GS fica em ~−0,7 V | Zener invertido (conduzindo direto entre S e G) |
| LED nunca acende; G ≈ S; base em 0 V | 1N4148 da base invertido, ou BC547 com C-B-E trocado |
| LED nunca acende; base ~0,65 V; coletor alto | BC547 com C e E trocados (em modo reverso o ganho cai pra quase nada) |
| D acende "fraco", MOSFET esquentando | V_GS insuficiente: G mal ligado ao 10k, ou o 47k no lugar do 10k |

**❌ Não faça**

- ❌ Tirar o 47k G-S "porque já funciona". Sem ele, o desligamento depende da
  carga que sobra na porta: ele vai desligar devagar, ou não vai.
- ❌ Testar o MOSFET direto com os bucks e o ESP32 na saída. Carga de teste
  primeiro: se algo estiver errado, um LED queima, não uma DevKit.
- ❌ Ligar o HOLD direto num GPIO sem o 10k e o diodo "pra simplificar".

---

### Etapa 4 — Fonte completa: MOSFET → 470 µF → bucks

O que muda em relação à etapa 3: no lugar do LED, o nó D passa a alimentar os
capacitores e os dois LM2596. São quatro passos (4A a 4D), cada um com seu teste. Se
algo falhar, a culpa é da última peça que entrou.

**Conceito**

- **Pra que serve o 470 µF.** O buck não puxa corrente contínua: ele puxa em
  pulsos, 150 mil vezes por segundo. O fio até a fonte (no carro, metros de chicote)
  tem indutância e não consegue entregar pulsos tão rápidos; a tensão na entrada do
  buck afundaria a cada um. O eletrolítico fica ao lado do buck e entrega o pulso; o
  fio só repõe a média. Em software, é um buffer entre um produtor lento e um
  consumidor em rajadas.
- **Pra que serve o 100 nF junto.** O eletrolítico tem resistência (ESR) e indutância
  internas, que o deixam lento pra ruído de alta frequência. O cerâmico tem as duas
  mínimas, mas guarda pouca energia. Um cobre a faixa do outro.
- **Por que 50 V num circuito de 12 V.** Num pico, o TVS da etapa 1 só segura a linha
  em ~31 V. O capacitor tem de aguentar isso com folga. E 105 °C porque o painel
  aquece no sol.
- **Inrush (corrente de partida).** Capacitor descarregado se comporta como um curto
  por um instante, até encher. O tempo depende de quanta corrente a fonte deixa
  passar: `t = C × V / I`. Com 470 µF e 12 V, são ~56 ms a 100 mA, ou ~19 ms a
  300 mA. Uma fonte que só limita passa por isso sem você notar; uma que **desarma em
  curto** pode desligar. Por isso o limite sobe nesta etapa.
- **Descarga.** Cortar o MOSFET não zera o nó D na hora: o sistema ainda vive da
  carga do capacitor por `Δt ≈ C × ΔV / I`. Esse tempo se chama *holdup*.

**Antes de montar: quem é quem**

*Eletrolítico 470 µF / 50 V* — **tem polaridade**:

```
        ┌─────────┐
        │      ▌− │
        │ 470µF▌− │  ← faixa com "−" impressa no corpo
        │  50V ▌− │
        └─┬─────┬─┘
          │     │
          │     perna curta = −  → GND
          │
          perna longa = +        → nó D
```

A faixa vale mais que o comprimento: perna já cortada engana, faixa não. **Cuidado
com o hábito dos diodos:** no diodo a faixa costuma ir pro lado positivo do circuito
(o cátodo do TVS); aqui a faixa vai no **GND**.

*Cerâmico 100 nF* — marcado `104`, sem polaridade: qualquer lado.

*Módulo LM2596* — quatro pads, um em cada canto:

| Pad | Liga em |
|---|---|
| **IN+** | Nó D |
| **IN−** | GND |
| **OUT+** | Nada ainda (só multímetro) |
| **OUT−** | Nada. Já é GND por dentro do módulo |

Leia o nome impresso na placa; não vá pela posição. Confira com os módulos fora do
circuito, em continuidade:

| Ponta vermelha | Ponta preta | Esperado |
|---|---|---|
| IN− | OUT− | Apita: é o mesmo GND |
| IN+ | IN− | Não fica apitando (um bip curto é o capacitor do módulo carregando) |
| OUT+ | OUT− | Idem |

**Onde ligar na protoboard**

O nó D recebe D do MOSFET, + do 470 µF, 100 nF e dois IN+, mais a carga de teste: não
cabe numa fileira de 5 furos. Use o **trilho vermelho do outro lado da PB1** como nó
D, e etiquete os dois:

```
 trilho vermelho 1 = nó S   (vem do 1N5822 e do TVS)
        │
        S ─ IRF9540N ─ D
                       │
 trilho vermelho 2 = nó D   (470 µF, 100 nF, IN+ dos dois bucks)

 trilhos azuis 1 e 2 = GND  (estes SIM ligados entre si por um jumper)
```

- ❗ **Os dois trilhos vermelhos nunca se encontram.** É costume ligar um no outro
  numa protoboard; aqui isso curto-circuita S com D e o P-OBC nunca mais desliga.
- Confira a continuidade ponta a ponta do trilho 2 (§0.2: pode ser cortado no meio).

**Circuito completo desta etapa**

```
 nó S ── S  IRF9540N  D ──●────────●─────────●──────────────●─────────── nó D
         (gatilho da      │        │         │              │
          etapa 3)      + │        │        IN+            IN+
                       [470µF]  [100nF]   LM2596 5 V    LM2596 3,3 V
                        − │        │        IN−            IN−
                          │        │         │              │
 GND ─────────────────────●────────●─────────●──────────────●───────────
```

Os bucks ficam **em paralelo**: os dois IN+ no nó D.

**Monta e testa** — limite da fonte: **100 mA no 4A, 300 mA do 4B em diante**

Ponta preta sempre no GND, salvo indicação. Os valores usam "≈ S" porque dependem da
sua fonte: com 12 V, o nó S fica em ~11,8 V; com 13,8 V, em ~13,5 V.

> **Entre um passo e outro:** Kl.15 off, HOLD solto, fonte desligada, e meça o
> **nó D**. Acima de 1 V, encoste um resistor de 1k entre o nó D e o GND por ~3 s. A
> fonte apagada não significa circuito descarregado.

*4A — O gatilho da etapa 3, já na PB1, ainda com LED + 1k no nó D*

Só pra provar que a mudança de protoboard não quebrou nada.

| Situação | Nó D | LED |
|---|---|---|
| Kl.15 off, HOLD solto | ~0 V | apagado |
| Kl.15 on | ≈ S | aceso |
| Kl.15 off de novo | ~0 V | apaga **na hora** |

*4B — Entram o 470 µF e o 100 nF; o LED + 1k continua*

Antes de ligar, com a fonte desligada, resistência entre nó D (vermelha) e GND
(preta): a leitura começa baixa e **sobe** — é o multímetro carregando o capacitor.
Parada perto de 0 Ω é curto.

| Situação | Nó D | LED |
|---|---|---|
| Kl.15 on | ≈ S | aceso |
| Kl.15 off | Cai aos poucos | **Apaga devagar**, em 1-2 s |

O LED se apagando devagar é o capacitor se descarregando no 1k: `τ = 1k × 470 µF ≈
0,5 s`. Se ele apaga na hora, como no 4A, o capacitor não está ligado no nó D. Depois
de ~10 s ligado, encoste o dedo no 470 µF: tem de estar **frio**.

*4C — Tira o LED + 1k; entram os bucks, um de cada vez*

Monte só o de 3,3 V, teste, desligue, descarregue, e então acrescente o de 5 V.

| Medida (Kl.15 on, nada nas saídas) | Esperado |
|---|---|
| Nó D | ≈ S |
| Vermelha no S, preta no D | < 0,05 V: MOSFET totalmente ligado |
| OUT+ do módulo de 3,3 V | 3,30-3,33 V |
| OUT+ do módulo de 5 V | 5,00-5,10 V |
| Corrente da fonte, depois do pico inicial | ~5-15 mA por módulo, ~10-30 mA com os dois. **> 50 mA: desliga e procura** |
| Kl.15 off | Os LEDs dos módulos apagam e as saídas caem em até alguns segundos |

Depois, com carga: 100 Ω entre OUT+ e GND no de 3,3 V e 220 Ω no de 5 V, os mesmos da
etapa 2. As saídas não devem mexer mais que alguns mV, e a corrente da fonte sobe só
~20 mA, embora as cargas somem ~56 mA: é o buck trocando tensão por corrente.

*4D — O circuito se segura sozinho*

Até aqui o HOLD vinha de um 3,3 V de fora. Agora ele vem da fonte que o próprio MOSFET
alimenta: é a auto-retenção de verdade, só que sem firmware pra soltar. A DevKit fica
**fora** deste teste.

1. Fonte desligada: ligue o jumper HOLD (entrada do 10k) no **OUT+ do módulo de
   3,3 V**.
2. Siga a sequência:

| Passo | Ação | Esperado | Por quê |
|---|---|---|---|
| 1 | Liga a fonte, Kl.15 off | Tudo apagado | Sem 3,3 V não há HOLD; sem HOLD não há 3,3 V |
| 2 | Kl.15 on | Tudo liga | A chave dá a partida |
| 3 | Kl.15 off | **Continua ligado** | O 3,3 V segura o BC547, que segura o MOSFET, que alimenta o 3,3 V |
| 4 | Puxa o jumper HOLD | Tudo apaga | É o que o firmware fará com o GPIO 27 |
| 5 | Recoloca o jumper HOLD | Continua apagado | Só a chave religa |

É um latch: Kl.15 é o *set*, soltar o HOLD é o *reset*. O passo 5 é o mais importante:
prova que o P-OBC não volta sozinho e não drena a bateria.

**Com o osciloscópio: medir o holdup**

1. Deixe as cargas de 100 Ω e 220 Ω nas saídas e o HOLD solto.
2. Pontas em ×10, as duas garras no GND. Canal 1 no nó D, 5 V/div; canal 2 no OUT+ de
   3,3 V, 1 V/div. Os dois em acoplamento DC.
3. Base de tempo em 50 ms/div. Trigger no canal 1, borda de **descida**, nível ~10 V,
   modo single.
4. Kl.15 on, arme o single, Kl.15 off.

O nó D desce em rampa enquanto os 3,3 V ficam retos, e só caem quando o nó D chega a
~4,5-5 V. O **holdup** é o tempo entre o nó D começar a cair e os 3,3 V começarem a
cair: da ordem de 100 ms com essas cargas, bem mais sem elas. Anote o valor (a etapa
20 pede).

**Ao terminar:** tire as cargas e o jumper HOLD do OUT+, e deixe os módulos no lugar. A
etapa 5 parte daqui.

**Se der errado**

| Sintoma | Causa provável |
|---|---|
| Fonte desarma ao ligar a Kl.15, mas o 4A funcionava | Inrush. Suba o limite pra 500 mA. Se **ainda** desarmar, não é inrush: é curto, eletrolítico invertido ou IN+/IN− trocados |
| Liga e desliga repetidamente | Fonte entrando em limitação a cada tentativa: mesmo caso acima |
| 470 µF morno ou estufado | Invertido. Desligue já e **descarte**, mesmo que pareça bom |
| Nó D ≈ S, mas OUT+ em 0 V | IN− sem GND, ou IN e OUT trocados |
| OUT+ diferente do ajuste da etapa 2 | Trimpot esbarrado: reajuste sem carga |
| Nó D nunca desliga | Trilhos vermelhos 1 e 2 ligados entre si, ou jumper HOLD esquecido |
| Nó D com 1-3 V sobrando depois de desligar | Normal: abaixo de ~4 V os bucks param e quase nada descarrega o capacitor |
| 4D apaga no passo 3 | HOLD não chega na base: jumper no lugar errado ou 1N4148 do HOLD invertido |

**❌ Não faça**

- ❌ **Eletrolítico invertido.** Esquenta, estufa e pode estourar. Confira a faixa de
  "−" duas vezes, e não fique com o rosto em cima na primeira energização.
- ❌ **IN+ e IN− trocados.** O 1N5822 protege da fonte invertida, não do módulo ligado
  ao contrário depois dele: o LM2596 queima.
- ❌ Descarregar o capacitor com chave de fenda ou jumper. Faísca, e castiga o
  capacitor e o contato da protoboard. Use o resistor de 1k.
- ❌ Pôr o 470 µF **antes** do MOSFET: ele ficaria pendurado na bateria o tempo todo.
- ❌ Ligar os bucks em série (saída de um na entrada do outro).
- ❌ Juntar OUT+ do 5 V com OUT+ do 3,3 V, nem por um instante.
- ❌ Ligar a DevKit agora. Ela só entra na etapa 5, com as duas saídas já conferidas.

---

### Etapa 5 — Primeiro boot do ESP32 na fonte (sem USB)

**Conceito**

- O ESP32 recebe 5 V no pino **5V/VIN**; o AMS1117 da própria DevKit faz os
  3,3 V dele. Esse AMS1117 alimenta **só o ESP32** (e pull-ups). Display e
  periféricos saem do buck de 3,3 V.
- **GND comum entre as duas fontes** (buck de 3,3 V e AMS1117): sinais vão de um
  domínio pro outro e precisam da mesma referência.

**Monta**

1. **Pelo USB, antes**, grave na DevKit um blink simples (LED no GPIO 2,
   500 ms). Desconecte o USB.
2. Jumper `5V buck → VIN` (o marcado) e GND do buck → GND da DevKit.

**Testa** — limite da fonte: **300 mA**

| Medida | Esperado |
|---|---|
| Kl.15 on | LED da DevKit piscando |
| Corrente da fonte | ~30-60 mA a 12 V (o ESP32 sem WiFi) |
| Pino 3V3 da DevKit | 3,3 V (vindo do AMS1117) |

**Ao terminar: tire o jumper `5V buck → VIN`.** Daqui até a etapa 19 o ESP32 vive
no USB.

**❌ Não faça**

- ❌ Plugar o USB com o jumper VIN ainda no lugar (§0.5).
- ❌ Ligar o 3,3 V do buck no pino 3V3 da DevKit "pra ajudar o AMS1117". Dois
  reguladores em paralelo brigam pra decidir a tensão.

---

## Parte B — Entradas digitais (PB2, ESP32 no USB)

**Configuração de bancada a partir daqui:** ESP32 no USB, jumper VIN fora, jumper
**HOLD manual** do ramo de HOLD do gatilho pro 3V3 da DevKit (§0.7). Ordem de
ligar: **Kl.15 on → pluga o USB**. Com o HOLD manual, a Kl.15 pode ser desligada
à vontade pra testar a ignição e a PB1 continua alimentando os periféricos.

Sketch: **A.1** (monitor de entradas) — imprime uma linha por segundo:

```
IGN ON  FAROL off R off S off | INJ   0/s larg      0 us | VSS     0 Hz
```

### Etapa 6 — Circuito A: ignição no GPIO 13

**Conceito**

- **Optoacoplador:** um LED e um fototransistor na mesma caixa, sem ligação
  elétrica entre os dois lados. A luz do LED vira corrente de base do
  fototransistor. É um tradutor de nível (12 V entra, 3,3 V sai) e uma barreira
  contra transiente. No P-OBC o GND do carro e o do ESP32 são o mesmo, então **não
  há isolamento galvânico de verdade**; o ganho é tradução + proteção.
- **CTR** (current transfer ratio) = `I_coletor / I_LED`. O PC817C garante
  200-400 %. O pull-up de 10k pede só 0,33 mA; com ~5 mA no LED, a sobra é enorme
  mesmo com envelhecimento e calor.
- **Pull-up e coletor aberto:** o fototransistor só sabe *puxar pra baixo*. Quem
  leva o pino pra cima é o resistor de 10k. Saída **active-low**: 12 V presente →
  GPIO em LOW. É o que o `PowerState` já espera.
- **1N4148 antiparalelo ao LED:** o LED do PC817 aguenta só ~6 V reverso. Um
  transiente negativo passa pelo 1N4148 em vez de furar o LED.
- **RC na saída:** 10k × 100 nF = **τ de 1 ms**. Espinhos mais curtos que isso
  somem. Debounce de verdade (50 ms) fica no firmware.

**Monta (PB2)**

```
 Kl.15 (chave) ──[2k2]──●──── PC817 pino 1        3V3 DevKit ──[10k]──●──── GPIO 13
                        │                                              │
                     1N4148 (cátodo em cima)                           ├──── PC817 pino 4
                        │                                              │
 GND ───────────────────●──── PC817 pino 2                          [100nF]
                                                                       │
                                                   GND ────────────────●──── PC817 pino 3
```

O PC817 vai no **canal do meio** da PB2: pinos 1-2 do lado 12 V, 3-4 do lado
3,3 V.

**Testa**

| Medida | Kl.15 off | Kl.15 on |
|---|---|---|
| Tensão no LED (pino 1 − pino 2) | 0 | ~1,1 V |
| Corrente no LED (amperímetro em série com o 2k2) | 0 | ~4,9 mA a 12 V |
| GPIO 13 | 3,3 V | ~0,1-0,2 V |
| Sketch A.1 | `IGN off` | `IGN ON` |

**Experiência de limiar** (fonte ajustável, numa saída separada ou com cuidado na
própria): alimente a entrada do circuito A com tensão variável a partir de 0 V.
O GPIO vira LOW com ~2 V de entrada. Isso é o LED pedindo seus ~1 V mais a queda
no 2k2 pra uma fração de mA, multiplicada pelo CTR. Vale anotar: é o número que
vai decidir se o farol (etapa 7) é detectado com o dimmer no mínimo.

**Se der errado**

| Sintoma | Causa provável |
|---|---|
| LED do opto em ~0,7 V em vez de ~1,1 V, GPIO sempre alto | 1N4148 no mesmo sentido do LED, roubando a corrente |
| GPIO sempre alto, LED em 0 V | PC817 girado (pino 1 do lado errado) |
| GPIO sempre baixo | Pinos 3 e 4 trocados, ou 100 nF em curto |
| Leitura oscilando | Pull-up de 10k fora do nó |

**❌ Não faça**

- ❌ Tirar o 2k2 "porque o LED é de entrada". Sem resistor, 12 V num LED são
  centenas de mA: morte instantânea.
- ❌ Ligar o pull-up no 3,3 V do buck. Pull-up vai no 3V3 da DevKit, o mesmo
  domínio do pino que ele puxa.

---

### Etapa 7 — Circuito A: farol no GPIO 35

**Conceito**

- Mesmo circuito, outro pino. A diferença: **GPIO 35 não tem pull-up interno.**
  Sem o 10k externo, o pino flutua.
- No carro, o pino 4 do TID carrega a **iluminação dimerizada**: a tensão (ou o
  PWM) muda com a rodinha do painel. Com o dimmer no mínimo, a entrada pode ficar
  abaixo do limiar que você anotou na etapa 6, e o farol "some". A bancada mostra
  se isso pode acontecer; o carro diz se acontece (`instalacao-carro.md` §1.3).

**Monta (PB2)** — igual à etapa 6, com GPIO 35 no lugar do 13, e a entrada vindo
de um **"dimmer" de bancada**:

```
 +12 V ── chave LANTERNA ── pot 10k, ponta 1
                            pot 10k, ponta 2 ── GND
                            pot 10k, cursor  ── nó ILUM ──[2k2]── PC817 pino 1 (circuito A → GPIO 35)
```

(O nó ILUM também vai alimentar o canal A3 do ADS1115 na etapa 15.)

**Testa**

| Situação | Sketch A.1 |
|---|---|
| Lanterna off | `FAROL off` |
| Lanterna on, pot no máximo | `FAROL ON` |
| Lanterna on, girando o pot pra baixo | Em algum ponto (~2 V no nó ILUM) volta a `off` — o mesmo limiar da etapa 6 |

**Opcional — e se o pino 4 for PWM?** Com o gerador da etapa 9 ligado ao nó ILUM
(saída do gerador no lugar do cursor), a ~200 Hz, o `FAROL` pisca. Trocar o
100 nF por **10 µF** (τ = 100 ms) faz a saída virar uma média e a leitura
estabiliza. É a alternativa de hardware ao filtro por firmware do
`instalacao-carro.md` §3.1.

**❌ Não faça**

- ❌ Esquecer o 10k no 35 e concluir que "o opto está com defeito".

---

### Etapa 8 — Botões R e S, e mapeamento da alavanca

**Conceito**

- **Pull-up interno + chave pro GND:** o GPIO 25/26 tem pull-up interno
  (~45 kΩ). O botão fecha pro GND → LOW = apertado.
- **Bounce:** o contato mecânico quica durante alguns ms ao fechar. Cada quique é
  uma borda. O firmware (`Buttons.cpp`) filtra; o osciloscópio mostra. Mesma
  palavra e mesma ideia do *debounce* de evento de UI.

**Monta (PB3)**: pulsador entre GPIO 25 e GND; outro entre GPIO 26 e GND.

**Testa**

1. Sketch A.1: `R ON` / `S ON` enquanto apertado.
2. **Bounce no osciloscópio:** ponta no GPIO 25, trigger na descida, single-shot,
   1 ms/div. Aperte. Você vai ver de uma a dezenas de bordas nos primeiros ms. É
   por isso que nenhuma leitura de botão pode ser "um digitalRead e pronto".

**Mapear a alavanca do limpador (bancada, multímetro, sem energia)**

É uma medida do `instalacao-carro.md` §1.3 que não precisa do carro:

1. Continuidade entre todos os pares de pinos do conector, em repouso. Anote.
2. Aperte/gire cada controle e repita. Anote quais pares fecham.
3. Se um par mostrar **resistência** (não 0 Ω) que muda com o botão, a alavanca
   usa escada de resistores num fio só → vai pra um canal do ADS1115, não pra GPIO.
4. O que **não** dá pra saber na bancada: se o comum vai à massa ou ao 12 V.
   Isso fica pro carro.

**❌ Não faça**

- ❌ Ligar o botão entre GPIO e 3,3 V com pull-up ligado: apertar não muda nada,
  e você vai achar que o botão está ruim.

---

### Etapa 9 — Gerador de pulsos de 12 V (equipamento de bancada)

Não é parte do P-OBC: é a ferramenta que simula injeção e VSS pra testar o
circuito B. O ESP32 gera pulsos de 3,3 V num pino livre, e um BC547 os converte
pra 12 V.

**Por que não ligar o GPIO direto no circuito B:** o circuito B tem limiar de
~3,6 V de propósito (etapa 10). Um pulso de 3,3 V **não deve** passar por ele.
Esse é, aliás, o primeiro teste da etapa 10.

**Monta (PB2, num canto do lado 12 V)**

```
                         +12 V
                           │
                         [4k7]
                           │
                           ●──── SAÍDA 12 V (→ entrada do circuito B)
                           │
 GPIO 4 ──[4k7]─────── base BC547 "gerador"
                           │ emissor
 GND ──────────────────────●
```

- **GPIO 4** é do display (SW-SPI do ST7701S). Nesta etapa o display **não está
  ligado**; se estiver, desligue o fio do GPIO 4 do display.
- **O gerador inverte:** GPIO alto → transistor saturado → saída em 0 V. O
  circuito B também inverte. **Duas inversões se cancelam**: a largura que o
  sketch mede no GPIO 34 tem que ser a mesma que ele gera no GPIO 4. É o teste de
  sanidade embutido.

**Testa**: osciloscópio na SAÍDA 12 V com o sketch A.1 rodando
(`GEN_PERIOD_US = 100000`, `GEN_HIGH_US = 3000`): pulsos para 0 V de 3 ms a cada
100 ms, alto em ~12 V.

---

### Etapa 10 — Circuito B: injeção no GPIO 34, VSS no GPIO 36

**Conceito**

- **Alta impedância:** o circuito puxa < 0,15 mA da linha. Um sinal (diferente de
  uma linha de alimentação) é gerado por uma saída fraca. Carregá-lo distorce o
  próprio sinal e pode alterar o que o painel ou a ECU leem.
- **Limiar por divisor + V_BE:** o transistor só conduz quando a base passa de
  ~0,65 V. Com o divisor 100k/22k na frente, isso acontece com
  `0,65 × 122/22 ≈ 3,6 V` na entrada. Ignora o "baixo sujo" de um driver de ECU
  (0,5-1,5 V) e pega 5 V e 12 V.
- **V_BE cai ~2 mV/°C:** quente, o limiar desce (~3 V a 85 °C). Projetar com
  margem pros dois lados é o que dá robustez.
- **Pico indutivo:** ao fechar, a bobina do injetor tenta manter a corrente e a
  tensão sobe até ~60-70 V (`V = L × di/dt`, di/dt enorme). Com 100k em série,
  isso vira ~0,7 mA na base: inofensivo. O 1N4148 da base pro GND segura picos
  negativos.
- **Sem capacitor na saída, de propósito:** um RC aqui atrasaria a borda e a
  largura de pulso medida ficaria errada. Quem filtra é o firmware (ou o PCNT).
- **Tempo de armazenamento:** um transistor saturado demora alguns µs pra sair da
  saturação. A largura medida pode diferir alguns µs da gerada: isso é física, não
  bug.
- **Interrupção e `volatile`:** a ISR roda "por cima" do `loop()`, como outra
  thread. `volatile` obriga o compilador a ler a variável da memória a cada acesso
  (não de um registrador em cache), e a seção crítica (`portENTER_CRITICAL`) é o
  `lock` do C#: garante que o `loop()` copie `contagem` e `largura` sem a ISR
  mudar uma delas no meio da cópia.

**Monta (PB2)** — dois circuitos iguais:

```
 entrada ──[100k]──●──────●──── base BC547
                   │      │
                 [22k]  1N4148  (cátodo na base, ânodo no GND)
                   │      │
 GND ──────────────●──────●──── emissor BC547

 3V3 DevKit ──[10k]──●──── GPIO 34 (injeção) / GPIO 36 (VSS)
                     │
                     └──── coletor BC547
```

Ligue a SAÍDA 12 V do gerador **nas duas entradas** ao mesmo tempo.

**Testa**

| Teste | Como | Esperado |
|---|---|---|
| Estático baixo | Entrada no GND | GPIO 3,3 V |
| Estático 12 V | Entrada no +12 V | GPIO ~0,1 V; base ~0,65-0,7 V |
| **Limiar — 3,3 V não passa** | Entrada no 3V3 da DevKit | GPIO continua **alto** |
| Limiar — 5 V passa | Entrada na saída do buck de 5 V | GPIO **baixo** |
| Limiar exato (fonte ajustável) | Subir a entrada a partir de 0 V | Vira em ~3,4-3,8 V |
| Modo injeção (A.1: 100000 / 3000) | Gerador ligado | `INJ  10/s larg ~3000 us` |
| Modo VSS (A.1: 2000 / 1000) | Gerador ligado | `VSS ~500 Hz` (≈ 112 km/h a 16000 pulsos/km) |
| Osciloscópio | Canal 1 no GPIO 4, canal 2 no GPIO 34 | Mesma forma, mesma fase (as duas inversões) |

Jitter de dezenas de µs na largura medida é do gerador por software, não do
circuito.

**Se der errado**

| Sintoma | Causa provável |
|---|---|
| GPIO nunca desce, base em ~0,6 V fixa | 1N4148 da base invertido (conduz direto e rouba a corrente) |
| GPIO nunca desce, base em 0 V | 100k e 22k trocados (o limiar foi pra ~27 V) |
| GPIO leitura aleatória | Pull-up de 10k faltando (34 e 36 não têm pull interno) |
| Largura medida = período − largura gerada | Uma inversão a mais ou a menos: o gerador ou o circuito B ligado errado |

**❌ Não faça**

- ❌ Trocar o circuito B por um divisor "porque é mais simples". Divisor não
  aguenta o pico de 70 V do pior caso e carrega o sinal.
- ❌ Imprimir ou fazer qualquer coisa demorada dentro da ISR. ISR é anotar e sair.

---

## Parte C — Barramento I²C e entradas analógicas (PB3)

Sketch: **A.2** (varredura I²C + ADS1115 + DS3231).

### Etapa 11 — I²C: DS3231, ADS1115, FRAM

**Conceito**

- **I²C** são dois fios compartilhados por todos: SDA (dado) e SCL (clock). Cada
  dispositivo tem um **endereço de 7 bits**: é um barramento, não ponto a ponto.
  Dois módulos no mesmo endereço = conflito, como duas aplicações na mesma porta.
- **Dreno aberto + pull-up:** nenhum dispositivo nunca *empurra* a linha pra
  cima, todos só puxam pra baixo. Os pull-ups levam pra cima. Por isso dá pra
  vários falarem no mesmo fio sem curto. Cada módulo traz pull-ups próprios, e
  eles ficam **em paralelo**: ZS-042 (4k7) + ADS1115 (10k) + FRAM (10k) ≈ 2,4 kΩ →
  ~1,4 mA no nível baixo, dentro do limite de 3 mA.
- **Capacitância limita o comprimento:** cada cm de fio é capacitância que o
  pull-up tem de carregar a cada borda. I²C é pra dentro da caixa, nunca em cabo
  até o para-choque.

**Prepare o DS3231 (ZS-042) antes de ligar:** o módulo tem um circuito de recarga
(resistor de 200 Ω, marcado `201`, em série com um diodo) feito pra pilha
recarregável LIR2032. Com CR2032 (não recarregável), **desolde o resistor de
200 Ω**. A 3,3 V a corrente de carga é quase zero (3,3 − 0,7 = 2,6 V < 3 V da
pilha), mas se alguém um dia alimentar o módulo em 5 V, a CR2032 recebe ~4,3 V —
e pilha de lítio não recarregável sob carga pode vazar ou estufar.

**Monta (PB3)** — todos os módulos com VCC no **3,3 V do buck**, GND comum:

| Módulo | SDA | SCL | Extras |
|---|---|---|---|
| DS3231 | GPIO 21 | GPIO 22 | CR2032 no suporte |
| ADS1115 | GPIO 21 | GPIO 22 | ADDR no GND → 0x48 |
| FRAM MB85RC256V (opcional) | GPIO 21 | GPIO 22 | A0-A2 no GND → 0x50; WP no GND |

**Testa**

| Teste | Esperado |
|---|---|
| Varredura | `0x48` (ADS1115), `0x50` (FRAM), `0x57` (EEPROM do ZS-042), `0x68` (DS3231). Alguns FRAMs respondem também em `0x7C` (endereço reservado de ID): normal |
| Relógio | Segundos avançando a cada linha |
| `OSF` (oscillator stop flag) do DS3231 | Pode vir `1` na primeira vez: indica que o relógio já parou alguma vez (pilha nova, nunca configurado). Depois que o firmware acertar a hora, desligar e religar tem de manter `0` e o relógio andando — a pilha segurou |
| **ADS1115 de verdade?** | Depois de ~20 leituras o sketch diz se os 4 bits de baixo já variaram. ADS1015 (12 bits) vendido como 1115 devolve esses bits **sempre em zero** (`instalacao-carro.md` §2.6) |

**Se der errado**

| Sintoma | Causa provável |
|---|---|
| Varredura não acha nada | SDA/SCL trocados, GND não comum, ou módulos sem alimentação |
| Acha 0x57 e 0x68 mas não 0x48 | ADS1115 sem VCC, ou ADDR solto (sem pull-down no módulo) |
| Varredura trava | Uma linha presa em LOW: um módulo mal alimentado segurando o barramento |

**❌ Não faça**

- ❌ Pôr o FRAM em 0x57: briga com a EEPROM do ZS-042.
- ❌ Alimentar os módulos pelo 3V3 da DevKit: a regra vale pra eles também.

---

### Etapa 12 — ADS1115 A0: voltímetro

**Conceito**

- **ADC:** converte tensão em número. **Resolução** = em quantos degraus a faixa é
  dividida. ADS1115 com **PGA** (ganho programável) em ±4,096 V: 32768 degraus de
  **125 µV** (single-ended só usa a metade positiva, então são 15 bits úteis).
- **PGA tem que caber o sinal inteiro:** o divisor entrega até 2,44 V; a faixa de
  ±2,048 V **cortaria** a leitura acima de ~13,4 V de bateria — exatamente o
  alternador. Por isso ±4,096 V. E a entrada nunca pode passar de VDD + 0,3 V
  (3,6 V), não importa o PGA.
- **Divisor resistivo:** `Vout = Vin × R2 / (R1 + R2)`. 1M/180k: 16 V → 2,44 V.
  Fator de volta: `× 1180/180 = × 6,556`.
- **Impedância de saída do divisor** = `R1 ∥ R2` ≈ 152 kΩ. O ADS1115 tem entrada de
  capacitor chaveado com impedância de alguns MΩ: carrega o divisor em ~2-3 %. O
  100 nF no pino alimenta o capacitor de amostragem a cada conversão, e a
  calibração contra o multímetro absorve o resto. Regra de bolso: a carga deve
  ser ≥ 10× a impedância da fonte, senão o erro deixa de ser desprezível.
- **RC:** 152 kΩ × 100 nF ≈ 15 ms. Ruído de alternador e ignição some.

**Monta**: nó D (depois do MOSFET, `instalacao-carro.md` §3.3) → 1M → **A0**,
com 180k de A0 pro GND e 100 nF de A0 pro GND.

**Testa**

| Medida | Esperado |
|---|---|
| Multímetro no pino A0 | `V_D × 0,1525` (12 V no nó D → ~1,83 V) |
| Sketch A.2, `BAT` | O mesmo do multímetro no nó D, dentro de ~2-3 % |
| Fonte variando 9 → 16 V | Acompanha, sem saturar no topo |

Anote o fator de correção (`multímetro / BAT`). É a calibração física que o
`CLAUDE.md` §3.2 pede.

**❌ Não faça**

- ❌ Ligar o divisor no Kl.30 (antes do MOSFET): no carro vira consumo permanente
  de ~12 µA.
- ❌ PGA em ±2,048 V "pra ter mais resolução".

---

### Etapa 13 — ADS1115 A1: boia (circuito completo de bancada)

**Conceito**

- **Reostato vs potenciômetro:** potenciômetro usa os 3 terminais (divisor);
  reostato usa só 2 (cursor + uma ponta) e vira resistência variável. A boia do
  carro é um reostato pro GND.
- No carro, o painel alimenta a boia por uma fonte de corrente desconhecida e lê a
  tensão no meio. Na bancada, o resistor de 470 Ω 1 W faz esse papel.
- **Potência:** `P = V²/R`. Com a "boia" em 38 Ω, o 470 Ω leva 23,6 mA e dissipa
  ~0,26 W. Num de 1/4 W ia esquentar além do limite; por isso 1 W.

**Monta** (`instalacao-carro.md` §3.3):

```
 +12 V ──[470Ω 1W]──●──[1M]──┬──────────┬──── A1
                    │        │          │
              trimpot 500Ω [820k]    [100nF]
              (cursor + uma ponta)      │
 GND ───────────────●────────┴──────────┘
```

**Testa** (com o trimpot medido no multímetro, desligado do circuito):

| Trimpot | Nó (antes do 1M) | Pino A1 |
|---|---|---|
| 38 Ω (cheio) | ~0,90 V | ~0,40 V |
| 283 Ω (vazio) | ~4,51 V | ~2,03 V |

O sketch A.2 calcula a resistência da "boia" a partir da leitura (precisa da
tensão real da fonte em `V12_MEDIDO`): tem de bater com o que o multímetro mediu
no trimpot. Isso fecha o laço: o firmware recupera a grandeza física, não só a
tensão.

**❌ Não faça**

- ❌ Trimpot no 0 Ω por muito tempo com 470 Ω de 1/4 W: 0,31 W nele.
- ❌ Tratar 820k como valor final. O R2 do carro sai da medida no painel
  (`instalacao-carro.md` §1.3).

---

### Etapa 14 — ADS1115 A2: NTC de temperatura externa

**Conceito**

- **NTC** (negative temperature coefficient): a resistência **cai** quando a
  temperatura sobe, de forma exponencial. A curva é descrita por Steinhart-Hart:
  `1/T = A + B·ln(R) + C·(ln R)³` (T em kelvin). Três medidas (gelo fundente,
  ambiente contra termômetro, água morna) dão A, B e C — calibração física, não
  tabela de fórum.
- **Divisor com o NTC embaixo** (do nó pro GND): no carro o pino 7 do TID (NTC−)
  pode ser a própria massa (`instalacao-carro.md` §1.3). Assim o circuito serve
  dos dois jeitos.
- **Sensibilidade máxima quando R_ref ≈ R_NTC no meio da faixa** de interesse. Por
  isso o R_ref definitivo é o valor E24 mais próximo do que o NTC do carro medir a
  ~25 °C.
- **Auto-aquecimento:** a corrente que passa no NTC o esquenta. Com 10k + 10k em
  3,3 V são ~0,27 mW, desprezível. Não usar R_ref pequeno "pra ter mais sinal".
- **Medida ratiométrica:** o ADS1115 tem referência interna; a tensão do divisor
  vem do buck de 3,3 V. Erro de 1 % nos 3,3 V vira ~0,25 °C. Medir os 3,3 V reais
  e pôr em `V33_MEDIDO` já corrige o grosso.

**Monta**

```
 3,3 V buck ──[R_ref 10k]──●──[10k]──┬──── A2
                           │         │
                     "NTC" (bancada:  [100nF]
                      pot 10k como    │
                      reostato)       │
 GND ──────────────────────●─────────┘
```

O 10k em série + 100 nF no pino protegem a entrada do cabo longo que vem do
para-choque (ESD, ruído). O erro que o 10k causa é desprezível frente à entrada
de MΩ do ADS.

**Testa**: ajuste o pot em alguns valores medidos no multímetro (2k, 5k, 10k,
20k — o NTC sai do circuito pra medir). O sketch calcula `NTC` em Ω e deve bater
com o multímetro dentro de ~1 %. A conversão pra °C só existe depois de medir o
NTC do carro.

**❌ Não faça**

- ❌ NTC no 3,3 V da DevKit: o divisor usa a mesma referência da conta. Fonte e
  conta no mesmo trilho.

---

### Etapa 15 — ADS1115 A3: nível do dimmer

**Monta**: nó ILUM (etapa 7) → 1M → **A3**, 180k de A3 pro GND, 100 nF de A3 pro
GND. O mesmo divisor do voltímetro (até 16 V).

**Testa**: girando o pot do dimmer, o sketch A.2 mostra `ILUM` acompanhando o
multímetro no nó ILUM. Junto com a etapa 7, você tem as duas leituras que o
backlight vai usar: "farol aceso?" (GPIO 35, digital) e "quanto?" (A3, analógico).

Se no carro o pino 4 for PWM, o 100 nF vira 10 µF ou mais (τ = 152k × 10 µF ≈
1,5 s), pra A3 ler a média.

---

## Parte D — GPS e display

### Etapa 16 — GPS NEO-8M

**Conceito**

- **UART:** dois fios, cada um num sentido. **TX de um vai no RX do outro**
  (cruzado). Sem clock: os dois lados precisam combinar a velocidade (**baud**).
  Baud errado = bytes de lixo, como abrir um arquivo com encoding errado.
- Linha UART em repouso fica em **HIGH**.
- **Back-powering (alimentação fantasma):** todo pino de CI tem diodos de proteção
  pro VCC. Se o ESP32 está ligado e o GPS não, o GPIO 15 em HIGH alimenta o GPS
  *pelo pino RX*, através desses diodos. O módulo fica meio ligado, em estado
  indefinido. O 1k em série limita essa corrente — é a proteção barata do
  `instalacao-carro.md` §3.4.

**Monta (PB3)**

```
 3,3 V buck ──●──── VCC do GPS          GPIO 15 (TX) ──[1k]──── RX do GPS
              │                         GPIO 39 (RX) ────────── TX do GPS
           [100nF]
              │
 GND ─────────●──── GND do GPS
```

Antena com o patch **virado pra cima**, perto da janela. Gota de cola quente no
u.FL depois de encaixado — ele solta à toa.

**Testa** — sketch **A.3** (passagem direta pra serial):

| Resultado | Significado |
|---|---|
| Linhas `$GNRMC,...`, `$GNGGA,...` legíveis | Link bom |
| `$GNRMC,,V,,,,...` (campos vazios, `V`) | Link bom, **sem fix**: falta céu. Normal dentro de casa |
| Lixo (`ÿ⸮⸮`) | Baud errado: troque `GPS_BAUD` entre 9600 e 38400 (o firmware do P-OBC configura 38400 e isso fica gravado no receptor) |
| Nada | TX/RX trocados (o clássico), ou GPS sem alimentação |
| LED do módulo piscando a 1 Hz | Tem fix |

**❌ Não faça**

- ❌ Puxar o GPIO 15 pra baixo com qualquer resistor: é strapping
  ([pinout](pinout.md)).
- ❌ Pendurar o GPS no 3V3 da DevKit.

---

### Etapa 17 — Display LT7680

**Conceito**

- **SPI:** clock (SCK), dado de ida (MOSI), dado de volta (MISO) e um
  chip-select (CS) por dispositivo. Rápido (MHz), por isso fios curtos.
- **Pinos de strapping:** o ESP32 lê alguns pinos no instante do reset pra decidir
  o modo de boot. O GPIO 2 (backlight) é um deles. Por isso o BL_CONTROL continua
  no hard-tie de 3,3 V até a mudança planejada (`instalacao-carro.md` §4.4).

**Monta**: os 9 sinais exatamente como na tabela do [pinout](pinout.md) (18, 23,
19, 5, 16, 14, 17, 4, 2) e **VCC do breakout no 3,3 V do buck**. Desligue o
gerador da etapa 9 do GPIO 4 antes.

- FPC: trava levantada, cabo com os contatos pro lado certo, cabo até o fim,
  trava fechada. Nada de força: o FPC dobra e trinca por dentro.

**Testa**: firmware do P-OBC (etapa 18). Corrente da fonte deve subir pela
corrente do backlight. Anote o valor: é o maior consumidor do sistema e define a
folga do buck de 3,3 V.

**❌ Não faça**

- ❌ **Display no 3V3 da DevKit.** Está repetido de propósito.
- ❌ Ligar o USB com a Kl.15 off e o HOLD sem segurar: o ESP32 começa o SPI com o
  display sem energia (back-powering de novo).

---

## Parte E — Integração

### Etapa 18 — Tudo junto, com o firmware do P-OBC (ESP32 no USB)

Ainda com o **HOLD manual** e o ESP32 no USB. No repositório do P-OBC:

```bash
pio run -t upload && pio device monitor
```

Ordem de ligar: **Kl.15 on → USB**. Checklist funcional:

| Subsistema | Teste | Esperado |
|---|---|---|
| Display | Boot | Splash, depois a tela de consumo |
| Botões | Tap R / Tap S | Navega entre telas |
| Botões | Hold S 1,5 s | Volta pra home |
| Debug | R + S juntos 1,2 s | Telas de debug aparecem no anel |
| GPS | Tela GPS / GPS DEBUG | Link ok, `DYN 4/4`, baud observado igual ao desejado; fix se tiver céu |
| Farol | Chave LANTERNA | LED da DevKit (GPIO 2) muda de 85 pra 20 de brilho |
| Ignição | Kl.15 off (o HOLD manual segura a energia) | Tela de resumo de viagem (`POST_TRIP_SUMMARY`), depois GRACE |
| Ignição | Kl.15 on de novo | Volta pra ACTIVE |

Injeção, VSS, voltímetro, boia e NTC ainda são simulados no firmware (flags em
`Features.h`). Os circuitos deles já estão provados pelos sketches A.1 e A.2.

---

### Etapa 19 — Auto-retenção de verdade (sem USB)

Agora o GPIO 27 substitui o HOLD manual. Sketch **A.4**.

**Conceito**

- **Fail-safe por alta impedância:** durante o reset, todo GPIO do ESP32 fica em
  alta impedância (nem alto nem baixo, desconectado). O 100k da base puxa pra 0,
  o BC547 corta, o MOSFET corta. **ESP32 morto = energia cortada**, sem o software
  precisar fazer nada.
- **Watchdog:** um `loop()` travado **não** reseta sozinho e deixaria o HOLD preso
  em HIGH. O watchdog é um temporizador que o código precisa "alimentar"
  periodicamente; se não alimentar, ele reseta o chip. Equivale a um health check
  com timeout que reinicia o serviço. É o que transforma "travou" em "resetou" e,
  pelo fail-safe acima, em "desligou".

**Parte 1 — lógica do HOLD, com USB (jumper VIN fora)**

1. Tire o jumper HOLD manual; ligue **GPIO 27 → 10k → 1N4148 → base** (o ramo de
   HOLD que já existe).
2. Grave o A.4 pelo USB. Multímetro no nó D.
3. Kl.15 on: LED fixo, nó D ≈ 12 V.
4. Kl.15 off: LED pisca rápido 5 s (o "resumo"), depois o **nó D cai** — o MOSFET
   cortou. O ESP32 continua vivo pelo USB e o LED passa a piscar devagar: é o
   aviso "soltei o HOLD e não morri", a semente do fallback de bancada
   (`CLAUDE.md` §7.2).

**Parte 2 — sistema se desligando sozinho (sem USB)**

1. Desplugue o USB. Ponha o jumper `5V buck → VIN`.
2. Kl.15 on: tudo liga.
3. Kl.15 off: 5 s piscando, **tudo apaga**. Corrente da fonte: ~0.
4. Kl.15 on de novo: tudo religa (boot novo — o power-on reset que motivou a
   auto-retenção).
5. **Fail-safe:** Kl.15 off e, durante a piscada, **segure o botão EN** da DevKit.
   Tudo tem de apagar em menos de um segundo, porque o HOLD virou alta impedância.
   Se você soltar o EN rápido e o ESP32 conseguir voltar a piscar, a energia
   guardada nos capacitores durou mais que o boot: ele solta de novo em 5 s. O que
   importa é que **nunca fica preso ligado**.

**Parte 3 (opcional) — watchdog, com USB**

No A.4, ligue `SIMULAR_TRAVAMENTO`. Com a Kl.15 off, o loop trava e, sem watchdog,
o HOLD fica preso em HIGH pra sempre (nó D continua em 12 V). Ligue
`USAR_WATCHDOG`: o monitor serial deve mostrar o watchdog disparando e o ESP32
rebootando em ~5 s. **Se o seu core só imprimir o aviso sem rebootar**, a migração
do firmware vai precisar configurar o watchdog pra reiniciar o chip
(`esp_task_wdt_init` com panic ligado) — descobrir isso é exatamente pra que serve
esse teste.

**Se der errado**

| Sintoma | Causa provável |
|---|---|
| Apaga no instante em que a Kl.15 desliga | HOLD não chega à base: GPIO 27 no lugar errado, 1N4148 do ramo invertido |
| Nunca apaga sem USB | Algo além do HOLD segura a base (o jumper HOLD manual esquecido no lugar?), ou o MOSFET está em curto |
| Reinicia em loop ao ligar | Fonte em limitação no inrush: suba o limite pra 500 mA |

**❌ Não faça**

- ❌ USB plugado com o jumper VIN no lugar (§0.5).
- ❌ Esquecer o HOLD manual no 3V3 ao passar pra parte 2: a base fica alimentada
  pela própria DevKit e o sistema nunca desliga.

---

### Etapa 20 — Checklist de fechamento e passagem pra placa perfurada

Antes de desmontar a protoboard:

- [ ] Todas as etapas 1-19 passaram
- [ ] Anotados: limiar do circuito A (etapa 6), limiar do circuito B (etapa 10),
      fator de calibração do voltímetro (etapa 12), corrente total com display
      (etapa 17), tempo de holdup (etapa 4)
- [ ] ADS1115 confirmado como 1115 (etapa 11)
- [ ] Alavanca do limpador mapeada (etapa 8)
- [ ] Foto de cada protoboard montada (referência pra placa perfurada)

**Passando pra placa perfurada** (`instalacao-carro.md` §3.6):

- **Um circuito por vez**, na mesma ordem deste roteiro. Soldou um, **roda o mesmo
  teste da etapa dele de novo** antes do próximo. Os sketches viram sua suíte de
  regressão.
- Desenhe antes (DIY Layout Creator ou papel quadriculado).
- Componentes pesados com cola; fios do chicote só por conector JST.

Com a placa soldada, o próximo passo do firmware é a migração pra auto-retenção
(`CLAUDE.md` §7.2) — o sketch A.4 é o esqueleto do que entra no `setup()` e no
`PowerState`.

---

## Apêndice A — Sketches de teste

Todos rodam no projeto `pobc-bancada` (§0.8), monitor a 115200.

### A.1 — Monitor de entradas digitais + gerador de pulsos

Etapas 6-10.

```cpp
#include <Arduino.h>

// Pinos — os mesmos do firmware (docs/pinout.md)
constexpr int PIN_IGN   = 13;  // circuito A, active-low
constexpr int PIN_FAROL = 35;  // circuito A, active-low, SEM pull interno
constexpr int PIN_R     = 25;  // botão, pull-up interno
constexpr int PIN_S     = 26;
constexpr int PIN_INJ   = 34;  // circuito B, SEM pull interno
constexpr int PIN_VSS   = 36;  // circuito B, SEM pull interno
constexpr int PIN_GEN   = 4;   // gerador da etapa 9 — só com o display DESLIGADO

// Gerador. Injeção: 100000 / 3000 (10 Hz, 3 ms). VSS: 2000 / 1000 (500 Hz, 50 %).
constexpr bool     GEN_ENABLED   = true;
constexpr uint32_t GEN_PERIOD_US = 100000;
constexpr uint32_t GEN_HIGH_US   = 3000;

// Estado compartilhado ISR <-> loop: volatile + seção crítica (o "lock")
portMUX_TYPE      g_mux        = portMUX_INITIALIZER_UNLOCKED;
volatile uint32_t g_injRiseUs  = 0;
volatile uint32_t g_injWidthUs = 0;
volatile uint32_t g_injCount   = 0;
volatile uint32_t g_vssCount   = 0;

// ISR: anota e sai. Nada de Serial aqui.
void IRAM_ATTR onInjChange() {
    const uint32_t now = micros();
    portENTER_CRITICAL_ISR(&g_mux);
    if (digitalRead(PIN_INJ) == HIGH) {
        g_injRiseUs = now;                     // começo do pulso
    } else {
        g_injWidthUs = now - g_injRiseUs;      // fim do pulso: largura
        g_injCount++;
    }
    portEXIT_CRITICAL_ISR(&g_mux);
}

void IRAM_ATTR onVssRise() {
    portENTER_CRITICAL_ISR(&g_mux);
    g_vssCount++;
    portEXIT_CRITICAL_ISR(&g_mux);
}

static const char* onOff(int pin) { return digitalRead(pin) == LOW ? "ON " : "off"; }

void setup() {
    Serial.begin(115200);
    pinMode(PIN_IGN,   INPUT_PULLUP);
    pinMode(PIN_FAROL, INPUT);                 // o 10k externo faz o pull-up
    pinMode(PIN_R,     INPUT_PULLUP);
    pinMode(PIN_S,     INPUT_PULLUP);
    pinMode(PIN_INJ,   INPUT);                 // 10k externo (circuito B)
    pinMode(PIN_VSS,   INPUT);
    pinMode(PIN_GEN,   OUTPUT);
    attachInterrupt(digitalPinToInterrupt(PIN_INJ), onInjChange, CHANGE);
    attachInterrupt(digitalPinToInterrupt(PIN_VSS), onVssRise, RISING);
}

void loop() {
    const uint32_t now = micros();             // subtração unsigned sobrevive ao wrap de 71 min

    // Gerador não bloqueante: olha o relógio e decide o estado — como um game loop.
    if (GEN_ENABLED) {
        static uint32_t genStart = 0;
        const uint32_t  t        = now - genStart;
        if (t >= GEN_PERIOD_US) {
            genStart = now;
            digitalWrite(PIN_GEN, HIGH);
        } else if (t >= GEN_HIGH_US) {
            digitalWrite(PIN_GEN, LOW);
        }
    }

    // Uma linha curta por segundo: cabe no FIFO da UART e não trava o gerador.
    static uint32_t lastPrint = 0;
    if (now - lastPrint >= 1000000) {
        lastPrint = now;
        portENTER_CRITICAL(&g_mux);            // copia tudo de uma vez, sem a ISR no meio
        const uint32_t width = g_injWidthUs;
        const uint32_t count = g_injCount;
        const uint32_t vss   = g_vssCount;
        g_injCount = 0;
        g_vssCount = 0;
        portEXIT_CRITICAL(&g_mux);
        Serial.printf("IGN %s FAROL %s R %s S %s | INJ %3lu/s larg %6lu us | VSS %5lu Hz\n",
                      onOff(PIN_IGN), onOff(PIN_FAROL), onOff(PIN_R), onOff(PIN_S),
                      (unsigned long)count, (unsigned long)width, (unsigned long)vss);
    }
}
```

### A.2 — I²C: varredura, ADS1115 e DS3231

Etapas 11-15. ADS1115 lido direto pelos registradores, sem biblioteca — fica
claro o que cada bit faz.

```cpp
#include <Arduino.h>
#include <Wire.h>

constexpr int     PIN_SDA  = 21;
constexpr int     PIN_SCL  = 22;
constexpr uint8_t ADDR_ADS = 0x48;
constexpr uint8_t ADDR_RTC = 0x68;

// Calibração de bancada — preencher com o que o MULTÍMETRO mediu
constexpr float V12_MEDIDO = 12.00f;      // fonte de bancada (alimenta a "boia")
constexpr float V33_MEDIDO = 3.30f;       // buck de 3,3 V (alimenta o divisor do NTC)
constexpr float R_REF_NTC  = 10000.0f;    // resistor de referência do NTC
constexpr float K_DIV_16V  = (1000.0f + 180.0f) / 180.0f;   // divisor 1M/180k (A0, A3)
constexpr float K_DIV_BOIA = (1000.0f + 820.0f) / 820.0f;   // divisor 1M/820k (A1)
constexpr float V_POR_LSB  = 4.096f / 32768.0f;             // PGA ±4,096 V → 125 µV

void scanBus() {
    Serial.println("Varredura I2C:");
    for (uint8_t a = 1; a < 127; a++) {
        Wire.beginTransmission(a);
        if (Wire.endTransmission() == 0) Serial.printf("  achou 0x%02X\n", a);
    }
}

// Um canal do ADS1115, single-shot, PGA ±4,096 V, 128 SPS.
int16_t adsRead(uint8_t ch) {
    const uint16_t cfg = 0x8000                        // OS: inicia uma conversão
                       | (uint16_t)((4u + ch) << 12)   // MUX: AINch contra GND
                       | (1u << 9)                     // PGA: ±4,096 V
                       | (1u << 8)                     // MODE: single-shot
                       | (4u << 5)                     // DR: 128 amostras/s
                       | 0x0003;                       // comparador desligado
    Wire.beginTransmission(ADDR_ADS);
    Wire.write(0x01);                                  // registrador de config
    Wire.write(cfg >> 8);
    Wire.write(cfg & 0xFF);
    Wire.endTransmission();
    delay(9);                                          // 1/128 s = 7,8 ms por conversão

    Wire.beginTransmission(ADDR_ADS);
    Wire.write(0x00);                                  // registrador de conversão
    Wire.endTransmission();
    Wire.requestFrom(ADDR_ADS, (uint8_t)2);
    const uint8_t hi = Wire.read();   // duas linhas de propósito: em C++ a ordem de
    const uint8_t lo = Wire.read();   // avaliação de "read() << 8 | read()" não é garantida
    return (int16_t)((hi << 8) | lo);
}

uint8_t fromBcd(uint8_t v) { return (v >> 4) * 10 + (v & 0x0F); }

void rtcPrint() {
    Wire.beginTransmission(ADDR_RTC);
    Wire.write(0x00);                                  // segundos, minutos, horas
    Wire.endTransmission();
    Wire.requestFrom(ADDR_RTC, (uint8_t)3);
    const uint8_t s = Wire.read();
    const uint8_t m = Wire.read();
    const uint8_t h = Wire.read();

    Wire.beginTransmission(ADDR_RTC);
    Wire.write(0x0F);                                  // registrador de status
    Wire.endTransmission();
    Wire.requestFrom(ADDR_RTC, (uint8_t)1);
    const uint8_t status = Wire.read();

    Serial.printf("RTC %02u:%02u:%02u OSF=%u | ",
                  fromBcd(h & 0x3F), fromBcd(m & 0x7F), fromBcd(s & 0x7F),
                  (status >> 7) & 1);
}

void setup() {
    Serial.begin(115200);
    Wire.begin(PIN_SDA, PIN_SCL);                      // 100 kHz padrão
    delay(100);
    scanBus();
}

void loop() {
    static uint8_t  lowBits = 0;
    static uint32_t rounds  = 0;

    rtcPrint();

    int16_t raw[4];
    for (uint8_t ch = 0; ch < 4; ch++) {
        raw[ch]  = adsRead(ch);
        lowBits |= raw[ch] & 0x0F;
    }
    const float v0 = raw[0] * V_POR_LSB;
    const float v1 = raw[1] * V_POR_LSB;
    const float v2 = raw[2] * V_POR_LSB;
    const float v3 = raw[3] * V_POR_LSB;

    const float bat   = v0 * K_DIV_16V;
    const float noBoia = v1 * K_DIV_BOIA;                          // tensão no nó da "boia"
    const float rBoia = 470.0f * noBoia / (V12_MEDIDO - noBoia);   // reostato pro GND
    const float rNtc  = R_REF_NTC * v2 / (V33_MEDIDO - v2);        // NTC embaixo do divisor
    const float ilum  = v3 * K_DIV_16V;

    Serial.printf("BAT %5.2f V | BOIA %.3f V (%5.1f ohm) | NTC %7.0f ohm | ILUM %5.2f V\n",
                  bat, v1, rBoia, rNtc, ilum);

    if (++rounds == 20) {
        Serial.println(lowBits != 0
            ? ">> 4 bits de baixo variaram: e ADS1115 de verdade."
            : ">> 4 bits de baixo SEMPRE zero: parece ADS1015 (12 bits) remarcado!");
    }
    delay(1000);
}
```

### A.3 — GPS: passagem direta pra serial

Etapa 16.

```cpp
#include <Arduino.h>

constexpr int      PIN_GPS_RX = 39;     // ← TX do GPS
constexpr int      PIN_GPS_TX = 15;     // → RX do GPS (pelo 1k)
constexpr uint32_t GPS_BAUD   = 9600;   // lixo na tela? tente 38400

void setup() {
    Serial.begin(115200);               // sai mais rápido do que entra: nada se perde
    Serial1.begin(GPS_BAUD, SERIAL_8N1, PIN_GPS_RX, PIN_GPS_TX);
}

void loop() {
    while (Serial1.available()) Serial.write(Serial1.read());
}
```

### A.4 — Auto-retenção

Etapa 19.

```cpp
#include <Arduino.h>

constexpr int      PIN_HOLD  = 27;
constexpr int      PIN_IGN   = 13;
constexpr int      PIN_LED   = 2;       // LED da DevKit
constexpr uint32_t RESUMO_MS = 5000;    // o "resumo de viagem" simulado

constexpr bool SIMULAR_TRAVAMENTO = false;   // parte 3: trava o loop com a chave off
constexpr bool USAR_WATCHDOG      = false;   // parte 3: liga o watchdog do loop

void setup() {
    // PRIMEIRA coisa do boot: segurar a própria energia.
    pinMode(PIN_HOLD, OUTPUT);
    digitalWrite(PIN_HOLD, HIGH);

    pinMode(PIN_IGN, INPUT_PULLUP);
    pinMode(PIN_LED, OUTPUT);
    Serial.begin(115200);
    Serial.println("boot");
    if (USAR_WATCHDOG) enableLoopWDT();
}

void loop() {
    static bool     desligando = false;
    static uint32_t desdeMs    = 0;
    const bool      chaveOn    = (digitalRead(PIN_IGN) == LOW);

    if (chaveOn) {                                  // chave ligada: LED fixo
        desligando = false;
        digitalWrite(PIN_HOLD, HIGH);
        digitalWrite(PIN_LED, HIGH);
        return;
    }

    if (SIMULAR_TRAVAMENTO) {
        Serial.println("travando com o HOLD em HIGH...");
        while (true) { }                            // loop preso: só o watchdog salva
    }

    if (!desligando) {
        desligando = true;
        desdeMs    = millis();
    }
    const uint32_t t = millis() - desdeMs;

    if (t < RESUMO_MS) {
        digitalWrite(PIN_LED, (t / 100) % 2);       // pisca rápido: "mostrando o resumo"
    } else {
        digitalWrite(PIN_HOLD, LOW);                // solta → MOSFET corta → tudo apaga
        // Se o código ainda roda aqui, a energia NÃO caiu: USB plugado,
        // MOSFET em curto ou outro caminho segurando a base. Pisca devagar.
        digitalWrite(PIN_LED, (t / 1000) % 2);
    }
}
```

---

## Apêndice B — Cola de conceitos

| Conceito | Fórmula / regra | Onde aparece |
|---|---|---|
| Lei de Ohm | `V = R × I` | Tudo |
| Potência | `P = V × I = I²R = V²/R` | 470 Ω 1 W (13), calor no AMS1117 (2) |
| Divisor | `Vout = Vin × R2 / (R1 + R2)` | Circuito B (10), voltímetro (12), boia (13), NTC (14) |
| Impedância de saída do divisor | `R1 ∥ R2 = R1·R2 / (R1 + R2)`; carga ≥ 10× | ADS1115 (12) |
| Constante RC | `τ = R × C`; 63 % em 1τ, ~99 % em 5τ; `fc = 1 / (2πRC)` | Circuito A (6), divisores (12) |
| Pull-up / dreno aberto | Quem puxa pra baixo é o dispositivo; pra cima, o resistor | Circuito A (6), I²C (11) |
| Entrada flutuante | Sem pull, o pino lê ruído | 34, 35, 36, 39 (§0.5) |
| Diodo | Silício ~0,65 V, Schottky ~0,3 V, LED ~1-2 V; faixa = cátodo | Proteções (1, 6, 10) |
| Zener / TVS | Conduz reverso acima de V_Z / V_BR; standoff < breakdown < clamping | Porta do MOSFET (3), entrada (1) |
| BJT como chave | Saturar: `I_B ≫ I_C / hFE`; V_BE ~0,65 V, −2 mV/°C | Gatilho (3), circuito B (10) |
| MOSFET P high-side | Conduz com V_GS negativo; porta capacitiva; diodo de corpo D→S | Auto-retenção (3) |
| Optoacoplador | `CTR = I_C / I_F` | Circuito A (6) |
| Buck vs linear | Linear queima `(Vin − Vout) × I`; buck ~85 % eficiente | Fontes (2) |
| Bulk vs desacoplamento | Eletrolítico pra energia, cerâmico pra alta frequência | 470 µF + 100 nF (4) |
| Holdup | `Δt ≈ C × ΔV / I` | Descarga ao cortar (4), fail-safe (19) |
| Pico indutivo | `V = L × di/dt`; diodo de roda-livre em bobina | Injetor (10), relé de reserva |
| ADC | LSB = faixa / 2ⁿ; PGA tem de caber o sinal | ADS1115 (12) |
| NTC | `1/T = A + B·ln R + C·(ln R)³` | Temperatura externa (14) |
| I²C | 7 bits de endereço, dreno aberto, curto | Barramento (11) |
| UART | TX → RX cruzado, mesmo baud, repouso em HIGH | GPS (16) |
| Back-powering | Pino ligado alimenta CI desligado pelos diodos de proteção | GPS (16), display (17) |
| `volatile` + seção crítica | Visibilidade e atomicidade entre ISR e loop | A.1 |
| Alta impedância no reset | GPIO desconectado durante o reset → fail-safe | Auto-retenção (19) |
| Watchdog | Temporizador que reseta o chip se não for alimentado | Auto-retenção (19) |
| Strapping | Pinos lidos no reset decidem o boot (0, 2, 12, 15) | GPS TX (16), backlight (17) |
