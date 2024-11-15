1. ¿Cuántas subredes se requieren?
> - Para Intranet BOG, se requieren 4 subredes (VLAN 10 (Guest), VLAN 20 (Internal), VLAN 30 / (Server, Printer), VLAN 99 (Native)) 
> - Para Intranet MAD, se requieren 4 subredes (VLAN 10 (Guest), VLAN 20 (Internal), VLAN 30 / (Server, Printer), VLAN 99 (Native)) 
> - DMZ & ISP_BOG links 
> - INTERNET 
> - ISP_ESP link 

2. ¿Cuántos dispositivos/hosts requiere una subred?
> No mencionado

3. ¿Qué dispositivos/interfaces hacen parte de cada subred? 
* Intranet BOG: 
> > VLAN 10: PC1 y PC3 
> > VLAN 20: PC2 y PC4 
> > VLAN 30: DHCP_Server, Printer0, Printer1 
> > VLAN 99: SW1_Intranet (SVI), SW2_Intranet (SVI), SW3_Intranet (SVI), R1_BOG (Fe0/1) 
* Intranet MAD: 
> > VLAN 10: PC5 y PC8 
> > VLAN 20: PC6 y PC7 
> > VLAN 30: Printer2, Printer3 
> > VLAN 99: Multilayer Switch0, SW4_Intranet (SVI), SW5_Intranet (SVI), R2_ESP (Fe0/0) 
* DMZ & ISP_BOG links:
> Web_Server, DNS Server, Tracker Server, R1_BOG (Serial 0/0/0 y Fe0/0), ISP_BOG (Serial 0/1/0) 
* INTERNET: 
> ISP_BOG (Serial 0/0/0 y Serial 0/0/1), ISP_NET (Serial 0/0/0, Serial 0/0/1 y Serial 0/1/0), ISP_FL (Serial 0/0/0, Serial 0/0/1 y Serial 0/1/0), ISP_ESP (Serial 0/0/0 y Serial 0/0/1) 
* ISP_ESP link: 
> ISP_ESP (Serial 0/1/0), R2_ESP (Serial 0/0/0) 

4. ¿Qué partes de la red usarán IPs privadas y cuáles públicas? 
> IPv6 no tiene direcciones públicas o privadas, así que las redes basadas en IPv6 no tendrán esta distinción. 
> Redes basadas en IPv6: 
> > Intranet BOG, Intranet MAD, DMZ & ISP_BOG links, ISP_ESP link 
> > Estas redes usarán las direcciones IPv6 globales y de enlace local. 
> > - Redes basadas en IPv4: 
> > > INTERNET 
> > > *Usará direcciones IPv4 públicas, ya que los dispositivos e interfaces en esta son de routers, y necesitan ser accedidas desde todas las redes LAN para un correcto enrutamiento. Además, el rango de direcciones asignado es de 193.0.5.0/24 el cual no está en ninguno de los rangos para direcciones IPv4 privadas

5. ¿Dónde deben ser conservadas las direcciones IP? 
> No deben ser conservadas, ya que las redes locales se basan en IPv6, y esto evita el uso de mecanismos de conservación como NAT.

6. ¿Cómo serán asignados los dispositivos/interfaces? 
> Intranet BOG: 
> > VLAN 10, 20 y 30: Por medio de SLAAC con stateless DHCP, o con stateful DHCP. 
> En la VLAN 30 el DHCP_Server debe ser asignado de manera estática. 
> > VLAN 99: De manera estática. 
> Intranet MAD: 
> > VLAN 10, 20 y 30: Por medio de SLAAC sin DHCP. 
> > VLAN 99: De manera estática. 
> DMZ & ISP_BOG links: 
> > De manera estática, para poder ser accedidos fácilmente por cualquier dispositivo. Por ejemplo, DNS Server debe ser estático para que sea fácil de asignar el DNS en varios dispositivos finales. 
> INTERNET	 
> > De manera estática, para llenar fácilmente las tablas de enrutamiento. 
> ISP_ESP link: 
> > De manera estática, para llenar fácilmente las tablas de enrutamiento.

7. ¿Qué servicio de red se debe configurar? 
> Se deben configurar Access Lists, permitiendo o no que ciertas direcciones IP puedan acceder a través de ciertos puertos. Por ejemplo, se configura una Access-list para la VLAN 10 en intranet BOG, en donde se permita el acceso por el puerto 80, y deniegue el acceso por el puerto 443. 

 

8. ¿Dónde se configuran las ACLs? 
> Las ACLs se configuran en las subinterfaces de las VLANs. Esto ya que en estas subinterfaces se asegura que el tráfico corresponde siempre a una misma subred (si no, el router por si mismo deniega el acceso). Así, si el tráfico no es permitido, no va a ni siquiera salir de la red Intranet BOG o intranet MAD. 

9. ¿Qué servicio debe configurar para denegar el uso de SNMP a las demás VLANs? 
> Se tuvo que configurar SNMP en los routers R1_BOG y R2_MAD. En estos, se coloca una contraseña, la cual es snmp_access, y la opción de leer y escribir (set y get). Sin embargo, para denegar el uso de SNMP a través de VLANs que no sean la Interna (20) se configuraron las Access lists con un comando para denegar todo acceso por el puerto 161, correspondiente a SNMP. 

 