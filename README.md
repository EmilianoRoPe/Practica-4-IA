# Practica 4: Redes Neuronales Convolucionales

Implementacion de una CNN pequena con PyTorch para clasificar Fashion-MNIST.

## Contenido entregado

- `cnn_lab.py`: codigo completo de datos, modelos, entrenamiento, ablacion e interpretacion.
- `cnn_lab_scaffold.py`: archivo base proporcionado para desarrollar la practica.
- `outputs/`: figuras, JSON y pesos del modelo final.
- `Practica4_CNN_Report.pdf`: reporte PDF con resultados y figuras.
- `ai_log.md`: bitacora de uso de inteligencia artificial.
- `reflexion_individual.md`: reflexion individual.
- `requirements.txt`: dependencias necesarias para ejecutar el proyecto.

## Requisitos

- Python 3.10 o 3.11.
- 8 GB de RAM como minimo.
- GPU opcional. El programa usa CUDA o MPS si estan disponibles y, en otro caso, CPU.
- Conexion a Internet la primera vez para descargar Fashion-MNIST.

## Instalacion desde cero

### Windows

Desde la terminal, dentro de la carpeta del proyecto:

```bat
python -m venv .venv
.venv\Scripts\activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### macOS o Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

En Windows, si PyTorch no detecta la GPU aunque esta este instalada, puede ser necesario instalar primero el build compatible desde la [pagina oficial de PyTorch](https://pytorch.org/get-started/locally/).

## Verificacion inicial

Datos sintéticos, sin descarga:

```bash
python cnn_lab.py --part data --fake
```

Debe mostrar el dispositivo detectado, las dimensiones de los tres conjuntos y crear `outputs/01_muestras.png`.

## Ejecucion real

### Parte 1: datos reales

```bash
python cnn_lab.py --part data --seed 1 --batch-size 64 --threads 0 --data-dir data --out outputs
```

Descarga Fashion-MNIST la primera vez y verifica la particion de 55,000 entrenamiento, 5,000 validacion y 10,000 prueba.

### Parte 2: MLP y CNN base

```bash
python cnn_lab.py --part baselines --epochs 3 --seed 42 --batch-size 64 --threads 0 --lr 0.001 --data-dir data --out outputs
```

Genera `outputs/02_baselines_curvas.png` y `outputs/02_baselines.json`.
Para medir la variación de P2.4, repetir con otra semilla:

```bash
python cnn_lab.py --part baselines --epochs 3 --seed 123 --batch-size 64 --threads 0 --lr 0.001 --data-dir data --out outputs/baselines_seed123
```

### Parte 3: ablacion controlada de ancho

Este proyecto usa la familia `width` y compara:

- `c1=8, c2=16`
- `c1=16, c2=32`
- `c1=32, c2=64`

#### Qué significa esta elección

`width` significa variar el número de filtros convolucionales sin cambiar otros factores
como el kernel, la presencia de BatchNorm, el dropout, el aumento de datos, las épocas,
la tasa de aprendizaje o el tamaño de lote.

Cada filtro aprende un patrón local distinto. Al pasar de 8/16 a 16/32 y 32/64, la
red tiene más canales disponibles para representar bordes, orientaciones, texturas y
combinaciones espaciales. Desde el punto de vista teórico, esto aumenta la capacidad
de la CNN y puede mejorar la exactitud si el modelo inicial no tiene suficientes
representaciones útiles.

Sin embargo, más ancho también aumenta los parámetros, la memoria usada y el número
de operaciones convolucionales. En esta práctica, el modelo ganador debe justificarse
con exactitud de validación y no solo con su máxima capacidad teórica.

Ejecutar con dos semillas:

```bash
python cnn_lab.py --part ablation --ablation width --epochs 4 --seed 42 --batch-size 64 --threads 0 --lr 0.001 --data-dir data --out outputs/seed42
python cnn_lab.py --part ablation --ablation width --epochs 4 --seed 123 --batch-size 64 --threads 0 --lr 0.001 --data-dir data --out outputs/seed123
```

Cada ejecución genera sus propias figuras y JSON dentro de su carpeta, evitando que una semilla borre los resultados de la otra.
El modelo final usa `c1=32, c2=64`, seleccionado por exactitud de validacion en ambas semillas.

El modelo 32/64 obtuvo exactitud de validación `0.9086` con la semilla 42 y
`0.9088` con la semilla 123. Fue la mejor variante en ambas ejecuciones, frente a
`0.9030/0.9010` para 16/32 y `0.8900/0.8898` para 8/16. Su ganancia debe interpretarse
junto con el aumento de parámetros: pasó de 52,138 parámetros en 8/16 a 220,234 en 32/64.

Prueba corta opcional del bloque de aumento:

```bash
python cnn_lab.py --part ablation --ablation augment --epochs 1 --seed 42 --subset 2000 --batch-size 64 --threads 0 --lr 0.001 --data-dir data --out outputs/augment_test
```

### Parte 4: evaluacion final

Ejecutar una sola vez al terminar el experimento:

```bash
python cnn_lab.py --part interpret --epochs 5 --seed 42 --batch-size 64 --threads 0 --lr 0.001 --data-dir data --out outputs
```

Genera:

- `outputs/04_confusion.png`
- `outputs/04_filtros.png`
- `outputs/04_mapas_activacion.png`
- `outputs/04_errores.png`
- `outputs/04_test.json`
- `outputs/cnn_final.pt`

No ajustar hiperparametros despues de usar el conjunto de prueba.

## Opciones utiles

- `--subset N`: usa solo las primeras `N` imagenes de entrenamiento. Es para equipos lentos y no debe usarse en la ejecucion final reportada.
- `--threads N`: fija el numero de hilos CPU.
- `--batch-size N`: cambia el tamaño de lote.
- `--seed N`: fija la semilla.
- `--epochs N`: indica las épocas.
- `--lr N`: cambia la tasa de aprendizaje.
- `--data-dir DIR`: carpeta donde se descargan o encuentran los datos.
- `--out DIR`: carpeta de resultados.

## Resultados obtenidos

- CNN base: 105,866 parámetros.
- MLP: 109,386 parámetros.
- Variación de exactitud de validación entre las dos semillas de línea base:
  - MLP: 0.8710 (semilla 42) y 0.8668 (semilla 123), diferencia 0.0042.
  - CNN: 0.9002 (semilla 42) y 0.8974 (semilla 123), diferencia 0.0028.
- Estas diferencias describen solo las dos semillas ejecutadas; no son una prueba de significancia estadística.
- Ablacion ganadora: `32/64`.
- Exactitud de validacion: 0.9086 con semilla 42 y 0.9088 con semilla 123.
- Validacion del checkpoint final guardado: 0.9122 (4,561/5,000), en `outputs/04_validation_final.json`. Se evaluo solo validacion; no se repitio la prueba.
- Exactitud final de prueba: 91.40 %.

Los resultados finales de la ablacion estan en `outputs/seed42/` y `outputs/seed123/`. Los archivos de ablacion que quedaron directamente en la raiz de `outputs/` corresponden a una corrida anterior y no se usan como resultados finales.
