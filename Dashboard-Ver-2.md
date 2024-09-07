# ver 2

Se elimina dos elementos, ver imagen.
![image](https://github.com/user-attachments/assets/cc00a930-e168-4230-8546-f835e48b31cb)

Se agrega los siguientes elementos, ver imagen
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