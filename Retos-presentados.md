1. Configuración de Enrutamiento Dinámico con OSPF y EIGRP:

> > - Implementar el enrutamiento dinámico fue uno de los principales desafíos, ya que requería asegurarse de que todas las rutas estuvieran correctamente configuradas en cada router para que pudieran comunicarse sin problemas. Fue crucial verificar que cada red estuviera adecuadamente anunciada en OSPF y EIGRP y que las interfaces estuvieran correctamente activadas.
> > - Al principio, hubo problemas debido a la falta de configuración en algunas interfaces y la desactivación de otras que causaban una interrupción en la propagación de rutas.
2. Asignación de Direcciones IP y Solapamiento de Subredes:

> > - Hubo momentos en los que las IP configuradas en algunas interfaces causaban solapamiento en las subredes, lo cual llevó a conflictos en la conectividad. Esto requirió ajustar y coordinar cuidadosamente las subredes asignadas a cada enlace serial entre los routers.
> > - Tras ajustar estas subredes y reorganizar las direcciones IP en cada interfaz, se logró estabilizar la conectividad entre los routers, eliminando así el solapamiento.
3. Configuración de Interfaces y Problemas de "Administratively Down":

> > Inicialmente, algunas interfaces mostraban el estado "administratively down", lo que impedía la conectividad entre algunos routers. Esto se resolvió al verificar manualmente cada interfaz y activar las que eran necesarias para el proyecto, asegurando que no hubiera configuraciones inactivas.
Este problema se identificó a través de los comandos show ip interface brief y show controllers serial, lo cual ayudó a localizar exactamente cuáles interfaces requerían atención.
4. Configuración del Túnel GRE entre ISP_BOG e ISP_ESP:

> > - Configurar el túnel GRE fue una tarea complicada, ya que requería especificar correctamente las direcciones de origen y destino para que el tráfico encapsulado pudiera pasar entre ISP_BOG e ISP_ESP. Hubo dificultades iniciales al establecer las direcciones de túnel y la configuración de enrutamiento correcta.
> > - Finalmente, después de configurar correctamente el túnel y asignar las IP correspondientes (10.0.0.1 y 10.0.0.2), se logró establecer el túnel y verificar su funcionamiento con comandos de show interfaces tunnel y show ip route.
5. Propagación de Rutas en OSPF y Comunicación a Través del Túnel:

> > - Hubo desafíos en la propagación de rutas a través de OSPF, especialmente al intentar enviar tráfico por el túnel. La configuración de OSPF debía incluir todas las interfaces que participaban en la topología, así como el túnel mismo, para que las rutas estuvieran disponibles en cada router.
Después de ajustar las redes en OSPF y asegurarse de que todas las interfaces estuvieran incluidas en el área de OSPF correspondiente, se logró la propagación completa de las rutas a través de la red.

6. Problemas con los Pings de Conectividad:

> > - Un reto significativo fue lograr que los pings fueran exitosos entre los routers conectados, especialmente a través del túnel GRE. Inicialmente, muchos pings fallaron debido a problemas de enrutamiento y configuración de interfaces.
Los pings entre las direcciones IP del túnel (10.0.0.1 y 10.0.0.2) mostraron éxito, lo que indicaba que el túnel estaba configurado correctamente. Sin embargo, al probar pings hacia otras redes, fue necesario revisar las tablas de enrutamiento y confirmar que las rutas se estaban propagando correctamente mediante OSPF.
> > - Después de realizar los ajustes en OSPF y verificar la conectividad de las interfaces seriales, los pings finalmente fueron exitosos, demostrando que el enrutamiento y el túnel estaban operativos.
