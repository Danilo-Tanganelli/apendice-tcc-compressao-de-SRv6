# Apêndice B – Verificação na CLI dos roteadores

[Início](../README.md) · [A – Endereçamento](A-enderecamento-e-sids.md) · [B – Verificação na CLI](B-verificacao-cli.md) · [C – Testes e capturas](C-testes-e-capturas.md) · [Configurações](../configs/)

Comandos de verificação do cenário 3, escolhidos por sustentarem diretamente os resultados do artigo: adjacências do IGP, SIDs comprimidos de cada plano, SID de VPN, políticas, mapeamento por DSCP e tráfego em cada política. Todos os comandos são de consulta (`display`) e seguem a documentação do NetEngine 8000 (VRP V800R025C10SPC500). Para cada comando, o item indica o resultado esperado com a configuração de [`configs/`](../configs/).

<a id="roteiro"></a>
## Roteiro

| Item | Nó | Comando |
|---|---|---|
| [B01](#b01) | PE1 | `display isis peer` |
| [B02](#b02) | PE1 | `display segment-routing ipv6 locator verbose` |
| [B03](#b03) | P1 | `display segment-routing ipv6 local-sid end forwarding` |
| [B04](#b04) | P3 | `display segment-routing ipv6 local-sid end forwarding` |
| [B05](#b05) | PE2 | `display segment-routing ipv6 local-sid end-dt4 forwarding` |
| [B06](#b06) | PE1 | `display srv6-te policy` |
| [B07](#b07) | PE2 | `display srv6-te policy` |
| [B08](#b08) | PE1 | `display srv6-te flow-group` |
| [B09](#b09) | PE1 | `display srv6-te policy traffic-statistics policy-name policy1`<br>`display srv6-te policy traffic-statistics policy-name policy2` |

## IGP e SIDs

<a id="b01"></a>
### B01 – Adjacências IS-IS do PE1

**Equipamento:** PE1  
**Comando:** `display isis peer`  
**Resultado esperado:** Adjacências de nível 1 em Up com P1 (`0000.0000.0002`) e P3 (`0000.0000.0004`).

[↑ voltar ao roteiro](#roteiro)

<a id="b02"></a>
### B02 – Locators do PE1

**Equipamento:** PE1  
**Comando:** `display segment-routing ipv6 locator verbose`  
**Resultado esperado:** `LOC-PE1` (bloco `2001:DB8:100::/48`, compressão de 32 bits) e `LOC-PE1-16` (`compress-16`, bloco `2001:DB8:200::/48`, divisão GIB:LIB).

[↑ voltar ao roteiro](#roteiro)

<a id="b03"></a>
### B03 – SID End do P1 (32 bits)

**Equipamento:** P1  
**Comando:** `display segment-routing ipv6 local-sid end forwarding`  
**Resultado esperado:** `2001:DB8:100:1:20::/80` com flavors PSP USP USD COC e SidCompress YES.

[↑ voltar ao roteiro](#roteiro)

<a id="b04"></a>
### B04 – SIDs End do P3 (16 bits)

**Equipamento:** P3  
**Comando:** `display segment-routing ipv6 local-sid end forwarding`  
**Resultado esperado:** `2001:DB8:200:3::` (C-SID de nó 3) e o C-SID de função E003, com o flavor NEXT.

[↑ voltar ao roteiro](#roteiro)

<a id="b05"></a>
### B05 – SID de VPN do PE2

**Equipamento:** PE2  
**Comando:** `display segment-routing ipv6 local-sid end-dt4 forwarding`  
**Resultado esperado:** End.DT4 `2001:DB8:100:6:0:1:0:3` da `VRF_CLIENTE-01`, o SID de 128 bits presente no SRH das capturas.

[↑ voltar ao roteiro](#roteiro)

## Políticas e direcionamento por DSCP

<a id="b06"></a>
### B06 – Políticas do PE1

**Equipamento:** PE1  
**Comando:** `display srv6-te policy`  
**Resultado esperado:** `policy1` (cor 100) e `policy2` (cor 200) em Up, endpoint `2001:DB8:1:6::1`, com as segment lists `list1` e `list2`.

[↑ voltar ao roteiro](#roteiro)

<a id="b07"></a>
### B07 – Políticas reversas do PE2

**Equipamento:** PE2  
**Comando:** `display srv6-te policy`  
**Resultado esperado:** `rev_policy1` (cor 100) e `rev_policy2` (cor 200) em Up, endpoint `2001:DB8:1:1::1`: base da simetria do retorno.

[↑ voltar ao roteiro](#roteiro)

<a id="b08"></a>
### B08 – Flow Group do PE1

**Equipamento:** PE1  
**Comando:** `display srv6-te flow-group`  
**Resultado esperado:** Grupo criado pela mapping-policy de cor 300: DSCP 46 → cor 100; demais (default) → cor 200.

[↑ voltar ao roteiro](#roteiro)

<a id="b09"></a>
### B09 – Tráfego por política

**Equipamento:** PE1  
**Comandos:** `display srv6-te policy traffic-statistics policy-name policy1`<br>`display srv6-te policy traffic-statistics policy-name policy2`  
**Resultado esperado:** Após os pings do Apêndice C, os contadores da `policy1` crescem com o tráfego de voz e os da `policy2`, com o de dados.

[↑ voltar ao roteiro](#roteiro)
