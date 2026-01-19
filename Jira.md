
# Gestión del Proyecto en Jira - MeBook

Para el desarrollo del sistema **MeBook**, se utilizó la metodología ágil y la herramienta **Jira** con el fin de garantizar un direccionamiento estratégico y un control riguroso del ciclo de vida del software. El proyecto se estructuró en **Épicas (Módulos)** y **Historias de Usuario** para dividir las responsabilidades entre los miembros del equipo y asegurar el cumplimiento de los requisitos fundamentales.

A continuación, se describen los módulos (Sprints/Épicas) finalizados:

## MEB-1: Gestión de Usuarios
Este módulo constituye el pilar de seguridad y personalización de la plataforma. Se enfocó en la creación de una identidad única para los habitantes de Loja que utilizan el sistema.
* **Historias de Usuario (1, 2 y 3):** Incluyeron el registro validado, la autenticación personalizada (bypass de WordPress nativo) y la creación de perfiles con metadatos específicos.

<img width="1091" height="492" alt="image" src="https://github.com/user-attachments/assets/f82994a1-7ef0-41e0-83a8-95a82b403f09" />

* **Estado:** FINALIZADA.

## MEB-2: Gestión de Libros
Módulo encargado de la lógica de inventario y la digitalización de los textos físicos.
* **Historias de Usuario (4, 5 y 6):** Cubrieron la implementación del formulario de carga de libros, la validación de campos obligatorios y la categorización por estado físico (Nuevo, Usado, Muy Usado).
* **Estado:** FINALIZADA.

## MEB-3: Tienda MeBook (Catálogo y UX)

<img width="1096" height="547" alt="image" src="https://github.com/user-attachments/assets/260db17a-198b-4b77-ad46-c6bbb7d1d001" />

En este apartado se trabajó la interfaz de cara al usuario y la experiencia de navegación (UX).
* **Funcionalidades Clave:**
    * Creación de la **Landing Page** informativa.
    * Actualización y personalización de plugins de registro.
    * Implementación de campos dinámicos para la visualización del catálogo.
* **Historias de Usuario (7, 8 y 9):** Enfocadas en la búsqueda avanzada y el diseño *Mobile-First*.
* **Estado:** FINALIZADA.

## MEB-4: Gestión Administrativa y Monetización

<img width="1086" height="403" alt="image" src="https://github.com/user-attachments/assets/1906f71b-fc2d-450d-90de-a66a1901d0d9" />

Este módulo finaliza la estructura de negocio del sistema, integrando el control técnico con la economía virtual.
* **Historias de Usuario (10 y 11):**
    * **Monetización:** Implementación del sistema de créditos o gemas virtuales (**MeBokies**) para facilitar transacciones sin barreras de pago reales en la fase inicial.
    * **Panel Administrativo:** Herramientas para que el administrador gestione etiquetas, supervise la base de datos MySQL y genere reportes operativos.
* **Estado:** FINALIZADA.

---

### Resumen de Ejecución
El uso de Jira permitió:
1. **Trazabilidad:** Cada requisito funcional (RF) del Documento de Visión se vinculó a una historia de usuario específica.
2. **Priorización:** Se aplicó el método **MoSCoW** para decidir qué funcionalidades eran críticas ("Must Have") para el lanzamiento.
3. **Colaboración:** División clara de tareas entre los roles de Desarrolladores y Diseñador UX/UI.