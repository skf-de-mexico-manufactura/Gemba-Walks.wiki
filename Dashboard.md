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

## Columna Calculada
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

<pre>
  <code>
Fecha Registró F2 = 

// Medida para truncar la parte de la hora en una columna de fecha y hora, conservando solo la fecha
    // La función TRUNC elimina la parte de la hora en un valor de fecha y hora, 
    // devolviendo solo la fecha sin la información de la hora.
    TRUNC('Hallazgo&Planes_de_Acción'[Fecha_registro])
 </code>
</pre>

<pre>
  <code>
Formato Condicional = 
// Medida para aplicar formato condicional basado en el valor de 'SPS Planes_de_Acción.Estatus'
    // La función SWITCH evalúa el valor de la columna 'SPS Planes_de_Acción.Estatus' y devuelve un color específico.
    // Si el valor coincide con uno de los casos especificados, se devuelve el color correspondiente.
    // Si no hay coincidencia, se puede devolver un valor por defecto, como blanco.
    SWITCH(
        'Hallazgo&Planes_de_Acción'[SPS Planes_de_Acción.Estatus],
        "Cerrado", "#77DD77",       // Color verde claro para el estatus "Cerrado"
        "Sin Seguimiento", "#FDFD96", // Color amarillo claro para el estatus "Sin Seguimiento"
        BLANK()                    // Valor por defecto si no hay coincidencia
    )
 </code>
</pre>


# ver 2


![image](https://github.com/user-attachments/assets/cc00a930-e168-4230-8546-f835e48b31cb)

![image](https://github.com/user-attachments/assets/32fb85b1-e953-4ba4-9d9d-d7d29ea8be2e)

## Medidas DAX

<pre>
  <code>
Acciones Cerradas = 
// V1
// Medida para contar el número de acciones que están en estado "Cerrado" en la tabla 'Hallazgo&Planes_de_Acción'
    // La función CALCULATE cambia el contexto de la medida aplicando los filtros especificados
    CALCULATE(
        // COUNTA cuenta el número de valores no vacíos en la columna 'Id' de la tabla 'Hallazgo&Planes_de_Acción'
        COUNTA('Hallazgo&Planes_de_Acción'[Id]), 
        
        // Condición que filtra solo las filas donde el valor de 'SPS Planes_de_Acción.Estatus' es "Cerrado"
        'Hallazgo&Planes_de_Acción'[SPS Planes_de_Acción.Estatus] = "Cerrado"
    )
</code>
</pre>

<pre>
  <code>
% de Cierre = 
// Ver 1
// Medida para calcular el porcentaje de acciones cerradas
    // La función DIVIDE se utiliza para realizar una división segura, evitando errores por división entre cero
    DIVIDE(
        // Primer argumento: Número de acciones cerradas, tomado de la medida 'Acciones Cerradas'
        'Medidas DAX'[Acciones Cerradas], 
        
        // Segundo argumento: Total de registros, tomado de la medida 'ContarRegistros'
        'Medidas DAX'[ContarRegistros]
    )
</code>
</pre>

## Columnas Calculadas

<pre>
  <code>
Estatus Acciones F2 = 
// Ver 1
// Cálculo del estatus de las acciones, considerando si están en atraso, cerradas, o si no tienen fecha de compromiso

    // Variable que guarda el valor del estatus actual de la acción
    VAR Estatus = 'Hallazgo&Planes_de_Acción'[SPS Planes_de_Acción.Estatus]

    // Variable que verifica si la fecha de compromiso está vacía (sin valor)
    VAR CompromisoVacio = ISBLANK('Hallazgo&Planes_de_Acción'[SPS Planes_de_Acción.Fecha de compromiso])

    // Variable que evalúa si la fecha actual es posterior a la fecha de compromiso
    // Si es posterior, marca la acción como "En Atrasó", de lo contrario, mantiene el estatus original
    VAR EnAtraso = IF(TODAY() > 'Hallazgo&Planes_de_Acción'[SPS Planes_de_Acción.Fecha de compromiso], "En Atrasó", Estatus)

    // Devuelve el estatus final basado en las condiciones
    RETURN
    // Si el estatus es "Cerrado", devuelve directamente el estatus "Cerrado"
    IF(Estatus = "Cerrado", Estatus, 

        // Si la fecha de compromiso está vacía, devuelve el estatus original
        IF(CompromisoVacio, Estatus, 
        
        // Si la acción está en atraso, devuelve "En Atrasó", de lo contrario, el estatus original
        EnAtraso)
    )
</code>
</pre>

<pre>
  <code>
# de Semana = 
// Ver 1
// Cálculo del número de semana basado en la fecha de realización

    // La función WEEKNUM devuelve el número de semana de una fecha específica
    // En este caso, está calculando el número de semana correspondiente a la columna 'Fecha de realización'
    WEEKNUM(Programacion[Fecha de realización])
</code>
</pre>


<pre>
  <code>
Semana&Equipo = 
    // Ver 1
    // Concatenación de la cadena "wk" (para indicar semana), el número de semana, y el nombre del equipo
    "wk" & 
    
    // La función WEEKNUM devuelve el número de semana de la fecha proporcionada en la columna 'Fecha de realización'
    WEEKNUM(Programacion[Fecha de realización]) & 
    
    // Se agrega un guion como separador entre el número de semana y el nombre del equipo
    "-" & 
    
    // Concatenación del nombre del equipo almacenado en la columna 'Equipo' de la tabla 'Programacion'
    Programacion[Equipo]
</code>
</pre>

<pre>
  <code>
% De Cumplimiento = 
// Ver 1
// Cálculo del porcentaje de cumplimiento para un equipo y una semana específicos

    // La función CALCULATE se utiliza para cambiar el contexto de cálculo, aplicando un filtro específico
    CALCULATE(
        // AVERAGE calcula el promedio de la columna 'Cumplimiento' de la tabla 'SPS Gemba_Walks_Lista_Preguntas_Pivot'
        AVERAGE('SPS Gemba_Walks_Lista_Preguntas_Pivot'[Cumplimiento]), 
        
        // La función FILTER aplica un filtro a la tabla 'SPS Gemba_Walks_Lista_Preguntas_Pivot'
        FILTER(
            'SPS Gemba_Walks_Lista_Preguntas_Pivot', 
            
            // El filtro compara el valor de la columna 'Semana&Equipo' con el valor correspondiente en la tabla 'Programacion'
            'SPS Gemba_Walks_Lista_Preguntas_Pivot'[Semana&Equipo] = 'Programacion'[Semana&Equipo]
        )
    )
</code>
</pre>


<pre>
  <code>
id_Pregunta&Equipo&Semana = 
// Ver 1
// Se crea una concatenacion para crear un id unico en funcion de las siguentes columnas
'SPS Gemba_Walks_Lista_Preguntas_Pivot'[Id_Pregunta]&"-"&
'SPS Gemba_Walks_Lista_Preguntas_Pivot'[Valor]&"-"&
'SPS Gemba_Walks_Lista_Preguntas_Pivot'[Semana]
</code>
</pre>

<pre>
  <code>
Semana&Equipo = 
// Ver 1
// Se crea una concatenacion para crear un id unico en funcion de las siguentes columnas
'SPS Gemba_Walks_Lista_Preguntas_Pivot'[Semana]&"-"&
'SPS Gemba_Walks_Lista_Preguntas_Pivot'[Valor]
</code>
</pre>