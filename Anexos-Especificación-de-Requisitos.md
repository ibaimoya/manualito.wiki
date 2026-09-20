# Especificación de Requisitos

## Introducción

La especificación de requisitos permite definir qué debe hacer un sistema y las condiciones que debe cumplir. Además de delimitar el alcance del proyecto, sirve como referencia para comprobar que las funcionalidades previstas se han implementado.

En este proyecto, la especificación se organiza a partir de los **objetivos generales**, el **catálogo de requisitos**, los **casos de uso** y la **trazabilidad** entre estos elementos.

La especificación toma como referencia la norma **ISO/IEC/IEEE 29148:2018** [[80](https://www.iso.org/standard/72089.html)], que define los procesos y contenidos asociados a la ingeniería de requisitos. Los requisitos de calidad se organizan a partir del modelo de calidad de producto propuesto por **ISO/IEC 25010:2023** [[81](https://www.iso.org/standard/78176.html)]. Para hacer verificables estos requisitos, se utiliza el marco definido por **ISO/IEC 25030:2019** [[82](https://www.iso.org/standard/72116.html)]. Las tres normas en conjunto se han aplicado de forma adaptada al alcance académico y técnico del proyecto.

Como apoyo a la redacción, también se ha utilizado la lista de comprobación publicada por la NASA, que recoge criterios prácticos para que cada requisito sea claro, sencillo y verificable [[83](https://www.nasa.gov/reference/appendix-c-how-to-write-a-good-requirement/)].

## Objetivos generales

El proyecto persigue los siguientes objetivos generales:



- **OG-01**: Desarrollar una aplicación web que facilite el aprendizaje y la consulta de las reglas de juegos de mesa.
- **OG-02**: Procesar manuales en distintos formatos para extraer su contenido y poder utilizarlo dentro de la aplicación.
- **OG-03**: Generar explicaciones y responder preguntas sobre un juego a partir de la información contenida en sus manuales.
- **OG-04**: Almacenar de forma organizada la información de los juegos, los manuales y las conversaciones de cada usuario.
- **OG-05**: Garantizar la seguridad de la aplicación y proteger la información de los usuarios.



El recomendador de juegos queda fuera del alcance del proyecto para ajustar el desarrollo al tiempo disponible.

## Catálogo de requisitos

Los requisitos funcionales describen **operaciones**, **resultados** y **cambios de estado**, por otro lado, los no funcionales establecen **condiciones de calidad**.

Cada requisito está relacionado con los objetivos que ayuda a cumplir y con otros requisitos cuando el funcionamiento de uno afecta al otro. Estas relaciones permiten mantener una **trazabilidad** de los requisitos del proyecto [[83](https://www.nasa.gov/reference/appendix-c-how-to-write-a-good-requirement/)].

### Requisitos funcionales

A partir de los objetivos generales, se han extraído una serie de **requisitos funcionales** específicos que establecen cuál debe ser el comportamiento del sistema.

Para estructurarlos, se han definido cinco requisitos principales, de los que parte el resto:




<a name="tabla-req-rf-1"></a>

Tabla B.1. **RF-1**. Gestión de cuentas.

| RF-1 | Gestión de cuentas |
| --- | --- |
| Objetivo general | OG-04 y OG-05 |
| Requisitos hijos | RF-1.1, RF-1.2, RF-1.3, RF-1.4, RF-1.5, RF-1.6, RF-1.7, RF-1.8 y RF-1.9 |
| Descripción | El sistema debe permitir gestionar el ciclo de vida completo de una cuenta. |
| Prioridad | Alta |
| Relacionado con | RF-2, RF-3 y RF-4 |
| Verificación | Completar el ciclo de una cuenta, desde su registro hasta su eliminación, y comprobar durante el proceso las operaciones de acceso, verificación, recuperación, edición y consulta de información asociada. |







<a name="tabla-req-rf-2"></a>

Tabla B.2. **RF-2**. Gestión de juegos.

| RF-2 | Gestión de juegos |
| --- | --- |
| Objetivo general | OG-01 y OG-04 |
| Requisitos hijos | RF-2.1, RF-2.2, RF-2.3, RF-2.4, RF-2.5 y RF-2.6 |
| Descripción | El sistema debe permitir localizar y registrar juegos de mesa, consultar su información y organizar la actividad del usuario asociada a ellos. |
| Prioridad | Alta |
| Relacionado con | RF-1, RF-3 y RF-4 |
| Verificación | Buscar y registrar un juego, seguirlo y dejar de seguirlo, consultar su ficha y la biblioteca, y crear, actualizar y retirar una valoración. |







<a name="tabla-req-rf-3"></a>

Tabla B.3. **RF-3**. Procesamiento de manuales.

| RF-3 | Procesamiento de manuales |
| --- | --- |
| Objetivo general | OG-02 y OG-04 |
| Requisitos hijos | RF-3.1, RF-3.2, RF-3.3, RF-3.4, RF-3.5, RF-3.6, RF-3.7, RF-3.8, RF-3.9 y RF-3.10 |
| Descripción | El sistema debe permitir añadir, procesar, consultar y gestionar manuales asociados a juegos de mesa. |
| Prioridad | Alta |
| Relacionado con | RF-1, RF-2 y RF-4 |
| Verificación | Subir manuales de juegos de mesa y comprobar que las subidas inválidas o duplicadas se rechazan. Después, procesarlos, consultar su estado y contenido, corregir y reprocesar sus páginas y eliminarlos. |







<a name="tabla-req-rf-4"></a>

Tabla B.4. **RF-4**. Consulta de reglas.

| RF-4 | Consulta de reglas |
| --- | --- |
| Objetivo general | OG-03 y OG-04 |
| Requisitos hijos | RF-4.1, RF-4.2, RF-4.3, RF-4.4, RF-4.5, RF-4.6, RF-4.7 y RF-4.8 |
| Descripción | El sistema debe permitir obtener explicaciones y mantener conversaciones sobre las reglas de un juego de mesa utilizando el contenido de los manuales disponibles. |
| Prioridad | Alta |
| Relacionado con | RF-1, RF-2 y RF-3 |
| Verificación | Generar la explicación de un juego y mantener una conversación sobre sus reglas con un modelo *Large Language Model* (LLM). |







<a name="tabla-req-rf-5"></a>

Tabla B.5. **RF-5**. Gestión de preferencias.

| RF-5 | Gestión de preferencias |
| --- | --- |
| Objetivo general | OG-01 |
| Requisitos hijos | RF-5.1 y RF-5.2 |
| Descripción | El sistema debe permitir adaptar el idioma y la apariencia de la interfaz a las preferencias del usuario. |
| Prioridad | Baja |
| Relacionado con | Sin relación directa |
| Verificación | Cambiar el idioma y la apariencia de la interfaz, recargar la aplicación y comprobar que se conservan las preferencias seleccionadas. |




#### RF-1. Gestión de cuentas

La gestión de una cuenta cubre todo su ciclo, desde el registro hasta la eliminación, e incluye el acceso, la verificación, la recuperación y la edición de sus datos entre otros detalles.




<a name="tabla-req-rf-1-1"></a>

Tabla B.6. **RF-1.1**. Registrar una cuenta nueva.

| RF-1.1 | Registrar una cuenta nueva |
| --- | --- |
| Objetivo general | OG-04 y OG-05 |
| Requisito padre | RF-1 |
| Descripción | El sistema debe permitir crear una cuenta mediante un nombre de usuario, un correo electrónico y una contraseña. Tras completar el registro, la sesión debe quedar iniciada. |
| Prioridad | Alta |
| Relacionado con | RF-1.2 y RF-1.4 |
| Verificación | Completar un registro con datos válidos y comprobar que se crea la cuenta y se inicia la sesión. |







<a name="tabla-req-rf-1-2"></a>

Tabla B.7. **RF-1.2**. Iniciar sesión.

| RF-1.2 | Iniciar sesión |
| --- | --- |
| Objetivo general | OG-04 y OG-05 |
| Requisito padre | RF-1 |
| Descripción | El sistema debe permitir iniciar sesión utilizando el correo electrónico, o bien, el nombre de usuario junto con la contraseña. |
| Prioridad | Alta |
| Relacionado con | RF-1.1, RF-1.3, RF-1.5, RF-1.6, RF-1.7 y RF-1.8 |
| Verificación | Acceder a una misma cuenta mediante ambos identificadores y rechazar unas credenciales que no sean válidas. |







<a name="tabla-req-rf-1-3"></a>

Tabla B.8. **RF-1.3**. Cerrar sesión.

| RF-1.3 | Cerrar sesión |
| --- | --- |
| Objetivo general | OG-04 y OG-05 |
| Requisito padre | RF-1 |
| Descripción | El sistema debe permitir cerrar la sesión y, una vez cerrada, no debe poder utilizarse de nuevo sin autenticarse. |
| Prioridad | Alta |
| Relacionado con | RF-1.2 |
| Verificación | Cerrar una sesión activa y comprobar que no puede volver a utilizarse para acceder a una ruta protegida. |







<a name="tabla-req-rf-1-4"></a>

Tabla B.9. **RF-1.4**. Verificar el correo electrónico.

| RF-1.4 | Verificar el correo electrónico |
| --- | --- |
| Objetivo general | OG-04 y OG-05 |
| Requisito padre | RF-1 |
| Descripción | El sistema debe permitir verificar el correo mediante un enlace de un solo uso y solicitar un nuevo enlace cuando sea necesario. La falta de verificación no debe impedir el acceso al resto de la aplicación. |
| Prioridad | Alta |
| Relacionado con | RF-1.1 y RF-1.6 |
| Verificación | Verificar una cuenta, rechazar la reutilización del enlace y comprobar que una cuenta pendiente de verificación puede seguir utilizando la aplicación. |







<a name="tabla-req-rf-1-5"></a>

Tabla B.10. **RF-1.5**. Restablecer la contraseña.

| RF-1.5 | Restablecer la contraseña |
| --- | --- |
| Objetivo general | OG-04 y OG-05 |
| Requisito padre | RF-1 |
| Descripción | El sistema debe permitir restablecer la contraseña mediante un enlace de un solo uso enviado por correo electrónico. Al completar el proceso, debe revocar las sesiones que continuasen activas. |
| Prioridad | Alta |
| Relacionado con | RF-1.2 y RF-1.6 |
| Verificación | Restablecer la contraseña, comprobar que el enlace no puede reutilizarse y que las sesiones anteriores dejan de ser válidas. |







<a name="tabla-req-rf-1-6"></a>

Tabla B.11. **RF-1.6**. Editar el perfil.

| RF-1.6 | Editar el perfil |
| --- | --- |
| Objetivo general | OG-04 |
| Requisito padre | RF-1 |
| Descripción | El sistema debe permitir actualizar de forma independiente el nombre de usuario, el correo electrónico y la imagen de perfil. Un cambio de correo debe dejar pendiente su verificación y generar un nuevo enlace. |
| Prioridad | Media |
| Relacionado con | RF-1.2, RF-1.4 y RF-1.5 |
| Verificación | Modificar por separado cada dato del perfil y comprobar el estado de verificación después de cambiar el correo electrónico. |







<a name="tabla-req-rf-1-7"></a>

Tabla B.12. **RF-1.7**. Cambiar la contraseña.

| RF-1.7 | Cambiar la contraseña |
| --- | --- |
| Objetivo general | OG-04 y OG-05 |
| Requisito padre | RF-1 |
| Descripción | El sistema debe permitir cambiar la contraseña después de comprobar la actual y validar la nueva. La sesión utilizada para realizar el cambio debe ser la única que sigue activa tras el cambio. |
| Prioridad | Alta |
| Relacionado con | RF-1.2 |
| Verificación | Cambiar la contraseña desde una sesión con otras sesiones abiertas y comprobar que solo permanece activa la cuenta desde la que se ha hecho el cambio. |







<a name="tabla-req-rf-1-8"></a>

Tabla B.13. **RF-1.8**. Eliminar una cuenta.

| RF-1.8 | Eliminar una cuenta |
| --- | --- |
| Objetivo general | OG-04 y OG-05 |
| Requisito padre | RF-1 |
| Descripción | El sistema debe permitir eliminar una cuenta tras realizar una confirmación explícita. Una vez eliminada, se deben revocar sus sesiones y hacer inaccesibles la cuenta, los manuales, las conversaciones y las valoraciones asociadas. |
| Prioridad | Alta |
| Relacionado con | RF-1.2, RF-2.6, RF-3.9 y RF-4.2 |
| Verificación | Eliminar una cuenta con información asociada y comprobar que deja de ser accesible, que sus sesiones se cierran y que se hace la limpieza de sus recursos. |







<a name="tabla-req-rf-1-9"></a>

Tabla B.14. **RF-1.9**. Consultar las estadísticas de actividad.

| RF-1.9 | Consultar las estadísticas de actividad |
| --- | --- |
| Objetivo general | OG-04 |
| Requisito padre | RF-1 |
| Descripción | El sistema debe mostrar al usuario el número de juegos en los que ha tenido actividad, los manuales que ha subido y las conversaciones que ha creado. |
| Prioridad | Media |
| Relacionado con | RF-2.6, RF-3.1, RF-3.9 y RF-4.2 |
| Verificación | Generar actividad de todo tipo y comprobar que los valores mostrados coinciden con la información almacenada. |




#### RF-2. Gestión de juegos

Los juegos pueden buscarse en el catálogo o añadirse manualmente. Una vez registrados, pueden seguirse, valorarse y consultarse desde la biblioteca personal.




<a name="tabla-req-rf-2-1"></a>

Tabla B.15. **RF-2.1**. Buscar juegos.

| RF-2.1 | Buscar juegos |
| --- | --- |
| Objetivo general | OG-01 |
| Requisito padre | RF-2 |
| Descripción | El sistema debe permitir buscar juegos por nombre. |
| Prioridad | Alta |
| Relacionado con | RF-2.2 y RF-3.1 |
| Verificación | Buscar primero un juego que ya haya tenido actividad y otro que no para comprobar que ambos se muestran. |







<a name="tabla-req-rf-2-2"></a>

Tabla B.16. **RF-2.2**. Añadir un juego manualmente.

| RF-2.2 | Añadir un juego manualmente |
| --- | --- |
| Objetivo general | OG-04 |
| Requisito padre | RF-2 |
| Descripción | El sistema debe permitir añadir mediante su nombre un juego que no aparezca entre los resultados de búsqueda. |
| Prioridad | Media |
| Relacionado con | RF-2.1 y RF-3.1 |
| Verificación | Buscar un juego que no esté disponible, añadirlo manualmente y comprobar que puede seleccionarse para subir un manual. |







<a name="tabla-req-rf-2-3"></a>

Tabla B.17. **RF-2.3**. Permitir seguir juegos.

| RF-2.3 | Permitir seguir juegos |
| --- | --- |
| Objetivo general | OG-04 |
| Requisito padre | RF-2 |
| Descripción | El sistema debe registrar los juegos seguidos de un usuario **RF-2.3.1. Seguir o dejar de seguir un juego**: El usuario debe poder seguir y dejar de seguir un juego. **RF-2.3.2. Seguir juegos automáticamente**: La primera actividad sobre un juego debe seguirlo automáticamente cuando no exista una decisión explícita anterior. |
| Prioridad | Media |
| Relacionado con | RF-2.4, RF-2.5, RF-2.6, RF-3.1 y RF-4.3 |
| Verificación | Seguir y dejar de seguir un juego de forma explícita. Después, generar una primera actividad con y sin una decisión anterior y comprobar el resultado. |







<a name="tabla-req-rf-2-4"></a>

Tabla B.18. **RF-2.4**. Consultar la biblioteca personal.

| RF-2.4 | Consultar la biblioteca personal |
| --- | --- |
| Objetivo general | OG-04 |
| Requisito padre | RF-2 |
| Descripción | El sistema debe recoger la actividad del usuario relacionada con juegos y manuales. **RF-2.4.1. Juegos seguidos**: Debe listar los juegos a los que sigue el usuario. **RF-2.4.2. Manuales propios**: Debe listar los manuales del usuario subidos por el usuario y permitir filtrarlos dentro de la biblioteca. |
| Prioridad | Media |
| Relacionado con | RF-2.3, RF-3.1 y RF-3.9 |
| Verificación | Seguir varios juegos y subir varios manuales. Después, comprobar el orden de los juegos y el filtrado de los manuales. |







<a name="tabla-req-rf-2-5"></a>

Tabla B.19. **RF-2.5**. Consultar el perfil de un juego.

| RF-2.5 | Consultar el perfil de un juego |
| --- | --- |
| Objetivo general | OG-01 |
| Requisito padre | RF-2 |
| Descripción | El sistema debe mostrar los datos del juego, los manuales accesibles, la valoración propia y el número de conversaciones del usuario, e indicar si sigue el juego. |
| Prioridad | Alta |
| Relacionado con | RF-2.3, RF-2.6, RF-3.1, RF-3.4, RF-3.9 y RF-4.2 |
| Verificación | Consultar un juego con información de cada tipo y comprobar que la ficha solo incluye los manuales accesibles para la cuenta autenticada. |







<a name="tabla-req-rf-2-6"></a>

Tabla B.20. **RF-2.6**. Valorar un juego.

| RF-2.6 | Valorar un juego |
| --- | --- |
| Objetivo general | OG-04 |
| Requisito padre | RF-2 |
| Descripción | El sistema debe permitir registrar y actualizar una puntuación de entre uno y cinco a un juego, acompañarla de una nota opcional y permitir borrar valoraciones previas. |
| Prioridad | Media |
| Relacionado con | RF-1.8, RF-1.9, RF-2.3 y RF-2.5 |
| Verificación | Crear, modificar y borrar una valoración. |




#### RF-3. Procesamiento de manuales

Los manuales se validan al subirlos y se procesan antes de poder ser consultados. También pueden corregirse manualmente errores, reprocesarse y eliminarse.




<a name="tabla-req-rf-3-1"></a>

Tabla B.21. **RF-3.1**. Subir un manual.

| RF-3.1 | Subir un manual |
| --- | --- |
| Objetivo general | OG-02 |
| Requisito padre | RF-3 |
| Descripción | El sistema debe permitir subir un manual asociado a un juego mediante imágenes o un documento en formato PDF, y elegir si será privado o compartido con la comunidad. Si se comparte, debe permitir elegir si se muestra el nombre del usuario, de acuerdo con RF-3.10. Antes de enviar varias imágenes, el usuario debe poder revisarlas, ordenarlas y retirar las que no sean útiles. |
| Prioridad | Media |
| Relacionado con | RF-1.9, RF-2.1, RF-2.2, RF-2.3, RF-2.4, RF-2.5, RF-3.2, RF-3.3, RF-3.4, RF-3.6.1, RF-3.8, RF-3.9 y RF-3.10 |
| Verificación | Subir un manual de cada tipo y comprobar que se conserva el orden de las páginas, la visibilidad y la opción elegida para mostrar el nombre. |







<a name="tabla-req-rf-3-2"></a>

Tabla B.22. **RF-3.2**. Validar la subida de un manual.

| RF-3.2 | Validar la subida de un manual |
| --- | --- |
| Objetivo general | OG-02 |
| Requisito padre | RF-3 |
| Descripción | El sistema debe comprobar en el servidor que los formatos admitidos, el tamaño de cada archivo y del conjunto de la petición, y el número máximo de páginas están dentro de los valores esperados. |
| Prioridad | Media |
| Relacionado con | RF-3.1 y RF-3.4 |
| Verificación | Subir manuales con valores correctos y otros que superen cada límite, comprobando que estos últimas se rechazan antes de iniciar el procesamiento. |







<a name="tabla-req-rf-3-3"></a>

Tabla B.23. **RF-3.3**. Detectar manuales duplicados.

| RF-3.3 | Detectar manuales duplicados |
| --- | --- |
| Objetivo general | OG-02 y OG-04 |
| Requisito padre | RF-3 |
| Descripción | El sistema debe rechazar un manual que ya está activo y lo ha subido el mismo usuario. |
| Prioridad | Media |
| Relacionado con | RF-3.1 y RF-3.9 |
| Verificación | Subir un manual dos veces como el mismo usuario y juego y comprobar que el segundo se rechaza. |







<a name="tabla-req-rf-3-4"></a>

Tabla B.24. **RF-3.4**. Procesar un manual.

| RF-3.4 | Procesar un manual |
| --- | --- |
| Objetivo general | OG-02 |
| Requisito padre | RF-3 |
| Descripción | El sistema debe procesar y extraer el contenido de cada manual en segundo plano para dejarlo preparado para las consultas al LLM. **RF-3.4.1. Preprocesar las imágenes**: Cuando sea necesario reconocer texto mediante *Optical Character Recognition* (OCR), debe aplicar a las imágenes las técnicas de preprocesado adecuadas según el motor utilizado. **RF-3.4.2. Extraer el texto**: Debe utilizar el texto del documento cuando sea aprovechable. En caso contrario, debe extraerlo de las imágenes preprocesadas mediante OCR. **RF-3.4.3. Posprocesar el texto**: Tras la extracción de texto, debe aplicar las distintas técnicas de postprocesado para mejorar el material. **RF-3.4.4. Indexar el contenido**: Debe dividir el texto resultante en fragmentos e indexarlos en una base de datos vectorial [[84](https://learn.microsoft.com/en-us/azure/cosmos-db/vector-database)] para recuperarlos durante las consultas. **RF-3.4.5. Reutilizar páginas ya procesadas**: Debe reutilizar el resultado de una página idéntica ya procesada, sin repetir su extracción ni su posprocesado. |
| Prioridad | Media |
| Relacionado con | RF-2.5, RF-3.1, RF-3.2, RF-3.5, RF-3.6, RF-3.7, RF-3.8, RF-3.9, RF-4.1 y RF-4.3 |
| Verificación | Procesar un documento con texto, una imagen que requiera reconocimiento y una página repetida. Después, comprobar el texto obtenido y su indexación. |







<a name="tabla-req-rf-3-5"></a>

Tabla B.25. **RF-3.5**. Consultar el estado del procesamiento.

| RF-3.5 | Consultar el estado del procesamiento |
| --- | --- |
| Objetivo general | OG-02 |
| Requisito padre | RF-3 |
| Descripción | El sistema debe permitir al usuario propietario consultar el estado guardado del manual y de cada una de sus páginas. |
| Prioridad | Media |
| Relacionado con | RF-3.4 |
| Verificación | Iniciar un procesamiento y comprobar sus diferentes transiciones de estado tanto para el manual como para sus páginas. |







<a name="tabla-req-rf-3-6"></a>

Tabla B.26. **RF-3.6**. Consultar un manual.

| RF-3.6 | Consultar un manual |
| --- | --- |
| Objetivo general | OG-02 y OG-04 |
| Requisito padre | RF-3 |
| Descripción | El sistema debe permitir consultar por páginas el contenido de un manual propio o compartido que esté activo. En los manuales ajenos, la consulta debe limitarse a la lectura. **RF-3.6.1. Navegar por las páginas**: Debe mostrar el texto extraído o editado y, cuando esté disponible, la imagen subida o generada de cada página. **RF-3.6.2. Buscar en el manual**: Debe buscar texto dentro del manual y permitir desplazarse entre las coincidencias. **RF-3.6.3. Permitir obtener información sobre el procesamiento**: Debe mostrar al propietario la información disponible sobre el origen y la confianza del texto, así como la reutilización de páginas. |
| Prioridad | Alta |
| Relacionado con | RF-3.1, RF-3.4, RF-3.7, RF-3.9 y RF-4.6 |
| Verificación | Consultar un manual con varias páginas, buscar un fragmento de texto presente y comprobar la navegación, el texto, la imagen disponible y la información técnica de cada página. |







<a name="tabla-req-rf-3-7"></a>

Tabla B.27. **RF-3.7**. Corregir el texto de una página manualmente.

| RF-3.7 | Corregir el texto de una página manualmente |
| --- | --- |
| Objetivo general | OG-02 |
| Requisito padre | RF-3 |
| Descripción | El sistema debe permitir corregir el texto de una página cuando el manual sea propio, privado y no se esté procesando. Tras guardar el cambio, debe encolar la actualización del contenido indexado. |
| Prioridad | Alta |
| Relacionado con | RF-3.4.4, RF-3.6.1, RF-4.1 y RF-4.3 |
| Verificación | Editar una página que cumpla las condiciones y comprobar que se reindexa correctamente. |







<a name="tabla-req-rf-3-8"></a>

Tabla B.28. **RF-3.8**. Reprocesar un manual.

| RF-3.8 | Reprocesar un manual |
| --- | --- |
| Objetivo general | OG-02 |
| Requisito padre | RF-3 |
| Descripción | El sistema debe permitir repetir el procesamiento a partir de las fuentes que ya se encuentran almacenadas. **RF-3.8.1. Reprocesar el manual completo**: Debe volver a procesar todas sus páginas. **RF-3.8.2. Reprocesar una página**: Debe procesar únicamente la página seleccionada. |
| Prioridad | Media |
| Relacionado con | RF-3.1, RF-3.4, RF-3.9, RF-4.1 y RF-4.3 |
| Verificación | Reprocesar primero una página y después el manual completo, comprobando las páginas afectadas subirlas de nuevo. |







<a name="tabla-req-rf-3-9"></a>

Tabla B.29. **RF-3.9**. Eliminar un manual.

| RF-3.9 | Eliminar un manual |
| --- | --- |
| Objetivo general | OG-04 |
| Requisito padre | RF-3 |
| Descripción | El sistema debe permitir aplicar un borrado lógico a un manual propio y retirar sus páginas del acceso del usuario. Después debe encolar la limpieza de los ficheros y del contenido indexado asociado. |
| Prioridad | Alta |
| Relacionado con | RF-1.8, RF-1.9, RF-2.4, RF-2.5, RF-3.1, RF-3.3, RF-3.4.4, RF-3.6, RF-3.8, RF-4.1, RF-4.3, RF-4.6 y RF-4.8 |
| Verificación | Eliminar un manual procesado y comprobar que deja de ser accesible y que se solicita la limpieza de sus recursos derivados. |







<a name="tabla-req-rf-3-10"></a>

Tabla B.30. **RF-3.10**. Mostrar u ocultar el nombre al compartir un manual.

| RF-3.10 | Mostrar u ocultar el nombre al compartir un manual |
| --- | --- |
| Objetivo general | OG-04 y OG-05 |
| Requisito padre | RF-3 |
| Descripción | El sistema debe permitir al propietario elegir si su nombre aparece junto a un manual compartido y en las fuentes de las respuestas que lo utilizan. La opción por defecto debe ocultarlo y debe poder cambiarse después de la subida, también para las fuentes de respuestas anteriores. Esta elección no debe modificar la visibilidad del manual ni sus permisos. |
| Prioridad | Media |
| Relacionado con | RF-3.1, RF-3.6 y RF-4.6 |
| Verificación | Subir un manual compartido sin mostrar el nombre y comprobar su presentación desde otra cuenta. Activar y desactivar la opción, verificando el cambio en el manual y en una respuesta anterior. Rechazar el cambio desde una cuenta ajena y mantener oculto el nombre en los manuales privados. |




#### RF-4. Consulta de reglas

Las explicaciones y respuestas del modelo LLM se generan a partir de los manuales disponibles. Las conversaciones conservan el historial y las fuentes utilizadas.




<a name="tabla-req-rf-4-1"></a>

Tabla B.31. **RF-4.1**. Consultar la explicación de un juego.

| RF-4.1 | Consultar la explicación de un juego |
| --- | --- |
| Objetivo general | OG-03 |
| Requisito padre | RF-4 |
| Descripción | El sistema debe generar en segundo plano una explicación general a partir de los manuales accesibles y conservarla mientras sus fuentes no cambien. |
| Prioridad | Alta |
| Relacionado con | RF-3.4.4, RF-3.7, RF-3.8 y RF-3.9 |
| Verificación | Solicitar una explicación inexistente, comprobar su generación y reutilizarla en una consulta posterior. Después, modificar las fuentes y comprobar que se genera una nueva versión. |







<a name="tabla-req-rf-4-2"></a>

Tabla B.32. **RF-4.2**. Gestionar conversaciones.

| RF-4.2 | Gestionar conversaciones |
| --- | --- |
| Objetivo general | OG-03 y OG-04 |
| Requisito padre | RF-4 |
| Descripción | El sistema debe permitir crear conversaciones persistentes con el modelo LLM asociadas a cada juego. **RF-4.2.1. Crear y listar**: Debe permitir crear una conversación y listar las conversaciones propias del juego. **RF-4.2.2. Consultar el historial**: Debe conservar y mostrar los mensajes de una conversación. **RF-4.2.3. Renombrar**: Debe permitir modificar el título de una conversación propia. **RF-4.2.4. Eliminar**: Debe permitir eliminar una conversación propia. |
| Prioridad | Alta |
| Relacionado con | RF-1.8, RF-1.9, RF-2.5, RF-4.3, RF-4.4, RF-4.7 y RF-4.8 |
| Verificación | Crear una conversación, mandar mensajes, consultar su historial, renombrarla y eliminarla. |







<a name="tabla-req-rf-4-3"></a>

Tabla B.33. **RF-4.3**. Generar una respuesta.

| RF-4.3 | Generar una respuesta |
| --- | --- |
| Objetivo general | OG-03 |
| Requisito padre | RF-4 |
| Descripción | El sistema debe generar en segundo plano las respuestas a los mensajes de una conversación y mostrar si se encuentran pendientes, completadas o fallidas. |
| Prioridad | Alta |
| Relacionado con | RF-2.3, RF-3.4.4, RF-3.7, RF-3.8, RF-3.9, RF-4.2, RF-4.4, RF-4.5, RF-4.6, RF-4.7 y RF-4.8 |
| Verificación | Enviar una pregunta y comprobar que termina con una respuesta o con un error explícito, sin permanecer indefinidamente en estado pendiente. |







<a name="tabla-req-rf-4-4"></a>

Tabla B.34. **RF-4.4**. Nombrar una conversación.

| RF-4.4 | Nombrar una conversación |
| --- | --- |
| Objetivo general | OG-03 |
| Requisito padre | RF-4 |
| Descripción | El sistema debe asignar automáticamente un título a partir del primer mensaje de una conversación. |
| Prioridad | Alta |
| Relacionado con | RF-4.2.3 y RF-4.3 |
| Verificación | Crear una conversación, enviar su primer mensaje y comprobar que el título inicial se sustituye por uno generado a partir de dicho mensaje. |







<a name="tabla-req-rf-4-5"></a>

Tabla B.35. **RF-4.5**. Seleccionar el idioma de la respuesta.

| RF-4.5 | Seleccionar el idioma de la respuesta |
| --- | --- |
| Objetivo general | OG-03 |
| Requisito padre | RF-4 |
| Descripción | El sistema debe responder a los mensajes de una conversación en español o en inglés según el idioma detectado en el turno. |
| Prioridad | Alta |
| Relacionado con | RF-4.3 |
| Verificación | Enviar preguntas equivalentes en ambos idiomas y comprobar el idioma de las respuestas generadas. |







<a name="tabla-req-rf-4-6"></a>

Tabla B.36. **RF-4.6**. Consultar las fuentes de una respuesta.

| RF-4.6 | Consultar las fuentes de una respuesta |
| --- | --- |
| Objetivo general | OG-03 |
| Requisito padre | RF-4 |
| Descripción | El sistema debe indicar las páginas y el manual en el que se han basado las respuestas dadas a una pregunta. Cuando el manual continúe disponible y el usuario tenga permiso para leerlo, debe permitir abrir directamente la página citada. El nombre de quien lo subió debe mostrarse según la elección recogida en RF-3.10. |
| Prioridad | Alta |
| Relacionado con | RF-3.6.1, RF-3.9, RF-3.10 y RF-4.3 |
| Verificación | Generar una respuesta con fuentes procedentes de varias páginas y manuales, y comprobar que cada referencia se muestra una sola vez y abre la página correcta cuando se dispone de acceso. |







<a name="tabla-req-rf-4-7"></a>

Tabla B.37. **RF-4.7**. Reutilizar contexto de una conversación.

| RF-4.7 | Reutilizar contexto de una conversación |
| --- | --- |
| Objetivo general | OG-03 |
| Requisito padre | RF-4 |
| Descripción | El sistema debe proveer del contexto de la conversación al LLM tras recibir un nuevo mensaje. |
| Prioridad | Alta |
| Relacionado con | RF-4.2.2 y RF-4.3 |
| Verificación | Realizar una pregunta en una conversación previamente iniciada que omita parte del contexto y comprobar que se interpreta utilizando los mensajes anteriores. |







<a name="tabla-req-rf-4-8"></a>

Tabla B.38. **RF-4.8**. Conservar conversaciones sin fuentes disponibles.

| RF-4.8 | Conservar conversaciones sin fuentes disponibles |
| --- | --- |
| Objetivo general | OG-03 y OG-04 |
| Requisito padre | RF-4 |
| Descripción | El sistema debe mantener accesible el historial de una conversación aunque las fuentes que se hayan usado se retiren. En ese caso, no debe admitir nuevos mensajes. |
| Prioridad | Alta |
| Relacionado con | RF-3.9, RF-4.2.2 y RF-4.3 |
| Verificación | Eliminar los manuales vinculados a una conversación existente y comprobar que su historial continúa visible en modo de solo lectura. |




#### RF-5. Gestión de preferencias

Las preferencias de *Manualito* permiten elegir entre español e inglés y cambiar la apariencia de la interfaz.




<a name="tabla-req-rf-5-1"></a>

Tabla B.39. **RF-5.1**. Seleccionar el idioma de la interfaz.

| RF-5.1 | Seleccionar el idioma de la interfaz |
| --- | --- |
| Objetivo general | OG-01 |
| Requisito padre | RF-5 |
| Descripción | El sistema debe ofrecer la interfaz en español e inglés y permitir cambiar el idioma desde todas las partes de la aplicación. La selección debe conservarse en el dispositivo. |
| Prioridad | Media |
| Relacionado con | Sin relación directa |
| Verificación | Cambiar el idioma antes y después de iniciar sesión, recargar la aplicación y comprobar que la interfaz mantiene la selección. |







<a name="tabla-req-rf-5-2"></a>

Tabla B.40. **RF-5.2**. Configurar la apariencia.

| RF-5.2 | Configurar la apariencia |
| --- | --- |
| Objetivo general | OG-01 |
| Requisito padre | RF-5 |
| Descripción | El sistema debe permitir elegir entre un tema claro, oscuro o automático y permitir personalizar la apariencia de la aplicación. La configuración debe conservarse en el dispositivo. |
| Prioridad | Media |
| Relacionado con | Sin relación directa |
| Verificación | Cambiar el tema y el acento, recargar la aplicación y comprobar que ambos valores se mantienen. |




### Requisitos no funcionales

Se recogen diez **requisitos no funcionales** generales. Para cada uno se indica su alcance y las funciones relacionadas. Pese a no tener un campo «Verificación», ya que en la mayoría de ellos no hay una metodología objetiva para comprobar que están implementados de una forma correcta, todos ellos deben ser tenidos en cuenta durante la fase de *Quality Assurance* (QA).




<a name="tabla-req-rnf-1"></a>

Tabla B.41. **RNF-1**. Usabilidad y accesibilidad.

| RNF-1 | Usabilidad y accesibilidad |
| --- | --- |
| Objetivo general | OG-01 |
| Alcance | Interfaz de usuario |
| Descripción | La interfaz debe adaptarse a móvil y escritorio y cumplir el nivel AA de las *Web Content Accessibility Guidelines* (WCAG) 2.2 [[85](https://www.w3.org/TR/2024/REC-WCAG22-20241212/)], incluyendo el uso con teclado, el foco visible y la identificación de controles. Los mensajes de error deben explicar el problema y cómo continuar. |
| Prioridad | Alta |
| Relacionado con | RF-1, RF-2, RF-3, RF-4 y RF-5 |







<a name="tabla-req-rnf-2"></a>

Tabla B.42. **RNF-2**. Compatibilidad e internacionalización.

| RNF-2 | Compatibilidad e internacionalización |
| --- | --- |
| Objetivo general | OG-01 |
| Alcance | Interfaz web |
| Descripción | Las funciones deben conservar su comportamiento en los navegadores admitidos. Los textos y mensajes de la interfaz deben estar disponibles de forma coherente en español e inglés. |
| Prioridad | Media |
| Relacionado con | RF-1, RF-2, RF-3, RF-4 y RF-5 |







<a name="tabla-req-rnf-3"></a>

Tabla B.43. **RNF-3**. Rendimiento y consumo de recursos.

| RNF-3 | Rendimiento y consumo de recursos |
| --- | --- |
| Objetivo general | OG-01, OG-02 y OG-03 |
| Alcance | Toda la aplicación |
| Descripción | Los tiempos de respuesta y el consumo de recursos deben mantenerse dentro de los límites definidos para la carga prevista. Las operaciones más costosas no deben bloquear el uso de otras funciones. |
| Prioridad | Alta |
| Relacionado con | RF-1, RF-2, RF-3, RF-4 y RF-5 |







<a name="tabla-req-rnf-4"></a>

Tabla B.44. **RNF-4**. Fiabilidad y recuperación.

| RNF-4 | Fiabilidad y recuperación |
| --- | --- |
| Objetivo general | OG-02, OG-03 y OG-04 |
| Alcance | Datos persistentes y tareas |
| Descripción | Los fallos de una tarea deben quedar registrados sin interrumpir trabajos independientes ni detener toda la aplicación. Las tareas deben ser idempotentes, de modo que puedan reintentarse sin generar duplicados ni aplicar varias veces los mismos cambios. |
| Prioridad | Alta |
| Relacionado con | RF-1, RF-2, RF-3 y RF-4 |







<a name="tabla-req-rnf-5"></a>

Tabla B.45. **RNF-5**. Seguridad.

| RNF-5 | Seguridad |
| --- | --- |
| Objetivo general | OG-05 |
| Alcance | Toda la aplicación |
| Descripción | La aplicación debe proteger las cuentas y los datos frente a accesos y modificaciones sin permiso. Los datos deben estar protegidos tanto al guardarlos como al enviarlos. Esto incluye la protección de las sesiones de usuario [[12](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)] y la prevención de ataques de *Cross-Site Request Forgery* (CSRF) en las peticiones que modifican datos [[13](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)]. |
| Prioridad | Alta |
| Relacionado con | RF-1, RF-2, RF-3 y RF-4 |







<a name="tabla-req-rnf-6"></a>

Tabla B.46. **RNF-6**. Privacidad y tratamiento de datos.

| RNF-6 | Privacidad y tratamiento de datos |
| --- | --- |
| Objetivo general | OG-04 y OG-05 |
| Alcance | Cuentas, manuales y conversaciones |
| Descripción | El uso de los datos personales debe limitarse al mínimo necesario para el uso del sistema. |
| Prioridad | Alta |
| Relacionado con | RF-1, RF-3 y RF-4 |







<a name="tabla-req-rnf-7"></a>

Tabla B.47. **RNF-7**. Calidad del procesamiento y las respuestas.

| RNF-7 | Calidad del procesamiento y las respuestas |
| --- | --- |
| Objetivo general | OG-02 y OG-03 |
| Alcance | Texto y respuestas generados |
| Descripción | El texto extraído y corregido debe conservar las reglas del manual. Por otro lado, se deben aplicar las medidas necesarias para evitar, en la medida de lo posible, las alucinaciones del modelo LLM [[86](https://openai.com/index/why-language-models-hallucinate/)]. |
| Prioridad | Alta |
| Relacionado con | RF-3.4, RF-4.1, RF-4.3, RF-4.5 y RF-4.6 |







<a name="tabla-req-rnf-8"></a>

Tabla B.48. **RNF-8**. Mantenibilidad y pruebas.

| RNF-8 | Mantenibilidad y pruebas |
| --- | --- |
| Objetivo general | OG-01 |
| Alcance | Código y proceso de integración |
| Descripción | El código debe separar responsabilidades y disponer de pruebas de los comportamientos principales y sus errores. Las comprobaciones del código y las dependencias deben formar parte de la integración. La configuración y el mantenimiento deben estar documentados. |
| Prioridad | Media |
| Relacionado con | RF-1, RF-2, RF-3, RF-4 y RF-5 |







<a name="tabla-req-rnf-9"></a>

Tabla B.49. **RNF-9**. Portabilidad y reproducibilidad.

| RNF-9 | Portabilidad y reproducibilidad |
| --- | --- |
| Objetivo general | OG-01 |
| Alcance | Despliegue y ejecución de la aplicación |
| Descripción | La aplicación debe poder desplegarse y ejecutarse en los entornos admitidos mediante un procedimiento documentado. |
| Prioridad | Baja |
| Relacionado con | RF-1, RF-2, RF-3, RF-4 y RF-5 |







<a name="tabla-req-rnf-10"></a>

Tabla B.50. **RNF-10**. Observabilidad.

| RNF-10 | Observabilidad |
| --- | --- |
| Objetivo general | OG-01, OG-02 y OG-03 |
| Alcance | Supervisión y diagnóstico |
| Descripción | La aplicación debe proporcionar información sobre el estado de sus servicios y la ejecución de las tareas para facilitar la detección y el diagnóstico de fallos. Los registros de error deben indicar cuándo se produjo el fallo, en qué componente y durante qué operación o tarea. |
| Prioridad | Media |
| Relacionado con | RF-1, RF-2, RF-3, RF-4, RNF-5 y RNF-6 |




## Casos de uso

Los casos de uso describen las situaciones en las que un usuario interactúa con *Manualito* y la respuesta que debe ofrecer el sistema. Cada uno concreta el objetivo de la interacción, sus condiciones y el resultado esperado, y muestra la relación con los requisitos que desarrolla.

### Actores y representación

En la aplicación intervienen tres actores:

- **Usuario**. Utiliza las funciones de la aplicación. La necesidad de tener una cuenta o una sesión iniciada se indica en cada caso.
- **Servicio de correo**. Envía los enlaces para verificar la cuenta y restablecer la contraseña.
- **Catálogo externo de juegos**. Proporciona información para completar las búsquedas de juegos.



La figura cu:general recoge los casos agrupados por función. El diagrama general de la figura cu:global muestra las relaciones entre ellos con el **lenguaje unificado de modelado** (UML, del inglés *Unified Modeling Language*) [[87](https://www.omg.org/spec/UML/2.5.1/PDF)].

Las conexiones con los actores se dibujan con líneas continuas. Sus flechas indican el sentido de la solicitud: del usuario al caso de uso, o del caso al servicio externo. Esta convención facilita la lectura del diagrama.

<a name="fig-casos-de-uso-uml-general"></a>

![Resumen de los casos de uso de Manualito.](https://raw.githubusercontent.com/wiki/ibaimoya/manualito/images/anexos/especificacion-de-requisitos/uml-general.svg)

Figura B.1: Resumen de los casos de uso de *Manualito*.

<a name="fig-casos-de-uso-uml-global"></a>

![Diagrama general de casos de uso de Manualito.](https://raw.githubusercontent.com/wiki/ibaimoya/manualito/images/anexos/especificacion-de-requisitos/uml-global.svg)

Figura B.2: Diagrama general de casos de uso de *Manualito*.

### Descripción de los casos de uso

Cada uno de los casos de uso indica el autor, los actores, el objetivo, el inicio del caso, las precondiciones, las acciones y el resultado esperado. Las alternativas describen las decisiones y los errores que modifican la secuencia principal.

Esta organización permite comprobar el comportamiento y seguir su relación con los requisitos, de acuerdo con la adaptación de ISO/IEC/IEEE 29148:2018 utilizada en el proyecto [[80](https://www.iso.org/standard/72089.html)].

#### Cuenta y acceso




<a name="tabla-cu-cu-s1"></a>

Tabla B.51. **CU-S1**. Gestionar la cuenta.

| CU-S1 | Gestionar la cuenta |
| --- | --- |
| Requisitos asociados | RF-1.3, RF-1.4, RF-1.6, RF-1.7, RF-1.8, RF-1.9, RF-5.1, RF-5.2 |
| Actores | Usuario. |
| Descripción | El usuario consulta los datos y las opciones de su cuenta y decide si necesita realizar alguna operación. |
| Inicio | El usuario abre el perfil, la sección de seguridad o los ajustes de su cuenta. |
| Precondiciones | El usuario ha iniciado sesión. |
| Acciones | 1. El sistema muestra la información y las operaciones disponibles en la sección elegida.<br>2. El usuario consulta los datos y decide si quiere realizar alguna de las operaciones disponibles.<br>3. Si realiza una operación, el sistema muestra su resultado. El usuario puede continuar la gestión o terminarla. |
| Postcondiciones | El usuario ha consultado la información de su cuenta y los cambios aceptados quedan aplicados. Si cierra sesión o elimina la cuenta, la gestión termina mostrando el acceso público. |
| Alternativas | - El usuario puede consultar la información y salir sin modificarla.<br>- Si cancela una operación o el sistema la rechaza, puede continuar la gestión sin dar por aplicado el cambio. |







<a name="tabla-cu-cu-01"></a>

Tabla B.52. **CU-01**. Registrar una cuenta.

| CU-01 | Registrar una cuenta |
| --- | --- |
| Requisitos asociados | RF-1.1 |
| Actores | Usuario. |
| Descripción | El usuario crea una cuenta para acceder a las funciones de *Manualito* que requieren identificación. |
| Inicio | El usuario selecciona la opción de crear una cuenta. |
| Precondiciones | El usuario no ha iniciado sesión y dispone de un correo electrónico al que puede acceder. |
| Acciones | 1. El usuario introduce su nombre de usuario, correo electrónico y contraseña, y confirma esta última.<br>2. Acepta la política de privacidad y solicita crear la cuenta.<br>3. El sistema valida los datos, crea la cuenta e inicia la sesión.<br>4. Mediante CU-31, el sistema encarga el envío del enlace de verificación. El registro termina y el usuario puede acceder a la aplicación. |
| Postcondiciones | La cuenta queda creada y la sesión iniciada, con la verificación pendiente. El usuario puede verificarla después mediante CU-04. |
| Alternativas | - Si los datos no son válidos, el nombre o el correo ya están registrados, o falta la aceptación de la política, no se completa el registro.<br>- Si falla la entrega del correo, la cuenta sigue pendiente de verificación. El usuario puede solicitar otro envío mediante CU-31. |







<a name="tabla-cu-cu-02"></a>

Tabla B.53. **CU-02**. Iniciar sesión.

| CU-02 | Iniciar sesión |
| --- | --- |
| Requisitos asociados | RF-1.2 |
| Actores | Usuario. |
| Descripción | El usuario accede a su cuenta mediante sus credenciales. |
| Inicio | El usuario abre el formulario de acceso a su cuenta. |
| Precondiciones | El usuario tiene una cuenta activa y no ha iniciado sesión. |
| Acciones | 1. El usuario introduce su correo electrónico o nombre de usuario y su contraseña.<br>2. Solicita iniciar sesión y el sistema comprueba las credenciales.<br>3. Si son válidas, el sistema inicia la sesión y permite acceder a las funciones de la cuenta. |
| Postcondiciones | El usuario queda identificado y puede utilizar las funciones que requieren una sesión iniciada. |
| Alternativas | - Si las credenciales no son válidas, el sistema rechaza el acceso y el usuario puede corregirlas o abandonar el intento.<br>- La falta de verificación de la cuenta no impide iniciar sesión. |







<a name="tabla-cu-cu-03"></a>

Tabla B.54. **CU-03**. Cerrar sesión.

| CU-03 | Cerrar sesión |
| --- | --- |
| Requisitos asociados | RF-1.3 |
| Actores | Usuario. |
| Descripción | El usuario cierra la sesión que está utilizando. |
| Inicio | El usuario solicita cerrar la sesión desde el perfil o los ajustes. |
| Precondiciones | El usuario ha iniciado sesión. |
| Acciones | 1. El sistema revoca la sesión.<br>2. El sistema muestra el acceso público. |
| Postcondiciones | La sesión cerrada deja de permitir el acceso a las funciones protegidas. Para volver a utilizarlas, el usuario debe iniciar sesión. |
| Alternativas | Si la sesión ya ha caducado, el usuario permanece en el acceso público. |







<a name="tabla-cu-cu-04"></a>

Tabla B.55. **CU-04**. Verificar la cuenta.

| CU-04 | Verificar la cuenta |
| --- | --- |
| Requisitos asociados | RF-1.4 |
| Actores | Usuario. |
| Descripción | El usuario confirma que tiene acceso al correo electrónico asociado a su cuenta. |
| Inicio | El usuario abre el enlace de verificación recibido por correo. |
| Precondiciones | La cuenta está activa y el usuario ha recibido un enlace de verificación. No necesita haber iniciado sesión. |
| Acciones | 1. El sistema comprueba que el enlace permite verificar la cuenta.<br>2. Marca la cuenta como verificada e invalida el enlace utilizado.<br>3. El sistema muestra el resultado de la verificación. |
| Postcondiciones | La cuenta queda verificada y el enlace no permite una nueva verificación. |
| Alternativas | - El sistema rechaza los enlaces que no reconoce. Si la cuenta sigue pendiente de verificación, también rechaza los enlaces caducados o utilizados.<br>- Si la cuenta ya está verificada y el sistema reconoce el enlace, conserva ese estado.<br>- Si necesita otro enlace, el usuario puede solicitarlo mediante CU-31. |







<a name="tabla-cu-cu-05"></a>

Tabla B.56. **CU-05**. Restablecer la contraseña.

| CU-05 | Restablecer la contraseña |
| --- | --- |
| Requisitos asociados | RF-1.5 |
| Actores | Usuario, Servicio de correo. |
| Descripción | El usuario recupera el acceso a su cuenta cuando no recuerda la contraseña. |
| Inicio | El usuario selecciona la opción de restablecer una contraseña olvidada. |
| Precondiciones | La cuenta está activa y el usuario tiene acceso a su correo electrónico. |
| Acciones | 1. El usuario solicita restablecer la contraseña e indica el correo electrónico de su cuenta.<br>2. El sistema genera un enlace de un solo uso y encarga su envío al servicio de correo.<br>3. El usuario abre el enlace recibido e introduce y confirma una nueva contraseña.<br>4. El sistema valida el enlace y la contraseña, guarda el cambio, invalida el enlace y revoca las sesiones anteriores.<br>5. El sistema confirma el cambio y permite volver al formulario de acceso. |
| Postcondiciones | La contraseña queda actualizada y el correo queda verificado si todavía no lo estaba. El enlace utilizado y las sesiones anteriores dejan de ser válidos. |
| Alternativas | - La respuesta a la solicitud no revela si el correo electrónico está registrado.<br>- Si el enlace no es válido, ha caducado o ya se ha utilizado, el sistema rechaza el restablecimiento.<br>- Si la nueva contraseña no cumple las condiciones o su confirmación no coincide, el usuario debe corregirla antes de continuar. |







<a name="tabla-cu-cu-06"></a>

Tabla B.57. **CU-06**. Editar el perfil.

| CU-06 | Editar el perfil |
| --- | --- |
| Requisitos asociados | RF-1.6 |
| Actores | Usuario. |
| Descripción | El usuario actualiza los datos con los que se identifica en su cuenta. |
| Inicio | El usuario abre la edición del perfil desde su cuenta. |
| Precondiciones | El usuario ha iniciado sesión. |
| Acciones | 1. El usuario modifica el nombre de usuario, el correo electrónico o la imagen de perfil.<br>2. Solicita guardar los cambios y el sistema comprueba los datos modificados.<br>3. El sistema guarda los cambios aceptados y muestra el perfil actualizado. |
| Postcondiciones | El perfil muestra los cambios guardados. Si se ha modificado el correo electrónico, la cuenta queda pendiente de verificarlo. |
| Alternativas | - El usuario puede cancelar la edición sin guardar los cambios.<br>- Si algún dato no es válido o el nombre o el correo ya están registrados, el sistema rechaza el cambio y permite corregirlo. |







<a name="tabla-cu-cu-07"></a>

Tabla B.58. **CU-07**. Cambiar la contraseña.

| CU-07 | Cambiar la contraseña |
| --- | --- |
| Requisitos asociados | RF-1.7 |
| Actores | Usuario. |
| Descripción | El usuario sustituye la contraseña de su cuenta y conserva la sesión desde la que realiza el cambio. |
| Inicio | El usuario accede a la sección de seguridad para cambiar la contraseña. |
| Precondiciones | El usuario ha iniciado sesión y conoce su contraseña actual. |
| Acciones | 1. El usuario introduce la contraseña actual y la nueva, que debe confirmar.<br>2. Solicita el cambio y el sistema comprueba la contraseña actual y valida la nueva.<br>3. El sistema guarda la nueva contraseña, revoca las demás sesiones y confirma el cambio. |
| Postcondiciones | La contraseña queda actualizada y solo permanece activa la sesión desde la que se ha realizado el cambio. |
| Alternativas | Si la contraseña actual es incorrecta, la nueva no cumple las condiciones o su confirmación no coincide, el sistema impide el cambio. |







<a name="tabla-cu-cu-08"></a>

Tabla B.59. **CU-08**. Eliminar la cuenta.

| CU-08 | Eliminar la cuenta |
| --- | --- |
| Requisitos asociados | RF-1.8 |
| Actores | Usuario. |
| Descripción | El usuario elimina su cuenta y retira el acceso a la información asociada a ella. |
| Inicio | El usuario solicita eliminar su cuenta desde los ajustes o la sección de seguridad. |
| Precondiciones | El usuario ha iniciado sesión en la cuenta que desea eliminar. |
| Acciones | 1. El usuario revisa la información que dejará de estar disponible e introduce su nombre de usuario para confirmar el borrado.<br>2. El sistema comprueba la confirmación, revoca las sesiones y hace inaccesibles la cuenta y sus recursos.<br>3. El sistema inicia la limpieza de los recursos asociados y muestra el acceso público. |
| Postcondiciones | La cuenta, los manuales, las conversaciones y las valoraciones asociadas dejan de ser accesibles, y sus sesiones dejan de ser válidas. |
| Alternativas | - El usuario puede cancelar antes de confirmar el borrado y continuar utilizando la cuenta.<br>- Si el nombre introducido no coincide con el de la cuenta, el sistema impide la eliminación.<br>- Si la solicitud falla, el sistema informa del error sin confirmar que la cuenta se haya eliminado. |







<a name="tabla-cu-cu-09"></a>

Tabla B.60. **CU-09**. Consultar la actividad personal.

| CU-09 | Consultar la actividad personal |
| --- | --- |
| Requisitos asociados | RF-1.9 |
| Actores | Usuario. |
| Descripción | El usuario consulta un resumen de la actividad que ha realizado con su cuenta. |
| Inicio | El usuario abre su perfil para consultar la actividad personal. |
| Precondiciones | El usuario ha iniciado sesión. |
| Acciones | 1. El sistema obtiene los recuentos de actividad de la cuenta.<br>2. El sistema muestra, junto a los datos del perfil, el número de juegos con actividad, manuales subidos y conversaciones creadas. |
| Postcondiciones | El usuario ha consultado los recuentos de su actividad personal. |
| Alternativas | Si no hay actividad de alguno de estos tipos, su recuento es cero. |







<a name="tabla-cu-cu-31"></a>

Tabla B.61. **CU-31**. Enviar el enlace de verificación.

| CU-31 | Enviar el enlace de verificación |
| --- | --- |
| Requisitos asociados | RF-1.4 |
| Actores | Usuario, Servicio de correo. |
| Descripción | El sistema proporciona un enlace para que el usuario pueda verificar su cuenta. |
| Inicio | Se crea una cuenta, se cambia su correo o el usuario solicita otro enlace de verificación. |
| Precondiciones | La cuenta está activa y su correo está pendiente de verificación. |
| Acciones | 1. El sistema obtiene el correo de destino y comprueba que procede emitir un enlace.<br>2. Genera un enlace de verificación vigente e invalida los anteriores cuando los haya.<br>3. Encarga el envío al servicio de correo y continúa la operación que lo solicitó o responde a la petición de reenvío. |
| Postcondiciones | Se emite un enlace y se encarga su envío. La cuenta sigue pendiente de verificación hasta que el usuario utilice un enlace válido en CU-04. |
| Alternativas | - La respuesta a una solicitud pública no revela si existe una cuenta con ese correo.<br>- Si la cuenta ya está verificada, no está activa o no ha transcurrido la espera entre solicitudes, no se emite otro enlace.<br>- Si falla la entrega, la cuenta conserva la verificación pendiente. |




#### Juegos y biblioteca




<a name="tabla-cu-cu-10"></a>

Tabla B.62. **CU-10**. Buscar juegos.

| CU-10 | Buscar juegos |
| --- | --- |
| Requisitos asociados | RF-2.1 |
| Actores | Usuario, Catálogo externo de juegos. |
| Descripción | Permite localizar un juego por su nombre para conocerlo o asociarle un manual. |
| Inicio | El usuario abre la búsqueda durante la exploración o al añadir un manual. |
| Precondiciones | El usuario ha iniciado sesión. |
| Acciones | 1. El usuario introduce el nombre del juego que busca.<br>2. El sistema busca coincidencias y muestra los resultados.<br>3. El usuario puede seleccionar un resultado para consultar el juego durante la exploración o para continuar añadiendo un manual. |
| Postcondiciones | El sistema muestra los resultados de la búsqueda o indica que no hay coincidencias. Si selecciona un juego durante una subida, ese juego queda elegido para asociarle el manual. |
| Alternativas | - Si no hay coincidencias, el sistema lo indica y el usuario puede cambiar la búsqueda o terminarla.<br>- Durante la subida de un manual, una búsqueda sin coincidencias también permite añadir el juego manualmente. |







<a name="tabla-cu-cu-11"></a>

Tabla B.63. **CU-11**. Añadir un juego manualmente.

| CU-11 | Añadir un juego manualmente |
| --- | --- |
| Requisitos asociados | RF-2.2 |
| Actores | Usuario. |
| Descripción | Permite registrar un juego que no aparece en la búsqueda para poder asociarle el manual que se está añadiendo. |
| Inicio | El usuario elige añadir el juego tras una búsqueda sin coincidencias. |
| Precondiciones | El usuario ha iniciado sesión y la búsqueda de CU-10 no ha devuelto coincidencias durante CU-16. |
| Acciones | 1. El usuario confirma el nombre del juego que quiere añadir.<br>2. El sistema valida el nombre, registra el juego y lo selecciona para continuar la subida. |
| Postcondiciones | El juego queda registrado y seleccionado para asociarle el manual. |
| Alternativas | - Si el nombre no es válido, el usuario debe corregirlo antes de añadir el juego.<br>- El usuario puede cancelar la creación y volver a buscar un juego existente. |







<a name="tabla-cu-cu-12"></a>

Tabla B.64. **CU-12**. Seguir o dejar de seguir un juego.

| CU-12 | Seguir o dejar de seguir un juego |
| --- | --- |
| Requisitos asociados | RF-2.3, RF-2.3.1 |
| Actores | Usuario. |
| Descripción | Permite decidir si un juego debe aparecer entre los juegos seguidos de la biblioteca personal. |
| Inicio | El usuario decide seguir el juego que está consultando o dejar de seguirlo. |
| Precondiciones | El usuario ha iniciado sesión y el juego existe. |
| Acciones | 1. Durante la consulta del perfil, el usuario elige seguir el juego o dejar de seguirlo.<br>2. El sistema guarda la decisión, actualiza la biblioteca personal e indica si el usuario sigue el juego. |
| Postcondiciones | La decisión queda guardada y el perfil indica si el usuario sigue el juego. |
| Alternativas | Si el usuario decide dejar de seguir el juego, una actividad posterior no vuelve a seguirlo automáticamente. |







<a name="tabla-cu-cu-13"></a>

Tabla B.65. **CU-13**. Consultar la biblioteca personal.

| CU-13 | Consultar la biblioteca personal |
| --- | --- |
| Requisitos asociados | RF-2.4, RF-2.4.1, RF-2.4.2 |
| Actores | Usuario. |
| Descripción | Permite localizar los juegos seguidos y los manuales propios y consultar la información de cada uno. |
| Inicio | El usuario accede a la biblioteca personal. |
| Precondiciones | El usuario ha iniciado sesión. |
| Acciones | 1. El usuario elige consultar los juegos o los manuales.<br>2. El sistema muestra los juegos seguidos o los manuales propios.<br>3. El usuario puede filtrar los manuales y el sistema muestra las coincidencias.<br>4. El usuario puede seleccionar una entrada para consultar los detalles del juego, el contenido del manual o su estado de procesamiento. |
| Postcondiciones | La biblioteca muestra los juegos seguidos o los manuales propios según la selección y los filtros aplicados. Si el usuario elimina un manual, la lista deja de mostrarlo. |
| Alternativas | - Si la lista está vacía o el filtro no devuelve resultados, el sistema lo indica.<br>- El usuario puede eliminar un manual propio durante la consulta. Tras confirmar la eliminación, la biblioteca muestra los manuales restantes o indica que no hay ninguno. |







<a name="tabla-cu-cu-14"></a>

Tabla B.66. **CU-14**. Consultar el perfil de un juego.

| CU-14 | Consultar el perfil de un juego |
| --- | --- |
| Requisitos asociados | RF-2.5 |
| Actores | Usuario. |
| Descripción | Permite conocer un juego, revisar la actividad personal asociada y ampliar la consulta mediante sus manuales y conversaciones. |
| Inicio | El usuario selecciona un juego para consultar su perfil. |
| Precondiciones | El usuario ha iniciado sesión y el juego existe. |
| Acciones | 1. El sistema muestra los datos del juego, los manuales accesibles, la valoración propia y el número de conversaciones del usuario, e indica si sigue el juego.<br>2. El usuario consulta esta información y puede profundizar en las reglas, los manuales o las conversaciones antes de terminar. |
| Postcondiciones | El perfil refleja la información accesible y los cambios realizados durante la consulta. |
| Alternativas | - Sin manuales utilizables no se generan explicaciones ni respuestas nuevas, pero el perfil sigue siendo consultable.<br>- Los manuales compartidos pueden aportar contenido para consultas y abrirse en el visor en modo de solo lectura. |







<a name="tabla-cu-cu-15"></a>

Tabla B.67. **CU-15**. Gestionar la valoración de un juego.

| CU-15 | Gestionar la valoración de un juego |
| --- | --- |
| Requisitos asociados | RF-2.6, RF-2.3.2 |
| Actores | Usuario. |
| Descripción | Permite conservar una valoración personal del juego mediante una puntuación y una nota opcional. |
| Inicio | El usuario abre la opción de valoración del perfil del juego. |
| Precondiciones | El usuario ha iniciado sesión y el juego existe. |
| Acciones | 1. Desde el perfil del juego, el usuario selecciona una puntuación de uno a cinco y puede añadir una nota.<br>2. El usuario solicita guardar la valoración y el sistema la registra o actualiza.<br>3. El perfil muestra la valoración guardada. |
| Postcondiciones | La valoración queda creada, modificada o eliminada y el perfil refleja el resultado. |
| Alternativas | - Si ya existe una valoración, el usuario puede modificarla o confirmar su eliminación.<br>- El usuario puede cancelar sin guardar los cambios.<br>- Si la valoración es la primera actividad sobre el juego, el sistema lo sigue automáticamente cuando no existe una decisión explícita anterior. |




#### Manuales




<a name="tabla-cu-cu-16"></a>

Tabla B.68. **CU-16**. Añadir un manual.

| CU-16 | Añadir un manual |
| --- | --- |
| Requisitos asociados | RF-3.1, RF-3.2, RF-3.3, RF-3.10, RF-2.3.2 |
| Actores | Usuario. |
| Descripción | Permite asociar un manual a un juego y preparar su contenido para utilizarlo en las consultas. |
| Inicio | El usuario solicita añadir un manual, desde el perfil de un juego o desde la opción de subida. |
| Precondiciones | El usuario ha iniciado sesión y dispone del manual en un documento PDF o en imágenes. |
| Acciones | 1. El usuario acepta el juego preseleccionado o selecciona uno.<br>2. El usuario añade el documento o las imágenes y elige si el manual será privado o compartido. Si añade varias imágenes, puede revisarlas, ordenarlas y retirar las que no sean útiles.<br>3. Si comparte el manual, elige si quiere mostrar su nombre. Por defecto aparece como «Anónimo».<br>4. El usuario confirma la subida. El sistema valida los formatos, los tamaños y el número de páginas, y comprueba si el manual está duplicado.<br>5. El sistema guarda la fuente aceptada y ejecuta CU-30 en segundo plano. |
| Postcondiciones | El manual aceptado queda asociado al juego con la visibilidad y la opción de mostrar el nombre elegidas, y el juego empieza a seguirse automáticamente cuando corresponde. Su contenido queda preparado para consultas si el procesamiento obtiene un resultado utilizable. En caso contrario, se registra el fallo o la ausencia de texto útil. |
| Alternativas | - El usuario puede cancelar antes de enviar el manual.<br>- El sistema rechaza los archivos que incumplen los límites y los manuales duplicados antes de procesarlos.<br>- El usuario puede seguir utilizando la aplicación mientras se procesa el manual. |







<a name="tabla-cu-cu-17"></a>

Tabla B.69. **CU-17**. Consultar el estado de un manual.

| CU-17 | Consultar el estado de un manual |
| --- | --- |
| Requisitos asociados | RF-3.5 |
| Actores | Usuario. |
| Descripción | Permite conocer el avance del procesamiento de un manual y el resultado de cada página. |
| Inicio | El usuario elige consultar el estado de uno de sus manuales. |
| Precondiciones | El usuario ha iniciado sesión y el manual le pertenece. No es necesario que su procesamiento haya terminado. |
| Acciones | 1. El sistema muestra el estado guardado del manual y de sus páginas.<br>2. El usuario revisa qué páginas siguen pendientes o en procesamiento y cuáles se han completado o han fallado. |
| Postcondiciones | El usuario conoce el estado guardado del manual y de sus páginas. |
| Alternativas | - El usuario puede abandonar la consulta y revisar el estado más tarde.<br>- Los fallos y la ausencia de texto útil se muestran como estados distintos del contenido preparado para consultas. |







<a name="tabla-cu-cu-18"></a>

Tabla B.70. **CU-18**. Consultar un manual.

| CU-18 | Consultar un manual |
| --- | --- |
| Requisitos asociados | RF-3.6, RF-3.6.1, RF-3.6.2, RF-3.6.3, RF-3.10 |
| Actores | Usuario. |
| Descripción | Permite leer un manual propio o compartido y contrastar el texto de cada página con su imagen. La información de procesamiento solo se muestra al propietario. |
| Inicio | El usuario selecciona un manual disponible o una referencia a una de sus páginas. |
| Precondiciones | El usuario ha iniciado sesión. El manual no está eliminado y le pertenece o está compartido. |
| Acciones | 1. El sistema abre el manual en la página indicada. Si no se ha indicado ninguna o esa página no existe, abre la primera página disponible.<br>2. El sistema muestra el texto extraído o corregido y la imagen disponible. Si el manual es propio, también muestra los datos de origen, confianza y reutilización de la página.<br>3. El usuario puede navegar entre las páginas o buscar texto y desplazarse entre las coincidencias. |
| Postcondiciones | El usuario consulta las páginas elegidas. Si el manual pertenece a otra cuenta, no puede editarlo, reprocesarlo, eliminarlo ni cambiar sus opciones. |
| Alternativas | - Si la búsqueda no devuelve coincidencias o falta información de procesamiento, el sistema lo indica.<br>- Si el manual está compartido, el propietario puede cambiar la opción de mostrar su nombre y confirmar la elección. El sistema la guarda y la aplica al manual y a las fuentes de las respuestas.<br>- Si cancela la confirmación o falla el guardado, se conserva la opción anterior. |







<a name="tabla-cu-cu-19"></a>

Tabla B.71. **CU-19**. Corregir el texto de una página.

| CU-19 | Corregir el texto de una página |
| --- | --- |
| Requisitos asociados | RF-3.7 |
| Actores | Usuario. |
| Descripción | Permite corregir errores o completar el texto de una página para utilizar la versión revisada en las consultas. |
| Inicio | El usuario solicita editar el texto de la página que está consultando. |
| Precondiciones | El usuario ha iniciado sesión, la página existe y el manual es propio, privado y no se está procesando. |
| Acciones | 1. El usuario modifica el texto de la página que está consultando y confirma el cambio.<br>2. El sistema guarda la corrección y solicita actualizar el contenido indexado de esa página.<br>3. El visor muestra el texto corregido para continuar la lectura. |
| Postcondiciones | El texto corregido queda guardado y se solicita su actualización para las consultas. El texto de las demás páginas se conserva. |
| Alternativas | - El usuario puede cancelar sin guardar o añadir texto a una página que todavía no lo tenga.<br>- El sistema rechaza la edición de un manual ajeno, compartido o que se esté procesando.<br>- Si falla la solicitud de actualización del contenido indexado después de guardar, el texto corregido se conserva y el sistema informa del error. |







<a name="tabla-cu-cu-20"></a>

Tabla B.72. **CU-20**. Reprocesar un manual.

| CU-20 | Reprocesar un manual |
| --- | --- |
| Requisitos asociados | RF-3.8, RF-3.8.1, RF-3.8.2 |
| Actores | Usuario. |
| Descripción | Permite obtener de nuevo el contenido de un manual completo o de una página a partir de las fuentes guardadas. |
| Inicio | El usuario solicita repetir el procesamiento desde el visor del manual. |
| Precondiciones | El usuario ha iniciado sesión, el manual le pertenece, conserva sus fuentes y su estado permite repetir el procesamiento. |
| Acciones | 1. El usuario elige reprocesar el manual completo o una página y confirma la operación.<br>2. El sistema ejecuta CU-30 en segundo plano sobre las páginas seleccionadas.<br>3. El sistema guarda el nuevo resultado o el fallo y actualiza el estado del manual y de las páginas afectadas. |
| Postcondiciones | El nuevo resultado o el fallo queda registrado. Si se reprocesa una sola página, se conserva el resto del manual. |
| Alternativas | - El usuario puede cancelar antes de confirmar la operación.<br>- Si el estado del manual impide reprocesarlo, el sistema rechaza la solicitud.<br>- El reprocesamiento puede sustituir las correcciones manuales y puede terminar con un error. No requiere que el procesamiento anterior haya fallado. |







<a name="tabla-cu-cu-21"></a>

Tabla B.73. **CU-21**. Eliminar un manual.

| CU-21 | Eliminar un manual |
| --- | --- |
| Requisitos asociados | RF-3.9 |
| Actores | Usuario. |
| Descripción | Permite retirar un manual propio y su contenido del acceso del usuario. |
| Inicio | El usuario solicita eliminar un manual desde la biblioteca o desde su visor. |
| Precondiciones | El usuario ha iniciado sesión. El manual le pertenece y no está eliminado. No es necesario que su procesamiento haya terminado. |
| Acciones | 1. El usuario confirma la eliminación del manual.<br>2. El sistema retira el acceso al manual y sus páginas y solicita la limpieza de sus archivos y del contenido indexado.<br>3. Si la eliminación se inició en la biblioteca, el sistema actualiza la lista. Si se inició en el visor, termina la consulta del manual y muestra la biblioteca. |
| Postcondiciones | El manual y sus páginas dejan de ser accesibles y se solicita la limpieza de sus recursos. El historial de conversaciones se conserva. |
| Alternativas | - El usuario puede cancelar sin eliminar el manual.<br>- Si se elimina la última fuente utilizable de un juego, las conversaciones existentes se conservan y quedan en modo de solo lectura. |







<a name="tabla-cu-cu-30"></a>

Tabla B.74. **CU-30**. Procesar el contenido del manual.

| CU-30 | Procesar el contenido del manual |
| --- | --- |
| Requisitos asociados | RF-3.4, RF-3.4.1, RF-3.4.2, RF-3.4.3, RF-3.4.4, RF-3.4.5 |
| Actores | Usuario. |
| Descripción | Prepara el texto del manual para que pueda recuperarse al generar explicaciones y responder preguntas sobre el juego. |
| Inicio | El sistema inicia el procesamiento previsto en CU-16 o en CU-20. |
| Precondiciones | Las fuentes están guardadas y las páginas que deben procesarse están identificadas. |
| Acciones | 1. El sistema utiliza el texto del documento cuando es aprovechable. En caso contrario, preprocesa las imágenes y extrae su texto mediante *Optical Character Recognition* (OCR).<br>2. El sistema aplica el posprocesado y guarda el texto resultante.<br>3. El sistema divide el texto en fragmentos y los indexa para recuperarlos durante las consultas.<br>4. El sistema actualiza el estado del manual y de sus páginas según el resultado del procesamiento. |
| Postcondiciones | El contenido utilizable queda preparado para las consultas. Cuando el procesamiento falla o no obtiene texto útil, el estado del manual y de sus páginas refleja esa situación. |
| Alternativas | - Si encuentra una página idéntica ya procesada, el sistema reutiliza su resultado sin repetir la extracción ni el posprocesado.<br>- Si falla una etapa o no se obtiene texto útil, el sistema registra el estado correspondiente. |




#### Consulta de reglas




<a name="tabla-cu-cu-22"></a>

Tabla B.75. **CU-22**. Consultar la explicación de un juego.

| CU-22 | Consultar la explicación de un juego |
| --- | --- |
| Requisitos asociados | RF-4.1 |
| Actores | Usuario. |
| Descripción | Permite conocer la preparación, el desarrollo y las condiciones de victoria de un juego a partir de sus manuales. |
| Inicio | El usuario abre el perfil de un juego con manuales utilizables. |
| Precondiciones | El usuario ha iniciado sesión y el juego dispone de manuales que puede utilizar para las consultas. |
| Acciones | 1. El sistema solicita automáticamente la explicación del juego.<br>2. El sistema recupera la explicación conservada si sus fuentes no han cambiado. Si no dispone de una explicación vigente, la genera en segundo plano.<br>3. El usuario consulta los apartados de la explicación a medida que están disponibles. |
| Postcondiciones | La explicación generada puede leerse desde el perfil del juego y se conserva para consultas posteriores mientras no cambien sus fuentes. |
| Alternativas | - Si no hay manuales utilizables, se informa de que faltan fuentes y no se genera la explicación.<br>- Si la generación falla antes de obtener contenido, el sistema informa del error. Si ya hay apartados disponibles, conserva su contenido. El resto del perfil sigue disponible. |







<a name="tabla-cu-cu-23"></a>

Tabla B.76. **CU-23**. Consultar una duda sobre las reglas.

| CU-23 | Consultar una duda sobre las reglas |
| --- | --- |
| Requisitos asociados | RF-4.2.1, RF-4.3, RF-4.4, RF-4.5, RF-4.6, RF-4.7, RF-4.8, RF-2.3.2 |
| Actores | Usuario. |
| Descripción | Permite aclarar una duda sobre las reglas de un juego y contrastar la respuesta con los manuales utilizados. |
| Inicio | El usuario envía una pregunta sobre las reglas del juego. |
| Precondiciones | El usuario ha iniciado sesión y el juego dispone de fuentes utilizables. Si continúa una conversación, esta pertenece a su cuenta. |
| Acciones | 1. El sistema utiliza la conversación seleccionada o crea una nueva asociada al juego.<br>2. El sistema guarda la pregunta y muestra la respuesta como pendiente. Si es el primer mensaje, asigna un título a la conversación a partir de su contenido.<br>3. El sistema genera la respuesta en segundo plano a partir de los manuales utilizables. Si hay mensajes anteriores, los tiene en cuenta para interpretar la pregunta.<br>4. El sistema muestra la respuesta en español o inglés según el idioma detectado en el turno, junto con las referencias utilizadas.<br>5. El usuario lee la respuesta y puede contrastarla consultando una página citada mediante CU-29. |
| Postcondiciones | La pregunta y la respuesta generada quedan guardadas en la conversación. Si la generación falla, se conserva ese estado. Si esta es la primera actividad con el juego y el usuario no ha elegido antes seguirlo o dejar de seguirlo, el juego empieza a seguirse automáticamente. |
| Alternativas | - Si no hay información suficiente para responder, el sistema lo indica.<br>- Si no quedan fuentes utilizables, no se admiten nuevos mensajes y el historial existente sigue disponible.<br>- Si falla el envío, el sistema muestra el error y recupera la pregunta para permitir otro intento.<br>- Si falla la generación, la pregunta queda guardada y la respuesta aparece como fallida. |







<a name="tabla-cu-cu-24"></a>

Tabla B.77. **CU-24**. Consultar las conversaciones y su historial.

| CU-24 | Consultar las conversaciones y su historial |
| --- | --- |
| Requisitos asociados | RF-4.2.1, RF-4.2.2, RF-4.6, RF-4.8 |
| Actores | Usuario. |
| Descripción | Permite recuperar las conversaciones propias de un juego para revisar sus mensajes y continuar las consultas anteriores. |
| Inicio | El usuario accede a las conversaciones del juego. |
| Precondiciones | El usuario ha iniciado sesión y el juego existe en la aplicación. |
| Acciones | 1. El sistema muestra la lista de conversaciones propias del juego.<br>2. El usuario puede filtrar las conversaciones por su título para localizar la que desea consultar.<br>3. Si abre una conversación, el sistema muestra sus mensajes, el estado de las respuestas y las referencias utilizadas. El usuario puede leer los mensajes y consultar sus referencias. |
| Postcondiciones | El usuario consulta sus conversaciones y los mensajes que desea revisar. Las operaciones opcionales pueden actualizar la lista o añadir una pregunta y su respuesta. Los mensajes anteriores se conservan, salvo que se elimine la conversación. |
| Alternativas | - Si no hay conversaciones o el filtro no encuentra coincidencias, el sistema lo indica.<br>- Si se han retirado las fuentes utilizables, el historial se conserva y puede leerse, pero no se admiten nuevos mensajes.<br>- Si falla la carga de la lista o del historial, el sistema informa del error. |







<a name="tabla-cu-cu-25"></a>

Tabla B.78. **CU-25**. Renombrar una conversación.

| CU-25 | Renombrar una conversación |
| --- | --- |
| Requisitos asociados | RF-4.2.3 |
| Actores | Usuario. |
| Descripción | Permite identificar una conversación propia mediante un título elegido por el usuario. |
| Inicio | El usuario elige la opción de renombrar una conversación. |
| Precondiciones | El usuario ha iniciado sesión y la conversación pertenece a su cuenta. |
| Acciones | 1. El sistema muestra el título actual para que pueda modificarse.<br>2. El usuario introduce el nuevo título y confirma el cambio.<br>3. El sistema valida el título, lo guarda y actualiza la lista de conversaciones. |
| Postcondiciones | Tras guardar el cambio, la conversación aparece con el nuevo título y conserva sus mensajes. |
| Alternativas | - Si el usuario cancela, se conserva el título anterior.<br>- Si el título está vacío o supera la longitud admitida, el sistema no permite guardarlo.<br>- Si no puede guardarse el cambio, el sistema informa del error. |







<a name="tabla-cu-cu-26"></a>

Tabla B.79. **CU-26**. Eliminar una conversación.

| CU-26 | Eliminar una conversación |
| --- | --- |
| Requisitos asociados | RF-4.2.4 |
| Actores | Usuario. |
| Descripción | Permite retirar una conversación propia y sus mensajes cuando el usuario ya no desea conservarlos. |
| Inicio | El usuario solicita eliminar una de sus conversaciones. |
| Precondiciones | El usuario ha iniciado sesión y la conversación pertenece a su cuenta. |
| Acciones | 1. El sistema pide confirmación antes de eliminar la conversación.<br>2. El usuario confirma la eliminación.<br>3. El sistema elimina la conversación y actualiza la lista. |
| Postcondiciones | Tras completar la eliminación, la conversación y sus mensajes dejan de ser accesibles. Las demás conversaciones se conservan. |
| Alternativas | - Si el usuario cancela, se conservan la conversación y sus mensajes.<br>- Si la eliminación falla, el sistema informa del error y permite volver a intentarlo. |







<a name="tabla-cu-cu-29"></a>

Tabla B.80. **CU-29**. Consultar una página citada.

| CU-29 | Consultar una página citada |
| --- | --- |
| Requisitos asociados | RF-4.6, RF-3.6.1, RF-3.10 |
| Actores | Usuario. |
| Descripción | Permite comprobar una respuesta mediante la consulta de la página que se cita como fuente. |
| Inicio | El usuario selecciona una referencia de una respuesta. |
| Precondiciones | El usuario ha iniciado sesión y está leyendo una respuesta mediante CU-23 o CU-24. La respuesta contiene una referencia a un manual propio disponible o a uno compartido que está activo. |
| Acciones | 1. El sistema abre el manual en la página indicada. Si es propio, permite su consulta mediante CU-18; si es compartido y pertenece a otra cuenta, abre el visor en modo de solo lectura.<br>2. El usuario consulta el texto y la imagen disponibles de la página para contrastar la respuesta. |
| Postcondiciones | El visor muestra la página citada, con el texto y la imagen disponibles. Si esa página ya no existe, muestra la primera página del manual. |
| Alternativas | - Las referencias a manuales retirados o sin permiso de lectura se muestran como información, pero no permiten abrir su contenido.<br>- Si la página indicada ya no existe en el manual, el visor abre la primera página disponible.<br>- Si el manual deja de estar disponible antes de abrirlo, el sistema informa de que no puede consultarse. |




#### Preferencias




<a name="tabla-cu-cu-27"></a>

Tabla B.81. **CU-27**. Seleccionar el idioma de la interfaz.

| CU-27 | Seleccionar el idioma de la interfaz |
| --- | --- |
| Requisitos asociados | RF-5.1 |
| Actores | Usuario. |
| Descripción | El usuario adapta los textos de la interfaz al idioma en el que desea utilizar la aplicación. |
| Inicio | El usuario decide cambiar el idioma de la interfaz. |
| Precondiciones | El usuario puede acceder a la aplicación, con o sin una sesión iniciada. |
| Acciones | 1. El usuario selecciona español o inglés mediante el control de idioma.<br>2. El sistema cambia los textos de la interfaz y guarda la selección en el dispositivo. |
| Postcondiciones | La interfaz utiliza el idioma elegido y conserva la selección al recargar la aplicación. |
| Alternativas | - Durante la presentación inicial, el usuario permanece en el mismo paso después de cambiar el idioma.<br>- El idioma de las respuestas se determina a partir de la pregunta, según RF-4.5. |







<a name="tabla-cu-cu-28"></a>

Tabla B.82. **CU-28**. Configurar la apariencia.

| CU-28 | Configurar la apariencia |
| --- | --- |
| Requisitos asociados | RF-5.2 |
| Actores | Usuario. |
| Descripción | El usuario adapta el tema y el acento de color de la interfaz a sus preferencias. |
| Inicio | El usuario abre los ajustes para cambiar la apariencia. |
| Precondiciones | El usuario ha iniciado sesión y puede acceder a los ajustes de apariencia. |
| Acciones | 1. El usuario elige un tema claro, oscuro o automático, y puede cambiar el acento de color.<br>2. El sistema aplica la configuración y la guarda en el dispositivo. |
| Postcondiciones | La interfaz muestra la apariencia elegida y conserva la configuración al recargar la aplicación. |
| Alternativas | Si el usuario elige el tema automático, la interfaz sigue la preferencia del dispositivo. |




#### Casos complementarios




<a name="tabla-cu-cu-a1"></a>

Tabla B.83. **CU-A1**. Consultar la ayuda y la presentación inicial.

| CU-A1 | Consultar la ayuda y la presentación inicial |
| --- | --- |
| Requisitos asociados | RNF-1. |
| Actores | Usuario. |
| Descripción | El usuario consulta explicaciones sobre el funcionamiento y el uso de *Manualito*. |
| Inicio | El usuario accede a la presentación inicial o abre la sección de ayuda. |
| Precondiciones | La presentación inicial es pública y se muestra si no se ha completado en el dispositivo. Para consultar la ayuda, el usuario debe haber iniciado sesión. |
| Acciones | 1. El sistema muestra las explicaciones disponibles en la presentación o en la ayuda.<br>2. Si está en la presentación, el usuario recorre los pasos hasta la elección final de acceso o registro.<br>3. Si está en la ayuda, consulta las explicaciones de uso y puede abrir las respuestas a las preguntas frecuentes. |
| Postcondiciones | El usuario ha consultado información sobre el uso de la aplicación. |
| Alternativas | El usuario puede abandonar la presentación antes de completar sus pasos. |







<a name="tabla-cu-cu-a2"></a>

Tabla B.84. **CU-A2**. Consultar la política de privacidad.

| CU-A2 | Consultar la política de privacidad |
| --- | --- |
| Requisitos asociados | RNF-6. |
| Actores | Usuario. |
| Descripción | El usuario consulta la información publicada sobre el tratamiento de sus datos. |
| Inicio | El usuario abre la política desde el registro, la presentación, los ajustes o su enlace directo. |
| Precondiciones | No se requiere una sesión iniciada. |
| Acciones | 1. El sistema muestra la información publicada sobre el tratamiento de los datos.<br>2. El usuario consulta el contenido de la política. |
| Postcondiciones | El usuario ha consultado la política de privacidad. |
| Alternativas | - Si la abre desde el registro o la presentación, puede cerrar la consulta y continuar en el punto en el que se encontraba.<br>- La consulta de la política no sustituye la aceptación que se solicita durante el registro. |
