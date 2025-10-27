# Guía de Conceptos para Ejercicios de JavaScript

## Introducción
Esta guía cubre todos los conceptos necesarios para resolver los ejercicios de las Unidades 1 y 2. Está organizada por temas para facilitar el estudio.

---

## 1. Fundamentos de JavaScript

### 1.1 Variables y Tipos de Datos
```javascript
// Declaración de variables
let nombre = "Juan";        // String
const edad = 25;            // Number
let esEstudiante = true;    // Boolean

// Conversión de tipos
let numero = Number("42");  // String a Number
let texto = String(42);     // Number a String
```

### 1.2 Operadores
- **Aritméticos**: `+`, `-`, `*`, `/`, `%` (módulo)
- **Comparación**: `==`, `===`, `!=`, `!==`, `>`, `<`, `>=`, `<=`
- **Lógicos**: `&&` (AND), `||` (OR), `!` (NOT)

---

## 2. Estructuras de Control

### 2.1 Condicionales (if-else)
```javascript
if (nota >= 9) {
    console.log("Sobresaliente");
} else if (nota >= 7) {
    console.log("Notable");
} else if (nota == 6) {
    console.log("Bien");
} else {
    console.log("Suspenso");
}
```

### 2.2 Switch
```javascript
switch(talla) {
    case "XXL":
    case "XL":
    case "L":
        console.log("Grande");
        break;
    case "M":
        console.log("Mediana");
        break;
    default:
        console.log("Pequeña");
}
```

### 2.3 Bucles
```javascript
// Bucle for
for (let i = 0; i < 10; i++) {
    console.log(i);
}

// Bucle while
let contador = 0;
while (contador < 5) {
    console.log(contador);
    contador++;
}
```

---

## 3. Funciones Matemáticas (Math)

### 3.1 Funciones Principales
```javascript
Math.random()           // Número aleatorio entre 0 y 1
Math.floor(4.7)         // Redondea hacia abajo: 4
Math.ceil(4.2)          // Redondea hacia arriba: 5
Math.round(4.5)         // Redondea al más cercano: 5
Math.abs(-5)            // Valor absoluto: 5
Math.pow(2, 3)          // Potencia: 8
```

### 3.2 Generar Números Aleatorios
```javascript
// Número aleatorio entre 1 y 6 (dado)
let dado = Math.floor(Math.random() * 6) + 1;

// Número aleatorio entre min y max
function aleatorio(min, max) {
    return Math.floor(Math.random() * (max - min + 1)) + min;
}
```

---

## 4. Manipulación de Strings

### 4.1 Métodos Principales
```javascript
let texto = "Hola Mundo";

texto.length                    // Longitud: 10
texto.toUpperCase()             // "HOLA MUNDO"
texto.toLowerCase()             // "hola mundo"
texto.substring(0, 4)           // "Hola"
texto.split(" ")                // ["Hola", "Mundo"]
texto.includes("Mundo")         // true
texto.indexOf("Mundo")          // 5
texto.replace("Mundo", "Clase") // "Hola Clase"
texto.trim()                    // Elimina espacios al inicio/final
```

### 4.2 Contar Apariciones
```javascript
function contarPalabra(texto, palabra) {
    let regex = new RegExp(palabra, "gi"); // g=global, i=insensible
    let coincidencias = texto.match(regex);
    return coincidencias ? coincidencias.length : 0;
}
```

### 4.3 Reemplazar Texto
```javascript
// Reemplazar todas las apariciones
let nuevoTexto = texto.replace(/alumno|alumna/gi, "Pedro");
```

---

## 5. Fechas (Date)

### 5.1 Crear y Manipular Fechas
```javascript
// Crear fecha actual
let hoy = new Date();

// Crear fecha específica
let fecha = new Date("2025-12-25");
let fecha2 = new Date(2025, 11, 25); // Mes: 0-11

// Obtener componentes
fecha.getFullYear()    // Año
fecha.getMonth()       // Mes (0-11)
fecha.getDate()        // Día del mes
fecha.getDay()         // Día de la semana (0-6)
```

### 5.2 Calcular Diferencia entre Fechas
```javascript
function diferenciaDias(fecha1, fecha2) {
    let diferencia = Math.abs(fecha2 - fecha1); // Milisegundos
    let dias = Math.floor(diferencia / (1000 * 60 * 60 * 24));
    return dias;
}

// Días hasta Reyes (6 de enero)
let hoy = new Date();
let reyes = new Date(hoy.getFullYear(), 0, 6);
if (reyes < hoy) {
    reyes.setFullYear(hoy.getFullYear() + 1);
}
let diasHastaReyes = diferenciaDias(hoy, reyes);
```

---

## 6. DOM (Document Object Model)

### 6.1 Seleccionar Elementos
```javascript
// Por ID
let elemento = document.getElementById("miId");

// Por clase
let elementos = document.getElementsByClassName("miClase");

// Por etiqueta
let parrafos = document.getElementsByTagName("p");

// Query selector (más moderno)
let elemento = document.querySelector("#miId");
let elementos = document.querySelectorAll(".miClase");
```

### 6.2 Crear y Modificar Elementos
```javascript
// Crear elemento
let nuevoDiv = document.createElement("div");
nuevoDiv.textContent = "Hola";
nuevoDiv.innerHTML = "<strong>Hola</strong>";

// Añadir al DOM
document.body.appendChild(nuevoDiv);

// Modificar estilos
elemento.style.color = "red";
elemento.style.fontSize = "20px";
```

### 6.3 Contar Enlaces
```javascript
// Todos los enlaces
let enlaces = document.getElementsByTagName("a");
let totalEnlaces = enlaces.length;

// Enlaces que van a una URL específica
let contador = 0;
for (let enlace of enlaces) {
    if (enlace.href.includes("http://prueba")) {
        contador++;
    }
}

// Enlaces en el tercer párrafo
let parrafos = document.getElementsByTagName("p");
let enlacesTercerParrafo = parrafos[2].getElementsByTagName("a").length;
```

---

## 7. Eventos

### 7.1 Eventos Comunes
```javascript
// Click en botón
boton.addEventListener("click", function() {
    console.log("Botón clickeado");
});

// Cambio en input
input.addEventListener("change", function() {
    console.log(this.value);
});

// Envío de formulario
formulario.addEventListener("submit", function(e) {
    e.preventDefault(); // Evita el envío por defecto
});
```

---

## 8. Ventanas (Window)

### 8.1 Abrir y Cerrar Ventanas
```javascript
// Abrir nueva ventana
let ventana = window.open("", "", "width=400,height=300");
ventana.document.write("<h1>Hola</h1>");

// Cerrar ventana
ventana.close();

// Detectar cierre de ventana
ventana.onbeforeunload = function() {
    console.log("Ventana cerrándose");
};

// Tamaño de ventana
let ancho = window.innerWidth;
let alto = window.innerHeight;
```

---

## 9. Temporizadores

### 9.1 setTimeout y setInterval
```javascript
// Ejecutar una vez después de X milisegundos
setTimeout(function() {
    console.log("Pasaron 3 segundos");
}, 3000);

// Ejecutar repetidamente cada X milisegundos
let intervalo = setInterval(function() {
    console.log("Cada segundo");
}, 1000);

// Detener intervalo
clearInterval(intervalo);

// Ejemplo: Simular dados durante 5 segundos
let tiempo = 0;
let intervalo = setInterval(function() {
    let dado1 = Math.floor(Math.random() * 6) + 1;
    let dado2 = Math.floor(Math.random() * 6) + 1;
    document.getElementById("dado1").textContent = dado1;
    document.getElementById("dado2").textContent = dado2;
    
    tiempo += 100;
    if (tiempo >= 5000) {
        clearInterval(intervalo);
    }
}, 100);
```

---

## 10. Validación de Datos

### 10.1 Verificar Entrada del Usuario
```javascript
// Verificar si es número
function esNumero(valor) {
    return !isNaN(valor) && valor !== "" && valor !== null;
}

// Verificar rango
function validarNota(nota) {
    if (!esNumero(nota)) {
        return "Error: Debe introducir un número";
    }
    if (nota < 0 || nota > 10) {
        return "Error: La nota debe estar entre 0 y 10";
    }
    return "OK";
}

// Verificar fecha válida
function esFechaValida(fecha) {
    return fecha instanceof Date && !isNaN(fecha);
}
```

---

## 11. Arrays

### 11.1 Operaciones Básicas
```javascript
// Crear array
let numeros = [1, 2, 3, 4, 5];

// Acceder a elementos
let primero = numeros[0];
let ultimo = numeros[numeros.length - 1];

// Añadir elementos
numeros.push(6);        // Al final
numeros.unshift(0);     // Al principio

// Calcular media
function calcularMedia(array) {
    let suma = 0;
    for (let i = 0; i < array.length; i++) {
        suma += array[i];
    }
    return suma / array.length;
}
```

---

## 12. Conceptos Específicos por Ejercicio

### 12.1 Palíndromos
```javascript
function esPalindromo(texto) {
    // Limpiar texto: quitar espacios y convertir a minúsculas
    let limpio = texto.replace(/\s/g, "").toLowerCase();
    // Invertir texto
    let invertido = limpio.split("").reverse().join("");
    return limpio === invertido;
}
```

### 12.2 Factorial
```javascript
function factorial(n) {
    if (n === 0 || n === 1) return 1;
    let resultado = 1;
    for (let i = 2; i <= n; i++) {
        resultado *= i;
    }
    return resultado;
}
```

### 12.3 Par o Impar
```javascript
function esPar(numero) {
    return numero % 2 === 0;
}
```

### 12.4 Tablero de Ajedrez
```javascript
function crearTablero(ancho, alto) {
    let tablero = "";
    for (let fila = 0; fila < alto; fila++) {
        for (let col = 0; col < ancho; col++) {
            if ((fila + col) % 2 === 0) {
                tablero += " ";
            } else {
                tablero += "#";
            }
        }
        tablero += "\n";
    }
    return tablero;
}
```

---

## 13. Console.log()

### 13.1 Uso y Propósito
```javascript
// Mostrar mensajes en la consola del navegador
console.log("Hola Mundo");

// Mostrar variables
let nombre = "Ana";
console.log("Nombre:", nombre);

// Depurar código
console.log("Valor de x:", x); // Ver qué contiene x

// Acceder: F12 → Pestaña "Consola" en el navegador
```

---

## 14. Buenas Prácticas

### 14.1 Organización del Código
- Usar nombres descriptivos para variables y funciones
- Comentar el código cuando sea necesario
- Separar JavaScript en archivo externo (.js)
- Usar `const` para valores que no cambian, `let` para variables

### 14.2 Gestión de Errores
```javascript
try {
    // Código que puede fallar
    let resultado = operacion();
} catch (error) {
    console.error("Error:", error);
    alert("Ha ocurrido un error");
}
```

---

## 15. HTML y CSS Básico

### 15.1 Estructura HTML
```html
<!DOCTYPE html>
<html>
<head>
    <link rel="stylesheet" href="estilos.css">
</head>
<body>
    <input type="text" id="miInput">
    <button onclick="miFuncion()">Click</button>
    <div id="resultado"></div>
    
    <script src="script.js"></script>
</body>
</html>
```

### 15.2 CSS Básico
```css
body {
    font-family: Arial, sans-serif;
    margin: 20px;
}

button {
    padding: 10px 20px;
    background-color: #4CAF50;
    color: white;
    border: none;
    cursor: pointer;
}

button:hover {
    background-color: #45a049;
}
```

---

## Consejos para el Examen

1. **Lee bien el enunciado**: Identifica qué te piden exactamente
2. **Gestiona errores**: Valida siempre las entradas del usuario
3. **Prueba tu código**: Usa console.log() para depurar
4. **Estructura clara**: Divide problemas complejos en funciones pequeñas
5. **Comenta tu código**: Explica las partes importantes
6. **Estilo visual**: Añade CSS básico para mejorar la presentación

¡Mucha suerte en tu examen! 🚀