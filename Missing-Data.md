Python:

from sklearn.preprocessing import Imputer
imputer = Imputer(missing_values = 'NaN' --Que valores se reemplazan
, strategy = 'mean' --Por cual valor se reemplaza
, axis = 0 --Orientación de la información)
imputer.fit(X[:,1:3])
X[:, 1:3] = imputer.transform(X[:, 1:3]) --Esto se parece a un TensorFlow
**** Los datos se reemplazan con la media!!!!

R:
dataset$Age = ifelse(is.na(dataset$Age)
                     , ave(dataset$Age, FUN = function(x), mean(x,na.rm=True))
                     , dataset$Age)

