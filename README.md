# TPI - Gestión de Datos de Países en Python

## Integrantes

- Gastón Uriel Fernández
- Mirko Alexander Stamm

## Descripción

Aplicación desarrollada en Python que permite gestionar información de países utilizando listas, diccionarios, funciones y archivos CSV.

El sistema permite:

- Agregar países.
- Actualizar población y superficie.
- Buscar países por nombre.
- Filtrar países por continente, población o superficie.
- Ordenar países por nombre, población o superficie.
- Obtener estadísticas generales sobre el dataset.

Los datos se almacenan en un archivo CSV y se cargan en memoria al iniciar la aplicación.

## Tecnologías utilizadas

- Python 3
- Módulo csv
- Git y GitHub

## Estructura del proyecto

```text
TPI-PROG1/
│
├── .gitignore
├── main.py
├── datos.csv
├── README.md
└── informe.pdf
```

## Requisitos

- Python 3.x instalado.

## Ejecución

Clonar el repositorio:

```bash
git clone https://github.com/SrStamm/TPI-Progra1
```

Ingresar al directorio:

```bash
cd TPI-Progra1
```

Ejecutar el programa:

```bash
python main.py
```

## Ejemplos de uso

### Búsqueda

Entrada:

```text
Argentina
```

Salida:

```text
Argentina | 45.376.763 | 2.780.400 km² | América
```

### Filtrado por continente

Entrada:

```text
Europa
```

Salida:

```text
Alemania
España
Francia
Italia
...
```

### Estadísticas

Salida:

```text
País con mayor población: India
País con menor población: Islandia

Promedio de población: ...

Promedio de superficie: ...
```

## Video demostrativo

<https://youtu.be/JCUPMj6pkAM>

## Documentación

Informe PDF disponible en:

- informe.pdf

## Repositorio

<https://github.com/SrStamm/TPI-Progra1>
