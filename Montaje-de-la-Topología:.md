Organización de los racks:
* 1. Rack 1 (Intranet BOG):
 > Dispositivos agregados:
 > > Router R1_BOG con módulo WIC-2T para puertos seriales (Serial 0/0/0 y Serial 0/0/1).
 > > Switches: SW1_Intranet, SW2_Intranet y SW3_Intranet.
 > > Servidor: DHCP_Server.
* 2. Rack 2 (Intranet MAD):
 > Dispositivos agregados:
 > > Router R2_ESP con módulo WIC-2T (Serial 0/0/0).
 > > Multilayer Switch 3560.
 > > Switches: SW4_Intranet y SW5_Intranet.
* 3. Rack 3 (INTERNET):
 > Dispositivos agregados:
 > > Routers: ISP_BOG, ISP_NET, ISP_FL y ISP_ESP, cada uno con dos módulos WIC-2T para puertos seriales (Serial 0/0/0, Serial 0/0/1 y Serial 0/1/0).
* 4. Rack 4 (Zona DMZ):
 > Switch: SW_DMZ.
 > Servidores: Web_Server, DNS Server y Tracker Server.
* 5. Sala de Redes:
 > Dispositivos finales: Printer 2 y Printer 3, conectados mediante cableado estructurado (cables amarillos para identificar las impresoras).

Esquema de direccionamiento:
> - Conexión de los cables según las interfaces indicadas en las tablas de direccionamiento
> - Utilización de los Patch Panels de Interconexión para conectar diferentes redes y dispositivos finales.


