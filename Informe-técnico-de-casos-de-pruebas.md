# INFORME TÉCNICO: PENTEST DEL SISTEMA WEB MEBOOK

**Elaborado por:** Sergi Montaño Galarza  
**Tipo de prueba:** Caja Negra  
**Entorno:** Académico – Exposición temporal mediante ngrok  
**CMS evaluado:** WordPress  
**Fecha:** Enero 2026

---

## 1. Introducción
El presente informe documenta las pruebas de seguridad realizadas sobre la aplicación **MeBook**, expuesta temporalmente mediante ngrok con fines académicos. Las pruebas se realizaron bajo un enfoque de **caja negra**, utilizando únicamente la URL pública del sistema, sin acceso al código fuente ni al servidor.

## 2. Alcance y metodología
Se realizaron pruebas de reconocimiento, análisis de configuración, autenticación y validación de formularios. No se ejecutaron ataques destructivos ni automatizados agresivos, manteniendo un enfoque controlado y ético.

## 3. Tecnologías identificadas
Mediante inspección manual y comandos de reconocimiento se identificaron las siguientes tecnologías:

| Componente | Versión / Detalle |
| :--- | :--- |
| **IP ngrok** | 192.188.50.150 |
| **Servidor web** | Apache 2.4.58 |
| **OpenSSL** | 3.1.3 |
| **PHP** | 8.2.12 |
| **CMS** | WordPress |
| **Plugin/Framework** | Elementor 3.33.2 |

## 4. Reconocimiento y estructura
Se identificaron los siguientes formularios:
* Login
* Registro de usuarios
* Publicación de libros

Durante el reconocimiento de rutas:
* `/wp-admin`, `/wp-login.php` y `/wp-content` no cargaron correctamente.
* `/wp-includes` **permitió acceso directo** al listado de archivos internos del CMS, exponiendo la estructura interna del sistema.

> [!CAUTION]
> Este comportamiento representa una vulnerabilidad de **divulgación de información (Information Disclosure)**, ya que un atacante puede obtener conocimiento sobre la arquitectura interna del CMS.

## 5. Análisis de encabezados de seguridad
Se revisaron los encabezados HTTP y se detectó la ausencia de los siguientes:
* `Content-Security-Policy`
* `X-Frame-Options`
* `X-Content-Type-Options`
* `Strict-Transport-Security`

La ausencia de estos encabezados incrementa el riesgo de ataques como clickjacking, XSS y sniffing de contenido.

## 6. Autenticación y control de acceso
### Enumeración de usuarios
Se realizaron pruebas utilizando:
1.  Usuario real + contraseña incorrecta.
2.  Usuario inexistente + contraseña arbitraria.

El sistema respondió con el mismo mensaje genérico: *"Usuario o contraseña incorrectos"*, y con tiempos de respuesta similares (~4 segundos), lo cual indica que **no existe enumeración de usuarios**.

### Inyección SQL
Se probó el payload: `' OR '1'='1`. El sistema no permitió el acceso y devolvió un error, indicando que no existe una vulnerabilidad de inyección SQL evidente en el login.

## 7. Validación de formularios
En los formularios de texto se introdujeron payloads XSS como:
* `<script>alert(1)</script>`
* `<img src=x onerror=alert(1)>`

Los valores fueron almacenados como texto plano sin ejecutarse, lo que indica que no existe XSS reflejado o almacenado, pero sí una sanitización básica. En campos como título y autor, el sistema restringió correctamente la entrada a solo caracteres alfabéticos.

## 8. Manipulación de parámetros (Hallazgo principal)
Mediante **Burp Suite** se interceptó la petición POST del formulario “Publicar libro”. Se identificó que parámetros restringidos en la interfaz (como categoría y estado) podían ser modificados manualmente desde la petición interceptada.

El servidor aceptó dichos valores manipulados y los almacenó directamente en la base de datos, evidenciando **falta de validación del lado servidor**.

* **Clasificación OWASP Top 10:** A01 – Broken Access Control.
* **Tipo:** Parameter Tampering / Client-Side Validation Bypass.
* **Impacto:** Un atacante podría alterar la lógica del sistema, modificar estados de publicación y comprometer la integridad de los datos.

## 9. Herramientas utilizadas
* Kali Linux
* Burp Suite Community
* Firefox
* curl

## 10. Conclusiones
Las pruebas realizadas evidencian configuraciones inseguras y una vulnerabilidad crítica de control de acceso en el módulo de publicación de libros. Aunque no se identificaron inyecciones o XSS explotables, la confianza excesiva en la validación del lado cliente representa un riesgo significativo. Se recomienda fortalecer la validación del lado servidor y aplicar medidas de seguridad propias del CMS WordPress.




# INFORME TÉCNICO: PENTEST DE CÓDIGO FUENTE (CAJA BLANCA)

**Elaborado por:** Sergi Montaño Galarza  
**Tipo de prueba:** Caja Blanca  
**Entorno:** Académico  
**CMS evaluado:** WordPress  
**Fecha:** Enero 2026

---

## 1. Introducción
El presente informe documenta las pruebas de seguridad realizadas bajo un enfoque de **caja blanca** sobre dos plugins desarrollados internamente para una aplicación WordPress. En esta fase se contó con acceso completo al código fuente, permitiendo un análisis detallado de la lógica interna y controles de seguridad.

## 2. Alcance
Las pruebas se limitaron exclusivamente a los siguientes componentes:
* **Plugin de Publicación de Libros**
* **Plugin de Landing Page (Sobre Nosotros)**

*Nota: No se evaluó el núcleo (core) de WordPress ni plugins de terceros.*

## 3. Metodología
Se realizó un **análisis estático de código fuente (SAST)**, revisando específicamente:
* Validación y sanitización de entradas.
* Mecanismos de control de acceso.
* Protección contra Cross-Site Request Forgery (CSRF).
* Manejo de datos provenientes de APIs externas.

---

## 4. Plugin "Publicar Libros"
### Funcionalidad
Este componente permite registrar libros mediante un formulario y autocompletar metadatos consumiendo la API de Google Books.

### Hallazgos de Seguridad
Tras el análisis del código, se identificaron las siguientes debilidades:
* **Confianza excesiva en datos del cliente:** La lógica asume que los datos llegan limpios desde el navegador.
* **Falta de validación del lado servidor:** Los campos no se verifican una vez recibidos por el script de procesamiento.
* **Ausencia de protección CSRF:** No se implementan *nonces* de WordPress para validar el origen de las peticiones.
* **Falta de verificación de roles:** Cualquier usuario autenticado (o incluso no autenticado, dependiendo de la ruta) podría ejecutar acciones reservadas.
* **Riesgo potencial de XSS almacenado:** Los datos se guardan en la base de datos sin un proceso de filtrado previo.

### Clasificación OWASP Top 10
* **A01:** Broken Access Control
* **A03:** Injection
* **A05:** Security Misconfiguration

---

## 5. Plugin "Landing Page"
### Funcionalidad
Carga contenido informativo mediante una arquitectura MVC utilizando el *slug* de una página específica.

### Evaluación
Este plugin presenta un **bajo riesgo** de seguridad debido a que:
* No interactúa con la base de datos para operaciones de escritura.
* No procesa formularios de usuario.
* Su superficie de ataque es mínima al ser meramente informativo.

---

## 6. Relación Caja Negra y Caja Blanca


Existe una correlación directa entre ambas fases: las vulnerabilidades detectadas en el análisis de código (Caja Blanca) explican técnicamente por qué se pudieron manipular parámetros y omitir validaciones durante las pruebas externas (Caja Negra). La falta de validación en el backend es la causa raíz de los hallazgos previos.

---

## 7. Recomendaciones
Para mitigar los riesgos identificados, se sugiere:
1.  **Validar entradas en backend:** Nunca confiar en la validación de JavaScript/HTML.
2.  **Sanitización y Escape:** Utilizar funciones nativas como `sanitize_text_field()` y `esc_html()`.
3.  **Implementar Nonces:** Añadir `wp_create_nonce()` y `wp_verify_nonce()` en todos los formularios.
4.  **Verificar permisos:** Utilizar `current_user_can()` antes de procesar cualquier cambio en el sistema.

## 8. Conclusiones
El **Plugin de Publicación de Libros** presenta vulnerabilidades críticas que comprometen la integridad del sitio y deben corregirse prioritariamente. Por el contrario, el **Plugin de Landing Page** mantiene una postura de seguridad aceptable debido a su simplicidad funcional.