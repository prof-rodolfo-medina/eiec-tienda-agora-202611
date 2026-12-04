# Clase 3 · Pruebas como llaves de paso

**Semana 3 · 7 – 11 de diciembre de 2026** · Clase por Zoom, 60 min · **Jueves 10 de diciembre de 2026, 20:00 h** (hora del centro de México, UTC−6)
**Guía de la semana:** [semana-03.md](../semanas/semana-03.md)
**Pregunta guía:** Si una prueba es una promesa ejecutable, ¿qué promesas hace hoy Tienda Ágora?

> Las fechas vigentes son siempre las del aula. Las actividades se entregan en el aula. Contacto: foro "Pregúntale a tu profesor" y las clases por Zoom. Este repositorio es complementario y no es canal de contacto.

## Siglas de la clase

| Sigla o término | Qué significa |
|---|---|
| **CI** | *Continuous Integration*, integración continua: cada cambio se integra en `main` y se verifica automáticamente. |
| **CD** | *Continuous Delivery*, entrega continua: cada cambio verificado queda listo para desplegarse. |
| **PR** | *Pull Request*: solicitud para integrar una rama en otra, con su conversación y sus checks. |
| **Check** | Resultado de un job del pipeline que GitHub muestra en el PR (verde o rojo). |
| **Ruleset** | Conjunto de reglas de GitHub que protege una rama, por ejemplo exigir un PR y ciertos checks. |
| **Artefacto** | Archivo que produce el pipeline y se guarda fuera del control de versiones (informes, paquetes). |
| **JUnit** | Formato XML de informes de pruebas que entienden casi todas las herramientas de CI. |

## Objetivos

1. Leer el log de un job en rojo y su informe JUnit sin entrar al servidor de CI.
2. Distinguir los tipos de pruebas del Tema 5 (5.3) y ubicar las de Tienda Ágora en la pirámide.
3. Leer, línea por línea, una prueba unitaria y una prueba de API, y entender qué hacen los marcadores y el `conftest.py`.
4. Separar la fase de commit en baterías que corren en paralelo, cada una con su informe (5.4), y mantener la regla de `main` al día.
5. Resolver dudas generales de la actividad 1.

## Agenda

| Min | Bloque | Mensaje clave |
|---|---|---|
| 0–5 | Puente con la clase 2: el log del PR rojo y su informe JUnit | El informe cuenta qué falló sin entrar al servidor de CI |
| 5–25 | Tipos de pruebas, la pirámide en Ágora, una unitaria y una de API línea por línea, marcadores y `conftest.py` | La unitaria localiza; la de API protege el contrato |
| 25–45 | Demo: jobs `lint`, `unit` y `api`; actualizar los checks exigidos; pipeline rojo y verde | Paralelizar acorta el feedback; cada job es un check |
| 45–50 | Laboratorio y niveles | — |
| 50–60 | Dudas de la actividad 1 | Fork, rama, commit, PR: origen y destino claros |

## Ideas clave

- **Una prueba es una promesa ejecutable:** describe un comportamiento y lo comprueba cada vez que cambia el código.
- **Tipos (5.3):** unitarias (una función, sin servidor), de integración o de API (el contrato HTTP: ruta, código de estado y JSON), de GUI, de aceptación, smoke tests (¿salió bien el despliegue?), manuales, de rendimiento y de seguridad. Lo importante es el acuerdo del equipo, no el nombre.
- **Pirámide (Cohn; Vocke, 2018):** muchas unitarias, rápidas y baratas; menos de API; pocas de humo. En Ágora hoy: 21 unitarias, 9 de API y 3 de humo.
- **Fixtures:** dejan el sistema en un estado conocido antes de cada prueba. En Ágora, el fixture `client` del `conftest.py` crea un almacén de carritos vacío para cada prueba de API.
- **Automatización (5.4):** versionar las pruebas con el código, separar baterías (carpetas o `@pytest.mark`), paralelizar, poner en cuarentena las pruebas inestables y dar retroalimentación accesible al desarrollador.
- **Llaves de paso:** cada job del pipeline es un check. Si cambias los jobs, cambian los checks, y la regla de `main` debe actualizarse.

## Leer un pipeline rojo

Abre el PR en rojo → **Details** del check → el paso en rojo → la línea que empieza por `E`.

**Log de GitHub Actions** (para leer, no para copiar en la terminal):

```text
Run python -m pytest -q --junitxml=reports/junit.xml --cov=app ...
E       AssertionError: assert {'status': 'fail'} == {'status': 'ok'}
tests/api/test_api.py:12: AssertionError
1 failed, 29 passed, 3 deselected
Error: Process completed with exit code 1.
```

> [!IMPORTANT]
> `Run ...` es el encabezado que GitHub Actions escribe en el log. **No es un comando**: si lo copias en Git Bash obtendrás `bash: run: command not found`. Los comandos para la terminal están en la sección siguiente.

Informe JUnit: en el run, **Summary → Artifacts**, descarga el artefacto de informes y abre el XML. Cada prueba es un `<testcase>`; la que falló trae dentro un `<failure message="...">` con la misma línea `E`.

## Comandos para la terminal

```bash
python -m pytest -q -m unit --junitxml=reports/unit.xml
python -m pytest -q -m api --junitxml=reports/api.xml
flake8 app tests
```

Con `make`: `make test-unit`, `make test-api` y `make lint`. Git Bash no trae `make`: usa los comandos de arriba.

## Dividir la fase de commit en tu fork

El `ci.yml` del repositorio del curso no cambia esta semana: sigue con el job `commit-stage`. La división es el **nivel intermedio** del laboratorio y se hace en tu fork.

1. En una rama nueva, edita `.github/workflows/ci.yml` para tener tres jobs: `lint`, y `unit` y `api` con `needs: lint`. El fragmento está en la [guía de la semana](../semanas/semana-03.md#nivel-intermedio).
2. Da un nombre distinto al artefacto de cada job, por ejemplo `informe-unit-${{ github.sha }}` e `informe-api-${{ github.sha }}`.
3. Abre el PR dentro de tu fork. Los tres jobs correrán, pero el PR quedará bloqueado esperando `commit-stage` (*Expected — Waiting for status to be reported*).
4. Actualiza la regla: *Settings → Rules → Rulesets → proteger-main → Require status checks to pass*. Quita `commit-stage` y, con *Add checks*, añade `lint`, `unit` y `api`. Guarda con *Save changes*.
5. Vuelve al PR: con los tres checks en verde, ya se puede fusionar.

> [!WARNING]
> En un fork, el botón **Compare & pull request** propone por omisión el repositorio del curso como destino. Cambia *base repository* a tu fork. Los PR se abren **dentro de tu fork**.

## Laboratorio (resumen)

Tienda Ágora es formativo: no se entrega ni suma puntos. Puedes trabajarlo individualmente o en equipo, y la evidencia va en tu `BITACORA.md`.

- **Base:** una historia del [backlog](../proyecto/enunciado.md#backlog) con su prueba unitaria y su prueba de API, escritas primero; PR en verde y fusionado.
- **Intermedio:** la fase de commit dividida en `lint`, `unit` y `api`, con informes JUnit y la regla de `main` actualizada.
- **Avanzado:** una prueba de aceptación *Dado / Cuando / Entonces* con `pytest-bdd`; una prueba en cuarentena con su justificación; los smoke tests contra tu API local.

Detalle en la [guía de la semana](../semanas/semana-03.md).

## Actividad 1 · Dudas

- Los últimos 10 minutos de la clase son para dudas generales. No se dan pasos ni la solución: la actividad se resuelve en la clase 4.
- **Enunciado, entregables y fecha de entrega: consulta el aula.** Se entrega en el aula.
- Antes de entregar, repasa la lista "Antes de entregar, comprueba que sabes explicar" en [actividades](../actividades/README.md).

## Tareas de la semana

- [ ] Una historia del backlog con prueba unitaria y prueba de API, fusionada en verde.
- [ ] En tu `BITACORA.md`: qué promesa nueva hace tu API y qué prueba la protege.
- [ ] Actividad 1: entrega en el aula (fecha: consulta el aula).
- [ ] Microtests del aula del Tema 5 (5.1 a 5.5). Fecha de cierre: consulta el aula.

**Preguntas de reflexión:** ¿Qué prueba de Tienda Ágora es más frágil y por qué? ¿Qué debería pasar con un PR cuyas pruebas pasan pero añade código sin probar?

## Próxima clase

Clase 4 (jueves 17 de diciembre, 20:00 h, 90 min): Tema 6 (evaluación y calidad del código). Quality gate de cobertura, revisión entre pares y resolución de la actividad 1.
