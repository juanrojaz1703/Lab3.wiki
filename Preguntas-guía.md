1. ¿Cuántas subredes se requieren?
> - Para Intranet BOG, se requieren 4 subredes (VLAN 10 (Guest), VLAN 20 (Internal), VLAN 30 / (Server, Printer), VLAN 99 (Native)) 
> - Para Intranet MAD, se requieren 4 subredes (VLAN 10 (Guest), VLAN 20 (Internal), VLAN 30 / (Server, Printer), VLAN 99 (Native)) 
> - DMZ & ISP_BOG links 
> - INTERNET 
> - ISP_ESP link 
2. ¿Cuántos dispositivos/hosts requiere una subred?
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
* ¿Qué partes de la red usarán IPs privadas y cuáles públicas? 
> IPv6 no tiene direcciones públicas o privadas, así que las redes basadas en IPv6 no tendrán esta distinción. 
