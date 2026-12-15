# 01 — pfSense and VLANs

**Status:** concluída. A FW01 (pfSense CE 2.9.2) está instalada, com a WAN e as 5 VLANs do lab configuradas, e as VLANs foram testadas a partir de um PC cliente (PC01).

---

## 1. Objective

Criar a firewall da Ondaverde (FW01), com pfSense CE, que é o router e a firewall de toda a rede. A FW01 liga a Internet (WAN) às 5 VLANs montadas no lab e é o gateway (.1) de cada uma.

---

## 2. VM Configuration

| Setting | Value |
|---|---|
| Name | FW01 |
| Hypervisor | Oracle VirtualBox |
| OS type | BSD / FreeBSD (64-bit) |
| RAM | 1024 MB |
| CPU | 1 |
| Disk | 16 GB (VDI, dinâmico) |
| EFI | Desativado |
| Installer | Netgate Installer v1.2 (AMD64 ISO) |
| Version | pfSense CE 2.9.2-RELEASE |

---

## 3. Network Adapters

No VirtualBox, cada VLAN é simulada com uma "Rede interna": um switch virtual isolado, em que só as VMs com o mesmo nome de rede comunicam entre si. A FW01 tem uma placa ligada a cada rede interna, por isso todo o tráfego entre VLANs tem de passar por ela.

| Adapter | pfSense | Attached to | Network | MAC | Role |
|---|---|---|---|---|---|
| NIC 1 | em0 | NAT | — | 08:00:27:1B:45:58 | WAN |
| NIC 2 | em1 | Internal Network | VLAN10 | 08:00:27:09:70:0B | Administrativo |
| NIC 3 | em2 | Internal Network | VLAN20 | 08:00:27:8C:A1:86 | Operacional |
| NIC 4 | em3 | Internal Network | VLAN30 | 08:00:27:66:F4:64 | TI |
| NIC 5 | em4 | Internal Network | VLAN40 | 08:00:27:41:4E:0F | Servidores |
| NIC 6 | em5 | Internal Network | VLAN50 | 08:00:27:81:37:A9 | DMZ |

Todas as placas usam o modelo Intel PRO/1000 MT Desktop (82540EM), que o pfSense identifica com o driver `em`.

---

## 4. Adapters 5 and 6

A interface gráfica do VirtualBox só permite configurar 4 placas de rede. As placas 5 e 6 foram configuradas pela linha de comandos, com a VM desligada.

**Adapter 5 (VLAN40)**
```powershell
.\VBoxManage.exe modifyvm "FW01" --nic5 intnet --intnet5 "VLAN40" --nictype5 82540EM
```

**Adapter 6 (VLAN50)**
```powershell
.\VBoxManage.exe modifyvm "FW01" --nic6 intnet --intnet6 "VLAN50" --nictype6 82540EM
```

- `modifyvm "FW01"`: altera as definições da VM FW01.
- `--nic5 intnet`: liga a placa 5 a uma rede interna.
- `--intnet5 "VLAN40"`: define o nome da rede interna.
- `--nictype5 82540EM`: define o modelo da placa.

---

## 5. Adapter Verification

**Command**
```powershell
.\VBoxManage.exe showvminfo "FW01" | findstr "NIC"
```

O resultado confirma as 6 placas ativas: a NIC 1 em NAT e as NIC 2 a 6 ligadas às redes internas VLAN10 a VLAN50.

![VM network adapters](../screenshots/01-pfsense/01-vm-network-adapters.png)

---

## 6. pfSense Installation

| Step | Choice |
|---|---|
| Edition | pfSense CE 2.9.2 |
| WAN | em0, DHCP (cliente) |
| LAN | em1, IP estático 10.10.10.1/24 |
| LAN DHCP server | Ativo, de 10.10.10.100 a 10.10.10.199 |
| File system | ZFS, stripe (1 disco: ada0, 16 GB) |
| Partition scheme | GPT |

O instalador reconheceu as 6 placas, com os mesmos MACs configurados no VirtualBox. A WAN foi identificada pelo MAC da NIC 1.

![Installer WAN selection](../screenshots/01-pfsense/02-installer-wan-selection.png)

A LAN (em1) foi configurada logo durante a instalação com os valores da VLAN 10 da Ondaverde: gateway `.1` e DHCP de `.100` a `.199`.

![Installer LAN setup](../screenshots/01-pfsense/03-installer-lan-setup.png)

No fim da instalação, o ISO foi removido da drive ótica virtual, para a VM arrancar a partir do disco.

---

## 7. FW01 Connectivity Tests

Testes feitos a partir da consola da FW01 (opção 7, Ping host).

**Ping por IP (ligação à Internet)**
```text
PING 8.8.8.8 (8.8.8.8): 56 data bytes
3 packets transmitted, 3 packets received, 0.0% packet loss
round-trip min/avg/max/stddev = 14.393/16.016/16.981/1.154 ms
```

**Ping por nome (resolução DNS)**
```text
PING google.com (172.217.20.238): 56 data bytes
3 packets transmitted, 3 packets received, 0.0% packet loss
round-trip min/avg/max/stddev = 12.502/13.011/13.485/0.402 ms
```

O primeiro teste confirma que a WAN tem acesso à Internet. O segundo confirma que a FW01 resolve nomes de domínio.

---

## 8. Interface Configuration

As placas em2 a em5 foram atribuídas na consola (opção 1, Assign Interfaces) e configuradas com IP estático (opção 2, Set interface(s) IP address).

| Interface | NIC | IPv4 (gateway) | VLAN | DHCP |
|---|---|---|---|---|
| WAN | em0 | 10.0.2.15/24 (DHCP) | Internet | Cliente |
| LAN | em1 | 10.10.10.1/24 | 10, Administrativo | .100 – .199 |
| OPT1 | em2 | 10.10.20.1/24 | 20, Operacional | .100 – .199 |
| OPT2 | em3 | 10.10.30.1/24 | 30, TI | .100 – .199 |
| OPT3 | em4 | 10.10.40.1/24 | 40, Servidores | Desativado |
| OPT4 | em5 | 10.10.50.1/24 | 50, DMZ | Desativado |

As VLANs 40 e 50 não têm servidor DHCP porque só alojam servidores, que usam IP fixo. Um servidor com IP variável (por exemplo, o DC01, que é o DNS da rede) poderia deixar de ser encontrado pelos outros equipamentos.

![pfSense console menu](../screenshots/01-pfsense/04-pfsense-console-menu.png)

---

## 9. VLAN Tests

Os testes foram feitos com o PC01, mudando a rede interna da sua placa no VirtualBox para simular a ligação a cada VLAN.

| Setting | Value |
|---|---|
| Name | PC01 |
| OS | Windows 11 Enterprise (avaliação, build 26300) |
| RAM / CPU | 4096 MB / 2 |
| Disk | 64 GB |
| Security | TPM 2.0, EFI e Secure Boot ativos |
| Network | 1 placa, só em rede interna (sem NAT) |
| Account | Conta local de administrador |

O PC01 não tem placa NAT: o acesso à Internet passa obrigatoriamente pela FW01.

### 9.1 VLAN 10 (Administrativo)

**Result**
```text
IPv4 Address . . . : 10.10.10.100
Subnet Mask  . . . : 255.255.255.0
Default Gateway  . : 10.10.10.1
DHCP Server  . . . : 10.10.10.1
DNS Servers  . . . : 10.10.10.1
```

O PC01 recebeu o primeiro IP do intervalo DHCP e respondeu com sucesso aos pings para o gateway (4/4) e para `google.com` (4/4).

O ping para o gateway devolveu `TTL=64` (valor inicial do FreeBSD, sem routers pelo meio). O ping para `google.com` devolveu `TTL=254`, um a menos do que o valor 255 com que o NAT do VirtualBox responde, o que indica que o tráfego passou por um router: a FW01.

![PC01 VLAN 10 test](../screenshots/01-pfsense/05-pc01-vlan10-test.png)

### 9.2 VLAN 20 (Operacional)

O PC01 recebeu o IP `10.10.20.100` e o gateway `10.10.20.1` por DHCP, mas o ping para o gateway falhou (0/4, `Request timed out`).

As interfaces OPT não têm regras de firewall por defeito, por isso todo o tráfego de entrada é bloqueado ("default deny"). O DHCP funciona porque o pfSense cria automaticamente as regras necessárias quando o servidor DHCP é ativado numa interface.

![PC01 VLAN 20 default deny](../screenshots/01-pfsense/06-pc01-vlan20-default-deny.png)

**Firewall log (FW01, opção 10, Filter Logs)**
```text
Dec 15 11:31:27 pfSense filterlog[39035]: 1,6,,1000000103,em2,match,block,in,4,0x0,,128,10837,0,none,1,icmp,60,10.10.20.100,10.10.20.1,request,1,340
```

| Field | Value | Meaning |
|---|---|---|
| Tracker | 1000000103 | Regra "Default deny" do pfSense |
| Interface | em2 | OPT1 (VLAN 20) |
| Action | block, in | Pacote bloqueado à entrada |
| TTL | 128 | Valor inicial típico do Windows |
| Protocol | icmp (request) | Ping |
| Source → Destination | 10.10.20.100 → 10.10.20.1 | PC01 → gateway da VLAN 20 |

Além do ping, os logs registaram vários pedidos DNS bloqueados (UDP e TCP para a porta 53) do PC01 para `10.10.20.1`. O DHCP indica a FW01 como servidor DNS, mas não existe nenhuma regra que permita esse tráfego.

![FW01 filter logs](../screenshots/01-pfsense/07-fw01-filter-logs-default-deny.png)

### 9.3 VLAN 40 (Servidores)

Sem servidor DHCP, o pedido de IP falhou (`unable to contact your DHCP server`) e o Windows atribuiu a si próprio um endereço APIPA (`169.254.212.211/16`), sem gateway.

![PC01 VLAN 40 no DHCP](../screenshots/01-pfsense/08-pc01-vlan40-no-dhcp.png)

### 9.4 Summary

| VLAN | DHCP | Ping to gateway | Result |
|---|---|---|---|
| 10 | ✅ 10.10.10.100 | ✅ | Acesso à Internet através da FW01 |
| 20 | ✅ 10.10.20.100 | ❌ bloqueado | Default deny (sem regras na OPT1) |
| 30 | — | — | Mesma configuração da VLAN 20; não testada separadamente |
| 40 | ❌ APIPA | — | Sem DHCP, como previsto para servidores |
| 50 | — | — | Mesma configuração da VLAN 40; não testada separadamente |

```text
 PC01 (VLAN 20) ──► em2 / OPT1 ──► Default deny ──► block
                                         │
                                         ▼
                              filterlog (Filter Logs)
```

---

## 10. Lab vs Real Network

Numa empresa real, a firewall teria uma única placa ligada a uma porta trunk 802.1Q de um switch, com uma subinterface por VLAN. No lab, cada VLAN usa uma placa e uma rede interna próprias. O resultado é equivalente: cada VLAN é um domínio de broadcast separado e o tráfego entre VLANs passa obrigatoriamente pela firewall.

```text
 PC (VLAN 10)                         Servidor (VLAN 40)
      │                                      ▲
      ▼                                      │
 Rede interna VLAN10 ──► FW01 (regras) ──► Rede interna VLAN40
```
