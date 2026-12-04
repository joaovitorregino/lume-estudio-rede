# Caracterização da empresa e requisitos: Lume Estúdio Audiovisual

## 1. Empresa

| Item | Descrição |
|---|---|
| Nome | Lume Estúdio Audiovisual Ltda. (fantasia: Lume Estúdio) |
| Segmento | Prestação de serviços de fotografia e vídeo |
| Porte | Pequena empresa, 12 colaboradores, cerca de 120 m² |

**Atividades desenvolvidas:** ensaios fotográficos, fotografia de eventos e de produtos, produção de
vídeos institucionais e publicitários, edição e pós-produção, e entrega do material aos clientes por
galeria e links online.

## 2. Colaboradores e setores

| Setor | Funcionários | Função |
|---|---|---|
| Administrativo (Direção e Atendimento) | 4 | Direção, orçamentos, agenda, financeiro e atendimento a clientes |
| Captação | 3 | Fotógrafos e cinegrafistas, que descarregam cartões e preparam o material bruto |
| Edição e Pós-produção | 5 | Edição de vídeo, tratamento de fotos e finalização |
| **Total** | **12** | |

Espaços físicos: recepção e administrativo, sala de edição, sala de captação, estúdio (set de
fotografia e vídeo), copa e sala técnica com o rack.

## 3. Levantamento de necessidades de conectividade e comunicação

- **Armazenamento centralizado:** fotos e vídeos em alta resolução ocupam muito espaço. Um servidor
  NAS compartilha os projetos entre captação e edição.
- **Velocidade interna de 1 Gbps** entre as estações de edição e o NAS, para abrir arquivos grandes.
- **Internet de fibra de 300 Mbps** para enviar entregas aos clientes e usar serviços em nuvem.
- **Wi-Fi para funcionários** (notebooks da captação) e **Wi-Fi separado para clientes**, que ficam
  na recepção e no estúdio.
- **Impressora de rede** compartilhada no administrativo.
- **Serviços internos:** DNS para acessar os servidores por nome, DHCP para configuração automática
  e uma intranet (página web interna) com informações do estúdio.
- **Segurança:** visitantes isolados da rede interna, e controle do que cada setor acessa.

## 4. Requisitos

**Funcionais**
- RF-01: todos os setores acessam a Internet.
- RF-02: captação e edição acessam o servidor de arquivos (NAS).
- RF-03: os servidores são acessados por nome (DNS) e os computadores recebem IP automaticamente (DHCP).
- RF-04: a intranet fica disponível em servidor web interno.
- RF-05: o Wi-Fi de visitantes dá acesso somente à Internet.
- RF-06: a impressora é compartilhada no setor administrativo.

**Não funcionais**
- RNF-01: cabeamento estruturado UTP Cat6, topologia em estrela a partir da sala técnica.
- RNF-02: velocidade mínima de 1 Gbps na rede local.
- RNF-03: segmentação em VLANs, com firewall entre elas.
- RNF-04: crescimento de pelo menos 30% sem trocar a estrutura principal (por isso há pontos de
  reserva e redes /24 com folga).
- RNF-05: equipamentos críticos protegidos por nobreak.

## 5. Equipamentos necessários

| Equipamento | Qtd | Uso |
|---|---|---|
| Roteador/firewall | 1 | Saída para a Internet, NAT e regras entre VLANs |
| Switch gerenciável 24 portas PoE, Gigabit | 1 | Núcleo da rede, VLANs e alimentação do AP |
| Access Point Wi-Fi 6 | 1 | Wi-Fi interno e de visitantes |
| Servidor NAS (arquivos) | 1 | Armazenamento dos projetos |
| Servidor Docker (DNS, Web e DHCP) | 1 | Serviços de rede em containers |
| Patch panel 24 portas Cat6 | 1 | Organização do cabeamento |
| Rack de parede 9U | 1 | Sala técnica |
| Nobreak 1500 VA | 1 | Proteção elétrica |
| Computadores de edição (workstations) | 5 | Setor de edição |
| Computadores do administrativo | 4 | Direção e atendimento |
| Notebooks de captação | 3 | Fotógrafos e cinegrafistas |
| Impressora de rede | 1 | Administrativo |

## 6. Pontos de rede (esquema físico)

| Local | Pontos |
|---|---|
| Administrativo (4 PCs + impressora) | 5 |
| Edição | 6 (5 estações + 1 reserva) |
| Captação | 3 |
| Estúdio | 2 |
| Access Point | 1 |
| **Total ativo** | **17** |
| Reserva (crescimento) | 3 |
| **Total no patch panel** | **20 de 24 portas** |
