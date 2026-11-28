# Sistema Administrativo Filey

# PD6

Con base en las instrucciones  utilizar como base el ejercicio del PD5 de Stands

Considerar la siguiente funcionalidad.

Incluir una funcionalidad para administrar los pagos de reservaciones. Cada editorial tiene un costo total de reservación a cubrir antes de una fecha límite, y podrá ir realizando pagos parciales (abonos) al total. El total deberá cubrirse antes de la fecha límite. El sistema deberá registrar cada pago parcial asociado a la reservación de una editorial.

El sistema debe contar con funcionalidad para:
Registro de pagos por cada reservación de cada editorial.
Lista de pagos realizados en un mes específico.
Lista de pagos realizados para una reservación de una Editorial en específico.

Enviar el URL donde se encuentra esta actividad que incluya:
Documentación de lo implementado
Código
Uso de patrón MVC + BD (CRUD)
Diagrama de clases donde se muestre la separación de conexiones y operaciones en la BD incluyendo PAGOS
Diagrama de Entidad-Relación (Stands, Editorial y Reservación y PAGOS.)
Implementar JDBC para hacer lecturas de las Entidades Stands, Editorial y Reservación y PAGOS.
Indicar de forma clara y completa la estrategia para la división de las operaciones de CRUD con respecto a la nueva entidad PAGOS. Indicar si hubo algún cambio en las relaciones o entidades consideradas hasta el momento.
Indicar que EXCEPCIONES considera el paquete, dónde se colocaron y los argumentos de las clases que las disparan.

El main() debe mostrar que es posible la conexión a la BD y presentar las operaciones para cada una de las entidades del sistema y agregando las operaciones para PAGOS.

Video que explique el DISEÑO para el sistema que considera las entidades de Stands, Editorial, Reservación y PAGOS presentando el detalle de las capas. Uso del patrón MCV + capa de BD +Excepciones.
Video de máximo 5 minutos.
Incluir el URL en el repo (asegurar que hay acceso)

NOTA: Este será un ejercicio requerido para realizar una modificación en la siguiente clase. En caso de NO contar con el ejercicio y envío correspondiente no se podrá realizar el siguiente.


# Video
https://alumnosuady-my.sharepoint.com/:v:/g/personal/a25216423_alumnos_uady_mx/IQCHYvnDH5RTR7Bth1BX4XodAXeMADq6s5AxV9P6g3ourcY?e=cPRoHd

# Requisitos

Requisitos Funcionales (RF) 

RF-01. Gestión de Conexión a Base de Datos: El sistema debe establecer, comprobar y validar una conexión activa con la base de datos relacional (H2) mediante JDBC usando parámetros externalizados en db.properties y gestionados a través de ConexionBD y Configuracion.

RF-02. Gestión de Stands: El sistema debe permitir consultar, listar, registrar y actualizar stands y su estado (EstadoStand), reconstruyendo instancias de Stand desde la base de datos mediante StandDAO y StandController.

RF-03. Gestión de Editoriales: El sistema debe permitir consultar, listar, registrar y administrar editoriales en la base de datos y mapearlas a objetos Editorial mediante EditorialDAO y EditorialController.

RF-04. Gestión de Reservaciones, Costo Total y Fecha Límite: El sistema debe permitir crear y administrar reservaciones de stands asociadas a una editorial, contemplando el costo total de la reservación y una fecha límite de pago, validando reglas de negocio y conflictos de disponibilidad/asignación mediante ReservacionDAO, ReservacionController y ConflictoReservacionException.

RF-05. Gestión de Pagos Parciales (Abonos): El sistema debe permitir registrar pagos parciales (abonos) asociados a la reservación de una editorial, validando montos, saldo pendiente y fecha/plazo respecto a la fecha límite establecida, mediante el modelo de pago correspondiente, PagoDAO y PagoController.

RF-06. Consultas y Listados de Pagos: El sistema debe permitir consultar:El historial/lista de pagos realizados para una reservación de una editorial en específico.La lista de pagos realizados en un mes específico.

RF-07. Procesamiento y Lógica de Negocio en Controladores: El sistema debe delegar la lógica operativa, cálculos de saldo/plazos y validaciones a las clases del paquete controlador (StandController, EditorialController, ReservacionController, PagoController y NotificacionController), manteniendo las clases del paquete modelo enfocadas en los datos y el estado del dominio.

RF-08. Gestión de Notificaciones a Editoriales: El sistema debe contar con NotificacionController para procesar y emitir notificaciones o avisos vinculados a operaciones, reservaciones o pagos/vencimientos de las editoriales.

RF-09. Inicialización y Carga de Esquema SQL: El sistema debe ejecutar scripts SQL (schema.sql y datos.sql) mediante InicializadorBD para crear la estructura de tablas (incluyendo la tabla de pagos y los campos de costo total y fecha límite) y cargar los datos iniciales.

RF-10. Verificación en Main.java y Menú Interactivo en Consola: Al ejecutar Main.java, el sistema debe comprobar/demostrar que es posible la conexión a la base de datos, inicializar el esquema y presentar en ConsolaVista las operaciones disponibles para cada entidad del sistema (Stands, Editoriales, Reservaciones y Pagos), mostrando resultados y mensajes de error.

RF-11. Manejo de Excepciones del Dominio: El sistema debe controlar errores operativos, de validación, de duplicidad, de inexistencia, de conflicto o de reglas de pago mediante excepciones específicas en el paquete excepciones (FileyException, ValidacionException, RegistroDuplicadoException, RegistroNoEncontradoException, ConflictoReservacionException y las que apliquen a pagos), documentando dónde se lanzan y qué argumentos reciben sus constructores.

Requisitos No Funcionales (RNF)

RNF-01. Arquitectura en Capas (MVC / DAO / Excepciones): El código fuente debe mantenerse organizado en paquetes diferenciados (modelo, vista, controlador, bd y excepciones), separando presentación, lógica de negocio, acceso a datos y manejo de errores.

RNF-02. Desacoplamiento y Estrategia CRUD con Patrón DAO: El acceso a datos debe encapsularse en clases DAO (StandDAO, EditorialDAO, ReservacionDAO, PagoDAO) para aislar JDBC y SQL del resto de las capas, definiendo de forma clara la estrategia de división de operaciones CRUD para PAGOS y explicitando si hubo cambios en las entidades o relaciones existentes.

RNF-03. Lecturas JDBC en Todas las Entidades: El acceso a datos mediante JDBC debe soportar operaciones de lectura para las cuatro entidades principales (Stands, Editorial, Reservacion y PAGOS).

RNF-04. Estándar de Conectividad y Scripts SQL: La persistencia debe implementarse mediante JDBC sobre H2, con configuración desacoplada en db.properties y scripts SQL externos (schema.sql y datos.sql).

RNF-05. Externalización de Configuración y Credenciales: Los parámetros de conexión y configuración no deben ir fijos dentro de la lógica de negocio, sino externalizados en db.properties y leídos mediante Configuracion / ConexionBD.

RNF-06. Integridad de Recursos de Base de Datos: El sistema debe cerrar adecuadamente conexiones, sentencias y resultados (Connection, PreparedStatement, ResultSet) tras las operaciones JDBC para evitar fugas de recursos o bloqueos.

RNF-07. Documentación Técnica, Diagramas y Entrega en Repositorio: El repositorio vinculado en GitHub debe contar con URL accesible y documentación completa en README.md y docs/ que incluya:Explicación de la implementación y el uso de MVC + BD (CRUD).Estrategia de división CRUD para PAGOS y análisis de cambios en entidades/relaciones.Detalle de excepciones del paquete excepciones (ubicación de lanzamiento y argumentos).Diagrama de clases (diagrama_clases.dot / diagrama_clases.png) mostrando la separación de conexiones y operaciones en BD e incluyendo PAGOS.Diagrama Entidad-Relación (diagrama_er.dot / diagrama_er.png) con Stands, Editorial, Reservacion y PAGOS.

RNF-08. Compatibilidad de Entorno y Gestión de Dependencias: El proyecto debe gestionarse con Apache Maven (pom.xml) para resolver dependencias y compilar/ejecutar de forma reproducible en Visual Studio Code.RNF-09. Coherencia de Tipos de Datos entre SQL y Java: El esquema relacional en schema.sql debe emplear tipos de datos compatibles con los tipos en Java (incluyendo montos/costos y fechas para el control de plazos y pagos mensuales) para evitar pérdidas de precisión o errores de mapeo.   


# Diagrama-Clases 
<img width="4247" height="1270" alt="diagrama_clases" src="https://github.com/user-attachments/assets/f3970738-15e5-4a9f-bb4d-b0c416387312" />


# Diagrama Relacion-Entidad
<img width="1352" height="426" alt="diagrama_er" src="https://github.com/user-attachments/assets/ce20e57d-1cbd-4f01-a63e-cad24d57cdd6" />

