Especificación de Requisitos de Software (SRS) - Plataforma de Apuntes

Versión: 1.1
Fecha: 20 de Octubre de 2025
Autor: Oviedo Alejo

1. Introducción

1.1. Propósito del Documento

Este documento define los requisitos funcionales y no funcionales para la "Plataforma de Apuntes". Su objetivo es servir como una guía unificada para el equipo de desarrollo, asegurando que el producto final cumpla con los objetivos del proyecto y las expectativas de los usuarios.

1.2. Alcance del Proyecto

El proyecto consiste en el desarrollo de una aplicación web que funcionará como un repositorio centralizado de material de estudio para estudiantes universitarios de la provincia de Córdoba. La plataforma permitirá a los usuarios registrados subir, descargar y organizar documentos académicos por carrera y materia, fomentando un entorno de colaboración estudiantil.

1.3. Definiciones, Acrónimos y Abreviaturas

SRS: Especificación de Requisitos de Software.

UI: Interfaz de Usuario.

API: Interfaz de Programación de Aplicaciones.

CRUD: Crear, Leer, Actualizar, Borrar (Create, Read, Update, Delete).

MVP: Producto Mínimo Viable.

2. Descripción General

2.1. Perspectiva del Producto

La plataforma será un sistema web autocontenido, compuesto por un frontend (React), un backend (API REST con Node.js) y una base de datos (PostgreSQL). Se integrará con un servicio de almacenamiento en la nube (ej. AWS S3) para la gestión de archivos pesados. El sistema está diseñado para ser escalable y mantenible.

2.2. Actores Principales

Estudiante (Usuario Registrado): Actor principal que puede iniciar sesión, gestionar su perfil, subir material de estudio y valorar publicaciones.

Visitante (Usuario No Registrado): Actor que puede navegar, visualizar la estructura de carreras/materias y descargar contenido.

3. Requisitos Específicos

3.1. Requisitos Funcionales

RF-01: Gestión de Cuentas de Usuario

RF-01.1: El sistema deberá permitir a los Visitantes registrarse creando una cuenta con nombre completo, email y contraseña.

RF-01.2: El sistema deberá permitir a los Estudiantes iniciar y cerrar sesión de forma segura.

RF-01.3: El sistema deberá permitir a un Estudiante asociar su perfil a una o más carreras.

RF-02: Gestión de Documentos

RF-02.1: El sistema deberá permitir a los Estudiantes subir archivos (PDF, DOCX, JPG, etc.).

RF-02.2: Al subir un archivo, el Estudiante deberá poder asociarlo a una materia específica y añadir un título y descripción.

RF-02.3: El sistema deberá permitir a todos los usuarios descargar los documentos disponibles.

RF-03: Navegación y Búsqueda

RF-03.1: El sistema deberá permitir a todos los usuarios navegar por el contenido a través de una jerarquía de Carrera > Materia.

RF-03.2: El sistema deberá proveer una funcionalidad de búsqueda simple que permita encontrar documentos por su título.

RF-04: Interacción y Calificación

RF-04.1: El sistema deberá permitir a los Estudiantes valorar los documentos subidos por otros usuarios (ej. con un sistema de "me gusta").

3.2. Requisitos No Funcionales

RNF-01: Usabilidad

RNF-01.1: La interfaz de usuario deberá ser intuitiva, limpia y responsiva (adaptable a dispositivos móviles y de escritorio).

RNF-02: Rendimiento

RNF-02.1: El tiempo de carga de las páginas principales no deberá exceder los 3 segundos en una conexión de internet estándar.

RNF-02.2: Las descargas de archivos deberán iniciarse en menos de 5 segundos tras la solicitud del usuario.

RNF-03: Seguridad

RNF-03.1: Las contraseñas de los usuarios deberán ser almacenadas en la base de datos utilizando un algoritmo de hash seguro (ej. bcrypt).

RNF-03.2: La comunicación entre el cliente y el servidor deberá estar cifrada mediante HTTPS.

RNF-03.3: Solo los usuarios autenticados (Estudiantes) podrán subir documentos y valorar publicaciones. La descarga de documentos será de acceso público.

RNF-04: Escalabilidad

RNF-04.1: La arquitectura deberá ser capaz de soportar un incremento del 50% en el número de usuarios y documentos durante el primer año sin degradación significativa del rendimiento.

4. Casos de Uso

A continuación se describen los casos de uso principales para el MVP del sistema.

CU-01: Registrar nuevo usuario

Actor Principal: Visitante

Resumen: El usuario completa un formulario con sus datos (nombre, email, contraseña) y el sistema crea una nueva cuenta de Estudiante.

CU-02: Iniciar sesión

Actor Principal: Visitante

Resumen: El usuario provee sus credenciales (email, contraseña). El sistema las valida y le otorga acceso como Estudiante.

CU-03: Explorar material de estudio

Actor Principal: Ambos

Resumen: El usuario navega por la lista de carreras, selecciona una, luego una materia, y visualiza la lista de documentos disponibles.

CU-04: Subir un documento

Actor Principal: Estudiante

Resumen: El Estudiante selecciona un archivo de su dispositivo, completa los metadatos (título, materia) y lo publica en la plataforma.

CU-05: Descargar un documento

Actor Principal: Ambos

Resumen: El usuario encuentra un documento de interés y hace clic en un botón para descargarlo a su dispositivo.

CU-06: Buscar un documento

Actor Principal: Ambos

Resumen: El usuario introduce un término en la barra de búsqueda y el sistema le devuelve una lista de documentos que coinciden.

CU-07: Valorar un documento

Actor Principal: Estudiante

Resumen: El Estudiante, tras ver un documento, puede emitir una valoración positiva para indicar su utilidad.