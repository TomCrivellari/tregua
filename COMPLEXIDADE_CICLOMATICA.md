# Complexidade ciclomática (questões 2 e 3)

V(G) = N + 1, onde N é o número de decisões do método.

Fizemos duas contagens. Na primeira contamos só os comandos (if, else if, for, while e ternário). Depois, desenhando os grafos da questão 4, vimos que cada condição ligada por `&&` ou `||` também vira um desvio no grafo. A segunda contagem leva isso em conta e bate com a coluna Cxty do JaCoCo, então é ela que vale no relatório. O `catch` não entra em nenhuma das duas.

## Métodos com V(G) maior que 1

Os outros 124 métodos (getters, setters, construtores) têm V(G) = 1.

| Classe | Método | Só comandos | Contando && e \|\| |
| --- | --- | :---: | :---: |
| AvaliadorReclamacao | julgar | 12 | 16 |
| CalculadoraCusto | calcular | 13 | 14 |
| CalculadoraCusto | validar | 7 | 11 |
| EventoService | repassarParaVizinhos | 6 | 7 |
| DadosIniciais | run | 5 | 7 |
| Unidade | afetadaPor | 3 | 5 |
| ReclamacaoService | reclamar | 5 | 5 |
| ReclamacaoService | contarReincidencias | 3 | 5 |
| SilencioService | pedir | 4 | 4 |
| Regras | minutosEmSilencio | 3 | 3 |
| Regras | horarioDeSilencio | 1 | 3 |
| Evento | sobrepoe | 1 | 3 |
| Evento | acontecendoEm | 1 | 3 |
| PedidoSilencio | sobrepoe | 1 | 3 |
| CalculadoraCusto | fimDeSemana | 1 | 3 |
| Carteira | debitar | 3 | 3 |
| BancoDeDados | buscarUnidade | 3 | 3 |
| BancoDeDados | buscarMorador | 3 | 3 |
| BancoDeDados | buscarEvento | 3 | 3 |
| DadosIniciais | criarBloco | 3 | 3 |
| DadosIniciais | unidade | 3 | 3 |
| Unidade | distancia | 2 | 2 |
| Unidade | vizinhaDireta | 1 | 2 |
| Regras | limiteEm | 2 | 2 |
| EventoService | agendar | 2 | 2 |
| EventoService | cancelar | 2 | 2 |
| Carteira | creditar | 2 | 2 |
| Condominio | getUnidades | 2 | 2 |
| Cotacao | isBloqueada | 1 | 2 |

Somando as decisões de todos os 153 métodos dá N = 97, então o sistema inteiro fica com V(G) = 98 (na primeira contagem tinha dado 69 decisões e V(G) = 70).

Nas duas contagens julgar e calcular passam de 10. Na segunda o validar também passa.

## O que testar mais (questão 3)

Cruzando com as métricas da `Metricas.xlsx`:

1. **CalculadoraCusto** (calcular 14 e validar 11). Juntos têm 23 das 97 decisões. O calcular soma vários adicionais (silêncio, faixas de dB, feriado/fim de semana, pedidos de silêncio, antecedência) e o validar bloqueia os eventos inválidos. Testar com valor limite (40, 50, 65, 105 dB, 480 min, 24h) e mock de Relogio e Feriados.
2. **AvaliadorReclamacao** (julgar 16). Método mais complexo do sistema. No diagrama quase não aparece (só o APPM 5). Testar todos os ramos e os limites: 20/21 minutos, excesso de 5/6 e 15/16 dB, 1/2 reincidências, evento cobrindo até +3 dB.
3. **EventoService**, **ReclamacaoService** e **SilencioService**. Pouca decisão, mas mexem em várias classes ao mesmo tempo (carteira, fundo, repasse, multa). Melhor testar por integração ou pela tela.
4. **BancoDeDados**, **Unidade**, **Regras** e **Carteira**. Métodos simples, mas muito acopladas (BancoDeDados e Unidade são 1º e 2º no ranking da planilha). Um erro na distância entre apartamentos, por exemplo, muda o preço e o repasse.

| Classe | No diagrama (Metricas.xlsx) | No código | Como testar |
| --- | --- | --- | --- |
| CalculadoraCusto | 9º (WMC 3, CBO 2) | calcular 14, validar 11 | unidade + mock |
| AvaliadorReclamacao | 17º (WMC 1, APPM 5) | julgar 16 | unidade com valor limite |
| EventoService | 3º (RFC 14) | repassarParaVizinhos 7 | unidade + funcional |
| Unidade e Regras | 2º e 5º (CBO 7, NIV 8) | até 5 | integração |
| BancoDeDados | 1º (CBO 13, RFC 29) | 3 nas buscas | integração |
