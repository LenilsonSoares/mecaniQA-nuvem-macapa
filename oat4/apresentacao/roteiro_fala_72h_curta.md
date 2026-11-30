# Roteiro de fala: OAT 4, versão curta (19 slides, ~7 min)

Números da versão de **72 h** (27/11 17:00 a 30/11 16:00). Arquivo dos slides: `mecaniQA_oat4_macapa_72h_curta.pdf`.

São cerca de **1 min 25 s por pessoa**. Treinem com cronômetro: se passar de 1 min 30 s, cortem frase, não acelerem a fala.

| Quem | Slides | Assunto | Tempo |
|---|---|---|---|
| Apresentador 1: __________ | 1 a 4 | abertura, problema e arquitetura | ~1 min 25 s |
| Apresentador 2: __________ | 5 a 9 | ambiente, dashboards e coleta | ~1 min 30 s |
| Apresentador 3: __________ | 10 a 13 | baselines, partições e resultados de sucesso | ~1 min 25 s |
| Apresentador 4: __________ | 14 a 16 | resultados de erro e features | ~1 min 20 s |
| Apresentador 5: __________ | 17 a 19 | Random Forest e conclusão | ~1 min 25 s |

**Regras para todos**
- Não leiam o slide: olhem para o professor e **apontem** para o que estão falando.
- Falem os **números** de cada tabela.
- Passem a vez com uma frase curta: "Agora o(a) ___ mostra…".

---

## Apresentador 1: slides 1 a 4 (~1 min 25 s)

**Slide 1, capa (10 s)**
> Boa noite, professor. Somos a equipe Macapá. Nesta OAT 4 monitoramos a API da MecâniQA com Prometheus e Grafana e previmos as requisições com sucesso e com erro da próxima hora.

**Slide 2, agenda (10 s)**
> Vamos mostrar o problema, o ambiente e a coleta, os baselines e as partições, e por fim o Random Forest.

**Slide 3, o problema (30 s)**
> A MecâniQA atende oficinas de Feira de Santana e região, e na Fase 4 o sistema já está na nuvem. Isso trouxe três problemas *[apontar os cards]*: picos que deixam a API lenta, rajadas de erros e máquina sobrando de madrugada. O objetivo do MVP *[apontar o card verde]* é ver a API em tempo real e prever a próxima hora, para escalar antes do pico.

**Slide 4, arquitetura (35 s)**
> *[Seguir as setas.]* O gerador simula as oficinas chamando a API Django. Cada resposta soma num contador: o de sucesso para 2xx e o de erro para 4xx e 5xx. O Prometheus lê esses contadores a cada 5 segundos, o Grafana mostra os dashboards, e exportamos do Prometheus a série hora a hora para os modelos. São quatro containers no Docker Compose, que voltam sozinhos se o Docker reiniciar.
>
> Agora o(a) ___ mostra o ambiente funcionando.

---

## Apresentador 2: slides 5 a 9 (~1 min 30 s)

**Slide 5, ambiente (20 s)**
> No terminal *[apontar]* os quatro serviços estão Up, e na tela de Targets do Prometheus a API aparece como UP: as métricas estão sendo coletadas a cada 5 segundos.

**Slide 6, dashboard de sucesso (15 s)**
> No dashboard de sucesso, cada barra é o total de uma hora: perto de mil de madrugada e quase 8 mil no pico. É essa série que vai para os modelos.

**Slide 7, dashboard de erro (15 s)**
> No dashboard de erro o ciclo é o mesmo: cerca de 100 erros por hora de madrugada e quase 4 mil no pico.

**Slide 8, coleta (25 s)**
> Em 72 horas foram 303 mil sucessos e 111 mil erros *[apontar os números]*. Cuidado importante *[apontar o card verde]*: o lag de 24 horas precisa do dia anterior, então na P1 ele fica sem resultado. Não faltou nenhuma hora, mas se faltasse, o código tira essa hora das métricas.

**Slide 9, série coletada (15 s)**
> Esta é a série: uma linha por hora, com sucessos e erros. Reparem que o padrão se repete quase igual todo dia.
>
> Agora o(a) ___ explica os modelos de referência.

---

## Apresentador 3: slides 10 a 13 (~1 min 25 s)

**Slide 10, baselines (25 s)**
> Os 7 baselines são regras sem treino que servem de régua. O lag de k horas *[apontar a fórmula]* repete o valor de k horas atrás, e o lag 24 horas usa a mesma hora de ontem. A média móvel faz a média das últimas m horas. Todos usam só o passado.

**Slide 11, partições (25 s)**
> Dividimos as 72 horas em partições acumuladas de 18, 36, 54 e 72 horas *[apontar as barras]*. Em cada uma calculamos o MAE, o erro médio em requisições por hora, e o MSE, que eleva o erro ao quadrado e castiga mais os erros grandes.

**Slide 12, MAE de sucesso (20 s)**
> O melhor foi o **lag 24 horas**, errando só **71 requisições por hora**, menos de 2% da média. O Random Forest *[apontar a linha verde]* ficou em 3º, com **650**.

**Slide 13, MSE de sucesso (15 s)**
> No MSE a ordem se confirma: o lag 24 horas tem 8 mil, e o Random Forest tem 932 mil, porque erra forte nas horas de pico.
>
> Agora o(a) ___ mostra os erros e as features.

---

## Apresentador 4: slides 14 a 16 (~1 min 20 s)

**Slide 14, MAE de erro (20 s)**
> Na série de erros, o **lag 24 horas** de novo é o melhor, com **46 por hora**. O Random Forest ficou em 2º, com **303**, empatado com o lag 1 hora.

**Slide 15, MSE de erro (15 s)**
> No MSE, o lag 1 hora passa à frente do Random Forest: o Random Forest acerta bem na média, mas erra mais forte em algumas horas.

**Slide 16, feature engineering (45 s)**
> Para o Random Forest criamos quatro grupos de features *[apontar cada card]*: **calendário**, com hora e período do dia; **memória**, com os lags de 1, 2, 3 e 24 horas; **janelas**, com média e desvio; e **tendência**, com a variação entre horas e a outra série. Todas usam só o passado. A que ele mais usou foi o valor da hora anterior. Para prever erro, a mais usada foi o número de sucessos da hora anterior: os erros acompanham o volume de tráfego.
>
> Agora o(a) ___ compara o Random Forest com os baselines.

---

## Apresentador 5: slides 17 a 19 (~1 min 25 s)

**Slide 17, real × previsões (25 s)**
> O Random Forest foi avaliado em walk-forward: a cada hora treina só com o passado e prevê a seguinte. A linha preta é o real, a tracejada é o lag 24 horas, quase em cima, e a laranja é o Random Forest, que erra mais no começo e melhora com mais histórico.

**Slide 18, considerações finais (55 s)**
> Resumindo: em sucesso, o lag 24 horas teve MAE 71 contra 650 do Random Forest; em erro, 46 contra 303. **Por que o Random Forest não venceu?** O tráfego repete quase o mesmo padrão todo dia, então a mesma hora de ontem já acerta quase tudo, e o Random Forest viu cada hora do dia só duas ou três vezes no treino. Mesmo assim, ele melhorou bastante da P1 para a P4. Para a MecâniQA, a conclusão é que observabilidade com previsão permite escalar antes do pico, e o próximo passo é coletar mais dias.

**Slide 19, referências (5 s)**
> Estas são as nossas referências. Obrigado, professor, ficamos à disposição para perguntas.

---

## Se o professor perguntar (todos precisam saber)

- **Por que o lag 24 h ganhou?** O gerador repete o mesmo padrão todo dia, então a mesma hora de ontem acerta quase tudo.
- **Por que o lag 24 h não tem valor na P1?** Nas primeiras 18 horas ainda não existe "a mesma hora de ontem".
- **MAE × MSE?** O MAE é o erro médio em requisições por hora. O MSE eleva ao quadrado e pesa mais os erros grandes, nos picos.
- **Walk-forward?** O modelo treina só com o passado e prevê a próxima hora, sem vazar o futuro.
- **Horas sem dado?** Repetimos a hora anterior só para os lags e tiramos essa hora e as 24 seguintes das métricas. Aqui não faltou nenhuma hora.
- **Por que não usaram dia da semana?** Com poucos dias, cada dia da semana apareceria uma vez só.
- **Onde estão os outros gráficos?** Os painéis por minuto, por status, 4xx × 5xx, a importância das features e a evolução do MAE estão na versão completa. Tiramos para caber no tempo.
