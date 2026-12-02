# Bitácora del proyecto Tienda Ágora

> Este archivo es **tuyo**: complétalo en tu fork. Una entrada por semana, enlazando evidencia (PR, runs, capturas).

## Equipo

| Integrante | Usuario de GitHub | Rol en la semana actual |
|---|---|---|
| Israel Meneses | `@eztlicoatl91` | Desarrollo, Integración y QA (individual) |

- Modalidad: individual
- Fork: https://github.com/eztlicoatl91/eiec-tienda-agora-202611
- Nube: Azure for Students (pendiente de alta) · AWS Educate (pendiente de alta)

## Diagnóstico de madurez

Evaluación inicial según el modelo de madurez de [docs/proyecto/rubrica-formativa.md](docs/proyecto/rubrica-formativa.md) (escala de `-1` Regresivo a `3` Optimizado):

| Dimensión | Nivel sem 1 | Nivel sem 4 | Nivel sem 8 | Evidencia |
|---|---|---|---|---|
| Construcción e integración | 0 (Repetible) |  |  | Cuenta con `Makefile`, `Dockerfile` y workflow mínimo `.github/workflows/ci.yml`, pero `main` aún no está protegida ni bloquea merges con fallos. |
| Entornos y despliegue | -1 (Regresivo) |  |  | No existe despliegue automatizado ni entornos de staging/producción activos; la API solo se levanta localmente (`uvicorn` / `docker-compose.yml`). |
| Gestión de versiones | 0 (Repetible) |  |  | Código versionado en Git y endpoint `/version` (`app/version.py`), pero `APP_VERSION` (`0.1.0`) y `GIT_SHA` (`local`) son valores manuales/por defecto sin artefacto inmutable publicado por commit. |
| Pruebas | 1 (Consistente) |  |  | 30 pruebas automáticas (21 unitarias + 9 de API) ejecutadas en cada cambio por `.github/workflows/ci.yml` con reportes `junit.xml` y `coverage.xml`; faltan *quality gates* y *smoke tests* post-despliegue. |
| Configuración y datos | 0 (Repetible) |  |  | `app/config.py` lee `APP_ENV` y feature flags (`FEATURE_*`) del entorno, pero aún no hay configuración separada por entorno real ni gestión de secretos; estado en memoria (`CartStore`). |

---

## Plantilla de entrada semanal

```markdown
### Semana N · AAAA-MM-DD
- Nivel alcanzado: base / intermedio / avanzado
- PR: <enlace>
- Run del pipeline: <enlace>
- Decisión técnica de la semana: qué decidimos, qué alternativa descartamos y por qué
- Un fallo que el pipeline nos detectó y cómo lo leímos
- Aprendizaje / duda para la sesión
```

## Semana 1

### Semana 1 · 2026-12-01
- **Nivel alcanzado:** intermedio (entorno local, diagnóstico de madurez, PR de registro y laboratorio de `git bisect`)
- **PR:** *(agregar enlace al abrir el PR de `semana-01/registro` → `main`)*
- **Run del pipeline:** *(agregar enlace al run en verde de `CI - fase de commit` en Actions)*
- **Decisión técnica de la semana:** Configurar entorno local en Windows con `.venv` aislado y usar ramas por semana (`semana-01/registro`) con Pull Request hacia `main` dentro del fork, descartando trabajar directamente sobre `main` para entrenar el flujo profesional desde el día 1.
- **Un fallo que el pipeline / herramienta detectó y cómo lo leímos:** En el laboratorio de `git bisect` (`scripts/lab_bisect.sh`), partiendo de `v1.0` (bueno) hasta `HEAD` (roto), la búsqueda binaria encontró el error en **3 pasos**:
  - **Commit culpable:** `"Refactoriza el cálculo del subtotal"` (modificó `precios.py` aplicando `(1 - descuento)` dos veces).
  - **Por qué su mensaje no ayudaba:** El mensaje describe una refactorización aparentemente inocua, sin mencionar ningún cambio en la lógica de descuentos; leer `git log` manualmente no delataba el error.
  - **Qué pasaría con un solo commit gigante:** `git bisect` solo señalaría ese bloque masivo y tocaría depurar a mano cientos de líneas/archivos. Con commits pequeños y atómicos, el diff culpable tiene solo 3 líneas y la causa es inmediata.
- **Aprendizaje / duda para la sesión:** Aunque el proyecto ya tiene pruebas y CI básico, todavía carece de protección en `main`, artefacto inmutable y despliegue automatizado; además, versionar scripts y configuración junto al código permite que el repositorio sea la única fuente de verdad.

## Semana 2

## Semana 3

## Semana 4 · Retrospectiva del bloque I

## Semana 5

## Semana 6

## Semana 7 · Entrega continua en la nube

## Semana 8 · Diagnóstico final, retrospectiva y limpieza de nube (opcional, antes del examen)
