# Roteiro de fala: OAT 4, versão completa (29 slides, ~15 min)

Números da versão final de **96 h** (27/11 17:00 a 01/12 16:00; as primeiras 24 h são histórico e as últimas 72 h são avaliadas). Arquivo dos slides: `mecaniQA_oat4_macapa.pdf`.

Coloquem o nome de cada um:

| Quem | Slides | Assunto | Tempo |
|---|---|---|---|
| Apresentador 1: __________ | 1 a 5 | abertura, problema, arquitetura e ambiente | ~2 min 50 s |
| Apresentador 2: __________ | 6 a 13 | dashboards e coleta | ~3 min 20 s |
| Apresentador 3: __________ | 14 a 17 | baselines, partições e resultados de sucesso | ~3 min |
| Apresentador 4: __________ | 18 a 23 | resultados de erro e feature engineering | ~3 min 30 s |
| Apresentador 5: __________ | 24 a 29 | Random Forest e conclusão | ~3 min |

**Regras para todos**
- Não leiam o slide. Olhem para o professor e **apontem** para a parte do slide de que estão falando.
- Falem os **números**: é isso que o barema chama de "provar matematicamente e visualmente".
- No fim da sua parte, passem a vez: "Agora o(a) ___ vai mostrar…".
- Todos precisam saber responder o básico do trabalho inteiro (ver o fim deste arquivo).

---

## Apresentador 1: slides 1 a 5 (~2 min 50 s)

**Slide 1, capa (20 s)**
> Boa noite, professor. Somos a equipe Macapá. Nesta OAT 4 colocamos a API da MecâniQA sob observabilidade, com Prometheus e Grafana, e criamos modelos que preveem quantas requisições com sucesso e com erro vão chegar na próxima hora.

**Slide 2, agenda (15 s)**
> Vamos mostrar primeiro o problema e a arquitetura; depois o ambiente, os dashboards e a coleta de 96 horas; em seguida os baselines e as partições; e por fim o Random Forest e as conclusões.

**Slide 3, o problema (45 s)**
> A MecâniQA atende oficinas e auto centers de Feira de Santana e região. Na Fase 4 o sistema já está na nuvem e recebe requisições das oficinas o dia todo. Isso trouxe três problemas *[apontar os três cards]*: picos que deixam a API lenta no horário comercial, rajadas de erros 4xx e 5xx, e máquina sobrando de madrugada. O objetivo do MVP desta fase *[apontar o card verde]* é ver a API em tempo real e prever a próxima hora, para escalar antes do pico.

**Slide 4, arquitetura (50 s)**
> *[Seguir as setas da esquerda para a direita.]* O gerador de tráfego simula as oficinas chamando a API Django. A cada resposta, a API soma num contador: o de sucesso para respostas 2xx e o de erro para 4xx e 5xx *[apontar os nomes dos contadores]*. O Prometheus lê o /metrics da API a cada 5 segundos, e o Grafana mostra os dois dashboards. Pela API do Prometheus exportamos a série hora a hora para os modelos. Os quatro containers estão no Docker Compose com restart unless-stopped: se o Docker reiniciar, eles voltam sozinhos.

**Slide 5, ambiente funcionando (40 s)**
> Aqui está a prova de que o ambiente funcionou. No terminal *[apontar]*, os quatro serviços aparecem como Up há 4 dias, sem nenhuma queda. No prometheus.yml configuramos o job mecaniqa-django-api, que lê a API na porta 8000 a cada 5 segundos. E na tela de Targets do Prometheus *[apontar o "UP" verde]* o alvo está UP, ou seja, as métricas estão sendo coletadas.
>
> Agora o(a) ___ vai mostrar os dashboards.

---

## Apresentador 2: slides 6 a 13 (~3 min 20 s)

**Slide 6, dashboard sucesso por hora (20 s)**
> Este é o painel principal do dashboard de sucesso, com os 4 dias da coleta. Cada barra é o total de requisições com sucesso em uma hora, e é exatamente essa série que usamos nos modelos. Dá para ver o ciclo do dia: perto de mil por hora de madrugada e quase 8 mil no pico.

**Slide 7, sucesso por minuto (20 s)**
> Aqui o mesmo contador em tempo real, em requisições por minuto. É o painel que a equipe de operação olharia para perceber um pico chegando.

**Slide 8, sucesso por status (20 s)**
> E aqui os sucessos separados por código de status: 200, 201 e 202. O 200 é a maior parte.

**Slide 9, dashboard erro por hora (20 s)**
> No dashboard de erro, o painel principal é o total de erros 4xx e 5xx por hora, a segunda série que os modelos preveem. Ela segue o mesmo ciclo: cerca de 100 erros por hora de madrugada e quase 4 mil no pico.

**Slide 10, erro 4xx × 5xx (20 s)**
> Este painel separa os erros do cliente, os 4xx, das falhas internas da API, os 5xx.

**Slide 11, taxa de erro (20 s)**
> E esta é a taxa de erro: erros divididos pelo total de requisições. Ela fica perto de 10% de madrugada e passa de 35% no pico. É justamente quando tem mais tráfego que a API mais falha.

**Slide 12, coleta de 96 horas (45 s)**
> Deixamos o gerador rodando sem parar por 96 horas e exportamos do Prometheus uma linha por hora *[apontar o "96 h"]*. As primeiras 24 horas são só histórico, e as últimas 72 horas, os 3 dias, são as avaliadas, como pede o enunciado. Nessas 72 horas foram **303 mil** requisições com sucesso e **111 mil** com erro *[apontar os números]*. **Por que 96 e não 72?** *[Apontar o card verde.]* O lag de 24 horas precisa da mesma hora do dia anterior. Com o dia extra de histórico, ele já funciona desde a primeira hora avaliada. *[Apontar o card cinza.]* Não faltou nenhuma hora, mas o código já trata isso: se faltar uma hora, repetimos a hora anterior só para calcular os lags e deixamos essa hora e as 24 seguintes fora do MAE e do MSE.

**Slide 13, série coletada (35 s)**
> Esta é a série que os modelos recebem: sucesso à esquerda, erro à direita. A parte cinza *[apontar]* são as 24 horas de histórico, e as linhas pontilhadas marcam onde terminam as partições P1, P2 e P3. Embaixo está o começo do CSV: uma linha por hora, 96 linhas, com o horário, os sucessos e os erros. Dá para ver que o padrão se repete quase igual todo dia, e isso vai ser importante nos resultados.
>
> Agora o(a) ___ vai explicar os modelos de referência.

---

## Apresentador 3: slides 14 a 17 (~3 min)

**Slide 14, os 7 baselines (50 s)**
> Os baselines são regras simples, sem treino, que servem de régua para o modelo de machine learning. O lag de k horas *[apontar a fórmula]* repete o valor de k horas atrás: o lag 1 hora usa a hora anterior, e o lag 24 horas usa a mesma hora de ontem. A média móvel *[apontar a segunda fórmula]* faz a média das m horas anteriores. Nenhum deles usa a hora que está sendo prevista, só o passado.

**Slide 15, as 4 partições (50 s)**
> Dividimos os 3 dias avaliados em quatro partições acumuladas: as primeiras 18, 36, 54 e 72 horas *[apontar as barras]*. Assim vemos se o erro muda quando o histórico cresce. Antes delas ficam as 24 horas de histórico *[apontar o bloco cinza]*, por isso todos os modelos já têm valor na P1. Em cada partição calculamos duas métricas. O MAE *[apontar]* é a média do erro absoluto: quantas requisições por hora o modelo erra, em média. O MSE é a média do erro ao quadrado, que castiga mais os erros grandes.

**Slide 16, MAE de sucesso (40 s)**
> A tabela está ordenada do melhor para o pior na P4. O melhor foi o **lag 24 horas**: erra em média **67 requisições por hora**, menos de 2% de uma média de 4.200 por hora. Em **2º lugar ficou o Random Forest** *[apontar a linha verde]*, com **284**, bem à frente do lag 1 hora, com 575. E as médias móveis e o lag 12 horas erram muito mais, porque misturam horas de pico com horas de madrugada.

**Slide 17, MSE de sucesso (40 s)**
> No MSE a ordem se confirma: o lag 24 horas tem 7 mil, o Random Forest 200 mil e o lag 1 hora 463 mil. Os números ficam grandes porque o erro é elevado ao quadrado, por isso mostramos em milhares. O Random Forest tem MSE menos da metade do lag 1 hora, então ele não só erra menos na média, como também erra menos forte nos picos.
>
> Agora o(a) ___ vai mostrar os resultados de erro e as features.

---

## Apresentador 4: slides 18 a 23 (~3 min 30 s)

**Slide 18, MAE de erro (40 s)**
> Para a série de erros, o resultado se repete: o **lag 24 horas** é o melhor, errando **46 erros por hora**. O **Random Forest** ficou de novo em **2º**, com **135**, menos da metade do lag 1 hora, que errou 310.

**Slide 19, MSE de erro (40 s)**
> No MSE de erro a ordem é a mesma: o lag 24 horas tem 5 mil, o Random Forest 50 mil e o lag 1 hora 152 mil. O Random Forest tem um terço do MSE do lag 1 hora.

**Slide 20, análise executada (30 s)**
> Este é o terminal com a análise rodando de verdade sobre os dados coletados. O script lê o CSV de 96 horas, calcula os sete baselines e o Random Forest e imprime o ranking da P4 para sucesso e para erro. As tabelas que mostramos saem desta execução.

**Slide 21, feature engineering (50 s)**
> Para o Random Forest transformamos a série em colunas. Em **calendário** *[apontar cada card]* ficam a hora e o período do dia, porque o tráfego segue o relógio. Em **memória** ficam os lags de 1, 2, 3 e 24 horas. Em **janelas** ficam médias e desvios de 3 a 24 horas, que medem o nível e a instabilidade. Em **tendência** ficam a variação de uma hora para outra e a outra série. Todas usam só o passado. Não usamos dia da semana porque, em 4 dias, cada dia apareceria uma vez só.

**Slide 22, features do RF, sucesso (25 s)**
> Para prever sucesso, o Random Forest se apoiou principalmente no lag de 1 hora, com 71% da importância, e depois no número de erros da hora anterior, com 15%.

**Slide 23, features do RF, erro (25 s)**
> Para prever erro, a feature mais usada foi o número de **sucessos** da hora anterior, com 89%. Isso mostra que os erros acompanham o volume de tráfego: quando a API recebe mais requisições, mais delas falham.
>
> Agora o(a) ___ vai comparar o Random Forest com os baselines.

---

## Apresentador 5: slides 24 a 29 (~3 min)

**Slide 24, real × previsões, sucesso (35 s)**
> O Random Forest foi avaliado em walk-forward: a cada hora ele treina só com as horas anteriores e prevê a seguinte, sem ver o futuro. A linha preta *[apontar]* é o valor real, a tracejada é o lag 24 horas e a laranja é o Random Forest. O lag 24 horas fica quase em cima da linha real. O Random Forest erra mais nas primeiras horas, quando tinha pouco histórico, e depois praticamente acompanha a linha real.

**Slide 25, MAE de P1 a P4, sucesso (25 s)**
> Aqui o MAE de cada modelo em cada partição. O Random Forest *[apontar a linha preta grossa]* caiu de **691 na P1 para 284 na P4**, menos da metade. É o único que melhora bastante com mais histórico, porque é o único que aprende. Os baselines ficam praticamente na mesma.

**Slide 26, real × previsões, erro (25 s)**
> Para os erros acontece o mesmo: o lag 24 horas acompanha a linha real, e o Random Forest fica mais longe só nas primeiras horas e se aproxima depois.

**Slide 27, MAE de P1 a P4, erro (25 s)**
> E o Random Forest em erro também melhora: de **275 na P1 para 135 na P4**.

**Slide 28, considerações finais (60 s)**
> Resumindo *[apontar os números]*: em sucesso, o lag 24 horas teve MAE 67 contra 284 do Random Forest; em erro, 46 contra 135. O Random Forest ficou em 2º de 8 nas duas séries. **Por que o Random Forest não venceu?** O tráfego desse gerador repete quase o mesmo padrão todo dia, então a mesma hora de ontem já é uma previsão excelente, sem treino nenhum. O Random Forest se apoiou mais na hora anterior e teve poucas horas para aprender: cada hora do dia apareceu no máximo 4 vezes no treino. Mesmo assim, ele caiu o erro pela metade da P1 para a P4. **Sobre o lag 24 horas** *[apontar o card verde]*: foi para ele valer desde a P1 que coletamos 96 horas. Para a empresa, a conclusão é que observabilidade mais previsão permitem escalar antes do pico. O próximo passo é coletar mais dias, para o modelo ver cada hora várias vezes.

**Slide 29, referências (5 s)**
> Estas são as nossas referências. Obrigado, professor, ficamos à disposição para perguntas.

---

## O que TODOS precisam saber responder

- **Por que 96 h e não 72 h?** O enunciado pede para avaliar os últimos 3 dias. O dia a mais serve de histórico: o lag 24 h e a média de 24 h já têm valor desde a primeira hora da P1, e o Random Forest começa com um dia de treino.
- **Por que o lag 24 h foi o melhor?** O gerador repete quase o mesmo padrão todo dia, então a mesma hora de ontem já acerta quase tudo.
- **O Random Forest serve para alguma coisa então?** Sim: ficou em 2º, bem à frente do lag 1 hora e das médias móveis, e caiu o erro pela metade da P1 para a P4. Com mais dias de coleta ele tende a melhorar ainda mais.
- **MAE × MSE?** O MAE é o erro médio em requisições por hora. O MSE eleva o erro ao quadrado e castiga mais os erros grandes, nos picos.
- **O que é walk-forward?** A cada hora o modelo treina só com o passado e prevê a próxima hora, como seria na vida real, sem vazar o futuro.
- **Como trataram horas sem dado?** Repetimos a hora anterior só para os lags e tiramos essa hora e as 24 seguintes das métricas. Nesta coleta não faltou nenhuma hora.
- **Por que não usaram dia da semana?** Em 4 dias, cada dia da semana apareceria uma vez só, e o modelo não teria como aprender.
- **Como o Prometheus coleta?** Lê o /metrics da API a cada 5 segundos. Para o modelo usamos o aumento do contador em cada hora.
