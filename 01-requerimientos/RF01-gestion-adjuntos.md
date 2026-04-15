|PLANTILLA DE REQUISITOS DEL PROYECTO                                                              |
|----------|---------------|---------------|-----------------|-----------------------|
|PETROMIL S.A.S| NOMBRE DEL PROYECTO|	Solcom|TELÉFONO|	3045726334	|
|NOMBRE|	Eddy Antequera|	DOMICILIO|	Cra 53 #82-86 – Ocean Tower| CORREO ELECTRÓNICO|	Eddy       |	
|FECHA|	2026-14-04|	AUTOR|	Carlos Cruz|
|--------------------------------------------------------------------------------------------------|			
|SEGUIMIENTO DE DOCUMENTOS                                                                         |
|-------------|----------------------|---------------------|---------------------------------------|
|VERSIÓN |	EDICIONES COMPLETADAS POR|	FECHA     |	DESCRIPCIÓN DE EDICIÓN                         |
|1.0	 |  Carlos Cruz              |	2025-11-30|	Inicialización de documentación de necesidades   |
|--------------------------------------------------------------------------------------------------| 		 	 
|--------------------------------------------------------------------------------------------------|			
|Gestión de adjuntos en solicitud (SUPRA) – Solcom|
|Se requiere habilitar en Solcom la funcionalidad para gestionar un archivo adjunto a nivel SUPRA  |
|de la solicitud de cotización, el cual será el documento base del proceso.|
|Actualmente, las solicitudes no cuentan con un documento estructurado único, lo que genera |
|inconsistencias en la información enviada a compradores y proveedores. Con esta| |mejora se busca |
|estandarizar la información, mejorar la trazabilidad del proceso y asegurar la correcta |
|comunicación entre los actores involucrados.|
|--------------------------------------------------------------------------------------------------|
|-----------------------------REQUISITOS FUNCIONALES-----------------------------------------------|
|--------------------------------------------------------------------------------------------------|

|I D	|RESULTADO ESPERADO	|ALCANCE	|CRITERIOS DE ACEPTACIÓN|

|RF01   |Se espera que el sistema permita al solicitante:                                                                       |
|       |•	Cargar un archivo adjunto único (PDF) en la creación de la solicitud.                                               |
|       |•	Descargar una plantilla base desde la misma pantalla inicial de la solicitud.                                       |
|       |•	Actualizar el archivo cuando la solicitud sea editada o haya sido rechazada.                                        |
|       |El archivo deberá:                                                                                                     |
|       |•	Ser visible para solicitante, comprador y proveedor.                                                                |
|       |•	Poder ser visualizado dentro del sistema y descargado.                                                              | 
|       |Adicionalmente, el sistema debe manejar correctamente el archivo en escenarios de operación:                           |
|       |•	En solicitudes con múltiples compradores, permitir el manejo de versiones del documento:                            |
|       |o	Los compradores que rechacen recibirán el documento actualizado.                                                    |
|       |o	Los compradores que acepten continuarán con el documento original.                                                  |
|       |•	En procesos de renegociación o recotización, enviar a los proveedores el documento vigente correspondiente al flujo.|
|       |•	En la generación de la SOLPED, el documento deberá viajar hacia SAP.|
