# Cotymania — Reporte Trimestral de Ventas

## Descripción
Notebook que genera automáticamente el reporte de ventas del último trimestre
a partir de una base de datos PostgreSQL.

## Análisis incluidos
- Ventas por categoría de producto (mejor y peor categoría)
- Ventas por localidad (clientes únicos por zona)
- Impacto de promociones (% de ventas con descuento)
- Resumen ejecutivo del trimestre

## Tecnologías utilizadas
- Python 3.14
- PostgreSQL
- pandas
- psycopg2
- openpyxl
- python-dotenv

## Cómo ejecutarlo
1. Clonar el repositorio
2. Crear el archivo `.env` con las credenciales de la base de datos:
```
    DB_HOST=localhost
    DB_NAME=cotymania
    DB_USER=postgres
    DB_PASSWORD=tupassword
    DB_PORT=5432
```
3. Activar el entorno virtual
4. Instalar dependencias:
```
    pip install psycopg2-binary pandas openpyxl python-dotenv
```
5. Ejecutar todas las celdas del notebook `reporte-trimestral.ipynb`
6. El Excel se genera automáticamente con el trimestre correspondiente

## Estructura del proyecto
```
cotymania-reporte-ventas/
├── Datos/
│   ├── clientes.csv
│   ├── productos.csv
│   ├── promociones.csv
│   └── ventas.csv
├── reporte-trimestral.ipynb
├── .env (*)
├── .gitignore
└── README.md
```