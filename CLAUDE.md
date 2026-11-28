# Internación · Clínica UCEBOL

Sistema de internación de la Clínica UCEBOL que reemplaza el módulo del proveedor: tablero de camas en tiempo real, ingreso, registro por turno de enfermería (signos, notas, procedimientos, medicación contra orden médica), traslados, alta y reportes por turno y responsable.

## Cómo trabajar en este proyecto (ECC)

Este proyecto se planifica y construye con el plugin **ECC** (`ecc@ecc`):

1. Leer el PRD: `.claude/PRPs/prds/ucebol-internacion.prd.md`, y las decisiones en `docs/adr/`.
2. Planificar la siguiente fase pendiente del PRD con `/prp-plan` (o `/ecc:blueprint` para varias fases).
3. Implementar con `/prp-implement` y TDD (`tdd-workflow`).
4. Antes de cada commit: `/code-review`, y `security-review` si se tocan auth, datos sensibles o dinero.
5. Nueva decisión de arquitectura → nuevo ADR en `docs/adr/` (skill `architecture-decision-records`).
6. Al cerrar una fase, marcarla `complete` en la tabla de fases del PRD.

## Stack

Next.js 16 · TypeScript · Tailwind CSS 4 · Prisma 7 + Neon (PostgreSQL) · Better Auth · Vitest · pnpm · Vercel (ver ADR-0001).
Next.js 16 tiene cambios incompatibles: leer `node_modules/next/dist/docs/` antes de escribir código. Referencia de patrones ya resueltos: `../farmacia-ucebol`.

## Comandos

Por definir en la fase 1 (`pnpm dev`, `pnpm build`, `pnpm test`, `pnpm lint`, `pnpm typecheck`).

## Reglas del proyecto

- Interfaz y textos en español de Bolivia; moneda Bs (y USD donde aplique).
- Dinero siempre en enteros (centavos); nunca `float` para montos.
- Secretos solo en `.env` (ignorado por git); `.env.example` sin valores reales.
- Commits en español y **sin** líneas `Co-Authored-By` ni firmas de Claude.
- **Datos de salud:** acceso por rol mínimo, bitácora de auditoría inmutable, nada de datos de pacientes en logs, URLs ni mensajes de error; revisión con `healthcare-phi-compliance` y `security-review` antes de producción (ADR-0002).
- Turnos del dominio en hora America/La_Paz: emergencia/internación 08:00–14:00, 14:00–20:00, 20:00–08:00; consulta externa 08:00–18:00.
