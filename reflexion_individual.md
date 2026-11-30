# Reflexión individual

La IA fue útil para preparar el entorno y diagnosticar el error `UnicodeEncodeError` que apareció al ejecutar el programa en Windows. La solución fue ejecutar Python con UTF-8 y repetir la comprobación. También permitió comparar el PDF original con el resumen y organizar los comandos y archivos. Estas tareas ahorraron tiempo sin sustituir la escritura del código ni las decisiones experimentales.

Habría sido engañosa si hubiera presentado los resultados obtenidos con datos sintéticos como si pertenecieran a Fashion-MNIST real. Las ejecuciones con `--fake` solo verifican que el programa funciona; no representan exactitudes ni particiones reales. Por ello distinguí ambas pruebas y ejecuté la Parte 1 real antes de continuar. También confirmé los 55,000 datos de entrenamiento, los 5,000 de validación y los 10,000 de prueba.

Aprendí que una respuesta clara de la IA no basta para aceptar una afirmación. Las cifras deben verificarse con ejecución real, los parámetros deben coincidir con el cálculo manual y el conjunto de prueba debe usarse una sola vez. En esta práctica comprobé la salida `torch.Size([8, 10])`, los 105,866 parámetros de la CNN base y las ejecuciones con las semillas 42 y 123.

El experimento de ancho mostró que 32/64 fue mejor en validación en ambas semillas, pero también aumentó el número de parámetros. Aprendí que una decisión correcta requiere considerar exactitud, costo, brecha train-validación y variación entre semillas. No debe elegirse una configuración por una sola cifra ni por el conjunto de prueba.

Esta experiencia me enseñó que la IA puede apoyar el entorno, explicar errores y comparar documentación, pero no reemplaza la comprensión ni la responsabilidad del alumno. Debo explicar cada bloque TODO, revisar el cálculo manual y defender los resultados en una explicación oral. Antes de entregar, verificaré que las respuestas a las preguntas guía provengan de ejecuciones propias y que cada cifra pueda justificarse con archivos reproducibles.
