# NutriFit

## Problema y usuarios

Muchas personas desconocen cómo interpretar la información nutricional de los alimentos y cómo organizar una rutina de entrenamiento adaptada a los grupos musculares que desean trabajar.

NutriFit pretende centralizar estos conocimientos en una aplicación web educativa y de gestión personal, dirigida a personas interesadas en mejorar sus conocimientos y hábitos de alimentación y actividad física.

## Funcionalidad 1 — Nutrición

Consultar información nutricional de alimentos, comprender sus macronutrientes y registrar el consumo diario para calcular y almacenar las kilocalorías, proteínas, carbohidratos y grasas consumidas.

## Funcionalidad 2 — Entrenamiento deportivo

Consultar ejercicios clasificados por grupos musculares, conocer sus características y seleccionar ejercicios para crear y guardar rutinas de entrenamiento personalizadas.

## Stack

- **Frontend:** Vanilla HTML, CSS y JavaScript, evitando frameworks innecesarios y facilitando la comprensión del código por parte del equipo.
- **Backend:** Python 3 con FastAPI.
- **Base de datos:** PostgreSQL.
- **Control de versiones:** Git y GitHub.
- **Integración continua:** GitHub Actions.
- **Metodología de desarrollo:** Spec-Driven Development (SDD) mediante GitHub Spec Kit v1.4.3.

## Agentes de IA

- **Agente principal:** OpenAI Codex.
- **Plan B:** GitHub Copilot, en caso de agotar la cuota del agente principal.

## Equipo

| Integrante | Responsabilidad principal |
|---|---|
| Daniel  | Coordinación, gestión del repositorio y revisión técnica. |
| Víctor | Desarrollo del módulo de nutrición. |
| Gabriel | Desarrollo del módulo de entrenamiento deportivo. |
| Álvaro | Apoyo transversal a ambos módulos, integración y pruebas. |

## Riesgos

- **Exceso de alcance:** intentar incorporar demasiadas funcionalidades. Se priorizarán los requisitos esenciales y se aplazarán las características secundarias.
- **Fiabilidad de los datos:** utilizar información nutricional o deportiva incorrecta. Se emplearán fuentes contrastables y un catálogo inicial limitado.
- **Integración entre módulos:** incompatibilidades entre las aportaciones de los integrantes. Se definirán contratos de API y se revisarán los cambios mediante pull requests.
- **Consumo de la cuota de IA:** agotar los límites de los agentes durante el desarrollo. Se registrará el consumo y se contemplará el uso de agentes alternativos o el desarrollo manual.
- **Errores generados por IA:** incorporación de código incorrecto, inseguro o difícil de mantener. Se realizarán revisiones humanas, pruebas automatizadas y comprobaciones mediante integración continua.

Si el proyecto excede el presupuesto de tiempo, se recortarán los catálogos, las recomendaciones avanzadas y las opciones de personalización, manteniendo las dos funcionalidades principales y sus pruebas.
