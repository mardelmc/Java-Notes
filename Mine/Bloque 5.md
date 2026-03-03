# Introducción a la Orientación a Objetos

Programación orientada a objetos (POO) consiste en programar creando objetos que contengan métodos y datos de forma compartimentada. Al contrario que la programación hasta ahora, que era una lista de instrucciones que seguir.

>[!tip] Por ejemplo:
>* Un coche 
>* Una persona 
>* Una cuenta bancaria 
>* Un alumno 

>[!tip] Cada uno tendrá:
> * Características (DATOS)
> * Acciones (MÉTODOS)

### Conceptos
* Clase (El Molde): Es una plantilla o modelo abstracto que define las características (atributos) y comportamientos (métodos) comunes a un grupo de elementos. No ocupa memoria hasta que se usa para crear un objeto.
```java
class Coche {  
	String color;  
	int velocidad;  
  
	void acelerar() {  
		velocidad += 10;  
	}  
}
```

* Objeto  (La Instancia): Es un elemento concreto creado a partir de una clase. Tiene identidad (dirección de memoria), estado (valor de sus atributos) y comportamiento.
```java
public class Main {  
	public static void main(String[] args) {  
	  
		Coche miCoche = new Coche();  
		  
		miCoche.color = "Rojo";  
		miCoche.velocidad = 50;  
		  
		System.out.println("Color: " + miCoche.color);  
		System.out.println("Velocidad: " + miCoche.velocidad);  
	}  
}
```
### Componentes de una Clase
* Atributos  (Datos): Son las variables definidas dentro de la clase que guardan el estado del objeto (ej. color, velocidad).
* Métodos (Comportamiento): Son las funciones definidas dentro de la clase que indican qué puede hacer el objeto (ej. acelerar(), frenar()).

### Principios básicos
* Abstracción: Nos centramos en las características esenciales de un objeto, ignorando los detalles innecesarios.

> [!tip] 
> Para usar un coche no necesitas saber cómo funciona el motor internamente. Solo necesitas saber:
>  * acelerar()
>  * frenar()

* Encapsulamiento: Ocultamos los datos internos del objeto (mediante private) y solo exponemos lo necesario para interactuar con él (caja negra).

### Instanciación y Referencias
Para crear un objeto (una instancia) de una clase, usamos la palabra clave new. Debemos siempre indicar un nombre para la referencia (como un nombre de variable, para objeto).

```java
public class Main {
  int x = 5;

  public static void main(String[] args) {
    Main myObj = new Main();
    System.out.println(myObj.x);
  }
}
```

### Recolector de Basura (Garbage Collector)
En Java no eliminamos objetos manualmente. Cuando un objeto se queda sin ninguna referencia que apunte a él (por ejemplo, asignando null a su variable), el Garbage Collector de Java libera esa memoria automáticamente.
Ventaja:
- Evita errores de memoria
- Hace Java más seguro

## Creación de Clases
Todas las clases en Java siguen una **estructura común**.  
Entender esta estructura es fundamental para trabajar correctamente con POO.

### 0. Creación de clase, archivo `.java`
En Java:
- Cada clase pública debe estar en un fichero propio.
- El nombre del archivo debe ser EXACTAMENTE igual al nombre de la clase.
- Se usa la palabra clave `public class`.

Ejemplo:

Archivo → `Persona.java`

```java
public class Persona {

}
```

>[!tip] Recuerda
>Si el archivo se llama `Persona.java`, la clase debe llamarse `Persona`.


### 1. Atributos
Los atributos son las variables que guardan la información del objeto.

Por convenio en Java:
- Se declaran como `private`
- Se colocan al principio de la clase

Ejemplo
```java
public class Persona {  
    private String nombre;  
    private int edad;  
}
```

Cada objeto `Persona` tendrá:
- Su propio nombre
- Su propia edad

### 2. Constructores
Un constructor es un método especial que:

- Se ejecuta automáticamente al hacer `new`.
- Sirve para inicializar el objeto.
- Se llama igual que la clase.
- No tiene tipo de retorno (ni siquiera `void`).
- Se llaman igual que la clase. 
- No devuelven ningún tipo de dato (ni siquiera void). 
- Debe ser público para poder ejecutarlo (con new) desde fuera.

```java
public class Persona {  	  
	private String nombre;  
	private int edad;  
	  
	public Persona(String nombre, int edad) {  
		this.nombre = nombre;  
		this.edad = edad;  
	}  
}
```

`this` hace referencia al objeto actual. Sirve para diferenciar: `this.nombre = nombre;`
- `this.nombre` → atributo
- `nombre` → parámetro del constructor

```java
public class Main {  
	public static void main(String[] args) {  
		Persona p1 = new Persona("María", 25);  
		System.out.println("Persona creada correctamente");  
	}  
}
```

Se pueden tener dos constructores, uno vacío y otro con datos. A esto se llamaba sobrecarga y nos permite crear objetos con datos y sin datos.
```java
public Persona() {  
}  
	public Persona(String nombre, int edad) {  
	this.nombre = nombre;  
	this.edad = edad;  
}
```

### 3. Getters y Setters
Como los atributos son `private`, no podemos acceder directamente desde fuera:
```java
p1.nombre = "Pedro";  
```

>[!error] 
> Esto nunca se debe hacer. 
> Para repetar el principio del Encapsulamiento, se crean métodos públicos.

#### Getter
Devuelve el valor del atributo.

```java
public String getNombre() {  
    return this.nombre;  
}
```

#### Setter
Modifica el valor y permite validar datos.
```java
public void setEdad(int edad) {  
    if (edad >= 0) {  
        this.edad = edad;  
    }  
}
```

```java
//Get
public String getNombre(){ 
	return this.nombre; 
} 
//Set 
public void setEdad(int edad){ 
	this.edad = edad; 
}
```

### 4. toString
Si imprimimos un objeto directamente:
```java
System.out.println(p1);
```

Java muestra algo como:
`Persona@6d06d69c`

Eso es la dirección de memoria.
 Si queremos que imprima una frase con sus atributos, debemos crear el método toString():


Ejemplo

```java
@Override  
public String toString() {  
    return "Persona con nombre " + this.nombre + " y edad " + this.edad;  
}
```

### 5. Métodos extra
Las clases tendrán además sus métodos especiales, dependiendo de lo que haga cada clase. Son métodos con comportamiento especial, que se crearán en cada caso de forma distinta según corresponda, tal y como se vió en un bloque anterior.
```java
public boolean esMayorEdad(){ 
	if(this.edad >= 18){ 
		return true; 
	} else { 
		return false; 
	} 
} 
```


Para resumir

| Parte         | Para qué sirve        |
| ------------- | --------------------- |
| Clase         | Define el molde       |
| Atributos     | Guardan datos         |
| Constructor   | Inicializa el objeto  |
| Getters       | Devuelven valores     |
| Setters       | Modifican valores     |
| toString      | Personaliza impresión |
| Métodos extra | Comportamiento propio |


--- TODO
Relaciones entre clases (composición)
Ampliación: clases especiales.
1. Miembros Estáticos
2. Enumerados