# Tema 6: Estructuras de almacenamiento y cadenas de caracteres (String)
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

### Acceso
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


### Modificación
