Instrucciones de ejecución - Prueba de Carga con Apache JMeter

Este proyecto contiene una prueba de carga sobre el endpoint público de PetStore API, utilizando Apache JMeter en modo gráfico y modo consola. Se incluye parametrización desde archivo CSV, validaciones de tiempo de respuesta, tasa de error y generación de reportes.

Requisitos:
- Apache JMeter versión 5.6.3 (modo portable o instalado)
- Java 8 o superior
- Sistema operativo Windows
- Archivo pets.csv ubicado en la misma carpeta que el archivo .jmx

Archivos incluidos:
- petstore_test_reports.jmx → Plan de prueba con listeners y validaciones
- pets.csv → Datos de entrada con 100 mascotas
- conclusiones.txt → Hallazgos del ejercicio
- readme.txt → Este documento

Pasos para ejecutar en modo gráfico:
1. Abrir Apache JMeter (jmeter.bat si es portable).
2. Cargar el archivo petstore_test_reports.jmx.
3. Verificar que el archivo pets.csv esté en la misma carpeta.
4. Ejecutar la prueba desde el botón "Start".
5. Visualizar resultados en los listeners:
   - Summary Report
   - Aggregate Report

Pasos para ejecutar en modo consola (CLI):
1. Abrir PowerShell o CMD.
2. Navegar a la carpeta bin de JMeter:
   cd C:\apache-jmeter-5.6.3\bin
3. Ejecutar el siguiente comando:
   .\jmeter.bat -n -t "C:\ruta\petstore_test_reports.jmx" -l results.jtl -e -o report
   (Reemplazar "C:\ruta\" por la ruta real del archivo .jmx)

4. Al finalizar, abrir el archivo:
   report\index.html
   Este dashboard incluye gráficos de:
   - Usuarios virtuales vs tiempo
   - Throughput (peticiones por segundo)
   - Tiempos de respuesta (avg, min, max, percentiles)
   - Tasa de error

Tecnologías utilizadas:
- Apache JMeter 5.6.3
- PetStore API pública (https://petstore.swagger.io/v2/pet)
- Windows PowerShell / CMD

Notas:
- El endpoint de PetStore permite automatización y pruebas de carga.
- Se descartó el endpoint de login de FakeStoreAPI por restricciones que impiden pruebas automatizadas (ver conclusiones.txt).

