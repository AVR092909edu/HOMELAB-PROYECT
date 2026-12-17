# 001 · Plataforma: Proxmox VE + máquinas virtuales + Docker

- Fecha: 2026-12-17
- Estado: aceptada

## Contexto
Una sola máquina (Nitro 5, 8 GB de RAM por ahora) debe servir a la familia y, a la vez, ser laboratorio para aprender Linux y seguridad.

## Opciones consideradas
- Ubuntu Desktop como servidor: gasta RAM en escritorio y amplía la superficie de ataque.
- Ubuntu/Debian Server + Docker directo: simple, pero todo en una sola canasta.
- Paneles de clics (CasaOS, Unraid, TrueNAS): esconden lo que pasa, contrario al objetivo de aprender.
- Proxmox VE + VMs + Docker.

## Decisión
Proxmox VE en el NVMe. VM 100 (Debian + Docker) para los servicios de la familia, VM 101 (Ubuntu Desktop) como laboratorio y, más adelante, VM 102 (Kali) en una red aislada.

## Consecuencias
Aislamiento entre servicios y experimentos, snapshots y respaldos por máquina. A cambio, más conceptos que aprender (puentes de red, almacenamiento). La RAM pasa a 16 GB antes de Immich.
