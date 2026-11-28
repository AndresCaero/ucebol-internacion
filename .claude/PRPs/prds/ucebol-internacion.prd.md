# Internación · Clínica UCEBOL

## Planteamiento del problema

Internación registra, en cada turno, el estado, los procedimientos y la medicación de los pacientes internados en el módulo de un proveedor externo. La clínica decidió reemplazar ese módulo por uno propio que siga el flujo real del servicio: camas, ingreso, turnos de enfermería, medicación, traslados y alta. También debe dar a jefatura el control por turno y por responsable que hoy se arma a mano en un Excel.

## Evidencia

- Decisión del Jefe de Sistemas (2026-11-28): reemplazar los módulos de triaje e internación del proveedor.
- Hoy existe una revisión manual 4 veces al día para contar registros por turno y responsable (turnos de internación: 08:00–14:00, 14:00–20:00 y 20:00–08:00).
- Número de camas, pisos y salas, y qué datos se migran del proveedor: **supuesto, validar en la fase 1**.

## Solución propuesta

Un sistema web de internación con:
- un tablero de camas en tiempo real (libre, ocupada, en limpieza, mantenimiento, reservada);
- ingreso de pacientes desde emergencia, consulta externa o cirugía;
- registro por turno de signos vitales, notas de enfermería, procedimientos y administración de medicación contra la orden médica;
- entrega de turno, traslados y alta.

Cada registro queda firmado por quién lo hizo y en qué turno. Así sale solo el reporte por turno y responsable que hoy se cuenta a mano.

## Hipótesis clave

Creemos que un sistema de internación organizado por turnos, con medicación contra orden médica y registro firmado, dará a enfermería un flujo más rápido y a jefatura el control por turno sin conteos manuales.
Sabremos que acertamos cuando el reporte por turno salga del sistema sin revisión manual y el 100% de las dosis programadas quede registrada como administrada o como omitida con motivo.

## Lo que NO construimos

- Historia clínica completa, consulta externa, citas ni facturación: siguen en el sistema del proveedor por ahora.
- Integración automática con el proveedor: no hay API conocida. La migración de datos históricos es una pregunta abierta.
- Prescripción médica electrónica completa con interacciones: el MVP registra la orden y su administración.

## Métricas de éxito

| Métrica | Meta | Cómo se mide |
|---|---|---|
| Dosis programadas con registro (administrada u omitida con motivo) | 100% | Reporte de medicación por turno |
| Tiempo para saber cuántas camas libres hay | < 5 segundos | Tablero |
| Conteos manuales por turno | 0 | Reemplazo del Excel de control |

## Preguntas abiertas

- [ ] Normativa boliviana sobre registros clínicos electrónicos y protección de datos de salud: TBD, necesita investigación.
- [ ] Registro único de pacientes compartido con `ucebol-triaje`: ¿base de datos compartida o integración por API? Hay que decidirlo antes de la fase 1 de ambos.
- [ ] ¿Cuántas camas, pisos y salas hay? ¿Hay aislamiento o UTI?
- [ ] ¿Qué datos se migran del proveedor (pacientes internados al momento del cambio, historial)?
- [ ] ¿Los médicos cargan la orden médica en el sistema o la transcribe enfermería?
- [ ] ¿Se necesita firma o validación del médico tratante en el alta?

---

## Usuarios y contexto

**Usuario principal**
- **Quién**: licenciada o licenciado de enfermería de internación, en su turno.
- **Comportamiento actual**: registra estado, procedimientos y medicación en el módulo del proveedor.
- **Detonante**: inicio de turno, hora de medicación, ingreso, traslado o alta.
- **Estado de éxito**: entrega el turno con todo registrado y sin pendientes.

**Usuarios secundarios**
- Médico tratante: da la orden médica y el alta.
- Jefatura de enfermería / Sistemas: tablero, reportes por turno y responsable.
- Admisión: asigna cama al ingreso.

**Trabajo por hacer**
Cuando empiezo mi turno, quiero ver mis pacientes, qué medicación toca a qué hora y qué dejó pendiente el turno anterior, para cuidar sin olvidar nada y entregar el turno limpio.

**No usuarios**
Pacientes y familiares (sin acceso en el MVP).

---

## Detalle de la solución

### Capacidades (MoSCoW)

| Prioridad | Capacidad | Justificación |
|---|---|---|
| Must | Tablero de camas por piso y sala con estados | Visión inmediata del servicio |
| Must | Ingreso: paciente, origen, médico tratante, diagnóstico de ingreso, cama | Inicio del episodio |
| Must | Signos vitales y notas de enfermería por turno | Reemplaza el registro del proveedor |
| Must | Orden médica y administración de medicación (hora programada, administrada u omitida con motivo, quién) | Seguridad del paciente |
| Must | Procedimientos realizados | Registro del turno |
| Must | Alta (tipo de alta, fecha, médico) y liberación de la cama a limpieza | Cierre del episodio |
| Must | Roles, bitácora de auditoría inmutable y registro firmado por usuario y turno | Datos de salud |
| Should | Entrega de turno con pendientes | Continuidad del cuidado |
| Should | Reporte por turno y responsable (Excel/PDF) | Reemplaza el conteo manual |
| Should | Traslados entre camas | Movimiento real |
| Could | Pantalla de tablero en el puesto de enfermería | Visibilidad |
| Won't | Historia clínica completa | Fuera de alcance |

### Alcance del MVP

Tablero de camas, ingreso, signos vitales, notas, medicación contra orden, procedimientos, alta, roles y auditoría.

### Flujo de usuario

Admisión asigna una cama → enfermería ve al paciente en su turno → registra signos, procedimientos y medicación a su hora → entrega el turno → el médico da el alta → la cama pasa a limpieza y luego a libre.

---

## Enfoque técnico

**Factibilidad**: MEDIA. Es técnicamente directo, pero los datos de salud exigen controles de acceso, auditoría y respaldo, y reemplazar un sistema en uso requiere migración y capacitación.

**Notas de arquitectura**
- Datos de salud: acceso por rol, bitácora de auditoría de solo escritura, sin datos del paciente en logs ni URLs, respaldo diario (ADR-0002).
- Turnos fijos de 08:00–14:00, 14:00–20:00 y 20:00–08:00 en hora America/La_Paz como concepto del dominio.
- Tablero en tiempo real: revalidación periódica o streaming; decidir en la fase 2.

**Riesgos técnicos**

| Riesgo | Probabilidad | Mitigación |
|---|---|---|
| Doble registro durante la transición con el proveedor | A | Plan de corte por servicio y fecha, en la fase 5 |
| Exposición de datos de salud | M | Roles mínimos, auditoría, revisión de seguridad antes de producción |
| Registro de pacientes duplicado con triaje | A | Decidir el registro único antes de la fase 1 |

---

## Fases de implementación

| # | Fase | Descripción | Estado | Paralelo | Depende | Plan PRP |
|---|---|---|---|---|---|---|
| 1 | Base, pacientes y seguridad | Stack, registro de pacientes (decisión compartida), roles, auditoría | pending | - | - | - |
| 2 | Camas e ingreso | Tablero, estados de cama, ingreso y asignación | pending | - | 1 | - |
| 3 | Turno de enfermería | Signos, notas, procedimientos, orden médica y medicación | pending | - | 2 | - |
| 4 | Alta, traslados y reportes | Alta, traslados, entrega de turno, reporte por turno y responsable | pending | - | 3 | - |
| 5 | Piloto y corte | Prueba en un piso o turno, migración y plan de reemplazo | pending | - | 4 | - |

### Detalle de fases

**Fase 1: Base, pacientes y seguridad**: roles, auditoría y registro de pacientes. Éxito: cada acción queda en la bitácora y un rol sin permiso no ve datos clínicos.

**Fase 2: Camas e ingreso**: tablero y asignación. Éxito: un ingreso ocupa la cama y el tablero lo refleja.

**Fase 3: Turno de enfermería**: registro clínico del turno. Éxito: una dosis programada queda administrada u omitida con motivo y responsable.

**Fase 4: Alta, traslados y reportes**: cierre del episodio. Éxito: el reporte por turno coincide con los registros.

**Fase 5: Piloto y corte**: uso real controlado. Éxito: un turno completo trabaja solo en el sistema nuevo.

### Notas de paralelismo

Las fases son secuenciales: cada una usa el modelo y los permisos de la anterior.

---

## Registro de decisiones

| Decisión | Elección | Alternativas | Justificación |
|---|---|---|---|
| Relación con el proveedor | Reemplazar su módulo de internación | Complementar; piloto | Decisión del Jefe de Sistemas (2026-11-28) |
| Proyecto | Separado de triaje | Un solo sistema hospitalario | Decisión del Jefe de Sistemas; el registro de pacientes queda como pregunta abierta |
| Repositorio | Privado | Público | Datos de salud |
