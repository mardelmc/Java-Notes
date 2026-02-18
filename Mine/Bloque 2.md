# TEMA 3: OPERADORES, ESTRUCTURAS Y BUCLES

## Concepto
Las estructuras permiten modificar el flujo de ejecución del programa, es decir, cambiar como el programa funciona. 

## Operadores
### Aritméticos
Son los [[Bloque 1#Operadores matemáticos|Operadores Matemáticos]], se pueden llamar de distintas formas.

#### Objeto Math
De forma básica, este objeto es muy útil para hacer ciertas operaciones matemáticas. 

Algunos de los métodos más útiles son: 
* `Math.max(x,y):` encontrar el valor máximo.
* `Math.min(x,y):` encontrar el valor mínimo. 
* `Math.sqrt(x):` raíz cuadrada.
* `Math.pow(x, y)`: elevar a un número Y.
```java
Math.max(5, 10); // 5
Math.min(5, 10); // 10
Math.sqrt(64);   // 8
Math.pow(2, 8);  // 256.0
```

Para redondear:
* `Math.round(x)`
* `Math.ceil(x)`
* `Math.floor(x)`
```java
Math.round(4.6);  // 5
Math.ceil(4.1);   // 5.0
Math.floor(4.9);  // 4.0
```

Números aleatorios: existe una función para que nos de números aleatorios. Usualmente se usa de diferentes maneras para conseguir el número que queremos o entre que valores lo necesitamos. 
```java
// Generate a random double between 0.0 and 1.0  
double randomValue = Math.random();  
System.out.println("Random Value: " + randomValue);  
  
// Generate a random integer between 0 and 100  
int randomInt = (int)(Math.random() * 101);  
System.out.println("Random Integer (0-100): " + randomInt);  
  
// Generate a random number within a specific range (min to max)  
int min = 50;  
int max = 100;  
int randomInRange = min + (int)(Math.random() * ((max - min) + 1));  
System.out.println("Random number between " + min + " and " + max + ": " + randomInRange);
```

### Comparación
Se usan para comparar dos valores o variables. Esto es muy importante en la programación, porque ayuda a encontrar respuestas y hacer decisiones. Cuando haces una comparación puede devolver TRUE o FALSE.

| Operador | Nombre              | Ejemplo |
| -------- | ------------------- | ------- |
| ==       | Igual a             | x == y  |
| !=       | No igual            | x != y  |
| >        | Mayor que           | x > y   |
| <        | Menor que           | x < y   |
| >=       | Mayor que O igual a | x >= y  |
| <=       | Menor que O igual a | x <= y  |

```java
int x = 5;
int y = 3;
System.out.println(x > y); // devuelve true, porque 5 es mayor que 3
```

### Lógicos
Como los de comparación devuelven valores TRUE o FALSE.
Son usados para calcular la lógica entre variables o valores, combinables en múltiples condiciones.

| Operador | Nombre      | Descripcion                                             | Ejemplo            |
| -------- | ----------- | ------------------------------------------------------- | ------------------ |
| &&       | Logical and | Returns true if both statements are true                | x < 5 &&  x < 10   |
| \|\|     | Logical or  | Returns true if one of the statements is true           | x < 5 \|\| x < 10  |
| !        | Logical not | Reverse the result, returns false if the result is true | !(x < 5 && x < 10) |
Un ejemplo más real de como se usa esto.
```java
boolean isLogged = true;
boolean isAdmin = false;

System.out.println("Usuario normal: " + (isLogged && !isAdmin));
System.out.println("Tiene acceso: " + (isLogged || isAdmin));
System.out.println("No está en linea: " + (!isLogged));
```

Devuelve:
```
Usuario normal: true   
Tiene acceso: true   
No está en línea: false
```

Tenemos el boolean isLogged (está en línea) y isAdmin (es admin). 
Un usuario normal comprueba si está en línea Y SI NO es admin **(isLogged && !isAdmin)**.
Tiene acceso si está en línea O es administrador  **(isLogged || isAdmin)).**
No está en línea si NO está en logueado.

## Estructuras de condición
Las estructuras de condición da control del flujo del programa, decidiendo que parte del código ejecuta y cual no.

>[!Example] Por ejemplo
>"Si llueve me llevo un paraguas, si no, no lo llevo".
### Condicional simple: if
Comprobar la condición para realizar la acción.

```java
boolean estaLloviendo = true;

if (estaLloviendo) {
  System.out.println("LLeva paraguas");
}
```

### Condicional doble: if - else
Comprobar la condición para realizar la acción y si no se cumple, hace otra acción.

```java
boolean estaLloviendo = true;

if (estaLloviendo) {
  System.out.println("LLeva paraguas");
} else {
  System.out.println("No lleves paraguas");
}
```

![[Diagrama sin título.drawio.png]]

### Condicional múltiple: if - else if - else
Comprueba una opción, si no se cumple comprueba otra opción, y si ninguna se cumple se hace otra acción.
```java
boolean estaLloviendo = true;
boolean estaNevando = false;

if (estaLloviendo) {
  System.out.println("LLeva paraguas que llueve");
} else if (estaNevando) {
  System.out.println("Lleva paraguas que nieva");
} else {
  System.out.println("No lleves paraguas");
}
```

![[Diagrama sin título.drawio (1).png]]

### Operador múltiple: switch
Permite evaluar diferentes casos. 

```java
int dia = 4;
switch (dia) {
  case 1:
    System.out.println("Lunes");
    break;
  case 2:
    System.out.println("Martes");
    break;
  case 3:
    System.out.println("Miércoles");
    break;
  case 4:
    System.out.println("Jueves");
    break;
  case 5:
    System.out.println("Viernes");
    break;
  case 6:
    System.out.println("Sábado");
    break;
  case 7:
    System.out.println("Domingo");
    break;
}
// Sale "Jueves" que es el 4
```

Hay también un caso por defecto, que sería como el "else" pero en el switch se llama "default" (por defecto). 

```java
int day = 9;
switch (day) {
  case 6:
    System.out.println("Sábado");
    break;
  case 7:
    System.out.println("Domingo");
    break;
  default:
    System.out.println("No es un día de la semana");
}
// Sale "No es un día de la semana" porque es 9 y no existe
```

![[Diagrama sin título.drawio (2).png]]
### Operador ternario
Es una forma muy usada y compacta de hacer un if-else, se usa para hacer evaluaciones sencillas. 

Esta seria la forma normal:
```java
int time = 20;
if (time < 14) {
  System.out.println("Buenos días!");
} else {
  System.out.println("Buenas tardes!");
}

boolean llueve = true;
if (llueve) {
  System.out.println("llueve!");
} else {
  System.out.println("no llueve!");
}
```

Esta seria la forma compacta: 
```java
int time = 20;
String result = (time < 14) ? "Buenos días!" : "Buenas tardes!";
System.out.println(result);

boolean llueve = true;

Sytem.out.println((llueve) ? 'lleva paraguas' : 'no lleves paraguas' );
```

## Estructuras iterativas: Bucles
### Bucle while
Es un bucle que se repite mientras se cumpla una condición. 

```java
int i = 0;
while (i < 5) {
  System.out.println(i);
  i++;
}
```

```
0
1
2
3
4
```

![[Diagrama sin título.drawio (3).png]]
### Bucle do-while
Es una variante del bucle while. Este bucle siempre ejecuta primero la instrucción, antes de que comprobar que la condición se cumple para que se pare.

```java
int i = 0;
do {
  System.out.println(i);
  i++;
} while (i < 5);
```

```
0
1
2
3
4
```

![[Diagrama sin título.drawio (4).png]]
### Bucle for
Este se usa cuando se sabe cuantas veces exactamente el número de veces que se tiene que repetir.

```java
for (int i = 0; i < 5; i++) {  
  System.out.println(i);
}
```

```
0
1
2
3
4
```

### Bucles anidados
Es posible meter un bucle dentro de un bucle, a esto se le llama anidar bucles y es muy útil para hacer algoritmos un poco más complejos.

```java
// Bucle externo
for (int i = 1; i <= 2; i++) {
  System.out.println("Externo: " + i); // Se ejecuta 2 veces
  
  // Bucle interno
  for (int j = 1; j <= 3; j++) {
    System.out.println(" Interno: " + j); // Se ejecuta 6 vecces (2 * 3)
  }
} 
```

```
Externo: 1  
 Interno: 1  
 Interno: 2  
 Interno: 3  
Externo: 2  
 Interno: 1  
 Interno: 2  
 Interno: 3
```


https://codegym.cc/es/groups/posts/es.665.bucles-anidados-de-java
https://masqueprogramar.wordpress.com/2017/02/02/piramide-de-asteriscos/

### Sentencias de salto
* `break`: interrumpe bucle o switch.
```java
for (int i = 0; i < 10; i++) {
  if (i == 4) {
    break;
  }
  System.out.println(i);
}
```

* `continue`: salta a la siguiente iteración del bucle.
```java
for (int i = 0; i < 10; i++) {
  if (i == 4) {
    continue;
  }
  System.out.println(i);
}
```

* `return`: devuelve un valor y finaliza un método (este lo veremos más adelante).
* `goto`: manda la ejecución del código a otra parte, pero su uso está ya obsoleto y desaconsejado. 

#### Equivalencias entre bucles 
Todos los bucles (while, do-while, for) son equivalentes en potencia. Es decir, un mismo problema podrá resolverse con diferentes bucles. Se recomienda elegirlos según el problema: 
* for → número de iteraciones conocido. 
* while → número de repeticiones indeterminado. 
* do-while → número de repeticiones indeterminado y debe ejecutarse al menos una vez.

