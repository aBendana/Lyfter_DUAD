# Proyecto Final: SpaceHub API 🏢

[Proyecto - SpaceHub Coworking · ExpressJS · Lyfter Learning](https://learning.lyfter.team/dashboard/duad/roadmap/expressjs/activity/proyecto-spacehub-coworking)

## Presentación del equipo 👋🏾

Hola,

Somos **SpaceHub**, una plataforma **B2B** que ayuda a empresas de coworking a gestionar sus sedes, espacios y reservas desde un único sistema centralizado. Operamos en cuatro ciudades y tenemos más de 200 empresas clientes que dependen de nuestra plataforma para administrar su día a día.

<!-- La actividad original incluye aquí una imagen (image.png). -->

Antes de contactarte, trabajamos varios meses con un equipo de desarrollo que se comprometió a construir nuestra **API** desde cero. El resultado no fue el esperado: entregaron código incompleto, con comportamientos incorrectos que encontramos durante las pruebas, y terminaron abandonando el proyecto antes de llegar a la mitad. No podemos empezar de cero porque ya perdimos demasiado tiempo y recursos. Lo que necesitamos ahora es a alguien que tome lo que dejaron, lo entienda, lo corrija y lo lleve a donde tiene que estar.

Nos han recomendado a vos como desarrollador con experiencia sólida en **Express.js** y construcción de **APIs REST** de producción. Esperamos que puedas hacer lo que el equipo anterior no pudo.

## 1. Contexto del proyecto 🏗️

Hoy en día, los administradores de nuestras sedes gestionan todo a través de planillas de cálculo y correos electrónicos. Esto genera errores constantes: reservas duplicadas, espacios mal asignados y miembros sin información actualizada sobre disponibilidad.

Necesitamos una **API** que sea la única fuente de verdad del sistema. Debe permitir que los miembros consulten y reserven espacios, y que los administradores gestionen el catálogo de espacios y las membresías. Todo desde un backend robusto, sin ningún tipo de interfaz visual por el momento.

## 2. Estado del proyecto heredado 🔧

El equipo anterior nos entregó un repositorio con código base sobre el que vas a trabajar. Tu trabajo empieza por entender lo que dejaron, identificar qué está mal y llevarlo al estado que los requisitos de este documento describen. El código creado por el equipo anterior lo puedes encontrar en este repositorio:

[GitHub - heapy2026/SpaceHub_Project](https://github.com/heapy2026/SpaceHub_Project)

### Lo que implementaron

- Registro e inicio de sesión con JWT
- Listado y detalle de espacios
- Creación de espacios
- Creación, listado, detalle y cancelación de reservas

### Lo que dejaron sin terminar

- Actualización de espacios
- Desactivación de espacios
- Gestión de membresías
- Panel GraphQL de analíticas de ocupación para administradores
- Suscripción con GraphQL para consulta de disponibilidad de espacios en tiempo real.

### Lo que encontramos durante las pruebas

Durante las pruebas internas identificamos comportamientos que no coinciden con lo que esperábamos. El equipo nos aseguró que "todo funcionaba", pero al usar el sistema encontramos varias situaciones problemáticas que detallamos a continuación.

- **Reservas duplicadas en el mismo espacio y horario.** Probamos reservar el mismo espacio dos veces en el mismo rango horario desde cuentas distintas. Ambas reservas se crearon sin ningún error. El sistema debería rechazar la segunda por conflicto de horario, pero no lo hizo en ninguna de nuestras pruebas.
- **El precio total de las reservas no tiene sentido.** Al revisar las reservas creadas, el campo de precio total mostraba valores completamente fuera de rango. Una reserva de dos horas en un espacio de $20 por hora mostraba un número de varios millones. El equipo no nos dio una explicación clara de dónde venía ese número.
- **Problemas de acceso entre usuarios.** Desde cuentas de miembros regulares pudimos ver reservas que pertenecían a otros usuarios del sistema. También notamos que ciertas operaciones que deberían ser exclusivas de administradores eran accesibles sin ninguna restricción. El equipo nos aseguró que la autenticación estaba implementada, pero el comportamiento no refleja los niveles de acceso que definimos en los requisitos.
- **Dudas sobre la seguridad del sistema.** Aunque el equipo implementó autenticación con JWT, nos quedan dudas sobre qué tan sólida es. No tenemos visibilidad sobre cómo se gestionan las credenciales internamente, y hay comportamientos del sistema de autenticación que no terminamos de entender. Pedimos que esta área se revise con especial atención.
- **Consulta de espacios en tiempo real.** Cuando el cliente quiere hacer una reservación, necesita ver mostrar la disponibilidad de cada espacio en tiempo real, y si se genera una reserva, que de forma inmediata vea que ese espacio ya no está disponible. Con REST eso implica múltiples requests encadenadas y over-fetching de datos que el cliente no necesita. Para ello nos indicaron que hicieron uso de GraphQL, no logramos hacer que funcionara, parece que solo devuelve los resultados una vez, más no en tiempo real.
- **Panel de analíticas de ocupación para administradores.** Los administradores necesitan métricas que cruzan todas las entidades del sistema: tasa de ocupación por sede y tipo de espacio, ingresos acumulados por período, membresías próximas a vencer y usuarios con mayor actividad de reservas. Nunca lo implementaron según lo acordado con GraphQL.

> **Nota:** Los problemas listados son los que logramos identificar durante nuestras pruebas. Es probable que haya otros aspectos del código que requieran revisión o corrección. Pedimos una auditoría completa antes de continuar con las funcionalidades pendientes.

## 3. Stack tecnológico ⚙️

El stack está definido por nuestro equipo de infraestructura y no cambia respecto a lo que el equipo anterior usó:

- **Runtime y framework:** Node.js con Express.js
- **Base de datos y ORM:** PostgreSQL con Prisma ORM
- **Pruebas automatizadas:** Bruno, el estándar interno de SpaceHub para pruebas de APIs
- **Documentación:** OpenAPI, toda API que construimos debe estar documentada bajo este estándar, es un requisito no negociable para el equipo de integraciones

El resto de decisiones técnicas, librerías auxiliares, estructura de carpetas y organización del código, quedan a tu criterio. Si necesitas refactorizar lo que dejó el equipo anterior para que el código sea mantenible, adelante.

## 4. Entidades del sistema 🗂️

A continuación describimos las entidades mínimas que el sistema debe manejar. El equipo anterior definió algunas en el esquema de Prisma, pero revisa que estén correctamente tipadas y que reflejen todos los atributos que los requisitos exigen.

### Usuario 👤

Representa tanto a los miembros que reservan espacios como a los administradores que gestionan el sistema.

**Atributos mínimos:**

- Identificador único
- Nombre completo
- Correo electrónico (debe ser único en el sistema)
- Contraseña (nunca debe almacenarse en texto plano)
- Rol (puede ser miembro o administrador)

### Espacio 🖥️

Representa un espacio físico disponible para reservar dentro de una sede.

**Atributos mínimos:**

- Identificador único
- Nombre del espacio
- Tipo (escritorio individual, sala privada o suite empresarial)
- Capacidad máxima de personas
- Precio por hora
- Sede o ubicación a la que pertenece
- Estado (activo o inactivo, los espacios inactivos no aparecen en búsquedas)

### Reserva 🎫

Representa la ocupación de un espacio por parte de un miembro en un rango de tiempo específico.

**Atributos mínimos:**

- Identificador único
- Referencia al usuario que realizó la reserva
- Referencia al espacio reservado
- Fecha y hora de inicio
- Fecha y hora de fin
- Estado (pendiente, confirmada o cancelada)
- Precio total (calculado a partir del precio por hora y la duración)

### Membresía 🪪

Representa el plan contratado por un usuario. Cada usuario tiene exactamente una membresía activa.

**Atributos mínimos:**

- Identificador único
- Referencia al usuario
- Tipo de plan (básico, pro o empresarial)
- Fecha de inicio
- Fecha de vencimiento

## 5. Modelado de datos 🔗

Las relaciones entre entidades son las siguientes:

- Un usuario puede tener múltiples reservas a lo largo del tiempo.
- Un espacio puede aparecer en múltiples reservas, pero nunca dos reservas activas pueden solaparse en el mismo espacio y rango horario.
- Cada usuario tiene exactamente una membresía activa. Una membresía no existe sin un usuario.

Estas relaciones deben estar correctamente definidas en el esquema de Prisma y aplicadas a la base de datos mediante migraciones. Revisá el esquema que dejó el equipo anterior antes de asumir que está correcto.

## 6. Autenticación 🔐

SpaceHub maneja dos niveles de acceso: miembros y administradores. El sistema debe garantizar que cada usuario solo pueda realizar las acciones que su rol permite.

La autenticación funciona de la siguiente manera:

- Al iniciar sesión, el sistema emite un token de acceso.
- SpaceHub usa el estándar JWT para todos sus tokens. Es el formato que esperan nuestros clientes y herramientas internas.
- Toda solicitud a un endpoint protegido debe incluir ese token en el encabezado `Authorization`.
- Las solicitudes sin token o con token inválido deben ser rechazadas con un error claro.
- Los endpoints de administración deben rechazar a usuarios con rol de miembro, aunque tengan un token válido.

El middleware de autenticación y el de verificación de roles deben ser reutilizables: no se repite la lógica en cada ruta.

## 7. Alcance funcional ⚙️

### Funcionalidades requeridas 🧑🏻‍💻

Los siguientes comportamientos describen cómo debe funcionar el sistema una vez que esté completo y corregido. Algunos ya tienen una implementación parcial en el código base heredado, otros deben construirse desde cero.

**Registro e inicio de sesión.** El sistema debe permitir que cualquier persona cree una cuenta proporcionando su nombre, correo electrónico y contraseña. Al iniciar sesión con credenciales válidas, el sistema emite un token JWT que el cliente debe enviar en todas las solicitudes posteriores que requieran autenticación.

**Consulta del catálogo de espacios.** Cualquier persona, sin necesidad de estar autenticada, debe poder consultar el catálogo de espacios activos y ver el detalle de un espacio individual. El sistema debe permitir filtrar los resultados por tipo de espacio, capacidad mínima y disponibilidad en una fecha determinada.

**Administración del catálogo de espacios.** Solo los administradores pueden crear nuevos espacios, modificar los datos de uno existente o desactivarlo. La desactivación no elimina el espacio del sistema ni su historial de reservas, simplemente deja de aparecer en los resultados de búsqueda.

**Creación de reservas.** Un usuario autenticado puede reservar un espacio indicando la fecha y hora de inicio y de fin. Antes de confirmar la reserva, el sistema debe verificar que el espacio esté disponible en ese rango horario. No puede haber dos reservas activas que se solapen sobre el mismo espacio.

**Consulta de reservas.** Un miembro autenticado puede consultar sus propias reservas, tanto el listado general como el detalle de una individual. Un administrador puede consultar todas las reservas del sistema, sin restricción de usuario.

**Cancelación de reservas.** Un miembro puede cancelar únicamente sus propias reservas. Un administrador puede cancelar cualquier reserva del sistema.

**Administración de membresías.** Solo los administradores pueden consultar el listado de membresías activas del sistema y actualizar el tipo de plan asignado a un usuario.

**Consulta unificada de espacios vía GraphQL.** El sistema debe exponer una suscripción GraphQL que permita consultar la disponibilidad de los espacios, mientras se mantenga conectado el cliente, debe ver en tiempo real si se realiza una reserva y un espacio deja de estar disponible.

## 8. Pruebas automatizadas 🧪

Bruno es la herramienta de pruebas estándar de SpaceHub. Toda API que se integre a nuestro ecosistema debe incluir una colección Bruno que el equipo de QA pueda ejecutar de forma autónoma.

**Requisitos de la suite:**

- Debe cubrir **todos** los endpoints de la API.
- Cada endpoint debe incluir **al menos dos casos: uno exitoso y uno que valide el comportamiento ante un error** (credenciales inválidas, recurso no encontrado, reserva en horario ocupado, etc.).
- Las pruebas deben poder ejecutarse desde la terminal con un único comando.
- La colección debe estar en la carpeta `bruno/` en la raíz del repositorio.

## 9. Documentación 📖

SpaceHub tiene un equipo de integraciones que consume todas nuestras APIs internas. El estándar de documentación de la empresa es **OpenAPI**, y es un requisito no negociable para aprobar la entrega.

**Requisitos de documentación:**

- Todos los endpoints deben estar documentados, incluyendo los parámetros esperados en la URL, el cuerpo de la solicitud y los posibles códigos de respuesta.
- La documentación debe ser **interactiva y accesible desde el navegador** al levantar el servidor.
- No se acepta documentación en formato de archivo estático solamente.

## 10. Restricciones 🚨

- No hay interfaz de usuario en este proyecto. La API es el producto final.
- La lógica de negocio no puede duplicarse entre rutas mediante copy-paste. Si dos endpoints comparten comportamiento, ese comportamiento debe estar abstraído.
- Todos los errores deben retornar siempre una respuesta en formato JSON. Nunca texto plano ni HTML.
- El servidor debe poder iniciarse con un único comando desde la raíz del proyecto.
- Las variables sensibles, como las credenciales de base de datos y la clave secreta del JWT, deben gestionarse mediante variables de entorno. No deben aparecer en el código fuente ni en el repositorio. El proyecto debe incluir un archivo `.env.example` con todas las variables necesarias y valores de ejemplo.
- No se deben subir archivos sensibles al repositorio. Incluí un `.gitignore` apropiado.

## 11. Entrega final 📩

El punto de partida es el repositorio con el código base del equipo anterior. Vas a trabajar sobre ese código:

[GitHub - heapy2026/SpaceHub_Project](https://github.com/heapy2026/SpaceHub_Project)

**Haz un fork de ese repositorio y trabaja sobre tu copia. No clones directamente sin forkear.**

- Repositorio en GitHub con el código completo del proyecto (fork del repositorio base con tu trabajo encima).
- Un archivo `README.md` con instrucciones claras para instalar dependencias, configurar variables de entorno y levantar el servidor.
- La colección Bruno incluida en el repositorio y lista para ejecutarse.
- La documentación OpenAPI accesible automáticamente al levantar el servidor.
