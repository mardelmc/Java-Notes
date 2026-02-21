# Tema 4: Programación modular

## Concepto
Consiste en dividir un programa grande en partes más pequeñas, que realizan tareas concretas.
Esto es muy usado para poder reutilizar código con el fin de no repetir código, lo cual lo hace más legible y fácil de mantener.
Ventajas: 
* Reutilización del código. 
* Menor complejidad y errores más fáciles de localizar. 
* Facilita el trabajo en equipo. 
* Mejora la claridad y la estructura del programa.

## Métodos, funciones y procedimientos
En Java, los subprogramas se denominan métodos. Y los métodos, puede simplemente realizar operaciones, o además devolver un valor al main o al lugar desde el que se invocan. En función de esto, de si devuelven o no, los llamamos Procedimientos o Funciones.

| Tipo          | Qué hace                               | Sintaxis              |
| ------------- | -------------------------------------- | --------------------- |
| Procedimiento | Ejecuta una acción, no devuelve valor  | `void nombreMetodo()` |
| Función       | Realiza una acción y devuelve un valor | `tipo nombreMetodo()` |

Procedimiento:
```java
public static void saludar() { 
  System.out.println("Hola, bienvenido al programa"); }
```

Función:
```java
public static int sumar(int a, int b) { 
	return a + b; // Devuelve la suma 
}
```

Llamada:
```java
public static void main(String[] args) { 
	saludar(); // Llamada al procedimiento 
	int resultado = sumar(5, 3); // Llamada a la función   
	System.out.println(resultado); 
}
```

* `saludar()`: nombre del método.
* `static`: significa que el método pertenece a la clase principal (Main Class).
* `void`: significa que este método no devuelve ningún valor. (No hay return).

```java
public class Main {
  static void saludo() {
	    System.out.print("Holi!");
  }

  public static void main(String[] args) {
    saludo();
    saludo();
    saludo();
  }
}

// Holi!
// Holi!
// Holi!
```

## Ámbito y visibilidad de variables
En java, las variables solo son accesibles dentro de la parte donde han sido creadas, a esto se le llama Scope o alcance. También son llamadas variables locales. 

```java
public static void ejemplo() { 
	int numero = 5; // variable local 
	System.out.println(numero); 
} // Aquí "numero" ya no existe
```

Cuando se usan funciones, pueden ser pasadas como parámetro sino, la función no es capaz de acceder a ella.


Otro ejemplo:

```java
public class Main {
  public static void main(String[] args) {

    // Aquí no existe x

    { // Cualquier función o bloque

        // Aquí no existe x

      int x = 100;

      // Aquí SI puedes usar x
      System.out.println(x);

    } // Fin de función o bloque

      // Aquí no existe x

  }
}
```

Las variables solo pueden ser usadas donde el código las "ve". Es decir:
* No antes de ser declaradas.
* No fuera del bloque donde son declaradas.

```java
public class Main {
  public static void main(String[] args) {

    for (int i = 0; i < 5; i++) {
      System.out.println(i); // i es accesible
    }

    // i no es accesible porque está fuera del bloque del for
  }
}
```

Pero pueden ser declaradas de nuevo como si no existieran antes fuera del bloque.
```java
public class Main {
  public static void main(String[] args) {

    for (int i = 0; i < 3; i++) {
      System.out.println("Bucle 1: " + i);
    }

    for (int i = 0; i < 2; i++) {
      System.out.println("Bucle 2: " + i);
    }
  }
```

>[!tip] Recuerda
> Una variable, dentro del mismo bloque no puede ser redeclarada, porque entraría en conflicto. 
> Pero si puede ser redefinida.

La excepción a esto son las [[variables globales]], que son variables que son declaradas fuera de los métodos.

## Paso de parámetros
Cuando un método necesita recibir datos, se usan parámetros.  
**Por valor**
Se envía una copia no la variable original.
Y el valor dentro del método no afecta a la variable original.

```java
public static void main(String[] args) { 
	int x = 5; 
	duplicar(x); 
	System.out.println(x); // sigue valiendo 5 
} 

public static void duplicar(int n) { 
	n = n * 2; 
}
```

**Por referencia** (TODAVÍA NO SE DA)
Cuando se pasan [[objetos]] o [[arrays]] se pasa una referencia de memoria. No se pasa el valor, se pasa la dirección de memoria donde esta la variable. Esto implica que si el método SI AFECTA a la variable original.


Este ejemplo comprueba la edad, pasándosela por parámetro.
```java
public class Main {

	public static void main(String[] args) {
			compruebaEdad(20);
		}
	
	
	static void compruebaEdad(int edad) {
		if (edad < 18) {
			System.out.println("Acceso denegado - Eres menor!");
		  
		} else {
			  System.out.println("Acceso conseguido - Eres mayor!");
			}
		}
	}
}

// Sale "Acceso conseguido - Eres mayor!"
```

Para pasarle un parámetro hay que poner el tipo de variable que es al hacer la llamada.
`static void compruebaEdad(int edad)`.

## Sobrecarga de métodos
Se pueden tener varios métodos con el mismo nombre pero diferentes parámetros (distinta cantidad o distinto tipo).

```java
public static int sumar(int a, int b) {
	return a + b; 
} 
public static int sumar(int a, int b, int c) { 
return a + b + c; 
}
```

```java
public static int sumar(int a, int b) { 
	return a + b; 
} 
public static float sumar(float a, float b) { 
	return a + b; 
}
```

Java elegirá automáticamente cuál usar según los parámetros que reciba. 


### Introducción a la recursividad
Es como se llama a una función que se llama a sí misma para resolver un problema, es como un bucle pero si usar la estructura del bucle. 
```java
//int n = 3;
public static void cuentaAtras(int n) { 
	if (n == 0) { 
	System.out.println("Start!"); 
	} else { 
		System.out.println(n); 
		cuentaAtras(n - 1); // llamada recursiva 
	} 
}
```
En este ejemplo se ve como en la estructura del if en el else que es lo primero que se ejecuta se muestra el número y después se llama a sí misma  pero restando uno, cada vez.
De forma que cuanto llegue a 0 el bucle parará porque en vez de entrar en el else entra al if y ahí para la ejecución.
```
3
2
1
Start!
```

```java
public class Main {
  public static int sum(int k) {
    if (k > 0) {
      return k + sum(k - 1);
    } else {
      return 0;
    }
  }

  public static void main(String[] args) {
    int result = sum(10);
    System.out.println(result);
  }
}
```

```
10 + sum(9)  
10 + ( 9 + sum(8) )  
10 + ( 9 + ( 8 + sum(7) ) )  
...  
10 + 9 + 8 + 7 + 6 + 5 + 4 + 3 + 2 + 1 + sum(0)  
10 + 9 + 8 + 7 + 6 + 5 + 4 + 3 + 2 + 1 + 0
```

