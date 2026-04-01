# Pruebas de Carga con Apache JMeter – PetStore API

## 📌 Descripción
Este repositorio contiene la implementación de pruebas de carga realizadas con **Apache JMeter 5.6.3** sobre el endpoint público de **PetStore API**.  
El objetivo es evaluar métricas de rendimiento como throughput, tiempos de respuesta y tasa de error, cumpliendo los criterios definidos en el reto técnico.

## 📂 Contenido
- `petstore_test.jmx` → Plan de prueba JMeter.
- `pets.csv` → Datos de entrada parametrizados.
- `readme.txt` → Instrucciones de ejecución en modo gráfico y consola.
- `conclusiones_pet.txt` → Hallazgos de la prueba PetStore.
- `InformeResultados.docx` → Informe final con hallazgos, conclusiones y recomendaciones.

## 🚀 Ejecución
### Modo gráfico
1. Abrir `jmeter.bat` desde la carpeta `bin`.
2. Cargar el archivo `petstore_test.jmx`.
3. Ejecutar la prueba y visualizar resultados en los listeners.

### Modo consola (CLI)
```powershell
cd C:\apache-jmeter-5.6.3\bin
.\jmeter.bat -n -t "C:\ruta\petstore_test.jmx" -l results.jtl -e -o report
