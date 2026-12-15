 Proyecto Ayudas Pequeños Comercios
 
Base de datos de una plataforma pensada para **dar visibilidad a los pequeños comercios locales**. Los comercios se registran en un plan (gratuito o de pago) que limita el número de anuncios que pueden publicar, y los clientes pueden valorarlos mediante reseñas.
 
> Estado actual: el repositorio contiene el **modelo de datos y un script de creación con datos de prueba**. Aún no incluye aplicación (backend/frontend).
 
## Contenido del repositorio
 
```
.
├── README.md
└── database/
    └── scriptDavi.sql   # Creación de la BD `davi`, tablas y datos de prueba
```
 
## Tecnologías
 
- **MySQL / MariaDB** (el script usa `AUTO_INCREMENT` y `utf8mb4` con colación `utf8mb4_unicode_ci`).
 
## Modelo de datos
 
La base de datos se llama `davi` y tiene cuatro tablas:
 
| Tabla | Descripción | Campos principales |
|-------|-------------|--------------------|
| `planes` | Planes de suscripción disponibles para los comercios | `id_plan`, `nombre`, `precio_mensual`, `max_anuncios` |
| `comercio` | Comercios dados de alta en la plataforma | `id_comercio`, `nombre`, `categoria`, `localidad`, `fecha_alta`, `id_plan` (FK) |
| `cliente` | Usuarios que consultan comercios y escriben reseñas | `id_cliente`, `nombre`, `email` (único), `localidad`, `fecha_registro` |
| `resena` | Valoraciones de un cliente sobre un comercio | `id_resena`, `puntuacion`, `comentario`, `fecha_resena`, `id_cliente` (FK), `id_comercio` (FK) |
 
### Diagrama entidad-relación
 
```mermaid
erDiagram
    planes   ||--o{ comercio : "contratado por"
    comercio ||--o{ resena   : "recibe"
    cliente  ||--o{ resena   : "escribe"
 
    planes {
        int id_plan PK
        varchar nombre
        decimal precio_mensual
        int max_anuncios
    }
    comercio {
        int id_comercio PK
        varchar nombre
        varchar categoria
        varchar localidad
        date fecha_alta
        int id_plan FK
    }
    cliente {
        int id_cliente PK
        varchar nombre
        varchar email UK
        varchar localidad
        date fecha_registro
    }
    resena {
        int id_resena PK
        int puntuacion
        varchar comentario
        date fecha_resena
        int id_cliente FK
        int id_comercio FK
    }
```
 
### Planes incluidos en los datos de prueba
 
| Plan | Precio mensual | Máx. anuncios |
|------|---------------:|--------------:|
| Gratuito | 0,00 € | 1 |
| Impulso | 19,99 € | 5 |
| Premium | 39,99 € | 15 |
 
## Puesta en marcha
 
### Requisitos
 
- MySQL 8+ o MariaDB 10.4+
- Cliente de línea de comandos `mysql` (o cualquier herramienta como MySQL Workbench, DBeaver, phpMyAdmin…)
 
### Instalación
 
1. Clona el repositorio:
 
   ```bash
   git clone https://github.com/RCLdP/ProyectoAyudasPequenosComercios.git
   cd ProyectoAyudasPequenosComercios
   ```
 
2. Ejecuta el script:
 
   ```bash
   mysql -u root -p < database/scriptDavi.sql
   ```
 
3. Comprueba que se ha creado correctamente:
 
   ```sql
   USE davi;
   SHOW TABLES;
   ```
 
> ⚠️ **Atención:** el script empieza con `DROP DATABASE IF EXISTS davi;`, por lo que **elimina y recrea** la base de datos `davi` si ya existía. No lo ejecutes sobre datos que quieras conservar.
 
## Ejemplos de consultas
 
Valoración media de cada comercio:
 
```sql
SELECT c.nombre, c.localidad, ROUND(AVG(r.puntuacion), 2) AS media, COUNT(*) AS num_resenas
FROM comercio c
JOIN resena r ON r.id_comercio = c.id_comercio
GROUP BY c.id_comercio
ORDER BY media DESC;
```
 
Comercios con su plan y límite de anuncios:
 
```sql
SELECT c.nombre, p.nombre AS plan, p.precio_mensual, p.max_anuncios
FROM comercio c
JOIN planes p ON p.id_plan = c.id_plan
ORDER BY p.precio_mensual DESC;
```
 
Reseñas con cliente y comercio:
 
```sql
SELECT cl.nombre AS cliente, co.nombre AS comercio, r.puntuacion, r.comentario, r.fecha_resena
FROM resena r
JOIN cliente cl ON cl.id_cliente = r.id_cliente
JOIN comercio co ON co.id_comercio = r.id_comercio
ORDER BY r.fecha_resena;
```
 
## Posibles mejoras
 
- Restringir `puntuacion` a un rango (p. ej. `CHECK (puntuacion BETWEEN 1 AND 5)`).
- Añadir una tabla de anuncios para aplicar de verdad el límite `max_anuncios` de cada plan.
- Índices adicionales en `localidad` y `categoria` para búsquedas.
- Añadir una licencia al repositorio.
 
## Autoría
 
Proyecto de [RCLdP](https://github.com/RCLdP).
