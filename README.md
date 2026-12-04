# Portal Evidencia

## Inicio

Instala las dependencias una vez y arranca el portal desde la raíz del proyecto:

```sh
npm install
npm start
```

El punto de entrada compatible es `server.js`; este carga `server_2.js`, que configura Express, autenticación, API y Socket.IO. Por defecto, el servidor escucha en todas las interfaces de red (`HOST=0.0.0.0`) para permitir acceso desde otros dispositivos de la misma red.

## Iniciar desde Visual Studio Code

En Ejecutar y depurar, selecciona **Iniciar servidor Evidencia** y presiona `F5`. VS Code espera el mensaje de servidor listo y abre `http://localhost:3000` en el navegador predeterminado. También puedes iniciar el servidor con `npm start`.

En el teléfono u otra PC de la misma red, abre `http://<IPv4-de-esta-PC>:3000`; puedes consultar la IPv4 con `ipconfig`. El firewall de Windows debe permitir la conexión en la red local. Las cookies de sesión usan `SameSite=Lax` para mantener la autenticación en este acceso desde otro dispositivo.

No expongas este servidor a Internet ni a redes no confiables. Antes de habilitar acceso de red, cambia las contraseñas de demostración y usa el portal únicamente en una red privada confiable.

## Publicación con Render y GitHub Pages

El portal necesita Node.js, API, Socket.IO y almacenamiento persistente; GitHub Pages por sí solo no puede ejecutar estas funciones. `render.yaml` define un servicio Render con disco persistente para usuarios, reportes, incidencias, mensajes y archivos. El disco persistente de Render requiere un plan de pago y el servicio debe mantenerse en una sola instancia porque la sesión y Socket.IO viven en memoria.

1. Conecta en Render el repositorio de este proyecto y crea el servicio desde su Blueprint (`render.yaml`).
2. Al crear el Blueprint, define `INITIAL_ADMIN_PASSWORD` con una contraseña segura de al menos 12 caracteres. El usuario inicial es `Admin`; al iniciar, crea las demás cuentas desde el portal.
3. La URL pública prevista del servicio es `https://evidencia-reportes-humbertonevado89.onrender.com`. Si Render asigna otra URL, actualiza `api-config.js` y la lista `FRONTEND_ORIGINS` del servicio con el origen real.
4. Publica `index.html` y `api-config.js` en el repositorio que sirve GitHub Pages para que el enlace del portal use el backend de Render. En este workspace, el remoto es `humbertonevado89-sys/evidenciasdata.venez.`, mientras que el enlace Pages pertenece a `humbertonevad-dotcom/evidenciasreportes`; publicar este repositorio no actualiza automáticamente ese sitio.

La interfaz de GitHub Pages y la API de Render tienen orígenes distintos. El backend usa CORS restringido y cookies seguras entre sitios. Si el navegador bloquea cookies de terceros, el inicio de sesión desde GitHub Pages puede no conservarse; para compatibilidad máxima, publica también la interfaz en Render para que frontend y API compartan origen.

Los archivos JSON de usuarios, reportes e incidencias son datos locales y no deben publicarse. En Render se guardan bajo el disco `/var/data`; la cuenta inicial de producción se genera allí con la contraseña configurada como secreto.

## Estructura

```text
.
|-- index.html
|-- server.js
|-- server_2.js
|-- src/
|   |-- reports/
|   |   `-- dailyWorkbook.js
|   `-- storage/
|       `-- jsonFile.js
|-- uploads/
|-- daily_reports_files/
|-- users.json
|-- reports.json
|-- messages.json
|-- notifications.json
|-- daily_reports.json
|-- incidencias.json
|-- historico_permanente.json
|-- campaigns.json
`-- phone_status.json
```

Los directorios y archivos de datos se crean al usarse. Los reportes diarios se conservan en `daily_reports.json` y como archivos `.txt` en `daily_reports_files/`; las incidencias se conservan en `incidencias.json`. Los registros de reportes, incidencias y cargas con al menos 24 horas se copian a `historico_permanente.json`, que también se guarda en el directorio de datos persistente y está excluido de Git. El Excel se genera bajo demanda. Los chats y las notificaciones se guardan en sus propios archivos JSON.

## Funciones persistentes

- Chat general y privado con historial disponible después de reiniciar el servidor.
- Notificaciones guardadas por usuario, con contador de no leídas y sincronización en tiempo real.
- El administrador puede filtrar cuentas de operador, cambiarles el nombre o restablecer su contraseña, y eliminar cuentas. Las contraseñas se guardan como hashes y no se pueden consultar; los cambios de nombre actualizan las referencias históricas y las sesiones se cierran. Al eliminar una cuenta se conservan sus reportes e historial.
- Reportes diarios guardados con la identidad de la sesión autenticada, descargables como `.txt` y compilables en Excel.
- Descarga de cada archivo cargado por operador y descarga consolidada de los reportes diarios en un único `.txt`; cada rol solo puede descargar los registros permitidos.
- Supervisores y administradores pueden eliminar reportes diarios, archivos cargados e incidencias individualmente. Al eliminar un registro ya archivado, su copia y los archivos asociados se conservan en el histórico permanente.
- El Histórico de Fechas y las descargas de archivos están restringidos a supervisores y administradores; los operadores no pueden abrir el histórico ni descargar esos archivos.
- Reportes diarios con métricas de llamadas, efectividad por zona, solventes no cargadas, pagos expeditos y total de cobranza; el texto libre anterior sigue siendo compatible.
- Registro persistente de reclamos por tarifa y convenios de pago, con razón social, CC, municipio, monto y datos de contacto.
- El Excel consolidado incluye pestañas separadas para reportes, efectivas por zona, pagos expeditos e incidencias.
- Los operadores solo consultan/descargan sus propios reportes; supervisores y administradores pueden consultar el conjunto.
- Supervisores y administradores pueden cargar campañas CSV, XLS o XLSX y asignarlas a todos los operadores o a uno específico. Cada operador recibe la campaña asignada más reciente, o la última campaña general disponible.
- En la página inicial del administrador se listan las campañas, su destinatario y estado; el administrador puede activar, desactivar o eliminar una campaña. Al eliminarla también se borran sus estados y notas asociados.
- El servidor agrupa los registros por cédula/RIF o razón social y deduplica teléfonos. Los operadores guardan por cliente un estado (Activo/Inactivo) y notas asociadas a su usuario, y pueden exportar su campaña con esos datos a Excel para control de calidad.
- El Excel de control de calidad se puede subir desde el formulario de reportes del operador para que quede registrado en el Histórico de Reportes. Las campañas y estados se conservan en `campaigns.json` y `phone_status.json`, excluidos de Git.
