# Generación y lectura de códigos QR.
### A la hora de recoger las visitas de los usuarios turistas a los establecimientos, monumentos etc... surgió la necesidad de validar al usuario específico al que se le aumentarían los puntos. Para ello se consideró el uso de un código QR que el dependiente del establecimiento pudiera escanear, este código contendría el id específico del usuario, así como los puntos que ganaría. 

La generación no es un problema, llegando incluso a implementarse gracias a la clase "BarcodeQR.php". El problema se produce a la hora de leer ese QR y realizar las operaciones necesarias en la base de datos, ya que el reconocimiento del código Qr requiere de interacción con elementos y permisos del teléfono. 

Por ello se ha optado por una aproximación inicial centrada en el uso de código alfanuméricos, aunque no se descarta la implementación en un futuro si se encuentra la tecnología adecuada.