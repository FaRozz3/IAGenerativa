# IAGenerativa


Evidencia técnica del Trabajo Final de Grado del Diplomado en Inteligencia Artificial Generativa (Universidad de Carabobo).

Autor: Francisco Munive (C.I. V-30.646.690) Documento completo: Principios de Alineación de IA: Las 3 "H" (Helpfulness, Honesty, Harmlessness) y Aplicaciones Complementarias de Inteligencia Artificial Generativa en Automatización de Procesos, Prompting Multimodal, Producción Multimedia e Inteligencia de Mercado, entregado junto con este repositorio.

Este repositorio contiene el código fuente representativo referenciado en la sección 3.4 (Automatización de Procesos con n8n) y en el Anexo C del trabajo: las exportaciones JSON de los tres flujos de n8n desplegados, probados y corregidos en una instancia real de n8n Cloud, junto con la evidencia de que funcionan y las instrucciones para volver a probarlos.

Para quienes evalúan este trabajo

Si el objetivo es verificar que los flujos son reales y funcionan (no solo un diseño teórico), el camino más rápido es:

Abrir la carpeta de cada caso y revisar la captura de pantalla (.jpeg/.jpg), que muestra una ejecución real y exitosa desde la pestaña Executions de n8n.
Leer el archivo como probar el flujo / como hacer funcional el flujo de ese mismo caso, que explica paso a paso qué credenciales crear y qué probar.
Contrastar con la Tabla 6 (más abajo) y con la sección 3.4 del documento, donde se narran los errores reales encontrados durante el desarrollo y cómo se corrigieron.

Cada workflow trae, además, dos notas adhesivas (sticky notes) dentro del propio JSON con instrucciones de configuración, visibles al abrirlo en el editor de n8n.

Estructura del repositorio
IAGenerativa/
├── README.md
└── flujos de n8n/
    ├── Caso 1/   Filtro Anti-Duplicados de Prospectos
    │   ├── filtro-anti-duplicados-prospectos-FINAL_1_Caso1.json
    │   ├── como-probar-el-flujo.txt
    │   └── Prueba de funcionalidad.jpeg
    ├── Caso 2/   Gestión de Permisos Laborales
    │   ├── gestion-permisos-laborales-FINAL.json
    │   ├── como probar el flujo.txt
    │   └── caso 2.jpeg
    └── Caso 3/   Archivo Automático de Correos con Estrella
        ├── archivo-correos-estrella-FINAL.json
        ├── como-hacer-funcional-el-flujo-correos-estrella.txt
        └── caso 3.jpg
Resumen de los tres flujos
Flujo	Nodos	Qué hace	Errores reales encontrados y corregidos	Ejecución de verificación
Caso 1: Filtro Anti-Duplicados de Prospectos	12	Recibe un Google Form de registro de prospectos; si el correo ya existe en la hoja "Prospectos", actualiza el contacto en vez de duplicar la fila; si es nuevo, lo agrega y agenda un seguimiento en Google Calendar 48 h después.	2 (columna de coincidencia faltante en matchingColumns; números con "+" guardados como #ERROR! por el modo USER_ENTERED de Sheets)	Ejecución #23, exitosa
Caso 2: Gestión de Permisos Laborales	10	Recibe una solicitud de permiso/vacaciones, registra el período en Google Calendar, genera un comprobante en Google Docs con código de verificación, lo exporta a PDF y lo envía por Gmail.	1 (el nodo de creación de Google Docs ignora el parámetro title; se corrigió con un nodo adicional que renombra el archivo)	Ejecución #27 detecta el bug → #28, exitosa
Caso 3: Archivo Automático de Correos con Estrella	7	Cada 30 minutos busca en Gmail los correos marcados con estrella, guarda el contenido de cada uno como archivo de texto en Google Drive, indexa cada correo en una hoja de Google Sheets y le quita la estrella para marcarlo como procesado.	0	Ejecución #30, exitosa, 3/3 correos procesados

(Esta tabla reproduce la Tabla 6 del documento, sección 3.4.3.)

Cómo importar y probar un flujo

Los tres archivos JSON son exportaciones directas de n8n y no incluyen credenciales ni tokens (ningún export de n8n los lleva, por seguridad). Pasos generales:

En n8n: Overview → botón "+" → Import from File, y selecciona el JSON del caso que quieras probar.
Crea las credenciales de Google (OAuth2) que pida cada flujo y asígnalas a los nodos marcados con el aviso de "credencial faltante".
Sigue las instrucciones específicas de ese caso (recursos propios a reemplazar, como IDs de carpeta de Drive o de hoja de cálculo).
Activa el workflow y sigue el escenario de prueba descrito en el archivo .txt correspondiente.
Verifica el resultado en la app de Google que corresponda y en la pestaña Executions de n8n, donde queda el detalle de cada nodo ejecutado.

Los pasos exactos de cada caso, incluidas las credenciales necesarias y qué datos usar para la prueba, están en:

flujos de n8n/Caso 1/como-probar-el-flujo.txt
flujos de n8n/Caso 2/como probar el flujo.txt
flujos de n8n/Caso 3/como-hacer-funcional-el-flujo-correos-estrella.txt
Relación con el documento del trabajo de grado
Contenido de este repositorio	Sección del documento
Descripción de los tres flujos, errores reales y evidencia de ejecución	3.4 Automatización de Procesos con n8n
Esquema de columnas de las hojas de Google Sheets usadas	Anexo B
Este repositorio como código fuente representativo	Anexo C
Nota sobre privacidad

Los IDs de carpeta de Drive y de hoja de cálculo que traen los JSON originales corresponden a la cuenta de prueba del autor. Si otra persona importa estos flujos, debe reemplazarlos por sus propios recursos, tal como se indica en cada archivo de instrucciones.
