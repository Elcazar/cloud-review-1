# Kubernetes Challenge 4: La Tienda ICAI 🛒

Reto de práctica sobre **StatefulSets**, **autoscaling (HPA)**, **requests/limits** y **probes**.
Todos los ficheros traen esqueleto. Diapositivas de referencia: 26-27 (probes, requests), 35 (readiness), 50 (StatefulSet) y 55 (HPA).

> ⚠️ Las diapositivas tienen erratas que **no** debes copiar:
> `apiVersion: app/v1beta1` (es `apps/v1`), `HorizontalpodAutoscaler` (es `HorizontalPodAutoscaler`, con P mayúscula),
> `readynessProbe` (es `readinessProbe`), y el StatefulSet de la diapositiva 50 no tiene `selector` (en `apps/v1` es obligatorio).

Arquitectura:

```
 Usuario (Internet)
      │
      ▼
 [ tienda-web ]  Deployment + HPA (1 a 4 réplicas según la CPU)

 [ almacen-0 ] [ almacen-1 ] [ almacen-2 ]   StatefulSet: cada uno con SU disco y SU nombre fijo
        └──────────┴──────────┴── Service headless "almacen-hl"
```

Parte del clúster limpio (`kubectl get all` → solo `service/kubernetes`).

---

## PARTE A: StatefulSet

### Challenge 1: El servicio sin cabeza
**Fichero:** `k8s/01-almacen-headless.yml`

* Service **headless** llamado `almacen-hl`.
* Selecciona los Pods con `app: almacen`.
* Puerto **80**, con el nombre `web`.

### Challenge 2: Tres almacenes, tres discos
**Fichero:** `k8s/02-almacen-statefulset.yml`

* StatefulSet llamado `almacen`, asociado al Service del Challenge 1.
* **3 réplicas** de `nginx:latest` (escucha en el 80), con label `app: almacen`.
* Cada réplica debe tener **su propio disco** de **1Gi** (`ReadWriteOnce`) llamado `datos`,
  montado en `/usr/share/nginx/html`.

**Validación 1: orden e identidad**
```bash
kubectl apply -f k8s/01-almacen-headless.yml -f k8s/02-almacen-statefulset.yml
kubectl get pods -l app=almacen -w      # ¿en qué orden aparecen? ¿cómo se llaman?
kubectl get pvc                         # ¿cuántos PVC? ¿cómo se llaman?
```

**Validación 2: cada uno tiene SU disco**
```bash
for i in 0 1 2; do
  kubectl exec almacen-$i -- sh -c "echo Soy el almacen-$i > /usr/share/nginx/html/index.html"
done
```

**Validación 3: DNS estable por Pod** (esto es lo que da el Service headless)
```bash
kubectl run test --rm -it --image=busybox --restart=Never -- wget -qO- http://almacen-1.almacen-hl
```

**Validación 4: muere y vuelve igual**
```bash
kubectl delete pod almacen-1
kubectl get pods -l app=almacen -w      # ¿qué nombre tiene el nuevo?
kubectl exec almacen-1 -- cat /usr/share/nginx/html/index.html   # ¿qué dice?
```

**Validación 5: escalar**
```bash
kubectl scale statefulset almacen --replicas=1    # ¿en qué orden se borran?
kubectl get pvc                                    # ¿se han borrado los discos?
kubectl scale statefulset almacen --replicas=3
kubectl exec almacen-2 -- cat /usr/share/nginx/html/index.html   # ¿qué dice?
```

---

## PARTE B: Autoscaling

### Challenge 3: La tienda, con recursos y salud
**Fichero:** `k8s/03-tienda-deployment.yml`

* Deployment `tienda-web`, **1 réplica**, label `app: tienda-web`.
* Imagen: `registry.k8s.io/hpa-example`. Es una web en PHP que gasta mucha CPU con cada petición.
  **Escucha en el 80.**
* Recursos del contenedor:
  * Pide **100 milicores** de CPU y **64 mebibytes** de memoria.
  * Como máximo puede usar **medio core** y **128 mebibytes**.
* **Readiness probe:** petición HTTP a `/` en el puerto de la app, cada **5 s**.
* **Liveness probe:** petición HTTP a `/` en el puerto de la app, empezando a los **15 s**, cada **10 s**.

### Challenge 4: La tienda abre al público
**Fichero:** `k8s/04-tienda-service.yml`

* Service `tienda-web-svc`, accesible desde Internet en el puerto **80**.

### Challenge 5: Black Friday
**Fichero:** `k8s/05-tienda-hpa.yml`

* HPA `tienda-hpa` que escale el Deployment `tienda-web` entre **1 y 4** réplicas.
* Debe escalar cuando el uso medio de **CPU** supere el **50 %**.

**Validación 1: el HPA lee métricas**
```bash
kubectl get hpa tienda-hpa
```
En la columna `TARGETS` tiene que salir algo como `cpu: 0%/50%`.
Si sale `<unknown>`, espera 1-2 minutos (el servidor de métricas tarda). Si sigue así, revisa el Challenge 3.

**Validación 2: generar carga** (en una terminal de Cloud Shell)
```bash
kubectl run carga --image=busybox --restart=Never -- /bin/sh -c "while true; do wget -q -O- http://tienda-web-svc; done"
```

**Validación 3: verlo escalar** (en otra pestaña de Cloud Shell)
```bash
kubectl get hpa tienda-hpa -w
```
En 1-3 minutos la CPU subirá por encima del 50 % y `REPLICAS` irá subiendo.
Mira también `kubectl get pods -l app=tienda-web`.

**Validación 4: parar la carga**
```bash
kubectl delete pod carga
kubectl get hpa tienda-hpa -w
```
¿Baja enseguida? (Pista: no. ¿Cuánto tarda y por qué crees que es así?)

---

## Challenge 6: Houston, la tienda tiene un problema
**Fichero:** `troubleshooting/tienda-roto.yml`

Los requisitos están en la cabecera. Encuentra **todos** los errores. Para cada uno: qué está mal,
cómo se arregla y qué síntoma verías (`kubectl get pods`, `get hpa`, `get endpoints`, `describe`…).



## Challenge 7: Que lo despliegue GitHub
**Fichero:** `.github/workflows/deploy.yml` (mismo esqueleto que el del challenge de clase)

1. Sube esta carpeta a un repo nuevo tuyo (rama `main`) y crea los secrets `GKE_CLUSTER`, `GKE_ZONE` y `GCP_SA_KEY`.
2. Rellena `env:` y `credentials_json:`.
3. En el paso `Deploy to GKE`, añade:
   * Los `kubectl apply` de los 5 ficheros de `k8s/` en un orden con sentido.
   * Una espera a que **el StatefulSet** y **el Deployment** estén listos.
     (Pista: `kubectl rollout status` también funciona con `statefulset/...`.)
   * Un bucle que escriba en cada `almacen-N` un `index.html` con el texto `Soy el almacen-N`.
4. Borra todo del clúster (ver *Limpieza*), haz push y comprueba que el workflow lo levanta todo solo.

**Validación:** Actions en verde, y luego:
```bash
kubectl get pods
for i in 0 1 2; do kubectl exec almacen-$i -- cat /usr/share/nginx/html/index.html; done
```

---

## Preguntas de comprensión

1. ¿Qué diferencia hay entre los nombres de los Pods de un Deployment y los de un StatefulSet? ¿Por qué importa?
2. En un Deployment con PVC todas las réplicas comparten disco. ¿Qué hace distinto `volumeClaimTemplates`?
3. ¿Para qué sirve el Service headless? ¿Qué URL usarías para hablar **solo** con `almacen-2`?
4. Si borras el StatefulSet `almacen`, ¿se borran los PVC? ¿Por qué crees que Kubernetes lo hace así?
5. ¿Por qué el HPA necesita que el Deployment tenga `resources.requests`? ¿50 % de qué?
6. Diferencia entre `requests` y `limits`. ¿Qué pasa si un contenedor supera el límite de **memoria**? ¿Y el de **CPU**?
7. Diferencia entre readiness y liveness. Si falla cada una, ¿qué hace Kubernetes con el Pod?
8. Si pones `maxReplicas: 20` y tu clúster solo tiene 2 nodos `e2-small`, ¿qué verías? ¿Qué lo solucionaría?

---

## Limpieza
```bash
kubectl delete -f k8s/
kubectl delete pvc -l app=almacen        # los PVC del StatefulSet NO se borran solos
kubectl delete pod carga --ignore-not-found
```
