**1)** Declara dos variables numéricas (con el valor que desees), muestra por consola la suma, resta, multiplicación, división y módulo (resto de la división).



**2)** Declara 2 variables numéricas (con el valor que desees), he indica cual es mayor de los dos. Si son iguales indicarlo también. Ves cambiando los valores para comprobar que funciona.



**3)** Declara un String que contenga tu nombre, después muestra un mensaje de bienvenida por consola. Por ejemplo: si introduzco **«Fernando»**, me aparezca **«Bienvenido Fernando».**



**4)** Modifica la aplicación anterior, para que nos pida el nombre que queremos introducir (recuerda usar JOptionPane).



**5)** Haz una aplicación que calcule el área de un círculo(pi*R2). El radio se pedirá por teclado (recuerda pasar de String a double con **Double.parseDouble**). Usa la constante PI y el método pow de Math.

  
**6)** Lee un número por teclado e indica **si** es divisible entre 2 (resto = 0). Si no lo es, también debemos indicarlo.



**7)** Lee un número por teclado y muestra por consola, el carácter al que pertenece en la tabla ASCII. Por ejemplo: si introduzco un 97, me muestre una **a.**


**8)** Modifica el ejercicio anterior, para que en lugar de pedir un número, pida un carácter (char) y muestre su código en la tabla ASCII.



**9)** Lee un número por teclado que pida el precio de un producto (puede tener decimales) y calcule el precio final con IVA. El IVA sera una constante que sera del 21%.



  
**10)** Muestra los números del 1 al 100 (ambos incluidos). Usa un bucle while.



**11)** Haz el mismo ejercicio anterior con un bucle for.



**12)** Muestra los números del 1 al 100 (ambos incluidos) divisibles entre 2 y 3. Utiliza el bucle que desees.



**13)** Realiza una aplicación que nos pida un número de ventas a introducir, después nos pedirá tantas ventas por teclado como número de ventas se hayan indicado. Al final mostrara la suma de todas las ventas. Piensa que es lo que se repite y lo que no.



**14)** Realiza una aplicación que nos calcule una ecuación de segundo grado. Debes pedir las variables **a, b** y **c** por teclado y comprobar antes que el **discriminante** (operación en la raíz cuadrada). Para la raíz cuadrada usa el método **sqlrt** de **Math.** Te recomiendo que uses mensajes de traza.



**15)** Lee un número por teclado y comprueba que este numero es mayor o igual que cero, si no lo es lo volverá a pedir (do while), después muestra ese número por consola.


---

### Ejercicio 3.1 – Número positivo o negativo

Pide un número entero y muestra:

- “El número es positivo”
    
- “El número es negativo”
    
- “El número es cero”
    

---

### Ejercicio 3.2 – Mayor de edad

Pide la edad por teclado:

- Si es mayor o igual a 18 → “Eres mayor de edad”
    
- Si no → “Eres menor de edad”
    

---

### Ejercicio 3.3 – Nota de un examen

Pide una nota (0–10) y muestra:

- Suspenso (<5)
    
- Aprobado (5–6)
    
- Notable (7–8)
    
- Sobresaliente (9–10)

### Ejercicio 3.4 Contar digitos
Contar cuantos digitos tiene un numero pasado por teclado:
Introduces : 4999
Digitos: 4




---


### Ejercicio 4.1 – Mes

Pide un número del 1 al 12 y muestra:

- 1 → Enero
    
- 2 → Febrero
    
- …
    
- 12 → Diciembre
    

Si no es válido:

`Mes incorrecto` 

Y que vuelva a pedir un mes correcto.

---

### Ejercicio 4.2 – Menú simple

Muestra un menú:

`1. Sumar 2. Restar 3. Multiplicar 4. Dividir`

Pide una opción y dos números, y ejecuta la operación usando `switch`.

---


### Ejercicio 5.1 – Contador

Muestra los números del **1 al 10** usando `while`.

---

### Ejercicio 5.2 – Suma acumulada

Pide números por teclado y súmalos **hasta que el usuario introduzca 0**.  
Al final muestra la suma total.

---


### Ejercicio 6.1 – Tabla de multiplicar

Pide un número y muestra su tabla del 1 al 10.

Ejemplo:

5 x 1 = 5 
5 x 2 = 10 ...`

---

### Ejercicio 6.2 – Números pares

Muestra todos los números pares entre 1 y 50.

---

### Ejercicio 7.1 – Potencia

Pide dos números:

- base
    
- exponente
    

Muestra el resultado usando `Math.pow`.

---

### Ejercicio 7.2 – Número aleatorio

Genera un número aleatorio entre **1 y 10** y muéstralo.

Pista:

`(int)(Math.random() * 10) + 1`

---

### Ejercicio 8.1 – Adivina el número

- El programa genera un número aleatorio entre 1 y 10
    
- El usuario intenta adivinarlo
    
- Mientras no acierte, sigue pidiendo números
    
- Al acertar muestra:
    

`¡Correcto!`

### Ejercicio 9 - Menu con funciones calculadora
	Genera un menu calculadora que pida números
ESCOJA UNA OPCION VALIDA: 
1. Suma
		Pide dos numeros
		Muestra resultado
2. Resta
3. Multiiplica
4. Divide -- > No se puede dividir entre 0
5. Cierra
Cualquier otra, sale "Opcion equivocada", el menú siempre se genera hasta que se cierra



### Ejercicio 9.1 - Menu con funciones areas 
	Genera un menu que calcule areas
ESCOJA UNA OPCION VALIDA: 
1. Cuadrado
		a = l * l
2. Rectangulo
		a = b * a
3. Circulo
		a = pi * r²
4. Cierra

Cualquier otra, sale "Opcion equivocada", el menú siempre se genera hasta que se cierra.
 PI es constante, solo se piden los datos al entrar en funcion.


### Ejercicio 10 - Calcular factorial
<<<<<<< ours
Calcula el factorial de un numero pedido por consola.
Ejemplo: 6!
6 * 5 * 4 * 3 * 2 * 1

Recuerda que si llegas a 0 devuelve 0 en total.

### Declarar array
Declaras un array de un numero pedido en pantalla y lo rellenas de numeros aleatorios del 1 al 50 y los muestras por pantalla.
	Ej: de cuanto quieres que sea el array? 7
		array[7]
array{4,5,3,6};

4,48,34,65
### Array y media

Rellenar array (10 dimension) con números introducidos por teclado y calcular la media. 
Mostrar cuántos están por encima.

Ej: nums = [4, 5, 6, 4, 7]
	media = 5
	 por encima de 5 = 6, 7

### Contar positivos, negativos y ceros

Desde el ejercicio anterior, clasificar si es positivo, negativo o ceros...
Ej: nums = [-4, 3 ,4, 6,7, 0]
positivos = ...
negativos = ...
ceros = ...

### Mostrar el mayor y el menor del array
Desde el ejercicio anterior, mostrar el mayor y el menor.





### Operaciones con array

Permitir buscar, modificar o sumar elementos del array.

### Matriz bidimensional

Crear y mostrar matriz en formato tabla.

### Matriz 5x4 con número mayor

Rellenar matriz con números aleatorios y encontrar el mayor indicando posición.
||||||| ancestor
=======
Calcula el factorial de un número introducido por consola

	
	
	```java
	public class Main {
	  static int factorial(int n) {
	    if (n > 1) {
	      return n * factorial(n - 1);
	    } else {
	      return 1;
	    }
	  }
	
	  public static void main(String[] args) {
	    System.out.println("Factorial of 5 is " + factorial(5));
	  }
	}
	```


### Ejercicio ..
>>>>>>> theirs
