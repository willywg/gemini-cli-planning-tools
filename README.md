# Instrucciones para los Comandos Personalizados de Gemini

Este documento explica cómo utilizar los comandos personalizados de Gemini CLI que se encuentran en este archivo.

## Requisitos

- Tener `gemini` CLI instalado y configurado.
- Estar en un directorio de proyecto donde `gemini` esté inicializado.

## Configuración

1.  Descomprime el archivo `gemini_prp_files.zip`.
2.  **Comandos**: Copia los archivos `.toml` del directorio `.gemini/commands/` que has descomprimido a la carpeta `.gemini/commands/` de tu proyecto.
3.  **Plantillas**: Copia la carpeta `PRPs` descomprimida a la raíz de tu proyecto. Esto es importante porque el comando `generate-prp` depende de la plantilla que se encuentra en `PRPs/templates/prp_base.md`.

Para más información sobre cómo funcionan los comandos personalizados, puedes consultar la [documentación oficial de Gemini CLI](https://github.com/google-gemini/gemini-cli/blob/main/docs/cli/custom-commands.md).

## Comandos Disponibles

Para usar los comandos, primero inicia una sesión interactiva de Gemini ejecutando `gemini` en tu terminal.

```bash
gemini
```

Una vez dentro de la sesión de Gemini, puedes usar los siguientes comandos:

### 1. `/generate-prp`

Este comando genera un documento completo de Requisitos y Plan de Proyecto (PRP) para una nueva característica. Analizará tu solicitud, investigará el código base y creará un plan detallado.

**Uso:**

```
/generate-prp Tu descripción de la nueva característica aquí
```

### 2. `/plan`

Este comando te asiste en el análisis preliminar de un código base a través de una conversación de preguntas y respuestas. Es útil para entender el código antes de formular un plan de implementación.

**Uso:**

```
/plan Tu pregunta o área de interés sobre el código
```

---
**Nota:** Debes ejecutar `gemini` desde la raíz de tu proyecto para que la CLI pueda acceder a todo el contexto necesario.
