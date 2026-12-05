# SRv6 em Redes IP Modernas: Desafios de *Overhead* e Alternativas de Compressão

Material complementar do Trabalho de Conclusão de Curso apresentado à Faculdade de Computação e Informática da Universidade Presbiteriana Mackenzie (2026).

**Autores:** Danilo Tomas Tanganelli e Giovanna da Costa Silva · **Orientador:** Prof. Marcelo Teixeira Azevedo

O trabalho mede o *overhead* do SRv6 e o efeito da compressão de SIDs (C-SID, RFC 9800) em roteadores Huawei NetEngine 8000 com VRP V800R025C10SPC500, emulados no eNSP Pro. Duas SRv6 TE Policies operam ao mesmo tempo, uma em cada plano do núcleo: REPLACE-C-SID de 32 bits no plano superior e NEXT&REPLACE-C-SID de 16 bits no plano inferior. O tráfego é direcionado a cada plano pelo campo DSCP, e o retorno é simétrico.

![Topologia do cenário 3](topologia/topologia.jpeg)

## Resultados principais

Política de três nós, carga ICMP de 64 bytes, quadros capturados na saída do PE1:

| Encapsulamento | SRH | Cabeçalho de transporte | Quadro | Eficiência útil | Economia de cabeçalho |
|---|---|---|---|---|---|
| SRv6 Best Effort | – | 40 B | 146 B | 43,84% | – |
| SRv6 TE Policy, SIDs de 128 bits | 72 B | 112 B | 218 B | 29,36% | referência |
| REPLACE-C-SID, 32 bits | 56 B | 96 B | 202 B | 31,68% | 14,29% |
| NEXT&REPLACE-C-SID, 16 bits | 40 B | 80 B | 186 B | 34,41% | 28,57% |

Os doze quadros medidos (quatro encapsulamentos em três tamanhos de carga) coincidem com o modelo analítico do artigo. Extrapolado para caminhos de 20 nós, o modelo indica economias de 58% (32 bits) e 71% (16 bits) no cabeçalho.

## Conteúdo

| Pasta ou arquivo | Conteúdo |
|---|---|
| [`apendices/A-enderecamento-e-sids.md`](apendices/A-enderecamento-e-sids.md) | Apêndice A: equipamentos, hosts, enlaces, locators, C-SIDs, políticas e serviço |
| [`apendices/B-verificacao-cli.md`](apendices/B-verificacao-cli.md) | Apêndice B: comandos de verificação na CLI dos roteadores (9 itens) |
| [`apendices/C-testes-e-capturas.md`](apendices/C-testes-e-capturas.md) | Apêndice C: testes a partir do host e capturas de pacotes (7 itens) |
| [`configs/`](configs/) | Configuração salva dos oito roteadores no cenário 3 |
| [`topologia/`](topologia/) | Figura da topologia e arquivo de topologia do eNSP Pro |
| [`capturas/`](capturas/) | Capturas de pacotes dos três cenários |

## Como reproduzir

1. No eNSP Pro, monte a topologia conforme a [Tabela A.3](apendices/A-enderecamento-e-sids.md#a3-enlaces) e aplique as configurações de [`configs/`](configs/). Configure os hosts conforme a [Tabela A.2](apendices/A-enderecamento-e-sids.md#a2-hosts).
2. Confira o plano de controle com os comandos do [Apêndice B](apendices/B-verificacao-cli.md).
3. Inicie as capturas no PE1, em GE0/7/1 e GE0/7/2, e gere o tráfego a partir do PC-CLIENT-1 (itens C01 e C02 do [Apêndice C](apendices/C-testes-e-capturas.md)), com cargas de 64, 512 e 1000 bytes.
4. Abra as capturas no Wireshark com os filtros do Apêndice C e compare os tamanhos de cabeçalho com os de [`capturas/`](capturas/).

## Como citar

TANGANELLI, D. T.; SILVA, G. da C.; AZEVEDO, M. T. **SRv6 em Redes IP Modernas: Desafios de Overhead e Alternativas de Compressão**. Trabalho de Conclusão de Curso – Faculdade de Computação e Informática, Universidade Presbiteriana Mackenzie, São Paulo, 2026.
