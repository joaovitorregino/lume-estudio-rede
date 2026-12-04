# Lume Estúdio: Infraestrutura e Serviços de Rede (AED Redes de Computadores II)

Projeto de rede LAN corporativa para o **Lume Estúdio Audiovisual**, estúdio de fotografia e vídeo
com 12 colaboradores. O projeto planeja a infraestrutura (esquemas físico e lógico, VLANs e
endereçamento IP) e implementa serviços de rede em **containers Docker**.

## 1. Visão geral

| Item | Onde está |
|---|---|
| Caracterização da empresa, requisitos e equipamentos | [`docs/empresa.md`](docs/empresa.md) |
| Diagramas físico e lógico | `diagramas/lume-estudio.drawio` (abrir em app.diagrams.net) e imagens PNG exportadas |
| Plano de endereçamento IP e segmentação | [`docs/enderecamento.md`](docs/enderecamento.md) |
| Serviços com Docker | `docker-compose.yml`, `dnsmasq/`, `web/` |
| Evidências (prints) | `evidencias/` |

## 2. Serviços implementados

| Serviço | Container | IP | Rede Docker (simula) |
|---|---|---|---|
| DNS (dnsmasq), domínio `lume.local` | lume-dns | 192.168.30.10 | servidores (VLAN 30) |
| Servidor Web (Nginx), intranet | lume-web | 192.168.30.20 | servidores (VLAN 30) |
| Cliente de teste | lume-cliente | 192.168.30.50 | servidores (VLAN 30) |
| DHCP (dnsmasq), **extra** | lume-dhcp | 192.168.20.2 | lan_producao (VLAN 20) |

## 3. Estrutura do repositório

```
lume-estudio-rede/
├── docker-compose.yml
├── dnsmasq/
│   ├── Dockerfile      # imagem Alpine + dnsmasq
│   ├── dns.conf        # configuração do DNS
│   └── dhcp.conf       # configuração do DHCP
├── web/html/index.html # página da intranet
├── docs/
│   ├── empresa.md
│   └── enderecamento.md
├── diagramas/
└── evidencias/
```

## 4. Pré-requisitos

- Windows com **Docker Desktop** em execução (backend WSL2).
- Portas livres no computador: **8080** (web) e **5353** (DNS). A porta 53 não é usada no host para
  evitar conflito com o Windows.

## 5. Como executar

Dentro da pasta do projeto:

```
docker compose up -d --build
docker compose ps
```

Devem aparecer `lume-dns`, `lume-web` e `lume-cliente` com status *running*.

## 6. Testes e evidências (tirar um print de cada)

**Web, do navegador do Windows:** abrir `http://localhost:8080`. A página da intranet deve aparecer.

**DNS, de dentro da rede da empresa (container cliente):**

```
docker exec -it lume-cliente nslookup intranet.lume.local
docker exec -it lume-cliente nslookup arquivos.lume.local
docker exec -it lume-cliente nslookup 192.168.30.20
```

Esperado: os nomes resolvem para os IPs da tabela, e a consulta reversa devolve `intranet.lume.local`.

**Web + DNS juntos (acesso pelo nome):**

```
docker exec -it lume-cliente wget -qO- http://intranet.lume.local
```

Esperado: o HTML da intranet. Isso mostra o DNS resolvendo o nome e o servidor web respondendo.

**DNS, do Windows (opcional):**

```
nslookup -port=5353 intranet.lume.local 127.0.0.1
```

**Logs do DNS (mostram as consultas chegando):**

```
docker logs lume-dns
```

## 7. Extra: DHCP

```
docker compose --profile dhcp up -d --build
docker logs lume-cliente-dhcp
docker logs lume-dhcp
```

O container `lume-cliente-dhcp` pede um endereço ao `lume-dhcp`. Esperado: lease na faixa
192.168.20.100 a 192.168.20.200 e mensagens DISCOVER, OFFER, REQUEST e ACK nos logs do DHCP.
O DHCP em container depende de como o Docker Desktop trata a rede; se não funcionar no seu ambiente,
os dois serviços principais (DNS e Web) já cumprem o mínimo da atividade.

## 8. Explicação das soluções

- **dnsmasq** foi escolhido por ser leve e entregar DNS e DHCP com arquivos de configuração curtos.
- **Redes Docker separadas** simulam VLANs: `servidores` (VLAN 30) e `lan_producao` (VLAN 20), com os
  mesmos endereços e gateways do plano de endereçamento.
- **Nginx** serve a intranet; a página fica em `web/html` e é montada como volume, então editar o HTML
  atualiza o site sem reconstruir o container.
- **Registros DNS** (`host-record`) criam o registro A e o PTR automaticamente, e há um CNAME
  `www.lume.local`.
- **Wi-Fi:** o SSID interno cai na VLAN 20 e o SSID de visitantes na VLAN 40, isolada da rede interna.

## 9. Encerrar

```
docker compose --profile dhcp down
```

## 10. Dificuldades e decisões técnicas

- Porta 53 ocupada no Windows: o DNS é publicado na 5353 do host.
- DHCP em Docker Desktop: demonstrado em rede bridge dedicada, sem macvlan.
- Redes Docker simulam as VLANs; em produção, a separação seria feita no switch (802.1Q) e o
  roteamento entre VLANs no roteador/firewall, com DHCP relay.
- Pequena empresa: 4 VLANs bastam e deixam o plano simples de operar e de explicar.
