# Configuração do Roteador Principal (`Router`)

Este arquivo apresenta o `running-config` extraído do roteador principal da topologia, responsável pelo roteamento entre VLANs, distribuição de endereços IP, controle de acesso e conexão com a rede externa.

## Funcionalidades configuradas

- **DHCP Server:** atribuição dinâmica de endereços IP para as VLANs 10 e 20, com exclusão dos endereços reservados aos hosts administrativos.
- **Router-on-a-Stick (`802.1Q`):** roteamento Inter-VLAN por meio de subinterfaces na interface `FastEthernet0/0`.
- **ACL (`gerencial`):** controle de acesso TCP ao servidor `172.16.4.2`, permitindo apenas os hosts autorizados `172.16.2.2` e `172.16.2.3`.
- **NAT/PAT (`overload`):** tradução dos endereços da rede interna `172.16.0.0/16` para acesso à rede externa pela interface `Serial0/1/0`.

## Endereçamento das interfaces

| Interface | VLAN | Endereço IP | Máscara |
|---|---:|---|---|
| `Fa0/0.1` | 10 | `172.16.0.1` | `255.255.254.0` |
| `Fa0/0.2` | 20 | `172.16.2.1` | `255.255.254.0` |
| `Fa0/0.3` | 30 | `172.16.4.1` | `255.255.254.0` |
| `Serial0/1/0` | WAN | `150.1.1.2` | `255.255.255.252` |

## Configuração DHCP

Foram configurados dois pools DHCP para distribuição automática de endereços IP:

| Pool | Rede | Gateway |
|---|---|---|
| `vlan10` | `172.16.0.0/23` | `172.16.0.1` |
| `vlan20` | `172.16.2.0/23` | `172.16.2.1` |

Os endereços `172.16.2.2` e `172.16.2.3` foram excluídos da distribuição automática para permanecerem reservados aos hosts administrativos.

## Configuração de segurança

A ACL estendida `gerencial` controla o tráfego TCP destinado ao servidor `172.16.4.2`.

- Permite acesso dos hosts `172.16.2.2` e `172.16.2.3`.
- Bloqueia o tráfego TCP das demais origens da rede `172.16.0.0/16` para o servidor.
- Permite os demais pacotes IP.

A ACL está aplicada às subinterfaces das VLANs 10, 20 e 30.

## Configuração NAT/PAT

Foi configurado NAT com sobrecarga (`overload`) para permitir que os dispositivos da rede interna compartilhem o endereço IP da interface externa.

- **Rede interna:** `172.16.0.0/16`
- **Interface Inside:** subinterfaces `FastEthernet0/0`
- **Interface Outside:** `Serial0/1/0`
- **Endereço externo:** `150.1.1.2`

---

## `show running-config`

```cisco
version 12.4
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
!
hostname Router
!
! --- Exclusão de endereços estáticos do escopo DHCP ---
ip dhcp excluded-address 172.16.2.2
ip dhcp excluded-address 172.16.2.3
!
! --- Pools DHCP por VLAN ---
ip dhcp pool vlan10
 network 172.16.0.0 255.255.254.0
 default-router 172.16.0.1
!
ip dhcp pool vlan20
 network 172.16.2.0 255.255.254.0
 default-router 172.16.2.1
!
ip cef
no ipv6 cef
no ip domain-lookup
spanning-tree mode pvst
!
! --- Interface Trunk Física ---
interface FastEthernet0/0
 no ip address
 duplex auto
 speed auto
!
! --- Subinterfaces Inter-VLAN (Router-on-a-Stick) ---
interface FastEthernet0/0.1
 encapsulation dot1Q 10
 ip address 172.16.0.1 255.255.254.0
 ip nat inside
 ip access-group gerencial in
!
interface FastEthernet0/0.2
 encapsulation dot1Q 20
 ip address 172.16.2.1 255.255.254.0
 ip nat inside
 ip access-group gerencial in
!
interface FastEthernet0/0.3
 encapsulation dot1Q 30
 ip address 172.16.4.1 255.255.254.0
 ip nat inside
 ip access-group gerencial in
!
interface FastEthernet0/1
 no ip address
 duplex auto
 speed auto
 shutdown
!
! --- Interface WAN (Conexão com ISP) ---
interface Serial0/1/0
 ip address 150.1.1.2 255.255.255.252
 ip nat outside
!
interface Vlan1
 no ip address
 shutdown
!
! --- Configuração de NAT / PAT ---
ip nat inside source list NAT interface Serial0/1/0 overload
ip classless
ip flow-export version 9
!
! --- ACL Estendida: Controle de Acesso ao Servidor (172.16.4.2) ---
ip access-list extended gerencial
 permit tcp host 172.16.2.2 host 172.16.4.2
 permit tcp host 172.16.2.3 host 172.16.4.2
 deny tcp 172.16.0.0 0.0.255.255 host 172.16.4.2
 permit ip any any
!
! --- ACL Padrão: Identificação da Rede Interna para NAT ---
ip access-list standard NAT
 permit 172.16.0.0 0.0.255.255
!
line con 0
line aux 0
line vty 0 4
 login
!
end
```

