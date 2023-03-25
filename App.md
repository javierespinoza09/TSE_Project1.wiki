# Readme para la aplicación

Esta aplicación corresponde a un detector de rostros que utiliza el plugin de **facedetect** que el parte del plugin **opencv** de Gstreamer.

El pipeline puede configurarse de dos formas ya probadas: una donde el video es obtenido de la cámara del dispositivo y otro la fuente es un video pregrabado para el cual debe especificarse la dirección del archivo. Esta es la única diferencia, los demás elementos en el pipeline son los mismos en ambos casos.

Para ejecutar esta aplicación es necesario un etorno de Linux, cumplido esto la ejecución en laptop o desktop es sencilla, basta con ejecutar el comando: **python3 Facedetect.py**, o en caso de que requiera permisos de _root_: **sudo python3 Facedetect.py**. Una vez hecho esto se podrá ver en la pantalla un video en cual de haber rostros presentes, la aplicación los encerrará con un círculo.