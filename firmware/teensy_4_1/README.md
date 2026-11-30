# Teensy 4.1

Firmware do H.I.D.E para a Teensy 4.1 (NXP i.MX RT1062): pass-through + rapid-fire + recoil control com host USB nativo (USBHost_t36, parse de report descriptor) e device high-speed.

O sketch está em [`mouse/`](mouse/) (abra `mouse/mouse.ino` no Arduino IDE).

Configuração de build (Tools):
- Board: Teensy 4.1
- USB Type: Serial + Keyboard + Mouse + Joystick
- CPU Speed: 600 MHz

Bibliotecas: USBHost_t36 (Paul Stoffregen) e ArduinoJson 6.x (não v7).
