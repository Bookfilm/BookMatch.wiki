
El equipo de BookMatch da comienzo a la planning del Sprint 02, con el fin de entregar un MVP (Producto Mínimo Viable) entendida como una estrategia de desarrollo para lanzar un producto con las funciones esenciales, vamos a enfocarnos para cumplimentar en los Requerimientos Funcionales principales. 

Comenzamos revisando la devolución del Sprint 01:

Devolución Sprint 1:
"Estilos CSS, tienen uno por cada página, debería ser todo uno para conservar en todas el mismo estilo. El form de contacto no válida longitud de campos, iconos con Material design
BACK: El script de creación de la DB esta bien, lo malo es el orden de creación, de utilizar el script tal cual está generaría error, Ej. usuario y ron de crear en ese orden la dependencia no permitiría realizar la creación, debe ser rol y luego usuario. La tabla Libros creo esta mal utilizada, es la que tiene los productos o es el detalle de venta, de ser lo primero no debe tener FK con compra, de ser lo segundo, hay que dar de alta cada libro cuando se lo va a vender... (incoherencia)
Nunca utilizó la DB ni persistencia, todo en memoria!!!"
Clases base bien, faltan secundarias
Diagrama ER un poco desprolijo, corresponde a PI o al módulo?
Diagrama ER Flechas en dirección errónea
La interacción entre clases es directa y no tiene jerarquía ni control.
"Documento IEEE830: Los requerimientos Funcionales deberían ser más, no solo registro y Login. El Sprint Backlog, no son tareas técnicas, se desprenden de los RF, y de las US (ver y vincular con planilla de US). Las ISSUES deben estar también vinculadas las TK con las US, son requerimientos del cliente
Faltan documentar Planning, las Review y la retrospectiva de cada Sprint. Hay Features commiteadas directamente al MAIN, y no develop".

También se leen a continuación los requerimientos para cumplir con el Sprint 02:

Sprint 2: Construcción final del proyecto web
Frontend:
Producción del  sitio web de la tienda navegable con estructura HTML, semántica, estilos CSS y Bootstrap. Páginas web requeridas como mínimo: Home, quienes somos, contacto, galería de productos o servicios con posibilidad de acceder a la descripción de cada producto o servicio (mínimo 4 elementos). Aplicar Web Semántica en toda la web (etiquetas HTML). incorporar favicon.
Formularios login y registro con sus respectivas validaciones y mensajes personalizados al usuario. Ej. validar por tipos de inputs (text, number, email, date, select, según lo que se requiera), agregar maxlenght y minlenght en los campos nombres, apellido, si solicitan DNI, usar MIN=1000000 MAX=99999999, por ejemplo. Definir nombres de variables dentro del formulario.
Formulario de Contacto: debe poder enviarse a un correo definido por el grupo mediante sitio de servicio SMTP. (ver sugerencias en el foro de Programación Web).
ACLARACIÓN en relación a validaciones:
Se debe evidenciar validaciones mediante html. Ej. max, min, email, etc.
Se debe evidenciar como mínimo las siguientes validaciones y curso de acción mediante JavaScript.
1- Login. Se debe validar un usuario y contraseña (por ahora hardcodear en variables los datos). Si el usuario ingresa correctamente las credenciales, se deberá navegar a la landing page. 
2- Registro de Usuario. Mediante JavaScript se debe validar  que la contraseña y el reingreso de la contraseña sean iguales. Si la validación tanto del formulario (html) como JavaScript pasa, entonces navegar a la página de login o inicio de sesión. 
Pasa las validaciones de html y css de la W3C. Links: https://validator.w3.org/ y [https://jigsaw.w3.org/css-validator/ ](https://jigsaw.w3.org/css-validator/%C2%A0);
Pasa las validaciones de Lighthouse. F12->Lighthouse.
Subir a producción el Frontend en GitHub Actions/Pages o en un hosting remoto
Backend
Creación de la base de datos. Entregar script de la base de datos.
Modelo de Caso de Uso de cada modularización.
CRUD de Producto o Servicio (Python, 1 mínimo),  y listados (de productos  por ejemplo).
Por consola mostrar listado de productos o servicios, alguna de las consulta deberá utilizar JOIN entre tablas
Diagrama de Clases, Modelo Relacional y DER ACTUALIZADOS
Todos los integrantes del equipo deberán colaborar con el proyecto mediante confirmaciones (commits) al código fuente y  tareas (issues) asignados. 
Solo se evaluará el código disponible en la rama main o master (entregable).

Con el fin de optimizar la organización de la distribución de las tareas, facilitar la comunicación grupal y obtener mejor rendimiento para lograr alcanzar el MVP, el equipo completo resuelve dividirnos en dos subequipos: Grupo 1(Ana, Claudia, Nadia), Grupo 2(Gabriel, Soledad, Yohana). 
Manteniendo los canales de comunicación habilitados para todos los integrantes a través de Whatsapp para consultas generales, en la plataforma Discord para revisión de la documentación, en Visual Studio Code extensión Live Share para estructura de Código, Google Drive para compartir la documentación editable y para la observación de la evolución del MVP en progreso en https://bookmatchbf.netlify.app/.
El equipo también acuerda que los commits solo tendrán un encabezado y un cuerpo a posteriori se implementará el pie de página.
por problemas varios el equipo N°1 trabajará desde la PC del integrante Claudia Farias, a fin de no descontinuar el avance del proyecto. 

### Se designa al equipo N°1 las siguientes tareas:
- crear formulario de login y registro
- crear el crud de producto o servicio con su listado
- galería de productos con sus respectivos detalles
### correcciones:
- "Estilos CSS, tienen uno por cada página, debería ser todo uno para conservar en todas el mismo estilo. El form de contacto no válida longitud de campos, iconos con Material design
- BACK: El script de creación de la DB esta bien, lo malo es el orden de creación, de utilizar el script tal cual está generaría error, Ej. usuario y ron de crear en ese orden la dependencia no permitiría realizar la creación, debe ser rol y luego usuario. La tabla Libros creo esta mal utilizada, es la que tiene los productos o es el detalle de venta, de ser lo primero no debe tener FK con compra, de ser lo segundo, hay que dar de alta cada libro cuando se lo va a vender... (incoherencia)
- "Documento IEEE830: Los requerimientos Funcionales deberían ser más, no solo registro y Login. El Sprint Backlog, no son tareas técnicas, se desprenden de los RF, y de las US (ver y vincular con planilla de US). Las ISSUES deben estar también vinculadas las TK con las US, son requerimientos del cliente
Faltan documentar Planning, las Review y la retrospectiva de cada Sprint. Hay Features commiteadas directamente al MAIN, y no develop".

### Se designa al grupo 2°:
- actualización del diagrama de clases, modelo relacional y DER
- modelo de caso de uso.
- control formulario de contactos
### corrección:
- "Documento IEEE830: Los requerimientos Funcionales deberían ser más, no solo registro y Login. El Sprint Backlog, no son tareas técnicas, se desprenden de los RF, y de las US (ver y vincular con planilla de US). Las ISSUES deben estar también vinculadas las TK con las US, son requerimientos del cliente
Faltan documentar Planning, las Review y la retrospectiva de cada Sprint. Hay Features commiteadas directamente al MAIN, y no develop".
Diagrama ER Flechas en dirección errónea.
