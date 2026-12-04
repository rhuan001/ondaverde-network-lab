# 00 — Company Design

Antes de montar qualquer máquina, foi definida a empresa que a rede vai servir. As VLANs, o Active Directory e as regras da firewall saem desta estrutura. A empresa é fictícia.

---

## 1. Company Profile

| Field | Value |
|---|---|
| Name | Ondaverde Logística, Lda. |
| Sector | Transportes e armazenagem |
| Size | 40 colaboradores, numa sede com escritório e armazém |
| Internal domain | ondaverde.local |
| Sensitive data | Dados pessoais e salários (RH), faturação (Financeiro) e dados de clientes (Comercial), todos abrangidos pelo RGPD |

---

## 2. Departments

| Department | People | Role | Data handled | VLAN |
|---|---|---|---|---|
| Direção | 3 | Gere a empresa | Contratos e estratégia | 10 |
| Financeiro | 4 | Faturação e pagamentos | Faturas e dados bancários de fornecedores | 10 |
| Recursos Humanos | 3 | Contratações e salários | Dados pessoais e salários | 10 |
| Comercial | 8 | Vendas e apoio a clientes | Dados de clientes | 20 |
| Operações | 18 | Armazém, expedição e frota | Encomendas e stocks | 20 |
| TI | 4 | Gere a rede, os servidores e a segurança | Acessos de administração | 30 |
| Visitantes | — | Wi-Fi de convidados | Nenhum | 60 |

---

## 3. VLANs and Addressing

| VLAN | Name | Network | Who / What | In the lab |
|---|---|---|---|---|
| 10 | Administrativo | 10.10.10.0/24 | Direção, Financeiro e RH | Sim |
| 20 | Operacional | 10.10.20.0/24 | Comercial e Operações | Sim |
| 30 | TI | 10.10.30.0/24 | Equipa de TI | Sim |
| 40 | Servidores | 10.10.40.0/24 | DC01 (.10), DB01 (.20), SIEM (.30) | Sim |
| 50 | DMZ | 10.10.50.0/24 | WEB01 (.10) | Sim |
| 60 | Convidados | 10.10.60.0/24 | Visitantes, só com acesso à Internet | Só documentada |
| 70 | IoT / Vigilância | 10.10.70.0/24 | Câmaras do armazém: só comunicam com o gravador (NVR), sem Internet; só a VLAN de TI as gere | Só documentada |
| — | VPN | 10.10.99.0/24 | Teletrabalho | Sim |

**Gateway**
```text
.1 em cada rede (FW01)
```

**DHCP range (postos de trabalho)**
```text
.100 – .199
```

**Servidores**
```text
IP fixo
```

**DNS**
```text
10.10.40.10 (DC01)
```

O DC01 resolve os nomes do domínio `ondaverde.local` e encaminha os restantes pedidos para a Internet.

No lab, um único PC de teste (PC01) muda de VLAN para validar as regras de cada departamento.

---

## 4. Active Directory Structure

```text
ondaverde.local
├── OU Utilizadores
│   ├── Direcao
│   ├── Financeiro
│   ├── RH
│   ├── Comercial
│   ├── Operacoes
│   └── TI
├── OU Computadores
│   ├── Administrativo
│   └── Operacional
├── OU Servidores
└── OU Grupos
```

- Um grupo por departamento (GG_Direcao, GG_Financeiro, GG_RH, GG_Comercial, GG_Operacoes, GG_TI) e um grupo GG_VPN para quem pode usar a VPN.
- Cada departamento tem uma pasta partilhada, acessível apenas ao grupo desse departamento. Numa empresa real ficariam num servidor de ficheiros próprio (FS01); no lab ficam no DC01, para poupar RAM.
- A equipa de TI usa duas contas: uma normal para o dia a dia e uma de administrador apenas para tarefas de administração.

---

## 5. Naming Conventions

| Object | Rule | Example |
|---|---|---|
| Users | nome.apelido | ana.silva |
| Admin accounts | adm.nome.apelido | adm.rui.costa |
| Computers | PC-departamento-número | PC-FIN-01 |
| Servers | função + número | DC01, WEB01, DB01 |
| Groups | GG_departamento | GG_Financeiro |

---

## 6. Access Matrix

| Who | Internet | Internal site (HTTPS) | Shared folders | Server admin | VPN |
|---|---|---|---|---|---|
| Direção | Sim | Sim | Só a da Direção | Não | Sim |
| Financeiro | Sim | Sim | Só a do Financeiro | Não | Não |
| Recursos Humanos | Sim | Sim | Só a de RH | Não | Não |
| Comercial | Sim | Sim | Só a do Comercial | Não | Sim |
| Operações | Sim | Sim | Só a de Operações | Não | Não |
| TI | Sim | Sim | Só a de TI | Sim, com a conta de administrador e só a partir da VLAN 30 | Sim |
| Visitantes | Sim | Não | Não | Não | Não |

---

## 7. Security Policies

- **Passwords:** mínimo de 12 caracteres, sem reutilizar as últimas 5.
- **Account lockout:** após 5 tentativas falhadas, a conta fica bloqueada durante 15 minutos.
- **Least privilege:** cada grupo só acede ao que a matriz de acessos permite.
- **Logging:** a firewall e os servidores enviam os logs para o SIEM.
- **Backups:** regra 3-2-1 (documentada, não montada no lab).
- **RGPD:** os dados de RH, do Financeiro e de clientes só são acessíveis ao respetivo departamento.
