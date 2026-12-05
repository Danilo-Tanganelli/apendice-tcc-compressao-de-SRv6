# Configurações dos roteadores

Configuração salva de cada roteador no cenário 3, exportada do eNSP Pro (VRP V800R025C10SPC500) em 7 nov. 2026, antes das capturas. Os enlaces entre planos (GE0/7/2 de P1 a P4) estão ativos no IS-IS, mas não fazem parte dos caminhos das políticas.

**Ajuste manual:** no export, o P1 tinha as descrições e os endereços /127 das interfaces GE0/7/0 a GE0/7/2 em ordem diferente do cabeamento, e o CE2 tinha as descrições das interfaces dos servidores trocadas. Nos arquivos abaixo, esses itens foram reorganizados para seguir o cabeamento da topologia. A mudança não altera o encaminhamento: o IS-IS IPv6 usa endereços link-local entre vizinhos. Nas capturas, o LLDP do P1 ainda mostra as descrições originais.

| Arquivo | Equipamento | Destaques |
|---|---|---|
| [`CE1.cfg`](CE1.cfg) | CE1 (AS 65100) | eBGP com o PE1; LAN do PC-CLIENT-1 |
| [`PE1.cfg`](PE1.cfg) | PE1 | Locators de 32 e 16 bits, `policy1` e `policy2`, mapping-policy DSCP → cor, L3VPN |
| [`P1-Core.cfg`](P1-Core.cfg) | P1 | Locator de 32 bits, SID End com flavor COC |
| [`P2-Core.cfg`](P2-Core.cfg) | P2 | Locator de 32 bits, SID End com flavor COC |
| [`P3-Core.cfg`](P3-Core.cfg) | P3 | Locator `compress-16`, SID End com flavor NEXT |
| [`P4-Core.cfg`](P4-Core.cfg) | P4 | Locator `compress-16`, SID End com flavor NEXT |
| [`PE2.cfg`](PE2.cfg) | PE2 | Locators de 32 e 16 bits, políticas reversas, mapping-policy, L3VPN |
| [`CE2.cfg`](CE2.cfg) | CE2 (AS 65200) | eBGP com o PE2; redes dos servidores SIP/VoIP e Internet/dados |

Foram removidas apenas a linha de senha do console (`set authentication password cipher`) e as linhas de assinatura do cabeçalho do arquivo; o restante, inclusive os blocos padrão do sistema, está como exportado. Os hosts não têm arquivo de configuração: seus parâmetros estão na [Tabela A.2](../apendices/A-enderecamento-e-sids.md#a2-hosts).

Os cenários 1 (SRv6 Best Effort) e 2 (SRv6 TE Policy sem compressão) foram executados em cópias desta topologia, com SIDs de 128 bits sob `2001:DB8:1::/48`.
