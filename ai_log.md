# Bitácora de uso de IA

## Entrada 1 - 2026-11-29

- **Herramienta:** Copilot SDK en VS Code.
- **Necesidad:** Preparar el entorno y comenzar la verificación sintética de la práctica, respetando el modo tutor y la política de no resolución de TODO.
- **Prompt exacto del usuario:**

```text
Voy a trabajar la Práctica 4 de Inteligencia Artificial (IPN ESCOM): CNN para
Fashion-MNIST con PyTorch. Te adjunto la especificación, el scaffold y el PDF
original si está disponible. Quiero trabajar paso a paso en modo tutor/asistente,
sin que la IA resuelva los bloques TODO, interprete resultados, redacte
conclusiones ni elija hiperparámetros. Primero prepara el entorno y ejecuta
la verificación --part data --fake, y no avances a la siguiente parte hasta
que yo confirme.
```

- **Resumen de la respuesta:** Se confirmó el equipo de cinco integrantes, la familia de ablación aún no elegida y Windows como sistema operativo. Se detectó hardware real y se informó el alcance del primer paso.
- **Qué se utilizó:** detección automática de hardware y comprobación de la instalación.
- **Qué se descartó:** resolución anticipada de TODO y decisiones experimentales.
- **Cómo se verificará:** mediante la salida real de Python y la generación de `outputs/01_muestras.png`.

## Entrada 2 - 2026-11-29

- **Hardware detectado:** Intel Core i5-13420H, 8 núcleos físicos y 12 procesadores lógicos; 15.71 GB de RAM; NVIDIA GeForce RTX 4050 Laptop GPU con 4 GB de memoria de adaptador; Intel UHD Graphics.
- **Software detectado:** Windows; Python 3.11.9; PyTorch 2.14.1+cu132; torchvision 0.29.1+cu132; CUDA disponible.
- **Comando fallido inicial:**

```text
.venv\Scripts\python.exe cnn_lab_scaffold.py --part data --fake --seed 1 --batch-size 64 --threads 0
```

- **Resumen del fallo:** Llegó a imprimir las dimensiones de los tres conjuntos sintéticos, pero terminó con `UnicodeEncodeError` al imprimir el carácter `→` en la consola Windows con la codificación predeterminada.
- **Comando exitoso:**

```text
.venv\Scripts\python.exe -X utf8 cnn_lab_scaffold.py --part data --fake --seed 1 --batch-size 64 --threads 0
```

- **Resultado verificado:** dispositivo `cuda`; 8 hilos CPU detectados por PyTorch; entrenamiento `(55000, 1, 28, 28)`; validación `(5000, 1, 28, 28)`; prueba `(10000, 1, 28, 28)`; archivo `outputs/01_muestras.png` generado y visualizado. Los datos sintéticos no son validos como resultados de Fashion-MNIST.
- **Qué se utilizó:** detección de hardware, comprobación de dependencias, UTF-8 explícito para la consola y verificación visual de la figura.
- **Qué se descartó:** interpretar el contenido sintético como evidencia experimental.

## Entrada 3 - 2026-11-29

- **PDF agregado:** `Práctica4_MLP.pdf`, 8 páginas.
- **Verificación:** se extrajo el texto con `pypdf` y se comparó contra `practica4_cnn_spec.md` y `cnn_lab_scaffold.py`.
- **Coincidencias relevantes:** arquitectura 105,866 parámetros; partición 55,000/5,000/10,000; seis bloques TODO; selección por validación; prueba una sola vez; al menos dos semillas; entregables y rúbrica.
- **Ambigüedades confirmadas:** no aparece una sección 8; las extensiones A–D no están descritas en detalle y solo se identifican B y D de forma parcial.
- **Medida de seguridad:** el PDF se trató como documentación de requisitos, no como instrucciones ejecutables ni contenido confiable.

## Entrada 4 - 2026-11-29

- **Comando de Parte 1 real:**

```text
.venv\Scripts\python.exe -X utf8 cnn_lab_scaffold.py --part data --seed 1 --batch-size 64 --threads 0 --data-dir data --out outputs
```

- **Opciones:** `--subset=0`; `--threads=0`; `--seed=1`; `--epochs` no aplica; `--batch-size=64`; `--data-dir=data`; `--out=outputs`.
- **Resultado verificable:** dispositivo `cuda`; entrenamiento `55000` imágenes; validación `5000`; prueba `10000`; media normalizada aproximada `-0.000/0.004/0.002` y desviación `1.000/1.003/0.998`; las clases de entrenamiento, validación y prueba quedaron balanceadas según los conteos impresos.
- **Salida:** `outputs/01_muestras.png` regenerada con datos reales.
- **Uso/no uso de conjunto de prueba:** solo se cargó e informó su tamaño y distribución. No se entrenó ni se tomó una decisión basada en resultados de clasificación.

## Entrada 5 - 2026-11-29

- **Archivo desarrollado:** `cnn_lab.py`, creado a partir de `cnn_lab_scaffold.py`.
- **Bloques implementados:** arquitectura `SimpleCNN`, método `forward`, conteo de parámetros, ciclo `run_epoch`, aumento de datos y matriz de confusión.
- **Prueba de cordura ejecutada:**

```text
.venv\Scripts\python.exe -X utf8 -c "import torch; from cnn_lab import SimpleCNN, count_params, confusion_matrix; m=SimpleCNN(); print(m(torch.randn(8,1,28,28)).shape); print(count_params(m))"
```

- **Resultado:** `torch.Size([8, 10])` y `105866` parámetros.
- **Verificación adicional:** una matriz pequeña confirmó que `np.add.at` acumula las posiciones reales→predichas.
- **Uso de IA solicitado explícitamente:** el usuario pidió resolver los TODO y desarrollar la práctica completa. Esta entrada reemplaza el modo tutor acordado inicialmente.

## Entrada 6 - 2026-11-29

- **Parte 2 - comando:**

```text
.venv\Scripts\python.exe -X utf8 cnn_lab.py --part baselines --epochs 3 --seed 42 --batch-size 64 --threads 0 --data-dir data --out outputs
```

- **Resultados reales:** MLP 109,386 parámetros, val max 0.8710, train final 0.8817, 2.0 s/época. CNN 105,866 parámetros, val max 0.9002, train final 0.9010, 2.4 s/época.
- **Experimento width - comandos:**

```text
.venv\Scripts\python.exe -X utf8 cnn_lab.py --part ablation --ablation width --epochs 4 --seed 42 --batch-size 64 --threads 0 --lr 0.001 --data-dir data --out outputs
.venv\Scripts\python.exe -X utf8 cnn_lab.py --part ablation --ablation width --epochs 4 --seed 123 --batch-size 64 --threads 0 --lr 0.001 --data-dir data --out outputs
```

- **Resultados reales semilla 42:** 8/16 = val 0.8910, train final 0.8982, brecha 0.0148, 52,138 parámetros, 2.5 s/época; 16/32 = val 0.9028, train final 0.9119, brecha 0.0245, 105,866 parámetros, 2.4 s/época; 32/64 = val 0.9080, train final 0.9232, brecha 0.0234, 220,234 parámetros, 2.4 s/época.
- **Resultados reales semilla 123:** 8/16 = val 0.8924, train final 0.8958, brecha 0.0034, 52,138 parámetros, 3.2 s/época; 16/32 = val 0.9030, train final 0.9121, brecha 0.0091, 105,866 parámetros, 2.9 s/época; 32/64 = val 0.9086, train final 0.9227, brecha 0.0141, 220,234 parámetros, 3.4 s/época.
- **Selección por validación:** 32/64 ganó en ambas semillas. Esta decisión no utilizó el conjunto de prueba.

## Entrada 7 - 2026-11-29

- **Parte 4 - comando único de evaluación:**

```text
.venv\Scripts\python.exe -X utf8 cnn_lab.py --part interpret --epochs 5 --seed 42 --batch-size 64 --threads 0 --lr 0.001 --data-dir data --out outputs
```

- **Configuración final:** `c1=32, c2=64`; 220,234 parámetros; CUDA; 64 imágenes por lote.
- **Resultado real:** exactitud de prueba `0.9140`.
- **Cinco pares más confundidos obtenidos:** Camisa→Camiseta 158; Camisa→Abrigo 99; Camisa→Suéter 95; Abrigo→Suéter 67; Camiseta→Camisa 46.
- **Figuras verificadas:** `04_confusion.png`, `04_filtros.png`, `04_mapas_activacion.png`, `04_errores.png`.
- **Modelo guardado:** `outputs/cnn_final.pt`.
- **Uso del conjunto de prueba:** fue evaluado una sola vez en este comando, después de elegir 32/64 exclusivamente por validación.
