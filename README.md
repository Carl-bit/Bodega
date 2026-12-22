# Bodega

Aplicación de escritorio para gestionar una bodega: registro de paquetes, ubicación en estantes y administración del personal bodeguero.

> **Proyecto de aprendizaje (2022).** Lo desarrollé durante la carrera de Ingeniería en Ejecución Informática (PUCV) para practicar programación orientada a objetos en Java, interfaces gráficas y conexión a bases de datos.

## Funcionalidades

- Inicio de sesión con dos perfiles: **administrador** y **bodeguero**.
- Gestión de bodegueros: agregar, listar, buscar y modificar.
- Gestión de paquetes: agregar, listar, buscar y modificar.
- Generación de un **código QR** por paquete a partir de su identificador.
- Organización de paquetes por estante y ordenamiento de listas con un comparador propio.
- Persistencia en una base de datos **PostgreSQL** remota.

## Tecnologías

| Área | Tecnología |
|---|---|
| Lenguaje | Java 8 |
| Interfaz | Java Swing (formularios de NetBeans, AbsoluteLayout) |
| Base de datos | PostgreSQL (driver JDBC 42.4) |
| Códigos QR | QRGen + ZXing |
| Build | Maven |

## Estructura

```
src/main/java/com/mycompany/interfacebodega/
  Bodega, Estante, Paquete, Personal     Modelo del dominio
  ListaPaquetes, ListaBodeguero          Colecciones y búsquedas
  Conection                              Conexión JDBC a PostgreSQL
  Vista*.java / *.form                   Pantallas Swing
```

## Cómo ejecutarlo

1. Abrir el proyecto en NetBeans (o cualquier IDE con soporte Maven).
2. Configurar los datos de conexión a PostgreSQL en `Conection.java`.
3. Ejecutar `InterfaceBodega`.

> La base de datos original era un servicio gratuito que ya no está disponible, por lo que es necesario apuntar a una instancia propia.

## Qué aprendí

- Modelar un dominio simple con clases y relaciones (bodega, estantes, paquetes, personal).
- Separar la lógica de las vistas en una aplicación de escritorio.
- Conectar Java con una base de datos relacional mediante JDBC.
- Integrar librerías externas con Maven (generación de QR).

## Mejoras que haría hoy

- Mover las credenciales de la base de datos a variables de entorno.
- Aplicar un patrón MVC más estricto y agregar pruebas unitarias.
