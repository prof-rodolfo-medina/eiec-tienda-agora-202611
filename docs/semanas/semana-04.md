# Semana 4 · 14 – 18 de diciembre de 2026

**Tema:** T6 Evaluación y calidad del código
**Clase 4** y resolución de la actividad 1 (90 min) · **jueves 17 de diciembre de 2026, 20:00 h** (si hay cambios, vale el aula)
**En el aula esta semana:** **entrega de la actividad 1** (fecha: consulta el aula) · microtests 6.1–6.8
**Pregunta guía:** ¿Debe poder fusionarse un PR si las pruebas pasan, pero la cobertura baja?

> Las fechas vigentes son siempre las del aula virtual. Dudas: foro "Pregúntale a tu profesor".

## Propósito

Añadir señales de calidad que no dependen del comportamiento funcional (estilo, cobertura, revisión humana, análisis estático) y acordarlas como equipo antes de convertirlas en una puerta automática. Cierra el primer bloque del curso.

## Antes de la sesión

- Tema 6 completo: métricas de Accelerate (6.2), revisiones de código (6.3 y 6.4), convenciones de estilo (6.5), cobertura (6.6) y SonarQube (6.7 y 6.8).
- Ejecutar `make coverage` y abrir `htmlcov/index.html`. Hay líneas de `app/main.py` sin cubrir **a propósito**. Git Bash no trae `make`; el equivalente es:

  ```bash
  python -m pytest -q --cov=app --cov-report=term-missing --cov-report=html
  start htmlcov/index.html
  ```

  En macOS o Linux, cambia `start` por `open` o `xdg-open`.

## Clase 4 (90 min)

| Min | Actividad | Mensaje clave |
|---|---|---|
| 0–12 | Dónde va el pipeline y las cuatro métricas DORA (frecuencia de despliegue, tiempo de entrega, MTTR, tasa de cambios fallidos) | Velocidad y estabilidad no se oponen |
| 12–24 | Revisión de código en un PR: comentarios, sugerencias, *request changes*; convenciones de estilo | Un PR es una conversación con evidencia |
| 24–38 | Cobertura: umbral absoluto o "la cobertura no baja" (Temas 4.5 y 6.6). Demo: quality gate en el PR | La regla debe ser evidente y acordada |
| 38–45 | SonarQube y laboratorio de la semana | Varias señales, una sola pantalla |
| 45–80 | **Resolución de la actividad 1**: el flujo completo en vivo, errores frecuentes y preguntas | El PR conecta dos repositorios con permisos distintos |
| 80–90 | Retrospectiva del bloque I, periodo no lectivo y adelanto de la clase 5 | — |

## Laboratorio

### Nivel base

1. Copia `pipelines/github-actions/semana-04-quality-gate.yml` a `.github/workflows/quality.yml` (copia el YAML desde GitHub o desde VS Code, no desde un PDF: el PDF pierde la sangría). Ajusta `COVERAGE_MIN` al valor que acuerde tu equipo.
   - El workflow se llama **Quality gate** y su job, **`coverage-gate`**. Es un check nuevo: cuando haya corrido una vez en tu PR, añádelo al ruleset de `main` (*Settings → Rules → Rulesets → proteger-main → Require status checks to pass → Show additional settings → + Add checks*). Haz **clic** en la sugerencia de *GitHub Actions*; no pulses Enter.
   - **Comprueba que la puerta se cierra:** sube `COVERAGE_MIN` por encima de tu cobertura actual en una rama de prueba y verifica que `coverage-gate` se pone en rojo. Una puerta que nunca falla no protege nada.
2. Encuentra las líneas sin cubrir de `app/main.py` (informe de cobertura) y escribe las pruebas que faltan.
3. **Revisión entre pares**: pide a otra persona (de tu equipo o de otro equipo) que revise tu PR con comentarios y, si hace falta, *request changes* (pedir cambios). Atiende los comentarios antes de fusionar y anota en la bitácora qué cambió por la revisión.
   - **Si trabajas individualmente:** deja *Required approvals* en **0**. GitHub no deja aprobar el PR propio, y la aprobación de alguien sin permiso de escritura en tu fork no cuenta: con 1 aprobación obligatoria, `main` quedaría bloqueada. La revisión se hace igual, con comentarios en tu PR (tu fork es público).
   - **Si trabajas en equipo:** añade a tus compañeros como colaboradores del fork (*Settings → Collaborators*, con permiso de escritura) y exige **1 aprobación** en la regla de `main` (*Require a pull request before merging → Required approvals*).
4. Retrospectiva del bloque I en la bitácora: qué mejoró, qué duele, qué sigue. Repite el diagnóstico de madurez solo en las dimensiones que cambiaron.

### Nivel intermedio

- Crea un archivo `CODEOWNERS` para que ciertas rutas (por ejemplo `.github/` y `app/cart.py`) pidan revisión automática.
- Añade un formateador o linter más estricto (`black --check` o `ruff`) y documenta en la bitácora cuántos avisos aparecieron y cómo decidieron tratarlos (Tema 6.5: corregir poco a poco antes de bloquear).

### Nivel avanzado

- **SonarQube Cloud** (gratuito para repositorios públicos): importa tu fork, completa `sonar-project.properties`, guarda el secreto `SONAR_TOKEN` y verifica el análisis en el PR.
- Define un *quality gate* que bloquee si aparecen *bugs* nuevos o duplicación en el código nuevo.
- Mide en tu fork dos de las cuatro métricas de Accelerate con los datos de GitHub (frecuencia de fusión a `main`, tiempo desde el primer commit del PR hasta la fusión).

## Evidencia de la semana (en tu bitácora; no se entrega)

- PR con el quality gate activo y revisado por otra persona.
- Cobertura antes y después.
- Retrospectiva del bloque I en la bitácora.

## Preguntas para reflexionar

1. Responde la pregunta guía con un argumento a favor y uno en contra.
2. ¿Qué métrica de calidad podría "engañarse" y qué comportamiento indeseado provocaría (Tema 6.2, "todos son responsables")?

## Notas para el docente

- Esta es la última clase antes del periodo no lectivo: dejar claro que en ese periodo no hay clases.
- Para la resolución de la actividad 1, tener preparado un fork de demostración y un PR de ejemplo.
- La revisión entre pares no exige aprobaciones a quien trabaja solo (ver el paso 3 del nivel base).
- Publicar en el aula el aviso con las actividades opcionales del [receso](receso.md).
