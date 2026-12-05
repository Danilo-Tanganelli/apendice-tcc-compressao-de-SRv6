# Apêndice A – Plano de endereçamento e SIDs

[Início](../README.md) · [A – Endereçamento](A-enderecamento-e-sids.md) · [B – Verificação na CLI](B-verificacao-cli.md) · [C – Testes e capturas](C-testes-e-capturas.md) · [Configurações](../configs/)

Prefixo de documentação `2001:DB8::/32`: enlaces do núcleo em /127 sob `2001:DB8:10::/48`, loopbacks em /128 sob `2001:DB8:1::/48`, *locator block* `2001:DB8:100::/48` no plano de 32 bits e `2001:DB8:200::/48` no plano de 16 bits. No lado do cliente, o endereçamento é IPv4.

## A.1 Equipamentos

| Nó | Função | Loopback | NET IS-IS | AS (router-id) |
|---|---|---|---|---|
| CE1 | CE (cliente) | `11.11.11.11/32` | – | 65100 |
| PE1 | PE de entrada | `2001:DB8:1:1::1/128` | `49.0001.0000.0000.0001.00` | 65000 (`1.1.1.1`) |
| P1 | P – 32 bits | –¹ | `49.0001.0000.0000.0002.00` | 65000 |
| P2 | P – 32 bits | –¹ | `49.0001.0000.0000.0003.00` | 65000 |
| P3 | P – 16 bits | `2001:DB8:1:4::1/128` | `49.0001.0000.0000.0004.00` | 65000 |
| P4 | P – 16 bits | `2001:DB8:1:5::1/128` | `49.0001.0000.0000.0005.00` | 65000 |
| PE2 | PE de saída | `2001:DB8:1:6::1/128` | `49.0001.0000.0000.0006.00` | 65000 (`2.2.2.2`) |
| CE2 | CE (servidores) | `22.22.22.22/32` | – | 65200 |

Loopbacks na interface LoopBack100 nos roteadores do domínio SRv6 e LoopBack10 nos CEs. ¹ P1 e P2 não têm loopback e usam como origem do encapsulamento SRv6 o endereço do enlace (`2001:DB8:10:1::1` e `2001:DB8:10:7::`).

## A.2 Hosts

| Host | Interface | Endereço | Gateway | Conectado a |
|---|---|---|---|---|
| PC-CLIENT-1 | GE1/0/0 | `172.16.10.10/24` | `172.16.10.2` | CE1 GE0/7/1 |
| Servidor SIP/VoIP | GE1/0/0 | `172.16.20.10/24` | `172.16.20.2` | CE2 GE0/7/1 |
| Servidor Internet/dados | GE1/0/0 | `172.16.50.10/24` | `172.16.50.2` | CE2 GE0/7/2 |

Hosts configurados pela interface gráfica do eNSP Pro; os dois servidores têm o serviço HTTP (porta 80) habilitado.

## A.3 Enlaces

As interfaces seguem o cabeamento do arquivo de topologia [`SRv6-TE-CENARIO-03B_TCC.enx`](../topologia/SRv6-TE-CENARIO-03B_TCC.enx), o mesmo da Tabela 1 do artigo.

**Núcleo – plano superior (32 bits)**

| Enlace | Prefixo | Interface A | End. A | Interface B | End. B |
|---|---|---|---|---|---|
| PE1 – P1 | `2001:DB8:10:1::/127` | PE1 GE0/7/1 | `::0` | P1 GE0/7/1 | `::1` |
| P1 – P2 | `2001:DB8:10:3::/127` | P1 GE0/7/0 | `::0` | P2 GE0/7/0 | `::1` |
| P2 – PE2 | `2001:DB8:10:7::/127` | P2 GE0/7/1 | `::0` | PE2 GE0/7/1 | `::1` |

**Núcleo – plano inferior (16 bits)**

| Enlace | Prefixo | Interface A | End. A | Interface B | End. B |
|---|---|---|---|---|---|
| PE1 – P3 | `2001:DB8:10:2::/127` | PE1 GE0/7/2 | `::0` | P3 GE0/7/1 | `::1` |
| P3 – P4 | `2001:DB8:10:6::/127` | P3 GE0/7/3 | `::0` | P4 GE0/7/1 | `::1` |
| P4 – PE2 | `2001:DB8:10:8::/127` | P4 GE0/7/3 | `::0` | PE2 GE0/7/2 | `::1` |

**Entre planos (ativos no IS-IS, fora dos caminhos das políticas)**

| Enlace | Prefixo | Interface A | End. A | Interface B | End. B |
|---|---|---|---|---|---|
| P1 – P3 | `2001:DB8:10:4::/127` | P1 GE0/7/2 | `::0` | P3 GE0/7/2 | `::1` |
| P2 – P4 | `2001:DB8:10:5::/127` | P2 GE0/7/2 | `::0` | P4 GE0/7/2 | `::1` |

**Borda PE–CE (eBGP; interface do PE na `VRF_CLIENTE-01`)**

| Enlace | Prefixo | Interface A | End. A | Interface B | End. B |
|---|---|---|---|---|---|
| CE1 – PE1 | `10.1.1.0/30` | CE1 GE0/7/0 | `.2` | PE1 GE0/7/0 | `.1` |
| PE2 – CE2 | `10.2.1.0/30` | PE2 GE0/7/0 | `.1` | CE2 GE0/7/0 | `.2` |

**Redes dos clientes (servidor SIP/VoIP e servidor de Internet/dados no CE2)**

| Enlace | Prefixo | Interface A | End. A | Interface B | End. B |
|---|---|---|---|---|---|
| PC-CLIENT-1 – CE1 | `172.16.10.0/24` | PC GE1/0/0 | `.10` | CE1 GE0/7/1 | `.2` |
| SIP/VoIP – CE2 | `172.16.20.0/24` | SIP GE1/0/0 | `.10` | CE2 GE0/7/1 | `.2` |
| Dados – CE2 | `172.16.50.0/24` | Dados GE1/0/0 | `.10` | CE2 GE0/7/2 | `.2` |

## A.4 Locators, C-SIDs e flavors

O C-SID é a parte do SID depois do bloco. No plano de 16 bits, o nó tem um C-SID de nó, retirado do GIB, e um C-SID de função, retirado do LIB (`E00x`).

**Plano de 32 bits: bloco `2001:DB8:100::/48`, C-SID = NodeID (16) + função (16)**

| Nó | Locator | Prefixo | C-SID | SID completo | Flavors |
|---|---|---|---|---|---|
| PE1 | LOC-PE1 | `2001:DB8:100::/64` | `0:10` | `2001:DB8:100:0:10::` | PSP USP USD |
| P1 | LOC-P1 | `2001:DB8:100:1::/64` | `1:20` | `2001:DB8:100:1:20::` | PSP USP USD COC |
| P2 | LOC-P2 | `2001:DB8:100:2::/64` | `2:30` | `2001:DB8:100:2:30::` | PSP USP USD COC |
| PE2 | LOC-PE2 | `2001:DB8:100:6::/64` | `6:60` | `2001:DB8:100:6:60::` | PSP USP USD |

**Plano de 16 bits: bloco `2001:DB8:200::/48`, C-SID de nó (GIB) ou de função (LIB)**

| Nó | Locator | Prefixo | C-SID | SID completo | Flavors |
|---|---|---|---|---|---|
| PE1 | LOC-PE1-16 | `2001:DB8:200:1::/64` | `1` | `2001:DB8:200:1::` | PSP USP USD COC NEXT |
|  |  |  | `E001` | `2001:DB8:200:E001::` | PSP USD NEXT |
| P3 | LOC-P3 | `2001:DB8:200:3::/64` | `3` | `2001:DB8:200:3::` | PSP USP USD COC NEXT |
|  |  |  | `E003` | `2001:DB8:200:E003::` | PSP USD NEXT |
| P4 | LOC-P4 | `2001:DB8:200:4::/64` | `4` | `2001:DB8:200:4::` | PSP USP USD COC NEXT |
|  |  |  | `E004` | `2001:DB8:200:E004::` | PSP USD NEXT |
| PE2 | LOC-PE2-16 | `2001:DB8:200:6::/64` | `6` | `2001:DB8:200:6::` | PSP USP USD COC NEXT |
|  |  |  | `E006` | `2001:DB8:200:E006::` | PSP USD NEXT |

## A.5 SRv6 TE Policies

| Headend | Política | Lista | Cor | Endpoint | C-SIDs, na ordem | Tráfego |
|---|---|---|---|---|---|---|
| PE1 | policy1 | list1 | 100 | `2001:DB8:1:6::1` | `1:20` → `2:30` → `6:60` | Voz (DSCP 46) |
| PE1 | policy2 | list2 | 200 | `2001:DB8:1:6::1` | `3` → `4` → `6` → `E006` | Dados (demais) |
| PE2 | rev_policy1 | rev_list1 | 100 | `2001:DB8:1:1::1` | `2:30` → `1:20` → `0:10` | Retorno da voz |
| PE2 | rev_policy2 | rev_list2 | 200 | `2001:DB8:1:1::1` | `4` → `3` → `1` → `E001` | Retorno dos dados |

C-SIDs após o bloco `2001:DB8:100::/48` (cor 100, plano superior) ou `2001:DB8:200::/48` (cor 200, plano inferior).

## A.6 Serviço L3VPN e direcionamento do tráfego

| Elemento | Configuração |
|---|---|
| VPN | Instância `VRF_CLIENTE-01`; RD `65000:1` (PE1) e `65000:2` (PE2); RT `65000:100` |
| SID de VPN (End.DT4) | Alocado pelo BGP do locator de 32 bits de cada PE: PE1 `2001:DB8:100::1:0:21`; PE2 `2001:DB8:100:6:0:1:0:3` |
| Cor das rotas | route-policy `SET_COLOR` na importação VPNv4: `apply extcommunity color 0:300` |
| Seleção do túnel | tunnel-policy `T-POLICY`: `tunnel select-seq ipv6 srv6-te-flow-group load-balance-number 1` |
| Mapeamento DSCP | mapping-policy `MAP_DSCP_COLOR` (cor 300): DSCP 46 → cor 100; demais (`default`) → cor 200 |
| Recursão da VPN | PE1: `segment-routing ipv6 traffic-engineer`; PE2: `segment-routing ipv6 traffic-engineer best-effort` (o SRv6 BE serve de caminho alternativo se a política falhar) |
| Estatísticas de tráfego | `traffic-statistics enable` em `policy1` e `policy2` (PE1); não habilitado nas políticas reversas |
| Origem do encapsulamento | PE1 `2001:DB8:1:1::1`; PE2 `2001:DB8:1:6::1` (loopbacks, também endpoints das políticas) |
| QoS na borda (MQC) | traffic-policy `QOS_INGRESS_POLICY` (PE1) e `QOS_INGRESS_RET` (PE2): classificação por ACL (3001/3002 no PE1, 3101/3102 no PE2) e `remark dscp ef` ou `default`; sem efeito no simulador |
