# Proyecto para detección de tumor cerebral
## Introducción
Se ha utilizado el dataset de Kaggle llamado "Brain Tumor MRI Dataset". Cabe mencionar, que este conjunto de datos se divide en cuatro categorías, una perteneciente a no tumor y otras tres que son distintos tipos de tumores (class_names = ['notumor', 'meningioma', 'glioma', 'pituitary']).

Con las citadas imágenes se han entrenado varios modelos de redes neuronales obteniendo distintos resultados que serán comentados a continuación. Asimismo, se ha utilizado Transfer Learning vía ResNet50 para compararla con la red neuronal propuesta.

## Primera red neuronal propuesta
Se ha propuesto la siguiente red neuronal basada en redes convolucionales y fully-conected. 


