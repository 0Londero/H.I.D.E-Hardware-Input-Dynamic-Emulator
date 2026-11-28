# Mouse modernos (4+ bytes)

Firmware planejado para mouses modernos (relatórios de 4+ bytes, ex.: Razer,
Logitech gamer, etc.).

O host PIO-USB do RP2040 não é estável com esses mouses (ver README). Este
firmware exigirá host USB nativo (SIE de hardware), por exemplo o MAX3421E via
SPI, para funcionar.

Ainda não implementado.
