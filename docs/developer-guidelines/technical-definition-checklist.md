---
sidebar_position: 3
sidebar_label: Checklist de Definiciones Técnicas
---

## Checklist para Definiciones Técnicas

Preguntas que conviene hacerse cada vez que se toma una definición técnica, antes de empezar a implementar. La lista está abierta: se agregan nuevos casos a medida que aparecen.

### 1. Creación de un nuevo feature

**¿Deberíamos crear un nuevo endpoint?**

* Revisar si un endpoint existente puede cubrir la necesidad antes de crear uno nuevo.
* Si se crea, definir el contrato (entrada, salida y errores) y versionarlo (por ejemplo, `/v1/...`).
* Verificar que el cambio no rompa la compatibilidad con los consumidores actuales.

### 2. Creación de un script para ejecutar un proceso

**¿Debería haber una operación de rollback por si algo sale mal?**

* Definir cómo se revierte el proceso, o dejar explícito por qué no es reversible.
* Hacer el script idempotente: ejecutarlo dos veces no debe causar daños ni duplicados.
* Ofrecer un modo de prueba (`dry-run`) y respaldar los datos afectados antes de ejecutar.
