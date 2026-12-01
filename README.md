# Trégua

Sistema web de créditos de barulho entre vizinhos de condomínio. Feito em Java 21 com Spring Boot e Thymeleaf para o trabalho de Teste de Software.

## A ideia

Cada apartamento recebe 120 créditos por mês. Quem quer fazer barulho (festa, reforma, ensaio ou mudança) agenda o evento e paga em créditos. 20% vai para o fundo do condomínio e o resto é dividido entre os vizinhos que vão ouvir o barulho.

O preço do evento depende de:

- tipo do evento: festa 8 créditos/h, reforma 6, ensaio 5, mudança 4
- horas dentro do horário de silêncio (22h às 8h) custam o dobro
- +2 créditos a cada 5 dB acima do limite (65 dB de dia, 50 dB à noite)
- feriado +50%, fim de semana +20%
- pedidos de silêncio de vizinhos no mesmo horário (bebê dormindo, prova, plantão...)
- +50% se for marcado com menos de 24h de antecedência

Reforma não pode em domingo, feriado ou horário de silêncio. O evento pode ter no máximo 8 horas e o volume tem que ficar entre 40 e 105 dB.

Também dá para registrar reclamação. O sistema olha as medições de até 20 minutos antes ou depois e compara com o limite do horário (ou com o volume do evento pago, se tinha um, com 3 dB de tolerância). Se proceder, a multa (10, 20 ou 35 créditos, dobrada se a unidade já tem 2 reclamações procedentes no mês) vai para quem reclamou.

## Como rodar

Precisa do JDK 21 e do Maven.

```
mvn spring-boot:run
```

Depois é só abrir http://localhost:8085. O sistema já sobe com dados de exemplo (Residencial Bela Vista, blocos A e B). Os dados ficam em memória, então somem quando reinicia.

## Testes

```
mvn test
```

- `service/CalculadoraCustoTest` e `service/AvaliadorReclamacaoTest`: testes de unidade
- `service/CalculadoraCustoMockTest`: testes com mock (Mockito)
- `funcional/AgendarEventoFuncionalTest`: testes funcionais com Selenium (usa o Edge)

O relatório de cobertura do JaCoCo fica em `target/site/jacoco/index.html`.

## Outros arquivos

- `Relatorio-Teste-de-Software.pdf`: relatório com as 10 questões
- `diagrama-classes.mdj`: diagrama de classes (StarUML)
- `Metricas.xlsx`: métricas CK e Lorenz & Kidd
- `COMPLEXIDADE_CICLOMATICA.md`: complexidade de McCabe e o que testar mais
- `TESTE_INTEGRACAO.md` e `TesteIntegracao.xlsx`: ordem de integração (FI e FIT)
