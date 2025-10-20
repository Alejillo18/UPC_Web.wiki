# Diseño Físico de la Base de Datos

**Versión:** 2.2  
**Fecha:** 20 de Octubre de 2025  
**SGBD:** PostgreSQL

---

## 1. Introducción

Este documento describe el modelo físico de la base de datos. Traduce el modelo lógico a una implementación específica para **PostgreSQL**, utilizando los nombres de tablas y atributos definidos en el diagrama de entidad-relación.

---

## 2. Resumen de Relaciones Clave

Para aclarar el diseño, es importante entender cómo se manejan las dos interacciones principales entre **Usuarios** y **Documento**:

### 🔹 Autoría (Quién sube un documento)
**Tipo de relación:** 1 a Muchos  

- Un **Usuario** puede subir muchos **Documentos**.  
- Un **Documento** tiene un solo **Usuario** como autor.  

**Implementación:**  
Se usa una llave foránea directa.  
La tabla **Documento** tiene una columna `ID_usuario` que apunta al autor en la tabla **Usuarios**.

---

### 🔹 Likes (A quién le gusta un documento)
**Tipo de relación:** Muchos a Muchos  

- Un **Usuario** puede dar "like" a muchos **Documentos**.  
- Un **Documento** puede recibir "likes" de muchos **Usuarios**.  

**Implementación:**  
Se usa una tabla intermedia (**Documentos_Likes**).  
Esta tabla actúa como un registro, donde cada fila significa “un usuario específico le dio like a un documento específico”.

> Este enfoque permite que ambas lógicas coexistan de forma eficiente y sin conflictos.

---

## 3. Scripts DDL (Data Definition Language)

A continuación se presentan los scripts SQL `CREATE TABLE` para generar la estructura completa.

---

###  Tabla: Usuarios

> Almacena la información de los usuarios registrados en la plataforma.

```sql
CREATE TABLE Usuarios (
    id_usuario UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    full_name VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    fecha_creacion TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

---

###  Tabla: Carrera

> Almacena las carreras universitarias disponibles.

```sql
CREATE TABLE Carrera (
    id_carrera UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    nombre VARCHAR(255) NOT NULL UNIQUE
);
```

---

###  Tabla: Materia

> Almacena las materias, cada una asociada a una única carrera.

```sql
CREATE TABLE Materia (
    id_materia UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    nombre_m VARCHAR(255) NOT NULL,
    "Año_de_carrera" SMALLINT NOT NULL, -- Se usan comillas por la mayúscula y los espacios
    id_carrera UUID NOT NULL,
    CONSTRAINT fk_carrera
        FOREIGN KEY(id_carrera) 
        REFERENCES Carrera(id_carrera)
        ON DELETE CASCADE -- Si se borra una carrera, sus materias también.
);
```

---

###  Tabla: Documento

> Almacena los metadatos de los archivos de estudio.

```sql
CREATE TABLE Documento (
    id_documento UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    titulo VARCHAR(255) NOT NULL,
    descripcion TEXT,
    url_archivo VARCHAR(255) NOT NULL,
    tipo_archivo VARCHAR(50) NOT NULL,
    fecha_publicacion TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    
    -- Relación 1-a-Muchos: Define quién es el autor del documento.
    ID_usuario UUID, 
    id_materia UUID NOT NULL,

    CONSTRAINT fk_usuario_uploader
        FOREIGN KEY(ID_usuario) 
        REFERENCES Usuarios(id_usuario)
        ON DELETE SET NULL, -- Si se borra el usuario, el documento queda pero sin autor.
    
    CONSTRAINT fk_materia
        FOREIGN KEY(id_materia) 
        REFERENCES Materia(id_materia)
        ON DELETE CASCADE -- Si se borra la materia, se borran sus documentos.
);
```

---

###  Tabla: Usuarios_por_carrera (Intermedia)

> Tabla de unión para la relación Muchos-a-Muchos entre **Usuarios** y **Carrera**.

```sql
CREATE TABLE Usuarios_por_carrera (
    id_usuario UUID NOT NULL,
    id_carrera UUID NOT NULL,
    PRIMARY KEY (id_usuario, id_carrera), -- Clave primaria compuesta para evitar duplicados.

    CONSTRAINT fk_usuario
        FOREIGN KEY(id_usuario) REFERENCES Usuarios(id_usuario) ON DELETE CASCADE,
    CONSTRAINT fk_carrera
        FOREIGN KEY(id_carrera) REFERENCES Carrera(id_carrera) ON DELETE CASCADE
);
```

---

### Tabla: Documentos_Likes (Intermedia)

> Tabla de unión para la relación Muchos-a-Muchos que maneja los "likes".

```sql
CREATE TABLE Documentos_Likes (
    id_usuario UUID NOT NULL,
    id_documento UUID NOT NULL,
    PRIMARY KEY (id_usuario, id_documento), -- Un usuario solo puede dar like una vez a un documento.

    CONSTRAINT fk_usuario_like
        FOREIGN KEY(id_usuario) REFERENCES Usuarios(id_usuario) ON DELETE CASCADE,
    CONSTRAINT fk_documento_like
        FOREIGN KEY(id_documento) REFERENCES Documento(id_documento) ON DELETE CASCADE
);
```
# Modelo Conceptual

<img width=50% height=50% alt="Diagrama_Entidad-Relacion" src="https://github.com/user-attachments/assets/5e080ea8-05e4-45a3-9437-db0621e1f895" />

# Modelo Lógico:

<img width=50% height=50% alt="DER" src="https://github.com/user-attachments/assets/fdbb4fc9-24aa-479d-8eb3-266afd4ecfd2" />
