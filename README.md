#  Implementación de VPN Site-to-Site y Site-to-Client con FortiGate en GNS3
---
**Desarrollado por:** Robinson De Los Santos Santos
**Matrícula:** 20241252  
**Institución:** Instituto Tecnológico de las Américas (ITLA)

---
# VPN Site-to-Site
## 1. Topología y Direccionamiento
La red se compone de dos Firewalls FortiGate, un Router Cisco (ISP) y dos estaciones de trabajo (VPCS).

### Cuadro de Direccionamiento IP

| Dispositivo | Interfaz | Rol | Dirección IP | Gateway |
| :--- | :--- | :--- | :--- | :--- |
| **FortiGate-A** | Port 1 | WAN | 24.12.52.10/24 | 24.12.52.1 |
| **FortiGate-A** | Port 2 | LAN | 192.168.10.1/24 | N/A |
| **FortiGate-B** | Port 1 | WAN | 24.12.52.20/24 | 24.12.52.2 |
| **FortiGate-B** | Port 2 | LAN | 192.168.20.1/24 | N/A |
| **Router-ISP** | e0/0 | Gateway A | 24.12.52.1/24 | N/A |
| **Router-ISP** | e0/1 | Gateway B | 24.12.52.2/24 | N/A |
| **VPCS-A** | eth0 | Host A | 192.168.10.10/24 | 192.168.10.1 |
| **VPCS-B** | eth0 | Host B | 192.168.20.10/24 | 192.168.20.1 |

### Diagrama de la Red
<img width="864" height="502" alt="Captura de pantalla 2026-03-20 194611" src="https://github.com/user-attachments/assets/583320c5-99f1-4835-a9cc-e979b830a4e4" />


---

## 2. Configuraciones Utilizadas

### A. Configuración del Túnel IPsec (Fases 1 y 2)
Se utilizaron algoritmos de cifrado de grado industrial para asegurar el túnel.
- **Cifrado:** AES-256
- **Autenticación:** SHA-256
- **Diffie-Hellman:** Grupo 14

!<img width="839" height="142" alt="image" src="https://github.com/user-attachments/assets/b45a8930-3e8b-4ab0-a27d-09090ed91b91" />

> *Validación de los parámetros de seguridad y la IP del Peer remoto (`show vpn ipsec phase1-interface`).*

### B. Políticas de Firewall e Inspección
Para permitir el flujo de datos, se crearon políticas bidireccionales que permiten el tráfico desde la red local hacia el túnel y viceversa.

<img width="459" height="367" alt="image" src="https://github.com/user-attachments/assets/90bf0c48-21a2-4f55-8416-9df60d50ae04" />

> *Vista de las reglas que permiten el tráfico LAN -> VPN y VPN -> LAN (`show firewall policy`).*

### C. Enrutamiento Estático
Se configuraron rutas específicas para que cada FortiGate sepa que la red remota se alcanza a través de la interfaz virtual del túnel.

<img width="364" height="169" alt="image" src="https://github.com/user-attachments/assets/db878778-1d8f-4c69-be6d-3ac620e38dcb" />

> *Configuración de la ruta hacia la subred de la sucursal opuesta (`show router static`).*

---

## 3. Pruebas de Conectividad y Validación

### Verificación del Estado del Túnel
Utilizamos el CLI de FortiOS para confirmar que el túnel está establecido y operando correctamente.

<img width="681" height="45" alt="image" src="https://github.com/user-attachments/assets/76868b64-9709-490c-9a1d-80ab9c2a38f8" />

> *El túnel se encuentra en estado UP con tráfico de subida y bajada activo (`get vpn ipsec tunnel summary`).*

### Prueba de Trazado de Ruta (Trace-route)
La prueba definitiva se realiza enviando tráfico ICMP desde la **VPCS-A** hacia la **VPCS-B**.

<img width="591" height="91" alt="image" src="https://github.com/user-attachments/assets/6fbf8f62-e356-4da1-8a6b-65d6e2349c93" />

> *El trazado muestra solo dos saltos: el gateway local y el destino final. El Router ISP es invisible, validando el encapsulamiento exitoso de la VPN.*

---

## 4. Conclusiones
La implementación exitosa de este laboratorio demuestra cómo la tecnología VPN Site-to-Site permite extender una red corporativa de manera segura a través de infraestructuras no confiables. El uso de FortiGate facilita no solo la creación del túnel, sino la inspección profunda de este tráfico, permitiendo aplicar políticas de Zero Trust sobre la información cifrada.




# VPN Client-to-Site


# Proyecto: Implementación de VPN IPsec y Enrutamiento NAT con FortiGate

**Autor:** Robinson
**Matrícula:** 20241252
**Institución:** Instituto Tecnológico de las Américas (ITLA)

---

## 1. Objetivo de la Red
El objetivo principal de esta topología es establecer un túnel VPN IPsec seguro para acceso remoto desde un equipo cliente (Windows 10) hacia una red LAN corporativa protegida por un firewall FortiGate. 

Adicionalmente, se implementa enrutamiento y **NAT Overload (PAT)** en un router Cisco perimetral para proveer salida a internet a la máquina virtual, y se configura **Split Tunneling** en el FortiGate para garantizar que el cliente mantenga su conexión a internet sin que el túnel VPN secuestre su tráfico de navegación pública.

---

## 2. Topología y Direccionamiento

<img width="1013" height="649" alt="Captura de pantalla 2026-03-20 192749" src="https://github.com/user-attachments/assets/6ed60da4-5dfe-4170-81ef-9910baf37787" />

*(Nota para Robinson: Pon aquí la imagen donde se ve todo tu diseño de GNS3 con las nubes y el FortiGate).*

La red está segmentada de la siguiente manera:

### Direccionamiento IP y Dispositivos
| Dispositivo | Interfaz | Dirección IP | Propósito |
| :--- | :--- | :--- | :--- |
| **Router (R1)** | `f0/0` (LAN/Cliente) | `24.12.52.5/30` | Puerta de enlace del cliente remoto. |
| | `g1/0` (Hacia WAN FortiGate)| `24.12.52.2/30` | Enlace de tránsito hacia el Firewall. |
| | `g2/0` (Hacia NAT Cloud) | `DHCP` | Salida a Internet público (NAT Outside). |
| **FortiGate** | `port1` (WAN) | `24.12.52.1/30` | Extremo del túnel VPN. |
| | `port3` (LAN Corporativa)| `24.12.52.65/27` | Puerta de enlace de la red protegida. |
| **Windows 10** | `Ethernet0` | `24.12.52.6/30` | Equipo remoto intentando acceder a la LAN. |
| **PC2 (VPCS)** | `e0` | `24.12.52.66/27` | Host destino dentro de la LAN protegida. |

### Parámetros de la VPN IPsec (Dial-up)
* **Modo:** Aggressive
* **Cifrado (Fase 1 y 2):** DES
* **Autenticación (Fase 1 y 2):** SHA1
* **Diffie-Hellman Group:** 2
* **Pool de IP Virtuales:** `10.10.20.1 - 10.10.20.10`

---

## 3. Pruebas de Funcionamiento y Evidencias

### A. IP Virtual y Split Tunneling (Conectividad a Internet)
<img width="734" height="272" alt="image" src="https://github.com/user-attachments/assets/89efa669-9987-4ee4-8b09-ca786245e748" />

*(Nota para Robinson: Pon aquí la captura de tu CMD donde salen el ping a Google y el comando ipconfig juntos).*

**Explicación:** En esta captura comprobamos dos puntos vitales. Primero, mediante el comando `ipconfig`, observamos que el FortiGate autenticó al usuario remoto y le asignó correctamente la IP virtual `10.10.20.1` en el adaptador PPP. Segundo, mediante el `ping 8.8.8.8`, demostramos que el Split Tunneling está activo: el equipo navega por internet usando el NAT de R1 sin que el tráfico se vaya por el túnel corporativo.

### B. Conectividad Segura LAN y Enrutamiento IPsec (Traceroute)
<img width="646" height="145" alt="image" src="https://github.com/user-attachments/assets/0aa3bdb0-ae01-4843-80dd-d723aeac03db" />

*(Nota para Robinson: Pon aquí la captura donde haces el ping a la 24.12.52.66 y luego el tracert a la misma IP).*

**Explicación:** El comando `ping 24.12.52.66` demuestra que las políticas de firewall en el FortiGate permiten exitosamente el tráfico desde la VPN hacia la LAN. Además, el `tracert 24.12.52.66` es la evidencia definitiva de la encapsulación IPsec: el paquete salta directamente al FortiGate (`24.12.52.1`), enmascarando el paso por el Router R1 debido al cifrado del túnel, hasta alcanzar el host destino.

---

## 4. Evidencias Adicionales de Infraestructura (Router R1)

Para garantizar la viabilidad del proyecto, se verificaron los procesos internos del router de borde.

### A. Tabla de Traducción NAT (PAT)
<img width="586" height="143" alt="image" src="https://github.com/user-attachments/assets/3610f25e-9f6b-4e52-95eb-3b0c24a1f322" />

*(Nota para Robinson: Pon aquí la captura de fondo negro donde se ve el comando "show ip nat translations").*

**Explicación:** El router está aplicando correctamente la sobrecarga (Overload) para las direcciones internas de la red, traduciendo los paquetes ICMP hacia la IP dinámica de la interfaz de salida externa.

### B. Tabla de Enrutamiento
<img width="612" height="340" alt="image" src="https://github.com/user-attachments/assets/6d15bb5e-4998-4c61-9775-95a4b74240d8" />

*(Nota para Robinson: Pon aquí la captura donde ejecutaste "show ip route").*

**Explicación:** Se confirma que el router posee su ruta estática por defecto (`Gateway of last resort`) apuntando hacia internet, junto con las redes locales directamente conectadas que permiten la comunicación entre el FortiGate y el equipo cliente.

---

## 5. Configuraciones Utilizadas

### Enrutamiento y NAT en Cisco R1
```cisco
interface g2/0
 ip address dhcp
 ip nat outside
 no shutdown

interface f0/0
 ip nat inside
interface g1/0
 ip nat inside

access-list 1 permit any
ip nat inside source list 1 interface g2/0 overload
