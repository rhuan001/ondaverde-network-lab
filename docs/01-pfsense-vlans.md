# 01 — pfSense and VLANs

**Status:** em curso. Concluídas a criação da VM FW01, a configuração das 6 placas de rede e a instalação do pfSense com a WAN e a LAN (VLAN 10); falta configurar as interfaces das VLANs 20 a 50.

---

## 1. Objective

Criar a firewall da Ondaverde (FW01), com pfSense CE, que vai ser o router e a firewall de toda a rede. A FW01 liga a Internet (WAN) às 5 VLANs montadas no lab e é o gateway (.1) de cada uma.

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

## 5. Verification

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

**Result**
```text
WAN (wan) -> em0 -> v4/DHCP4: 10.0.2.15/24
LAN (lan) -> em1 -> v4: 10.10.10.1/24
```

---

## 7. Connectivity Tests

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

```text
 FW01 ──► em0 (10.0.2.15) ──► NAT VirtualBox (gateway) ──► Internet
                                                              │
                                                              ▼
                                                 8.8.8.8 / google.com
```

---

## 8. Lab vs Real Network

Numa empresa real, a firewall teria uma única placa ligada a uma porta trunk 802.1Q de um switch, com uma subinterface por VLAN. No lab, cada VLAN usa uma placa e uma rede interna próprias. O resultado é equivalente: cada VLAN é um domínio de broadcast separado e o tráfego entre VLANs passa obrigatoriamente pela firewall.

```text
 PC (VLAN 10)                         Servidor (VLAN 40)
      │                                      ▲
      ▼                                      │
 Rede interna VLAN10 ──► FW01 (regras) ──► Rede interna VLAN40
```
