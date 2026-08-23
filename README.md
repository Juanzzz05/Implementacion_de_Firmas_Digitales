# Implementacion_de_Firmas_Digitales
implementación de Criptografía Asimétrica y Firma Digital usando Curvas Elípticas (ECDSA con SECP256R1 y SHA-256) en Python.

* **Algoritmo de Curva Elíptica:** SECP256R1 (NIST P-256).
* **Función Hash:** SHA-256.
* **Formato de Claves:** Certificados PEM (Traditional OpenSSL).
* **Funcionalidades:**
  1. Generación y serialización de clave privada y clave pública.
  2. Firma digital de archivos arbitrarios.
  3. Verificación de autenticidad e integridad del archivo firmado.
 
# ¿Cómo se usa?
Subes un archivo cualquiera en la parte de subir archivo a firmar, se firma y luego subes el archivo original y el archivo que se firmo y se verifica 
su autenticidad, es decir si es valido o invalido
