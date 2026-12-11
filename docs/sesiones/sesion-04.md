# Clase 4 · Calidad del código y resolución de la actividad 1

**Semana 4 · 14 – 18 de diciembre de 2026** · Clase por Zoom, 90 min · **Jueves 17 de diciembre de 2026, 20:00 h** (hora del centro de México, UTC−6)
**Guía de la semana:** [semana-04.md](../semanas/semana-04.md)
**Pregunta guía:** ¿Debe poder fusionarse un PR si las pruebas pasan, pero la cobertura baja?

> Las fechas vigentes son siempre las del aula. Las actividades se entregan en el aula. Contacto: foro "Pregúntale a tu profesor" y las clases por Zoom. Este repositorio es complementario y no es canal de contacto.

## Siglas de la clase

| Sigla o término | Qué significa |
|---|---|
| **DORA** | *DevOps Research and Assessment*: el programa de investigación de Forsgren, Humble y Kim (*Accelerate*, 2018) que propuso las cuatro métricas de entrega. |
| **MTTR** | *Mean Time To Restore*, tiempo medio de recuperación: cuánto se tarda en restablecer el servicio tras un fallo en producción. |
| **Quality gate** | Puerta de calidad: una condición automática (por ejemplo, cobertura mínima) que debe cumplirse para que un cambio avance. En GitHub es un check exigido por el ruleset. |
| **Cobertura** | Porcentaje de líneas del código que ejecutan las pruebas. Dice qué código se ejecutó, no si se comprobó bien. |
| **Linter** | Herramienta que revisa el estilo y errores evidentes sin ejecutar el código (en Ágora, `flake8`). |
| **SonarQube** | Plataforma que reúne en una pantalla varias señales de calidad: errores, vulnerabilidades, *code smells*, duplicación, complejidad y cobertura. SonarQube Cloud es su versión en la nube. |
| ***Code smell*** | Código que funciona, pero es difícil de entender o mantener (funciones largas, nombres confusos, duplicación). |
| ***Request changes*** | En una revisión de un PR, pedir cambios antes de que se fusione. Las otras opciones son *Comment* (comentar) y *Approve* (aprobar). |

## Objetivos

1. Explicar las cuatro métricas de *Accelerate* y por qué velocidad y estabilidad no se oponen (6.2).
2. Revisar un PR con comentarios, sugerencias y *request changes* (6.3 y 6.4).
3. Distinguir estilo, cobertura y análisis estático como señales de calidad (6.5 a 6.8).
4. Añadir un quality gate de cobertura al pipeline y exigirlo en la regla de `main`.
5. Resolver la actividad 1 en clase.

## Agenda

| Min | Bloque | Mensaje clave |
|---|---|---|
| 0–12 | Dónde va el pipeline y las cuatro métricas DORA | Velocidad y estabilidad no se oponen |
| 12–24 | Revisión de código en un PR y convenciones de estilo | Un PR es una conversación con evidencia |
| 24–38 | Cobertura y demo del quality gate | La regla debe ser evidente y acordada |
| 38–45 | SonarQube y laboratorio de la semana | Varias señales, una sola pantalla |
| 45–80 | **Resolución de la actividad 1** | El PR conecta dos repositorios con permisos distintos |
| 80–90 | Retrospectiva del bloque I, periodo no lectivo y adelanto de la clase 5 | — |

## Ideas clave

- **Cuatro métricas (6.2):** frecuencia de despliegue, tiempo de entrega de un cambio, MTTR y tasa de cambios fallidos. Las organizaciones que entregan más rápido también se recuperan antes y fallan menos.
- **Todos son responsables:** una métrica que premia a un grupo aislado (líneas escritas, errores encontrados) se puede "engañar" sin mejorar el producto.
- **Revisión de código (6.3 y 6.4):** busca errores de lógica, que se haya hecho lo pedido, que haya pruebas para el código nuevo y que se sigan las normas de estilo. En GitHub, un PR es una petición de revisión.
- **Estilo (6.5):** un linter homogeneiza el código. Si una regla nueva produce muchos avisos, se corrige poco a poco antes de bloquear el pipeline.
- **Cobertura (6.6):** un umbral absoluto (por ejemplo, 90 %) es fácil de explicar, pero deja pasar un PR que baja la cobertura sin cruzar el umbral. La alternativa es "la cobertura no baja": el mínimo se fija en la cobertura actual.
- **SonarQube (6.7 y 6.8):** agrega estándares, errores encubiertos, documentación, duplicación, complejidad, cobertura y arquitectura. Su propio quality gate se aplica sobre el código nuevo.

## Quality gate de cobertura en tu fork

1. En una rama nueva, copia `pipelines/github-actions/semana-04-quality-gate.yml` a `.github/workflows/quality.yml` y ajusta `COVERAGE_MIN`.
2. Abre el PR **dentro de tu fork** con el enlace de comparación (cambia `<usuario>` y `<rama>`):

   ```text
   https://github.com/<usuario>/eiec-tienda-agora-202611/compare/main...<rama>
   ```

3. Espera a que corra el workflow **Quality gate**. En el run, **Summary** muestra la tabla de cobertura.
4. Añade el check nuevo a la regla: *Settings → Rules → Rulesets → proteger-main → Require status checks to pass → Show additional settings → + Add checks*. Escribe `coverage` y haz **clic** en la sugerencia `coverage-gate` de *GitHub Actions* (no pulses Enter). **Save changes**.
5. Comprueba que la puerta se cierra: en una rama de prueba, sube `COVERAGE_MIN` por encima de tu cobertura y verifica que `coverage-gate` se pone en rojo.

> [!WARNING]
> En un fork, el botón **Compare & pull request** y el enlace que imprime `git push` proponen como destino el repositorio del curso. Usa el enlace de comparación del paso 2: así el PR se abre dentro de tu fork.

**Log de GitHub Actions** cuando la cobertura no llega al mínimo (para leer, no para copiar en la terminal):

```text
TOTAL               136     12    91%
FAIL Required test coverage of 94% not reached. Total coverage: 91.18%
30 passed, 3 deselected
Error: Process completed with exit code 1.
```

## Comandos para la terminal

```bash
python -m pytest -q --cov=app --cov-report=term-missing --cov-report=html
python -m pytest -q --cov=app --cov-fail-under=90
flake8 app tests
```

Con `make`: `make coverage` y `make lint`. Git Bash no trae `make`: usa los comandos de arriba. El informe HTML se abre con `start htmlcov/index.html`.

## Revisión entre pares y aprobaciones

- **Individual:** deja *Required approvals* en 0. GitHub no te deja aprobar tu propio PR y no cuenta la aprobación de alguien sin permiso de escritura en tu fork. Pide igualmente una revisión con comentarios y anota en la bitácora qué cambió por ella.
- **En equipo:** añade a tus compañeros como colaboradores del fork, con permiso de escritura, y exige 1 aprobación.

## Laboratorio (resumen)

Tienda Ágora es formativo: no se entrega ni suma puntos. Puedes trabajarlo individualmente o en equipo, y la evidencia va en tu `BITACORA.md`.

- **Base:** quality gate de cobertura activo y exigido en `main`; las pruebas que faltan para las líneas sin cubrir de `app/main.py`; revisión entre pares; retrospectiva del bloque I.
- **Intermedio:** `CODEOWNERS` y un linter más estricto (`ruff` o `black --check`).
- **Avanzado:** SonarQube Cloud con su quality gate; dos de las cuatro métricas medidas con los datos de tu fork.

Detalle en la [guía de la semana](../semanas/semana-04.md).

## Actividad 1

- Se resolvió en clase. El enunciado y la solución no se publican en este repositorio.
- **Entregables y fecha de entrega: consulta el aula.** Se entrega en el aula.
- Dudas individuales: foro "Pregúntale a tu profesor".

## Tareas de la semana

- [ ] Quality gate de cobertura en tu fork, con `coverage-gate` exigido en la regla de `main`.
- [ ] Un PR revisado por otra persona.
- [ ] En tu `BITACORA.md`: cobertura antes y después, y la retrospectiva del bloque I (qué mejoró, qué duele, qué sigue).
- [ ] Microtests del aula del Tema 6 (6.1 a 6.8). Fecha de cierre: consulta el aula.

**Preguntas de reflexión:** Responde la pregunta guía con un argumento a favor y uno en contra. ¿Qué métrica de calidad podría "engañarse" y qué comportamiento provocaría?

## Periodo no lectivo y próxima clase

- **Del 21 de diciembre al 3 de enero no hay clases.** Todo lo de ese periodo es opcional: ver [receso](../semanas/receso.md).
- **Clase 5:** jueves 7 de enero de 2027, 20:00 h, 60 min. Tema 7 (Jenkins) y presentación de la actividad 2. Lectura previa: Tema 7, apartado 7.2. Conviene tener Docker funcionando en tu equipo o en un Codespace.
