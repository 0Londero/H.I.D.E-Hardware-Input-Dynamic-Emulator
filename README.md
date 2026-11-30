# H.I.D.E - **H**ardware **I**nput **D**ynamic **E**mulator

![Plataforma](https://img.shields.io/badge/plataforma-Teensy%204.1%20(i.MX%20RT1062)-C51A4A)
![Firmware](https://img.shields.io/badge/firmware-C%2B%2B-f34b7d)
![Status](https://img.shields.io/badge/status-educacional-informational)

> **Copyright (c) 2026 Otávio Londero. All rights reserved.**

> Um pass-through de mouse USB com rapid-fire e recoil control que eu construí
> numa Teensy 4.1 (i.MX RT1062), configurável pelo navegador. O Raspberry Pi Pico
> (RP2040) continua suportado como alternativa/legado.

> ⚠️ **Projeto educacional.** Use apenas localmente e em jogos offline. Não use
> em jogos online ou competitivos: viola os termos de serviço e é antiético.

## Sumário

- [O que é](#o-que-e)
- [Recursos](#recursos)
- [Arquitetura](#arquitetura)
- [Materiais](#materiais)
- [Montagem (solda)](#montagem-solda)
- [Firmware (Teensy 4.1)](#firmware-teensy-41)
- [Firmware (Pico, alternativa)](#firmware-pico-alternativa)
- [Site (configurar)](#site-configurar)
- [Controles pelo mouse](#controles-pelo-mouse-sem-o-site)
- [Polling rate do mouse](#polling-rate-do-mouse)
- [Estrutura do repositório](#estrutura-do-repositorio)
- [Solução de problemas](#solucao-de-problemas)
- [Pico vs Teensy 4.1](#pico-vs-teensy-41)
- [Versionamento](#versionamento)
- [Licença](#licenca)

## O que é

Eu queria aprender mais sobre Arduino, solda, microcontroladores e USB, então
construí o H.I.D.E: um dispositivo que fica "entre" o meu mouse e o PC. Ele lê
o mouse real, aplica transformações (rapid-fire e compensação de recoil com
movimento natural) e envia o resultado ao PC como um mouse USB comum, sem
instalar nada no computador.

Hoje ele roda numa **Teensy 4.1** (NXP i.MX RT1062), que tem host USB de hardware
nativo e aceita mouses modernos de 4/8 bytes. O **Raspberry Pi Pico** (RP2040)
continua suportado como alternativa/legado (com host USB bit-banged).

<p align="center"><img src="readmeassets/teensycompleto.jpg" alt="Produto completo: Teensy 4.1 montada com o cabo host USB para o mouse" width="480"></p>

## Recursos

- **Pass-through** de mouse sem software no PC.
- **Rapid-fire** com timing humanizado (Gaussiana, random walk, jitter).
- **Recoil control** com curvas suavizadas (Bézier, smoothstep, ruído 1/f).
- **Controle físico** pelo próprio mouse (botão do meio + scroll).
- **Configuração** pelo navegador via Web Serial, com perfis salvos em JSON.
- **Suporte a mouses modernos (4/8 bytes)** via host USB nativo e parse do report
  descriptor.

## Arquitetura

```
Mouse físico (com fio ou dongle 2.4 GHz)
      |
      |  USB host nativo (USBHost_t36), header de 5 pinos: +5 V, D-, D+, GND, GND
      v
Teensy 4.1 (i.MX RT1062, single-core)
      |
      |  single-core: lê o mouse, aplica rapid-fire + recoil + jitter e envia
      |
      |  USB device high-speed (mouse HID)
      v
     PC

Site (Web Serial)  <--  serial CDC  -->  Teensy 4.1
```

- O host USB é **nativo de hardware** (biblioteca `USBHost_t36`, classes
  `USBHost`, `USBHIDParser` e `MouseController`), que faz o **parse do report
  descriptor** do mouse, não usa boot protocol.
- A Teensy 4.1 é **single-core**: o mesmo loop lê o mouse, aplica os algoritmos
  e envia os relatórios HID finais ao PC.
- O site conversa com a Teensy por uma porta serial (CDC), trocando JSON.

## Materiais

A peça **recomendada** e a que **eu uso** (a coluna da direita é o meu setup):

| Componente | Recomendado | O que eu uso |
|---|---|---|
| Microcontrolador | Teensy 4.1 (i.MX RT1062) | mesma peça |
| Cabo USB host | cabo oficial PJRC (5 vias) → USB-A fêmea | mesmo cabo |
| Cabo da Teensy | micro-USB (dados) | cabo micro-USB 2.0 |
| Mouse | qualquer mouse HID (com fio ou dongle 2.4 GHz) | Razer Orochi V2 (sem fio) |

<p align="center"><img src="readmeassets/dimensaoteensy.jpg" alt="Dimensões da Teensy 4.1 (referência de tamanho)" width="480"></p>

Notas:

- O mouse pode ser **qualquer um** que conecte por USB: com fio ou sem fio via
  dongle 2.4 GHz. Eu testei com mouses **Razer** (Orochi V2 e Basilisk).
- O host USB da Teensy faz o **parse do report descriptor** do mouse (não usa
  boot protocol), então **mouses modernos de 4/8 bytes funcionam**, sem a
  limitação do host bit-banged do Pico.
- Em vez do cabo oficial PJRC, dá para soldar um **conector USB-A fêmea** direto
  no header de 5 pinos (veja a seção de montagem).

## Montagem (solda)

O host USB da Teensy 4.1 fica num **header de 5 pinos** na borda da placa. Ordem
dos pinos (posição padrão): **+5 V, D-, D+, GND, GND**. O 5º pino é um segundo
GND. **Confira no silkscreen da placa antes de soldar.**

Ligação do conector USB-A fêmea ao header:

| USB-A fêmea | Header Teensy | Detalhe |
|---|---|---|
| VBUS (5 V) | +5 V | protegido por switch com limite de corrente |
| D- | D- | 3,3 V (nunca 5 V tolerante) |
| D+ | D+ | 3,3 V (nunca 5 V tolerante) |
| GND | GND (qualquer um dos dois) | |

Passo a passo resumido:

1. Confira a ordem dos pinos no silkscreen da Teensy e meça com multímetro.
2. Solde GND, depois VBUS (+5 V), depois D+/D-.
3. Torça e encurte os fios de dados (menos de 10 cm).
4. Teste 5 V e ausência de curto antes de plugar o dongle.

<p align="center"><img src="readmeassets/teensyconstruction.jpg" alt="Construção: soldando o conector USB-A no header de 5 pinos" width="480"></p>

Avisos:

- **D+/D- são 3,3 V e NÃO são 5 V tolerantes.** Nunca ligue 5 V nos pinos de dados.
- O **VBUS** do host é protegido por um switch com limite de corrente (chip
  TPD3S014, típico ~0,85 A; orçamento de projeto ~0,5 A). Não alimente cargas
  grandes pelo header.
- Nunca solde alimentado; nunca inverta 5 V/GND.

## Firmware (Teensy 4.1)

O firmware da Teensy fica em `firmware/teensy_4_1/mouse/mouse.ino` e mantém o
**mesmo protocolo JSON do site** (`format: "pico-hid-config"`), então o site não
precisa mudar. Você usa o **mesmo Arduino IDE** do Pico (não é um aplicativo
separado). Passo a passo:

1. **Prepare o Arduino IDE**: se você já tem o Arduino IDE 2.x instalado (usado no
   Pico), pode pular esta etapa. Senão, baixe em
   [arduino.cc](https://www.arduino.cc/en/software).
2. **Adicione o pacote Teensy**:
   - *File → Preferences → Additional boards manager URLs*: adicione
     `https://www.pjrc.com/teensy/package_teensy_index.json`. Se já houver outra
     URL (ex.: a do RP2040), separe por vírgula ou coloque uma por linha.
   - *Tools → Board → Boards Manager*: procure **Teensy** e instale o pacote. Isso
     também instala o **Teensy Loader** (o programa que grava a placa).
3. **Instale as bibliotecas** (*Sketch → Include Library → Manage Libraries*):
   - [USBHost_t36](https://github.com/PaulStoffregen/USBHost_t36) (Paul
     Stoffregen, host USB).

   > 💡 Se a `USBHost_t36` não aparecer no Library Manager (índice de
   > bibliotecas não carregado), instale pelo ZIP do GitHub: baixe
   > [USBHost_t36-master.zip](https://github.com/PaulStoffregen/USBHost_t36/archive/refs/heads/master.zip)
   > e use *Sketch → Include Library → Add .ZIP Library*. Confirme que a pasta
   > ficou com o nome exato `USBHost_t36` em `Documentos/Arduino/libraries/`.

   - [ArduinoJson](https://arduinojson.org/) **6.x.x** (use estritamente a v6; a
     v7 muda o modelo de memória e deprecia APIs usadas no firmware). Se você já
     usa a 6.x no Pico, já está pronto; se o gerenciador mostrar a 7.x, use
     "Select version" e escolha a 6.21.x.
4. **Configure a placa** (*Tools*):
   - Board: **Teensy → Teensy 4.1**
   - USB Type: **Serial + Keyboard + Mouse + Joystick**
   - CPU Speed: **600 MHz** (padrão)
5. **Compile e grave**:
   - Conecte a Teensy ao PC pelo **micro-USB**.
   - Abra `firmware/teensy_4_1/mouse/mouse.ino`.
   - Clique em **Verify** (ícone de marca de visto) para compilar e conferir que
     não há erro antes de gravar.
   - Clique em **Upload** (seta). O **Teensy Loader** abre e grava a flash.
   - Na primeira gravação, se o loader não achar a placa, aperte o **botão
     PROGRAM** físico. **Segurar o botão por 13 a 17 s apaga a flash e restaura o
     blink** de fábrica.
6. **Ligue o mouse e teste**:
   - O mouse entra no **host USB** (header de 5 pinos), pelo cabo host da PJRC ou
     por um conector USB-A fêmea soldado (ver a seção Montagem).
   - Abra `html/index.html` no Chrome ou Edge, clique em "Conectar dispositivo" e
     escolha a porta da Teensy. Ajuste os valores e clique em "Enviar ao Pico"
     (rótulo do site, que ainda diz "Pico").

> No lado **device**, o firmware usa o `Mouse` nativo do Teensyduino (usb_mouse)
> + `Serial` (CDC). O LED onboard é o pino 13 (`LED_BUILTIN`).

### Persistência das configurações

O firmware salva a configuração na **EEPROM de 4284 bytes** da Teensy 4.1
(emulada em flash, com wear leveling) e recarrega no boot. Ou seja: ao
desconectar e reconectar a Teensy, a última configuração volta sozinha. Usar o
site é opcional, só para mudar algo.

- Salva ao **"Enviar ao Pico"** (rótulo do site, que ainda diz "Pico"), ao
  alternar o fast-fire pelo botão do meio e ao ajustar o CPS pelo scroll.
- Os **Perfis A/B** ficam no site (navegador/arquivo), não na Teensy: o firmware
  guarda **um** estado ativo.
- Reflash com layout/magic de EEPROM diferente (ou apagar a flash) volta aos
  padrões no próximo boot.

### Melhoria futura: USB Type "Serial + Mouse"

Por ora usamos o tipo pronto **"Serial + Keyboard + Mouse + Joystick"**. Criar um
tipo dedicado **"Serial + Mouse"** (sem teclado/joystick) exigiria editar o
`usb_desc.h` do core Teensyduino, e a mudança **some a cada update do
Teensyduino**, precisando ser reaplicada.

## Firmware (Pico, alternativa)

O Pico (RP2040) continua suportado como alternativa/legado, com o host USB
bit-banged (PIO-USB). Use esta via se você já tem o Pico montado e quer só testar.

### Materiais e montagem (Pico)

| Componente | Recomendado | O que eu usei |
|---|---|---|
| Microcontrolador | Raspberry Pi Pico (RP2040) | mesma peça |
| Conector do mouse | breakout USB-A fêmea (DIP, 4 pinos) | mesma peça |
| Resistores de dados | 22 Ω (1/4 W) | 33 Ω (1/4 W, 5%) |
| Cabo do Pico | micro-USB (dados) | Cabo micro-USB 2.0 |
| Mouse | mouse HID simples de 3 bytes | Razer Orochi V2 (sem fio) |

![Diagrama de montagem: USB-A fêmea para Raspberry Pi Pico](readmeassets/montagem-pico-usb-a.svg)

Ligação do conector USB-A fêmea ao Pico:

| USB-A fêmea | Pico | Detalhe |
|---|---|---|
| VBUS (5 V) | VBUS (pino 40) | nunca no 3V3 |
| D- | GP1 (pino 2) | via resistor |
| D+ | GP0 (pino 1) | via resistor |
| GND | GND (pino 3) | |

Passo a passo resumido:

1. Meça o conector com multímetro (não confie só no silk screen).
2. Solde GND, depois VBUS, depois D+/D- com os resistores.
3. Torça e encurte os fios de dados (menos de 10 cm).
4. Teste 5 V e ausência de curto antes de plugar o dongle.

Avisos: nunca solde alimentado; nunca inverta 5 V/GND; nunca ligue VBUS no 3V3.

<table>
  <tr>
    <td align="center"><img src="readmeassets/pico-usb-host-mouse_bb.png" alt="Montagem em protoboard: Raspberry Pi Pico com adaptador USB-A fêmea" width="400"></td>
    <td align="center"><img src="readmeassets/pico-usb-host-mouse_schem.png" alt="Esquemático: Raspberry Pi Pico com adaptador USB-A fêmea" width="400"></td>
  </tr>
  <tr>
    <td align="center"><sub>Montagem (breadboard)</sub></td>
    <td align="center"><sub>Esquemático</sub></td>
  </tr>
</table>

<table>
  <tr>
    <td align="center"><img src="readmeassets/pipicofrente.jpg" alt="Minha solda do Pico: frente" width="400"></td>
    <td align="center"><img src="readmeassets/pipicoverso.jpg" alt="Minha solda do Pico: verso" width="400"></td>
  </tr>
  <tr>
    <td align="center"><sub>Minha solda (frente)</sub></td>
    <td align="center"><sub>Minha solda (verso)</sub></td>
  </tr>
</table>

> ⚠️ **Limitação**: o host PIO-USB é instável com mouses "modernos" (relatórios de
> 4 bytes ou mais). Eles funcionam por um tempo e depois param de responder ou
> desconectam sozinhos; mouses Razer (8 bytes) falham em segundos, Logitech e
> genéricos (4 bytes) duram mais mas também falham. Só mouses simples de 3 bytes
> são estáveis. Use um mouse de 3 bytes.

> 💡 **Alternativa mais barata (não implementada):** dá para manter o Pico e trocar
> o host bit-banged por um chip USB host dedicado (MAX3421E, módulo HW-244 / UHS
> mini v2.0, ~R$ 30) ligado por SPI, o que resolveria a instabilidade com mouses
> modernos. Porém não há código pronto e a montagem é mais trabalhosa (chip +
> capacitores + fiação SPI). Acabei optando pela Teensy 4.1, que já traz o host
> nativo.

O firmware do Pico salva a configuração numa **EEPROM emulada** (512 bytes em
flash) e recarrega no boot, o mesmo comportamento da Teensy, mas com bem menos
espaço.

### Compilar e gravar (Pico)

Passo a passo no [Arduino IDE](https://www.arduino.cc/en/software):

1. **Instale o core** Raspberry Pi Pico/RP2040 (Earle Philhower):
   - *File → Preferences → Additional boards manager URLs*: adicione
     `https://github.com/earlephilhower/arduino-pico/releases/download/global/package_rp2040_index.json`
   - *Tools → Board → Boards Manager*: procure "Raspberry Pi Pico/RP2040"
     e instale.
2. **Instale as bibliotecas** (*Sketch → Include Library → Manage Libraries*):
   - [Pico-PIO-USB](https://github.com/sekigon-gonnoc/Pico-PIO-USB) (sekigon-gonnoc)
   - [ArduinoJson](https://arduinojson.org/) **6.x.x** (use estritamente a v6; a
     v7 muda o modelo de memória e deprecia APIs usadas no firmware)
   - Quando o gerenciador perguntar, marque **Install all dependencies**.
   - Obs.: o **Adafruit TinyUSB já vem embutido no core** arduino-pico. Não
     instale uma cópia extra pelo Library Manager (gera o aviso de "multiple
     libraries"). Se já instalou, desinstale para evitar conflito.
3. **Configure a placa** (*Tools*):
   - Board: **Raspberry Pi Pico**
   - USB Stack: **Adafruit TinyUSB** (a opção normal; não use a Host (native))
   - CPU Speed: **240 MHz** (o PIO-USB exige clock múltiplo de 12 MHz; o padrão
     de 125 MHz não funciona)
4. Abra `firmware/pi_pico_2040/mouse_simples_3_bytes/mouse_simples_3_bytes.ino`
   e clique em **Upload** (seta para a direita).
5. **Primeira gravação** (Pico novo, sem firmware): segure **BOOTSEL**, conecte o
   USB e solte (aparece a unidade `RPI-RP2`). Em *Tools → Port*, selecione
   **UF2 Boards** (é o Pico em modo bootloader) e clique em Upload. Alternativa:
   *Sketch → Export Compiled Binary* e arraste o `.uf2` para dentro da unidade
   `RPI-RP2`.
6. Depois da primeira gravação, o Pico passa a aparecer como **porta COM**; nas
   próximas, selecione essa COM e grave normalmente.

> Dica: antes do firmware principal, grave `firmware/pi_pico_2040/teste_mouse/teste_mouse.ino`
> para testar o mouse (reconhecimento, boot protocol e relatórios).

## Site (configurar)

1. Abra `html/index.html` no Chrome ou Edge.
2. Conecte a Teensy e clique em "Conectar dispositivo"; escolha a porta da Teensy.
3. Ajuste os valores, salve perfis e clique em **"Enviar ao Pico"** (o rótulo do
   site ainda diz "Pico").

Nenhuma mudança **funcional** é necessária (a Teensy aparece na lista de portas
normalmente); apenas alguns rótulos da interface ainda estão fixos em "Pico".

### Interface

<table>
  <tr>
    <td align="center"><img src="readmeassets/web-dashboard.png" alt="Dashboard do site: Recoil Control e Fast-fire" width="400"></td>
    <td align="center"><img src="readmeassets/web-bio.png" alt="Aba Bio-Emulation com as técnicas de biometria comportamental" width="400"></td>
  </tr>
  <tr>
    <td align="center"><sub>Dashboard (Recoil Control + Fast-fire)</sub></td>
    <td align="center"><sub>Behavioral Biometrics Spoofing</sub></td>
  </tr>
</table>

## Controles pelo mouse (sem o site)

- **Botão do meio por 2 s**: liga/desliga o fast-fire.
- **Botão do meio + scroll**: ajusta a velocidade (CPS).
- **LED**: pisca na velocidade durante o ajuste; aceso = ligado, apagado = desligado.

## Polling rate do mouse

O polling rate (125 / 500 / 1000 Hz) é quantas vezes por segundo o mouse
reporta ao PC. A Teensy 4.1 usa **USB device high-speed** (480 Mbit/s), então o
"mouse virtual" pode reportar ao PC a cada **1 ms**: o alvo no firmware agora é
**1000 Hz**, sem perda.

- **125 Hz** (a cada 8 ms): sobra folga, sem perda.
- **500 Hz** (a cada 2 ms): funciona sem perda (modo de compatibilidade).
- **1000 Hz** (a cada 1 ms): o alvo no firmware da Teensy. Entram e saem 1000
  relatórios/s sem descarte.

Configure o polling no app do seu mouse (Razer Synapse, Logitech G HUB, etc.)
para **1000 Hz**, se ele permitir.

> Nota: **8 kHz** (a cada 125 µs) é factível no hardware da Teensy, mas exige
> patch no core Teensyduino (não é a configuração padrão). No firmware do Pico,
> o device envia a cada 2 ms (~500/s), veja a seção do Pico.

## Estrutura do repositório

```
firmware/teensy_4_1/    firmware principal da Teensy 4.1 (mouse/)
firmware/pi_pico_2040/  firmware do Pico RP2040 (legado, por tipo de mouse)
html/          site (index.html)
css/           estilos (style.css)
js/            lógica do site (app.js)
readmeassets/  imagens e GIFs usados neste README
profiles/      perfis de configuração (opcional, organizar seus .json)
```

## Solução de problemas

### Teensy 4.1

- **Mouse não é reconhecido no host**: confira a polaridade de D+/D- no header
  (invertido, o mouse não enumera) e o orçamento de corrente do VBUS (~0,5 A no
  projeto; switch com limite típico de ~0,85 A).
- **Teensy não aparece como serial no PC**: o cabo micro-USB pode ser
  "charge-only" (só carga). Use um cabo de dados.
- **Upload travado**: aperte o **botão PROGRAM** na placa. Segurar o botão por
  13 a 17 s apaga a flash e restaura o blink de fábrica.
- **Mouse some após um tempo**: confira o orçamento de corrente do VBUS (o switch
  de proteção corta em ~0,85 A).

### Pico (legado)

- **Cursor não mexe**: verifique o boot protocol do dongle (o firmware do Pico lê
  apenas boot protocol) e a polaridade de D+/D-.
- **Pico não aparece no PC**: o cabo pode ser "charge-only" (só carga). Segure
  BOOTSEL e veja se aparece a unidade `RPI-RP2`.
- **Scroll (roda) não ajusta o CPS**: em boot protocol o mouse pode enviar só 3
  bytes (botões, X, Y), sem o wheel. Se o ajuste por scroll não responder, o
  dongle não está enviando o 4º byte; nesse caso o ajuste funciona só pelo site.

## Pico vs Teensy 4.1

| Critério | Pico (RP2040) | Teensy 4.1 |
|---|---|---|
| 2 portas USB (host + device) | parcial (device nativo + host via PIO) | sim (host nativo + device nativo) |
| CPU | 2x Cortex-M0+ (133 MHz) | 1x Cortex-M7 (600 MHz) |
| FPU hardware | não | sim (single + double) |
| Dual-core | sim | não |
| RAM | 264 KB | 1 MB |
| EEPROM | 512 bytes (emulada em flash) | 4284 bytes (emulada em flash, wear leveling) |
| Biblioteca USB host | Pico-PIO-USB + TinyUSB | USBHost_t36 (parse de descriptor) |
| USB device | full-speed (12 Mbit/s) | high-speed (480 Mbit/s) |
| Polling rate | ~500 Hz | 1000 Hz (8 kHz com patch) |
| Mouses modernos | só 3 bytes estáveis | 4/8 bytes via descriptor |
| Preço no Brasil | R$ 19 a R$ 40 | R$ 240 a R$ 320 (promoção) · até R$ 880 (sem promoção/importado) |
| Veredito | melhor custo/benefício para aprender/prototipar | o teto prático para uso real |

<p align="center"><img src="readmeassets/teensyepipico.jpg" alt="Teensy 4.1 e Raspberry Pi Pico lado a lado" width="480"></p>

A Teensy 4.1 é o teto prático para passthrough HID: host nativo que faz parse do
report descriptor (mouses modernos funcionam), device high-speed e polling de
1000 Hz. O Pico continua sendo a escolha racional para aprender e prototipar,
expondo USB, PIO e concorrência, mas com host bit-banged e polling limitado a
~500 Hz.

## Versionamento

O projeto usa [Versionamento Semântico](https://semver.org/lang/pt-BR/). A versão
atual é **1.1.0**, e as mudanças de cada versão são registradas no
[`CHANGELOG.md`](CHANGELOG.md).

## Licença

Copyright (c) 2026 Otávio Londero. All rights reserved.

Este projeto **não possui licença de código aberto**. O código é disponibilizado
apenas para consulta e estudo; qualquer uso, cópia, modificação ou distribuição
requer autorização prévia e expressa do autor. Veja o arquivo [LICENSE](LICENSE).

O histórico do git registra a autoria e as datas das contribuições.
