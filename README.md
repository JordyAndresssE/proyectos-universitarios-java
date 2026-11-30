# Proyectos Universitarios

Colección de proyectos y prácticas desarrollados en la Universidad Politécnica Salesiana, principalmente en Java.

## Contenido

| Carpeta | Descripción |
| --- | --- |
| `ProyectoBibliotecaVirtual` | Aplicación de escritorio en Java con Swing para gestionar bibliotecas, libros, usuarios y préstamos, con persistencia en archivos `.dat` y excepciones para los límites de registros. |
| `Sistema_Medico_VerdugoS_EspinozaJ` | Sistema de gestión médica en Java con Swing y Oracle: usuarios, personas, servicios, citas y facturación. |
| `ScriptsSISMEDICO` | Script SQL (`PROYECTOFINAL.sql`) de la base de datos del sistema médico. |
| `Programacion_Aplicada/PatronCreacional` | Ejemplos de patrones creacionales: Factory, Prototype y Singleton. |
| `Programacion_Aplicada/VerdugoW_EspinozaJ_Prototype` | Práctica del patrón Prototype con personajes. |
| `Programacion_Aplicada/EspinozaJ_VerdugoW_ListasGenericas` | Práctica de clases y listas genéricas. |
| `Programacion_Aplicada/EspinozaJ_VerdugoS_Producto-ConsumidorSemaforos` | Problema productor-consumidor resuelto con semáforos. |
| `Programacion_Aplicada/VerdugoWS_EspinozaJA_HilosPaginacion` | Práctica de hilos de ejecución. |
| `Programacion_Aplicada/VerdugoS_EspinozaJ_CRUDLibreria` | CRUD de libros y géneros con JDBC y MySQL. |
| `Programacion_Aplicada/DispensadorMedicoArduino` | Programa de Arduino que enciende y apaga un LED con un pulsador. |

## Tecnologías

- Java con Swing y JDBC
- Oracle Database y MySQL
- Maven y NetBeans con Ant
- Arduino

## Ejecución

Cada carpeta es un proyecto independiente. Los proyectos con `pom.xml` se abren en NetBeans o se compilan con Maven; los que tienen `build.xml` se abren en NetBeans. Los proyectos con base de datos necesitan configurar la conexión en sus clases DAO o `ConexionBD`.

En Windows, algunas rutas superan el límite de longitud por defecto. Antes de clonar, activa las rutas largas en Git:

```bash
git config --global core.longpaths true
```

## Autores

Jordy Andres Espinoza Narvaez. Varios proyectos se realizaron en coautoría con Verdugo (cuenta de GitHub verdugong), como indican los nombres de las carpetas y el historial de commits.
