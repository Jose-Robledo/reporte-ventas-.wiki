# 1. ¿Qué problema resolvió cada librería utilizada?

En el proyecto se utilizarón tres librerías externas, cada una con una función diferente:
- Apache Commons CSV: me permitió leer y procesar el archivo ventas.csv de una manera más sencilla, sin tener que separar manualmente cada dato de las filas.
- JFreeChart: se utilizo para generar una gráfica de las ventas por producto. Esto permite visualizar los resultados de una manera más clara.
- Google Gen AI SDK: nos permitio conectar el programa Java con Gemini para enviarle los indicadores calculados y recibir un reporte ejecutivo redactado por inteligencia artificial.

# 2. ¿Qué licencia tiene cada dependencia y por qué es importante revisarla?

- Apache Commons CSV: tiene licencia Apache 2.0. Permite utilizar, modificar y distribuir la librería, incluso en proyectos comerciales, siempre que se respeten sus condiciones.

- JFreeChart: utiliza licencia LGPL 2.1 o posterior. Permite utilizar la librería en proyectos propios, pero establece condiciones que deben respetarse al distribuirla o modificarla.

- Google Gen AI SDK: tiene licencia Apache 2.0, que permite su uso y distribución bajo determinadas condiciones.

# 3. ¿Cuál es la diferencia entre empaquetar y desplegar?

la diferencia es que `empaquetar` consiste en reunir el código compilado y los recursos necesarios para crear un archivo ejecutable, en este caso un archivo .jar.

En cambio, `desplegar` consiste en llevar ese archivo a un entorno donde pueda ejecutarse.

En el laboratorio utilizamos Maven para empaquetar el proyecto y generar el archivo `reporte-ventas.jar` dentro de la carpeta `target`. Después lo ejecutamos desde una terminal, sin necesidad de abrir IntelliJ o ejecutar el programa desde el entorno de desarrollo.

# 4. ¿Qué función cumple Maven en el proyecto?
Maven es la herramienta que utilizamos para administrar y construir el proyecto Java.
Con Maven se pudo:
- Organizar las dependencias externas desde el archivo pom.xml.
- Descargar automáticamente las librerías necesarias.
- Compilar el código fuente.
- Empaquetar la aplicación en un archivo .jar.
- Facilitar que otra persona pueda reconstruir el proyecto utilizando el mismo archivo de configuración.
El comando que se utilizo para construir el proyecto es:

`mvn clean package`

# 5. ¿Qué parte del reporte calcula Java y qué parte realiza la IA?

En el proyecto separamos las responsabilidades para que la inteligencia artificial no realice los cálculos matemáticos.

Java se encarga de:
- Leer los registros del archivo ventas.csv.
- Calcular el valor total de las ventas.
- Calcular la cantidad total de unidades vendidas.
- Identificar el producto con mayor valor vendido.
- Calcular el valor promedio de venta por registro.
- Generar la gráfica con los resultados.

Gemini se encarga de:
- Recibir los indicadores calculados previamente por Java.
- Interpretar la información proporcionada.
- Redactar un reporte ejecutivo de máximo tres párrafos.

se considera que esta separación es importante porque los cálculos deben ser realizados por el programa, donde se puede controlar las operaciones y obtener resultados verificables. La IA solamente ayuda a interpretar y presentar la información de una forma más comprensible.

# 6. ¿Qué cambiaría si la aplicación debiera ejecutarse en un servidor en lugar de un computador local?

Si la aplicación tuviera que ejecutarse en un servidor, tendría que adaptar algunas partes del proyecto.

Por ejemplo, tendría que configurar el servidor para que tuviera instalado Java y los recursos necesarios para ejecutar el archivo JAR. También tendría que establecer una ubicación adecuada para el archivo ventas.csv y para los reportes generados.

Además, tendría que configurar la variable de entorno GOOGLE_API_KEY directamente en el entorno del servidor, sin escribir la clave dentro del código fuente.

También sería importante implementar un manejo adecuado de errores, registros de ejecución y permisos de acceso. De esta manera, la aplicación podría funcionar de forma más estable y permitir que otros usuarios accedieran a sus resultados.
