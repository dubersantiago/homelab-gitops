# homelab-gitops

Repositorio GitOps del homelab. Todo lo que corre en el clúster de Kubernetes se declara aquí y **Argo CD** lo sincroniza automáticamente desde la rama `main`.

> Regla de oro: no se aplica nada a mano con `kubectl apply` (salvo el bootstrap). Si no está en Git, no existe.

## Cómo funciona

El repo usa el patrón **App of Apps** de Argo CD:

```
bootstrap/root.yaml  ──►  Application "root"
                              │  (vigila la carpeta apps/)
                              ▼
                     apps/metallb.yaml   apps/traefik.yaml   ...
                              │                 │
                              ▼                 ▼
               infrastructure/metallb   infrastructure/traefik
                 (chart Helm wrapper)     (chart Helm wrapper)
```

1. `bootstrap/root.yaml` crea la Application `root`, que apunta a la carpeta `apps/`.
2. Cada archivo en `apps/` es otra `Application` de Argo CD. `root` las crea, actualiza y borra según lo que haya en Git.
3. Cada `Application` hija apunta a una carpeta en `infrastructure/`, que contiene un chart de Helm con lo que realmente se despliega.

Todas las Applications tienen `syncPolicy.automated` con `prune: true` y `selfHeal: true`:

- **prune**: si borras algo de Git, Argo CD lo borra del clúster.
- **selfHeal**: si alguien cambia algo a mano en el clúster, Argo CD lo revierte al estado de Git.

## Estructura

```
.
├── bootstrap/
│   └── root.yaml              # Application raíz (App of Apps). Se aplica una sola vez a mano.
├── apps/                      # Una Application de Argo CD por componente
│   ├── longhorn.yaml
│   ├── metallb.yaml
│   └── traefik.yaml
└── infrastructure/            # Charts Helm "wrapper" de cada componente
    ├── longhorn/
    │   ├── Chart.yaml         # Dependencia: chart oficial longhorn 1.12.2
    │   └── values.yaml        # Valores para el chart oficial (bajo la clave longhorn:)
    ├── metallb/
    │   ├── Chart.yaml         # Dependencia: chart oficial metallb 0.16.1
    │   ├── values.yaml        # Valores para el chart oficial (bajo la clave metallb:)
    │   └── templates/         # Recursos propios extra (IPAddressPool, L2Advertisement)
    └── traefik/
        ├── Chart.yaml         # Dependencia: chart oficial traefik 41.3.0
        └── values.yaml        # Valores para el chart oficial (bajo la clave traefik:)
```

### Patrón "chart wrapper"

En lugar de apuntar Argo CD directamente al chart oficial, cada componente tiene su propio chart mínimo que:

- Declara el chart oficial como **dependencia** en `Chart.yaml` (versión fijada).
- Configura ese chart desde `values.yaml`, **anidando los valores bajo el nombre de la dependencia** (por ejemplo `traefik:` o `metallb:`).
- Permite añadir recursos propios en `templates/` (por ejemplo, la configuración de MetalLB).

Argo CD descarga las dependencias de Helm al renderizar, así que no hace falta commitear la carpeta `charts/` ni el `.tgz`.

## Componentes actuales

| Componente | Namespace        | Qué hace |
|------------|------------------|----------|
| MetalLB    | `metallb-system` | Asigna IPs reales de la LAN a los Services `LoadBalancer`. Pool `homelab-pool`: `192.168.1.200-192.168.1.220`, anunciado en modo L2. |
| Traefik    | `traefik`        | Ingress controller. Se expone como `LoadBalancer` (recibe una IP de MetalLB) y es la `IngressClass` por defecto. |
| Longhorn   | `longhorn-system` | Almacenamiento en bloque distribuido. Crea la `StorageClass` `longhorn` (por defecto) con 3 réplicas y guarda los datos en `/var/mnt/longhorn` de cada nodo. La UI no se expone por Ingress. |

Detalles a tener en cuenta:

- **MetalLB** necesita el namespace con Pod Security `privileged` (sus speakers usan red del host). Por eso `apps/metallb.yaml` define `managedNamespaceMetadata` con esas etiquetas.
- **Longhorn** también necesita el namespace `privileged` (sus pods acceden a discos y dispositivos del host), así que `apps/longhorn.yaml` define las mismas etiquetas.
- **Longhorn** tiene `preUpgradeChecker.jobEnabled: false`: el propio chart indica desactivar el job de pre-upgrade al instalar con Argo CD u otras herramientas GitOps.
- Los recursos `IPAddressPool` y `L2Advertisement` llevan `argocd.argoproj.io/sync-wave: "1"` para aplicarse **después** de que el chart oficial instale los CRDs de MetalLB.
- Todas las apps usan `ServerSideApply=true` (evita problemas con CRDs grandes) y `CreateNamespace=true`.

## Puesta en marcha (bootstrap)

Requisitos: un clúster de Kubernetes con **Argo CD ya instalado** en el namespace `argocd`. La instalación de Argo CD no está gestionada por este repo.

Aplica la Application raíz una única vez:

```bash
kubectl apply -f bootstrap/root.yaml
```

A partir de ahí Argo CD crea el resto de Applications a partir de `apps/`. Para ver el estado:

```bash
kubectl get applications -n argocd
```

## Desplegar una app nueva

### 1. Crear el chart wrapper

```
infrastructure/<nombre>/
├── Chart.yaml
├── values.yaml
└── templates/        # opcional, solo si necesitas recursos propios
```

`Chart.yaml`:

```yaml
apiVersion: v2
name: <nombre>
version: 1.0.0
dependencies:
  - name: <nombre-del-chart-oficial>
    version: <version-exacta>
    repository: <url-del-repo-helm>
```

`values.yaml` (los valores del chart oficial van bajo el nombre de la dependencia):

```yaml
<nombre-del-chart-oficial>:
  # valores...
```

Si la app no tiene chart oficial, puedes dejar `Chart.yaml` sin `dependencies` y poner los manifiestos directamente en `templates/`.

### 2. Crear la Application

Copia una existente (por ejemplo `apps/traefik.yaml`) a `apps/<nombre>.yaml` y cambia:

- `metadata.name`
- `spec.source.path` → `infrastructure/<nombre>`
- `spec.destination.namespace` → el namespace donde vivirá la app

Mantén el `finalizer` `resources-finalizer.argocd.argoproj.io`: hace que, al borrar la Application, Argo CD borre también sus recursos.

### 3. Exponerla (opcional)

Traefik es la `IngressClass` por defecto, así que basta con un `Ingress` en `templates/`:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: <nombre>
spec:
  rules:
    - host: <nombre>.<tu-dominio>
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: <service>
                port:
                  number: <puerto>
```

El host debe resolver (DNS local o `/etc/hosts`) a la IP que MetalLB asignó a Traefik:

```bash
kubectl get svc -n traefik
```

### 4. Validar en local y subir

```bash
helm dependency update infrastructure/<nombre>
helm template infrastructure/<nombre>
```

Si renderiza bien, commit y push a `main`. Argo CD lo detecta y despliega solo.

## Operaciones habituales

| Quiero…                    | Hago… |
|----------------------------|-------|
| Cambiar configuración      | Editar `infrastructure/<nombre>/values.yaml` y hacer push. |
| Actualizar versión de un chart | Cambiar `version` de la dependencia en `infrastructure/<nombre>/Chart.yaml`. Revisar antes el changelog del chart. |
| Cambiar el rango de IPs    | Editar `infrastructure/metallb/templates/ipaddresspool.yaml`. |
| Eliminar una app           | Borrar `apps/<nombre>.yaml` (y su carpeta en `infrastructure/`). `root` borra la Application y el finalizer borra sus recursos. |

## Notas

- Todas las Applications siguen `targetRevision: main`: cualquier push a `main` se despliega.
- Un cambio manual en el clúster sobre algo gestionado se revertirá por `selfHeal`. Haz los cambios en Git.
- Si Argo CD no consigue sincronizar, reintenta hasta 5 veces con backoff exponencial (10s → máx. 3m).
