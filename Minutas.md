# Entrevistas

## Entrevista 1
El tiempo de reserva es por semanas, no se puede reservar 1 o 2 días, sino 1 o 2 semanas completas.

Cuando le preguntamos de roles dijo en un momento 'Yo puedo hacer X' y luego preguntamos si el usuario podía y dijo que no a lo que podemos ver un "Administrador" en el sistema.

La duración de las subastas es de 3 días, ni mas ni menos. Ahora si NADIE realiza una oferta para la subasta entonces la residencia se ira a una lista para la 'hotsale', el cual el precio será más bajo que el precio minimo y la persona que este a cargo de poner el nuevo precio de oferta sera alguien que tenga permisos de Administrador. Osea que habrá una lista de 'hotsale'.

La información que nos interesa saber de los clientes serian datos personales, de contacto y tarjeta (medio de pago). Importante es que sea +18 años.

El cliente para "logearse/acceder a su cuenta" tendra que usar una contraseña y su email.

Podemos ver que existen hasta ahora los siguientes roles:
- Usuario
- Cliente
- Cliente Premium
- Administrador

Podría haber más, como alguien aparte que sube los horarios pero no lo terminamos de reconocer.

El usuario lo unico que vera es el inicio del sistema con una pantalla de acceso (no podrá ver ni el feed de las subastas).

Proceso de baja -> No puede dar de baja hasta que se termine un contraro.
No se devuelve la plata de una subasta ganada (osea que no se reintegra).

¿Qué información nos interesa saber de la residencia?
 - Foto.
 - Ubicación.
 - Descripción.
 - Precio de subasta minimo.

Los clientes premium pueden pagar todos los 12 meses (de una por así decirlo) o cada 1 mes del año (osea pagando mensualmente) y pueden particiar en todas las subastas.

Los clientes saben de las subastas en las que participa y puede cancelarlas
¿Si el cliente gana y cancela? -> No sé devuelve la plata (medio raro que pase, pero pasa).

Los hoteles ya vienen cargados en el sistema. Lo que hay que cargar al sistema son los horarios de las subastas y un precio minimo.

Baja de residencias con una "subasta activa" -> no se puede dar de baja.

## Entrevista 2

Hay varias personas (socios de la empresa) que van a tener "permisos" o mejor dicho el rol de admin. La razón de esto es porque se quiere saber quien hace cada cosa (si es que hay algún cambio entonces se debe quedar algún registro o por lo menos quedo mencionado eso).

Los hotsales se quiere saber la fecha de inicio y de fin.

No sé bien que anote acá pero lo dejo por si acaso:
* Anticipación a la fecha X. No todo lo que hace no se hace para 1 año.

¿Qué tipos de tarjeta? Nos interesan todas, y se menciono que elijamos la que queramos. Indistinto el tema del servidor.

Persona que no esta ingresada/registrada al sistema, podrá visualizar los hotsales (toda la información), junto al login con las opciones de "logearse" y registrarse.

Créditos: 2 por año, se pueden comprar.
Pago por suscripción:
Los planes de los clientes duran 12 meses, ni más ni menos.
Premium: Se dan de baja de forma externa (por ejemplo, via soporte) y la acción la realiza un usuario para poder hacerse premium.
Pago de premium: Siempre en 12 cuotas.

Subasta -> No hay distinción entre los roles de los clientes, todos participan de la misma manera. Consume 1 crédito.
Hotsale -> No consumen créditos.

Un cliente puede ofertar todas las subastas que quiera, no hay limite. Si el usuario gano 5 subastas teniendo 2 créditos solo obtendrá las 2 primeras subastas que gano por orden (orden en las que terminan las subastas, no importa cuando oferto) y el resto de las subastas tendrán que por algún proceso le darán la subasta al segundo que oferto más cantidad de dinero.

El precio de kas suscripciones es modificado por un admin.

Si se cambia de plan, no importa de que forma, no se ganan créditos.

Los créditos ganados duran el año vigente, osea que los créditos otorgados/comprados en el año caducarán a fin de año.

En caso de que una subasta se gane y el postor ganador se le rechace la tarjeta entonces ira al siguiente postor que "quedo segundo en la subasta". En caso de que se rechacen todos los postores la subasta ira a la lista hotsale.
Si no hay créditos para la subasta se descalifica.

Las ofertas en una subasta podrá ser retirada por los clientes.

Posible historia épica: Gestión de Hoteles (Altas, Bajas y Modificaciones).

## Entrevista 2.1
*  Baja de un cliente con subastas pagadas -> Nos preguntamos: ¿Pasaron los 6 meses para reserva directa? en el caso de que no, vuelven a estar disponibles. En el caso de que tenga subastas ganadas el sistema debe de confirmar "Tiene subastas ganadas, ¿Seguro de que quiere dar de baja al cliente".



# Correcciones Entrevista 1
*  Hay una pregunta que es ¿Qué roles hay en el Sistema?, reescribirla en "idioma de persona común y corriente".
*  Resumen Final: Un poco de lo que se hablo en la entrevista (En resumen "qué es el dominio", por ejemplo: El por qué es de tiempos compartidos). **Tiene que ser un resumen 'cortito'**.
*  Resumen Detallado: Puntual acerca de la funcionalidad y mencionar los roles que hay en el Sistema.
*  Resumen Final y Resumen Detalle están al revés.
*  Respuestas tipo "Alta automática", el cliente no responde así, es una persona y no un robot. En vez de "Alta" es "Carga. En resumen: reescribirla en "idioma de persona común y corriente".

# Correcciones Entrevista 2
*  Pregunta de "Data Entry", reescribirla en "idioma de persona común y corriente".
*  Cada vez que se menciona al dueño como Administrador esta bien y no hay que reescribirlo.
*  Respuestas tipo "Alta automática", el cliente no responde así, es una persona y no un robot. En vez de "Alta" es "Carga. En resumen: reescribirla en "idioma de persona común y corriente".
*  Hay una pregunta con respuesta obvia la cuál el cliente no contestó "¿Qué dato nos interesa acerca de la tarjeta?", borrarla (Razón: Respuesta obvia para nosotros, los programados).
*  Resumen Final y Resumen Detalle están al revés.

# Corrección del documento SRS
*  1.1 - Propósito: Más información del producto (Aprovechar todo lo que sabemos acerca del mismo).
*  1.2 - Alcance: Agregar más contenido. Como se llama, propósito, a que audiencia va dirigido, alcance del producto (osea de que trata.
*  2.1 - Perspectiva: Que es independiente, los 47 hoteles que de alguna manera administran estas residencias y que la app es independiente de esto. En fin "Este producto esta separado de las reservas del hotel".
*  2.3 - Características del sistema: En donde dice rol, para el "Cliente Premium" hay que poner "Cliente Premium sabe hacer todo lo mismo que Cliente Regular" y sacar las actividades repetidas (en cliente premium, obvio).
*  3.3 - Portabilidad: ¿Y si te hago una aplicación con flash?, me mata el tipo. Hay que dejar en claro con la tecnología a trabajar y el tiempo con el que se trabajara. (Ej: Chrome, Facebook. Con esto me determino que si un cliente quiere otra tecnología se la cobramos). "Estas observaciones también se aplican a Seguridad" (Sacar http o se podría poner el por qué se usa cada 'cosa'). Y con el por qué me refiero a que hay que describir cada pavada por menos ganas que haya

* Importante: Hay que pensar en costos en cuando se especifica cada detalle. Estamos haciendo software a medida. "Lo hago para chrome y lo que ve en otro momento, pero yo especifico chrome y nada mas", "Si quéres para Opera (por ejemplo) tenes que pagar una cantidad de $xxxxx más".

# Corrección de Épicas
*  Están bien pero se tienen que añadir al proyecto creado para el PivotalTracker(Hecho)