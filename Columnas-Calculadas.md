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
