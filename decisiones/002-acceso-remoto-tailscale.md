# 002 · Acceso remoto: Tailscale, sin abrir puertos

- Fecha: 2026-12-17
- Estado: aceptada

## Contexto
La IP pública de Movistar cambia y puede haber CGNAT. Abrir puertos expone los servicios a todo internet.

## Decisión
Nada de redirección de puertos ni DDNS. El acceso desde fuera es solo por Tailscale (WireGuard), con aprobación de dispositivos y verificación en dos pasos en la cuenta.

## Consecuencias
Las IP 100.x de Tailscale no cambian y funcionan aunque haya CGNAT. Cada dispositivo que entre necesita la app. Alternativa futura sin depender de la empresa: Headscale.
