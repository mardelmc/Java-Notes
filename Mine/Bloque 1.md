# TEMA 1: FUNDAMENTOS TEÓRICOS

**PROGRAMA INFORMÁTICO:** Conjunto de instrucciones que el ordenador entiende y ejecuta para realizar una acción.

**PROCESO:** es el programa ejecutándose que genera procesos. Un programa puede tener varios procesos. Estos procesos consumen recursos del sistema (memoria, cpu, etc.)

**Lenguaje de programación:** es la forma de pasar la lógica humana al lenguaje máquina. De una orden en un lenguaje natural al lenguaje de ceros y unos.

[...]


# TEMA 2: INTRODUCCION A JAVA

Para comenzar se empieza con una [[clase pública]] y un [[método]] que está dentro de la clase. 

```java
/* 
	Una clase publica tiene un método Main que imprime un mensaje.
	Esto es un comentario en bloque :D
*/

public class MiPrograma { 
	public static void main(String[] args) { 
		// Aquí comienza la ejecución del programa. Comentario de linea :D
		System.out.println("Hey!");  
	} 
}
```

Todo el código de Java debe de estar dentro de una **clase**, las clases van en formato *Uppercase*. El nombre del archivo donde se guarda el código debe ser el mismo que el de la clase. (MiPrograma.java).

El método principal por el que el **programa arranca** debe empezar `public static void main(String[] args)`.

> [!Tip] Atención 
> Java tiene sensibilidad a las mayúsculas, no es lo mismo A que a
> Cada línea, debe acabar en ;

## Variables y tipos
Hay dos tipos de variables en JAVA, las más básicas son las llamadas primitivas, las más avanzadas son objetos.

Una variable no es más que un cachito de memoria que el sistema reserva para guardar diferentes tipos de datos.
* `int`: números enteros (1, 2, 3)
* `float`: números decimales (1,5 o 2,25)
* `boolean`: valor lógico (true o false, 0 o 1)
* `char`: un carácter

Y el primer objeto que se ve como tipo de variable, pero se usará como base.
* `String`: es una cadena de texto. 

> [!Tip] Atención 
> Al ser un objeto se declara en Uppercase.

```java
	int numero = 15;
	System.out.println(numero);
```

```java
	String name = "María";
	System.out.println(name);
```

Una variable puede variar según el programa avanza pero existe una manera de crear una variable constante que no puede cambiar.

```java
	final int myNum = 15;
	myNum = 20;               // petará
```

### Todas las variables primitivas
| Tipo de dato | Descripción                                                                   |
| ------------ | ----------------------------------------------------------------------------- |
| `byte`       | Guarda números desde -128 al 127                                              |
| `short`      | Guarda números desde  -32768 to 32767                                         |
| `int`        | Guarda números desde  -2,147,483,648 to 2,147,483,647                         |
| `long`       | Guarda números desde  -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 |
| `float`      | Guarda números décimales . De 6 a 7 decimales. 0,0000001                      |
| `double`     | Guarda números décimales . De 15 a 16 decimales. 0,0000001                    |
| `boolean`    | Guarda valores verdadero o falso                                              |
| `char`       | Guarda un simple caracter/letra/numero o valor ASCII                          |
### Conversión de tipos (CASTING)
Cambiar un tipo de dato por otro. 
* Implícito: automático y sin pérdida de información.

```java
	int x = 5;
	double y = x;
	
	System.out.println(x);    // 5
	System.out.println(y);    // 5.0
```

* Explícito: este se debe especificar porque puede haber pérdida de datos. 

```java
	double a = 9.78d;
	int b = (int) a; 
 
	System.out.println(a);    // 9.78
	System.out.println(b);    // 9
```

* De String a número: en este caso se usan objetos más avanzados. Es muy útil y usado.

```java
double a = 9.78d;
int b = (int) a;

System.out.println(a);    // Outputs 9.78
System.out.println(b);    // Outputs 9
```

Algunos casteos más avanzados
```java
	String texto1 = "123"; 
	int numero = Integer.parseInt(texto1);    // "123" → 123 
	String texto2 = "3.14"; 
	float decimal = Float.parseFloat(texto2); // "3.14" → 3.14 (tipo float)
```

> Si está entre "" es cadena de texto, si está sin eso es tratado como número. 
> Si pones texto sin comillas es tratado como variable. 

## Operadores matemáticos
| Operador | Nombre         | Descripción              | Ejemplo |
| -------- | -------------- | ------------------------ | ------- |
| +        | Suma           | Suma dos valores         | x + y   |
| -        | Resta          | Resta dos valores        | x - y   |
| *        | Multiplicación | Multiplica dos valores   | x * y   |
| /        | División       | Divide un valor por otro | x / y   |
| %        | Módulo         | Devuelve el resto        | x % y   |
| ++       | Incremento     | Suma a la variable 1     | ++x     |
| --       | Decremento     | Resta a la variable 1    | --x     |

```java
	int x = 10;
	int y = 3;
	
	System.out.println(x + y); // 13
	System.out.println(x - y); // 7
	System.out.println(x * y); // 30
	System.out.println(x / y); // 3
	System.out.println(x % y); // 1
	
	int z = 5;
	--z;
	System.out.println(z); // 4
	--z;
	System.out.println(z); // 3
```

### Incrementos y decrementos
Modifica el valor de variable en 1. Hay dos tipos pre o post, dependiendo donde se pongan los símbolos. 

```java
	int a = 5; 
	System.out.println(++a); //Cambia valor a 6 y luego la imprime (imprime, por lo tanto, 6).
	a = 5; 
	System.out.println(a++); //Imprime, y después cambia el valor (imprime, por lo tanto, 5).
	System.out.println(a); //6
```

## Entrada y salida por consola
Para imprimir se usa este método `System.out.println();` también existe
`System.out.print();` que es similar pero sin LN. Sirve para meter un salto de línea después de escribir.

>[!tip] Atención
>LN viene de Line Next (próxima línea).

```java
	System.out.print("Hola mundo\n");
```

Para la introducción por teclado en consola se usa readLine.
```java
	System.console().readLine("Como te llamas?");
```

https://www.w3schools.com/java/java_strings_specchars.asp
