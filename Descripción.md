# envío de paquetes
Se desea desarrollar un bot que permita gestionar la información de una empresa de mensajería de paquetes.

A través del bot, los usuarios podrán ingresar la información del paquete que se va a enviar, del cual se incluirá la siguiente información: nombre del remitente, peso y dirección de destino. Los usuarios podrán consultar en cualquier momento el listado de paquetes registrados que les pertenecen y podrán borrarlos, siempre y cuando no hayan sido procesados por la empresa, es decir, no hayan cambiado a estado recogidos.

Los administradores podrán listar los paquetes que aún no han sido entregados y agregarles nuevos estados, los cuales incluyen una fecha/hora y un tipo: pendiente de recepción (cuando aún no cuenta con un estado asignado), recogido, en camino, en ciudad de destino y entregado. Los administradores también estarán facultados para remover estados previamente asignados a un paquete cuando se detecta un error.

Finalmente, los usuarios podrán consultar el listado ordenado de estados asignados a cualquiera de los paquetes que se han enviado a través de la empresa.