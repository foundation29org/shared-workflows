# ♻️ shared-workflows

Workflows reutilizables de GitHub Actions para los proyectos de Foundation29. Cada repositorio mantiene un workflow pequeño (el "caller") que decide cuándo se ejecuta el CI; la implementación vive aquí y se actualiza en un único sitio.

> Este repositorio es **público** a propósito: un repositorio público solo puede llamar a workflows reutilizables públicos. No contiene secretos ni datos de los proyectos.

## 🅰️ Angular CI

[`angular-ci.yml`](.github/workflows/angular-ci.yml) instala dependencias con `npm ci` y compila la aplicación. Opcionalmente ejecuta lint y tests.

### Uso

Crea `.github/workflows/ci.yml` en el repositorio:

```yaml
name: 🔄 CI

on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  angular:
    name: 🅰️ Angular
    uses: foundation29org/shared-workflows/.github/workflows/angular-ci.yml@<SHA> # v1.0.0
    with:
      node-version: '22'
```

### Inputs

| Input | Tipo | Por defecto | Descripción |
|---|---|---|---|
| `node-version` | string | `22` | Versión de Node.js. |
| `working-directory` | string | `.` | Carpeta con `package.json` y `package-lock.json` (útil en monorepos). |
| `build-script` | string | `build` | Script de npm que compila la aplicación. |
| `run-lint` | boolean | `false` | Ejecuta `npm run lint` antes de compilar. |
| `run-test` | boolean | `false` | Ejecuta el script de tests antes de compilar. |
| `test-script` | string | `test` | Script de npm usado si `run-test` es `true`. |
| `copy-env-samples` | boolean | `false` | Copia cada `*.sample` de `env-samples-dir` al mismo nombre sin `.sample` (no sobrescribe). Para repos que ignoran en git los `environment*.ts` y solo versionan las muestras. Falla si no hay muestras. |
| `env-samples-dir` | string | `src/environments` | Carpeta (relativa a `working-directory`) con las muestras. |
| `legacy-peer-deps` | boolean | `false` | **Parche temporal**: ejecuta `npm ci --legacy-peer-deps` y emite un aviso en cada ejecución. Úsalo solo con un conflicto de peer dependencies documentado como deuda y elimínalo al alinear las versiones. |

Las muestras de entorno no deben contener secretos: el build de CI solo comprueba que la aplicación compila, no que funcione contra un entorno real.

Activa `run-lint` o `run-test` solo si el script existe y funciona sin entorno desplegado, navegador visible ni secretos.

### Qué no hace

- No despliega (Azure Static Web Apps sigue en el workflow de cada repo).
- No usa secretos y el `GITHUB_TOKEN` es de solo lectura.
- No es obligatorio: reutilizar no equivale a exigir. Para exigir que pase antes de fusionar hay que añadir un ruleset en cada repositorio (en el plan Free de la organización solo es posible en repositorios públicos).

## 🟢 Node.js CI

[`node-ci.yml`](.github/workflows/node-ci.yml) instala dependencias con `npm ci` y comprueba la aplicación sin arrancarla: sintaxis de todos los `.js` con `node --check` y, opcionalmente, lint, tests y build. Pensado para los servidores Node/Express, y válido también para proyectos TypeScript, Next.js o Azure Functions con `run-build`.

### Uso

```yaml
jobs:
  node:
    name: 🟢 Node.js
    uses: foundation29org/shared-workflows/.github/workflows/node-ci.yml@<SHA> # v1.1.0
    with:
      copy-config-samples: true   # config.js.sample -> config.js
      run-test: true              # solo si los tests no necesitan BD ni secretos
```

### Inputs

| Input | Tipo | Por defecto | Descripción |
|---|---|---|---|
| `node-version` | string | `22` | Versión de Node.js. |
| `node-version-file` | string | `''` | Fichero con la versión (p. ej. `.nvmrc`). Si se indica, tiene prioridad. |
| `working-directory` | string | `.` | Carpeta con `package.json` y `package-lock.json`. |
| `copy-config-samples` | boolean | `false` | Copia cada `*.sample` de `config-samples-dir` sin `.sample` (no sobrescribe). Falla si no hay muestras. |
| `config-samples-dir` | string | `.` | Carpeta (relativa a `working-directory`) con las muestras. |
| `syntax-check` | boolean | `true` | `node --check` en cada `.js`/`.cjs`/`.mjs` fuera de `node_modules`. Desactívalo en proyectos TypeScript o front-end y usa `run-build`. |
| `run-lint` | boolean | `false` | Ejecuta `npm run lint`. |
| `run-test` | boolean | `false` | Ejecuta el script de tests. |
| `test-script` | string | `test` | Script de npm usado si `run-test` es `true`. |
| `run-build` | boolean | `false` | Ejecuta el script de build. |
| `build-script` | string | `build` | Script de npm usado si `run-build` es `true`. |
| `legacy-peer-deps` | boolean | `false` | **Parche temporal**, igual que en Angular CI. |

Las muestras de configuración no deben contener secretos: el CI solo comprueba que el código es válido, no que funcione contra servicios reales.

## 🐍 Python CI

[`python-ci.yml`](.github/workflows/python-ci.yml) instala dependencias y comprueba la sintaxis de todos los `.py` con `python -m compileall`. Opcionalmente ejecuta `ruff` y `pytest`.

### Uso

```yaml
jobs:
  python:
    name: 🐍 Python
    uses: foundation29org/shared-workflows/.github/workflows/python-ci.yml@<SHA> # v1.1.0
    with:
      python-version: '3.12'
```

### Inputs

| Input | Tipo | Por defecto | Descripción |
|---|---|---|---|
| `python-version` | string | `3.12` | Versión de Python. |
| `working-directory` | string | `.` | Carpeta del proyecto. |
| `requirements-file` | string | `requirements.txt` | Fichero de dependencias. Vacío: `pip install .` con `pyproject.toml`. |
| `extra-install` | string | `''` | Paquetes extra separados por espacios. |
| `compile-check` | boolean | `true` | `python -m compileall` sobre todo el proyecto. |
| `run-ruff` | boolean | `false` | Ejecuta `ruff check .`. |
| `run-pytest` | boolean | `false` | Ejecuta `pytest`. Los tests no pueden necesitar claves de API ni servicios reales. |
| `pytest-args` | string | `''` | Argumentos extra para `pytest`. |

## 🐳 Docker build

[`docker-build.yml`](.github/workflows/docker-build.yml) construye la imagen con Buildx **sin publicarla**, para detectar a tiempo un `Dockerfile` roto o una dependencia del sistema que ya no existe. Usa la caché de GitHub Actions.

### Uso

```yaml
jobs:
  docker:
    name: 🐳 Docker
    uses: foundation29org/shared-workflows/.github/workflows/docker-build.yml@<SHA> # v1.1.0
    with:
      context: .
```

### Inputs

| Input | Tipo | Por defecto | Descripción |
|---|---|---|---|
| `context` | string | `.` | Contexto de build. |
| `dockerfile` | string | `''` | Ruta al `Dockerfile`. Vacío: `<context>/Dockerfile`. |
| `target` | string | `''` | Etapa concreta en builds multi-stage. |
| `platforms` | string | `linux/amd64` | Plataformas, separadas por comas. |

Ninguno de estos workflows despliega ni usa secretos, y en todos el `GITHUB_TOKEN` es de solo lectura.

## 🔖 Versionado

- Cada cambio se publica con un tag semver (`v1.0.0`, `v1.1.0`…).
- Los callers fijan la referencia al **SHA completo** del commit del tag, con el tag en un comentario, como recomienda GitHub.
- Dependabot (`github-actions`) de cada repositorio propone las actualizaciones de ese SHA.
- Las acciones de terceros que usa este repositorio también están fijadas a SHA y las actualiza Dependabot.

## 📚 Referencias

- [Reusing workflow configurations](https://docs.github.com/en/actions/reference/workflows-and-actions/reusing-workflow-configurations)
- [Reuse workflows](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows)
- [GitHub Well-Architected: Scaling GitHub Actions reusability](https://wellarchitected.github.com/library/collaboration/recommendations/scaling-actions-reusability/)
- [GitHub Well-Architected: Securing GitHub Actions](https://wellarchitected.github.com/library/application-security/recommendations/actions-security/)
