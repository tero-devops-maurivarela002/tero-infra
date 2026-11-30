# ADR-007: Observabilidad con CloudWatch (logs, métricas, dashboard y alarmas)

- **Estado:** Aceptado
- **Fecha:** 24/11/2026
- **Decisores:** Mauricio Varela
- **Tareas relacionadas:** DEVOPS-47, DEVOPS-48, DEVOPS-49, DEVOPS-50, DEVOPS-51

## Contexto

Observación F del auditor: *hay métricas expuestas pero nadie las recolecta*. La letra pide métricas, logs **centralizados y estructurados**, al menos un dashboard y **al menos 2 alertas, cada una con su trigger y su procedimiento de respuesta**. Condiciones: AWS Academy (solo `LabRole`, sin roles propios), crédito limitado y ambientes que se destruyen al final de cada sesión.

## Decisión

1. **Logs:** los 6 servicios escriben **una línea JSON por evento** con los mismos campos (`time`, `level`, `msg`, `service`, `method`, `path`, `status`, `duration_ms`), van a CloudWatch con el driver `awslogs` y quedan en un log group por servicio y ambiente (`/tero/<amb>/<servicio>`), con retención de 7 días en dev y test y 14 en prod. Consultas de ejemplo de Logs Insights en `scripts/consultar-logs.sh` de tero-app.
2. **Métricas:** **Container Insights** en el cluster (CPU, memoria y tareas por servicio) y las métricas del **ALB** (`RequestCount`, `HTTPCode_*_5XX_Count`, `TargetResponseTime`, `HealthyHostCount`). No se agrega ningún agente.
3. **Dashboard** `tero-<amb>-operacion` por ambiente, creado por Terraform (`modules/monitoring`).
4. **Alarmas sobre síntomas** que ve el usuario (lab T10-04), con varios períodos para evitar *flapping*:
   - **Disponibilidad:** `HealthyHostCount` de la tienda < 1 durante 2 minutos (sin datos = alarma).
   - **Errores:** más del 5 % de 5xx en 3 de los últimos 5 minutos, con un mínimo de pedidos para no saltar por un error suelto.
   - **Latencia:** p95 de `TargetResponseTime` mayor a 1,5 s en 3 de los últimos 5 minutos.
5. Cada alarma avisa por **SNS** (`tero-<amb>-alertas`) por mail al pasar a ALARM y al volver a OK, y su descripción trae el **link al runbook**.

## Alternativas consideradas

- **Prometheus + Grafana (o Amazon Managed Prometheus/Grafana):** los servicios ya exponen `/metrics`, pero habría que correr y mantener Prometheus y Grafana en ECS (más tareas, más costo, más cosas que se rompen) o usar servicios gestionados que Academy no habilita. Se perderían los datos en cada destroy.
- **OpenTelemetry Collector como sidecar:** más estándar y portable, pero suma un contenedor por tarea y configuración; para lo que pide la letra, CloudWatch ya recibe todo.
- **Loki para logs:** mismo problema que Prometheus (hay que operarlo).
- **Alarmas sobre causas (CPU > 80 %):** generan ruido; la CPU está en el dashboard para diagnosticar, no para despertar a nadie.

## Consecuencias

- Todo nace con el ambiente (`terraform apply`) y se va con él: no hay nada que configurar a mano después de recrear dev.
- Las métricas `/metrics` de Prometheus que exponen los servicios siguen sin recolectarse: las señales de negocio (órdenes por minuto) quedan como mejora.
- El topic de alarmas **no está cifrado**: CloudWatch no puede publicar en un topic cifrado con la clave administrada `aws/sns`, y una CMK propia necesita una política que en Academy no se puede asociar a roles. Los mensajes no tienen secretos (excepción documentada en [checkov.md](../seguridad/checkov.md)).
- Hay que confirmar la suscripción del mail (link de SNS) cada vez que se crea un ambiente.
- Los runbooks son [alerta-disponibilidad.md](../runbooks/alerta-disponibilidad.md) y [alerta-errores-y-latencia.md](../runbooks/alerta-errores-y-latencia.md); la evidencia de las alarmas disparadas está en `docs/evidencias/sprint4/`.
