# Changelog

Todas as mudanças notáveis deste projeto serão documentadas neste arquivo.

O formato segue o [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) e este projeto adota o [Versionamento Semântico](https://semver.org/lang/pt-BR/).

## [1.1.0] - 2026-11-28

### Adicionado
- Firmware da Teensy 4.1 (`firmware/teensy_4_1/mouse/`): pass-through + rapid-fire + recoil control com host USB nativo (`USBHost_t36`, parse de report descriptor) e device high-speed, mantendo o protocolo JSON compatível com o site.
- Suporte a mouses modernos de 4/8 bytes via parse do report descriptor no host nativo.
- README reestruturado como Teensy-first, com passo a passo de setup da Teensy (Arduino IDE 2.x + Teensyduino, `USBHost_t36`, ArduinoJson 6.x) e o Pico como alternativa/legado.
- Nota no README sobre a alternativa MAX3421E (host USB dedicado via SPI) para o Pico.

### Alterado
- Polling rate do device: ~500 Hz (Pico) para 1000 Hz (Teensy).
- Estrutura do firmware reorganizada por hardware: `firmware/pi_pico_2040/` (legado) e `firmware/teensy_4_1/` (principal).
- Tabela comparativa Pico vs Teensy 4.1 com preços do Brasil atualizados.
- TODO.md atualizado: itens concluídos (report protocol, polling 1000 Hz) e obsoletos (UF2, PIO-USB, teste do Pico) pela reorientação Teensy-first.
- README: nota de instalação alternativa da USBHost_t36 via ZIP do GitHub (fallback quando o Library Manager não a encontra).
- Firmware da Teensy: limpeza de avisos de compilação (-Wsign-compare no constrain), usando literais sem sinal (50u, 1000u).
- Licença: MIT removida; projeto passa a "All rights reserved" (Copyright (c) 2026 Otávio Londero), com aviso no README e cabeçalho de copyright em todos os arquivos de código.
- README: fotos da montagem e do produto completo (Teensy 4.1) adicionadas nas seções O que é, Materiais, Montagem e Pico vs Teensy.
- README: fotos da minha solda do Pico (frente e verso) adicionadas na seção de montagem do Pico.

### Removido
- Seção "A utopia: Teensy 4.1" do README (narrativa de preço/importação).
- Placeholder `firmware/pi_pico_2040/mouse_modernos/`.
- TODO.md removido do repositório (mantido apenas localmente, fora do controle de versão).

### Observação
- O site (html/js/css) não precisou de mudanças: a Teensy aparece no seletor de portas normalmente (sem filtro de VID/PID no Web Serial).

## [1.0.0] - 2026-11-04

### Adicionado
- Nova identidade do projeto: **HIDE · Hardware Input Dynamic Emulator**.
- Cabeçalho da interface web com nome do hardware (Raspberry Pi Pico RP2040), botão de especificações e versões (App e Firmware).
- Painel de especificações de hardware na interface (CPU, clock, SRAM, Flash, USB, FPU).
- Controle de versão centralizado no frontend (`APP_VERSION` e `FIRMWARE_VERSION`).
- Este arquivo (`CHANGELOG.md`).

### Alterado
- Renomeado "HID Automation Suite" para "HIDE · Hardware Input Dynamic Emulator".
- Versões do aplicativo e do firmware reiniciadas em 1.0.0 (base para publicação no GitHub).

### Observação
- Versões internas anteriores (firmware até v3.7) foram consolidadas nesta versão 1.0.0 inicial.
