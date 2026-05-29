# Notas DevOps — Despliegue a EKS (AWS)

> Documento de avance. Se irá completando a medida que se conecte el microservicio
> `productos` (Spring Boot) a un cluster **EKS** en AWS desde GitHub Actions.

## Estado actual

### ✅ Secrets configurados en GitHub Actions (repository secrets)

Se crearon los siguientes secrets a nivel de repositorio para autenticar el pipeline
contra AWS:

| Secret                  | Descripción                                      |
|-------------------------|--------------------------------------------------|
| `AWS_ACCESS_KEY_ID`     | Identificador de la clave de acceso de AWS       |
| `AWS_REGION`            | Región donde vive el cluster EKS                 |
| `AWS_SECRET_ACCESS_KEY` | Clave secreta de acceso de AWS                   |
| `AWS_SESSION_TOKEN`     | Token de sesión temporal (credenciales STS)      |

## ⚠️ IMPORTANTE — Las credenciales del Lab son TEMPORALES

Estas credenciales provienen de un **lab de AWS (AWS Academy / Learner Lab)**, por lo que
**se reinician y cambian cada vez que se enciende el lab**.

Esto afecta especialmente a:

- **`AWS_SECRET_ACCESS_KEY`**
- **`AWS_SESSION_TOKEN`**

> Cada vez que se prende el lab, estos valores se regeneran. Por lo tanto, **hay que
> actualizar los secrets en GitHub Actions en cada sesión** antes de ejecutar el pipeline,
> o el despliegue fallará por credenciales expiradas/ inválidas.

`AWS_ACCESS_KEY_ID` y `AWS_REGION` también deben verificarse, pero los dos de arriba son
los que cambian sí o sí en cada arranque del lab.

### Checklist al encender el lab

- [ ] Iniciar el lab de AWS y copiar las credenciales (AWS CLI / "AWS Details").
- [ ] Actualizar `AWS_SECRET_ACCESS_KEY` en GitHub → Settings → Secrets → Actions.
- [ ] Actualizar `AWS_SESSION_TOKEN`.
- [ ] Verificar `AWS_ACCESS_KEY_ID` (suele cambiar también).
- [ ] Recién entonces, lanzar el workflow.

## Workflow `docker-to-aws.yml`

Archivo: **`.github/workflows/docker-to-aws.yml`**. Construye la imagen Docker y la
**publica en AWS ECR** (todavía **no** despliega a EKS).

- **Trigger**: `push` a la rama **`aws`**.
- **Pasos**:
  1. `actions/checkout@v4` — descarga el repo.
  2. `aws-actions/configure-aws-credentials@v4` — usa los 4 secrets, incluido
     `AWS_SESSION_TOKEN` (necesario por las credenciales temporales del lab).
  3. `aws-actions/amazon-ecr-login@v2` — login a ECR (id `login-ecr`).
  4. `docker/build-push-action@v7` — build con `context: .`, `push: true`,
     tag `…/ms.productos:1.0`.

### Rama `aws`

Se creó la rama **`aws`**: es la que dispara el workflow al hacer push.

### Runner self-hosted (por problema de billing en GitHub)

Por un **problema de billing en la cuenta de GitHub**, no se pueden usar los runners
hospedados de GitHub (`ubuntu-latest`). Por eso se cambió el job a:

```yaml
runs-on: self-hosted
```

> 📌 Esto requiere tener un **runner self-hosted registrado** en el repositorio
> (Settings → Actions → Runners → New self-hosted runner) y **corriendo en una máquina
> propia/local** con Docker instalado (el workflow hace build & push de imágenes).
> Sin un runner self-hosted activo y escuchando, los jobs quedarán en cola.

### Correcciones aplicadas

- Se corrigió el trigger `branches: -aws` → `- aws` (faltaba el espacio; en YAML `-aws`
  se interpretaba como string y no como ítem de lista, por lo que el push a la rama `aws`
  no disparaba el workflow).

## Contexto de build

**`Dockerfile`** — multi-stage:
- Build: `maven:3.8.4-openjdk-17-slim` → `mvn clean package -DskipTests`.
- Runtime: `eclipse-temurin:17-jre-alpine`, ejecuta el `*.jar`, expone el puerto **8080**.

**`docker-compose.yml`** (referencia local) — la app depende de **MySQL** (`productos_db`,
`root/root`) y se configura por variables `SPRING_DATASOURCE_*`.

> 📌 Implicancia para EKS: el microservicio **necesita una base MySQL accesible** (RDS o
> in-cluster). En el deployment de Kubernetes habrá que sobrescribir `SPRING_DATASOURCE_URL`,
> `SPRING_DATASOURCE_USERNAME` y `SPRING_DATASOURCE_PASSWORD` (no usar `localhost`).

## Pendiente (próximos pasos)

- [ ] Registrar y dejar corriendo el **runner self-hosted** con Docker.
- [ ] Verificar que el repo **`ms.productos` exista en ECR** (el workflow no lo crea solo).
- [ ] (Opcional) Versionar la imagen con el SHA del commit en vez del tag fijo `1.0`.
- [ ] Agregar al pipeline el **deploy a EKS** (`aws eks update-kubeconfig` + `kubectl apply`).
- [ ] Aplicar manifiestos de Kubernetes (deployment / service).
- [ ] Definir cómo se provee MySQL en EKS (RDS o in-cluster) y los secrets/env de la DB.
- [ ] Documentar nombre del cluster, namespace y manifiestos usados.
