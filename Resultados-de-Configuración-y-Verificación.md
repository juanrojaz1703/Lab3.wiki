1. Configuración Básica:
> Se realizó la configuración inicial en cada router y switch, incluyendo:
> > Cambio de nombre de los dispositivos.
> > Seguridad con contraseñas para acceso por consola y Telnet.
> > Configuración del mensaje del día (banner motd).
> Se implementaron las direcciones IPv4 e IPv6 de acuerdo con las tablas de direccionamiento
> Creación de VLANs en los switches y asignación de puertos a las VLANs correspondientes:
> > Se configuró el protocolo 802.1q en los routers para permitir el enrutamiento entre VLANs.

2. Configuración Avanzada:

> Se configuraron los métodos de asignación de direcciones IP:
> > Dispositivos intermedios y servidores: IPs asignadas de forma estática para facilitar la administración y el acceso a servicios como DNS.
> > Dispositivos finales:
> > > Red BOG: Asignación dinámica mediante stateful DHCP server.
> > > Red MAD: Asignación mediante SLAAC (no se utiliza servidor DHCP).
> Configuración de DHCPv6:
> > Debido a la limitación de Packet Tracer que no permite el uso del comando ipv6 dhcp relay, se configuraron pools de direcciones en los routers:
> > > R1_BOG: Pools asignados a las subinterfaces Fa0/1.10, Fa0/1.20 y Fa0/1.30.
> > > R2_ESP: Pools asignados a sus respectivas subinterfaces.

3. Tablas de Subneteo y Direccionamiento:
> Tabla de subneteo

![image](https://github.com/user-attachments/assets/934fda3f-f5bc-4c8b-902b-0c01e5265379)

> Tablas de direccionamiento:

![image](https://github.com/user-attachments/assets/5ce54dd8-f101-4a53-a4a9-20fd5394909a)
![image](https://github.com/user-attachments/assets/7cba3c97-fb29-4ec6-b838-d3242f3f50e9)
![image](https://github.com/user-attachments/assets/18f95902-ef87-4fbf-a0eb-80e5614b2ed0)
![image](https://github.com/user-attachments/assets/0937e5bc-26ea-4241-b693-881bb91eae69)






