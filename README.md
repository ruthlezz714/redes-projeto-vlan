# Redes — Construindo um projeto com VLANs, politicas de acesso e conexão com a internet.
![Badge de status do projeto com o texto Status: Concluído](https://img.shields.io/badge/Status-Conclu%C3%ADdo-brightgreen)
<img width="1285" height="648" alt="Topologia Final" src="https://github.com/user-attachments/assets/6edddd23-1bec-45d4-92e1-0833b0d25fa5" />

## Objetivo

Desenvolver um projeto prático de redes de computadores utilizando VLANs, segmentação de rede e políticas de segurança.

## Arquitetura e Segmentação (VLANs)

A rede foi segmentada logicamente para isolar o tráfego entre os laboratórios, administração e servidores:

| VLAN | Departamento / Setor | Sub-rede | Gateway |
| :--- | :--- | :--- | :--- |
| **VLAN 10** | Laboratório A (Pesquisador A / Gerência) | `192.168.10.0/24` | `192.168.10.1` |
| **VLAN 20** | Laboratório B (Pesquisador B / Coordenação) | `192.168.20.0/24` | `192.168.20.1` |
| **VLAN 30** | Servidores (`Server0`) | `192.168.30.0/24` | `192.168.30.1` |

## Funcionalidades Implementadas

- **Roteamento Inter-VLAN (Router-on-a-Stick):** Comunicação controlada entre sub-redes via subinterfaces no `Router0` com encapsulamento `802.1Q`.
- **Políticas de Acesso (ACLs):** Restrição de tráfego entre setores (ex.: bloqueio de acesso direto entre estações de pesquisa e áreas administrativas) e controle de acesso ao `Server0`.
- **Conexão Externa / ISP:** Roteamento estático/padrão e NAT/PAT configurados para simular o acesso à internet através do roteador `ISP`.
- **Segurança de Camada 2:** Configuração de portas *Access* e *Trunk* com restrição de VLANs permitidas.

## Documentação e Evidências

- [Objetivo do Projeto](docs/objetivo.md)
- [Topologia Detalhada](docs/topologia.md)
- [Plano de Endereçamento IP](docs/plano-de-enderecamento.md)
- [Políticas de Segurança e ACLs](docs/politicas-de-seguranca.md)
- [Testes e Resultados](docs/testes-e-resultados.md)
- [Diário de Desenvolvimento](docs/diario-de-desenvolvimento.md)
- [Arquivos de Configuração (Router e Switches)](configs/)
