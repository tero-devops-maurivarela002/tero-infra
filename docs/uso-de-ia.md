# Uso de IA

El registro completo del uso de IA de todo el proyecto (los dos repos) está en
[tero-app/docs/uso-de-ia.md](https://github.com/tero-devops-maurivarela002/tero-app/blob/develop/docs/uso-de-ia.md):
herramienta, qué hizo la IA y qué hizo el autor en cada sprint, cómo se
verificó y los errores de la IA que se detectaron.

Resumen para este repo: el Terraform (módulos, ambientes, `global/`), los
scripts, el pipeline, la Lambda y la documentación los escribió **Claude**
(Anthropic) desde el 17/11, en ramas y PRs propios (commits con
`Co-Authored-By: Claude`). Cada cambio se verificó con `terraform test`,
Checkov y el `plan` en el PR, y con un `apply` real en AWS Academy; el autor
revisó y mergeó cada PR, aprobó los apply de prod y sacó las capturas de
evidencia.

Además, la IA dio guías paso a paso para lo que hizo el autor en AWS (prender
el lab, cargar credenciales, aprobar en prod, revisar la consola) y para
probar cada cambio, y varias decisiones de infraestructura (por ejemplo, el
ALB interno en lugar de Cloud Map, o el backend de S3 sin DynamoDB) se
discutieron entre los dos antes de tomarlas; la elección final fue del autor.
