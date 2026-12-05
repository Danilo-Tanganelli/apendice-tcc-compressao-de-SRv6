# Capturas de pacotes

Capturas feitas com a ferramenta *Obtain Packets* do eNSP Pro nas interfaces de saída do PE1: GE0/7/1 (plano superior, em direção ao P1) e GE0/7/2 (plano inferior, em direção ao P3).

Nomes no formato `<CENÁRIO>_<NOME>_PE1_<INTERFACE>.cap`:

| Arquivo | Cenário |
|---|---|
| `C1_BE_PE1_GE071.cap` | 1 – SRv6 Best Effort, plano superior |
| `C1_BE_PE1_GE072.cap` | 1 – SRv6 Best Effort, plano inferior |
| `C2_TE128_PE1_GE071.cap` | 2 – TE Policy sem compressão, plano superior |
| `C2_TE128_PE1_GE072.cap` | 2 – TE Policy sem compressão, plano inferior |
| `C3_CSID_PE1_GE071.cap` | 3 – REPLACE-C-SID de 32 bits (voz, DSCP 46) |
| `C3_CSID_PE1_GE072.cap` | 3 – NEXT&REPLACE-C-SID de 16 bits (dados) |

Filtro útil no Wireshark para ver só os pacotes com SRH: `ipv6.routing.type == 4`.
