# Apêndice C – Testes no host e capturas de pacotes

[Início](../README.md) · [A – Endereçamento](A-enderecamento-e-sids.md) · [B – Verificação na CLI](B-verificacao-cli.md) · [C – Testes e capturas](C-testes-e-capturas.md) · [Configurações](../configs/)

Os testes partem do PC-CLIENT-1, com dez pacotes por tamanho de carga (64, 512 e 1000 bytes). As capturas foram feitas com a ferramenta *Obtain Packets* do eNSP Pro nas duas interfaces de saída do PE1, GE0/7/1 (plano superior) e GE0/7/2 (plano inferior), e abertas no Wireshark. As capturas dos cenários 1 e 2 vêm das cópias da topologia usadas nesses cenários. Os arquivos estão em [`capturas/`](../capturas/).

<a id="roteiro"></a>
## Roteiro

| Item | Origem / captura | Comando ou filtro |
|---|---|---|
| [C01](#c01) | PC-CLIENT-1 | `ping -c 10 -s 64 -Q 184 172.16.20.10` |
| [C02](#c02) | PC-CLIENT-1 | `ping -c 10 -s 64 172.16.50.10` |
| [C03](#c03) | PE1, GE0/7/1 ou GE0/7/2 | `ipv6 && icmp` |
| [C04](#c04) | PE1, GE0/7/1 | `ipv6.routing.type == 4` |
| [C05](#c05) | PE1, GE0/7/1 | `ipv6.routing.type == 4` |
| [C06](#c06) | PE1, GE0/7/2 | `ipv6.routing.type == 4` |
| [C07](#c07) | PE1, GE0/7/1 | `ipv6.routing.type == 4` |

## Testes a partir do host

<a id="c01"></a>
### C01 – Ping de voz com DSCP 46

**Equipamento:** PC-CLIENT-1  
**Comando:** `ping -c 10 -s 64 -Q 184 172.16.20.10`  
**Resultado esperado:** 10 respostas sem perda. O valor 184 no byte de serviço corresponde ao DSCP 46.

[↑ voltar ao roteiro](#roteiro)

<a id="c02"></a>
### C02 – Ping de dados sem marcação

**Equipamento:** PC-CLIENT-1  
**Comando:** `ping -c 10 -s 64 172.16.50.10`  
**Resultado esperado:** 10 respostas sem perda.

[↑ voltar ao roteiro](#roteiro)

## Capturas de pacotes

<a id="c03"></a>
### C03 – Cenário 1: SRv6 Best Effort

**Equipamento:** PE1, GE0/7/1 ou GE0/7/2  
**Filtro:** `ipv6 && icmp`  
**O que mostra:** IPv6 externo de 40 bytes, sem SRH; destino igual ao End.DT4 do PE2.

**Arquivo:** [`C1_BE_PE1_GE071.cap` e `C1_BE_PE1_GE072.cap`](../capturas/)

[↑ voltar ao roteiro](#roteiro)

<a id="c04"></a>
### C04 – Cenário 2: TE Policy sem compressão

**Equipamento:** PE1, GE0/7/1  
**Filtro:** `ipv6.routing.type == 4`  
**O que mostra:** SRH de 72 bytes com quatro SIDs de 128 bits.

**Arquivo:** [`C2_TE128_PE1_GE071.cap`](../capturas/)

[↑ voltar ao roteiro](#roteiro)

<a id="c05"></a>
### C05 – Cenário 3a: ida pelo plano de 32 bits

**Equipamento:** PE1, GE0/7/1  
**Filtro:** `ipv6.routing.type == 4`  
**O que mostra:** Destino `2001:db8:100:1:20::`; SRH de 56 bytes com o SID de VPN, o container `::6:60:2:30` e o SID do P1; IPv4 interno com DSCP 46 e Traffic Class do IPv6 externo igual a zero.

**Arquivo:** [`C3_CSID_PE1_GE071.cap`](../capturas/)

[↑ voltar ao roteiro](#roteiro)

<a id="c06"></a>
### C06 – Cenário 3b: ida pelo plano de 16 bits

**Equipamento:** PE1, GE0/7/2  
**Filtro:** `ipv6.routing.type == 4`  
**O que mostra:** Destino `2001:db8:200:3:4:6:e006:0`; SRH de 40 bytes com o SID de VPN e uma cópia do container; IPv4 interno com DSCP 0.

**Arquivo:** [`C3_CSID_PE1_GE072.cap`](../capturas/)

[↑ voltar ao roteiro](#roteiro)

<a id="c07"></a>
### C07 – Cenário 3a: retorno pelo plano de 32 bits

**Equipamento:** PE1, GE0/7/1  
**Filtro:** `ipv6.routing.type == 4`  
**O que mostra:** Destino `2001:db8:100:0:10::2`, com o índice SI no final; último segmento: End.DT4 do PE1.

**Arquivo:** [`C3_CSID_PE1_GE071.cap`](../capturas/)

[↑ voltar ao roteiro](#roteiro)
