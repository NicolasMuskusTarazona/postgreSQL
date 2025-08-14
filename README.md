# PostgreSQL con Docker

# Creacion del Contenedor
```bash
docker run -d --name postgres_container -e POSTGRES_USER=admin -e POSTGRES_PASSWORD=admin -e POSTGRES_DB=campus -p 5433:5432 -v pgdata:/var/lib/postgresql/data --restart=unless-stopped postgres:15
```

## Conectar al contenedor de docker
```bash
docker exec -it postgres_container bash
```

## Conectar con PostgreSQL bajo Consola
```bash
psql --host=localhost --username=admin -d campus --password

psql -h localhost -U admin -d campus -W
```


## Para usuario por defecto
```bash
psql --host=localhost --username=postgres
```

## Crear tabla
```SQL
CREATE TABLE ejemplo(
    id serial PRIMARY KEY,
    nombre varchar(100) NOT NULL,
    descripcion text NULL,
    precio numeric(10,2) NOT NULL,
    en_stock boolean NOT NULL,
    fecha_creacion date NOT NULL,
    hota_creacion time NOT NULL,
    fecha_hora timestamp NOT NULL,
    fecha_hora_zona timestamp with time zone,
    duracion interval,
    direccion_ip inet,
    direccion_mac macaddr,
    datos_json json,
    datos_jsonb jsonb,
    identificador_unico uuid,
    estado_monetario money,
    rangos int4range,
    colores_preferidos varchar(20)[]
);

CREATE TABLE ejemplo(
    id serial PRIMARY KEY,
    nombre varchar(100) NOT NULL,
    descripcion text NULL,
    precio numeric(10,2) NOT NULL,
    en_stock boolean NOT NULL,
    fecha_creacion date NOT NULL,
    hota_creacion time NOT NULL,
    fecha_hora timestamp NOT NULL,
    fecha_hora_zona timestamp with time zone,
    duracion interval,
    direccion_ip inet,
    direccion_mac macaddr,
    datos_json json,
    datos_jsonb jsonb,
    identificador_unico uuid,
    estado_monetario money,
    rangos int4range,
    colores_preferidos varchar(20)[]
);

INSERT INTO ejemplo(
    nombre,
    descripcion,
    precio,
    en_stock,
    fecha_creacion,
    hota_creacion,
    fecha_hora,
    fecha_hora_zona,
    duracion,
    direccion_ip,
    direccion_mac,
    datos_json,
    datos_jsonb,
    identificador_unico,
    estado_monetario,
    rangos,
    colores_preferidos
) VALUES (
    'Ejemplo A',
    'LOREM ipsum....',
    9990.99,
    true,
    '2025-07-10',
    '20:30:10',
    '2025-07-10 20:30:10',
    '2025-07-10 20:30:10-05',
    '1 day',
    '192.168.0.1',
    '08:00:27:00:00:00',
    '{"key":"value"}',          -- JSON correcto
    '{"key":"value"}',          -- JSONB correcto
    '8db8fa5e-0a5a-4a13-96de-c943d58f4849',
    '100.00',
    '[10,20)',                  -- int4range
    ARRAY['rojo','verde','azul','otro']
);

```

## Definicion de Contraint (Restricciones)
## Tabla de ejmplo
```SQL
CREATE TABLE empleados(
    id serial,
    nombre varchar(100) NOT NULL,
    edad integer NOT NULL,
    salario numeric(10,2) NOT NULL,
    fecha_contrato date,
    vigente boolean DEFAULT true
);

CREATE TABLE departamentos(
    id serial,
    nombre varchar(100),
    vigente boolean DEFAULT true,
    PRIMARY KEY(id)
)

```

## Constraints a TABLES existentes 
### Primaria Key
```SQL
ALTER TABLE empleados ADD PRIMARY KEY (id);
```
## Foreign Key
```SQL
ALTER TABLE empleados ADD CONSTRAINT fk_departamento FOREIGN KEY(departamento_id) REFERENCES departamentos(id);
```

## Unique 
> Agregar la restriccion de UNIQUE a `nombre`
```SQL
ALTER TABLE empleados ADD CONSTRAINT uq_nombre UNIQUE (nombre);

```

## Check
> Agregar la restriccion de `CHECK` para validar que la `edad` del `empleado` sea >=18
```SQL
ALTER TABLE empleados ADD CONSTRAINT mayor_edad CHECK (edad >= 18);
```

## Default
> Agregar un DEFAULT para `salario`de 400.00
```SQL
ALTER TABLE empleados ALTER COLUMN salario SET DEFAULT 400.00;
```