# Introducción a Java

Para empezar necesitamos definir que es lo que lleva en un archivo java

## **1.- PACKAGE:** 
>Esto define el "Espacio de nombre" o carpeta donde vive la clase.

Esto ayuda a organizar el código y evitar conflictos de nombres.

La sintaxis de package sigue una convención llamada **Domain Name Reverse** "Nombre de dominio invertido"

    package Sueprior.Organizacion.SubProyectoModulo;

## **2.- IMPORT:** 
> Trae herramientas externas para usar en tu clase.

Por ejemplo importamos la clase Scanner para leer datos desde consola.

    import java.util.Scanner;

----

## **3.- JavaDoc**
Una buena practica es tener documentado e una clase o un metodo para que ayude a cualquier desarrollador entender qué es lo que hace sin tener que leer linea por linea la lógica interna.

Esto se logra medianete la herramientoa de **JavaDoc** que utiliza la técnica en formato HTML para generar documentación a partir de comentarios escritos en el código.

>**Estructura y Sintaxis:** A diferencia del Slash doble(//): esto para comentario de una solo linea o Slash-asterisco, asterisco-slash(/**/): Sirve Comentar un bloque de código.

Se utiliza Slash - Doble asterisco y cada punto se continua con asterisco.

Ejemplo:

``` java
/** 
 * @author Cecilia Vergara
 * @version 1.0
 * 
 * Ejemplo de java doc para tener buenas practicas y documentar de la mejor forma

```
**Etiquetas principales**

| Etiqueta| Descripción| Uso|
|---------|------------|-----|
|@param|Define los parámetros de entrada de un método.|@param nombre El nombre del usuario.
|@return|Explica qué valor devuelve el método.|@return El total de la suma.
|@throws / @exception|Indica qué excepciones o errores puede lanzar.|@throws IOException Si el archivo no existe.
|@author|Indica quién escribió el código.|@author Nombre del Autor.
|@version|Especifica la versión actual del módulo.|@version 1.0.2
|@see|Añade una referencia o enlace a otra clase o método.|@see java.util.List
|@since,Indica desde qué versión del proyecto está disponible.|@since 2026-05
|@deprecated| Marca código que ya no debería usarse, aunque todavía funcione.| @deprecated Este método es lento.
|

---
## 4.- CONSTANTES: 

Es un valor que no puede se modificado ni alterado durante la ejecución

>Se definem con **static final** y se escribe en MAYUSCULA_CON_GUIONES.
Ejemplo:

```java
    public static final tipo NOMBRE_EN_MAYUSCULA = valor;

    public static final double PI = 3.14159;
```

## 5.- Función Main

> El método main es el punto de entrada de cualquier aplicación java. Es el primer bloque do código que la máquina virtual de java (JVM) busca para empezar a ejecutar las instrucciones.

**Ojo:** Sin un método main, el programa simplemente no puede "arrancar".

```java
public static void main(String[] args) {
    // El código comienza aquí
}
```

### ¿Por qué tiene cada una de esas palabras?

Para que Java sea capaz de ejecutar el programa, el método debe cumplir con estas reglas estrictas:

* **public (Modificador de acceso):** Debe ser público para que la JVM, que es un programa externo a tu clase, pueda acceder a él y ejecutarlo sin restricciones.

* **static (Palabra clave):** Esto es crucial. Significa que el método pertenece a la clase y no a un objeto específico. Gracias a esto, la JVM puede llamar al método main sin tener que crear una instancia (usar new) de la clase primero.

* **void (Tipo de retorno):** Indica que el método no devuelve ningún valor después de terminar su ejecución. Simplemente realiza las tareas y finaliza.

* **main (Nombre del método)**: Es el nombre reservado que busca la JVM. Si le pones principal o Main (con M mayúscula), Java no lo reconocerá como el punto de inicio.

* **String[] args (Parámetros)**: Es un arreglo de cadenas de texto. Permite que el programa reciba información desde la consola o línea de comandos al momento de iniciarse.

## **6.-VARIABLES**
 > Una variable en un contenedor que contiene contenido (datos) esto puede cambiar durante la ejecución de un programa.
 
### 1. Los tres componentes de una variable

Para que una variable exista en lenguajes como Java, necesita tres cosas:

* **Tipo de dato:** Define qué clase de información puede guardar la "caja" (un número entero, un texto, un decimal, etc.).

* **Nombre (Identificador)**: Es el nombre que tú le das. Por convención, en Java se usa camelCase (ejemplo: stockMinimo).

* **Valor**: Es el contenido actual de la caja.

### VAR
La palabra reservada **var** permite inferir (deducir) el tipo de dato local.

### Reglas de oro para usar VAR
* **Solo variables locales:** Solo funciona dentro de métodos (dentro de las llaves { }). No puedes usarlo para definir atributos de una clase (variables globales).

* **Inicialización inmediata:** Debes asignar un valor en la misma línea que declaras el var. No puedes hacer var x; y luego x = 5;.

* **No permite valores nulos:** No puedes decir var x = null; porque el compilador no tendría forma de saber si ese null es un String, un objeto o cualquier otra cosa.

* **No cambia de tipo:** Aunque se llame var, Java sigue siendo un lenguaje de tipado fuerte. Si defines var edad = 25;, esa variable es un int para siempre; no puedes intentar guardarle un String después.

## **7.- FUNCIÓN**

> También llamada método, es un bloque de código reutilizable que realiza una tarea especifica.

### Partes de una función:

---
#### **1.- Encabezado**

* **Modificador de acceso:** Determina quién puede ver la función (ej. public, private).

* **Tipo de retorno:** Indica qué "producto" entrega la función al terminar. Si no entrega nada, se usa la palabra void.

* **Nombre de la función:** Debe ser un verbo que describa la acción (ej. calcularSuma).

* **Parámetros (Paréntesis):** Son los datos de entrada que la función necesita para trabajar. Van dentro de los paréntesis (). Si no necesita nada, se dejan vacíos.
---
#### **2.- El cuerpo**
Es todo lo que está encerrado entre las llaves { }. Aquí es donde ocurre la "magia":

* **Instrucciones:** Las líneas de código que procesan la información.

* **Variables locales:** Datos que solo existen mientras la función se está ejecutando.

---
#### **3. Valor de retorno (return)**
Es la instrucción que finaliza la función y envía el resultado de vuelta a quien la llamó.

* **Regla de oro:** El dato que devuelves debe coincidir exactamente con el Tipo de retorno que declaraste en el encabezado.
