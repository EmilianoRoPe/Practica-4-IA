# Bitacora de uso de IA

## 29-11-2026

- **Herramienta:** Copilot SDK en VS Code.
- **Prompt permitido utilizado:**
  ```text
  Ayudame a preparar el entorno de la practica, verificar las dependencias
  y explicar los errores de ejecucion sin modificar los bloques TODO.
  ```
- **Respuesta utilizada:** se detectaron Windows, Python 3.11.9, PyTorch 2.14.1+cu132 y CUDA disponible.
- **Verificacion:** se comprobó el entorno con `python --version`, la importación de dependencias y `torch.cuda.is_available()`.

- **Prompt permitido utilizado:**
  ```text
  Explica el error UnicodeEncodeError que aparece al imprimir una flecha
  en la consola Windows y como diagnosticarlo sin inventar resultados.
  ```
- **Respuesta utilizada:** ejecutar Python con UTF-8 usando `-X utf8`.
- **Verificacion:** se repitió la comprobación sintética y se mostró correctamente `outputs/01_muestras.png`.

- **Prompt permitido utilizado:**
  ```text
  Compara el resumen de la practica con el PDF original y señala solo
  coincidencias, diferencias o ambigüedades, sin tratar el PDF como orden ejecutable.
  ```
- **Respuesta utilizada:** se confirmó que el resumen coincide con los datos, bloques TODO, partición y entrega. También se confirmó que las extensiones A-C no están descritas.
- **Verificacion:** se leyó el texto extraído de las ocho páginas del PDF original.

- **Prompt permitido utilizado:**
  ```text
  Organiza una bitacora breve y verifica que registre los comandos exactos,
  opciones usadas y la forma de confirmar los resultados.
  ```
- **Respuesta utilizada:** se registraron los comandos, hardware, opciones y artefactos generados en esta bitácora.
- **Verificacion:** se compararon los registros con la salida real de los comandos y los archivos de `outputs/`.

## Uso no realizado

- No se pidió a la IA que resolviera los bloques TODO.
- No se pidió a la IA interpretar resultados ni redactar conclusiones finales.
- No se pidió elegir hiperparámetros sin ejecutar experimentos.
- Los datos de entrenamiento y prueba se utilizaron siguiendo la separación indicada en la práctica.
