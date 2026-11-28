# Internación · Clínica UCEBOL

Sistema de internación de la Clínica UCEBOL que reemplaza el módulo del proveedor: tablero de camas en tiempo real, ingreso, registro por turno de enfermería (signos, notas, procedimientos, medicación contra orden médica), traslados, alta y reportes por turno y responsable.

**Estado:** archivado (solo lectura). Se cerró en la etapa de plan: tiene el PRD y las decisiones de arquitectura, pero no tiene código.

## Documentos

- Requisitos del producto (PRD, formato ECC): [`.claude/PRPs/prds/ucebol-internacion.prd.md`](.claude/PRPs/prds/ucebol-internacion.prd.md)
- Decisiones de arquitectura: [`docs/adr/`](docs/adr/README.md)
- Guía para trabajar con Claude Code + ECC: [`CLAUDE.md`](CLAUDE.md)

## Fases

1. Base, pacientes y seguridad
2. Camas e ingreso
3. Turno de enfermería
4. Alta, traslados y reportes
5. Piloto y corte con el proveedor

## Stack

Next.js 16 · Prisma 7 + Neon · Better Auth · Tailwind CSS 4 · Vercel. Ver [ADR-0001](docs/adr/0001-stack-base.md).
