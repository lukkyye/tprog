
# Salud.uy — Sistema de gestión de servicios de salud

## Descripción

Salud.uy es un sistema de gestión de servicios de salud desarrollado como proyecto grupal para la asignatura **Taller de Programación** de la Facultad de Ingeniería (Universidad de la República, UdelaR).

El proyecto implementa una solución distribuida que integra una aplicación de escritorio con una aplicación web, permitiendo gestionar información y operaciones relacionadas con pacientes y profesionales de la salud.

La comunicación entre ambos componentes se realiza mediante servicios web SOAP.

## Estructura del proyecto

El repositorio se organiza en los siguientes módulos:

### `estacion_trabajo/`

Aplicación de escritorio desarrollada en Java, encargada de proporcionar la interfaz de administración y las funcionalidades de gestión del sistema.

### `webserver/`

Aplicación web que permite acceder a las funcionalidades del sistema mediante un navegador.

Consume los servicios web publicados por la estación de trabajo para comunicarse con la lógica del sistema.

## Arquitectura

El sistema utiliza una arquitectura distribuida compuesta por los siguientes elementos:

- **Estación de trabajo:** aplicación Java de escritorio.
- **Servidor web:** aplicación web desplegada en un contenedor de servlets.
- **Servicios web SOAP:** mecanismo de comunicación entre la aplicación web y la estación de trabajo.

La estación de trabajo publica los servicios web y el servidor web actúa como consumidor de dichos servicios.

## Tecnologías utilizadas

- Java
- Java Swing
- JavaServer Pages (JSP)
- Servlets
- Apache Tomcat
- JAX-WS / SOAP
- JAXB
- HTML, CSS y JavaScript

## Requisitos

Para ejecutar el proyecto se requiere:

- JDK compatible con el proyecto (Java 21).
- Apache Tomcat compatible con Jakarta EE (Tomcat 11).

## Configuración

Tanto el publicador de servicios de la estación de trabajo como la aplicación web consumidora utilizan un archivo de configuración denominado:

`config-ws.properties`

Este archivo debe ubicarse en:

`~/.saluduy/config-ws.properties`

Su contenido permite configurar el host y el puerto donde se publican los servicios web.

Ejemplo:

```properties
host=localhost
port=9128
```

Si el archivo no existe o se produce algún error al leerlo, se utilizan los siguientes valores predeterminados:

- Host: `localhost`
- Puerto: `9128`

## Ejecución

### 1. Obtener el proyecto

Clonar el repositorio:

```bash
git clone https://github.com/lukkyye/tprog.git
cd tprog
```

### 2. Configurar los servicios web

Crear el directorio de configuración:

```bash
mkdir -p ~/.saluduy
```

Crear el archivo `config-ws.properties` con los valores correspondientes al entorno de ejecución.

### 3. Ejecutar la estación de trabajo

Importar el proyecto ubicado en `estacion_trabajo/` en el IDE.

Compilar y ejecutar la aplicación de escritorio.

La estación de trabajo publica los servicios web que serán utilizados por la aplicación web.

### 4. Ejecutar la aplicación web

Importar o configurar el proyecto ubicado en `webserver/` en el IDE.

Configurar Apache Tomcat como servidor de ejecución y desplegar la aplicación web.

Verificar que la estación de trabajo se encuentre ejecutándose y que los servicios web estén publicados antes de utilizar la aplicación web.

## Comunicación entre componentes

La comunicación entre la estación de trabajo y el servidor web se realiza mediante servicios SOAP.

El publicador utiliza como configuración predeterminada:

- **Host:** `localhost`
- **Puerto:** `9128`

El servidor web consume los servicios publicados utilizando los parámetros definidos en `config-ws.properties`.

Por lo tanto, ambos componentes deben compartir una configuración compatible para establecer correctamente la comunicación.

## Contexto académico

Este proyecto fue desarrollado en el marco de la asignatura Taller de Programación de la Facultad de Ingeniería (UdelaR).

Su desarrollo permitió aplicar conceptos de:

- Programación orientada a objetos.
- Arquitectura de software.
- Separación de responsabilidades.
- Desarrollo de aplicaciones de escritorio.
- Desarrollo de aplicaciones web.
- Comunicación entre sistemas distribuidos.
- Consumo y publicación de servicios web.
- Integración de tecnologías Java.

## Repositorio

[GitHub - lukkyye/tprog](https://github.com/lukkyye/tprog)

---

**Taller de Programación — Facultad de Ingeniería, UdelaR**
