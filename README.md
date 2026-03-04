# 📘 Ejercicio en Clase 3 – Modularización en Java
## Curso: Programación 1

---

## 🎯 Objetivo

Aplicar los conceptos de:

- Modularización mediante métodos.
- Uso correcto de variables locales y globales.
- Validación de entradas del usuario.
- Manejo básico de excepciones.
- Mejora de la organización y legibilidad del código.

---

## 📌 Instrucciones Generales

- Trabajar en parejas (**Obligatorio**).
- No utilizar IA para el análisis.
- Se proporcionará un programa base en Java.
- Analizarlo, mejorarlo y documentar el proceso en este archivo `README.md`.

---

# 🧠 Parte 1 – Análisis del Programa Original

En esta sección deben analizar el programa entregado.

## 1️⃣ Identificación de Tareas Repetitivas

Responder:

- ¿Qué partes del código pueden convertirse en métodos?

Las principales tareas que pueden convertirse en métodos son:

- Agregar estudiante.

- Mostrar la lista de estudiantes.

- Calcular el promedio de calificaciones.

- Mostrar el estudiante con la calificación más alta.

Cada una de estas tareas realiza una función específica dentro del sistema, por lo que es recomendable separarlas en métodos.

………………………………………………………………………………………….. 
- ¿Qué bloques de código se repiten?


Algunos bloques del código se repiten en el programa original, especialmente en las validaciones que verifican si las listas de estudiantes o calificaciones están vacías antes de realizar alguna operación.

Por ejemplo, antes de calcular el promedio o mostrar el estudiante con mayor calificación se verifica si existen datos registrados.

Estas validaciones se repiten en diferentes partes del programa y podrían manejarse de manera más organizada mediante métodos.

………………………………………………………………………………………………………...
- ¿Qué responsabilidades pueden separarse?

Las responsabilidades que pueden separarse son las diferentes funciones del sistema, como:

Registrar estudiantes.

Mostrar la información de los estudiantes.

Realizar cálculos sobre las calificaciones.

Mostrar resultados al usuario.

Separar estas responsabilidades permite que cada método tenga una función específica, lo cual mejora la organización del programa.

…………………………………………………………………...
Ejemplos de posibles tareas:

- Agregar estudiante.
- Mostrar estudiantes.
- Calcular promedio.
- Mostrar estudiante con mayor calificación.

Explicar por qué dividir estas tareas mejora el programa.

Dividir el código en métodos mejora el programa porque hace que el código sea más organizado, más fácil de leer y más sencillo de mantener.

Cuando cada método tiene una sola responsabilidad, el programa se vuelve más claro y es más fácil identificar dónde realizar cambios o corregir errores.

Además, la modularización permite reutilizar código y facilita el trabajo en programas más grandes.

……………………………………………………………………...

## 2️⃣ Variables Locales vs Globales

Responder:

- ¿Qué variables deberían declararse como globales (atributos `static` de la clase)?

Las variables que deben declararse como globales son aquellas que necesitan ser utilizadas por varios métodos del programa.

En este caso, las listas que almacenan la información de los estudiantes deben ser globales:

static List<String> estudiantes
static List<Double> calificaciones

Estas listas contienen los datos principales del sistema y son utilizadas por diferentes métodos del programa.

………………………………………………………………………………………………………………………………...
- ¿Cuáles deberían ser locales dentro de un método?

Las variables que solo se utilizan dentro de un método deben declararse como variables locales.

Algunos ejemplos son:

nombre

calificacion

suma

promedio

maxCalificacion

estudianteMax

Estas variables solo se utilizan dentro de un método específico y no es necesario que sean accesibles desde otras partes del programa.

……………………...
- ¿Por qué?

Las variables locales tienen un alcance limitado al método donde se declaran, lo que ayuda a evitar errores y mantiene el código más organizado y las variables globales, en cambio, pueden ser utilizadas por varios métodos, por lo que deben usarse únicamente cuando es necesario compartir información entre diferentes partes del programa.

………………………………………...
Reflexionar sobre:

- Alcance (scope)

El alcance de una variable define en qué partes del programa puede ser utilizada. Las variables locales solo existen dentro del método donde fueron declaradas, mientras que las variables globales pueden ser utilizadas en toda la clase.

……………………………………………………………………………..
- Tiempo de vida de la variable

El tiempo de vida de una variable local termina cuando el método finaliza, mientras que las variables globales permanecen durante toda la ejecución del programa.

……………………………………………………………………………………………………………………………………...
- Riesgos de modificar datos globales accidentalmente

El uso excesivo de variables globales puede ser riesgoso, ya que diferentes métodos podrían modificar su valor accidentalmente y provocar errores inesperados.

…………………………………………………………………………………………………………...
# 🏗️ Parte 2 – Modularización del Programa

Reestructurar el programa aplicando modularización:

- Crear métodos claros y específicos.
- Cada método debe tener una sola responsabilidad.
- Todos los métodos deben ser llamados desde `main`.
- Mantener el programa completamente funcional.

No es obligatorio usar nombres específicos, pero deben ser descriptivos.

Ejemplo de buenas prácticas:

- Un método = una responsabilidad.
- No mezclar múltiples tareas en un mismo método.
- Mantener el código ordenado e indentado.

RESPUESTA...

Para mejorar la estructura del programa se aplicó modularización dividiendo el código en diferentes métodos, cada método tiene una única responsabilidad y es llamado desde el método main/LAB1.

Los métodos implementados fueron:

agregarEstudiante()

mostrarEstudiantes()

calcularPromedio()

mostrarMejorEstudiante()

El método main/LAB1 se encarga de mostrar el menú y de llamar al método correspondiente según la opción seleccionada por el usuario.

Esta organización permite que el programa sea más claro y fácil de mantener, ya que cada método realiza una tarea específica dentro del sistema, además el código queda mejor estructurado y más fácil de entender.

…………………………………………………………………………………………………………………………………...
# 🔐 Parte 3 – Validaciones y Manejo de Excepciones

Implementar mejoras en el programa:

- Validar entradas numéricas.
- Evitar que el programa falle si el usuario ingresa texto en lugar de números.
- Verificar que las calificaciones estén en un rango válido.
- Usar `try-catch` cuando sea necesario.

Explicar en esta sección:

- Qué errores podrían ocurrir.
- Qué validaciones implementaron.
- Por qué son importantes.

En el programa se implementaron validaciones para evitar errores durante la ejecución, uno de los posibles errores ocurre cuando el usuario ingresa texto en lugar de un número al momento de ingresar una calificación o seleccionar una opción del menú.

Para evitar que el programa se detenga por este tipo de errores, se utilizó un bloque try-catch que detecta entradas inválidas y solicita nuevamente el dato correcto, también se implementó una validación para verificar que las calificaciones ingresadas se encuentren dentro de un rango válido.

En este caso, las calificaciones deben estar entre 0 y 10. Si el usuario ingresa un número fuera de este rango, el programa muestra un mensaje de error y solicita nuevamente la calificación, estas validaciones son importantes porque permiten que el programa sea más seguro y evitan que se produzcan errores que interrumpan su funcionamiento.


……………………………………………………………………………………………...
# 🧩 Parte 4 – Preguntas de Reflexión

Responder con sus propias palabras.

## 1️⃣ ¿Qué ventajas tiene dividir el código en métodos?

Dividir el código en métodos permite organizar mejor el programa y hace que cada parte del código tenga una función específica.

Esto facilita la lectura del programa, ya que cada método tiene un nombre que describe lo que hace, además permite reutilizar código y facilita el mantenimiento del programa, ya que si se necesita modificar una función solo se debe cambiar el método correspondiente.


Reflexionar sobre:

- Organización
- Reutilización
- Mantenimiento
- Claridad

---

## 2️⃣ ¿Por qué no es recomendable usar muchas variables globales?

No es recomendable usar muchas variables globales porque pueden ser modificadas desde diferentes partes del programa, lo que puede generar errores difíciles de detectar.

Cuando varias partes del código dependen de una misma variable global, el programa se vuelve más difícil de depurar y mantener, por esta razón, es mejor utilizar variables locales siempre que sea posible y reservar las variables globales solo para datos que realmente necesitan ser compartidos entre varios métodos.

Reflexionar sobre:

- Posibilidad de errores inesperados
- Dificultad para depurar
- Dependencia entre métodos

---

## 3️⃣ ¿Cómo mejora la modularización la legibilidad del código?

La modularización mejora la legibilidad del código porque divide el programa en partes más pequeñas y organizadas.

Cada método representa una función específica, lo que permite entender más fácilmente cómo funciona el programa.

Esto facilita que otros programadores puedan leer el código, entenderlo y realizar modificaciones si es necesario.

……………………………………...
# 📦 Entregables

## 1️⃣ Código Java

- Archivo `Main.java`.
- Modularizado correctamente.
- Funcional.
- Con validaciones básicas.
- Ordenado y bien indentado.

---

## 2️⃣ Este archivo `README.md`

Debe contener:

- Análisis del programa original.  ✅
- Decisiones de modularización. ✅
- Justificación de variables locales y globales. ✅
- Respuestas a las preguntas guía. ✅
- Explicación de validaciones implementadas. ✅

---

# 📊 Criterios de Evaluación

| Criterio | Puntos |
|----------|--------|
| Programa funciona correctamente | 30 |
| Modularización adecuada | 25 |
| Uso correcto de variables locales y globales | 15 |
| Validaciones implementadas | 15 |
| Calidad del README | 15 |
| **Total** | **100 puntos** |
ng README.md…]()
