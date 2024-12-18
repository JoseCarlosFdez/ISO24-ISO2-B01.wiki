# Disponibilidad del servidor
Uno de los puntos importantes para este desarrollo es la alta disponibilidad del dato que se necesita por parte de la empresa. La información que se va a almacenar en los servidores es de gran importancia importante y, además, en el mismo sistema, tendremos integrada la gestión de permisos de seguridad del personal corporativo.

Por lo cual desde el equipo se le ha trasmitido al cliente la importancia de utilizar un servidor de respaldo para evitar cualquier problema que pueda pasar en el tiempo.

Se han planteado 2 alternativas, empleo de servidor Activo-Pasivo y servidor Activo-Activo:
* Activo-Pasivo: En este modelo los usuarios se conectarán al servidor principal, mientras que el backup estará a la espera mientras siga funcionando correctamente el principal, en caso de fallo el backup se pondrá en activo y recibirá llamadas por parte de los usuarios
* Activo-Activo: En este modelo la carga de trabajo del servidor se repartirá entre ambos servidores y en caso de fallo de alguno de los dos, el que sigue en píe recibirá las llamadas de los usuarios

La implementación de este punto conlleva el montado del servidor 2 veces lo que implica un aumento del presupuesto final del proyecto, por la redundancia en equipamiento que esto conlleva.

# Escalabilidad del software
Ya que es un software de gestión para una empresa, se espera que el desarrollo del producto pueda alargarse a lo largo de la vida del software, lo que puede implicar el aumento de funcionalidades o de modificaciones que no estaban contempladas en las fases de requisitos.
Para que estas nuevas necesidades que pueden llegar en el futuro no nos lleven un alto coste para la empresa, se empleara una metodología de programación más modular, lo que nos permitirá añadir o cambiar alguna funcionalidad.

Esto implicaría un mayor aumento en las horas de las fases de diseño e implementación por parte del equipo de técnicos, lo que tambien implica un mayor gasto.

# Copias de respaldo 
Al estar todo el rato trabajando con información sensible, esta información debe estar respaldada no solo por un servidor de backup sino que tambien por copias de seguridad periódicas de toda la información almacenada en los servidores.

Esto ayudara en caso de fallo de los discos a recuperar aquella información que se haya perdido o en caso de negligencia a realizar un roll back.
Para seleccionar el más conveniente será necesario presentar al cliente las alternativas de periodicidad y duración del dato de la copia de seguridad, esto se planteará en un futuro para ver cual es la mejor relación calidad-precio para el cliente.

Esto implica la adquisición de un equipo NAS capaz de albergar toda la información que dispone la empresa, lo que conlleva un aumento en el coste, asumimos que el sistema y software de la copia de seguridad será contratada a una empresa especializada en esto, por lo que a nivel de tiempo no nos supondrá ningún impedimento 

# Seguridad conexión cliente-servidor
Ya que en todo momento se esta solicitando información al servidor y esta se retransmitirá a través de la red, se ve conveniente el cifrado de las comunicaciones, para ello se empleará en todo momento cifrado asimétrico ssh en la retransmisión de información entre el cliente y el servidor.

# Doble factor de autenticación
Una vez contactado con el cliente, se ha detectado que utilizan la tecnología Office 365, la cual nos permitirá aumentar aun más la seguridad del sistema, empleando autenticación de doble factor.

Esto no tendrá impacto alguno ni monetario ni en tiempo ya que la utilidad ya esta adquirida por el cliente.

# Compatibilidad y Portabilidad 
Adaptabilidad a Diferentes Plataformas: La aplicación debe funcionar correctamente en diferentes tipos de dispositivos, como smartphones, tablets, laptops, y computadoras de escritorio, sin que se presente pérdida de funcionalidad ni problemas de rendimiento.

Compatibilidad con Distintos Sistemas Operativos: Debe ser compatible con múltiples sistemas operativos (Android, iOS, Windows, macOS, Linux), lo que generalmente se logra con enfoques de desarrollo multiplataforma, como aplicaciones web progresivas (PWA), o el uso de frameworks como Flutter o React Native para aplicaciones móviles

# Sincronización de Datos en Tiempo Real
Sincronización entre Dispositivos: Los datos de la aplicación deben sincronizarse en tiempo real entre los dispositivos, permitiendo al usuario continuar su trabajo o actividad sin pérdida de información, independientemente del dispositivo que esté usando.

Gestión de Conexiones: Es importante que la aplicación maneje eficientemente la conexión en cada dispositivo, proporcionando sincronización en segundo plano cuando sea posible y garantizando que el usuario vea siempre la información más reciente.
