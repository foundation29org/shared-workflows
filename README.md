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

Activa `run-lint` o `run-test` solo si el script existe y funciona sin entorno desplegado, navegador visible ni secretos.

### Qué no hace

- No despliega (Azure Static Web Apps sigue en el workflow de cada repo).
- No usa secretos y el `GITHUB_TOKEN` es de solo lectura.
- No es obligatorio: reutilizar no equivale a exigir. Para exigir que pase antes de fusionar hay que añadir un ruleset en cada repositorio (en el plan Free de la organización solo es posible en repositorios públicos).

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
