# Teste de integração (questão 10)

Usamos a técnica da apostila com FI e FIT. As contas completas estão na `TesteIntegracao.xlsx`.

- FI: quantas classes dependem diretamente da classe.
- FIT: soma do FI das classes de que ela depende e que ainda não foram integradas. Quanto maior, mais tarde ela entra.

A cada iteração entram as classes com FIT = 0 e o FIT das outras é recalculado. Se só sobrar ciclo (ninguém com FIT = 0), entra a de menor FIT e o que falta dela vira stub.

As relações foram tiradas do diagrama de classes (`diagrama-classes.mdj`), 23 classes sem os enums. Associação sem navegabilidade foi considerada nos dois sentidos.

## FI

| Classe | FI | Quem depende dela |
| --- | :---: | --- |
| BancoDeDados | 7 | os 3 services e os 4 controllers |
| Unidade | 6 | Bloco, Morador, Evento, PedidoSilencio, Medicao, Reclamacao |
| Morador | 3 | Unidade, Reclamacao, BancoDeDados |
| Bloco | 2 | Condominio, Unidade |
| Condominio, Carteira, Transacao, Regras, Evento, PedidoSilencio, Medicao, Reclamacao, Feriados, CalculadoraCusto, AvaliadorReclamacao e os 3 services | 1 | uma classe cada |
| Cotacao e os 4 controllers | 0 | ninguém |

## Iterações

| Iteração | Entram | Obs. |
| :---: | --- | --- |
| 1 | AvaliadorReclamacao, Feriados, Regras, Transacao, Cotacao | não dependem de ninguém |
| 2 | CalculadoraCusto, Carteira | Feriados e Transacao já entraram |
| 3 | Unidade | ciclo Bloco / Unidade / Morador, ninguém com FIT 0. Unidade tem o menor FIT (5), entra com stubs |
| 4 | Morador, Bloco, Evento, Medicao, PedidoSilencio | stubs trocados pelas classes reais |
| 5 | Condominio, Reclamacao | |
| 6 | BancoDeDados | |
| 7 | EventoService, ReclamacaoService, SilencioService, HomeController | |
| 8 | EventoController, ReclamacaoController, SilencioController | |

## Ordem (23 passos)

1 AvaliadorReclamacao, 2 Feriados, 3 Regras, 4 Transacao, 5 Cotacao, 6 CalculadoraCusto, 7 Carteira, 8 Unidade (com StubBloco e StubMorador), 9 Morador, 10 Bloco, 11 Evento, 12 Medicao, 13 PedidoSilencio, 14 Condominio, 15 Reclamacao, 16 BancoDeDados, 17 EventoService, 18 ReclamacaoService, 19 SilencioService, 20 HomeController, 21 EventoController, 22 ReclamacaoController, 23 SilencioController.

## Stubs

Só 2:

| Stub | No lugar de | Criado no passo | Sai no passo | O que faz |
| --- | --- | :---: | :---: | --- |
| StubBloco | Bloco | 8 | 10 | getNome() fixo; a instância serve para a Unidade.distancia() comparar o bloco |
| StubMorador | Morador | 8 | 9 | só é guardado no setMorador() e devolvido no getMorador() |

O resto (repository, service e controller) entra sem stub. Em cada passo o teste JUnit faz o papel de driver.

Obs.: a análise foi feita pelo diagrama. No código a CalculadoraCusto também usa Evento, Regras, PedidoSilencio e Relogio, que não aparecem no diagrama. Conferimos e isso não cria ciclo novo.
