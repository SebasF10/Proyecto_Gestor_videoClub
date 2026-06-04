# Proyecto_Gestor_videoClub

# Sistema de Gestión de Videoclub

## 1. Interpretación del problema

El objetivo de este sistema es administrar la información de un videoclub, permitiendo registrar los socios, las películas disponibles, los directores, los actores y los archivadores donde se almacenan las películas. Además, el sistema debe gestionar el proceso de alquiler de películas por parte de los socios y mantener la relación entre películas, actores y directores.

El diseño de la base de datos busca garantizar la organización de la información y facilitar las consultas relacionadas con los préstamos, el catálogo de películas y las preferencias de los usuarios.

---

## 2. Identificación de entidades y atributos

### Entidad: Socios

Atributos:

* id_socios (PK)
* nombre
* direccion
* telefono
* id_director (FK)

### Entidad: Directores

Atributos:

* id_director (PK)
* nombre

### Entidad: Peliculas

Atributos:

* id_pelicula (PK)
* nombre
* genero
* año
* id_director (FK)

### Entidad: Actores

Atributos:

* id_actor (PK)
* nombre

### Entidad: Archivadores

Atributos:

* id_archivador (PK)
* ubicacion
* estanteria
* fecha_compra
* id_pelicula (FK)

### Entidad: Socios-Peliculas (Alquiler)

Atributos:

* id_alquiler (PK)
* id_pelicula (FK)
* id_socios (FK)
* fecha_alquiler
* fecha_devolucion
* precio

### Entidad: Peliculas-Actores

Atributos:

* id (PK)
* id_pelicula (FK)
* id_actor (FK)

---

## 3. Justificación de relaciones y cardinalidades

### Socios - Directores

Se estableció una relación entre socios y directores para representar los directores favoritos de cada socio. Un director puede estar asociado a varios socios, mientras que cada socio almacena una referencia a un director favorito.

Cardinalidad: 1:N.

### Directores - Peliculas

Cada película tiene un director, mientras que un director puede dirigir varias películas.

Cardinalidad: 1:N.

### Peliculas - Actores

Una película puede contar con varios actores y un actor puede participar en varias películas.

Cardinalidad: N:M.

Para resolver esta relación se creó la tabla intermedia Peliculas-Actores.

### Peliculas - Archivadores

Las películas son almacenadas en archivadores físicos.

Cardinalidad: 1:N.

### Socios - Peliculas

Un socio puede alquilar varias películas y una película puede ser alquilada por distintos socios a lo largo del tiempo.

Cardinalidad: N:M.

Para resolver esta relación se creó la tabla intermedia Socios-Peliculas (Alquiler).

---

## 4. Transformación al modelo relacional

El modelo conceptual fue transformado al modelo relacional convirtiendo cada entidad en una tabla independiente.

Las relaciones de uno a muchos fueron implementadas mediante claves foráneas:

* id_director en Peliculas.
* id_director en Socios.
* id_pelicula en Archivadores.

Las relaciones muchos a muchos fueron resueltas mediante tablas intermedias:

### Peliculas-Actores

Permite relacionar múltiples actores con múltiples películas mediante las claves foráneas id_pelicula e id_actor.

### Socios-Peliculas (Alquiler)

Permite registrar cada alquiler realizado por un socio sobre una película, incluyendo fechas de alquiler y devolución.

Las claves foráneas garantizan la integridad referencial entre todas las tablas del sistema.

---

## 5. Decisiones de diseño

Se utilizaron claves primarias numéricas autoincrementales para facilitar la identificación de los registros y simplificar las relaciones entre tablas.

Las relaciones muchos a muchos fueron implementadas mediante tablas intermedias, ya que no pueden representarse directamente en el modelo relacional.

La tabla Peliculas-Actores fue creada para almacenar la participación de actores en diferentes películas.

La tabla Socios-Peliculas (Alquiler) fue creada para registrar el historial de préstamos realizados por los socios.

La utilización de claves foráneas permite mantener la consistencia de los datos y evitar registros huérfanos dentro de la base de datos.

Finalmente, el diseño busca mantener una estructura organizada, escalable y fácil de consultar para la gestión integral del videoclub.

---

## 6. Resolución final de los diagramas

A continuación se muestran las imágenes finales del proyecto para visualizar la resolución de los diagramas en el README:

![Diagrama del videoclub](Diagramas/Diagrama-VideoClub.drawio.png)

![Modelo lógico del videoclub](Modelo-Logico/Modelo-logico-VideoClub.webp)
