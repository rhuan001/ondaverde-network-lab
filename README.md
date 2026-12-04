# Ondaverde Network Lab

Rede empresarial segura para uma empresa fictícia, montada em VirtualBox: pfSense, VLANs, Active Directory, DNS, IIS, MariaDB, VPN e SIEM.

---

## 1. Overview

Este projeto simula a infraestrutura de rede da **Ondaverde Logística, Lda.**, uma empresa fictícia de transportes e armazenagem com 40 colaboradores. O objetivo é desenhar e montar de raiz uma rede segmentada, protegida por uma firewall, com os serviços que uma pequena empresa usa no dia a dia.

Cada fase é documentada à medida que é concluída, com as configurações e as evidências dos testes.

O desenho completo da empresa (departamentos, VLANs, Active Directory, matriz de acessos e políticas) está em [docs/00-company-design.md](docs/00-company-design.md).

---

## 2. Network Diagram

```text
                        Internet
                            │
                        WAN (NAT)
                            │
                    ┌───────┴───────┐
                    │     FW01      │
                    │  pfSense CE   │
                    └───────┬───────┘
       ┌───────────┬────────┼────────┬───────────┐
       │           │        │        │           │
    VLAN 10     VLAN 20  VLAN 30  VLAN 40     VLAN 50
     Admin      Operac     TI     Servers       DMZ
                                   DC01        WEB01
                                   DB01
                                   SIEM
```

Todo o tráfego entre VLANs passa pela FW01, e só passa o que as regras permitem.

---

## 3. Network Addressing

| VLAN | Name | Network | Gateway |
|---|---|---|---|
| 10 | Administrativo | 10.10.10.0/24 | 10.10.10.1 |
| 20 | Operacional | 10.10.20.0/24 | 10.10.20.1 |
| 30 | TI | 10.10.30.0/24 | 10.10.30.1 |
| 40 | Servidores | 10.10.40.0/24 | 10.10.40.1 |
| 50 | DMZ | 10.10.50.0/24 | 10.10.50.1 |
| — | VPN | 10.10.99.0/24 | — |

As VLANs 60 (Convidados) e 70 (IoT / Vigilância) estão desenhadas em [docs/00-company-design.md](docs/00-company-design.md), mas não são montadas no lab.

---

## 4. Lab Environment

**Hypervisor**
```text
Oracle VirtualBox
```

| VM | System | RAM | Segment |
|---|---|---|---|
| FW01 | pfSense CE | 1 GB | Todos os segmentos |
| DC01 | Windows Server 2022 (AD DS + DNS) | 2,5 GB | VLAN 40 |
| WEB01 | Windows Server 2022 (IIS) | 2,5 GB | VLAN 50 |
| DB01 | Debian + MariaDB | 1 GB | VLAN 40 |
| SIEM | Ubuntu + Splunk | 3 GB | VLAN 40 |
| PC01 | Windows 11 Enterprise | 4 GB | Muda de VLAN conforme o teste |

No VirtualBox, cada VLAN é simulada com uma "Rede interna" ligada a uma placa de rede da FW01.

---

## 5. Project Phases

| Phase | Topic | Status |
|---|---|---|
| 1 | pfSense and VLANs | 🔄 In progress |
| 2 | Firewall rules | ⏳ Planned |
| 3 | Active Directory | ⏳ Planned |
| 4 | DNS | ⏳ Planned |
| 5 | Group Policy (GPO) | ⏳ Planned |
| 6 | IIS (HTTP / HTTPS) | ⏳ Planned |
| 7 | Database (MariaDB) | ⏳ Planned |
| 8 | Remote access VPN (OpenVPN) | ⏳ Planned |
| 9 | Monitoring (Splunk) | ⏳ Planned |

---

## 6. Repository Structure

```text
ondaverde-network-lab/
├── README.md
├── docs/
│   ├── 00-company-design.md
│   ├── 01-pfsense-vlans.md
│   └── 02-firewall-rules.md
└── screenshots/
    └── 01-pfsense/
```

---

## 7. Security Notes

- Os backups de configuração do pfSense (`config.xml`) não são publicados, porque contêm hashes de passwords e, mais tarde, chaves da VPN.
- As passwords são ocultadas em todas as capturas de ecrã.
- Todos os endereços são privados e existem apenas no ambiente de laboratório.
