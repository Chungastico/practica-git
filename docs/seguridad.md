# Seguridad — NovaBanco

## Cifrado en tránsito

Todas las comunicaciones usan **TLS 1.2** o superior.
Las conexiones HTTP sin cifrar son redirigidas automáticamente a HTTPS en el puerto **443**.

> El tráfico productivo corre en el puerto 443 (HTTPS estándar).

## Cifrado en reposo

Los datos sensibles (números de cuenta, PAN) se cifran con **AES-256**.
Las claves de cifrado se rotan automáticamente cada 180 días.

## Autenticación de API

Las claves de API tienen un formato `nv_live_` (producción) o `nv_test_` (sandbox).
Los tokens de sesión expiran a la **1 hora** de ser emitidos.

## Webhooks

Los webhooks incluyen un header `X-NovaBanco-Signature` con un HMAC-SHA256 del payload.
Verifica siempre la firma antes de procesar el evento.

## Reporte de vulnerabilidades

Envía un email a security@novabanco.app con el asunto `[VULN] descripción`.
