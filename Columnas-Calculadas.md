# Filtro Semana
## Ver 1

<pre>
  <code>
Filtro Semana = 
// Ver 1 6 de Septiembre 2024
// Cálculo de la cantidad de registros en la tabla 'Programacion' que coinciden con una semana específica, con el proposito de filtar los datos de 'HR Calendar'[Week] que tienen relacion con 'Programacion'[# de Semana] 
    // La función CALCULATE cambia el contexto de cálculo para aplicar el filtro definido
    CALCULATE(
        // COUNTA cuenta el número de registros no vacíos en la columna 'Id' de la tabla 'Programacion'
        COUNTA('Programacion'[Id]), 

        // La función FILTER se utiliza para filtrar las filas de la tabla 'Programacion'
        FILTER(
            'Programacion', 
            
            // La condición de filtro: selecciona solo las filas donde el valor de 'Programacion'[# de Semana] coincida con 'HR Calendar'[Week]
            'Programacion'[# de Semana] = 'HR Calendar'[Week]
        )
    )
</pre>


# Filtro Canal
## Ver 1

<pre>
  <code>
Filtro Canal =
// Ver 1 6 de Septiembre 2024
// Cálculo de la cantidad de registros en la tabla 'Programacion' que coinciden con un canal específico, con el proposito de filtar los datos de 'MFG Channels'[Id] que tienen relacion con 'Programacion'[Canal] 
    // La función CALCULATE cambia el contexto de cálculo para aplicar el filtro definido
    CALCULATE(
        // COUNTA cuenta el número de registros no vacíos en la columna 'Id' de la tabla 'Programacion'
        COUNTA('Programacion'[Id]), 

        // La función FILTER se utiliza para filtrar las filas de la tabla 'Programacion'
        FILTER(
            'Programacion', 
            
            // La condición de filtro: selecciona solo las filas donde el valor de 'Canal' en 'Programacion' coincida con 'Id' en la tabla 'MFG Channels'
            'Programacion'[Canal] = 'MFG Channels'[Id]
        )
    )
</pre>

# Preguntas programadas Realizadas
## Ver 2
<pre>
  <code>
Preguntas programadas Realizadas = 
// Ver 2
// En Ver 1 el nombre de columna era "Cumplimiento" ahora es "Preguntas programadas Realizadas"
// Cálculo de Cumplimiento en función de una comparación entre preguntas de auditoría y registros en la tabla de Gemba Walks
    // La función IF evalúa si una condición es verdadera o falsa
    IF(
        // LOOKUPVALUE busca un valor en una columna (Auditoria[Id_Pregunta]) basado en un criterio de coincidencia
        // Aquí se busca el valor de 'Id_Pregunta' en la tabla 'Auditoria' cuando 'Id_Cumplimiento' coincide con 'id_Pregunta&Equipo&Semana'
        LOOKUPVALUE(
            Auditoria[Id_Pregunta],                        // Columna cuyo valor queremos obtener
            Auditoria[Id_Cumplimiento],                    // Columna donde se busca la coincidencia
            'SPS Gemba_Walks_Lista_Preguntas_Pivot'[id_Pregunta&Equipo&Semana]  // Valor con el que se compara
        ) = 'SPS Gemba_Walks_Lista_Preguntas_Pivot'[Id_Pregunta], // Condición de comparación: si el valor de Id_Pregunta coincide

        // Si la condición es verdadera (cumplimiento), devuelve 1
        1, 

        // Si la condición es falsa (no hay cumplimiento), devuelve 0
        0
    ) 
</pre>

## Ver 1

<pre>
  <code>
Cumplimiento = 
// Ver 1
// Cálculo de Cumplimiento en función de una comparación entre preguntas de auditoría y registros en la tabla de Gemba Walks
    // La función IF evalúa si una condición es verdadera o falsa
    IF(
        // LOOKUPVALUE busca un valor en una columna (Auditoria[Id_Pregunta]) basado en un criterio de coincidencia
        // Aquí se busca el valor de 'Id_Pregunta' en la tabla 'Auditoria' cuando 'Id_Cumplimiento' coincide con 'id_Pregunta&Equipo&Semana'
        LOOKUPVALUE(
            Auditoria[Id_Pregunta],                        // Columna cuyo valor queremos obtener
            Auditoria[Id_Cumplimiento],                    // Columna donde se busca la coincidencia
            'SPS Gemba_Walks_Lista_Preguntas_Pivot'[id_Pregunta&Equipo&Semana]  // Valor con el que se compara
        ) = 'SPS Gemba_Walks_Lista_Preguntas_Pivot'[Id_Pregunta], // Condición de comparación: si el valor de Id_Pregunta coincide

        // Si la condición es verdadera (cumplimiento), devuelve 1
        1, 

        // Si la condición es falsa (no hay cumplimiento), devuelve 0
        0
    ) 
</pre>
