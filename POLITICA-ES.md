# Política de privacidad — Paz Financeira 3.0.0

Revisión: 16 de diciembre de 2026

## ¿Dónde se guardan mis datos?

Los registros se guardan en el dispositivo. La sincronización local es opcional. Las cotizaciones, la voz del sistema, los anuncios y otras funciones conectadas pueden usar internet. La disponibilidad depende de la plataforma y los permisos.

## ¿Qué ocurre si hago una donación?

Las donaciones por Pix son voluntarias. Comprueba el destinatario en tu banco. La entidad financiera procesa el pago según su propia política. Donar no elimina anuncios ni desbloquea funciones.

## Sincronización local

La sincronización es voluntaria entre dispositivos Android (10 o superior) y Windows autorizados en la misma red privada. Windows actúa como anfitrión. El emparejamiento trata credenciales, identificadores de vínculo y base, IP y puerto locales, huella del certificado, hashes, estados e información de conflictos; el transporte usa TLS 1.3 y verifica el certificado vinculado. Pueden transferirse registros financieros, notas, tareas y grabaciones compatibles según capacidades negociadas, permisos, archivos disponibles y límites. La automatización depende del estado y disponibilidad de las apps. No usa servidor del desarrollador. Revocar el vínculo impide nuevos intercambios, no borra copias recibidas. PIN y licencia no se sincronizan. Mantén una copia independiente.

## Planificación familiar e importación

Las herramientas procesan localmente los datos de compras, previsiones, diagnóstico, suscripciones, registro rápido, presupuesto familiar y deudas. La importación lee archivos compatibles OFX, QFX, CSV y XLSX elegidos por el usuario, con posibles fechas, importes, descripciones e identificadores de transacciones; se revisan antes de guardar, sin credenciales bancarias. El presupuesto familiar puede almacenar nombres o apodos, ingresos, aportes, gastos y metas, y compartir un resumen cifrado de solo lectura con clave separada. No es una cuenta familiar en línea. Revisa el contenido y comparte la clave por separado; los destinatarios pueden conservar copias y los archivos compartidos no se revocan remotamente. Las estimaciones no garantizan resultados.

## Windows: datos y licencias

En Windows, las bases estructuradas usan AES-256-GCM y la clave se protege con el almacenamiento seguro de Windows (Electron safeStorage/DPAPI); el PIN opcional tiene 8 a 16 dígitos. El audio no recibe automáticamente la misma protección. Windows Hello no se anuncia como disponible. Grabación, transcripción local compatible y OCR dependen de permisos y recursos; archivos WAV temporales pueden quedar tras fallos. El dictado Win+H puede usar servicios en línea según ajustes. En Windows, las copias usan un PIN propio de 8 a 16 dígitos y cifrado AES-256-GCM con scrypt. Las copias automáticas requieren la aplicación abierta y desbloqueada. Los recordatorios pueden aparecer en la pantalla bloqueada. Microsoft puede tratar datos de cuenta, dispositivo e instalación para distribución y actualizaciones. Windows no usa AdMob ni telemetría remota del desarrollador. Las consultas de cambio opcionales envían códigos de moneda, no saldos. Los datos permanecen hasta su eliminación; borra exportaciones por separado. El desarrollador no puede borrar ni recuperar bases locales a distancia.

## Diagnóstico y avisos opcionales

En Android oficial, Analytics, Crashlytics, Performance Monitoring y comunicados FCM son opcionales, independientes y desactivados por defecto. El diagnóstico local no transmite sus registros. Los servicios autorizados pueden tratar eventos de uso, identificadores técnicos, datos de dispositivo y conexión, fallos, métricas y temas de idioma según su finalidad. No se añaden intencionalmente importes, PIN, notas, imágenes ni audio. Revocar no borra los datos recibidos por proveedores; componentes técnicos del SDK pueden seguir operando. La publicidad AdMob y la verificación de compras se explican abajo.

## 1. Aplicación y finalidad

Esta política se aplica a Paz Financiera (anteriormente MyMoney, MeuDinheiro y MiDinero), desarrollado por Anselmo Eller, identificador Android com.anspro.mymoney.app, versión 3.0.0. La aplicación ayuda a organizar gastos, ingresos, notas, grabaciones, tareas, diario y objetivos de ahorro. No es un banco ni realiza pagos bancarios.

Los registros principales se conservan localmente. No necesitas crear una cuenta en línea con el desarrollador para guardarlos.

## 2. Información que introduces

Según las funciones utilizadas, Paz Financiera guarda importes y fechas de gastos e ingresos, estados de pago, tareas y recordatorios, notas, diario, metas de ahorro, grabaciones de voz, texto reconocido en fotografías y preferencias de idioma, país, moneda, temas y acceso.

El PIN de acceso opcional debe tener de 8 a 16 dígitos. También se exige un PIN registrado para operaciones de copias de seguridad protegidas y para acceder a la gestión de archivos de audio. Evita escribir contraseñas bancarias o números completos de tarjetas en las notas.

## 3. Almacenamiento y seguridad

Los registros estructurados del perfil, incluidas finanzas, ingresos, notas de texto y tareas, se cifran localmente mediante AES-256-GCM. Las claves se guardan en un almacenamiento seguro protegido por el sistema operativo. Algunas preferencias se protegen de otra manera.

Los archivos de audio se guardan en el área privada de la aplicación, pero no se cifran automáticamente como la base de datos estructurada. El PIN, el código de recuperación y la biometría utilizan mecanismos del dispositivo. Paz Financiera no recoge ni almacena datos de huellas digitales.

Ninguna protección elimina todos los riesgos, especialmente en dispositivos modificados o desprotegidos.

El panel Diagnóstico y uso local, en Configuración, guarda en el propio dispositivo cifras aproximadas de aperturas, accesos a las funciones y operaciones locales, además de una lista limitada de códigos técnicos de error. Los contadores se guardan en las preferencias locales; los códigos se guardan en el almacenamiento seguro del sistema. No se registran PIN, importes financieros, contenido de notas, identificadores de perfiles, mensajes ni trazas de error. Estos datos no se envían al desarrollador ni a servicios de análisis y pueden borrarse por separado desde el panel. No representan instalaciones de Google Play.

## 4. Audio, transcripción, cámara y OCR

Con permiso de micrófono puedes grabar notas de voz de forma local. La transcripción de un archivo de audio ya grabado, cuando sea compatible, exige reconocimiento en el propio dispositivo y no permite procesar el audio por Internet. La acción aparece solo cuando el sistema detecta un modelo de idioma local instalado y compatible, aunque el formato del audio podría no ser admitido. El dictado en directo es independiente y puede utilizar servicios del sistema o de terceros que, según la configuración, procesen la voz por Internet. La disponibilidad depende del sistema, el idioma y el dispositivo.

Al tomar o elegir una foto para digitalizar una nota, el OCR se ejecuta en el dispositivo. La fotografía original no se adjunta a la nota guardada. La aplicación intenta eliminar sus archivos temporales; el sistema operativo u otras aplicaciones pueden conservar copias propias. Solo se guarda el texto que decidas conservar.

Puedes seleccionar y eliminar varias notas de texto y audio. La eliminación local no borra copias exportadas o compartidas previamente.

## 5. Copias de seguridad y exportación

Todas las funciones son gratuitas, incluidas las copias manuales y automáticas, las restauraciones ilimitadas y la sincronización local. En Android, Pro solo quita los anuncios. En Windows, todas las herramientas son gratuitas, sin anuncios ni compras adicionales. Las copias portátiles v4 usan AES-256-GCM y scrypt; una clave aleatoria se protege con el PIN y el código de recuperación vigentes al crearla. Las nuevas copias automáticas usan esas credenciales y la carpeta local elegida; las antiguas requieren su credencial original. Cambiar el PIN no modifica archivos previos. Se intenta realizar copias con la app abierta o al retomarla, sin garantía cuando está cerrada. Los archivos .mymoney no incluyen audio; .myaudio y .myaudiopack son exportaciones separadas protegidas con la credencial correspondiente. Restaura los datos antes de importar audio. PDF, TXT y audio compartido directamente no se protegen automáticamente con el PIN. Tú controlas el destino y la eliminación. La copia del sistema Android sigue desactivada. Las copias no transfieren Pro. No hay copia en la nube del desarrollador.

## 6. Publicidad y consentimiento

En la versión gratuita, Google AdMob puede mostrar anuncios. Según el dispositivo, tus elecciones de consentimiento y las políticas de Google, los proveedores publicitarios pueden recoger o compartir dirección IP, identificadores del dispositivo o publicitarios, métricas de interacción con anuncios y diagnósticos para publicación, medición y prevención de fraude. La aplicación utiliza la plataforma de mensajes a los usuarios de Google (UMP) para actualizar las preferencias y mostrar mensajes de consentimiento cuando sean obligatorios en tu región. Antes de solicitar anuncios, comprueba si UMP lo permite. Cuando Google requiera una opción para revisar las decisiones, aparece **Preferencias de anuncios** en Configuración. Los banners se solicitan como publicidad no personalizada; aun así, pueden procesarse datos técnicos para publicación, medición, seguridad y prevención del fraude. Si no se dispone del permiso publicitario necesario, las funciones personales y financieras siguen disponibles.

Los usuarios de Paz Financiera Pro reconocido no ven anuncios de banner. El SDK de Google en Android aplica ajustes relacionados con publicidad y tratamiento por edad. Esto no impide el tratamiento independiente de Google Play ni la validación técnica de compras. Paz Financiera no envía el contenido de finanzas, notas o audios a servicios publicitarios.

Firebase Analytics, Crashlytics y Performance Monitoring son opciones independientes, desactivadas inicialmente. Si las autorizas, pueden transmitir eventos generales de uso, informes técnicos de errores y métricas de rendimiento a Google Firebase, de acuerdo con sus respectivas finalidades. Puedes retirar cada consentimiento sin perder el control de tus registros locales. Estos servicios no están diseñados para transmitir importes financieros, PIN, texto de notas, audios o copias de seguridad.

## 7. Compras Pro y prevención de fraude

Google Play procesa los pagos del producto permanente Paz Financiera Pro. La app no recibe el número completo de tu tarjeta. Para verificar o restaurar el acceso, envía por HTTPS al servidor de verificación de licencia en Google Cloud: identificador del producto, token de compra de Google Play, identificador aleatorio de solicitud y token temporal de Play Integrity.

El servidor comprueba titularidad, estado de compra y confirmación mediante Google Play Developer API. No recibe PIN, datos financieros, textos personales ni audios. Google Play, Play Integrity y Google Cloud pueden procesar independientemente señales técnicas de seguridad, dirección IP y registros de acceso para operación y prevención de fraude. La conservación de registros técnicos y las posibles transferencias internacionales dependen de los sistemas, ajustes y condiciones de esos proveedores. La verificación confirma licencias legítimas y ayuda a prevenir el fraude.

El acceso puede comprobarse de nuevo después de un cambio de dispositivo, reembolso o restauración. Play Integrity puede limitar compras en dispositivos no certificados o que no cumplan los requisitos de seguridad.

## 8. Notificaciones y permisos

Con tu autorización, la aplicación programa avisos locales que pueden mostrar títulos y fechas de cuentas, notas o tareas en notificaciones del dispositivo. Según la configuración del teléfono, algunos datos pueden mostrarse en la pantalla bloqueada. Puedes desactivarlos en Paz Financiera o en Android. La precisión depende de los permisos y de las restricciones de batería.

Los permisos de cámara, micrófono, notificaciones, biometría o selección puntual de archivos se solicitan cuando utilizas cada función. Al activar la copia automática, autorizas acceso persistente únicamente a la carpeta local elegida para guardar y verificar las copias; puedes revocar ese acceso desde Android o desactivar la función. Paz Financiera no explora otras carpetas ni fotografías sin autorización.

## Comunicados oficiales opcionales — Firebase Cloud Messaging

En las versiones compatibles de Android, Paz Financiera puede enviar avisos generales sobre actualizaciones, mantenimiento y novedades mediante Firebase Cloud Messaging (FCM) de Google. Esta función está desactivada inicialmente y solo se habilita cuando decides recibir comunicados desde el Centro de Notificaciones y concedes el permiso correspondiente de Android.

Con tu consentimiento, Firebase puede tratar un token técnico de registro, identificadores de instalación, el tema asociado al idioma seleccionado, dirección IP e información técnica del dispositivo y la entrega. Su finalidad es distribuir comunicados. La aplicación no incluye saldos, gastos, PIN, contenido de notas, grabaciones ni archivos de respaldo en los mensajes FCM. El desarrollador no mantiene una base propia de tokens de usuarios.

Los mensajes siguen el idioma elegido dentro de la aplicación, que puede ser distinto del idioma de Android. Al cambiar de idioma, se intenta cancelar la inscripción anterior antes de realizar la nueva. Sin conexión, los cambios o la cancelación pueden quedar pendientes hasta recuperar internet. La entrega no está garantizada; los avisos pueden mostrarse en la pantalla de bloqueo según la configuración del dispositivo.

Puedes desactivar estos comunicados en cualquier momento desde el Centro de Notificaciones. Son independientes de los recordatorios locales, Analytics, Crashlytics, Performance Monitoring y las preferencias de publicidad. Google trata los datos técnicos conforme a sus propias políticas. No se requiere la versión Pro.

[Firebase Privacy and Security](https://firebase.google.com/support/privacy) · [Google Privacy Policy](https://policies.google.com/privacy)

## 9. Cotizaciones y servicios externos

El menú puede consultar cotizaciones de referencia de la API Frankfurter. Solo se envían los códigos de moneda necesarios; no se transmiten saldos, importes de cuentas ni notas. El proveedor puede recibir datos técnicos de la conexión, como la dirección IP.

Los enlaces que abres voluntariamente (YouTube, política, tienda, soporte) y las actualizaciones dentro de Google Play están sujetos a las políticas independientes de sus proveedores. Los principales servicios externos son **Google (Google Play, Google Play Billing, Play Integrity, AdMob/UMP y Google Cloud)** y **Frankfurter**, según las funciones utilizadas. La aplicación no envía datos de movimientos financieros, notas o audios como parte de las consultas de divisas ni de los anuncios. Consulta también la [Política de Privacidad de Google](https://policies.google.com/privacy?hl=es).

## 10. Conservación y eliminación

Los registros locales se guardan hasta su eliminación, limpieza de datos o desinstalación. Borra categorías y perfiles en Configuración; elimina por separado exportaciones y copias recibidas por otros dispositivos. El desarrollador no mantiene cuentas ni servidor central de sincronización y no puede leer, recuperar o borrar bases locales a distancia. La retención técnica externa depende del proveedor y las obligaciones legales. Solicita acceso, corrección, eliminación y demás derechos aplicables, incluida LGPD, mediante el contacto de esta política. No envíes PIN ni datos financieros al soporte. Los sitios oficiales se alojan en GitHub Pages, que puede tratar datos técnicos de acceso como IP. Videos y enlaces externos, incluidos YouTube y tiendas, se rigen por las políticas de sus proveedores.

## 11. Niños y adolescentes

Paz Financiera no está dirigido específicamente a niños. Su uso debe respetar la clasificación por edad publicada en Google Play, con supervisión de adultos cuando corresponda. No ofrece servicios financieros regulados.

## 12. Derechos, modificaciones y contacto

Puedes consultar, modificar o eliminar tus registros locales en la aplicación. Según la legislación aplicable, incluida la LGPD brasileña, el RGPD europeo y las normas de privacidad de algunos estados de EE. UU., puedes solicitar información sobre el tratamiento de datos personales y ejercer derechos de acceso, rectificación, supresión, oposición o retirada del consentimiento cuando correspondan. Para solicitudes sobre datos técnicos controlados por el desarrollador, cuestiones de privacidad o tratamiento por terceros, utiliza el correo indicado abajo. Las preferencias publicitarias pueden revisarse también desde la aplicación, si están disponibles, y mediante los controles del proveedor. No podemos recuperar a distancia bases cifradas que permanecen solo en tu dispositivo.

Esta política puede cambiar cuando se modifiquen funciones, proveedores o requisitos legales. La fecha de la última actualización aparecerá en esta página.

## 13. Responsable y contacto

Responsable de la aplicación y contacto de privacidad: [moneyproapp@gmail.com](mailto:moneyproapp@gmail.com) (Anselmo Eller).

## 14. Bases jurídicas y tus derechos

El tratamiento local permite ofrecer las funciones que solicitas. Cuando corresponda, la verificación de compras responde a la prestación del servicio y a intereses legítimos de seguridad; los tratamientos publicitarios sujetos a consentimiento dependen de tus decisiones y de las leyes regionales. También pueden existir obligaciones legales.

Según la normativa aplicable, incluida la LGPD brasileña y el RGPD europeo cuando corresponda, puedes solicitar información, acceso, corrección, eliminación, portabilidad u oposición, o retirar el consentimiento. Sobre datos bajo control del desarrollador, escribe a moneyproapp@gmail.com. Gestionas directamente tus datos locales; para los de terceros, utiliza también sus canales.

[Política de privacidad](https://anselmoeller.github.io/mymoney-privacidade/es/) · [Microsoft Privacy Statement](https://privacy.microsoft.com/privacystatement)

## Descarga Paz Financeira en las tiendas oficiales

- [Android — Google Play](https://play.google.com/store/apps/details?id=com.anspro.mymoney.app)
- [Windows — Microsoft Store](https://apps.microsoft.com/detail/9N6FN4RZTFW4)

## 3.0.0 · Política de privacidad

Versión de referencia 3.0.0. Consulta la versión disponible en cada tienda.

En Android, el dictado de notas en directo utiliza el servicio de voz del sistema, que puede procesar la voz por internet según el proveedor y la configuración. En la versión 3.0.0, el Registro rápido prioriza el reconocimiento local; si no está disponible, el usuario puede elegir expresamente el servicio del sistema tras un aviso sobre el posible procesamiento en línea. La transcripción de archivos grabados compatibles sigue siendo local. En Windows, el reconocimiento integrado usa el motor local compatible. Depende del micrófono, permisos, idioma y modelos instalados. La transferencia de grabaciones por red local es independiente y opcional, solo si se activa. Las copias compatibles pueden guardar preferencias y progreso de exploración; no transfieren PIN, licencia ni credenciales de sincronización.
