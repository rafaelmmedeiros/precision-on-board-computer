# Instalação no carro — lista de compras e circuitos de interface

Doc novo (não extraído), complementa `CLAUDE.md` §4 (Hardware). Cobre o que falta
comprar pra sair da bancada e ligar o P-OBC no Astra, e o circuito de interface de
cada sinal do carro. Pinagem continua sendo ground truth em
[pinout.md](pinout.md) — este doc só diz *como* cada fio chega até o pino.

---

## 1. Antes de comprar — o chicote do TID e o que medir

O P-OBC ocupa o lugar do TID original, então o chicote dele é o ponto de partida:
já traz alimentação, ignição, iluminação, o sensor de temperatura externa e,
provavelmente, o sinal de velocidade. **Só injeção e boia precisam de fio novo.**

### 1.1 Pinagem do conector do TID — ponto de partida, não confirmada no carro

Há dois layouts na família Opel/GM, e as cores dizem qual é o seu. Código de cores
Opel: sw preto · rt vermelho · br marrom · bl azul · ws branco · gr cinza ·
ge amarelo · gn verde.

**Layout Astra G / Corsa C (TID de 10 caracteres)** — o mais provável no Astra
brasileiro, que é derivado do Astra G. Fonte:
[Carluccio wiki](https://wiki.carluccio.de/index.php/Opel_TID).

| Pino | Função | Cor (Astra G) | Uso no P-OBC |
|---|---|---|---|
| 1 | Ignição (Kl. 15) | preto | Circuito A → GPIO 13; gatilho da auto-retenção (§3.5) |
| 2 | AA — rádio ligado (esconde a data) | branco-vermelho | — |
| 3 | +12 V permanente (Kl. 30) | vermelho | Alimentação (fusível 1 A do lado do P-OBC) |
| 4 | Iluminação noturna dimerizada | cinza-amarelo | Circuito A → GPIO 35 (farol) |
| 5 | Temperatura externa + | azul-branco | NTC original (§1.2) |
| 6 | Massa (Kl. 31) | marrom | GND |
| 7 | Temperatura externa − | azul | NTC original |
| 8 | Diagnóstico | marrom-branco | Não usar |
| 9 | SDV — velocidade (volume do rádio) | azul-vermelho | Circuito B → GPIO 36 (VSS), **se** pulsar |
| 10 | SCL (barramento do rádio) | marrom-vermelho | — |
| 11 | SDA | marrom-preto | — |
| 12 | MRQ | marrom-cinza | — |

**Layout antigo (Corsa B / Astra F, TID de 8 caracteres)**, pra comparação:
1 Kl.30 vermelho · 2 temp. · 3 massa marrom · 4 temp. − · 5 Kl.15 preto ·
6 Kl.58 (farol) cinza-verde · 7 Kl.58d cinza-preto · 8 AA · 9 SCL · 10 MRQ ·
11 SDA · 12 velocidade azul-vermelho. Fontes:
[thecorsa.co.uk](https://www.thecorsa.co.uk/forum/technical-help/tutorials/electrical-tutorials/368-mfd-tid-gid-pinout-and-schematic),
[astrasite.de](https://www.astrasite.de/mid-nachrusten/).

**Qual é o seu:** vermelho no pino 3 e preto no 1 → layout Astra G. Vermelho no 1
e preto no 5 → layout antigo. Confirmar pino a pino no multímetro de qualquer
jeito — os fóruns divergem na numeração, e nada garante que a GM do Brasil seguiu
o código de cores da Opel.

Dois cruzamentos que dão alguma confiança:

- **Azul-vermelho é velocidade nos dois layouts** (pino 9 no novo, 12 no antigo).
  Se pulsar, o VSS sai direto do chicote do TID, sem fio até o câmbio. No Astra F
  esse sinal é da ordem de 16000 pulsos/km (~900 Hz a 200 km/h); o k-factor do
  Astra brasileiro sai da calibração por GPS de qualquer forma.
- **O "fio PT/MR" do pino 27 da ECU** (`CLAUDE.md` §4.3) bate com o *sinal de
  consumo* (Verbrauchssignal) que a ECU Opel entrega ao MID — preto-marrom no
  código Opel ([astrasite.de](https://www.astrasite.de/mid-nachrusten/)). Se for
  isso, o pino 27 é uma saída da ECU feita pra computador de bordo, não o fio cru
  de um injetor: onda quadrada limpa, sem pico indutivo. O circuito B serve nos
  dois casos; o osciloscópio decide.

### 1.2 O que o chicote do TID muda na lista

- **Alimentação e ignição** vêm do conector do TID → os derivadores de fusível
  viram opcionais (só se o Kl.15 do TID cair na partida, §4.1).
- **Temperatura externa:** o carro já tem um NTC no para-choque (GM 9152245, 2
  fios) nos pinos 5/7. Reaproveitar elimina a sonda DS18B20 externa e o cabo até a
  frente do carro. O custo: o NTC é analógico e todos os pinos do ADC1 (32-39) já
  estão tomados → precisa do **ADS1115** (§2.6). Curva do NTC: medir a resistência
  em 2-3 temperaturas conhecidas (gelo fundente, ambiente contra termômetro de
  referência, água morna) e ajustar Steinhart-Hart. Medida física, não tabela de
  fórum.
- **VSS:** se o pino 9 pulsar, dispensa puxar cabo blindado até o câmbio.
- **Conector:** pra não cortar o chicote original, arrumar um **TID usado ou
  queimado** e aproveitar o conector da placa dele. Vira um adaptador
  plug-and-play, reversível.
- **Dimmer de graça:** o pino 4 carrega o nível da rodinha de iluminação do painel.
  Num canal livre do ADS1115, o backlight do P-OBC segue o dimmer do carro — que
  é o que o TID original faz, e o mínimo pra não ofuscar à noite.

### 1.3 O que medir no carro

| O quê | Como | Decide |
|---|---|---|
| Layout do conector do TID | Cores + multímetro pino a pino | Tabela do §1.1 |
| Pino 1 (Kl.15) durante a partida | Multímetro DC enquanto dá a partida | Se cair → ignição de outra linha (§4.1) |
| Pino 9 (SDV) | Hz rodando devagar, ou com a roda motriz suspensa | VSS pelo TID ou fio até o câmbio |
| Pino 4 com o dimmer em várias posições | DC e Hz | Analógico ou PWM. Se for PWM, o farol no GPIO 35 precisa de filtro (RC maior ou janela no firmware) |
| Pinos 5/7 (NTC) | Resistência com o TID desconectado; continuidade do 7 com a massa | Referência do NTC |
| Rádio original sem o TID | Ligar com o TID desconectado | Os pull-ups do barramento ficam no TID ([Carluccio](https://wiki.carluccio.de/index.php/Opel_TID)); conferir se o rádio não estranha |
| Pino 27 da ECU | Osciloscópio, ou analisador lógico depois do circuito B | Saída de consumo dedicada ou injetor cru |
| Fio da boia (no conector do painel de instrumentos) | DC com a ignição ligada | R2 do divisor (§3.3). No Astra F a boia chega no pino 7 do velocímetro, azul-preto — pista, não confirmação |
| Fios no sensor de velocidade (só se o pino 9 não servir) | Contar | 3 = Hall, circuito B serve. 2 = indutivo, precisa de comparador (LM393) |
| Tamanho do fusível (só se precisar de derivador) | Olhar | Mini, padrão ou low-profile |
| Alavanca do limpador com computador de bordo | Continuidade dos botões no conector dela; com ela montada, se o comum vai à massa ou ao 12 V | Quantos botões (a UI de hoje assume 2, R e S); fecha pra massa → GPIO com pull-up externo de 10k + 100 nF; fecha pro 12 V → circuito A; um fio com escada de resistores → canal do ADS1115. Provavelmente precisa de fio novo da coluna até o P-OBC |

Referência achada pra boia do Astra 2.0 8V Flex 2004-2011 (peça DS 2317, aftermarket):
**~38 Ω cheio, ~283 Ω vazio** ([DS](https://www.ds.ind.br/en/products/fuel-level-sensor/2317)).
Não é especificação GM — confirmar no carro.

---

## 2. Lista de compras

Coluna **Tem?** é pra você marcar o que já está na bancada. Quantidades já incluem
sobra pra erro de solda.

### 2.1 Interface de sinais

| Tem? | Item | Qtd | Usado em | Link |
|---|---|---|---|---|
| [x] | Optoacoplador **PC817C** (DIP-4) — qualquer rank serve (§3.1); EL817C / LTV-817C são equivalentes | 5 | Ignição, farol (circuito A) |  |
| [x] | Transistor **BC547C** (TO-92) — qualquer rank serve (§3.2) | 10 | Injeção, VSS (circuito B), auto-retenção (§3.5) |  |
| [x] | Diodo **1N4148** | 20 | Proteção de reverso em todos os circuitos |  |
| [x] | **Kit de resistores filme metálico 1%**, 1/4 W, sortido E24 (10 Ω–1 MΩ) | 1 kit | Tudo. Valores usados: 1k, 2k2, 10k, 22k, 100k, 180k, 1M |  |
| [x] | Capacitor cerâmico **100 nF** | 20 | Filtro nos GPIOs, desacoplamento |  |

### 2.2 Sensores e periféricos

| Tem? | Item | Qtd | Notas | Link |
|---|---|---|---|---|
| [ ] | **DS18B20 sonda à prova d'água** (inox, cabo 1-3 m) | 1 | **Não comprar agora.** Plano B da temp. externa, só se a medição reprovar o NTC original (§1.2). Atrás do para-choque/grade, longe do radiador. Temp. interna saiu do escopo (`CLAUDE.md` §7.2) |  |
| [x] | **DS3231** módulo (ZS-042) + CR2032 | 1 | Ver pegadinha §4.3 |  |
| [x] | **Alavanca do limpador** de Astra com computador de bordo | 1 | Botões do P-OBC, no lugar de pulsadores de painel. Contatos a medir (§1.3) |  |
| [ ] | Antena GPS **ativa** (SMA, cabo 1-3 m) + pigtail **u.FL → SMA** | 1 + 1 | Plano B se o teste do §4.7 reprovar o patch passivo: o LNA dentro da antena tolera ruído e cabo, e o módulo volta pra placa principal. Antes, conferir ~3 V DC no pino central do u.FL com o módulo ligado — sem essa polarização o módulo não alimenta antena ativa. Barato; pedir junto por causa do prazo |  |
| [x] | **ESP32 DevKit 38 pinos** (mesmo modelo) | 2 | Dois lacrados: um vai pro carro, outro fica de reserva. O do protótipo teve o AMS1117 queimado (§4.8) |  |

### 2.3 Fonte

O projeto da fonte é seu (§4.1) — aqui é só a lista pra não esquecer nada no pedido.

| Tem? | Item | Qtd | Notas | Link |
|---|---|---|---|---|
| [ ] | **Derivador de fusível** (tamanho conforme §1.3) | 1 | **Opcional** — só se o Kl.15 do TID cair na partida |  |
| [x] | Módulo **LM2596** ajustável, ajustado em **5 V** | 1 | ESP32 (VIN). Entrada 3-40 V. O CI é de 3 A nominais, ~2 A na prática sem dissipador; a carga real é bem menor |  |
| [x] | Módulo **LM2596** ajustável, ajustado em **3,3 V** | 1 | Display, GPS e periféricos |  |
| [x] | Diodo Schottky **1N5822** (3 A / 40 V) | 3 | Proteção contra bateria invertida, em série no Kl.30 (§3.5). O MOSFET não protege disso |  |
| [x] | TVS **P6KE22A** (DO-15, PTH, unidirecional) | 5 | Grampo de transientes no Kl.30, ~31 V no pior caso. SMBJ18A é o equivalente SMD |  |
| [x] | Capacitor eletrolítico **470 µF / 50 V, 105 °C** | 3 | Reservatório comum das duas fontes, depois do MOSFET (com um 100 nF em paralelo). **Tensão é o que importa:** 35 V é o mínimo (o TVS grampeia em até 30,6 V), 50 V é o ideal; 16 V/25 V não servem. A capacitância é flexível (220-1000 µF). 105 °C porque o painel aquece no sol. **Marcas:** japonesas são a referência — **Panasonic** (séries FR/FM/FC), **Nichicon** (PW/HE/PM), **Rubycon** (ZLH/YXF), **Nippon Chemi-Con** (KY/KZE); boas e mais baratas: **Samwha**, **Elite**, **Lelon**, **Jianghai**. Japonesa em marketplace costuma ser falsificada: comprar de distribuidor (LCSC, Mouser, Digi-Key, Farnell) ou loja de componentes conhecida |  |

As duas fontes ficam **depois do MOSFET da auto-retenção** (§3.5): com a chave
desligada e o resumo encerrado, as duas perdem a entrada e tudo apaga. Por isso o
consumo delas paradas (LED de power, chaveamento) não importa mais, e módulos
prontos servem do jeito que vêm.

### 2.4 Montagem e chicote

| Tem? | Item | Qtd | Notas | Link |
|---|---|---|---|---|
| [x] | Placa perfurada ilhada (fenolite/fibra) 7×9 cm ou maior | 2 | Uma de reserva |  |
| [x] | Barra de pinos fêmea 1×20 | 2 | ESP32 removível (soquete) |  |
| [ ] | **TID usado ou queimado** (ferro-velho, Mercado Livre) | 1 | Fonte do conector que encaixa no chicote original — adaptador sem cortar fio (§1.2) |  |
| [ ] | **Conector do painel de instrumentos, os dois lados** (sucata: painel queimado + pedaço de chicote de Astra no ferro-velho) | 1 | **Fase carro, não precisa pra bancada.** Chicote plug and play (em Y) pra derivar a boia sem cortar fio original (§4.9) |  |
| [ ] | **Posi-Tap** para fio 18-22 AWG (0,35-0,75 mm²) | 5 | **Fase carro, não precisa pra bancada.** Derivação sem cortar nem descascar onde não dá pra usar conector — fio da injeção perto da ECU (§4.9) |  |
| [ ] | **JST PH 2.0 3 pinos** (par macho+fêmea com rabicho 26 AWG) | 1 | LM2596 **5 V**: VIN · GND · 5V |  |
| [ ] | **JST PH 2.0 4 pinos** | 1 | LM2596 **3,3 V**: VIN · GND · 3V3 · GND |  |
| [ ] | **JST PH 2.0 5 pinos** | 1 | Botões da alavanca: R · S · comum · 2 reserva (a alavanca pode ter mais botões, §1.3) |  |
| [ ] | **JST PH 2.0 6 pinos** | 1 | Sinais do carro: VSS · boia · injeção · GND (malha do cabo da injeção) · 2 reserva |  |
| [ ] | **JST PH 2.0 7 pinos** | 1 | Chicote do TID: Kl.30 · Kl.15 · GND · iluminação (pino 4) · NTC+ · NTC− · AA (pino 2, reserva pro gatilho ACC, §3.5) |  |

**Cada conector tem um número de pinos diferente, de propósito:** assim nenhum
encaixa no lugar errado. O caso perigoso é trocar os dois LM2596: o de 5 V
plugado no lugar do de 3,3 V mata display e GPS na hora. Por isso não usar dois
conectores de mesmo tamanho, mesmo sobrando pino. 26 AWG e o contato do PH (2 A)
ficam folgados pras correntes do P-OBC (< 0,5 A, fusível de 1 A no Kl.30).
| [ ] | **Porta-fusível inline + fusível de lâmina 1 A** | 1 + 5 | **Não pular — projeto feito em casa sem fusível é risco de incêndio.** No Kl.30 que vem do conector do TID, do lado do P-OBC, antes de tudo (§3.5) |  |

### 2.5 Ferramentas (se ainda não tem)

| Tem? | Item | Por quê | Link |
|---|---|---|---|
| [x] | Multímetro | Tensões, continuidade, resistência do NTC e da boia |  |
| [ ] | Analisador lógico USB 24 MHz 8 canais (clone Saleae) | **Opcional** — o osciloscópio já cobre o essencial. Complementa com captura longa (minutos) de injeção + VSS juntos no lado 3,3 V e decodificação da UART do GPS |  |
| [x] | Osciloscópio | Ver o sinal cru de 12 V antes de ligar (injeção, VSS, dimmer) e frequência do VSS |  |

### 2.6 Expansão I²C (21/22) — ADC externo e GPIO extra

| Tem? | Item | Qtd | Por quê | Link |
|---|---|---|---|---|
| [ ] | Módulo **MCP23017** (16 GPIO digitais) | 1 | **Opcional**, sem uso concreto hoje. Anúncios costumam oferecer MCP23017 e **MCP23S17** juntos: o S17 é SPI e exigiria um CS que não existe (só sobram 12 e 0) — escolher a variante 23017. Saídas push-pull e pino de interrupção — melhor que o PCF8574. Só pra sinal lento (LED, saída liga/desliga, botão extra). **Não serve** pra HOLD (§3.5) nem injeção/VSS (timing de µs) |  |
| [x] | Módulo **ADS1115** (I²C, 16 bits, 4 canais) | 2 | **Necessário se reaproveitar o NTC original.** Um de reserva. Ao receber, conferir que é ADS1115 de verdade e não ADS1015 (12 bits) vendido como 1115. A marcação (**BOGI** = 1115, **BRPI** = 1015) é pista, não prova: há relato de placas com a mesma marcação e resoluções diferentes. **Teste definitivo no firmware:** ler o registrador de conversão com o potenciômetro girando — no ADS1015 os 4 bits de baixo são **sempre zero**; e o ADS1115 não passa de ~860 amostras/s (o 1015 chega a 1600+). ADC do ESP32 é ruidoso e não-linear; o ADS1115 entra no barramento I²C (21/22) que já existe, libera os GPIOs 32/33 e elimina a errata do §4.2. Voltímetro preciso também é o que viabiliza compensar o tempo morto do injetor pela tensão — algo que computador de bordo de fábrica não faz |  |

Alocação natural dos 4 canais: **A0** voltímetro · **A1** boia · **A2** NTC externo
(§1.2) · **A3** nível do dimmer (pino 4 do TID, com RC se for PWM). Os divisores do
§3.3 continuam iguais, só mudam de destino. O ADS1115 aceita até VDD + 0,3 V na
entrada — alimentar em 3,3 V e manter o mesmo teto de ~2,4 V dos divisores.

Mapa de endereços do barramento: DS3231 `0x68` · EEPROM AT24C32 do módulo ZS-042
`0x57` · ADS1115 `0x48` (até `0x4B`) · FRAM `0x50` (até `0x57` — evitar o `0x57`) ·
MCP23017 `0x20` (até `0x27`). Cada módulo traz pull-ups próprios (4k7-10k) e eles
ficam em paralelo; acima de ~4 módulos, desoldar os excedentes pra não passar de
~3 mA no nível baixo. I²C fica dentro da caixa — nunca em cabo até o para-choque.

### 2.7 Auto-retenção — a chave geral do P-OBC

Peças do §3.5, que é o jeito de alimentar o P-OBC (`CLAUDE.md` §4.1). BC547C,
1N4148 e resistores já estão no §2.1.

| Tem? | Item | Qtd | Por quê | Link |
|---|---|---|---|---|
| [x] | MOSFET canal P **IRF9540N** (TO-220, −100 V / −23 A) | 3 | Chave high-side. −100 V dá folga de load dump; a corrente real é < 0,5 A. **IRF9540 (sem N) também serve:** mesma pinagem e mesmos −100 V, só tem R_DS(on) maior (0,20 Ω contra 0,117 Ω), o que a 0,3 A dá ~60 mV de queda em vez de ~35 mV |  |
| [x] | Zener **15 V** — comprado **1N4744A** (1 W); BZX55C15 0,5 W é equivalente | 5 | Grampo G-S do MOSFET (V_GS máx ±20 V) |  |
| [x] | Relé 12 V de PCI **SRD-12VDC-SL-C** | 2 | Reserva do MOSFET (ver abaixo). Mesmo estágio de gatilho, 1N4148 de roda-livre na bobina |  |
| [x] | Módulo FRAM I²C **MB85RC256V** (32 KB) | 2 | **Opcional.** Checkpoint dos integradores a cada segundo, sem desgaste (10¹² escritas) nem tempo de apagamento: perder energia sem aviso (bateria desconectada, fusível) custa ≤ 1 s de viagem. Entra no I²C 21/22 |  |

**Decisão: MOSFET é o plano A**, e o relé vai junto na compra como reserva. Se o
MOSFET der problema na montagem, o relé entra no lugar dele com 1N4148 de
roda-livre na bobina. O estágio de gatilho é o mesmo, e a bobina gasta ~30 mA só
enquanto o P-OBC está ligado.

Um timer de hardware fixo (555, módulo delay-off), cortando N s depois da chave,
foi considerado e descartado. Dá o mesmo comportamento visível, mas custa mais
peças que o HOLD, faz a gravação na NVS correr contra o relógio e fixa a duração
do resumo num resistor. A única vantagem dele, não depender do firmware, vem do
watchdog (§3.5, fail-safe).

### 2.8 Bancada — simular sinais do carro

| Tem? | Item | Qtd | Por quê | Link |
|---|---|---|---|---|
| [x] | Trimpot multivoltas **500 Ω** (3296W) | 2 | Faz o papel da boia (38-283 Ω) na bancada (§3.3) |  |
| [x] | Resistor **470 Ω 1 W** | 2 | Faz o papel da fonte de corrente do painel de instrumentos, que alimenta a boia (§3.3) |  |
| [x] | Potenciômetro linear **10k** | 2 | Teste rápido do ADC e do firmware, direto no 3V3 (§3.3) |  |

---

## 3. Circuitos de interface

Regra geral: **pull-ups vão no 3V3 da placa do ESP32**, não no buck do display. GND
de tudo junto, um ponto só no chassi.

Ordem de montagem e teste de cada circuito na bancada:
[Montagem na protoboard](montagem-protoboard.md).

### 3.1 Circuito A — opto PC817 (ignição GPIO 13, farol GPIO 35)

Pra linhas de *alimentação* de 12 V (ignição, iluminação). Elas aguentam o mA do
LED sem perceber. Se o pino 4 do TID (§1.1) for PWM, a saída vai pulsar junto e o
100 nF não basta — subir pra 10 µF (τ = 100 ms) ou tratar no firmware como "LOW
em qualquer amostra dos últimos N ms = farol aceso".

Lado do carro:

```
 12 V (ignição ou lanterna) ──[2k2]──●──── PC817 pino 1 (ânodo do LED)
                                     │
                                  1N4148   (cátodo em cima,
                                     │      ânodo embaixo)
 GND do carro ───────────────────────●──── PC817 pino 2 (cátodo do LED)
```

Lado do ESP32:

```
 3V3 (ESP32) ──[10k]──●──── GPIO 13 (ignição) / GPIO 35 (farol)
                      │
                      ├──── PC817 pino 4 (coletor)
                      │
                   [100nF]
                      │
 GND ─────────────────●──── PC817 pino 3 (emissor)
```

- 2k2: ~6 mA no LED a 14,4 V, ~3,5 mA a 9 V na partida — ainda satura.
- Rank do CTR: a carga pede só ~0,31 mA (3,3 V / 10k). PC817 sem sufixo garante
  CTR ≥ 50 % → ~1,75 mA a 3,5 mA de LED; mesmo derrubando ~50 % por temperatura
  de painel e envelhecimento do LED, sobra ~3×. O **C** (200-400 %) leva a sobra
  pra ~10× pelo mesmo preço, e é o rank que o mercado mais vende.
- Saída active-low (12 V presente → GPIO LOW), igual ao que `PowerState` e
  `telemetryHeadlightOn()` já esperam.
- O 10k externo é **obrigatório** no 35 (sem pull interno) e recomendado no 13
  (o pull interno é fraco pra ambiente de carro).

### 3.2 Circuito B — buffer BC547 alta impedância (injeção GPIO 34, VSS GPIO 36)

Pra *sinais*: não podem ser carregados. O pinout antigo dizia "divisor 5V→3.3V"
pra injeção — não serve pro pior caso. O pino 27 da ECU é provavelmente a saída de
consumo dedicada (§1.1), uma onda quadrada limpa; mas, se for o fio cru de um
injetor, ele fica em **12 V com o bico fechado**, cai pra ~0,5-1,5 V quando a ECU
abre e dá um pico indutivo de **~60-70 V** no fechamento. O VSS pode ser 5 V ou
12 V. Este circuito aguenta todos esses casos e puxa < 0,15 mA da linha.

```
 sinal ──[100k]──●──────●──── base BC547
                 │      │
               [22k]  1N4148  (cátodo em cima, na base;
                 │      │      ânodo embaixo, no GND)
 GND ────────────●──────●──── emissor BC547

 3V3 (ESP32) ──[10k]──●──── GPIO 34 (injeção) / GPIO 36 (VSS)
                      │
                      └──── coletor BC547
```

- Limiar ≈ 0,65 V × (122k / 22k) ≈ **3,6 V** na entrada: ignora o "baixo" sujo do
  driver da ECU, pega 5 V e 12 V.
- Pico de 70 V → 0,7 mA na base, inofensivo. O 1N4148 segura pico negativo.
- **Polaridade:** sinal alto → GPIO LOW. Se o pino 27 for injetor cru, isso dá
  **GPIO HIGH = bico aberto** (largura de pulso = tempo em HIGH). Se for a saída de
  consumo, a polaridade é a que o analisador lógico mostrar.
- Sem consumo com a chave desligada (linha em 0 V → transistor cortado).
- Pinagem do BC547 varia por fabricante — conferir C-B-E no datasheet do lote.
- Rank do hFE: a carga pede ~0,31 mA; com 5 V na entrada a base recebe ~14 µA,
  então até o **A** (hFE ≥ 110, precisa de 2,8 µA) satura com folga de 5×. O **C**
  (420-800) só desce o limiar de ~3,7 V pra ~3,4 V — a temperatura de painel
  (−2 mV/°C no V_BE, ×5,5 pelo divisor) mexe mais que isso: ~3 V a 85 °C.

### 3.3 Circuito C — divisor ADC (voltímetro GPIO 32, boia GPIO 33)

```
 sinal ──[1M]──┬──────────┬──── GPIO 32 / GPIO 33
               │          │
             [R2]      [100nF]
               │          │
 GND ──────────┴──────────┘
```

- **Voltímetro:** R2 = **180k** → 16 V vira 2,44 V (topo da faixa linear do ADC com
  atenuação de 11 dB). Ligar no **lado D do MOSFET** (§3.5), pra não ficar
  consumindo da bateria com o P-OBC desligado. Ali ele mede ~0,3 V a menos que a
  bateria (queda do 1N5822); a calibração contra multímetro absorve isso.
- **Boia:** R2 depende do que você mediu no §1. Alvo: tensão máxima da boia → ~2,0 V
  no pino. `R2 ≈ 1M × 2,0 / (Vmax − 2,0)`. Se Vmax ≤ 2,4 V, dispensa o divisor:
  só 100k em série + 100nF.
- O 1M em série já limita qualquer transiente a dezenas de µA — dispensa diodo de
  grampo (que vazaria e estragaria a leitura nessa impedância).
- Calibração contra multímetro (voltímetro) e contra litros na bomba (boia) —
  medida física, não ajuste a olho (§3.2 do CLAUDE.md).

**Boia na bancada (§2.8).** No carro, o painel de instrumentos alimenta a boia
(resistor variável pra massa) e lê a tensão no meio. Na bancada, dois níveis:

1. **Só firmware:** potenciômetro de 10k entre 3V3 e GND, cursor no GPIO 33 por
   1k em série. Testa ADC, filtro e conversão pra litros sem risco nenhum.
2. **Circuito completo**, imitando o carro com a fonte de 12 V da bancada:

```
 12 V bancada ──[470Ω 1W]──●──[1M]──┬──────────┬──── GPIO 33
                           │        │          │
                     trimpot 500Ω [820k]    [100nF]
                       (= boia)     │          │
 GND ──────────────────────●────────┴──────────┘
```

   Boia em 38 Ω (cheio) → 0,9 V no nó → 0,41 V no pino; em 283 Ω (vazio) →
   4,5 V → 2,03 V. O 470 Ω dissipa até ~0,3 W, por isso 1 W. Isso valida o
   divisor e o firmware; o R2 definitivo e a curva vêm do carro (§1.3), porque a
   fonte do painel real é desconhecida até medir. A leitura real da boia ainda não
   existe no firmware (`USE_REAL_FUEL_LEVEL`, hoje simulado).

### 3.4 GPS — alimentação e serial

O GPS sai do **3,3 V da placa**, depois do MOSFET da auto-retenção (§3.5): liga e
desliga junto com o resto, sem regulador próprio. O NEO-8M puxa ~25-30 mA, que só
existem com o P-OBC ligado. A bateria de backup do módulo guarda as efemérides
entre viagens → hot start em ~1-5 s.

```
 3,3 V da placa ──●──── VCC do GPS
                  │
               [100nF]
                  │
 GND ─────────────●──── GND do GPS

 GPIO 15 (TX) ──[1k]──── RX do GPS
 GPIO 39 (RX) ────────── TX do GPS
```

- Módulos tipo GY-NEO8M aceitam 3,3-5 V no VCC (regulador próprio); o 3,3 V serve
  pra qualquer um.
- O **1k no TX** é proteção barata, não mais obrigatória: ESP32 e GPS perdem
  energia juntos, então não sobra o GPIO 15 em HIGH alimentando o módulo
  desligado pelo diodo do RX. Continua útil na subunidade remota (§4.7) contra
  sequência de energização desencontrada entre a DevKit e o buck de 3,3 V.

Histórico: antes da auto-retenção o ESP32 era always-on e o GPS precisava de um
trilho próprio comutado pela ignição (um 7805 no Kl.15), pra não destruir o
consumo em sleep. Esse trilho saiu junto com o always-on.

### 3.5 Auto-retenção — a chave geral do P-OBC (`CLAUDE.md` §4.1)

**É assim que o P-OBC é alimentado.** A ignição liga o P-OBC; o ESP32 se segura
ligado por um GPIO e decide quando cortar a própria energia. É o que a ME7.9.9 faz
com o relé principal (pós-funcionamento pra gravar adaptação e rodar a
ventoinha). O MOSFET corta o 12 V antes das duas fontes, então tudo apaga junto.

Por que esse caminho em vez do always-on: **cada viagem começa com power-on reset
de tudo**, principalmente do LT7680, cujo comportamento em sleep/wake é a parte
mais imprevisível do hardware. Num projeto feito em casa, um reset limpo por
viagem vale mais que acordar de sleep. De brinde, desligado o consumo é o
vazamento do MOSFET (sub-µA): fontes, AMS1117 e chip USB da DevKit ficam sem
energia, o que o always-on não conseguia.

```
 Kl.30 (pós-fusível) ──●──────●──────── S ┐
                       │      │           IRF9540N (canal P)
                     [47k]  zener 15V     D ──── entrada dos bucks
                       │   (cátodo no S)
                       ●──────●──────── G ┘
                       │
                     [10k]
                       │
                       └──── coletor BC547 ── emissor ── GND

 Kl.15 ──────[47k]──── 1N4148 ──●──── base BC547
                                │
 GPIO HOLD ──[10k]──── 1N4148 ──●     (1N4148: ânodo do lado da fonte,
                                │      cátodo na base)
                             [100k]
                                │
 GND ───────────────────────────●
```

- **Liga:** Kl.15 sobe → BC547 satura → V_GS ≈ −0,82 × V_bat (−11,9 V a 14,4 V,
  −7,4 V a 9 V na partida) → MOSFET conduz. O firmware sobe o HOLD nas primeiras
  linhas do `setup()`.
- **Desliga:** chave desligada → `PowerState` vê pelo GPIO 13 (circuito A, sem
  mudança) → grava NVS → resumo de viagem → solta o HOLD → MOSFET corta.
- **Fail-safe:** ESP32 **resetando** com a chave desligada → GPIO em alta
  impedância → desliga sozinho. Um `loop()` **travado** não reseta sozinho e
  deixaria o HOLD preso em HIGH (~80 mA até alguém perceber). Por isso a
  implementação do HOLD **exige watchdog**: `enableLoopWDT()` no `setup()` faz o
  travamento virar reset (hoje o código não liga watchdog nenhum). Pra uma garantia
  que não dependa de software: HOLD com acoplamento AC (capacitor + diodo na base),
  em que o firmware precisa ficar alternando o pino e um HIGH preso não segura
  nada.
- **GRACE sem gastar nada:** em vez de 1 h em light sleep, grava o horário do
  DS3231 ao desligar e decide no próximo boot (< 1 h → retoma a viagem). O stash
  slot do `TripLog` já existe pra isso.
- **Bancada / USB:** com o USB plugado o ESP32 não apaga ao soltar o HOLD. O
  firmware precisa de um fallback: se continuar vivo uns segundos depois de soltar,
  apaga o display e entra em deep sleep com wake no GPIO 13 (`CLAUDE.md` §7.2).
- Um Kl.15 que cai na partida (§4.1) deixa de reiniciar o P-OBC, porque o HOLD
  segura. O debounce do `PowerState` continua valendo pro GPIO 13.
- Mais gatilhos = mais um diodo no nó da base. ACC (ligar em acessório, junto com
  o rádio) entra assim; o pino 2 do TID (AA, rádio ligado) é candidato a fazer
  esse papel sem fio novo — medir.
- O voltímetro (§3.3) passa pro lado D do MOSFET; no Kl.30 ele seria o único
  consumo permanente (~12 µA). A queda no MOSFET a 0,3 A é ~35 mV, desprezível.
- Custa **1 GPIO de saída nativo** — nunca num expansor I²C: o expansor mantém a
  saída travada em HIGH se o ESP32 travar, e o fail-safe some. É o **27**
  ([pinout.md](pinout.md)), único livre que não era strapping.

**Entrada de energia, do chicote até as fontes:**

```
 Kl.30 ── fusível 1A ── 1N5822 ──●── S  IRF9540N  D ──●──────────●── LM2596 5 V
                    (ânodo no    │   (gatilho acima)  │          └── LM2596 3,3 V
                     fusível)  P6KE22A          470µF/50V + 100nF
                         (cátodo no + )               │
 GND ────────────────────────────●────────────────────●
```

- **1N5822 em série:** protege contra bateria invertida (chupeta errada, erro de
  montagem). Sem ele, o diodo interno do IRF9540N conduziria e as fontes
  receberiam −11 V. Queda de ~0,35 V a 0,3 A.
- **P6KE22A:** grampeia load dump e os picos de cargas indutivas (relé, motor de
  vidro, ventoinha). Standoff de 18,8 V: não conduz em 14,4 V. Grampeia em
  ≤ 30,6 V, abaixo dos 40 V do LM2596 **e** dos 35 V dos eletrolíticos de entrada
  que alguns módulos clones usam. O TVS de 24 V comum em automotivo grampearia em
  ~39 V, no limite do LM2596. Fica depois do fusível: se morrer em curto, o
  fusível abre. Uma chupeta com 24 V faz ele conduzir pesado e abrir o fusível,
  e é isso mesmo que ele deve fazer.
- **470 µF / 50 V depois do MOSFET:** os LM2596 puxam corrente em pulsos e o
  chicote tem indutância. Sem o reservatório, cada pulso vira ruído na linha, e o
  GPS sente. Antes do MOSFET ele ficaria pendurado na bateria o tempo todo. Os
  50 V são folga sobre o grampo do TVS.
- O IRF9540N (−100 V) e o zener G-S de 15 V já aguentam o que passa do TVS. O
  gatilho (§3.5) fica depois do 1N5822 também.

### 3.6 Montagem na placa perfurada

Trilha só de estanho serve pra ligar 1-2 ilhas vizinhas. Trilha longa de estanho
gasta solda, é difícil de refazer e trinca com vibração e ciclo térmico — o
ambiente do painel. O resto é fio:

| Técnica | Quando |
|---|---|
| Perna do próprio componente dobrada até a ilha de destino | A mais comum: deitar a sobra da perna ao longo da trilha |
| Fio de cobre estanhado nu (~0,5 mm) | Trilhas retas e barramentos (GND e 3V3 pela borda). Pernas cortadas de resistor servem |
| Fio isolado sólido | Cruzamentos e ligações longas. Cabo de rede UTP: 24 AWG sólido, 8 cores. Wire-wrap 30 AWG pra sinal |

Regras pra placa que vai rodar no carro:

- **Soldar o fio em toda ilha** por onde ele passa, não só nas pontas — fio solto
  vibra e quebra na solda.
- **Lado do carro numa borda, ESP32 na outra.** Conectores JST e a entrada dos
  circuitos (2k2, 100k, diodos, LED do opto) juntos na borda; o PC817 atravessa a
  divisa. Pico de 70 V do chicote nunca corre ao lado de trilha de 3,3 V.
- **Componente pesado** (eletrolítico, IRF9540N, relé) leva gota de cola quente ou
  silicone na base.
- **Fio do chicote só por conector** (JST PH 2.0, §2.4), nunca soldado direto na
  placa. O passo de 2,0 mm não bate com a furação de 2,54 mm: em vez de header na
  placa, o rabicho de um lado do par é soldado na placa, com o fio dobrado e
  preso por cola quente perto da solda (alívio de tensão). Depois de encaixar, uma
  gota de cola ou silicone no par — a trava do PH é só de atrito, e o painel vibra.
- **Verniz isolante** em spray depois de testado — opcional, protege de umidade e
  condensação.
- **Desenhar antes de soldar:** DIY Layout Creator (gratuito, tem modo placa
  perfurada) ou papel quadriculado. Evita o "faltou espaço pro último fio".

---

## 4. Pegadinhas da instalação

### 4.1 Ignição: escolher uma linha que não cai na partida

Muitas linhas "15" cortam enquanto o motor de arranque gira (alívio de carga dos
acessórios). O debounce do `PowerState` é de 50 ms; uma partida de 1-2 s numa linha
dessas vira "chave desligada" → `POST_TRIP_SUMMARY` no meio da partida. Use uma
linha que fica viva durante a partida — primeiro candidato é o pino 1 do conector
do TID (testar, §1.3); se cair, a do painel de instrumentos. Com a auto-retenção
(§3.5) uma queda dessas não desliga mais o P-OBC (o HOLD segura), mas o firmware
ainda veria "chave desligada" — escolher a linha certa continua valendo.

### 4.2 GPIO 36 e 39 — errata do ESP32

Errata **GPIO-3.11**: quando o SAR ADC liga, GPIO 36 e 39 são puxados pra baixo por
~80 ns ([Espressif](https://docs.espressif.com/projects/esp-chip-errata/en/latest/esp32/03-errata-description/esp32/gpio-inputs-pulled-down.html)).
O P-OBC tem **VSS no 36 e GPS RX no 39**, e o voltímetro/boia vão usar o ADC. Na
prática: pulsos fantasma no VSS e bytes corrompidos no GPS (aparece como
`failed checksum` na GPS DEBUG) assim que o ADC entrar em uso.

Saídas, em ordem de preferência:
1. **ADS1115** (§2.6) — o ADC interno nunca liga, o problema não existe.
2. Firmware: `adc_power_acquire()` mantém o ADC sempre ligado (+~1 mA, só em
   ACTIVE) e os glitches somem; e ler o VSS pelo periférico PCNT com filtro de
   glitch em vez de interrupt cru.

Não muda a compra, mas vale saber antes de virar `USE_REAL_VOLTAGE=true`.

### 4.3 DS3231 ZS-042 com CR2032

O módulo ZS-042 tem um circuito de recarga feito pra LIR2032 (recarregável). Com
CR2032 (não recarregável) ele tenta carregar a pilha. Alimentado em 3,3 V o efeito
é pequeno, mas o certo é desoldar o resistor de 200 Ω (ou o diodo) ao lado do
suporte da bateria. O LED de power pode ficar: com a auto-retenção o módulo só é
alimentado com o P-OBC ligado.

### 4.4 GPIO 2 (backlight) é strapping

Ao cortar o hard-tie do BL_CONTROL e ligar o GPIO 2 nele, se o breakout tiver
pull-up nesse pino o upload por USB pode começar a falhar ("wrong boot mode") — o
ESP32 só entra em modo de gravação com o GPIO 2 em LOW. Se acontecer: gravar via
OTA (`pio run -e esp32dev_ota -t upload`), que já existe no `platformio.ini`.

### 4.5 Ajustar o buck antes de ligar qualquer coisa

Módulos buck ajustáveis saem de fábrica com tensão aleatória. Ajustar o trimpot no
multímetro **sem carga**, só depois ligar ESP32/display.

### 4.6 USB + 12 V ao mesmo tempo

Nem toda DevKit tem diodo entre o 5 V do USB e o VIN. Com a placa alimentada pelo
carro, não plugar o USB do notebook sem conferir o esquema da sua placa — de novo,
OTA resolve. Com USB plugado o ESP32 também não apaga quando solta o HOLD (§3.5,
fallback de bancada).

### 4.7 Antena GPS sob o plástico do painel

O P-OBC fica no topo do painel, no lugar do TID, só com a tampa plástica por cima.
Funciona: plástico de painel (PP/ABS) é praticamente transparente em L1
(1575 MHz), perde < 1 dB. Muita antena GPS de fábrica fica exatamente aí. O que
atrapalha é outra coisa:

- **Metal acima da antena.** Ela vê o céu pelo para-brisa; o teto tapa a parte de
  trás. Encostar a antena o mais à frente possível, perto da base do vidro, com o
  patch virado pra cima (até ~30° de inclinação não importa).
- **Película metalizada/refletiva no para-brisa** atenua 10 dB ou mais. Película
  comum (tingida, sem metal) não incomoda.
- **O próprio P-OBC.** Harmônicos do SPI do LT7680, do painel e dos bucks caem em
  L1 e reduzem a sensibilidade do receptor sem dar erro nenhum. Antena a ≥ 15-20 cm
  da eletrônica do display e dos bucks, cabo longe dos fios do display.
- **Plano de terra.** Patch cerâmico e antena de base magnética rendem mais sobre
  metal; em cima de plástico perdem um pouco de ganho. Uma chapinha de aço ou
  alumínio (ou fenolite cobreado) de ~5-7 cm embaixo devolve isso.

**Com o patch cerâmico pequeno do kit (o caso atual).** É quase sempre passivo: o
verso só tem a cerâmica e o cabo soldado. Plaquinha com componentes ou blindagem
metálica atrás = ativo. Passivo com ~10 cm de cabo amarra o módulo à antena, então
os dois saem juntos da placa principal: **NEO-8M + patch numa subunidade própria**,
encostada no para-brisa, ligada ao P-OBC por cabo de 4 vias (VCC, GND, TX, RX).
UART a 38400 baud atravessa ~1 m de cabo comum sem problema; o 1k em série no TX
(§3.4) fica do lado do ESP32, e o VCC vem do 3,3 V da placa principal. O u.FL é frágil e solta com vibração — uma gota de
cola quente ou silicone depois de encaixado.

Céu parcial também piora a geometria. Com menos satélites atrás, sobe o HDOP e,
pior, o erro vertical, que é justamente o que a inclinação usa (o gate de HDOP ≤ 2
do `GpsModule` corta o cálculo quando a geometria degrada).

**Teste antes de fechar o painel:** ler `SAT` e `HDOP` na GPS DEBUG com a antena na
posição final, depois com a mesma antena afastada ~50 cm do P-OBC (ainda sob o
para-brisa), esperando ~1 min em cada. Se melhorar visivelmente longe, é ruído do
P-OBC → afastar a antena de vez. Referência no NEO-8M (GPS + GLONASS): céu aberto
dá `SAT` 10-12 (o GGA costuma travar em 12) e HDOP ≤ 1,0; sob o plástico, 8+ e
HDOP ≤ 1,5 é bom.

### 4.8 Nunca alimentar o display pelo 3V3 da DevKit

O AMS1117 da DevKit é linear, sem dissipador, e já sustenta o ESP32 (picos de
~250 mA com WiFi). Pendurar o display nele queimou o regulador do protótipo. O
display e os periféricos saem do **LM2596 de 3,3 V**; o pino 3V3 da DevKit
alimenta só pull-ups e sinal (§3). GND comum entre as duas fontes.

O ESP32 do protótipo ainda pode servir de bancada alimentado direto no pino 3V3
pelo LM2596, **se** o AMS1117 morreu aberto. Antes, medir a resistência entre
5V e 3V3 com a placa desligada: perto de zero = regulador em curto, e aí o 3,3 V
externo vazaria pro lado do USB.

### 4.9 Derivar sinal sem destruir a fiação original

Nenhum fio original é cortado, descascado ou soldado. Em ordem de preferência:

1. **Chicote plug and play (em Y):** adaptador com o conector original dos dois
   lados, entre o chicote e o componente, com um fio extra saindo do pino de
   interesse. Zero dano, reversível tirando o adaptador. É o caso da **boia**, no
   conector do painel de instrumentos, e do próprio TID (§1.2).
2. **Posi-Tap:** agulha fina atravessa o isolamento, sem cortar fio de cobre; ao
   remover sobra um furo que fita ou cola fecha. Pra fio sem conector viável — a
   **injeção** perto da ECU, cujo conector é grande demais pra adaptador.
3. **Back-probe** (terminal fino pela traseira do conector): bom pra medir na
   bancada, fraco pra instalação permanente que vibra.

**Não usar o derivador rápido (Scotchlok, o azul/vermelho de lâmina):** corta
fios do cobre e deixa cobre exposto oxidando.

A derivação em paralelo não altera o instrumento: o divisor da boia (§3.3) puxa
~12 µA, nada perto do que o painel usa num sensor de 38-283 Ω; o buffer da
injeção (§3.2) é de alta impedância.

---

## 5. Prompt pro Claude (chat com busca web)

A pinagem do TID (§1.1) veio de fontes europeias do Astra G e do Corsa. O que falta
é confirmação específica do Astra brasileiro e a cotação. Colar no chat:

> Tenho um Chevrolet Astra 2011 2.0 8V Flex (ECU Bosch Motronic ME7.9.9,
> plataforma Astra G brasileira) e vou trocar o TID original (relógio/data/
> temperatura, peça A2C53141118 / 093353585) por um computador de bordo próprio,
> reaproveitando o chicote do TID. Pela fonte europeia (wiki.carluccio.de, "Opel
> TID"), o conector de 12 pinos do TID do Astra G é: 1 Kl.15 preto, 2 AA, 3 Kl.30
> vermelho, 4 iluminação dimerizada, 5/7 sensor de temperatura externa, 6 massa,
> 8 diagnóstico, 9 SDV (velocidade) azul-vermelho, 10-12 SCL/SDA/MRQ do rádio.
> Preciso, com fontes brasileiras se possível (diagrama elétrico GM, fóruns
> Clube do Astra, manuais de instalação de computador de bordo aftermarket):
> (1) confirmar essa pinagem no Astra brasileiro, especialmente se o pino 9 tem
> sinal de velocidade em pulsos;
> (2) confirmar se o pino 27 da ECU (fio preto-marrom) é a saída de sinal de
> consumo para computador de bordo ou o fio de um injetor;
> (3) o pino e a cor do fio da boia no conector do painel de instrumentos;
> (4) a curva ou valor nominal do sensor de temperatura externa GM 9152245;
> (5) se o Kl.15 do TID se mantém durante a partida.
> Cite as fontes. Depois, com a lista de compras abaixo, monte um carrinho com
> preços no Mercado Livre e AliExpress, separando o que compensa comprar aqui
> (rapidez) do que compensa importar.
>
> [colar a seção 2 deste documento]

---

## 6. Fontes

Consultadas em 2026-10-24. Nenhuma é documentação GM do Astra brasileiro — tudo
aqui é pista a confirmar no carro.

**Chicote do TID (§1.1)**
- [Carluccio wiki — Opel TID](https://wiki.carluccio.de/index.php/Opel_TID) — pinagem de 12 pinos do TID de 10 caracteres (Astra G / Corsa C), cores, protocolo do barramento SCL/SDA/MRQ (níveis, pull-ups no TID)
- [thecorsa.co.uk — MFD/TID/GID pinout and schematic](https://www.thecorsa.co.uk/forum/technical-help/tutorials/electrical-tutorials/368-mfd-tid-gid-pinout-and-schematic) — layout antigo (Corsa B, conector ZF 32-1), velocidade no pino 12
- [astrasite.de — MID nachrüsten](https://www.astrasite.de/mid-nachrusten/) — conector X19 do TID e X20 do MID no Astra F; sinal de consumo da ECU em preto-marrom; ~16000 pulsos/km no Astra F pós-facelift; boia no pino 7 do velocímetro
- [Clube do Vectra — Vectra B TID, MID, GID](https://www.clubedovectra.com.br/forum/viewtopic.php?t=4424) — funções de TID/MID/CID, MID precisa da boia e do sensor de temperatura
- [Gabisa — TID A2C53141118 / 093353585](https://gabisaonlineautopecas.commercesuite.com.br/painel/relogios-e-computadores/tid-relogio-digital-original-vectra-06-011-astra-99-011) — part number do TID do Astra 99-2011 / Vectra 06-11

**Sensores do carro (§1)**
- [Mercado Livre — sensor de temperatura TID/MID](https://produto.mercadolivre.com.br/MLB-1734217603-sensor-temperatura-tid-mid-agile-astra-vectra-zafira-omega-_JM) — sensor externo de 2 fios, para-choque dianteiro
- [Renotech — sensor de temperatura externa GM 9152245](https://www.renotech.com.br/sensor-temperatura-externa-gm-astra-vectra-zafira-omega/p) — part number do NTC
- [DS — sensor de nível 2317](https://www.ds.ind.br/en/products/fuel-level-sensor/2317) — boia do Astra 2.0 8V Flex 2004-2011, ~38 Ω cheio / ~283 Ω vazio (aftermarket)
- [DS — informativo do sensor de velocidade (VSS)](https://www.ds.ind.br/media/linhas/info/84/c4/df/25%20-%20Informativo%20Sensor%20de%20Velocidade%20(VSS)_web.pdf) — VSS Hall de 3 fios, alimentação 5 V ou 12 V conforme o veículo, teste em Hz

**ESP32 (§4.2)**
- [Espressif — errata GPIO-3.11](https://docs.espressif.com/projects/esp-chip-errata/en/latest/esp32/03-errata-description/esp32/gpio-inputs-pulled-down.html) — GPIO 36/39 puxados pra baixo por ~80 ns quando o SAR ADC liga
