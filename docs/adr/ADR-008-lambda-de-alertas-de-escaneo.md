# ADR-008: Servicio serverless: Lambda que avisa de vulnerabilidades en las imágenes de ECR

- **Estado:** Aceptado
- **Fecha:** 25/11/2026
- **Decisores:** Mauricio Varela
- **Tarea relacionada:** DEVOPS-46

## Contexto

La letra pide un **servicio serverless** (Lambda o API Gateway) con un propósito claro, *idealmente vinculado a seguridad u observabilidad*. Trivy ya frena en el CI las imágenes con CVEs accionables, pero mira la imagen **una vez, cuando se construye**: un CVE publicado después, o uno que la base de datos de Trivy no conoce, pasa sin aviso mientras la imagen se promueve a test y prod.

## Decisión

Una Lambda (`tero-alertas-escaneo-ecr`, Python) en `global/`, junto a los repositorios de ECR:

```
push a ECR ─► escaneo de ECR (scan on push) ─► evento "ECR Image Scan" ─► EventBridge
  ─► Lambda ─► ¿CRITICAL o HIGH? ─► SNS tero-seguridad ─► mail
```

- El mail trae la imagen (repositorio, **tag = SHA** de tero-app y digest), los conteos por severidad, las 10 primeras CVE (CRITICAL primero) y el link a la consola.
- Severidades configurables (`scan_alert_severities`, por defecto las mismas que corta Trivy).
- Topic propio (`tero-seguridad`, cifrado con `alias/aws/sns`), separado de las alarmas de operación: es otro tipo de aviso y otro dueño.
- Usa `LabRole` (Academy no deja crear roles). Si no puede leer el detalle de las CVE, avisa igual con los conteos.
- Tiene tests unitarios que corren en el pipeline de Terraform (job `validate`).

## Alternativas consideradas

- **API Gateway + Lambda** (por ejemplo, un endpoint de health agregado): cumple la letra, pero no resuelve ningún problema real del proyecto.
- **Lambda que reacciona a las alarmas de CloudWatch** (por ejemplo, para mandar a Slack): duplica lo que ya hace SNS por mail.
- **Lambda programada que re-escanea las imágenes en uso todos los días:** detectaría CVEs nuevos en imágenes viejas, pero el escaneo básico de ECR solo corre al hacer push; haría falta el escaneo mejorado (Inspector), que Academy no habilita.
- **Notificación directa EventBridge → SNS** sin Lambda: el evento solo trae conteos, sin las CVE ni un mensaje legible, y no permite filtrar por severidad de forma configurable.

## Consecuencias

- Dos opiniones independientes (Trivy y ECR, con bases distintas) sobre la **misma imagen** que llega a prod. En la práctica sirvió: ECR avisó CRITICAL en zlib y HIGH en openssl en ui, admin y checkout que Trivy no reportaba, y se corrigió con `apk upgrade` (tero-app #37). Evidencia en `docs/evidencias/sprint4/DEVOPS-46-*`.
- Costo prácticamente cero: se ejecuta solo cuando se publica una imagen.
- No bloquea nada: es detección, no prevención (el gate sigue siendo Trivy en el CI).
- El escaneo básico no tiene datos para sistemas sin soporte (Debian 10 dio 0 hallazgos): "0" no significa "limpio". Documentado en [alertas-escaneo-ecr.md](../seguridad/alertas-escaneo-ecr.md).
- Excepciones de Checkov de la Lambda (VPC, DLQ, concurrencia, KMS, code signing) justificadas en el código y en [checkov.md](../seguridad/checkov.md).
