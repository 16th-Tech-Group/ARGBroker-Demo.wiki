# Propósito:

El propósito u objetivo de la aplicación es generar un simulador en el cual una persona que se da de alta, denominado como inversor, pueda acceder de manera segura a la compra y venta, en tiempo real y a precios de mercado, de valores que cotizan en el Mercado de Valores de Buenos Aires (MERVAL) y, como así también, simule la custodia de estos valores en una billetera virtual.


# Contexto:
Esta aplicación, en una primera etapa, está destinada a usuarios individuales, empresas e instituciones que deseen crear una cuenta y simular operaciones de compra y venta de acciones de empresas argentinas, que cotizan en la Bolsa de Valores de Buenos Aires, en moneda de curso legal argentina (ARS).

# Clases:
Las clases que elegimos para confeccionar el diagrama son:
- Inversor: contiene los datos de la persona que se registra en el bróker, luego se crea una billetera para poder operar. También contiene un perfil de inversor, los datos de su domicilio, si es una persona expuesta políticamente, una dirección de correo electrónico y una contraseña para poder ingresar.
- Localidad: es el registro de datos de localidad del inversor. Es una lista de localidades de Argentina; está asociada a una provincia, ya que cada localidad pertenece solamente a una provincia.
- Provincia: son los datos de las provincias del país. Los datos de la misma van a derivar de la localidad que se elija ya que cada provincia posee muchas localidades.
- Perfil Inversor: se le asigna un perfil de riesgo a cada inversor cuando crea la cuenta según el perfil financiero del usuario. Se construye por medio de respuestas a una encuesta. Cada tipo de inversor puede tener varios inversores, pero el inversor tiene un solo perfil.
- Billetera: contiene la cantidad de dinero en pesos argentinos que el inversor posee, la cantidad y el nombre de las acciones que posee, el total invertido, el PNL (Profit and Loss) y un número identificador de la misma.
- Operacion: es la clase que actúa como libro diario de transacciones, es intermediaria entre la Acción (que sale de una empresa) y la Billetera que es donde el inversor posee los fondos y la cantidad de acciones que tiene una vez que compra y vende las mismas. 
- Accion: es el valor que se comercializa en el Mercado de Valores de Buenos aires y que el inversor compra y/o vende. Describe el nombre de la empresa y los valores de compra/venta de la misma. Tiene un precio de compra, otro de venta y las cantidades máximas de cada una para realizar operaciones.


