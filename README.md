Módulo 3 – Reconocimiento Pasivo y Activo Básico
Curso: Hacking Ético / Ciberseguridad

Este repositorio contiene el desarrollo de la Tarea 3 del Módulo 3, enfocada en técnicas básicas de reconocimiento en ciberseguridad, incluyendo OSINT, Google Dorks, investigación en GHDB y análisis visual de infraestructura con Maltego.

El objetivo de esta práctica es comprender cómo se puede obtener información pública de sistemas y organizaciones, y cómo esta información puede representar posibles exposiciones de seguridad.

Parte 1 – Reconocimiento Pasivo con Google Dorks

En esta sección se realizaron búsquedas utilizando Google Dorks, que son operadores avanzados de búsqueda que permiten encontrar información específica indexada por Google.

Los siguientes dorks fueron utilizados durante la investigación:
site:github.com "port scanner python"
filetype:pdf "seguridad informática"
inurl:admin login
intitle:"index of" backup
"confidential document"
filetype:xls OR filetype:xlsx "empleados"
site:github.com hacking -tutorial

Para cada búsqueda se analizó:

El dork utilizado

Qué tipo de información se encontró

Si la información representa un posible riesgo de seguridad

Captura de pantalla de los resultados obtenidos

Ejemplos de análisis

1. site:github.com "port scanner python"
Busca repositorios de GitHub que contengan proyectos relacionados con escáneres de puertos desarrollados en Python.

2. filetype:pdf "seguridad informática"
Permite encontrar documentos PDF relacionados con seguridad informática publicados en internet.

3. inurl:admin login
Busca páginas cuya URL contiene la palabra admin, lo cual puede indicar la presencia de paneles de administración.

4. intitle:"index of" backup
Permite encontrar directorios abiertos en servidores web que contienen archivos de respaldo.

5. "confidential document"
Busca documentos que contengan exactamente esa frase, lo que puede indicar información sensible.

6. filetype:xls OR filetype:xlsx "empleados"
Busca hojas de cálculo que contengan información relacionada con empleados.

7. site:github.com hacking -tutorial
Busca contenido relacionado con hacking en GitHub excluyendo resultados que contengan la palabra tutorial.

Objetivo

Comprender cómo la información pública puede quedar expuesta en internet debido a configuraciones incorrectas o publicación accidental de archivos.

Parte 2 – Investigación en GHDB (Google Hacking Database)

En esta sección se investigaron Google Dorks dentro de la base de datos GHDB de Exploit Database.

Se analizaron los siguientes dorks:

1. pwd.db

Qué busca:
Archivos llamados pwd.db que pueden estar expuestos públicamente en internet.

Qué tipo de exposición detecta:
Posible exposición de contraseñas o hashes de contraseñas almacenados en archivos accesibles públicamente.

Categoría:
Files Containing Passwords

2. "login":

Qué busca:
Páginas que contienen formularios o portales de inicio de sesión.

Qué tipo de exposición detecta:
Páginas de autenticación expuestas públicamente, como portales de acceso o paneles de login.

Categoría:
Pages Containing Login Portals

3. intitle:"index of" "includes"

Qué busca:
Directorios abiertos en servidores web que contienen la palabra includes, lo que puede indicar la presencia de archivos internos del sistema.

Qué tipo de exposición detecta:
Directorios sensibles expuestos que pueden contener archivos de configuración o información interna.

Categoría:
Sensitive Directories

Parte 3 – Maltego (Mapa Visual de Infraestructura)

En esta práctica se utilizó Maltego, una herramienta de análisis OSINT que permite visualizar relaciones entre diferentes elementos de infraestructura digital como dominios, direcciones IP, servidores DNS y ubicaciones geográficas.

Se realizaron dos mapas visuales (grafos) para analizar la infraestructura de diferentes dominios.

Dominio 1: google.com

Para este dominio se realizó el siguiente proceso:

Creación de un nuevo grafo en Maltego.

Se agregó el dominio google.com como entidad inicial.

Se ejecutaron los siguientes transforms:

Domain → DNS

DNS → IP

IP → Location

Esto permitió visualizar cómo el dominio se conecta con sus registros DNS, las direcciones IP asociadas y las ubicaciones geográficas de los servidores.

Dominio 2: roboticamexicana.org

También se realizó un segundo análisis utilizando el dominio: roboticamexicana.org

Se siguieron los mismos pasos:

Creación de un nuevo grafo en Maltego.

Agregar el dominio roboticamexicana.org.

Ejecutar los transforms:

Domain → DNS

DNS → IP

IP → Location

Esto permitió observar las conexiones entre el dominio, los registros DNS, las direcciones IP y la ubicación aproximada de los servidores.

Parte 4 – Reflexión
Diferencia entre reconocimiento pasivo y activo

El reconocimiento pasivo consiste en recopilar información sin interactuar directamente con el sistema objetivo, utilizando fuentes públicas como motores de búsqueda, documentos públicos o redes sociales. En cambio, el reconocimiento activo implica interactuar directamente con el sistema, por ejemplo mediante escaneos de red o análisis de servicios.

¿Por qué el reconocimiento sin autorización puede ser ilegal?

El reconocimiento sin autorización puede ser ilegal porque implica analizar sistemas que pertenecen a otras personas u organizaciones sin su permiso. Muchas leyes de delitos informáticos protegen la seguridad y privacidad de los sistemas digitales.

¿Qué aprendí sobre la exposición de información?

Aprendí que mucha información puede estar disponible públicamente en internet sin que las organizaciones lo sepan. Las búsquedas avanzadas pueden revelar documentos, directorios o páginas sensibles, lo que demuestra la importancia de configurar correctamente los sistemas.
