# Checklist do barema da OAT 4: onde cada ponto está nos slides

O código **não é avaliado**. Só conta o que for **mostrado e falado** na apresentação. São 10 pontos em cada disciplina.

| # | Critério do barema | Pontos | Completa (29) | Curta (21) | O que **falar** para garantir o ponto |
|---|---|---|---|---|---|
| 1 | Ambiente Prometheus-Grafana | 1,0 | 4 e 5 | 4 e 5 | 4 containers Up, target **UP**, scrape a cada 5 s |
| 2 | Dashboards (sucesso e erro) | 1,0 | 6 a 11 | 6 e 7 | Um dashboard para 2xx e outro para 4xx/5xx; o painel por hora é a série dos modelos |
| 3 | Coleta de 3 dias | 1,0 | 12 e 13 | 8 e 9 | 96 h coletadas, **72 h avaliadas**; 303 mil sucessos e 111 mil erros; nenhuma hora faltou; CSV com timestamp, sucesso e erro |
| 4 | 7 baselines (sucesso e erro) | 1,5 | 14 | 10 | Lag 1/3/12/24 h e média móvel 3/12/24 h, **só com o passado**, nas duas séries |
| 5 | Partições com MAE e MSE | 1,5 | 15 a 19 | 11 a 15 | 18/36/54/72 h **acumuladas**; o que é MAE e MSE; ler o melhor e o RF em cada tabela |
| 6 | Feature Engineering | 1,0 | 21 a 23 | 16 | Os 4 grupos e **por que** cada um; sem dia da semana porque em 4 dias cada dia aparece 1 vez |
| 7 | Modelo de ML e comparação crítica | 1,0 | 24 a 28 | 17 a 20 | Walk-forward; RF em **2º de 8** nas duas séries; caiu de 691 para 284 (sucesso) e de 275 para 135 (erro); **por que** o lag 24 h venceu |
| 8 | Domínio e participação | 1,0 | roteiro | roteiro | **Todos falam**; todos sabem as respostas do fim do roteiro |
| 9 | Fontes, títulos e número de páginas | 0,25 | todos | todos | Modelo da disciplina, título em todo slide, número na página |
| 10 | Resolução e tamanho das imagens | 0,25 | todos | todos | Prints em alta resolução e texto legível (já conferido) |
| 11 | Agenda | 0,25 | 2 | 2 | Falar a agenda em 1 frase |
| 12 | Problema da MecâniQA e objetivo do MVP | 0,25 | 3 | 3 | Picos, falhas e ociosidade; **objetivo**: prever a próxima hora para escalar antes do pico |

## Regras que zeram a nota (cuidado)

- **Fora do padrão = zero.** Usar o Modelo de Apresentação da disciplina (já usado) e o arquivo com o nome **`mecaniQA_oat4_macapa.pdf`**.
- **Etapa não mostrada = não pontua.** Não pulem slide nenhum, mesmo com pressa.
- **Todos os membros participam.** Membro ausente sem justificativa fica com zero.
- **Apresentar entre 02/12 e 09/12** e entregar o PDF no Blackboard **antes** do dia.

## Onde a equipe costuma perder ponto com este professor

1. **Ler o slide em vez de explicar.** Ele cobra domínio: olhar para ele e apontar.
2. **Não falar os números.** O barema pede para provar "matematicamente e visualmente": cada tabela tem um número dito em voz alta.
3. **Não justificar escolhas.** Ter pronto: por que 96 h, por que Random Forest, por que essas features, por que o lag 24 h venceu.
4. **Travar na arguição.** Todos estudam a seção "Se o professor perguntar" do roteiro.
