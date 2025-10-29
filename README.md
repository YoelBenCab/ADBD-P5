# Modelo Relacional. Vistas y disparadores

---

## Restauración de la Base de Datos

Para restaurar la base de datos desde el archivo `.tar`, se utiliza el comando:

```bash
pg_restore -h localhost -p 5432 -U postgres -C -d postgres AlquilerPractica.tar
```

---

## Identifiación de las tablas, vistas y secuencias

### Tablas Principales

- **actor**: Datos de los actores.
- **address**, **city**, **country**: Información geográfica.
- **category**: Categorías de películas.
- **customer**: Información de clientes.
- **film**: Información de las películas (título, descripción, duración, clasificación, idioma, etc.).
- **film_actor**: Relación de las películas con sus actores.
- **film_category**: Relación de películas con la categoría.
- **inventory**: Copias de películas disponibles en cada tienda.
- **language**: Información de idiomas.
- **payment**: Pagos realizados por los clientes.
- **rental**: Registro de alquileres.
- **staff**: Empleados de las tiendas.
- **store**: Tiendas.

### Vistas y Secuencias

- **Vistas:** veremos la creación de vistas más adelante.
- **Secuencias:** gestionan los valores autoincrementales de campos como `film_id`, `actor_id`, `customer_id`, etc.

---

## Consultas

### Ventas Totales por Categoría

```sql
select sum(p.amount) as ventas_totales, c.name as categoria
from payment p
inner join rental r on r.rental_id = p.rental_id 
inner join inventory i on i.inventory_id = r.inventory_id
inner join film_category fc on fc.film_id = i.film_id
inner join category c on c.category_id = fc.category_id
group by c.name
order by ventas_totales desc;
```

---

### Ventas Totales por Tienda (con Ciudad, País y Encargado)

```sql
concat (ci.city, ', ', co.country) as ciudad_pais,
concat (st.first_name , ',', st.last_name ) as empleado,
sum(p.amount) as ventas_totales
from store s
inner join address a on a.address_id = s.address_id
inner join city ci on ci.city_id  = a.city_id 
inner join country co on co.country_id = ci.country_id 
inner join staff st on st.staff_id = s.manager_staff_id
inner join payment p on p.staff_id = st.staff_id 
group by ciudad_pais, empleado 
order by ventas_totales desc;
```

---

### Lista de Películas con Detalles y Actores

```sql
select 
f.film_id,
f.title,
f.description,
c.name as categoria,
f.rental_rate as precio,
f.length as duracion,
f.rating as clasificacion,
string_agg(concat(a.first_name, ' ', a.last_name), ', ') as actores
from film f
inner join film_category fc on fc.film_id = f.film_id
inner join category c on c.category_id = fc.category_id 
inner join film_actor fa on fa.film_id = f.film_id
inner join actor a on a.actor_id = fa.actor_id
group by f.film_id, f.title, f.description, c.name, f.rental_rate, f.length, f.rating;
```

---

### Información de Actores con Categorías y Películas

```sql
select
concat(a.first_name, ' ', a.last_name) as actor,
string_agg(c.name || ':' || f.title, ', ') as categoria_peliculas
from actor a
inner join film_actor fa on fa.actor_id = a.actor_id 
inner join film f on f.film_id = fa.film_id 
inner join film_category fc on fc.film_id = f.film_id 
inner join category c on c.category_id = fc.category_id
group by a.actor_id, a.first_name, a.last_name;
```

---

## Creación de Vistas

Para crear vistas para cada una de las consultas anteriores, debemos añadir antes de las consultas respectivamente:

```sql
create view view_ventas_por_categoria as (consulta 1);

create view view_ventas_ciudad_empleado as (consulta 2);

create view view_lista_peliculas as (consulta 3);

create view view_info_actores as (consulta 4);
```

---

## Análisis del Modelo y Restricciones CHECK

Ejemplos de restricciones que podrían añadirse para reforzar la integridad:

```sql
-- Comprobar que el precio para el alquiler es positivo
alter table public.film
add constraint chk_rental_rate_positive check (rental_rate > 0);

-- Comprobar que el pago ha sido por una cantidad no negativa
alter table public.payment
add constraint chk_amount_positive check (amount >= 0);

-- Comprobar que la duración de una película es > 0
alter table public.film
add constraint chk_length_positive check (length > 0);
```

---

## Triggers y Funciones

### Trigger Existente

En la tabla **`customer`** existe:

```sql
create trigger last_updated before
update on 
customer for each row execute function last_updated();
```

**Significado:**  
Actualiza automáticamente la columna `last_update` cada vez que se modifica un cliente.

En las tablas **`film`**, **`actor`** e **`inventory`** también encontramos el mismo trigger.

---

### Trigger: Inserción de Nuevas Películas

```sql
-- Creamos la tabla en la que insertaremos las películas nuevas
create table public.film_insert_log (
    film_id serial,
    fecha_insercion timestamp default now(),
    constraint film_insert_log_film_fk foreign key (film_id) references public.film(film_id) on delete cascade
);

-- Creamos la función
create or replace function log_film_insert()
returns trigger 
language plpgsql 
as $function$
begin
    insert into film_insert_log(film_id) values (NEW.film_id);
    return NEW;
end $function$;

-- Creamos el trigger
create trigger new_film_insert
after insert on film
for each row
execute function log_film_insert();
```

---

### Trigger: Eliminación de Películas

```sql
-- Creamos la tabla en la que insertaremos la películas
create table public.film_delete_log (
    film_id serial,
    title text,
    fecha_eliminacion timestamp default now()
);

-- Creamos la función
create or replace function log_film_delete()
returns trigger
language plpgsql
as $function$
begin
    insert into film_delete_log(film_id) values (OLD.film_id);
    return OLD;
end $function$;

-- Creamos el trigger
create trigger delete_film_insert
after delete on film
for each row
execute function log_film_delete();
```

---

## Secuencias

Las **secuencias** en PostgreSQL garantizan la generación automática y única de identificadores primarios (IDs).  

Estas secuencias aseguran que cada nueva fila obtenga un valor único en su clave primaria (`film_id`, `actor_id`, etc.), evitando colisiones y manteniendo la integridad referencial.

---
