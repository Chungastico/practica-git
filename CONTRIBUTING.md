# Guía de contribución — NovaBanco

## Reglas de commits

Usamos **Conventional Commits**. Formato: `tipo: descripción corta en imperativo`

| Tipo | Cuándo usarlo |
|------|---------------|
| `feat:` | Nueva sección o funcionalidad documentada |
| `fix:` | Corrección de error en documentación |
| `docs:` | Mejora de redacción sin cambio técnico |
| `chore:` | Tareas de mantenimiento (gitignore, deps, etc.) |
| `refactor:` | Reorganización sin cambio de contenido |

## Flujo de trabajo

1. **Nunca** trabajes directamente en `main`
2. Crea una rama descriptiva antes de empezar: `feat/nombre`, `fix/nombre`
3. Haz commits pequeños y frecuentes mientras trabajas
4. Antes del PR: limpia tus commits WIP con `git rebase -i`
5. El PR necesita al menos 1 aprobación antes del merge

## Secretos y variables de entorno

- Los secretos van en **1Password** — nunca en el código
- `.env.example` es la plantilla pública — usa placeholders vacíos
- Tu `.env` local está en `.gitignore` — es invisible para Git
- Si commiteas un secreto accidentalmente:
  1. Avisa al equipo inmediatamente
  2. Revoca la clave comprometida en el dashboard
  3. Limpia el historial: `git rm --cached .env`

## Mensajes de commit que NO aceptamos

❌ `fix`  
❌ `cambios`  
❌ `WIP` (en ramas que van a PR)  
❌ `asdfgh`  
❌ `arreglé cosas`
