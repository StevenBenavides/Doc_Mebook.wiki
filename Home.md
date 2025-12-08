# Documentación Técnica del Proyecto: MEBOOK

| Metadatos | Detalle |
| :--- | :--- |
| **Última actualización** | `07/12/2025`  |
| **Desarrolladores** | Equipo Desarrollo MEBOOK (UTPL) |
| **Versión del Documento** | 1.0.0 |
| **URL Producción** | [aqui el link de ala pagina en produccion] |
| **URL Staging** | [aqui cuando este terminal va el link] |

---

## 📑 Tabla de Contenidos
1. [Resumen del Proyecto](#1-resumen-del-proyecto)
2. [Accesos y Credenciales](#2-accesos-y-credenciales)
3. [Arquitectura del Sistema](#3-arquitectura-del-sistema)
4. [Módulos y Funcionalidades](#4-módulos-y-funcionalidades)
5. [Roles y Permisos](#5-roles-y-permisos)
6. [Guía de Estilo](#6-guía-de-estilo-y-medios)
7. [Base de Datos](#7-base-de-datos-y-configuración-avanzada)


---

## 1. Resumen del Proyecto
**Descripción:**
MEBOOK es una plataforma web para la gestión sostenible de libros físicos usados en la ciudad de Loja. Su objetivo es centralizar la oferta dispersa y fomentar la economía circular mediante tres modalidades: **Venta, Donación e Intercambio**.

**Problema que resuelve:**
Soluciona la inexistencia de un canal formal para libros en desuso, conectando la oferta con la demanda estudiantil y evitando el desperdicio de material bibliográfico.

**Stack Tecnológico Sugerido:**
* **CMS:** WordPress (como framework base).
* **Lenguaje:** PHP.
* **Base de Datos:** MySQL.
* **Frontend:** HTML5/CSS3 Responsivo (Móvil/Tablet/Escritorio).

---

## 2. Accesos y Credenciales
> **⚠️ IMPORTANTE:** Credenciales gestionadas externamente por seguridad.

| Servicio | Usuario / Rol | Ubicación |
| :--- | :--- | :--- |
| **WordPress Admin** | `admin_mebook` | [Gestor de Contraseñas] |
| **MySQL (Actor)** | `db_user` | `wp-config.php` |
| **Administrador del Sistema** | R-AME | Gestión de usuarios y reportes |

---

## 3. Arquitectura del Sistema
El sistema se estructura para soportar la gestión de inventario personal y transacciones seguras.

### Personalización de Funciones (`functions.php` / Plugins)
* **Gestión de Inventario:** Lógica para que los usuarios puedan cambiar estados a "Reservado", "Vendido" o "Pausado" en tiempo real.
* **Sistema de Monetización:** Implementación de lógica para "Gemas" o "Créditos" virtuales para micro-transacciones.
* **Validación de Publicaciones:** Formulario estructurado que exige título, autor, estado y fotos reales (BLOB).

1.WooCommerce

<img width="945" height="307" alt="image" src="https://github.com/user-attachments/assets/01648460-8fd0-4ebc-9185-7f3228fc17c3" />

Utilizamos este plugin para nuestra tienda de libros y también por flexibilidad y al ser un plugin de código abierto nos ayuda a mantener los derechos de nuestra tienda de MeBook también sobre todo la facilidad de pago de la misma ya que nos ayuda con la conexión con las diferentes entidades financieras mas utilizadas.

2.User Registration & Membership

<img width="946" height="306" alt="image" src="https://github.com/user-attachments/assets/4ec9882f-d876-4e2b-b67f-7a5c74146af4" />

Con este plugin vamos a poder hacer los formularios necesarios para el registro y login de los usuarios para posterior mente con estos datos recaudados podremos hacer un apartado de "Mi cuenta" el cual también ya vienen incluido en este plugin lo que nos facilito este apartado de los registros en la base de datos. 

3.MeBook_Registro

Este plugin no se encuentra en el WordPress este se le creo desde 0 para poder hacer el registro de los libros para MeBook: es un módulo personalizado desarrollado para WordPress que permite a los usuarios publicar libros en la plataforma. Su característica principal es la integración con la **API de Google Books** para el autocompletado de metadatos (título, autor, descripción y portada) mediante el código ISBN, mejorando la experiencia de usuario (UX) y reduciendo errores de ingreso manual.

------------------------------------
Estructura del Plugin
------------------------------------

El plugin sigue el patrón de diseño estándar de WordPress y está compuesto por los siguientes archivos:

```bash
mebook-registro/
├── mebook-registro.php   # Controlador principal (Backend/PHP)
├── buscador.js           # Lógica del cliente y conexión API (Frontend/JS)
└── styles/
    └── styles.css        # Estilos visuales adaptables (Elementor-friendly)
```
------------------------------------
Arquitectura de la Base de Datos
------------------------------------

El sistema almacena la información en una tabla relacional independiente para no sobrecargar la tabla nativa wp\_posts.

**Esquema SQL de la tabla libros:**

```SQL
CREATE TABLE libros (
    id INT AUTO_INCREMENT PRIMARY KEY,
    titulo VARCHAR(255) NOT NULL,
    autor VARCHAR(255),
    descripcion TEXT,
    estado VARCHAR(50),         -- Ej: Nuevo, Usado
    imagen TEXT,                -- URL de la imagen
    precio DECIMAL(10, 2),      -- Formato monetario
    fecha_publicacion DATETIME DEFAULT CURRENT_TIMESTAMP
);
```
------------------------------------
Detalles de Implementación
------------------------------------

### Backend (PHP)

El archivo mebook-registro.php maneja la lógica del servidor:

*   **Shortcode API:** Registra el shortcode \[mebook\_formulario\] para renderizar la interfaz en cualquier página.
    
*   **Inyección SQL Segura:** Utiliza la clase global $wpdb y métodos preparados ($wpdb->insert) junto con funciones de sanitización (sanitize\_text\_field) para prevenir ataques XSS e Inyección SQL.
    
*   **Manejo de Imágenes:** Implementa media\_sideload\_image para descargar las portadas desde los servidores de Google y almacenarlas localmente en la biblioteca de medios de WordPress.
    
*   **Patrón Post-Redirect-Get:** Soluciona el problema de duplicidad de envíos al recargar la página. Tras un guardado exitoso, redirige al usuario a una URL limpia con un parámetro de estado (?mebook\_status=exito).

------------------------------------
Frontend (JavaScript)
------------------------------------

El archivo buscador.js gestiona la interactividad:

*   **Consumo de API REST:** Realiza peticiones asíncronas (fetch) al endpoint público de Google Books:GET https://www.googleapis.com/books/v1/volumes?q=isbn:{ISBN}
    
*   **Manipulación del DOM:** Escucha el evento click del botón de búsqueda, procesa la respuesta JSON y rellena automáticamente los campos del formulario (inputs y textarea).
    
*   **Validación:** Verifica la longitud del ISBN y maneja errores de red (catch) para informar al usuario si el libro no existe.

------------------------------------
Interfaz (CSS)
------------------------------------

El archivo styles.css utiliza un diseño "agnóstico":

*   Hereda tipografías del tema activo (compatible con Elementor).
    
*   Utiliza un diseño responsivo (Mobile-first) mediante Flexbox.
    
*   Estilos visuales limpios para inputs y botones con estados hover y focus.

------------------------------------

## 4. Módulos y Funcionalidades
Basado en el Resumen de Capacidades del Documento de Visión.

| Módulo | Descripción Técnica |
| :--- | :--- |
| **Gestión de Usuarios** | Registro, login seguro, edición de perfil (biografía, foto) y eliminación de cuenta. |
| **Gestión de Libros** | Soporte para tres clases de objetos: `LibroVenta`, `LibroDonacion`, `LibroIntercambio`. |
| **Motor de Búsqueda** | Filtrado avanzado por: Título, Autor, ISBN, Categoría, Estado Físico y Rango de Precios. |
| **Mensajería Interna** | Sistema de notificaciones y chat para negociación segura sin revelar teléfono inicialmente. |
| **Monetización** | Gestión de saldo de "Gemas" para usuarios. |

---

## 5. Roles y Permisos
Definición de actores según el documento.

| Rol | Capacidad |
| :--- | :--- |
| **Administrador (R-AME)** | Gestión total, ABM de usuarios, moderación de contenido, gestión de etiquetas/categorías y backups]. |
| **Usuario Remitente** | (Vendedor/Donante) Publicar libros, gestionar su inventario, editar estados. |
| **Usuario Destinatario** | (Comprador/Receptor) Buscar, filtrar, contactar y adquirir material. |

---

## 6. Guía de Estilo y Medios

### Requisitos de Imágenes 
* **Tipo:** Fotografías reales del producto (No portadas genéricas de internet).
* **Calidad:** Resolución suficiente para verificar el estado físico ("Nuevo", "Como Nuevo", "Muy Usado", "Usado", "Desgastado").
* **Validación:** El sistema debe prevenir la carga de imágenes rotas o de muy baja calidad.

### Interfaz 
* **Diseño:** Centrado en el usuario (15-60 años).
* **Tipografía:** Legible y clara.
* **Responsividad:** Adaptable a Celulares, Tablets y Escritorios.

---

## 7. Base de Datos y Configuración Avanzada
La manera en la que se va a trabajar el tema de la base de datos sera con los siguientes plugins:
* WPFORMS
<img width="592" height="185" alt="image" src="https://github.com/user-attachments/assets/0ea132df-abf6-4617-9d32-54b127b24b6c" />

Este plugin nos ayuda con los formularios para el ingreso de credenciales como el registro de usuarios o en para el apartado de contactanos nos ayuda a ingresar el nombre y apellido tambien su correo electronico el ecual se va a almacenar en la base de datos de Mebook que esta conectada.
Tambien sera necesario para la edicion del formulario el siguiente plugin:
* WPFORMDB
<img width="597" height="222" alt="image" src="https://github.com/user-attachments/assets/bb5a2315-64f4-41fd-bc6f-b115bfc0ab1b" />

Este otro plugin es el complemento que nos permite editar el formulario.


