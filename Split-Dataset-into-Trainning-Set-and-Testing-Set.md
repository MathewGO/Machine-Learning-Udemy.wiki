Python:

from sklearn.cross_validation import train_test_split
X_train, X_test, Y_train, Y_test = train_test_split(
                                          X --arrays que contienen las variables independientes
                                         ,Y --array que contiene las variables dependientes
                                         ,test_size = 0.2 --selecciona que cantidad de registros se van a usar
                                         ,random_state = 0 --para que el aleatorio sea una constante
)

R:

install.packages('caTools') --Instalarlo una vez
library(caTools)
set.seed(123)
split = sample.split(dataset$Purchase, SplitRatio = 0.8)
training_set = subset(dataset, split == True) 
test_set = subset(dataset, split == False)  
