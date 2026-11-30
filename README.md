# INF1771 – Trabalho 2: Agente Lógico

Agente autônomo que explora um labirinto 12×12 no estilo do Mundo do Wumpus, coleta os 3 ouros e volta para a origem [1,1]. O agente conhece apenas suas percepções e a própria memória. Toda a representação do conhecimento, a inferência, o planejamento e a escolha de ações ficam em Prolog ([main.pl](main.pl)). O Python ([gmap.py](gmap.py)) só exibe o jogo e repassa as ações.

## Mapas

| Fácil | Médio | Difícil |
|---|---|---|
| ![Mapa Fácil](mapa-facil.png) | ![Mapa Médio](mapa-medio.png) | ![Mapa Difícil](mapa-dificil.png) |

## Como executar

```bash
python gmap.py                       # mapa.pl, controle manual
python gmap.py mapa-dificil.pl --auto  # outro mapa, agente jogando sozinho
```

Teclas: setas (virar/andar), `espaço` (pegar), `s` (sair, só em [1,1]), `r` (reiniciar o mapa), `m` (mostrar/esconder o mapa real, só para depuração).

A barra de status mostra pontuação, energia, ouros, ações e o motivo do fim da partida. Ao terminar, o resultado também sai no terminal (`RESULTADO mapa=... pontuacao=... ouros=... sobreviveu=... acoes=... motivo=...`).

Os mapas são lidos por `carrega_mapa/1`, que importa só os fatos `tile/3` e `map_size/2` do arquivo. Assim dá para trocar de mapa sem editar o código e sem colocar a matriz na base do agente.

---

## Ciclo percepção → decisão → ação

1. **Decisão**: o Python consulta `executa_acao(X)`, que devolve `andar`, `virar_direita`, `virar_esquerda`, `pegar`, `sair` ou `parar`.
2. **Ação**: o Python chama `executa(X)`, que é o ponto único de entrada (usado pelo autoplay, pelo teclado e pelos testes). Ele executa a ação, conta ações e ouros, chama `atualiza_obs` (percepção e inferência) e `verifica_player` (efeitos da casa), e avança o plano de rota.
3. A partida termina quando o agente morre, quando ele sai em [1,1] (`sair`) ou quando ele desiste (`parar`).

## Base de conhecimento

O agente guarda apenas o que percebeu ou deduziu:

| Fato | Significado |
|---|---|
| `percepcao(X,Y,L)` | sinais sentidos em (X,Y): `brisa`, `palmas`, `passos` |
| `pisou(X,Y)` | o agente esteve em (X,Y) e sabe o que havia ali |
| `visitado(X,Y)` | casa de onde o agente saiu andando |
| `perigo_confirmado(X,Y,P)` | perigo `poco`, `teleporte` ou `inimigo` provado em (X,Y) |
| `memory(X,Y,L)` | nas casas pisadas, o que o agente encontrou (usado na inferência e na decisão); nas demais, os sinais dos perigos ainda possíveis (para a interface) |
| `certeza(X,Y)` | casa pisada, segura ou com perigo provado (para a interface) |

Cada perigo produz um sinal nas 4 casas vizinhas: `poco → brisa`, `teleporte → palmas`, `inimigo → passos`.

### Regras de inferência

- **`sem_perigo(X,Y,P)`**: o agente sabe que (X,Y) não tem P em três casos:
  1. ele pisou lá e não encontrou P;
  2. alguma vizinha de (X,Y) foi percebida sem o sinal de P;
  3. já foi provado outro perigo em (X,Y) (cada casa tem um único elemento).
- **`pode_ter(X,Y,P)`**: nada do que se sabe exclui P em (X,Y).
- **`segura(X,Y)`**: a casa tem alguma informação e nenhum perigo é possível nela.
- **`fronteira(X,Y)`**: casa segura onde o agente ainda não esteve.
- **`novo_perigo(X,Y,P)`**: P fica provado em (X,Y) quando:
  1. o agente esteve lá e encontrou P, ou
  2. uma casa sentiu o sinal de P e só uma das vizinhas dela ainda pode ter P.
- **`infere`** aplica `novo_perigo` até não sobrar nada novo, porque cada prova pode excluir perigos em outras casas e gerar provas novas.

Essa inferência substitui a dedução original do projeto-base (`observacao_certeza`), que às vezes marcava um perigo como certo sem que ele fosse o único possível.

## Política de decisão (`executa_acao/1`)

As regras são testadas em ordem de prioridade, e cada uma termina com corte:

| # | Situação | Ação |
|---|---|---|
| 1 | partida encerrada | nenhuma |
| 1b | está na casa de um inimigo | foge pela saída segura mais rápida (cada ação ali é mais um golpe) |
| 2 | sente brilho | `pegar` |
| 3 | sente reflexo e vale a pena (energia ≤ 50, ou ≤ 80 sem fronteira segura) | `pegar` |
| 4 | há um plano em andamento | segue o plano |
| 5 | já pegou os 3 ouros (ou passou de 1500 ações) | volta a [1,1] e `sair` |
| 6 | existe fronteira segura | vai até a mais próxima |
| 7a | energia ≤ 80 e conhece um item de energia | vai buscá-lo antes de arriscar |
| 7b | só restam casas incertas | arrisca a de menor custo esperado, se compensar |
| 7c | arriscar não compensa | volta a [1,1] e `sair` (sem rota segura: `parar`) |
| 8 | nada se aplica | ação aleatória (na prática nunca chega aqui) |

### Planejamento de rotas

É uma busca em largura sobre estados `(X, Y, Direção)` que só passa por casas seguras. Virar e andar custam 1 ponto cada, então a rota com menos ações também é a mais barata, já contando as viradas. O plano fica guardado em `plano(Acoes, EstadoEsperado)`. Se algo inesperado acontece (um teletransporte, por exemplo), o plano é descartado e a rota é recalculada.

### Avaliação de risco

Quando não há fronteira segura, o agente avalia as casas incertas vizinhas da região conhecida:

- **Probabilidade de cada perigo**: cada casa que sentiu o sinal divide a "culpa" entre as vizinhas que ainda podem ter o perigo. Casas sem informação usam a proporção do mapa (8/144 poços, 4/144 teletransportes, 4/144 inimigos).
- **Custo de cada perigo**:
  - poço: 1000 mais o valor dos ouros que faltam;
  - inimigo: chance exata de morrer com a energia atual e o número de golpes (soma de danos sorteados, com `d` e `D` igualmente prováveis) mais a energia perdida. O agente entra na casa já de frente para uma saída segura, para levar o mínimo de golpes;
  - teletransporte: chance de cair num poço mais o desvio, com peso alto e custo crescente a cada uso. Teletransportes já conhecidos também servem como forma de sair de uma região sem saída.
- **Decisão**: o agente arrisca apenas se o custo esperado for ≤ 0,5 × o valor dos ouros que ainda faltam. Entre candidatas de custo parecido, vai à mais próxima.

Os parâmetros ficam no topo da seção de decisão em [main.pl](main.pl): `fator_ganho`, `peso_teleporte`, `voltar_ao_inicio` e `limite_acoes`.

### O agente não consulta o mapa real

`executa_acao/1` usa somente `percepcao`, `pisou`, `visitado`, `perigo_confirmado`, `memory`, `posicao`, `energia`, o tamanho do mapa (`map_size`) e os controles do próprio agente (plano, contadores de ouros e ações, riscos já corridos). O mapa real (`tile/3`) é lido apenas pelos "sensores" (`observacoes/1`, que gera a percepção da posição atual) e pelos efeitos do jogo (`verifica_player`, `pegar`, `set_real`). Isso é verificado automaticamente (ver abaixo).

---

## Testes

| Comando | O que faz |
|---|---|
| `python testes/executa_testes.py` | 30 partidas por mapa sem interface, com sementes fixas; grava [resultados.csv](testes/resultados/resultados.csv) e [resumo.md](testes/resultados/resumo.md) |
| `swipl main.pl testes/testes_unitarios.pl` | 37 testes unitários (plunit) para mapas, inferência, rotas e decisão, usando os mapas 3×3 de `testes/mapa_teste_*.pl` |
| `swipl -g verifica_decisao -t halt main.pl testes/verifica_decisao.pl` | percorre todo predicado alcançável a partir de `executa_acao/1` e falha se algum chegar a `tile/3`, `adjacentes/1` ou `observacoes/1` |
| `swipl main.pl testes/verifica_kb.pl -- 50` | joga partidas aleatórias e confere cada casa marcada como segura e cada perigo provado contra o mapa real |
| `swipl main.pl testes/joga_agente.pl` | joga com a política real e acusa se o agente andou para um perigo numa casa que ele tinha marcado como segura |

### Resultados (30 partidas por mapa, sementes 1–30)

| Mapa | Pontuação média | Mín – Máx | Ouros (média) | Partidas com 3 ouros | Sobreviveu | Ações (média) |
|---|---|---|---|---|---|---|
| Fácil | 1280,0 | 1280 – 1280 | 3,00 | 30/30 | 30/30 (100%) | 208,0 |
| Médio | 1060,3 | 255 – 1099 | 2,93 | 29/30 | 29/30 (97%) | 382,7 |
| Difícil | 1064,2 | 1058 – 1083 | 3,00 | 30/30 | 30/30 (100%) | 411,9 |

Verificações:

- A decisão não alcança o mapa real (OK).
- 37/37 testes unitários passam.
- `verifica_kb`: 0 erros em 150 partidas. Cerca de 107 mil marcações de casa segura e 8 mil de perigo provado foram conferidas (a mesma casa é conferida várias vezes ao longo da partida).
- `joga_agente`: o agente nunca andou para um perigo numa casa marcada como segura.

A única morte (mapa médio, semente 25) aconteceu numa casa em que o agente já tinha provado haver um inimigo e escolheu entrar mesmo assim, com 80 de energia. O inimigo era grande e sorteou o dano máximo (80). A chance de morte calculada era de cerca de 1,6% (1/31 de chance de dano 80 × 1/2 de ser `D`), dentro do limite aceito pela política.

## Limitações

- **O risco é inevitável em alguns mapas.** Quando os ouros só são alcançáveis passando por casas incertas, o agente precisa arriscar. A política minimiza a perda esperada, mas não elimina o azar (o caso da semente 25).
- **As proporções a priori são fixas.** Os valores 8/144, 4/144 e 4/144 vêm do enunciado, mas o mapa fácil tem 5 poços e 3 teletransportadores, então ali a estimativa fica acima do real.
- **As probabilidades são heurísticas.** A divisão da culpa entre vizinhas trata cada sinal de forma independente. Não é inferência probabilística exata sobre todas as configurações possíveis.
- **`d` e `D` são indistinguíveis.** As duas geram `passos`, então o agente supõe 50% de chance para cada.
- **O teletransporte é imprevisível.** O destino é sorteado em todo o mapa, inclusive poços, por isso ele fica como último recurso (`peso_teleporte(16)`).
- **A exploração é gulosa.** A BFS minimiza o número de ações, mas não considera o valor de informação de cada casa nova. O agente sempre vai à fronteira segura mais próxima, mesmo que outra revelasse mais.
- **Os parâmetros foram ajustados nos mapas fornecidos.** Os valores de `fator_ganho` e `peso_teleporte` podem não ser os melhores em mapas muito diferentes.

## Estrutura

```
main.pl              agente: KB, inferência, planejamento, decisão + regras do jogo
gmap.py              interface pygame (python gmap.py [mapa] [--auto])
mapa*.pl             mapas (mapa.pl tem o mesmo conteúdo do médio; os testes usam mapa-facil/medio/dificil.pl)
testes/
  executa_testes.py  bateria de partidas e registro de resultados
  testes_unitarios.pl, verifica_decisao.pl, verifica_kb.pl, joga_agente.pl
  mapa_teste_*.pl    mapas 3×3 dos testes unitários
  resultados/        resultados.csv e resumo.md
```
