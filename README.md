# NovaBanco Docs

Documentación técnica oficial de **NovaBanco** — plataforma de banca digital API-first.

## ¿Qué es NovaBanco?

NovaBanco permite a empresas integrar servicios bancarios directamente en sus productos.
Ofrecemos transferencias, pagos, cobros y gestión de cuentas a través de una API REST moderna.

## Estado del proyecto

| Módulo | Estado | Versión |
|--------|--------|---------|
| API v1 | ✅ Estable | 1.0.0 |
| Webhooks | 🚧 Beta | 0.9.0 |
| SDK JavaScript | ⏳ Pendiente | — |

## Configuración del entorno

1. Clona el repositorio
2. Copia la plantilla de variables: `cp .env.example .env`
3. Abre **1Password** → nota _"NovaBanco Dev Keys"_ → copia los valores en tu `.env`
4. Verifica que Git no ve tu `.env`: `git status` → no debe aparecer

> ⚠️ Nunca compartas ni commitees tu archivo `.env`.
> Si lo commiteas accidentalmente, reporta al equipo inmediatamente.

## Inicio rápido

<!-- TODO: completar con ejemplos de integración básica -->

## Documentación

- [Arquitectura del sistema](docs/arquitectura.md)
- [Seguridad y autenticación](docs/seguridad.md)
- [Referencia de API](docs/api.md)

## Contribuir

Lee [CONTRIBUTING.md](CONTRIBUTING.md) antes de abrir un Pull Request.

## Arquitectura

NovaBanco está construido sobre una arquitectura de **microservicios**:

- **Gateway**: punto de entrada único, maneja auth y rate limiting
- **Core Banking**: lógica de cuentas y balances
- **Payments Engine**: procesamiento de transferencias
- **Notifications**: webhooks y alertas en tiempo real
