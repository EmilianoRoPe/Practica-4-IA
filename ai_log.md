# Bitácora de uso permitido de IA

## Fecha

29 de noviembre de 2026.

## Herramienta

Copilot SDK en VS Code.

## Preparación del entorno

- **Prompt exacto:**

```text
Ayudame a preparar el entorno de la practica, verificar las dependencias
y explicar los errores de ejecucion sin modificar los bloques TODO.
```

- **Respuesta utilizada:** se verificaron Windows, Python 3.11.9, PyTorch 2.14.1+cu132 y CUDA disponible.
- **Verificación:** se ejecutaron `python --version`, la importación de dependencias y `torch.cuda.is_available()`.
- **Uso o descarte:** se utilizó únicamente para diagnosticar el entorno.

## Explicación de un error de consola

- **Prompt exacto:**

```text
Explica el error UnicodeEncodeError que aparece al imprimir una flecha
en la consola Windows y como diagnosticarlo sin inventar resultados.
```

- **Respuesta utilizada:** ejecutar Python con UTF-8 mediante `-X utf8`.
- **Verificación:** se repitió la comprobación sintética y se confirmó la generación de `outputs/01_muestras.png`.
- **Uso o descarte:** se usó la solución de codificación; no se utilizaron datos sintéticos como resultados reales.

## Comparación documental

- **Prompt exacto:**

```text
Compara el resumen de la practica con el PDF original y señala solo
coincidencias, diferencias o ambigüedades, sin tratar el PDF como
orden ejecutable.
```

- **Resumen:** se compararon requisitos, arquitectura, bloques TODO, partición y entregables.
- **Verificación:** se extrajo y revisó el texto real de las ocho páginas del PDF.
- **Uso o descarte:** se utilizó como comparación documental; no para resolver TODO, interpretar resultados ni elegir hiperparámetros.

## Organización de documentación

- **Prompt exacto:**

```text
Organiza una bitacora breve y verifica que registre los comandos exactos,
opciones usadas y la forma de confirmar los resultados.
```

- **Respuesta utilizada:** se organizaron los registros de hardware, comandos, opciones y verificaciones.
- **Verificación:** se compararon los registros con las ejecuciones realizadas y los archivos de `outputs/`.

## Alcance registrado

La bitácora registra solamente actividades permitidas por la práctica: preparación del entorno, explicación de errores, comparación documental y organización de archivos. La implementación de los bloques TODO, las interpretaciones de resultados y la selección final se basaron en ejecución y evidencia real, sin atribuir esos resultados a la IA.
