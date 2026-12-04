# Semana 3 · 7 – 11 de diciembre de 2026

**Tema:** T5 Pruebas
**Clase 3** (60 min) · **jueves 10 de diciembre de 2026, 20:00 h** (si hay cambios, vale el aula)
**En el aula esta semana:** microtests 5.1–5.5 · actividad 1 en curso
**Pregunta guía:** Si una prueba es una promesa ejecutable, ¿qué promesas hace hoy Tienda Ágora?

> Las fechas vigentes son siempre las del aula virtual. Dudas: foro "Pregúntale a tu profesor".

## Propósito

Usar la pirámide de pruebas para decidir qué probar y dónde, separar las baterías para paralelizarlas y entregar informes que el desarrollador pueda leer sin entrar al servidor de CI.

## Antes de la sesión

- Tema 5 completo, en especial 5.3 (tipos de pruebas), 5.4 (automatización: versionar, paralelizar, separar baterías, cuarentena) y 5.5 (caso práctico).
- Revisar en el repositorio: `tests/unit`, `tests/api`, `tests/smoke`, los marcadores en `pytest.ini` y el `conftest.py`.

## Clase 3 (60 min)

| Min | Actividad | Mensaje clave |
|---|---|---|
| 0–5 | Puente con la clase 2: leer el log del PR rojo y su informe JUnit | El informe cuenta qué falló sin entrar al servidor de CI |
| 5–25 | Tipos de pruebas y la pirámide aplicada a Tienda Ágora; una unitaria sobre `CartStore` y una de API del flujo de carrito, línea por línea; marcadores y el `conftest.py` | La unitaria localiza; la de API protege el contrato |
| 25–45 | Demo: dividir la fase de commit en los jobs `lint`, `unit` y `api` con informes JUnit; actualizar los checks exigidos de `main`; pipeline rojo y verde | Paralelizar acorta el feedback; cada job es un check |
| 45–50 | Laboratorio: elegir una historia del backlog | — |
| 50–60 | Dudas sobre la **actividad 1** (entrega: consulta el aula) | Fork, rama, commit, PR: origen y destino claros |

## Laboratorio

### Nivel base

Elige **una** historia del [backlog](../proyecto/enunciado.md#backlog) (por ejemplo `GET /products/count` o `GET /products?search=café`) y desarróllala con pruebas primero:

1. Escribe la prueba unitaria y la de API; verifica que fallan (`python -m pytest -q -m unit`).
2. Implementa lo mínimo para que pasen.
3. Abre el PR; el pipeline debe quedar verde.

> Si eliges `/products/count`, cuidado con el orden de rutas: FastAPI evalúa en orden y `/products/{product_id}` podría capturar `count`. Es una buena microlección de diseño de rutas.

### Nivel intermedio

Separa la fase de commit en jobs que corran en paralelo, cada uno con su informe:

```yaml
jobs:
  lint:
    runs-on: ubuntu-latest
    steps: [ ... flake8 ... ]
  unit:
    needs: lint
    runs-on: ubuntu-latest
    steps: [ ... python -m pytest -m unit --junitxml=reports/unit.xml ... ]
  api:
    needs: lint
    runs-on: ubuntu-latest
    steps: [ ... python -m pytest -m api --junitxml=reports/api.xml ... ]
```

Publica los XML con `actions/upload-artifact` y, si quieres verlos en el resumen del run, con una acción de informes JUnit.

> [!WARNING]
> **Dos trampas al dividir el job.**
> - El check `commit-stage` deja de existir y aparecen tres nuevos: `lint`, `unit` y `api`. La regla de `main` seguirá esperando `commit-stage` (*Expected — Waiting for status to be reported*) y ningún PR se podrá fusionar. Edita el ruleset: *Settings → Rules → Rulesets → proteger-main → Require status checks to pass*, quita `commit-stage` y añade los tres. Si no aparecen en *Add checks*, deja que el workflow corra una vez en el PR (o *Actions → Run workflow*) y recarga.
> - Dos jobs no pueden subir un artefacto con el mismo nombre: usa, por ejemplo, `informe-unit-${{ github.sha }}` e `informe-api-${{ github.sha }}`.
>
> El `ci.yml` del repositorio del curso no cambia esta semana: sigue con el job `commit-stage`. Esta división es solo para tu fork.

### Nivel avanzado

- **Pruebas de aceptación** en lenguaje natural (Tema 5.3) con `pytest-bdd`: un escenario *Dado / Cuando / Entonces* para "comprar con código de descuento".
- **Cuarentena** (Tema 5.4): marca una prueba como `@pytest.mark.skip(reason=...)` y explica en tu bitácora cuándo se justifica y cuándo debe salir de la cuarentena. Si quieres asociarla a un *issue*, actívalos antes en tu fork (*Settings → General → Features → Issues*): en los forks vienen desactivados.
- Ejecuta los smoke tests contra tu API local: `make run` en una terminal y `make smoke` en otra. En Git Bash (sin `make`): `uvicorn app.main:app --reload` en una terminal y, en otra, `BASE_URL=http://127.0.0.1:8000 python -m pytest -q -m smoke`.

## Evidencia de la semana (en tu bitácora; no se entrega)

- PR de la historia con pruebas unitarias y de API.
- Run del pipeline con informes JUnit publicados.
- En la bitácora: qué promesa nueva hace tu API y qué prueba la protege.

## Preguntas para reflexionar

1. ¿Qué prueba de Tienda Ágora es más frágil y por qué? (pista: dependencia de datos exactos del catálogo).
2. ¿Qué debería pasar con un PR cuyas pruebas pasan pero añade código sin probar? (puente a la semana 4).

## Notas para el docente

- Demos en el fork de demostración, nunca en el repositorio del curso. Sincronizar antes el fork por PR (rama `sync/semana-03`).
- Ramas de respaldo con prefijo `demo/s3-`: el `ci.yml` dividido, un PR rojo de API y, opcional, `/products/count` declarado después de `/products/{product_id}` para mostrar el error 422.
