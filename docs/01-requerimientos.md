# Documento de requerimientos: sistema web de control de asistencia docente y registro digital del cumplimiento de clases en aula

**Universidad Iberoamericana del Ecuador (UNIB.E) · Trabajo de titulación · Versión 0.3 · Diciembre de 2026**

**Alineado con:** `modelado-del-sistema.docx` y contrato `openapi.yaml` versión 0.2.3

## 1. Propósito y alcance

Este documento reúne y actualiza la especificación de requerimientos del sistema web de control de asistencia docente y registro digital del cumplimiento de clases en aula. Integra los requerimientos funcionales y no funcionales validados a partir del cuestionario institucional (ítems 1 a 16) y los requerimientos derivados del análisis y diseño de la solución, identificados con los prefijos `RD` (funcionales) y `RNF` (no funcionales).

El sistema permite registrar la entrada y la salida del docente en cada clase programada (incluyendo el tema dictado como dato obligatorio al salir), validar la marcación contra el horario, el tiempo habilitado y la red institucional, consultar horarios y cumplimiento clase por clase, enviar avisos internos de clases próximas, gestionar catálogos y calendario académico, realizar correcciones con auditoría y generar reportes y un dashboard de indicadores.

**Interpretación acordada de «cumplimiento de clases».** El cumplimiento se determina como el estado de cada clase programada (`Programada`, `En curso`, `Cumplida`, `Con retraso`, `Incompleta` y `Sin registro`), derivado de la entrada y la salida frente al horario y los parámetros configurables. Al marcar la salida, el docente registra el **tema dictado (obligatorio)** y, de forma opcional, una **novedad**; ambos forman parte del registro de cumplimiento, pero no modifican el estado de la clase.

**Limitación declarada.** El sistema no valida la correspondencia del tema dictado contra el sílabo ni verifica físicamente la presencia del docente dentro de un aula específica. Solo comprueba que la marcación ocurrió dentro de la red institucional (IP configurable) y en la ventana de tiempo correspondiente al horario programado.

**Alcance de implementación para la titulación.** El sistema se desarrolla, se prueba y se presenta en la defensa como propuesta funcional en entorno de pruebas; su puesta en producción no forma parte del alcance. La biometría, la integración con otros sistemas académicos y el envío por correo electrónico quedan fuera de la implementación y se conservan documentados como respaldo o trabajo futuro.

**Limitación adicional: identidad.** Sin biometría, la identidad del docente depende de sus credenciales. Se mitiga registrando en cada marcación el usuario, la dirección IP y la hora del servidor (`America/Guayaquil`), e inmutabilizando todo cambio mediante registros de auditoría.

## 2. Estado del documento y fuentes

* **Cuestionario institucional:** aplicado a los directores de carrera de la UNIB.E (10 respuestas efectivas). Los resultados confirmaron la pertinencia de los requerimientos funcionales (`RF-01` a `RF-12`, excepto los opcionales fuera de alcance) y no funcionales (`RNF-13` a `RNF-16`), así como las preferencias clave sobre autenticación, margen de retraso, gestión de horarios, reportes y accesibilidad. *(Nota metodológica: la ausencia de respuestas de Talento Humano se documenta y mitiga en el Capítulo IV de la tesis; las funciones de dicho rol se delimitaron a partir del criterio académico y las necesidades de supervisión institucional).*
* **Requerimientos derivados:** surgen del análisis arquitectónico y de las decisiones de diseño acordadas entre backend y frontend.
* **Metodología y arquitectura:** SCRUM, arquitectura cliente-servidor (frontend en Angular + API REST en Node.js, Express y TypeScript + PostgreSQL) y pruebas unitarias y de integración (Objetivo Específico 4).

| Estado | Significado |
| --- | --- |
| **Aprobado** | Confirmado mediante los resultados de la encuesta y dentro del alcance de implementación |
| **Derivado (MVP)** | Requerimiento de diseño incluido en la implementación principal |
| **Deseable** | Incluido en el diseño como mejora de valor agregado (ej. carga por CSV) |
| **Fuera de alcance** | Se conserva como respaldo teórico o trabajo futuro; no se implementa en la titulación |

## 3. Actores

| Actor | Tipo | Descripción y responsabilidad en el sistema |
| --- | --- | --- |
| **Docente** | Humano | Marca su entrada y salida (con tema dictado), consulta sus horarios y cumplimiento propio, y recibe avisos de clase próxima en su bandeja interna. |
| **Director de Carrera** | Humano | Registra, modifica, desactiva y carga por CSV los horarios únicamente de su carrera; consulta cumplimiento, genera reportes y revisa el dashboard de su carrera; corrige registros de clases cerradas de su carrera; recibe el reporte mensual. |
| **Talento Humano** | Humano | Gestiona los catálogos académicos (períodos, carreras, materias, paralelos, aulas) y el calendario académico (feriados y suspensiones); consulta horarios, cumplimiento, reportes y dashboard de **todas las carreras**; corrige registros de clases cerradas; recibe el reporte mensual. |
| **Superadministrador** | Humano | Administra usuarios, roles y la asignación del catálogo fijo de permisos; configura los parámetros del sistema (`Settings`); carga docentes por CSV; consulta horarios, cumplimiento y la bitácora de auditoría en modo solo lectura. |
| **Sistema (planificador)** | Interno | Ejecuta los procesos programados en el servidor (`node-cron`): generación diaria de clases, evaluación y cierre de clases vencidas, avisos de clase próxima y reporte mensual. |
| **Sistema biométrico** | Externo | No implementado (alcance de titulación). |
| **Sistema de gestión académico** | Externo | No implementado (alcance de titulación). |
| **Servicio de correo institucional** | Externo | No implementado (trabajo futuro). |

## 4. Requerimientos funcionales del cuestionario

| ID | Ítem | Requerimiento | Alternativa o parámetro adoptado | Estado |
| --- | --- | --- | --- | --- |
| **RF-01** | 1 | Registrar la hora de entrada y de salida del docente en el aula | Incluye tema dictado obligatorio y novedad opcional al salir (`H-20`) | Aprobado |
| **RF-02** | 2 | Registrar la asistencia iniciando sesión en la plataforma web | **2a:** Correo institucional o cédula + contraseña | Aprobado |
| **RF-03** | 3 | Validar el registro mediante biometría | — | Fuera de alcance |
| **RF-04** | 4 | Habilitar el registro únicamente desde la red institucional (intranet) | Validación por rangos de IP configurables | Aprobado |
| **RF-05** | 5 | Aceptar el registro solo dentro del rango de horario de la clase asignada | Hora tomada siempre del servidor (`America/Guayaquil`) | Aprobado |
| **RF-06** | 6 | Clasificar el retraso a partir de un tiempo máximo desde el inicio de la clase | **6a:** 10 minutos (configurable). El registro permanece habilitado toda la clase | Aprobado |
| **RF-07** | 7 | Consultar en línea los horarios de clase asignados | Disponible según el alcance de cada rol (`_own`, `_program`, `_all`) | Aprobado |
| **RF-08** | 8 | Integrarse con el sistema de gestión académico para obtener horarios | — | Fuera de alcance |
| **RF-09** | 9 | Registrar y actualizar los horarios de los docentes | **9a:** Exclusivo del **Director de Carrera** (solo su carrera) | Aprobado |
| **RF-10** | 10 | Enviar notificaciones automáticas antes del inicio de cada clase | Bandeja interna del sistema; 15 minutos antes por defecto (configurable) | Aprobado |
| **RF-11** | 11 | Generar y enviar automáticamente un reporte mensual de retrasos e inasistencias | **11a:** **Talento Humano** (todas) y **Director de Carrera** (su carrera) | Aprobado |
| **RF-12** | 12 | Generar reportes personalizados de cumplimiento de asistencia docente | **12a:** Filtros por docente, carrera, rango de fechas y período académico | Aprobado |

## 5. Requerimientos no funcionales del cuestionario

| ID | Ítem | Requerimiento | Alternativas o precisión | Estado |
| --- | --- | --- | --- | --- |
| **RNF-13** | 13 | Interfaz intuitiva | Flujos simples orientados al uso diario en aula | Aprobado |
| **RNF-14** | 14 | Ayudas o indicaciones visuales que faciliten el uso | Mensajes de confirmación, errores claros y guías en formularios | Aprobado |
| **RNF-15** | 15 | Modo de accesibilidad para personas con discapacidad | **15a:** Alto contraste, ampliación de texto, lectores de pantalla y navegación por teclado (WCAG 2.1 AA) | Aprobado |
| **RNF-16** | 16 | Restringir el acceso a la información según el rol institucional | Autorización basada en un catálogo fijo de 19 permisos por módulo | Aprobado |

## 6. Requerimientos funcionales derivados

| ID | Requerimiento | Origen | Estado |
| --- | --- | --- | --- |
| **RD-01** | Evaluación y estado de cumplimiento por clase programada (`Programada`, `En curso`, `Cumplida`, `Con retraso`, `Incompleta`, `Sin registro`) | Ítems 1, 5, 6 y 12 | Derivado (MVP) |
| **RD-02** | Parámetros configurables desde `Settings`: tolerancia de retraso (10 min), margen de salida anticipada (10 min), anticipación del aviso (15 min), ventana de salida (30 min) y rangos de IP institucional | Ítem 6a y H-11 | Derivado (MVP) |
| **RD-03** | Cierre automático: si una clase no tiene salida o tuvo salida anticipada, queda `Incompleta` (prevalece sobre el retraso); sin entrada al fin de la clase, queda `Sin registro` | Criterio de diseño | Derivado (MVP) |
| **RD-04** | Corrección manual de cualquier clase cerrada por Director de Carrera (su carrera) o Talento Humano (todas), con motivo obligatorio y reevaluación del estado | Criterio de diseño | Derivado (MVP) |
| **RD-05** | Historial de auditoría de solo lectura (`AUDIT_LOG`) para acciones críticas: usuario, fecha, valor anterior, valor nuevo y motivo | Criterio de diseño | Derivado (MVP) |
| **RD-06** | Calendario académico con períodos, feriados y suspensiones (rango de fechas); las clases sin registro afectadas se eliminan y no se evalúan como incumplimiento | Criterio de diseño | Derivado (MVP) |
| **RD-07** | Gestión de usuarios, roles editables y asignación de un catálogo fijo de permisos | Ítem 16 | Derivado (MVP) |
| **RD-09** | Procesos programados (`node-cron`): generación diaria de clases, evaluación y cierre de clases vencidas, avisos previos y reporte mensual | Ítems 10 y 11 | Derivado (MVP) |
| **RD-10** | Consulta del cumplimiento clase por clase y exportación de reportes a Excel (`xlsx`) y PDF (`pdf`) | Ítem 12 | Derivado (MVP) |
| **RD-11** | Adaptador de biometría (solo conceptual) | Ítem 3 | Fuera de alcance |
| **RD-12** | Notificaciones en bandeja interna; correo institucional como trabajo futuro | Ítem 10 | Derivado (MVP en bandeja) |
| **RD-13** | Generación inmediata de las clases futuras hasta el fin del período al guardar/editar un horario (y al quitar un feriado), complementada por un proceso diario que asegura las clases faltantes | Criterio de diseño | Derivado (MVP) |
| **RD-14** | Horarios semanales por período académico sin solapamiento de docente ni de aula; al modificar un horario vigente se desactiva (`active = false`) y se crea uno nuevo, conservando clases pasadas o con registro | Criterio de diseño | Derivado (MVP) |
| **RD-15** | Gestión de catálogos académicos (períodos, carreras, materias, paralelos, aulas) por Talento Humano; carga masiva de horarios, catálogos y docentes por CSV en dos pasos (validar y confirmar) | Criterio de diseño | Derivado (MVP; CSV deseable) |
| **RD-16** | Control de acceso por permisos (`_own`, `_program`, `_all`) basado en 19 permisos agrupados por módulo (Sección 14) | Ítem 16 | Derivado (MVP) |
| **RD-17** | Alcance de modalidad: solo clases presenciales | Criterio de diseño | Declarado en alcance |
| **RD-18** | Dashboard de indicadores (`CU-09` / `H-18`): totales por estado, horas programadas frente a dictadas y porcentaje de cumplimiento | Ítem 12 | Derivado (MVP) |
| **RD-19** | Registros inalterables: usuarios, roles, catálogos y horarios no se eliminan, se desactivan; las correcciones crean un nuevo movimiento en `CORRECTION` | Refuerza RD-04 y RD-05 | Derivado (MVP) |
| **RD-20** | Ciclo de vida de cuentas: creación, edición, desactivación y restablecimiento de contraseña por el Superadministrador; cambio de contraseña propia | Criterio de diseño | Derivado (MVP) |
| **RD-21** | Datos de demostración sembrados (`seed`) para las pruebas y la defensa | Criterio de diseño | Derivado (MVP) |

*(Nota: **RD-08** referente a la entidad `sede` se retiró del MVP por no requerirse en el modelo de datos de 18 tablas).*

## 7. Requerimientos no funcionales derivados

| ID | Requerimiento | Origen |
| --- | --- | --- |
| **RNF-01** | Toda marcación y evaluación usa la hora del servidor (`America/Guayaquil`, offset `-05:00`), nunca el reloj del dispositivo cliente | Criterio de diseño |
| **RNF-02** | Una sola entrada y una sola salida por clase (`UNIQUE` en BD), a prueba de doble clic | Criterio de diseño |
| **RNF-03** | Seguridad de autenticación y API: contraseñas con hash (mínimo 8 caracteres, con al menos una letra y un número), JWT Bearer + `refresh_token` en cookie `HttpOnly` (`token_version` para revocación), bloqueo de login tras 5 fallos en 15 minutos (`429 TOO_MANY_ATTEMPTS`), validación de entradas y filtro por IP configurable | Ítems 2 y 4, API v0.2.3 |
| **RNF-04** | Protección de datos personales (LOPDP): no almacenar plantillas biométricas y aplicar mínimo privilegio | Criterio de diseño |
| **RNF-05** | Rendimiento: respuesta de marcación en 2 segundos o menos bajo la carga de prueba | Criterio de diseño |
| **RNF-06** | Respaldo de la base de datos y procedimiento de restauración documentado | Criterio de diseño |
| **RNF-07** | Accesibilidad según WCAG 2.1 nivel AA (precisa `RNF-15`) | Ítem 15 |
| **RNF-08** | Diseño responsivo para uso cómodo desde dispositivos móviles y escritorio | Criterio de diseño |
| **RNF-09** | Pruebas unitarias y de integración de reglas de marcación, horarios y permisos | Objetivo específico 4 |
| **RNF-10** | Retención y tratamiento de datos personales (LOPDP): solo documentado | Criterio de diseño |
| **RNF-11** | Cada marcación guarda usuario (`check_in_user_id` / `check_out_user_id`), IP y hora del servidor en `ATTENDANCE_RECORD` | Criterio de diseño |
| **RNF-12** | El filtro por IP institucional es configurable y desactivable en desarrollo para pruebas fuera del campus | RF-04 y criterio de diseño |

## 8. Reglas de negocio y parámetros

### Reglas generales de operación

| ID | Regla |
| --- | --- |
| **RN-01** | Solo se acepta la marcación de entrada y salida desde la red institucional (IP configurable). |
| **RN-02** | Una entrada y una salida por clase; la hora la toma siempre el servidor (`America/Guayaquil`). |
| **RN-03** | La entrada está habilitada durante toda la duración de la clase; si se registra después de `late_tolerance_minutes` (10 min por defecto), se marca con retraso (`late = true`). |
| **RN-04** | La salida exige `topic` (tema dictado) obligatorio y admite `notes` (novedad) opcional. Se permite hasta `check_out_window_minutes` (30 min por defecto) después del fin de la clase. |
| **RN-05** | Solo se evalúa el cumplimiento de las clases generadas como sesiones (`CLASS_SESSION`), excluyendo feriados y suspensiones. |
| **RN-06** | Un docente o un aula no pueden tener dos horarios activos solapados en el mismo período (`409 SCHEDULE_CONFLICT`). |
| **RN-07** | Nada se borra en datos históricos: una corrección sobre una clase cerrada crea un nuevo registro en `CORRECTION` y una entrada en `AUDIT_LOG`, y vuelve a evaluar el estado de la clase. |

### Estados de la clase

| Estado (API) | Etiqueta | Condición | Cuenta como dictada |
| --- | --- | --- | --- |
| `scheduled` | Programada | Clase generada que aún no inicia o no registra entrada dentro del horario | No (abierta) |
| `in_progress` | En curso | Docente marcó entrada y la ventana de cierre aún no finaliza | No (abierta) |
| `fulfilled` | Cumplida | Entrada a tiempo, salida registrada y sin salida anticipada | Sí |
| `late` | Con retraso | Entrada después de la tolerancia, con salida válida y sin salida anticipada | Sí |
| `incomplete` | Incompleta | Entrada sin salida al cierre de la ventana, o salida anticipada (prevalece sobre retraso) | Requiere revisión |
| `no_record` | Sin registro | Llega la hora de fin de la clase sin entrada registrada | No |

### Parámetros configurables (`SETTING`)

| Clave en API | Descripción | Valor por defecto |
| --- | --- | --- |
| `late_tolerance_minutes` | Tolerancia antes de marcar retraso en la entrada | 10 minutos |
| `early_exit_margin_minutes` | Margen antes del fin para considerar salida anticipada | 10 minutos |
| `notice_advance_minutes` | Anticipación del aviso interno de clase próxima | 15 minutos |
| `check_out_window_minutes` | Minutos después del fin en los que aún se admite la salida | 30 minutos |
| `allowed_ip_ranges` | Rangos de IP institucional (CIDR) permitidos para marcar | Configurable |

### Indicadores de cumplimiento (`CU-09` / `GET /reports/indicators`)

| Indicador | Cálculo |
| --- | --- |
| **Porcentaje de cumplimiento** | `(Cumplidas + Con retraso) ÷ Total de clases cerradas (Cumplidas + Con retraso + Incompletas + Sin registro)` |
| **Horas dictadas vs. programadas** | Comparación entre horas efectivas registradas y horas de las clases programadas en el rango |

## 9. Casos de uso

| ID | Caso de uso | Actor principal | Requerimientos |
| --- | --- | --- | --- |
| **CU-01** | Iniciar sesión (y renovar/cerrar sesión, cambiar contraseña) | Todos los roles | RF-02, RNF-03, RNF-16 |
| **CU-02** | Marcar entrada | Docente | RF-01, RF-04, RF-05, RF-06, RN-01 a RN-03 |
| **CU-03** | Marcar salida (con tema dictado obligatorio) | Docente | RF-01, RF-04, RF-05, RN-01, RN-02, RN-04 |
| **CU-04** | Consultar horarios | Todos los roles (según alcance) | RF-07 |
| **CU-05** | Recibir aviso de clase próxima | Docente (disparado por cron) | RF-10, RD-09, RD-12 |
| **CU-06** | Registrar y actualizar horarios | Director de Carrera (su carrera) | RF-09, RD-13, RD-14, RN-06 |
| **CU-07** | Generar reportes de cumplimiento (Excel/PDF) | Director de Carrera, Talento Humano | RF-12, RD-10 |
| **CU-08** | Recibir reporte mensual | Director de Carrera, Talento Humano (cron) | RF-11, RD-09, RD-12 |
| **CU-09** | Consultar dashboard de indicadores (`H-18`) | Director de Carrera, Talento Humano | RD-18 |
| **CU-10** | Gestionar usuarios, roles, permisos y auditoría | Superadministrador | RNF-16, RD-05, RD-07, RD-16, RD-20 |
| **CU-11** | Evaluar y cerrar cumplimiento de clases | Sistema (proceso programado) | RD-01, RD-02, RD-03, RD-09 |
| **CU-12** | Consultar cumplimiento por clase | Todos los roles (según alcance) | RD-10 |
| **CU-13** | Corregir registro con motivo | Director de Carrera (su carrera), Talento Humano | RD-04, RD-05, RD-19, RN-07 |
| **CU-14** | Gestionar calendario académico (feriados y suspensiones) | Talento Humano | RD-06 |
| **CU-15** | Gestionar catálogos académicos | Talento Humano | RD-15 |
| **CU-16** | Generar clases del día | Sistema (proceso programado) | RD-09, RD-13, RD-14 |
| **CU-17** | Cargar horarios, catálogos o docentes por CSV | Director (horarios), Talento Humano (catálogos), Superadmin (docentes) | RD-15 (deseable) |

## 10. Fuera de alcance y trabajo futuro

* Validación del contenido o tema dictado frente al sílabo.
* Recuperaciones de clases y suplencias entre docentes.
* Flujos de aprobación de justificaciones de inasistencia (las excepciones puntuales se cubren con `CU-13`).
* Single Sign-On (SSO) institucional y biometría real (`RF-03`, `RD-11`).
* Integración con un sistema académico externo (`RF-08`).
* Envío de notificaciones y reportes por correo electrónico institucional (parte de `RD-12`).
* Notificaciones push, aplicación móvil nativa y soporte de múltiples sedes.
* Verificación física de presencia en un aula específica.
* Clases virtuales o híbridas.

## 11. Supuestos y riesgos vigentes

| Tema | Situación | Mitigación o decisión |
| --- | --- | --- |
| **Encuesta sin respuesta de Talento Humano** | Se obtuvieron 10 de las 13 respuestas previstas (solo Directores de Carrera). | Transparentar en el Capítulo IV de la tesis y validar el perfil de Talento Humano en revisiones de sprint. |
| **Intranet y despliegue** | Falta confirmar rangos de IP reales de la UNIB.E y certificado HTTPS en intranet. | Rangos configurables en `SETTING` y bandera de entorno para desactivar el filtro en desarrollo (`RNF-12`). |
| **Identidad sin biometría** | Riesgo de marcación con credenciales de otro docente. | Registro de usuario, IP y hora del servidor en `ATTENDANCE_RECORD` (`RNF-11`) y auditoría (`RD-05`). |
| **Datos de prueba** | Sin integración a sistemas reales. | Script `seed` con datos de demostración (`RD-21`). |

## 12. Trazabilidad entre ítems del cuestionario y casos de uso

| Ítem | Requerimiento | Casos de uso |
| --- | --- | --- |
| 1 | RF-01 | CU-02, CU-03 |
| 2 | RF-02 | CU-01 |
| 3 | RF-03 | Fuera de alcance |
| 4 | RF-04 | CU-02, CU-03 |
| 5 | RF-05 | CU-02, CU-03 |
| 6 | RF-06 | CU-02 |
| 7 | RF-07 | CU-04 |
| 8 | RF-08 | Fuera de alcance |
| 9 | RF-09 | CU-06 |
| 10 | RF-10 | CU-05 |
| 11 | RF-11 | CU-08 |
| 12 | RF-12 | CU-07, CU-09, CU-12 |
| 13 a 15 | RNF-13 a RNF-15 | Transversales (verificados en pruebas de usabilidad y accesibilidad) |
| 16 | RNF-16 | CU-01, CU-10 |

## 13. Alcance de implementación y demostración

Para la defensa de titulación, el sistema funcional de punta a punta debe demostrar:

1. Inicio de sesión con correo o cédula y control de acceso por permisos para los cuatro roles.
2. Gestión de catálogos, feriados/suspensiones y horarios semanales con validación de cruces (`409 SCHEDULE_CONFLICT`).
3. Generación inmediata de clases futuras al guardar un horario y proceso diario de respaldo.
4. Marcación de entrada y salida (con tema dictado obligatorio) aplicando `RN-01` a `RN-04`.
5. Cierre automático y evaluación de cumplimiento (`Programada`, `En curso`, `Cumplida`, `Con retraso`, `Incompleta`, `Sin registro`).
6. Consulta de cumplimiento clase por clase y corrección manual con motivo y auditoría.
7. Dashboard de indicadores, reportes filtrables y exportación a Excel y PDF.
8. Bandeja interna de avisos (recordatorio de clase próxima y reporte mensual).
9. Configuración de parámetros en `Settings` y consulta de `AUDIT_LOG`.

## 14. Catálogo fijo de permisos y roles iniciales

La API y el frontend autorizan siempre por **permiso**, nunca por el nombre del rol. Los sufijos definen el alcance: `_own` (propio), `_program` (la carrera donde el usuario figura en `PROGRAM.director_id`) y `_all` (todas las carreras).

| Módulo | Permiso | Descripción | Roles iniciales |
| --- | --- | --- | --- |
| Usuarios y roles | `users.manage` | Cuentas y carga de docentes | SA |
| Usuarios y roles | `roles.manage` | Roles y asignación de permisos | SA |
| Académico | `catalogs.manage` | Períodos, carreras, materias, paralelos y aulas | TH |
| Académico | `calendar.manage` | Feriados y suspensiones | TH |
| Académico | `teachers.view` | Lista de docentes | Dir, TH, SA |
| Horarios | `schedules.view_own` | Ver sus horarios | Doc |
| Horarios | `schedules.view_program` | Ver los horarios de su carrera | Dir |
| Horarios | `schedules.view_all` | Ver todos los horarios | TH, SA |
| Horarios | `schedules.manage_program` | Crear, editar, desactivar y cargar horarios de su carrera | Dir |
| Asistencia | `attendance.register` | Marcar entrada y salida (exige ser docente registrado) | Doc |
| Cumplimiento | `compliance.view_own` | Ver sus clases | Doc |
| Cumplimiento | `compliance.view_program` | Ver las clases de su carrera | Dir |
| Cumplimiento | `compliance.view_all` | Ver todas las clases | TH, SA |
| Cumplimiento | `compliance.correct_program` | Corregir registros en su carrera | Dir |
| Cumplimiento | `compliance.correct_all` | Corregir registros en todas las carreras | TH |
| Reportes | `reports.view_program` | Reportes y dashboard de su carrera | Dir |
| Reportes | `reports.view_all` | Reportes y dashboard de todas las carreras | TH |
| Configuración | `settings.manage` | Parámetros del sistema | SA |
| Auditoría | `audit.view` | Bitácora de auditoría (solo lectura) | SA |

*(Abreviaturas: **Doc** = Docente, **Dir** = Director de Carrera, **TH** = Talento Humano, **SA** = Superadministrador).*

## 15. Historial de versiones

| Versión | Fecha | Cambios |
| --- | --- | --- |
| 0.1 | 17 de noviembre de 2026 | Primera versión: ítems de la encuesta, requerimientos derivados, casos de uso, reglas y supuestos. |
| 0.2 | 18 de noviembre de 2026 | Acota el alcance de titulación (sin biometría, integraciones ni correo), añade `RD-13` a `RD-21`, `RNF-10` a `RNF-12`, `RN-05` a `RN-07` y `CU-15` a `CU-17`. |
| **0.3** | **Diciembre de 2026** | **Sincronización con `modelado-del-sistema.docx` y `openapi.yaml` v0.2.3:** actualiza resultados de encuesta (10 directores), incorpora tema dictado obligatorio (`H-20`), fija los 6 estados de clase, los 5 parámetros configurables, la regla `RN-03` (tolerancia 10 min sin bloquear entrada), reasigna `CU-09` al dashboard de indicadores (`H-18`), retira `RD-08` (sede), actualiza seguridad (`refresh_token`, `429`, política de contraseñas) y reemplaza el borrador de matriz por el catálogo fijo de 19 permisos. |