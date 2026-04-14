# STEVE · Panel

Landing estática que agrupa todos los sistemas internos de **STEVE SpA** en una sola URL.

**URL pública:** <https://mbarros-tinto.github.io/steve-panel/>

Está deployada en **GitHub Pages** (fuera de Apps Script) para que:
- La URL sea estable y memorizable.
- No dependa del estado de ninguna Web App en particular.
- Se pueda servir sin login de Google (el login se pide al hacer clic en cada sistema).

## Sistemas enlazados

| Sistema | Tipo | Repo |
|---|---|---|
| **Bonos · Centralizado** (prioridad) | Apps Script Web App | [`steve-sistema-bonos/centralizado`](https://github.com/mbarros-tinto/steve-sistema-bonos/tree/main/centralizado) |
| Fotos 2.0 | Apps Script Web App | [`steve-sistema-bonos/fotos`](https://github.com/mbarros-tinto/steve-sistema-bonos/tree/main/fotos) |
| CG (Control de Gestión) | Apps Script Web App | [`steve-sistema-bonos/cg`](https://github.com/mbarros-tinto/steve-sistema-bonos/tree/main/cg) |
| Sistema de Pagos | Apps Script Web App | [`steve-sistema-pagos`](https://github.com/mbarros-tinto/steve-sistema-pagos) |
| Evaluación Supervisoras | Apps Script Web App | [`steve-eval-supervisoras`](https://github.com/mbarros-tinto/steve-eval-supervisoras) |
| Evaluación Novios | Apps Script Web App | _pendiente_ (`steve-eval-novios`) |
| Operaciones Tinto | GitHub Pages | `tintobanqueteria/banquetera-app` |

## Desarrollo

Es HTML/CSS plano. Abrir `index.html` localmente y refrescar. No hay build step.

Para editar los enlaces, buscar `script.google.com/macros/s/` en `index.html`.

## Deploy a GitHub Pages

Ya está activado desde `main` / root. Cada `git push` a `main` dispara un rebuild automático de Pages.

```bash
# Ciclo de deploy
git add index.html
git commit -m "panel: actualiza link de X"
git push origin main
# ~30-60s despues, el cambio esta live en mbarros-tinto.github.io/steve-panel/
```

Ver estado del build:

```bash
gh api repos/mbarros-tinto/steve-panel/pages/builds/latest | jq '{status, error, created_at}'
```

### Dominio custom (futuro)

Si queremos `panel.tintobanqueteria.cl`, crear un `CNAME` con contenido `mbarros-tinto.github.io` en Computin Cloud Hosting (DNS actual de Tinto), esperar propagación, y agregar el dominio en GitHub:

```bash
gh api -X PUT repos/mbarros-tinto/steve-panel/pages -f cname=panel.tintobanqueteria.cl
```

### Activación original (referencia)

Se habilitó Pages así:
```bash
gh api -X POST repos/mbarros-tinto/steve-panel/pages \
  -f "source[branch]=main" -f "source[path]=/"
```
