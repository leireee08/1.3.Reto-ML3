Hay tres métodos principales para codificar variables categóricas,  es decir, pasar de variabales categóricas a variables numéricas: get_dummies, OneHotEncoder y LabelEncoder.

**get_dummies:** (pandas)

- crea variables dummy, por cada valor distinto dentro de una misma columna crea una columna distinta para cada uno con 0 y 1. (0 si no es y 1 si sí es). Por ejemplo, tenemos el sexo que se divide en masculino y femenino. Entonces crearia dos columnas sexo_masculino con 1 si ese individuo es masculino y 0 si no y viceversa con el femenino. NO PRESERVA ORDEN

- Utilidad: funciona bien cuando hay una columna con pocas categorias (2 o 3 max).

pandas.get_dummies(data, prefix=None, prefix_sep='_', dummy_na=False, columns=None, sparse=False, drop_first=False, dtype=None)

**OneHotEncoder** (sklearn)

- haze lo mismo que get_dummies con la diferencia que se guardan las categorias y si se añade un dato nuevo, ya sabe como codificarlo. NO PRESERVA ORDEN

- Utilidad: funciona bien cuando hay una columna con pocas categorias (2 o 3 max) y para hacer machine learning

**LabelEncoder** (sklearn)

- reemplaza cada categoria numerica de una columna en un numero entero.

- Utilidad: es importante usarlo para variables de salida no se entrada.


-----------------------------

En el contexto de este dataset: 

- Agrupación de Países (USA vs Others). Ventaja: Estabilidad. Al tener pocos datos de países como "Holanda" o "Honduras", el modelo podría inventar patrones erróneos. Al agruparlos, el modelo se vuelve más robusto y generalista.Desventaja: Sesgo de simplificación. Podrías ignorar que ciertos grupos de inmigrantes altamente cualificados tienen ingresos muy altos, perdiendo ese detalle fino. Ahora ideal para usar OneHotEncoder.

- Eligo la variable a predecir Y como  income asique usamos LabelEncoder

- Para la educación, como tiene un orden real, uso Mapeo Ordinal. Ventaja: Captura la lógica del mundo real. El modelo entiende que alguien con "Masters" tiene más peso educativo que alguien con "9th", lo cual es una señal fuertísima para predecir ingresos.Desventaja: Asume distancias iguales. El modelo cree que el "salto" de Primaria a Secundaria vale lo mismo que de Grado a Máster, aunque en el mercado laboral no siempre sea así.

- Para las variables sencillas con solo dos categorías uso get_dummies. (sexo y country)

- Las demas variables categóricas uso OneHotEncoding (Nominales)Ventaja: No impone un orden artificial. El modelo no cree que ser "Privado" es mejor que "Gobierno" en workclass; simplemente son diferentes.Desventaja: Aumenta la dimensionalidad. Si no hubiéramos agrupado los 42 países, habrías terminado con muchísimas columnas vacías (muchos ceros), lo que hace al modelo más lento.

 