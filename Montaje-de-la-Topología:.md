# Organización de los racks:
- Rack 1 (Intranet BOG):
 > Dispositivos agregados:
 > > Router R1_BOG con módulo WIC-2T para puertos seriales (Serial 0/0/0 y Serial 0/0/1).
 > > Switches: SW1_Intranet, SW2_Intranet y SW3_Intranet.
 > > Servidor: DHCP_Server.
- Rack 2 (Intranet MAD):
 > Dispositivos agregados:
 > > Router R2_ESP con módulo WIC-2T (Serial 0/0/0).
 > > Multilayer Switch 3560.
 > > Switches: SW4_Intranet y SW5_Intranet.
- Rack 3 (INTERNET):
 > Dispositivos agregados:
 > > Routers: ISP_BOG, ISP_NET, ISP_FL y ISP_ESP, cada uno con dos módulos WIC-2T para puertos seriales (Serial 0/0/0, Serial 0/0/1 y Serial 0/1/0).
- Rack 4 (Zona DMZ):
 > Switch: SW_DMZ.
 > Servidores: Web_Server, DNS Server y Tracker Server.
- Sala de Redes:
 > Dispositivos finales: Printer 2 y Printer 3, conectados mediante cableado estructurado (cables amarillos para identificar las impresoras).
# Esquema de direccionamiento:
- Conexión de los cables según las interfaces indicadas en las tablas de direccionamiento
- Utilización de los Patch Panels de Interconexión para conectar diferentes redes y dispositivos finales.
# Configuración de los switches:
- Los puertos se asignan de acuerdo a las VLANs
 > SW1_Intranet: Solo puertos para VLAN 99 (dispositivos intermedios). 
 > SW2_Intranet: Asignación de puertos:
 > > Fa0/1-5: VLAN 99
 > > Fa0/6-12: VLAN 10
 > > Fa0/13-19: VLAN 20
 > > Fa0/20-24: VLAN 30
 > Multilayer Switch0 y otros switches siguen una configuración similar para escalabilidad y enrutamiento
# Selección de routers DCE/DTE: 
- Los routers se conectan sin los Patch Panels de Interconexión, ya que solo soportan cables UTP.
- La jerarquía del ISP define la selección del router DCE (el más cercano a la red principal del ISP). Ejemplo: En la conexión ISP_BOG y R1_BOG, ISP_BOG es el router DCE.
# Topologia:
![image](https://github.com/user-attachments/assets/aa6430f6-a0b9-4167-aa09-9a4621ed95c6)



