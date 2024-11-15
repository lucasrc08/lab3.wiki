### Preguntas

Los usuarios invitados que ingresen a la Intranet Madrid deben tener restringido el acceso a la página web por HTTPs (puerto 443) y acceder por HTTP (puerto 80). Finalmente, los usuarios de la empresa en la Intranet Madrid sólo deben acceder al servidor Web por el puerto 443. ¿Qué servicio de red se debe configurar?
* Mediante access lists configuradas de la siguiente manera
![image](https://github.com/user-attachments/assets/34c27815-6495-467d-876f-ecc3cb2464c0)
![image](https://github.com/user-attachments/assets/be831f53-ea50-47b8-b601-c3efcc26115a)
 

Las intranets Bogotá y Madrid se interconectan de forma segura a través de INTERNET implementada completamente en IPv4. ¿Qué servicio(s) de migración se debe(n) implementar para permitir el acceso al servidor Web instalado en el DMZ configurado completamente en IPv6? ¿Qué servicios se deben configurar para tener una comunicación segura entre las Intranets?

Se requiere implementar tunelling para interconectar de forma seguro el accesso a direcciones IPV6
![image](https://github.com/user-attachments/assets/134a8d62-7e7f-4854-9c18-3a5961dea820)
![image](https://github.com/user-attachments/assets/c39d02c8-fa9c-4ef1-b3ac-9d1b0c25cdbf)


Si requiere algún servicio adicional para el funcionamiento correcto de la red empresarial, presente y 
justifique el servicio requerido.

No se requiere ningún servicio adicional para el funcionamiento correcto de la red empresarial. Los servicios actuales han sido configurados y optimizados para cubrir todas las necesidades operativas de la red, asegurando un rendimiento y seguridad adecuados sin la necesidad de implementar servicios adicionales.


### Descripción del proceso

Se desarrolló un esquema de direccionamiento IPv6 e IPv4 eficiente para cada subred, asignado según los requisitos del laboratorio. La topología de red fue implementada en Cisco Packet Tracer utilizando routers 2811, switches 2960 y un Switch Multicapa (MLSW) 3650 en la Intranet de Madrid. Se configuraron DHCP para IPv4 y SLAAC para IPv6, asegurando la asignación automática de direcciones IP. Se aplicaron listas de control de acceso (ACLs) para regular el acceso web de los usuarios, permitiendo HTTPS (puerto 443) y restringiendo HTTP (puerto 80) según el tipo de usuario y la ubicación.

Para la comunicación inter-VLAN, se crearon VLANs y enlaces Trunk (IEEE 802.1q), y se configuraron OSPF y OSPFv3 para enrutamiento. La interconexión segura entre las Intranets de Bogotá y Madrid se logró mediante un túnel VPN IPsec. Además, se implementó SNMP para la gestión de red, con acceso limitado a PCs internos. Finalmente, se desarrolló una aplicación de monitoreo remoto que envía datos de temperatura y frecuencia del CPU desde la Intranet de Bogotá al servidor en el DMZ y visualiza la información en la Intranet de Madrid, permitiendo la supervisión en tiempo real.


