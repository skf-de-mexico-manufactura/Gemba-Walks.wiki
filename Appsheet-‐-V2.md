# Programación
## Contar preguntas del tipo "Otros"
<pre>
  <code>
COUNT(
    SELECT(
        Auditoría[Filtro_A],  // Selecciona los valores de la columna Filtro_A en la tabla Auditoría
        (
            ([Id_Programacion] & [Filtro_A]) = ([Id] & "Otro")  // Compara si la combinación de [Id_Programacion] y [Filtro_A] es igual a [Id] concatenado con "Otro"
        )
    )
)
</pre>

## % de Cumplimiento
### V1
<pre>
  <code>
AVERAGE(SELECT(SPS.Gemba_Walks_Lista_Preguntas_Pivot[% de Cumplimiento],([Filtro2]=[V_Semana &Equipo])))
</pre>

### V2
<pre>
  <code>
[V_Total_Preguntas_Realizadas]*1.00/[V_Preguntas_Programadas_+_Preguntas_Otros] 
</pre>
***
