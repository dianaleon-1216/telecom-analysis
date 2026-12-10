# telecom-analysis
Objetivo del proyecto: Analizar el comportamiento demográfico y los patrones de consumo de telecomunicaciones (mensajería y llamadas) de los usuarios de ConnectaTel, con el fin de identificar problemas de calidad de datos, detectar segmentos de clientes según su intensidad de uso y proponer recomendaciones accionables para optimizar la oferta comercial de planes y aumentar la retención.

Datasets Utilizados:
* user_profile (4,000 registros): Contiene la información demográfica y contractual de cada cliente:
	• user_id: Identificador único del usuario (10000 a 13999).
	• age: Edad del cliente (rango real de 18 a 79 años tras depuración).
	• city: Ciudad de residencia (7 ciudades únicas, con 469 valores nulos equivalentes al 11.73%).
	• plan: Tipo de suscripción contratada (Básico: 64.9% y Premium: 35.1%).
* usage (40,000 registros): Registra el historial individual de eventos de comunicación:
	• id y user_id: Identificadores del evento y del usuario asociado.
	• type: Tipo de interacción (text para mensajes con 55.23%, y llamadas con 44.77%).
	• duration: Duración de la llamada en minutos (presenta 55.19% de nulos estructurales asociados a mensajes).
	• length: Extensión del mensaje en caracteres (presenta 44.74% de nulos estructurales asociados a llamadas).

las etapas del análisis realizada:  Exploración Inicial y Diagnóstico de Calidad, Limpieza y Validación Estructural, Ingeniería de Características e Integración, Análisis Visual y Detección de Outliers, Segmentación y Estrategia de Negocio

cómo ejecutar el notebook: Este proyecto está diseñado para ejecutarse de forma sencilla en Google Colab sin necesidad de configurar entornos locales complejos:
1. Haz clic en el botón o enlace para abrir el archivo .ipynb directamente en Google Colab (o sube el archivo desde Archivo > Subir cuaderno).
2. Asegúrate de tener los archivos de datos (user_profile y usage) cargados en la carpeta raíz de la sesión de Colab (panel izquierdo > icono de carpeta > Subir) o montados desde Google Drive.
3. En el menú superior, selecciona Entorno de ejecución > Ejecutar todas (Runtime > Run all) para reproducir secuencialmente la limpieza, los cálculos y las visualizaciones.

una breve guía de reproducción. Si desea replicar el análisis en la computadora local:
1. Clonar o descargar el repositorio con el notebook (.ipynb) y la carpeta de datasets.
2. Instalar las dependencias necesarias (Python 3.8+):bash
pip install pandas numpy matplotlib seaborn jupyter
Usa el código con precaución.
3. Verificar rutas de archivos: Confirma que las rutas dentro de pd.read_csv() apunten correctamente a la ubicación local de tus archivos de entrada.
4. Ejecutar celdas en orden: Corre las celdas de arriba hacia abajo para garantizar que la depuración del valor -999 y la agregación de variables se ejecuten antes de generar los gráficos.
