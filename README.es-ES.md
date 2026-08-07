

# MSSTN
Este repositorio contiene el código de nuestro artículo *MSSTN: Multi-Scale Spatial-Temporal Network for Air Pollution Prediction*. Proporcionamos datos preprocesados y modelos entrenados que / pueden reproducir los resultados principales enumerados en nuestro artículo. Por favor, contáctenos en wu-zy18@mails.tsinghua.edu.cn si tiene alguna pregunta.

### Requis
Hemos probado nuestro código bajo centos7, python3 y tensorflow 1.8.0. Entornos similares y versiones posteriores también podrían funcionar, pero no los hemos probado.

### Datos
Proporcionamos los datos preprocesados en [Baidu NetDisk](https://pan.baidu.com/s/1cln1jpLJYP9BdBH7irrWUg) (Código de seguridad: 057p). Descargue los datos y reemplace la carpeta '/data/' antes de usarlos. 

### Uso
##### Entrenamiento
Utilice el siguiente comando para entrenar los modelos desde cero:
```shell
python3 main.py train
```
##### Prueba
Utilice el siguiente comando para cargar los modelos entrenados y mostrar los resultados en el conjunto de prueba:
```shell
python3 main.py test [InferenceModel]
```
donde InferenceModel se puede encontrar a continuación en la sección de configuración.

##### Configuración
Puede modificar `config.yaml` para ajustar el proceso de entrenamiento por su cuenta. Por ejemplo, el elemento 'Target_City' decide qué ciudad optimizar/probar cuando 'city_number' está establecido en 1, y 'InferenceModel' especifica el modelo entrenado que se cargará. Más específicamente, esta tabla muestra la relación entre ellos:

Ciudad|Índice|InferenceModel
--|--|--
Pekín|0|MSSTN20190802_225240
Shijiazhuang|1|MSSTN20190803_085115
Taiyuan|2|MSSTN20190803_090722
Huhot|3|MSSTN20190803_092719
Dalian|4|MSSTN20190803_094349
