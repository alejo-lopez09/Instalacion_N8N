# Práctica: Instalación y Solución de Problemas en n8n

## Descripción

Durante la instalación de **n8n** se presentaron varios errores relacionados con dependencias, espacio en disco y herramientas de compilación. Este documento resume cada inconveniente, su causa y la solución aplicada hasta lograr ejecutar correctamente la aplicación.

---

# Entorno de trabajo

- Sistema Operativo: Windows 11
- Node.js: v26.3.1 (Inicialmente)
- Gestor de paquetes: npm
- Herramienta: n8n

---

# Problema 1: Espacio insuficiente en disco

## Error

Durante la instalación apareció el siguiente mensaje:

```text
npm WARN tar TAR_ENTRY_ERROR ENOSPC: no space left on device, write
```

## Causa

El sistema no disponía de suficiente espacio libre para descomprimir e instalar las dependencias de npm.

## Solución

- Se eliminaron archivos innecesarios.
- Se liberó espacio en la unidad C:.
- Se ejecutó nuevamente la instalación.

### Evidencia



```md
![Error ENOSPC](img/Noespacio.png)
```

---

# Problema 2: Error de node-gyp

## Error

Después de liberar espacio apareció el siguiente error:

```text
gyp ERR! find VS
Could not find any Visual Studio installation to use
```

## Causa

El paquete **isolated-vm** necesita compilar código en C++, pero el equipo no tenía instalado **Visual Studio Build Tools** con las herramientas necesarias.

## Solución

Se instaló:

- Visual Studio Build Tools
- Desktop development with C++
- Windows SDK
- MSVC Compiler

Una vez instaladas estas dependencias se volvió a ejecutar la instalación.

### Evidencia



```md
![Error node-gyp](img/segundoerror.png)
```

---

# Problema 3: Versión de Node.js

## Situación

Inicialmente se utilizó una versión muy reciente de Node.js.

Esto produjo incompatibilidades con algunas dependencias de n8n, especialmente **isolated-vm**.

## Solución

Se reemplazó la versión instalada por una versión estable compatible con n8n.

---

# Problema 4: Timeout al consultar la API de Strapi

Después de iniciar n8n apareció el siguiente mensaje:

```text
Error fetching from Strapi API:
timeout of 6000ms exceeded
```

## Causa

n8n intentó consultar la API pública utilizada para obtener información sobre los Community Nodes.

La solicitud excedió el tiempo máximo de espera debido a un problema temporal de conexión o disponibilidad del servicio.

## Evidencia

![Error Timeout](img/nodejs.png)

## Impacto

Este error **no impide utilizar n8n**, únicamente afecta la consulta de información sobre los Community Nodes.

---

# Resultado Final

Después de resolver los inconvenientes:

- Se liberó espacio en disco.
- Se instalaron correctamente las herramientas de compilación.
- Se ajustó la versión de Node.js.
- n8n inició correctamente.

---

# Lecciones Aprendidas

Durante la práctica se identificó la importancia de:

- Mantener suficiente espacio disponible en disco.
- Utilizar versiones compatibles de Node.js.
- Instalar Visual Studio Build Tools cuando existan dependencias nativas.
- Leer cuidadosamente los mensajes de error antes de intentar otras soluciones.

---

# Conclusión

La instalación de n8n permitió comprender cómo resolver problemas frecuentes relacionados con dependencias del entorno de desarrollo en Windows. Mediante el análisis de los mensajes de error fue posible identificar las causas y aplicar las soluciones adecuadas hasta conseguir una instalación funcional.