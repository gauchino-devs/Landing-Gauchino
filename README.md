# Landing Gauchino

Landing de Gauchino construida con [Astro](https://astro.build) 6, con i18n (`es` por defecto, `en`, `pt`), animaciones con GSAP/AOS y una escena 3D con Three.js.

## Requisitos

- Node.js `>= 22.12.0`
- [pnpm](https://pnpm.io) (el gestor oficial del proyecto; el lockfile vigente es `pnpm-lock.yaml`)

## Desarrollo

```bash
pnpm install
pnpm dev        # http://localhost:4321
pnpm build      # genera ./dist
pnpm preview    # sirve ./dist localmente
```

> `pnpm-workspace.yaml` declara `allowBuilds` para `esbuild` y `sharp`. Es necesario: pnpm 10+ bloquea los scripts de instalación y `pnpm install` falla con `ERR_PNPM_IGNORED_BUILDS` si no están aprobados. Si el Dockerfile no copia ese archivo antes de `pnpm install`, el build de la imagen falla con ese mismo error.

## Estructura

- `src/` — páginas (`/`, `/en`, `/pt`, `/cotizar`), componentes y estilos
- `public/` — assets estáticos
- `Dockerfile` — build multi-stage: compila con pnpm y sirve `dist/` con `serve` en el puerto 80
- `.github/workflows/gauchino-prod-landing.yml` — CI/CD de producción

## Deploy (producción)

Cada push a `main` (o ejecución manual con *Run workflow*) dispara `run-gauchino-prod-workflow`:

1. **build**: autentica en AWS por OIDC (rol `viccat-gauchino-oidc-iam-role`), construye la imagen y la sube a ECR (`gauchino:prod` y `gauchino:prod-<sha>`).
2. **deploy**: entra por SSH a la EC2, hace `docker pull` y levanta el compose de `presupuestate` (`docker-compose-presupuestate.yml`, extraído de la imagen `stockeate-devops-presupuestate:dev`), que incluye el contenedor `gauchino-landing`.

Secrets requeridos en el repo (*Settings → Secrets and variables → Actions*):

| Secret | Qué es |
|---|---|
| `AWS_EC2_HOST` | IP/DNS de la EC2 donde corre la landing |
| `AWS_EC2_USER` | Usuario SSH (p. ej. `ubuntu`) |
| `SSH_PRIVATE_KEY` | Clave privada para ese usuario |

## Troubleshooting

| Síntoma en Actions | Causa | Solución |
|---|---|---|
| `ERR_PNPM_IGNORED_BUILDS` en el job *build* | `pnpm install` sin `allowBuilds` aprobado | Que el Dockerfile copie `pnpm-workspace.yaml` antes de `pnpm install` (ya resuelto) |
| `dial tcp ***:22: i/o timeout` en el job *deploy* | La EC2 de `AWS_EC2_HOST` no es alcanzable: IP cambiada o sin Elastic IP, instancia detenida, o el puerto 22 cerrado en el security group | Verificar que la instancia esté `running`, que `AWS_EC2_HOST` sea su IP actual (conviene una Elastic IP) y que el SG permita 22 desde GitHub |
| `sudo: docker-compose: command not found` en el job *deploy* | La EC2 tiene Docker Compose v2 (plugin: `docker compose`), no el binario viejo `docker-compose` | El workflow usa `docker compose` (sin guion) |
| `pages build and deployment` en rojo | GitHub Pages está activado (build Jekyll) pero este repo no se publica ahí | Desactivar Pages: *Settings → Pages → Unpublish* (el sitio se sirve desde la EC2, no desde Pages) |

El job *build* sube la imagen a ECR aunque *deploy* falle, así que un deploy en rojo no implica que el build esté roto.

## Paleta

| Uso | Color |
|---|---|
| Background | `#E6E8FF` |
| Text | `#1E113C` |
| Badge | `#4601FA` |
| Off bg | `#CCAFFF` |
