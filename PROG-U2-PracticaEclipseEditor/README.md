# 🧠 Tarea final: Configuración del Editor de Eclipse

## Descripción general
En esta práctica se han configurado y probado diferentes preferencias del editor Java de Eclipse, con el objetivo de mejorar la productividad y la legibilidad del código. A continuación, se resumen los cambios realizados en cada apartado.

---

### 1. Opciones generales – Matching Bracket
Se activó la opción **“Matching Bracket”**, que resalta la llave o paréntesis correspondiente cuando el cursor se sitúa sobre uno de ellos.  
🔹 *Utilidad:* facilita la lectura del código, especialmente en estructuras anidadas, evitando errores de cierre de llaves o paréntesis.

---

### 2. Save Actions
Se activaron las opciones:
- **Format source code:** reformatea el código automáticamente según las reglas de estilo configuradas.  
- **Organize imports:** ordena e importa automáticamente las clases necesarias, eliminando las no utilizadas.  

🔹 *Resultado:* al guardar con `Ctrl + S`, Eclipse corrige la indentación, espacios y organización del código, manteniéndolo limpio y coherente.

---

### 3. Content Assist
Se modificó el parámetro **“Auto activation delay (ms)”** a `1000`, de modo que el autocompletado se muestra un segundo después de escribir.  
Después se probó con `0` para observar la activación instantánea.  

🔹 *Función:* **Content Assist** muestra sugerencias de métodos, variables y clases según el contexto.  
🔹 *Ventaja:* acelera la escritura, reduce errores y mejora la productividad, especialmente en proyectos grandes.

---

### 4. Syntax Coloring
Se cambiaron los colores de los comentarios y palabras clave desde las preferencias de **Syntax Coloring**, aunque sin aplicar los cambios.  

🔹 *Importancia:* un buen contraste visual entre los distintos elementos del código (comentarios, variables, palabras clave, literales, etc.) mejora la lectura, facilita la comprensión y reduce la fatiga visual durante sesiones de trabajo prolongadas.

---

### 5. Mark Occurrences
Se desactivó la opción **“Mark Occurrences”** para probar la búsqueda manual de referencias con `Ctrl + Shift + U`.  

🔹 *Diferencias:*  
- **Mark Occurrences:** resalta automáticamente todas las apariciones de una variable o método cuando se selecciona.  
- **Search References:** realiza una búsqueda más completa y muestra los resultados en la vista *Search*, útil para explorar todo el proyecto.

---

### 6. Typing
Se activaron las opciones de **Auto close** para paréntesis, comillas y llaves.  

🔹 *Ventaja:* al escribir estructuras como `if ( ) { }`, Eclipse completa automáticamente los símbolos, reduciendo errores de sintaxis y mejorando la velocidad de escritura.

---

### 7. Templates
Se localizó y usó la plantilla **sysout**, que permite insertar rápidamente `System.out.println();` mediante `Ctrl + Espacio`.  

🔹 *Definición:* las **plantillas** son fragmentos de código predefinidos que se insertan mediante atajos, ahorrando tiempo y evitando repeticiones.  
🔹 *Ruta de gestión:* `Window → Preferences → Java → Editor → Templates`.

---

## 💡 Conclusión personal
De todas las funciones configuradas, la que considero **más útil** es **“Save Actions”**, ya que automatiza el formateo del código y la organización de importaciones cada vez que se guarda un archivo.  
Esto garantiza un estilo de código uniforme, mejora la legibilidad y ahorra tiempo, especialmente en proyectos colaborativos o con gran cantidad de clases.
