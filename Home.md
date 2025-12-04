# Documentación Técnica del Proyecto: MEBOOK

| Metadatos | Detalle |
| :--- | :--- |
| **Última actualización** | `19/11/2025`  |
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

---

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
Este pluging nos ayuda con los formularios para el ingreso de credenciales como el registro de usuarios o en para el apartado de contactanos nos ayuda a ingresar el nombre y apellido tambien su correo electronico el ecual se va a almacenar en la base de datos de Mebook que esta conectada.
Tambien sera necesario para la edicion del formulario el siguiente plugin:
* WPFORMDB
<img width="597" height="222" alt="image" src="https://github.com/user-attachments/assets/bb5a2315-64f4-41fd-bc6f-b115bfc0ab1b" />

