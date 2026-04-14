# STEVE · Panel

Landing estática que agrupa todos los sistemas internos de **STEVE SpA** en una sola URL.

Está deployada en **Cloudflare Pages** (fuera de Apps Script) para que:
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

## Deploy a Cloudflare Pages

```bash
# primera vez
wrangler login
wrangler pages project create steve-panel --production-branch main

# cada deploy
wrangler pages deploy . --project-name steve-panel
```

El URL queda tipo `https://steve-panel.pages.dev`.
