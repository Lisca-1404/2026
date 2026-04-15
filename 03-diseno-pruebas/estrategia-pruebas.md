# Estrategia de Pruebas - Gestión de Adjuntos SUPRA (RF01)

## 1. Introducción
Este documento define la estrategia de pruebas para validar la funcionalidad de gestión de archivos adjuntos en el sistema Solcom, incorporando automatización de pruebas mediante Playwright.

---

## 2. Objetivo
Garantizar la calidad del sistema mediante la ejecución de pruebas manuales y automatizadas, validando la correcta gestión de archivos adjuntos y su integración con SAP.

---

## 3. Alcance
Las pruebas incluyen:

- Carga de archivo PDF
- Validación de formato
- Restricción de un solo archivo
- Obligatoriedad según tipo de solicitud
- Visualización y descarga
- Reemplazo de archivo
- Manejo de versiones
- Integración con SAP

---

## 4. Estrategia de automatización

Se implementará automatización utilizando Playwright para:

- Pruebas E2E (End to End)
- Validación de flujos críticos
- Pruebas repetitivas y regresión

---

## 5. Casos a automatizar (Alta prioridad)

| Caso | Descripción | Prioridad |
|------|------------|----------|
| CP01 | Carga de archivo PDF válido | Alta |
| CP02 | Rechazo de formato incorrecto | Alta |
| CP03 | Restricción de múltiples archivos | Alta |
| CP04 | Validación de campo obligatorio | Alta |
| CP08 | Integración con SAP | Crítica |

---

## 6. Casos NO automatizados

Se mantendrán manuales:

- Escenarios complejos de negocio (múltiples compradores)
- Validaciones exploratorias
- Pruebas de experiencia de usuario

---

## 7. Tipos de pruebas

### 🔹 Automatizadas
- Pruebas E2E con Playwright
- Pruebas de regresión

### 🔹 Manuales
- Pruebas exploratorias
- Validaciones complejas

---

## 8. Entorno de pruebas

- Ambiente QA / Testing
- Navegadores: Chrome, Edge
- Acceso a roles:
  - Solicitante
  - Comprador
  - Proveedor

---

## 9. Herramientas

- Playwright (automatización)
- GitHub (repositorio)
- Excel (casos de prueba)
- Node.js (ejecución de scripts)

---

## 10. Criterios de éxito

- Scripts ejecutados sin errores
- Cobertura de escenarios críticos
- Reducción de errores manuales
- Validación de integración con SAP

---

## 11. Riesgos

- Elementos dinámicos difíciles de automatizar
- Cambios en UI
- Dependencia de SAP (ambiente externo)
- Fallos en sincronización

---

## 12. Observaciones

Se prioriza la automatización de escenarios críticos para garantizar estabilidad del sistema y eficiencia en regresión.
