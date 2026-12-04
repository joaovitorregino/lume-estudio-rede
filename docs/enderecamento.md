# Plano de endereçamento IP e segmentação: Lume Estúdio

## 1. Segmentação (VLANs)

| VLAN | Nome | Quem usa | Wi-Fi associado |
|---|---|---|---|
| 10 | Administrativo | Direção e atendimento (4 PCs e impressora) | (nenhum) |
| 20 | Produção | Edição (5 workstations) e captação (3 notebooks) | SSID **Lume-Interno** |
| 30 | Servidores e gerência | NAS, serviços Docker, switch e AP | (nenhum) |
| 40 | Visitantes | Clientes na recepção e no estúdio | SSID **Lume-Visitantes** |

## 2. Convenção de endereços (igual em todas as VLANs)

| Último octeto | Uso |
|---|---|
| .1 | Gateway (roteador/firewall) |
| .2 a .20 | IPs fixos (equipamentos e servidores) |
| .100 a .200 | Faixa DHCP |
| .201 a .254 | Reserva de crescimento |

Máscara de todas as redes: **255.255.255.0 (/24)**, com 254 hosts por rede. O espaço é bem maior que
os 12 usuários atuais, o que atende ao crescimento exigido e deixa o plano fácil de explicar.

## 3. Tabela por VLAN

| VLAN | Rede | Máscara | Gateway | Faixa DHCP | IPs fixos |
|---|---|---|---|---|---|
| 10 | 192.168.10.0/24 | 255.255.255.0 | 192.168.10.1 | .100 a .200 | Impressora: .5 |
| 20 | 192.168.20.0/24 | 255.255.255.0 | 192.168.20.1 | .100 a .200 | (nenhum) |
| 30 | 192.168.30.0/24 | 255.255.255.0 | 192.168.30.1 | (IPs fixos) | ver tabela 4 |
| 40 | 192.168.40.0/24 | 255.255.255.0 | 192.168.40.1 | .100 a .200 | (nenhum) |

Distribuição por setor: Administrativo usa a VLAN 10, Captação e Edição usam a VLAN 20 e os
visitantes usam a VLAN 40.

## 4. Servidores e equipamentos de rede (VLAN 30)

| Nome | IP | Função | Implementação |
|---|---|---|---|
| gateway.lume.local | 192.168.30.1 | Gateway da VLAN | Roteador/firewall |
| switch.lume.local | 192.168.30.2 | Gerência do switch | Equipamento físico |
| ap.lume.local | 192.168.30.3 | Gerência do Access Point | Equipamento físico |
| dns.lume.local | 192.168.30.10 | DNS | **Container Docker** (dnsmasq) |
| arquivos.lume.local | 192.168.30.11 | NAS (projetos de foto e vídeo) | Equipamento físico |
| intranet.lume.local | 192.168.30.20 | Servidor Web da intranet | **Container Docker** (Nginx) |
| dhcp.lume.local | 192.168.30.30 | DHCP | Container Docker (extra) |

## 5. Como o DHCP atende as VLANs

Em produção, um único servidor DHCP (192.168.30.30) atende as VLANs 10, 20 e 40. O roteador de cada
VLAN atua como **DHCP relay** (`ip helper-address 192.168.30.30`) e repassa os pedidos. O servidor
escolhe o escopo pela rede de origem.

No laboratório Docker, o DHCP é demonstrado numa rede isolada que simula a VLAN 20 (192.168.20.0/24):
o container `lume-dhcp` (192.168.20.2) entrega a faixa .100 a .200, com gateway 192.168.20.1 e DNS
192.168.30.10.

## 6. Política de acesso entre VLANs

| Origem | Destino | Permitido |
|---|---|---|
| VLAN 10, 20 | VLAN 30 | DNS (53), Web (80 e 443), arquivos/NAS (SMB 445), DHCP (67 e 68) |
| VLAN 10 | Gerência (switch, AP) | Sim, somente a direção |
| VLAN 10, 20 | Internet | Sim, com NAT |
| VLAN 40 (visitantes) | Internet | Sim, somente |
| VLAN 40 | VLAN 10, 20, 30 | **Bloqueado** |
| VLAN 10 e 20 entre si | | Bloqueado por padrão (o NAS é o ponto de troca de arquivos) |
