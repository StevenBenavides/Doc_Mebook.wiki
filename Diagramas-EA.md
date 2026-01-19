<img width="1562" height="833" alt="image" src="https://github.com/user-attachments/assets/98ddc8b4-02bc-4da5-8240-725b8aff76f0" />

# 1. Diagrama de Contexto (Nivel 0)

[cite_start]El Diagrama de Contexto define los límites del **Sistema Web MeBook** y su interacción con las entidades externas, estableciendo el flujo de información de alto nivel necesario para la gestión sostenible de libros físicos en la ciudad de Loja[cite: 3, 39].

## 1.1 Descripción del Proceso Central
[cite_start]El **Sistema Web MeBook** actúa como un repositorio unificado y motor transaccional independiente[cite: 71, 98]. [cite_start]Su objetivo principal es digitalizar el inventario de libros disponibles en la comunidad para facilitar su clasificación, búsqueda y gestión bajo modelos de venta, donación o intercambio[cite: 39, 115].

## 1.2 Entidades Externas y Flujos de Datos

### A. Usuario (Lector / Estudiante)
[cite_start]Representa a los habitantes de Loja (15-60 años) que buscan alternativas económicas para adquirir material de lectura o desalojar sus bibliotecas de forma responsable[cite: 47, 55].
* [cite_start]**DatosLibro (Entrada):** Información proporcionada por el usuario (título, autor, estado físico e imágenes) para indexar el libro en la base de datos SQL[cite: 101, 140].
* [cite_start]**Notificaciones (Salida):** Alertas enviadas por el sistema sobre el estado de las publicaciones, mensajes de otros usuarios o confirmación de transacciones[cite: 80, 89].

### B. Administrador
[cite_start]Personal técnico encargado de asegurar la disponibilidad del servidor y la integridad del catálogo[cite: 55, 62].
* [cite_start]**GestionUsuarios (Entrada):** Acciones de control sobre las cuentas, permisos y moderación de contenidos para mantener una comunidad de confianza[cite: 47, 55].
* [cite_start]**Reportes (Salida):** Información analítica generada por el sistema sobre la actividad de los usuarios y estadísticas del inventario[cite: 55, 122].

### C. Google Books API
[cite_start]Servicio externo integrado para optimizar la carga de información y garantizar metadatos precisos[cite: 121, 158].
* [cite_start]**Consulta ISBN (Salida):** Petición enviada por MeBook utilizando el identificador único del libro para buscar registros externos[cite: 157].
* [cite_start]**Metadatos del Libro (Entrada):** Información recuperada (editorial, sinopsis, portadas de alta resolución) que se vincula automáticamente al registro local[cite: 157, 158].

---

## 1.3 Relación con los Objetivos del Negocio
[cite_start]Este diseño de contexto soporta directamente los pilares de **Economía Circular** y **Sostenibilidad** definidos en la visión del proyecto, al permitir que el material bibliográfico valioso no se deseche y sea accesible para quienes enfrentan altos costos educativos[cite: 39, 114].

<img width="1232" height="737" alt="image" src="https://github.com/user-attachments/assets/d0f1bd99-a9e1-4415-a4d1-6ec5fa93343e" />

---

## 2. Diagrama de Componentes (Patrón MVC)

[cite_start]El desarrollo de **MeBook** se basa en una arquitectura de capas siguiendo el patrón **Modelo-Vista-Controlador (MVC)**, lo que permite una separación clara de responsabilidades y facilita el mantenimiento[cite: 55].

### 2.1 Capa de Vista (MeBook View)
[cite_start]Esta capa gestiona la interacción directa con el usuario final, diseñada bajo un principio *Mobile-First*[cite: 101].
* **PublicarLibroView**: Componente principal para la interfaz de carga de libros.
* [cite_start]**Sub-componentes**: Incluye el `FormularioDatosLibro`, el módulo de `SubirImagen` (validación MIME), `BuscarISBN` y el sistema de `Notificacion` visual[cite: 169].

### 2.2 Capa de Control (MeBook Controller)
Actúa como intermediario, procesando la lógica de negocio y coordinando las peticiones entre la vista y el modelo.
* **LibroControler**: Orquestador principal de las operaciones de gestión de libros.
* **GoogleBookService**: Módulo encargado de la comunicación con la API externa para la validación de metadatos.
* [cite_start]**ValidarServicios**: Componente de seguridad que aplica reglas de negocio antes de la persistencia de datos[cite: 169].

### 2.3 Capa de Modelo (MeBook Model)
Gestiona la lógica de datos, la estructura de los objetos y la comunicación con el motor de base de datos.
* [cite_start]**LibroModel**: Define la estructura del objeto libro (Título, Autor, Precio, Estado)[cite: 101].
* [cite_start]**Modelos de Apoyo**: Incluye `CategoriaModel`, `EstadoLibroModel` y `UsuarioModel` para mantener la integridad referencial[cite: 176].
* [cite_start]**ConectarBD**: Componente encargado de la persistencia mediante una conexión segura a la base de datos **MySQL**[cite: 200, 214].

---

## 3. Relación con Requerimientos Técnicos
Esta arquitectura soporta directamente los siguientes objetivos del proyecto:
* [cite_start]**Escalabilidad**: El uso de componentes desacoplados permite añadir nuevas funcionalidades (como la economía virtual de *MeBokies*) sin afectar el núcleo del sistema[cite: 101, 140].
* [cite_start]**Seguridad**: La validación en la capa del Controlador previene inyecciones SQL y asegura que solo usuarios autenticados accedan a funciones sensibles[cite: 169, 176].
* [cite_start]**Interoperabilidad**: La integración del servicio de Google Books automatiza la captura de información, reduciendo errores manuales[cite: 82, 143].

---

## 4. Diagrama General de Casos de Uso (Overview)
[cite_start]Este diagrama presenta las funcionalidades principales del sistema y la interacción de los dos actores clave definidos en el Documento de Visión: el **Usuario** y el **Administrativo**[cite: 55, 62].

* [cite_start]**Actor Administrativo**: Tiene la responsabilidad de `Gestionar Sistema` y `Gestionar CuentaUsuario` para asegurar el mantenimiento operativo y la seguridad[cite: 55, 140].
* [cite_start]**Actor Usuario**: Participa activamente en el ciclo de vida del libro mediante los casos de uso `Gestionar Libro`, `Gestionar Publicaciones` y `Buscar Libros`[cite: 55].
* [cite_start]**Intersección**: Ambos actores interactúan con el núcleo del sistema, pero con diferentes niveles de privilegios y responsabilidades[cite: 140].

---

<img width="767" height="592" alt="image" src="https://github.com/user-attachments/assets/33e9bc77-61ea-45a3-b915-f041e759be0e" />

## 4.1 Escenario: Gestionar Sistema (Vistas Administrativas)
[cite_start]Detalla las funciones de control de alto nivel realizadas por el Administrador para garantizar la integridad de la plataforma[cite: 55, 122].

* **Gestionar Sistema (Caso de Uso Principal)**: Es el punto de entrada para la administración técnica.
* [cite_start]**Autenticar Administrador (include)**: Obliga a una verificación de identidad previa para acceder a funciones sensibles[cite: 101, 140].
* [cite_start]**Gestionar Roles de Usuario (include)**: Permite la asignación y control de permisos entre usuarios finales y personal administrativo[cite: 122, 140].
* [cite_start]**Gestionar Bases de Datos (extend)**: Funcionalidad adicional que permite la supervisión de la persistencia SQL y el mantenimiento de los registros de libros y usuarios[cite: 55, 122].

---

<img width="862" height="740" alt="image" src="https://github.com/user-attachments/assets/e0d34cf2-e636-49af-a17f-7efec40d0b5a" />

## 4.2 Escenario: Gestionar Usuario (Interacción con Datos)
[cite_start]Este escenario describe cómo el **Usuario** y el sistema (apoyado por el actor técnico **MySQL**) gestionan la información de perfil y las etiquetas del catálogo[cite: 122, 140].

* **Gestionar Datos de Usuario**: El usuario puede `Editar datos usuario` y `Buscar datos de usuario`.
* [cite_start]**Persistencia (MySQL)**: El actor MySQL interviene en la consulta y edición de datos, permitiendo `Mostrar Todos` los registros o `Filtrar por criterio`[cite: 101, 121].
* [cite_start]**IngresarEtiqueta**: El usuario (o administrador según el nivel de permiso) alimenta el sistema con nuevas etiquetas para organizar el catálogo de forma jerárquica[cite: 122, 140].

---

<img width="805" height="658" alt="image" src="https://github.com/user-attachments/assets/87c42d37-9bc9-4941-b8d8-e47182017a82" />

## 4.3 Escenario: Transacciones de Libros (Gestión de Publicaciones)
[cite_start]Representa el flujo de la "Segunda Vida de los Libros", permitiendo que los ejemplares físicos circulen en la comunidad[cite: 47, 98].

* **Gestionar Sistema (Contexto de Usuario)**: El usuario inicia el flujo para realizar una acción sobre un libro.
* [cite_start]**Transaccion (include)**: Se incluye obligatoriamente un proceso transaccional para formalizar el movimiento del libro[cite: 115, 140].
    * [cite_start]**VenderLibro (extend)**: Opción para transacciones económicas o mediante gemas virtuales[cite: 115, 125].
    * [cite_start]**DonarLibro (extend)**: Opción de entrega gratuita para fomentar la solidaridad estudiantil[cite: 115, 120].
    * [cite_start]**Intercambiar Libro (extend)**: Facilita el trueque directo entre usuarios[cite: 115, 120].
* [cite_start]**Ingresar DataLibros (include)**: Proceso obligatorio de carga de metadatos (autor, título, fotos) antes de habilitar cualquier transacción[cite: 101, 120].

---

<img width="698" height="697" alt="image" src="https://github.com/user-attachments/assets/92fc928f-8b2c-44d0-b54c-ce220f436604" />

## 4.4 Escenario: Búsqueda y Filtrado Especializado
[cite_start]Describe el proceso por el cual un usuario localiza material bibliográfico específico dentro de la plataforma[cite: 121, 140].

* [cite_start]**BuscaLibro (Caso de Uso Principal)**: Punto central de la experiencia de usuario para encontrar textos[cite: 121].
* [cite_start]**MostrarResultados (include)**: El sistema debe renderizar visualmente las coincidencias encontradas en la base de datos[cite: 176].
* [cite_start]**IngresarEtiqueta (include)**: La búsqueda utiliza las etiquetas pre-ingresadas para mejorar la precisión del motor[cite: 122, 140].
* [cite_start]**FiltrarPorTransaccion (include)**: Permite separar libros que están para venta, donación o intercambio[cite: 121, 140].
* [cite_start]**FiltrarPorEstado (extend)**: Funcionalidad opcional para buscar libros según su condición física (Nuevo, Usado, Muy Usado)[cite: 82, 140].