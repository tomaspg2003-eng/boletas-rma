# Credenciales de este proyecto (solo nombres, nunca valores)

**Dueño:** Tomás (personal, negocio lateral) · **Nombre de repo propuesto:** `tomas-rma (boletas-rma)` · Regla general: `~/Developer/tomas-os/docs/tool-agnostic/NOMENCLATURA.md` § 2b.

## 1. En este proyecto
| Archivo | Qué es | Variables |
|---|---|---|
| `.env` | real, en `.gitignore` | `SUPABASE_PUBLISHABLE_KEY`, `SUPABASE_URL`, `VITE_SUPABASE_PROJECT_ID`, `VITE_SUPABASE_PUBLISHABLE_KEY`, `VITE_SUPABASE_URL` |
| `.env.example` | plantilla, va al repo | `VITE_SUPABASE_URL`, `VITE_SUPABASE_PUBLISHABLE_KEY`, `VITE_SUPABASE_PROJECT_ID`, `SUPABASE_URL`, `SUPABASE_PUBLISHABLE_KEY`, `SUPABASE_SERVICE_ROLE_KEY`, `APP_PASSWORD`, `APP_SESSION_SECRET`, `LOVABLE_API_KEY` |

Las llaves `publishable`/`anon` de Supabase son públicas por diseño (van al navegador). Los archivos reales nunca se suben al repo ni se copian a otro nivel.

## 2. De la empresa
Capa (no aplica: es personal). Hoy trae: ninguna variable todavía. Aquí van las credenciales que comparten todos los proyectos de Tomás (Gemini, correo, Microsoft/Google del negocio).

## 3. Globales (Tomás)
`~/Developer/tomas-os/.env`: Notion, Fathom, Stripe y tokens de respaldo de GitHub, Vercel y Supabase. Las cuentas de CLI (`gh`, `supabase`, `vercel`, `railway`, `gws`) viven en el llavero del Mac y se comparten entre proyectos.

## 4. Cómo montar este proyecto en otra máquina o herramienta
Copia la plantilla `.env.example` a `.env` (o `.env.local`) y llena el nivel 1; el nivel 2 y 3 los carga `scripts/lib/env.sh` con `TOS_ENV_LAYERS=`.
