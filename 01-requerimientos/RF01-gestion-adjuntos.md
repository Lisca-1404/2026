# RF01 - Gestión de Adjuntos en Solicitud (SUPRA)

## Descripción
Se requiere habilitar en el sistema Solcom la funcionalidad para gestionar un archivo adjunto a nivel SUPRA dentro de las solicitudes de cotización. Este archivo será el documento base del proceso.

Actualmente, las solicitudes no cuentan con un documento estructurado único, lo que genera inconsistencias en la información enviada a compradores y proveedores. Esta funcionalidad busca estandarizar la información, mejorar la trazabilidad y asegurar la correcta comunicación entre los actores involucrados.

---

## Objetivo
Permitir la gestión eficiente de un archivo adjunto único en formato PDF durante todo el ciclo de vida de la solicitud, garantizando su disponibilidad, integridad y correcta distribución.

---

## Alcance
Aplica para los siguientes tipos de solicitud:
- Producto
- Servicio
- Mixta

---

## Actores involucrados
- Solicitante
- Comprador
- Proveedor

---

## Reglas de negocio

- Solo se permite **un (1) archivo adjunto por solicitud**.
- El archivo debe estar en formato **PDF**.
- El archivo es:
  - **Obligatorio** para solicitudes de servicio y mixtas.
  - **Opcional** para solicitudes de producto.
- El archivo debe ser visible para todos los roles (solicitante, comprador y proveedor).
- El archivo debe poder ser visualizado y descargado dentro del sistema.

---

## Funcionalidades requeridas

El sistema debe permitir:

- Cargar un archivo adjunto en la creación de la solicitud.
- Descargar una plantilla base desde la interfaz.
- Reemplazar el archivo en modo edición.
- Visualizar y descargar el archivo en cualquier momento.

---

## Escenarios de operación

### 🔹 Múltiples compradores
- Permitir el manejo de versiones del documento.
- Compradores que rechacen deben recibir el documento actualizado.
- Compradores que acepten continúan con el documento original.

### 🔹 Rechazo de solicitud
- Permitir cargar una nueva versión del documento.

### 🔹 Recotización / Renegociación
- Enviar a proveedores el documento vigente según el flujo activo.

### 🔹 Integración con SAP
- El archivo debe enviarse correctamente en la generación de la SOLPED.

---

## Criterios de aceptación

- El sistema permite cargar un único archivo en formato PDF.
- El sistema bloquea archivos en formatos distintos.
- El archivo es visible para todos los actores.
- El archivo puede ser descargado correctamente.
- El sistema permite reemplazar el archivo en edición.
- El sistema maneja correctamente versiones en escenarios con múltiples compradores.
- En procesos de recotización, se envía el documento correcto.
- El archivo se integra correctamente con SAP.
- El sistema valida la obligatoriedad según tipo de solicitud.

---

## Restricciones

- No se permite cargar más de un archivo.
- No se permiten formatos distintos a PDF.

---

## Riesgos

- Carga de archivos inválidos
- Pérdida de versiones del documento
- Fallas en integración con SAP
- Problemas de visibilidad entre roles

---

## Observaciones

Este requerimiento es crítico para la estandarización del proceso de cotización y la correcta trazabilidad de la información.
