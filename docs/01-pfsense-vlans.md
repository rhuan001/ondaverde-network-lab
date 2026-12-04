# 01 — pfSense and VLANs

**Status:** em curso. Concluída a criação da VM FW01 e das 6 placas de rede; falta a instalação do pfSense e a configuração das interfaces.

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

---

## 3. Network Adapters

No VirtualBox, cada VLAN é simulada com uma "Rede interna": um switch virtual isolado, em que só as VMs com o mesmo nome de rede comunicam entre si. A FW01 tem uma placa ligada a cada rede interna, por isso todo o tráfego entre VLANs tem de passar por ela.

| Adapter | Attached to | Network | MAC | Role |
|---|---|---|---|---|
| NIC 1 | NAT | — | 08:00:27:1B:45:58 | WAN |
| NIC 2 | Internal Network | VLAN10 | 08:00:27:09:70:0B | Administrativo |
| NIC 3 | Internal Network | VLAN20 | 08:00:27:8C:A1:86 | Operacional |
| NIC 4 | Internal Network | VLAN30 | 08:00:27:66:F4:64 | TI |
| NIC 5 | Internal Network | VLAN40 | 08:00:27:41:4E:0F | Servidores |
| NIC 6 | Internal Network | VLAN50 | 08:00:27:81:37:A9 | DMZ |

Todas as placas usam o modelo Intel PRO/1000 MT Desktop (82540EM), reconhecido pelo pfSense.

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

## 6. Lab vs Real Network

Numa empresa real, a firewall teria uma única placa ligada a uma porta trunk 802.1Q de um switch, com uma subinterface por VLAN. No lab, cada VLAN usa uma placa e uma rede interna próprias. O resultado é equivalente: cada VLAN é um domínio de broadcast separado e o tráfego entre VLANs passa obrigatoriamente pela firewall.

```text
 PC (VLAN 10)                         Servidor (VLAN 40)
      │                                      ▲
      ▼                                      │
 Rede interna VLAN10 ──► FW01 (regras) ──► Rede interna VLAN40
```
