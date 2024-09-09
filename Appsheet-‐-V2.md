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

## 
### V2
Antes
<pre>
  <code>
AVERAGE(SELECT(SPS.Gemba_Walks_Lista_Preguntas_Pivot[% de Cumplimiento],([Filtro2]=[V_Semana &Equipo])))
</pre>

Ahora
<pre>
  <code>
Pega tu código 
</pre>