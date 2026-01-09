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