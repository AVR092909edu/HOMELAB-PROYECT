# Homelab · Acer Nitro 5

Mi primer homelab: un servidor casero sobre una Acer Nitro 5 (2019) con Proxmox VE, máquinas virtuales y Docker. Prioridades: aprender, documentar todo (bitácora y control de versiones) y seguridad.

## Cómo está organizado

| Carpeta / archivo | Qué guarda |
|---|---|
| `homelab-nitro5.html` | La guía: ruta por fases, lecciones, plano interactivo y bitácora. Se abre con doble clic en Chrome o Edge. |
| `bitacora/entradas/` | Una entrada por avance, escrita por la guía (`001-m1-limpieza.md`, …). |
| `bitacora/BITACORA.md` | La bitácora completa en un solo documento, escrita por la guía. |
| `bitacora/estado-guia.json` | Estado de todas las actividades, escrito por la guía. |
| `bitacora/chat/` | Avances y decisiones que salen de conversaciones con Claude. |
| `decisiones/` | Por qué se eligió cada cosa (una decisión por archivo). |
| `servicios/` | Configuración de cada servicio (`docker-compose`), a partir de la Fase 2. |

## Cómo se actualiza el repositorio

1. **Fuentes:** la guía HTML, el chat con Claude y los cambios hechos a mano en esta carpeta.
2. **Revisión:** cada 2 días Claude compara esta carpeta con el último commit y arma un informe.
3. **Aprobación:** nada se sube a GitHub sin aprobación explícita del dueño del proyecto.
4. **Commit y push** con un mensaje del estilo `bitácora: v0.8 · misiones 1 y 2 (#001–#004)`.

## Reglas

- Nunca guardar contraseñas, llaves, tokens, códigos de verificación ni la IP pública en este repositorio.
- Los secretos van en archivos `.env`, que están excluidos en `.gitignore`.
- Las IP y nombres de los documentos son ejemplos hasta que se instale cada pieza.
