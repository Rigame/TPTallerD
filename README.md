Trabajo Práctico: Integración de Google Sheets con n8n
Link del docs:https://docs.google.com/document/d/1dPkM5GqyEmNhlP5jG2DzOwB8GhgK1Bg5FVTv_NH1XVI/edit?tab=t.0#heading=h.6dot2q4qkg73
Objetivo
El objetivo de este trabajo fue conectar Google Sheets con n8n utilizando las APIs de Google Cloud para leer e insertar datos de manera automática.
Herramientas utilizadas
Google Cloud Console
Google Sheets API
Google Drive API
n8n
Google Sheets
GitHub
Desarrollo
1. Creación del proyecto en Google Cloud
Se ingresó a Google Cloud Console y se creó un nuevo proyecto destinado a la integración con n8n.
2. Habilitación de APIs
Desde la sección "APIs y Servicios" se habilitaron las siguientes APIs:
Google Sheets API
Google Drive API
Estas APIs permiten acceder y modificar hojas de cálculo desde aplicaciones externas.
3. Configuración de OAuth
Se configuró Google Auth Platform y se creó un Cliente OAuth 2.0 de tipo "Aplicación Web".
Se agregó el URI de redireccionamiento utilizado por n8n:
https://oauth.n8n.cloud/oauth2/callback
Posteriormente se obtuvo el Client ID y Client Secret para realizar la autenticación.
4. Conexión con n8n
Dentro de n8n se creó una credencial de Google Sheets OAuth2 API.
Se inició sesión con la cuenta de Google correspondiente y se verificó que la conexión fuera exitosa mediante el mensaje "Account connected".
5. Creación de la hoja de cálculo
Se creó una hoja de Google Sheets con columnas de prueba para almacenar información.
Ejemplo:
Nombre
Goles
Messi
16
Cr7
8

6. Lectura de datos
Se configuró un nodo Google Sheets para leer los registros existentes de la hoja.
La ejecución fue exitosa y se obtuvieron los datos almacenados.
7. Inserción de datos
Se configuró un nodo "Append Row" para insertar nuevas filas.
Se agregaron registros de prueba y se verificó que aparecieran correctamente en Google Sheets.
