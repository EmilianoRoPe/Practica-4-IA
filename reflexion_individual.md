# Reflexión individual

La IA fue útil para preparar el entorno y diagnosticar el error `UnicodeEncodeError` que apareció al ejecutar el programa en Windows. La solución fue ejecutar Python con UTF-8 y repetir la comprobación. También ayudó a comparar el PDF original con el resumen y a organizar los comandos y archivos. Estas tareas ahorraron tiempo sin sustituir las decisiones experimentales ni la comprobación del código.

Una posible confusión fue interpretar una ejecución sintética como evidencia de Fashion-MNIST. Las muestras generadas con `--fake` permiten comprobar que el programa se ejecuta, pero no contienen los patrones ni las distribuciones reales del conjunto. Por eso no acepté sus cifras como resultados y ejecuté la Parte 1 real. También confirmé 55,000 imágenes de entrenamiento, 5,000 de validación y 10,000 de prueba.

Aprendí que una respuesta clara no basta para aceptar una afirmación. Las cifras deben verificarse con una ejecución real, los parámetros deben coincidir con el cálculo manual y el conjunto de prueba debe evaluarse una sola vez. Comprobé la forma `torch.Size([8, 10])`, los 105,866 parámetros de la CNN base y las ejecuciones con las semillas 42 y 123.

El experimento de ancho mostró que 32/64 obtuvo mejor exactitud de validación en ambas semillas, aunque aumentó el número de parámetros. Comprendí que no debe elegirse una configuración por una cifra aislada: es necesario considerar exactitud, costo, brecha train-validación y variación entre semillas.

Esta práctica me enseñó que la IA puede apoyar el diagnóstico técnico y la organización documental, pero no reemplaza el razonamiento ni la responsabilidad individual. Debo explicar cada bloque TODO con mis propias palabras y justificar los resultados de forma oral. Al revisar las preguntas guía, pude relacionar pesos compartidos, campo receptivo y concentración de parámetros con cifras verificadas. Comprendí que reproducir un experimento exige conservar semillas, opciones, carpetas de salida y comandos exactos.
