
# Plan de Pruebas - Gestión de Adjuntos SUPRA (RF01)

## 1. Introducción
El presente documento define el plan de pruebas para validar la funcionalidad de gestión de archivos adjuntos en el sistema Solcom, incluyendo pruebas manuales y automatizadas con Playwright.

---

## 2. Objetivo
Verificar que el sistema cumpla con los requerimientos funcionales relacionados con la gestión de archivos adjuntos, garantizando su correcto funcionamiento en todos los escenarios definidos.

---

## 3. Alcance
Se validarán las siguientes funcionalidades:

- Carga de archivo PDF
- Validación de formato
- Restricción de un solo archivo
- Obligatoriedad según tipo de solicitud
- Visualización y descarga del archivo
- Reemplazo de archivo
- Manejo de versiones
- Integración con SAP (SOLPED)

---

## 4. Fuera de alcance

- Pruebas de rendimiento
- Pruebas de seguridad avanzadas
- Validaciones externas fuera del sistema

---

## 5. Estrategia de ejecución

### 🔹 Pruebas manuales
- Escenarios complejos
- Validaciones exploratorias

### 🔹 Pruebas automatizadas
- Flujos críticos
- Validaciones repetitivas
- Pruebas de regresión

---

## 6. Casos de prueba

Los casos de prueba están documentados en:

📁 `04-casos-prueba/casos_prueba_RF01.xlsx`

---

## 7. Criterios de entrada

Para iniciar pruebas se requiere:

- Requerimiento RF01 aprobado
- Ambiente de pruebas disponible
- Acceso a usuarios (roles)
- Datos de prueba definidos

---

## 8. Criterios de salida

Las pruebas finalizarán cuando:

- Se ejecuten todos los casos críticos
- No existan defectos críticos o altos abiertos
- Las pruebas automatizadas se ejecuten correctamente
- Se valide la integración con SAP

---

## 9. Recursos

### 🔹 Humanos
- QA Tester (Lisbeth Molinares)

### 🔹 Técnicos
- Navegador web (Chrome / Edge)
- Playwright (automatización)
- Node.js

---

## 10. Entorno de pruebas

- Ambiente QA / Testing
- Sistema Solcom
- Integración con SAP activa

---

## 11. Datos de prueba

- Usuarios válidos e inválidos
- Archivos PDF válidos
- Archivos no permitidos (JPG, PNG)
- Escenarios con múltiples compradores

---

## 12. Gestión de defectos

Los defectos serán registrados en:

📁 `06-defectos/`

Cada bug incluirá:
- Descripción
- Pasos
- Resultado esperado vs actual
- Evidencia
- Severidad

---

## 13. Cronograma (ejemplo)

| Fase | Actividad | Duración |
|------|----------|---------|
| 1 | Análisis | 1 día |
| 2 | Diseño de pruebas | 2 días |
| 3 | Ejecución manual | 2 días |
| 4 | Automatización | 3 días |
| 5 | Retest | 1 día |

---

## 14. Riesgos

- Fallas en validación de archivos
- Cambios en interfaz
- Dependencia de SAP
- Problemas de sincronización

---

## 15. Entregables

- Plan de pruebas
- Casos de prueba
- Scripts automatizados (Playwright)
- Evidencias
- Reporte de defectos

---

## 16. Criterios de éxito

- Cobertura de escenarios críticos
- Ejecución exitosa de pruebas automatizadas
- Reducción de defectos en producción
- Validación completa del flujo de negocio

---

## 17. Observaciones

La funcionalidad es crítica para la trazabilidad del proceso de cotización, por lo que se prioriza la automatización de escenarios clave para garantizar estabilidad y eficiencia.
