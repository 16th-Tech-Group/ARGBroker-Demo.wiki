![](https://github.com/16th-Tech-Group/ARGBroker-Demo/blob/main/ARGBroker%2016th%20Tech%20Group%20Diagrama%20de%20clases.png)
# Título: Diagrama de Clases de ARGBroker 16th Tech Group

# Nomenclatura:

#### Nombres de Clases: PascalCase
#### Atributos y Métodos: SnakeCase

# Contexto:
Esta aplicación, en una primera etapa, está destinada a usuarios individuales, empresas e instituciones que deseen crear una cuenta y simular operaciones de compra y venta de acciones de empresas argentinas, que cotizan en la Bolsa de Valores de Buenos Aires, en moneda de curso legal argentina (ARS).

# Objetivo:

El objetivo de la aplicación es generar un simulador en el cual una persona que se da de alta, denominado como inversor, pueda acceder de manera segura a la compra y venta, en tiempo real y a precios de mercado, de valores que cotizan en el Mercado de Valores de Buenos Aires (MERVAL) y, como así también, simule la custodia de estos valores en una billetera virtual.

# Alcance: 
La aplicación va a estar en español y utilizará pesos argentinos

# Clases:
Las clases que elegimos para confeccionar el diagrama son:
## Inversor: 
Contiene los datos de la persona que se registra en el broker, luego se crea una billetera para poder operar. También contiene un perfil de inversor, los datos de su domicilio, si es una persona expuesta políticamente, una dirección de correo electrónico y una contraseña para poder ingresar.
### Atributos
Son atributos de la clave inversor:
#### id_persona_cuit: int ()
#### id_billetera: int()
#### nombre: str()
#### id_localidad: int() 
#### ex_politica: bool()
#### id_inversor: int()
#### calle: str()
#### numero_calle: int()
#### correo_electronico: str()
#### contraseña: str()
### Métodos:
Son métodos de la clave Inversor:
#### alta ()
#### editar ()
#### baja ()
#### comprar ()
#### vender ()
#### depositar ()
#### retirar ()
#### consulta_billetera ()
## Localidad: 
Es el registro de datos de localidad del inversor. Es una lista de localidades de Argentina; está asociada a una provincia, ya que cada localidad pertenece solamente a una provincia.
### Atributos
Son atributos de la clave Localidad:
#### id_localidad: int() 
#### id_provincia: int()
#### nombre_localidad: str()
### Métodos
Son métodos de la clave Localidad:
#### agregar ()
#### editar ()
#### eliminar ()
## Provincia: 
Son los datos de las provincias del país. Los datos de la misma van a derivar de la localidad que se elija ya que cada provincia posee muchas localidades.
### Atributos
Son atributos de la clave Provincia:
#### nombre_provincia: str() 
#### id_provincia: int()
### Métodos de la clave Provincia
#### agregar ()
#### editar ()
#### eliminar ()
## PerfilInversor: 
Se le asigna un perfil de riesgo a cada inversor cuando crea la cuenta según el perfil financiero del usuario. Se construye por medio de respuestas a una encuesta. Cada tipo de inversor puede tener varios inversores, pero el inversor tiene un solo perfil.
### Atributos
Son atributos de PerfilInversor:
#### id_inversor: int()
#### tipo_inversor: str()
### Métodos
Son métodos de PerfilInversor:
#### alta ()
#### baja ()
#### editar ()
## Billetera: 
Contiene la cantidad de dinero en pesos argentinos que el inversor posee, la cantidad y el nombre de las acciones que posee, el total invertido, el PNL (Profit and Loss) y un número identificador de la misma.
### Atributos
Son atributos de Billetera:
#### id_billetera: Int() 
#### id_accion: Int()
#### cantidad_accion : float()
#### valor_promedio: float()
#### nombre_accion: str()
#### cantidad_dinero: float()
#### total_invertido: float()
#### ganancias: float()
#### perdidas: float()
#### id_operacion: int ()
### Atributos
Son métodos de Billetera:
#### seguridad de datos ()
#### costos ()
#### compatibilidad ()
#### acceso y recuperación ()
#### funcionalidades ()
## Operacion: 
Es la clase que actúa como libro diario de transacciones, es intermediaria entre la Acción (que sale de una empresa) y la Billetera que es donde el inversor posee los fondos y la cantidad de acciones que tiene una vez que compra y vende las mismas.
### Atributos
Son atributos de Operacion:
#### id_operacion: int()
#### tipo_operacion: str()
#### precio_operacion: float()
#### fecha: int()
#### id_inversor: Int()
#### id_accion: Int()
### Métodos
Son métodos de Operacion:
#### generar_orden()
## Accion: 
Es el valor que se comercializa en el Mercado de Valores de Buenos aires y que el inversor compra y/o vende. Describe el nombre de la empresa y los valores de compra/venta de la misma. Tiene un precio de compra, otro de venta y las cantidades máximas de cada una para realizar operaciones.
### Atributos
Son atributos de Accion:
#### - id_accion: int() 
#### - nombre_empresa: str()
#### - compra_diaria: int()
#### - venta_diaria: int() 
#### - precio_venta: float()
#### - precio_compra: float()
#### - apertura: float()
#### - min_diario: float()
#### - max_diario: float()
#### - ultimo_cierre: float()
### Métodos
Son métodos de Accion:
#### alta_accion()
#### baja_accion()
#### edit_compra_diaria()
#### edit_venta_diaria()
#### edit_precio_actual()
#### edit_apertura()
#### edit_min_diario()
#### edit_max_diario()
#### edit_ultimo_cierre()



