# Ver 1

Se crea dashboard 

![image](https://github.com/user-attachments/assets/f281381e-a276-4142-993e-67fe1411ebe5)

## Medidas DAX


<pre>
  <code>
ContarRegistros = 
 // Cuenta el numero de fila de la columna citada, con el poposito de totalizar el numero de planes de acción registrados
 COUNTA('Hallazgo&Planes_de_Acción'[Id])
  </code>
</pre>

<pre>
  <code>
# de Semana = 
// Medida para calcular el número de semana basado en una columna de fecha
    // La función WEEKNUM toma una columna de fecha y devuelve el número de semana del año.
    // 'Hallazgo&Planes_de_Acción'[Fecha_registro] es la columna que contiene las fechas.
    // WEEKNUM devuelve un número entre 1 y 53, dependiendo de la semana en la que caiga la fecha.
    WEEKNUM('Hallazgo&Planes_de_Acción'[Fecha_registro])
 </code>
</pre>

<pre>
  <code>
Descripcion_Pregunta_F2 = 
// Medida para verificar si una columna tiene valores vacíos y asignar un valor por defecto
    // La función IF evalúa una condición. Si es verdadera, devuelve un valor; si es falsa, devuelve otro.
    IF(
        // Condición: verifica si el valor de la columna 'Descripcion_Pregunta' es igual a una cadena vacía ("").
        'Hallazgo&Planes_de_Acción'[Descripcion_Pregunta] = "", 
        
        // Si la condición es verdadera (la columna está vacía), devuelve "Otro" como valor por defecto.
        "Otro", 
        
        // Si la condición es falsa (la columna no está vacía), devuelve el valor original de la columna 'Descripcion_Pregunta'.
        'Hallazgo&Planes_de_Acción'[Descripcion_Pregunta]
    )
 </code>
</pre>