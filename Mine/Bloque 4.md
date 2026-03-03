# Estructuras de almacenamiento 
## Concepto
1. **Array (Vectores y Matrices)**: Guardar múltiples datos bajo la misma variable. 
2. **Clase `String`**: Variable fundamental para trabajar con texto.

## Array Unidimensionales
Un array es una estructura de datos que nos permiten almacenar un conjunto de elementos del mismo tipo en posiciones de memoria contiguas. 

```java
// 1. Declaración (Le decimos a Java que 'notas' será un array de enteros) 
int[] notas; 

// 2. Inicialización (Reservamos 5 espacios en memoria para 5 enteros, tamaño que no se puede cambiar después). 
notas = new int[5]; 
```

```java
// O todo en una línea (lo más común) 
double[] precios = new double[10]; // Un array para 10 precios Java, que aún no han sido asignados
```

### Inicialización con valores
También te pueden iniciar los valores directamente en la declaración.
```java
int[] myNum = {10, 20, 30, 40};

String[] diasSemana = {"Lunes", "Martes", "Miércoles", "Jueves", "Viernes"};
```

### Acceso y modificación
Para acceder a un elemento del array desde Java se puede hacer de dos formas.
Java numera los elementos del array usando índices, que se escriben entre corchetes.

>[!tip] IMPORTANTE
>Java indexa desde el 0. 
>{0,1,2,3...}

Por ejemplo para acceder a Martes en el array de tipo String, pondríamos 1 ya que Lunes sería 0.

```java
System.out.println(diasSemana[1]);
// Salida: Martes
```
Para poder saber el tamaño de un array, se usa, `.length` que nos devolvería el tamaño total del array. Lo cual puede ser muy útil para poder acceder al último elemento del array. (Por ahora, hay formas más avanzadas).

### Arrays y Métodos
 * Paso por Valor (tipos primitivos): Si pasas un int, double, etc., a un método, Java pasa una copia. El método no puede cambiar la variable original. 
 * Paso por Referencia (Arrays): Si pasas un array a un método, Java pasa la referencia (la dirección de memoria) de ese array. El método SÍ puede modificar el contenido del array original.

### Recorriendo un array (for)
La forma más común y eficiente de "visitar" cada elemento de un array es usando un bucle for. Combinamos el bucle con la propiedad .length para que se repita la cantidad exacta de veces (tantas como elementos tenga el array).
```java
for (int i = 0; i < notas.length; i++) { 
	System.out.print(notas[i]); 
}
```
### Recorriendo un array (Bucle for-each)
Existe una variante más moderna y legible del bucle for, conocida como for-each (o "bucle mejorado"). Esta estructura está diseñada específicamente para recorrer todos los elementos de un array, desde el primero hasta el último, sin necesidad de manejar contadores ni índices manualmente.

```java
double[] notas = {4.5, 8.0, 6.5, 9.0}; 
for (double nota : notas) { 
	//La variable 'nota' va tomando el valor de cada posición 
	System.out.print(nota + " "); } 
```

### ¿Cuándo usar un bucle u otro?
Usa el for normal (con índice i) cuando: 
* Necesitas saber la posición del elemento (por ejemplo, para decir "La nota del alumno 1 es..."). 
*  Necesitas modificar el contenido del array (ej: notas[i] = 5;). 
*  No quieres recorrer el array completo (por ejemplo, solo la mitad inversa). Usa el for-each cuando: 
* Solo quieres leer todos los datos uno por uno. ● Quieres un código más limpio y evitar errores de "índice fuera de límites". 


¡Ojo! En un bucle for-each, la variable temporal (ej. nota) es una copia del valor. Si modificas nota dentro del bucle, NO se modifica el array original. Para modificar el array, necesitas obligatoriamente el índice (i) del bucle for clásico.

## Arrays bidimensionales
El array de arrays. Se suele comparar a una vista de cuadrícula.


### Declaración e Inicialización
```java
// Declaración 
int[][] tablero; 
// Inicialización (3 filas, 4 columnas) 
tablero = new int[3][4]; 
// Acceso (fila 1, columna 2) (Recuerda: índice 0) 
tablero[1][2] = 100; 
// Inicialización estática 
	int[][] matriz = { 
						{1, 2, 3}, // Fila 0 
						{4, 5, 6}, // Fila 1 
						{7, 8, 9}  // Fila 2 
	};
```

### Recorriendo bidimensionales

```java
public class EjemploMatriz { 
	public static void main(String[] args) { 
		int[][] matriz = { {1, 2, 3}, {4, 5, 6} }; 
		
		for (int i = 0; i < matriz.length; i++) { 
			for (int j = 0; j < matriz[i].length; j++) { 
				System.out.print("Posición [" + i + "][" + j + "] = " + matriz[i][j] "\t"); 
		} 
		System.out.println(); 
		} 
	} 
}
```


### Más de dos dimensiones
Es posible tener arrays de más de dos y tres dimensiones.

```java
// Declaración 
int[][][] tablero; 
// Inicialización (3 filas, 4 columnas) 
tablero = new int[3][3][3]; 
// Acceso (fila 1, columna 2) (Recuerda: índice 0) 
tablero[1][2][0] = 100; 
```



# String: Cadena de caracteres
Los strings son usados para guradar texto.

Una variable String contiene una serie de caracteres que están entre comillas. No es un tipo primitivo de java, es un objeto por lo que es como si fuese un array de caracteres, pero con otras funcionalidades. 

* `String.length()`: da el tamaño de un texto.
* `String.toUpperCase()`: a mayusculas.
* `String.toLowerCase()`: a minisculas.
* `String.indexOf()`: devuelve el índide de la primera posición.
* `String.equals()`: compara si es idéntico o no. 
* `String.equalsIgnoreCase()`: compara si es idéntico o no, ignorando las máyusculas.  
* `String.trim()`: elimina espacios al principio y al final de un string.
* `String.substring()`: `devuelve` la subcadena desde inicio hasta fin -1.

### Concatenación de texto
```java
String name = "María";
int age = 26;
System.out.println("My name is " + name + " and I am " + age + " years old.");
```

```java
String firstName = "María ";
String lastName = "D";
System.out.println(firstName.concat(lastName));
```

```java
String a = "Java ";
String b = "is ";
String c = "fun!";
String result = a.concat(b).concat(c);
System.out.println(result);
```

### Secuencias de escape
|Escape character|Result|Description|
|---|---|---|
|\'|'|Single quote|
|\"|"|Double quote|
|\\|\|Backslash|

| Code | Result          |
| ---- | --------------- |
| \n   | New Line        |
| \t   | Tab             |
| \b   | Backspace       |
| \r   | Carriage Return |

