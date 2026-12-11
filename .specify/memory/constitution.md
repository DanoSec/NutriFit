<!--
Sync Impact Report
Version change: sin versión ratificada → 1.0.0 (primera constitución)
Principios incorporados:
- I. Arquitectura y separación de responsabilidades
- II. Desarrollo guiado por especificaciones
- III. Contrato REST documentado con OpenAPI
- IV. Pruebas automatizadas y cobertura de negocio
- V. Control de cambios e integración continua
- VI. Gestión de secretos
- VII. Trazabilidad de las fuentes
Secciones añadidas: Alcance del producto, Revisión de cambios y Governance
  (se completan las secciones de la plantilla).
Secciones eliminadas: ninguna.
Tareas pendientes: ninguna.
-->

# NutriFit Constitution

## Core Principles

### I. Arquitectura y separación de responsabilidades

El frontend DEBE implementarse con HTML, CSS y JavaScript nativos. El backend
DEBE usar Python 3 con FastAPI y PostgreSQL como base de datos. La interfaz
web DEBE comunicarse con el backend a través de la API. En el backend, los
controladores HTTP, la lógica de negocio y el acceso a datos DEBEN mantenerse
separados. Las reglas de negocio DEBEN poder probarse sin iniciar el servidor HTTP.

**Verificación.** La revisión del plan y de los PR que afecten a la arquitectura
DEBE comprobar el stack en las dependencias y la configuración, y los límites
entre capas en la estructura y las importaciones del código.

### II. Desarrollo guiado por especificaciones

Toda funcionalidad nueva o cambio de comportamiento DEBE seguir Spec-Driven
Development (SDD) con Spec Kit. Antes de implementar, el equipo DEBE disponer
de una especificación con criterios de aceptación verificables, un plan técnico y
tareas derivadas.

**Verificación.** Cada PR funcional DEBE enlazar la especificación, el plan y las
tareas correspondientes. La revisión DEBE comprobar qué criterios de aceptación
satisface el cambio y dónde se verifican.

### III. Contrato REST documentado con OpenAPI

Todos los endpoints de producto DEBEN seguir un contrato REST documentado con
OpenAPI. El contrato DEBE describir los métodos, rutas, parámetros, cuerpos de
petición cuando correspondan y respuestas de éxito y error con sus códigos y
esquemas. Cada cambio de comportamiento público DEBE actualizar el contrato en
el mismo PR.

**Verificación.** Los PR que afecten a la API DEBEN incluir la validación del
documento OpenAPI generado por FastAPI y pruebas de contrato para las
operaciones modificadas que comprueben los códigos y los cuerpos documentados.

### IV. Pruebas automatizadas y cobertura de negocio

Toda funcionalidad nueva DEBE incorporar pruebas automatizadas que cubran sus
criterios de aceptación. La lógica de negocio DEBE mantener una cobertura de
líneas de al menos el 70 %. El cálculo DEBE incluir todos los módulos de negocio,
incluidos los que no se carguen durante la ejecución de las pruebas.

**Verificación.** GitHub Actions DEBE ejecutar las pruebas y publicar el informe
de cobertura con el alcance medido. La comprobación DEBE fallar si falla alguna
prueba o si la cobertura de la lógica de negocio queda por debajo del 70 %.

### V. Control de cambios e integración continua

Los commits DEBEN seguir Conventional Commits. Todo cambio a `main` DEBE
integrarse mediante pull request con al menos una aprobación humana y las
comprobaciones obligatorias de GitHub Actions en verde. La protección de
`main` DEBE exigir estas condiciones y bloquear los pushes directos.

**Verificación.** En cada PR, la revisión DEBE comprobar los mensajes de commit
y el resultado de CI. El equipo DEBE comprobar en la configuración de GitHub
que la regla aplicable a `main` exige el PR, la aprobación y los controles de CI.

### VI. Gestión de secretos

El equipo DEBE mantener los secretos fuera del código, los archivos versionados
y el historial de Git. La aplicación DEBE recibirlos en tiempo de ejecución
mediante variables de entorno o un gestor de secretos. Los archivos de ejemplo
DEBEN usar valores ficticios.

**Verificación.** CI DEBE escanear los cambios de cada PR en busca de secretos y
bloquear la integración ante hallazgos sin resolver. La revisión de los cambios
de configuración DEBE comprobar de dónde recibe sus credenciales la aplicación.

### VII. Trazabilidad de las fuentes

Los valores nutricionales y la información deportiva del catálogo DEBEN proceder
de fuentes contrastables. Cada registro DEBE permitir identificar la fuente
mediante una URL o referencia bibliográfica, la entidad responsable y la fecha de
consulta o versión. Una fuente PUEDE respaldar varios registros si el vínculo
entre cada registro y su referencia queda documentado.

**Verificación.** En cada PR que añada o modifique datos del catálogo, la revisión
DEBE comprobar que las referencias son localizables y respaldan los valores,
unidades, clasificaciones o descripciones incorporados.

## Alcance del producto

Las especificaciones DEBEN tomar como referencia [la propuesta de NutriFit](../../docs/propuesta.md).
El alcance esencial comprende la consulta de alimentos y el registro diario de
kilocalorías y macronutrientes, así como la consulta de ejercicios por grupo
muscular y la creación y el guardado de rutinas.

## Revisión de cambios

Cada PR DEBE aportar evidencias suficientes para verificar los principios
aplicables. La persona revisora DEBE resolver los incumplimientos con la persona
autora antes de aprobar el PR.

## Governance

Esta constitución rige las especificaciones, los planes y las revisiones del
proyecto. Toda enmienda DEBE proponerse mediante un PR que justifique el cambio,
identifique los principios afectados y describa la adaptación necesaria cuando
existan especificaciones, código o controles afectados. La enmienda se ratifica
al integrarse en `main` conforme al principio V. Cada enmienda DEBE conservar la
fecha de ratificación original y actualizar la fecha de última enmienda.

El versionado DEBE ser semántico. Un incremento mayor corresponde a cambios
incompatibles o a la retirada de obligaciones. Un incremento menor corresponde
a principios nuevos o ampliaciones sustanciales compatibles. Un parche
corresponde a correcciones que conservan las obligaciones vigentes.

La revisión DEBE evaluar el cumplimiento al preparar cada plan y antes de
integrar cada PR. Toda desviación que exija cambiar una obligación DEBE
tramitarse como enmienda antes de integrar el cambio afectado.

**Version**: 1.0.0 | **Ratified**: 2026-12-11 | **Last Amended**: 2026-12-11
