  PLANTILLA DE REQUISITOS DEL PROYECTO
PETROMIL S.A.S
NOMBRE DEL PROYECTO	Solcom
NOMBRE	Eddy Antequera	DOMICILIO	Cra 53 #82-86 – Ocean Tower
TELÉFONO	3045726334		
CORREO ELECTRÓNICO	Eddy		
FECHA	2026-14-04	AUTOR	Carlos Cruz
			
SEGUIMIENTO DE DOCUMENTOS
VERSIÓN 	EDICIONES COMPLETADAS POR	FECHA	DESCRIPCIÓN DE EDICIÓN
 1.0	 Carlos Cruz	2025-11-30	Inicialización de documentación de necesidades
 	 	 	 
 	 	 	 
 	 	 	 
 	 	 	 
 	 	 	 
 	 	 	 
			
Gestión de adjuntos en solicitud (SUPRA) – Solcom
Se requiere habilitar en Solcom la funcionalidad para gestionar un archivo adjunto a nivel SUPRA de la solicitud de cotización, el cual será el documento base del proceso.
Actualmente, las solicitudes no cuentan con un documento estructurado único, lo que genera inconsistencias en la información enviada a compradores y proveedores. Con esta mejora se busca estandarizar la información, mejorar la trazabilidad del proceso y asegurar la correcta comunicación entre los actores involucrados.
















	
















	



















	























Manifiesto con vigencia (30 minutos)
REQUISITOS FUNCIONALES
I D	RESULTADO ESPERADO	ALCANCE	CRITERIOS DE ACEPTACIÓN
RF01	Se espera que el sistema permita al solicitante:
•	Cargar un archivo adjunto único (PDF) en la creación de la solicitud. 
•	Descargar una plantilla base desde la misma pantalla inicial de la solicitud. 
•	Actualizar el archivo cuando la solicitud sea editada o haya sido rechazada. 
El archivo deberá:
•	Ser visible para solicitante, comprador y proveedor. 
•	Poder ser visualizado dentro del sistema y descargado. 
Adicionalmente, el sistema debe manejar correctamente el archivo en escenarios de operación:
•	En solicitudes con múltiples compradores, permitir el manejo de versiones del documento: 
o	Los compradores que rechacen recibirán el documento actualizado. 
o	Los compradores que acepten continuarán con el documento original. 
•	En procesos de renegociación o recotización, enviar a los proveedores el documento vigente correspondiente al flujo. 
•	En la generación de la SOLPED, el documento deberá viajar hacia SAP.	•	Aplica para todos los tipos de solicitud: 
o	Producto 
o	Servicio 
o	Mixta 
•	La obligatoriedad del archivo será: 
o	Obligatorio para solicitudes de servicio y mixtas 
o	Opcional para solicitudes de producto 
•	El sistema debe permitir: 
o	Solo 1 archivo adjunto por solicitud 
o	Únicamente archivos en formato PDF 
•	El campo de adjunto debe estar ubicado en la pantalla inicial de creación de la solicitud (SUPRA). 
•	Debe existir la opción de: 
o	Descargar plantilla 
o	Cargar archivo 
o	Reemplazar archivo en edición 
•	En escenarios de rechazo con múltiples compradores: 
o	Se debe permitir cargar una nueva versión del documento 
o	El sistema debe garantizar que cada comprador continúe con el documento correspondiente a su flujo 
•	En procesos de recotización o renegociación: 
o	El documento enviado a proveedores debe corresponder al flujo activo 
•	El documento debe integrarse correctamente con SAP en el proceso de generación de la SOLPED. 	•	El sistema permite cargar un único archivo PDF por solicitud. 
•	El sistema permite descargar la plantilla base desde la interfaz. 
•	El archivo es visible para todos los roles (solicitante, comprador y proveedor). 
•	El archivo puede visualizarse dentro del sistema y descargarse. 
•	El solicitante puede actualizar el archivo al editar la solicitud. 
•	El sistema permite manejar correctamente el documento en escenarios de rechazo y múltiples compradores. 
•	En procesos de renegociación o recotización, se envía el archivo vigente correcto. 
•	El archivo es enviado correctamente a SAP junto con la SOLPED. 
•	El archivo es obligatorio únicamente para solicitudes de servicio y mixtas. 
•	No se permite cargar más de un archivo ni formatos distintos a PDF.


FLUJO DE PROCESOS TÉCNICOS
 
			
CONSIDERACIONES

			
ANEXOS Y APÉNDICES
VISTA DEL SOLICITANTE
 



 
 

















VISTA COMPRADOR
  
VISTA PROVEEDOR
 



