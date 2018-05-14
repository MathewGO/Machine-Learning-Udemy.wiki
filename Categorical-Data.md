Python

from sklearn.preprocessing import LabelEncoder
labelencoder_X = LabelEncoder()
labelencoder_Y.fit_transform(X[:, 0]) --Devuelve todo con valores, no con texto, y las unifica en una sola columna

from sklearn.preprocessing import OneHotEncoder
onehotencoder = OneHotEncoder(categorical_features = [0] )
X = onehotencoder.fit_transform(X).toarray() --Crea una columna por cada valor distinto, con variables dummy

labelencoder_y = LabelEncoder()
y = labelencoder_y.fit_transform(y) --Transforma en variable dummy

R

dataset$Country = factor(dataset$Country, levels = c('France', 'Spain', 'Germany'), labels = c(1,2,3))
dataset$Purchase = factor(dataset$Purchase, levels = c('No', 'Yes'), labels = c(0,1))