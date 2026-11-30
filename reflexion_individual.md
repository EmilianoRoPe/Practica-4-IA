# Reflexión individual

La IA fue útil para preparar el entorno y explicar el error `UnicodeEncodeError` ocurrido al imprimir el carácter de flecha en Windows. La solución fue ejecutar Python con UTF-8 y repetir la comprobación sintética. También ayudó a ordenar los archivos y revisar la correspondencia entre el PDF, el resumen y el código. Estas tareas permitieron ahorrar tiempo sin sustituir las decisiones propias.

Sin embargo, habría sido engañosa si hubiese utilizado los datos sintéticos como evidencia real o hubiera elegido la configuración ganadora antes de experimentar. Las muestras fake tienen patrones artificiales y no permiten afirmar exactitudes sobre Fashion-MNIST. Por eso confirmé que la descarga real produjo 55,000 imágenes de entrenamiento, 5,000 de validación y 10,000 de prueba, y respeté que la prueba se evaluara una sola vez.

También habría sido un riesgo pedirle a la IA que resolviera los bloques TODO o interpretara los resultados sin verificación. Una explicación correcta de forma general no garantiza que las líneas sean funcionales. Verifiqué por mí mismo la salida `torch.Size([8, 10])`, los 105,866 parámetros de la CNN base y la ejecución con las semillas 42 y 123.

Aprendí que una CNN no debe evaluarse únicamente por su exactitud. Fue necesario comparar parámetros, segundos por época y brecha entre entrenamiento y validación. El experimento de ancho mostró que la configuración 32/64 fue mejor en ambas semillas, pero aumentaba los parámetros respecto a 16/32.

El caso útil fue el diagnóstico del entorno y de los errores técnicos. El caso engañoso hubiera sido aceptar cifras sintéticas o conclusiones sin ejecutar el código. Aprendí que la IA puede ahorrar tiempo y señalar problemas, pero no puede reemplazar la comprensión ni justificar resultados. Debo poder explicar cada línea, elegir factores solo después de una hipótesis y sustentar cada conclusión con evidencia real obtenida personalmente. Además, tengo que describir qué funcionó, qué falló y cómo comprobé cada afirmación importante.
