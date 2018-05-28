Resolver los problemas de escala (la dominancia de una variable con mayor variabilidad hará que el problema sea mal interpretado).

Se puede usar una:

1- Stardarization: hacer que se promedie la variable (variable menos media dividido el desvio)
2- Normalization: hacer que la variable se normalize (variable menos la min dividido su amplitud -max - min)

Normalizar las variables dummys dependiendo el contexto. 

Python:

from sklearn.preprocessing import StandardScaler
sc_X = StandardScaler()
X_train = sc_X.fit_transform(X_train) --Se ajusta el modelo de escala
X_test = sc_X.transform(X_test) --Se aplica la misma escala que se entreno en el X_train

R:

training_set[,2:3] = scale(training_set[,2:3])
test_set[,2:3] = scale(trest_set[,2:3])



