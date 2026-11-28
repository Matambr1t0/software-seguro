# Plantilla Base de Reporte de Vulnerabilidades

Esta plantilla estandariza la documentación de hallazgos de seguridad en **ASVS Tracker**, estructurando la información de forma clara y reproducible para su entrega profesional.

---

## Estructura de la Plantilla

### 1. Identificación del Hallazgo
* **Título / Nombre del Hallazgo:** Nombre descriptivo de la vulnerabilidad detectada.
* **Activo / Endpoint Afectado:** URL, ruta, parámetro o componente específico donde reside el fallo.

### 2. Evaluación de Riesgo y Métricas CVSS
* **Métricas CVSS v3.1 (Vector y Score):** Puntuación numérica (0.0 a 10.0) y cadena vectorial estándar (ej. `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:L/A:N`).
* **Criticidad / Severidad:** Clasificación cualitativa del riesgo (*Crítica*, *Alta*, *Media*, *Baja* o *Informativa*).

### 3. Resumen Ejecutivo
* **Propósito:** Explicación clara y en lenguaje no técnico dirigida a perfiles directivos o de gestión.
* **Contenido:** Describe qué falla se encontró, qué impacto real tiene sobre el negocio, la operación o los datos de los usuarios, y por qué es importante priorizar su resolución.

### 4. Detalles Técnicos
* **Propósito:** Análisis profundo dirigido al equipo de desarrollo e infraestructura.
* **Contenido:** Explica la causa raíz de la vulnerabilidad a nivel de código, lógica de negocio o configuración, e incluye la clasificación estándar asociada (CWE).

### 5. Prueba de Concepto (PoC)
* **Propósito:** Demostrar de manera empírica y reproducible la existencia del fallo.
* **Contenido:**
  1. Pasos detallados y numerados para replicar el ataque desde cero.
  2. Peticiones HTTP, parámetros manipulados o *payloads* utilizados.
  3. **Evidencia Multimedia:** Capturas de pantalla o registros del tráfico interceptado que confirman la explotación exitosa.

### 6. Recomendaciones de Remediación
* **Propósito:** Brindar una guía accionable para cerrar la brecha de seguridad.
* **Contenido:** Medidas de mitigación inmediata (a corto plazo) y la solución definitiva recomendada a nivel de código o arquitectura, acompañadas de referencias a buenas prácticas (OWASP).

---

## Explicación de la Estructura y Valor para el Usuario Final

El orden y la división de esta plantilla están diseñados para resolver una de las principales dificultades en la comunicación de seguridad informática: **la diferencia de perfiles entre quienes reciben un reporte**.

1. **Toma de decisiones rápida para directivos (Valor estratégico):**
   Al ubicar el *Resumen Ejecutivo* y las *Métricas CVSS* en la parte superior, un gerente o responsable de proyecto puede entender en pocos minutos la gravedad del problema y el riesgo para el negocio sin necesidad de interpretar código ni tráfico HTTP. Esto facilita la asignación de recursos y la priorización de tareas.

2. **Eliminación de ambigüedades para desarrolladores (Valor operativo):**
   Al separar los *Detalles Técnicos* de la *Prueba de Concepto (PoC)* paso a paso y acompañarlas con evidencia visual, el equipo técnico cuenta con todo lo necesario para reproducir el error en su propio entorno sin perder tiempo adivinando cómo ocurrió. Además, contar con *Recomendaciones de Remediación* concretas acelera la implementación del parche y permite verificar fácilmente que la vulnerabilidad fue corregida.
