# DECISIONS — decisões de desenho

> [English version](DECISIONS.md)

Cada entrada: o que foi decidido, alternativas, por quê, e como reverter.

## D0 — Arquivo de progresso chama-se `CHECKPOINT.md`
- **Decisão:** o `PROGRESS.md` do `CLAUDE.md` é o `CHECKPOINT.md` (pedido explícito do usuário).
- **Reverter:** `git mv CHECKPOINT.md PROGRESS.md`.

## D1 — Sem dependências para RNG, CSV, JSON e TOML
- **Decisão:** PRNG (SplitMix64/xoshiro256**), escrita de CSV/JSON e um parser de um
  subconjunto de TOML são implementados à mão.
- **Alternativas:** `rand`, `serde`/`serde_json`, `toml`.
- **Por quê:** a regra de dependências mínimas (seção 2) e o determinismo bit a bit
  (invariante 7) — um PRNG próprio não muda de comportamento com atualizações de crates.
- **Reverter:** trocar os módulos `rng`, `json`, `toml_lite` pelos crates equivalentes.

## D2 — Dependências aceitas
- `proptest` (dev): exigido pela seção 3.
- `minilp` (dev, só em `loopsettle-topology`): oráculo de PL nos testes da CDFD (seção 7, Fase 2).
- `wasm-bindgen` (só em `loopsettle-wasm`): bindings do navegador; sem ele seria preciso
  escrever a ABI JS↔wasm à mão.

## D3 — Liquidez de um motor = pico de queda do saldo com saldo "ilimitado"
- **Decisão:** para medir a liquidez que cada motor exige, todos os participantes começam
  com `UNLIMITED = 2^50` centavos; a liquidez necessária é `saldo_inicial − menor saldo`.
  No `GrossRealTime` isso coincide com o UB (provado por teste de propriedade).
- **Alternativas:** busca binária do menor saldo inicial que não gera rejeições/atrasos
  acima de um limite (mais cara: várias execuções por participante).
- **Por quê:** corresponde à medida atribuída a Hellqvist & Korpinen (liquidez como máximo
  da posição devedora acumulada — **confirmada no texto integral**, BoFER 7/2021 p. 3–4: o
  "limite superior" no instantâneo e a mínima das posições de fim de ciclo com ciclos), roda em uma única passada e mantém a invariante 3 (saldo nunca
  negativo) válida mesmo no modo de medição.
- **Reverter / alternativa:** os motores também aceitam saldos finitos (modo restrito),
  usado no experimento com `QueueOnShortfall` (ver D-futuras).

## D4 — Hodge sobre o grafo **líquido**, com normas L2 e L1
- **Decisão:** a decomposição de Hodge usa o fluxo líquido bilateral (uma aresta por par,
  orientada do pagador líquido). Reportamos `‖curl‖/‖F‖` (L2, a "fração circular" da seção 5),
  `‖curl+harm‖/‖F‖` (L2) e `Σ|curl+harm| / ΣF` (L1, mesma unidade monetária da CDFD e do
  netting, usada na "escada"). No grafo bruto, a parte bilateral compensada (2-ciclos) é
  somada à massa L1 de Hodge, para comparar com CDFD/ciclos brutos.
- **Alternativas:** só L2 (padrão na literatura de Hodge) — mas não é comparável com valores
  em reais; Hodge sobre fluxo bruto — matematicamente não definido (o fluxo de aresta do
  complexo é antissimétrico).
- **Por quê:** a escada (Hodge ≥ CDFD ≥ ciclos) só faz sentido na mesma unidade. Resultado
  observado: a massa L1 de Hodge pode passar de 100% do fluxo (componentes com sinal oposto
  ao fluxo), o que mostra que Hodge é diagnóstico, não montante compensável.
- **Triângulos:** limite configurável `HodgeConfig::max_triangles` (padrão 500 mil); ciclos
  não cobertos vão para o componente harmônico (reportado à parte).
- **Reverter:** `Ladder::hodge_curl_l2` já está disponível; trocar a coluna usada na escada.

## D5 — CDFD máxima via transbordo de custo mínimo (caminhos mínimos sucessivos)
- **Decisão:** em vez de "circulação de custo −1" com cancelamento de ciclos negativos,
  resolvemos o problema equivalente: minimizar `Σ d_e` com `0 ≤ d ≤ F` e mesma divergência
  de `F` (custos unitários não negativos), por caminhos mínimos sucessivos com Dijkstra +
  potenciais de Johnson, em centavos inteiros. `c = F − d`.
- **Alternativas:** cancelamento de ciclos negativos (mínimo ciclo médio); PL genérico.
- **Por quê:** é exato, inteiro, sem dependências e simples; custos não negativos evitam
  Bellman-Ford. Validado contra `minilp` em 1.000 grafos aleatórios.
- **Reverter:** substituir `cdfd::cdfd_max`; o teste de oráculo continua valendo.

## D6 — (feito em 12/11/2026: `cdfd_bff.rs`, Algoritmo 2 do artigo, coluna `cdfd_bff` da escada) — Variante proporcional/local da CDFD (BFF) adiada
- **Decisão:** não implementada nesta versão.
- **Por quê:** a especificação exata do algoritmo local precisa ser conferida no artigo
  (arXiv 2506.12546) antes de implementar; implementar "de memória" arriscaria publicar uma
  métrica com nome do artigo e semântica diferente. A CDFD máxima (teto estático) já
  responde à pergunta central.
- **Como completar:** ler a seção do algoritmo local no artigo, implementar em
  `cdfd.rs` como `cdfd_proportional`, e adicionar a coluna à escada.

## D7 — Netting por ciclos: DFS determinística com "arco corrente"
- **Decisão:** cancelamento guloso de ciclos (mínimo do ciclo), explorando arestas na ordem
  de entrada (determinístico), custo O(n·m). Roda no grafo bruto (inclui 2-ciclos
  bilaterais) e no líquido.
- **Alternativas:** ordem por valor (maiores primeiro), ciclos curtos primeiro.
- **Por quê:** reproduz o espírito de Bech & Soramäki (resolver gridlock cancelando ciclos)
  e é o algoritmo "realizável" mais simples; a CDFD dá o teto. A diferença entre os dois é
  reportada.
- **Reverter / alternativa:** mudar a ordem de `adj` em `netting.rs`.

## D8 — Processo de chegada: Poisson com taxa constante por hora
- **Decisão:** intensidade por partes (24 pesos horários), simulação exata por exponenciais.
- **Alternativas:** taxa contínua (ex.: soma de senoides) com *thinning*; processos com
  autoexcitação (Hawkes) para rajadas.
- **Por quê:** simples, exato, rápido e calibrável com dados horários se surgirem.
  Não modela rajadas (ex.: dia de pagamento de salário) — listado como limitação.
- **Reverter:** trocar `PaymentStream::next`.

## D9 — Recebedor por modelo gravitacional com viés recebedor
- **Decisão:** `P(j | i) ∝ atividade_j^β · viés_j · (1 + h·[mesma classe])`, `P(i→i) = 0`.
- **Por quê:** gera rede densa e majoritariamente recíproca (como o P2P do Pix) mais um
  componente direcional controlado (viés recebedor), sem precisar de dados bilaterais que
  não são públicos. Os parâmetros do viés controlam diretamente a fração circular e estão
  marcados `ASSUMPTION`; a análise de sensibilidade fica no experimento `baseline`.
- **Reverter:** pesos em `PaymentStream::with_population`.

## D10 — Calibração dos valores por mistura "corpo + cauda B2B"
- **Decisão:** a cauda de Pareto representa pagamentos empresariais grandes: sua
  probabilidade = participação do B2B na quantidade (4,30%) e sua média é resolvida para
  que carregue a participação do B2B no valor (52,05%); o corpo lognormal fica com o resto.
  O ticket médio (R$ 449,83) sai exato analiticamente.
- **Alternativas:** ajustar só o ticket médio (um parâmetro livre, cauda arbitrária);
  usar faixas de valor (não publicadas pela API).
- **Por quê:** usa dois agregados públicos em vez de um, e a fração de valor concentrada em
  poucos pagamentos grandes é o que mais pesa na liquidez.
- **Reverter:** `calibrate::apply`; ou sobrescrever `tail_prob`/`tail_xm_brl` no TOML.

## D11 — Tamanho dos participantes ∝ chaves Pix por ISPB
- **Decisão:** a participação de cada instituição como pagadora/recebedora usa a
  participação em chaves Pix (`ChavesPix`, 2026-09-30), dado público por participante.
- **Alternativas:** não há dado público de transações por participante na API usada.
- **Risco:** chaves ≠ transações (bancos digitais têm muitas chaves por cliente). Marcado como
  proxy SOURCED com ASSUMPTION embutida.

## D12 — Micro-ciclos: uma cabeça de fila por aresta, ciclos de até 6 participantes
- **Decisão:** filas FIFO por par (pagador, recebedor). A cada janela, DFS procura um ciclo
  dirigido entre arestas com fila não vazia (comprimento ≤ `max_cycle_len`, padrão 6) e tenta
  liquidar atomicamente **o pagamento mais antigo de cada aresta** do ciclo (`try_batch`).
  Se faltar saldo a algum participante para cobrir sua posição líquida no ciclo, a aresta de
  saída dele é bloqueada naquela janela e a busca continua. Repete até não haver ciclo.
- **Alternativas:** resolver um problema de otimização por janela (máximo subconjunto
  liquidável, como nos algoritmos de gridlock completos); combinar vários pagamentos da
  mesma aresta num ciclo.
- **Por quê:** é a forma mais simples, determinística e barata que respeita FIFO por aresta,
  atomicidade e o limite "nunca compensa mais que o menor pagamento do ciclo". Subestima o
  potencial de um otimizador completo — registrado como limitação.
- **Configurável:** `max_cycle_len` (`micro:<modo>:<janela>:<atraso>:<len>`).

## D13 — `QueueOnShortfall`: sem FIFO por pagador (bypass)
- **Decisão:** um pagamento liquida bruto na chegada se houver saldo, mesmo que o pagador
  tenha pagamentos mais antigos na fila; os enfileirados são re-tentados brutos a cada
  janela, em ordem de chegada (FIFO por aresta), e rejeitados no prazo se ainda faltar saldo.
- **Alternativas:** FIFO estrito por pagador (como em vários RTGS).
- **Por quê:** é o comportamento mais favorável à liquidação imediata do Pix. Efeito
  observado: com liquidez restrita, o bypass pode **aumentar** levemente a rejeição em valor
  (pagamentos novos consomem o saldo que liberaria os antigos). Documentado nos resultados.
- **Atualização, 11/11/2026:** o FIFO estrito por pagador agora é opção
  (`QueueDiscipline::StrictFifoPerPayer`, motor `micro:shortfall:<janela>:<atraso>:<len>:fifo`);
  o bypass continua padrão. A nova tentativa bruta agora vai até o ponto fixo em cada janela:
  antes, liberava no máximo um pagamento por aresta por janela (REVIEW 82).
- **Reverter:** omitir o sexto campo do motor (ou passar `bypass`).

## D14 — Pagamentos vencidos vão para bruto; se faltar saldo, rejeitados
- **Decisão:** no prazo `chegada + max_delay_ms` (exato, não arredondado à janela), o
  pagamento é tentado bruto; sem saldo, é rejeitado (como o Pix rejeita). Uma janela que
  coincide com o prazo roda antes (última chance de compensar).

## D15 — `DeferredNet` liquida sempre (DNS colateralizado)
- **Decisão:** cada ciclo aplica as posições líquidas sem checar saldo (pode ficar negativo
  no modo restrito); o atraso de cada pagamento é conhecido na chegada (próximo ciclo), então
  o motor guarda só os deltas por participante (memória O(n)).
- **Por quê:** é como se mede a liquidez de sistemas de compensação diferida (ex.: UPI,
  estudo finlandês): a necessidade é a posição devedora nos horários de liquidação.

## D16 — Interface: uma função wasm que devolve JSON; React só desenha
- **Decisão:** o wasm expõe `simulate(seed, participantes, pagamentos, janela, atraso,
  viés, fração de liquidez) -> string JSON`; o Web Worker chama e o React desenha em Canvas
  2D. Calibração pública embutida com `include_str!`. Limites: 50 participantes, 100 mil
  pagamentos. `wasm-opt` desligado (evita download extra; o .wasm tem 332 KB).
- **Alternativas:** expor objetos Rust ao JS (mais bindings, mais código de cola).
- **Por quê:** fronteira mínima e testável nativamente (`cargo test -p loopsettle-wasm`).

## D17 — Documentação e interface bilíngues (português e inglês)
- **Decisão:** o README tem duas seções completas (português e inglês), com capturas em cada
  idioma (`docs/img/` e `docs/img/en/`). **Nos demais arquivos o inglês é o padrão**, como é
  costume no GitHub: o nome sem sufixo é a versão em inglês e o gêmeo em português fica ao lado,
  com sufixo `.pt-BR.md` — `docs/<NOME>.md` ↔ `docs/<NOME>.pt-BR.md`, `DECISIONS.md` ↔
  `DECISIONS.pt-BR.md`, `REVIEW.md` ↔ `REVIEW.pt-BR.md`, `CHECKPOINT.md` ↔ `CHECKPOINT.pt-BR.md`,
  `results/SUMMARY.md` ↔ `results/SUMMARY.pt-BR.md` (ambos gerados por `scripts/summarize.py`);
  `data/README.md` e `results/README.md` têm os dois idiomas no mesmo arquivo. A interface web
  tem seletor PT/EN (`?lang=pt|en`, lembrado por visitante; padrão pelo idioma do navegador). O
  `CLAUDE.md` é o roteiro do dono para o agente de código e fica como foi escrito.
- **Alternativas:** `README.pt-BR.md` separado; português como nome padrão (rejeitado: um
  leitor de inglês que abre uma pasta no GitHub cairia no português).
- **Por quê:** pedido do usuário (documentação completa nos dois idiomas); o público-alvo
  (bancos centrais, pesquisadores de pagamentos, revisores do JOSS) é internacional.
- **Regra:** qualquer mudança num documento deve ser feita nos dois idiomas no mesmo commit.

## D18 — Heterogeneidade intradiária por classe de instituição (W2)
- **Decisão:** multiplicadores horários de saída e entrada por classe, opcionais, misturados a um
  perfil plano pela intensidade `profile_strength` λ e reescalados para que cada classe mantenha
  seu volume diário. O recebedor é sorteado em duas etapas exatas (classe pela hora, depois o
  participante), mantendo memória O(n²). λ = 0 mantém o caminho antigo do código, então todos os
  resultados anteriores continuam idênticos byte a byte.
- **Alternativas:** perfis por participante (sem dados para defini-los); rajadas de Hawkes (D8).
- **Por quê:** chegadas estacionárias fazem o potencial de fim de dia sumir com 1/√N;
  desequilíbrios sistemáticos são o único mecanismo que poderia fazer a compensação em horizontes
  longos importar em escala, então o estudo precisa mostrar os resultados com e sem eles.
- **Reverter:** `profile_strength = 0` (padrão).

## D19 — Viés recebedor calibrado, padrão mantido em 0,4
- **Decisão:** σ = 1,0 (faixa 0,8–1,2) é o valor calibrado no BCB WP 619; os experimentos que
  respondem à pergunta central (`robustness`, `heterogeneity`) o reportam ao lado de σ = 0,4. O
  padrão continua 0,4 para que os experimentos e figuras anteriores sigam comparáveis.
- **Alternativas:** mudar o padrão para 1,0 e regenerar todos os resultados.
- **Por quê:** σ = 1,0 deixa toda economia menor (LB/UB ≈ 0,97), então manter 0,4 como padrão é a
  escolha conservadora para a afirmação "as economias são pequenas"; o artigo deve citar os dois.
- **Reverter / alternativa:** pôr `receiver_bias_sigma = 1.0` nos TOMLs dos experimentos e rodar
  `make all`.

## D20 — Janelas de abastecimento: pré-financiamento medido dentro das janelas fechadas
- **Decisão:** fora do horário do STR a Conta PI não recebe aportes, então a necessidade relevante é
  o esvaziamento a partir do início de cada janela fechada (noites, fim de semana); dentro das
  janelas abertas, os aportes são considerados ilimitados. Cinco dias (quinta a segunda) com o
  perfil horário e os volumes por dia com fonte (`funding-windows`).
- **Alternativas:** modelar o comportamento de aportes e a remuneração da Conta PI; feriados.
- **Por quê:** é como o BCB descreve a restrição de liquidez (Relatório Anual do SPI 2024, p. 15;
  Relatório de Gestão do Pix 2023, p. 16).
- **Reverter:** o UB de um dia dos demais experimentos continua disponível.

## D21 — Os comandos para dados reais só produzem agregados
- **Decisão:** `loopsettle bound/settle` leem o arquivo em streaming, guardam só o estado por
  participante e escrevem agregados; linhas por participante só com `--per-participant`. A saída vai
  para `loopsettle-out/` (ignorado pelo git), nunca para `results/`.
- **Por quê:** uma instituição precisa poder rodar em dados confidenciais e compartilhar a saída.

## D22 — Specs são documentos de trabalho, só em português
- **Decisão:** `specs/` guarda o roteiro pós-v0.1.0 em especificações curtas (contexto e
  evidência, requisitos, critérios de aceite, como validar). Ficam só em português; tudo o que o
  usuário lê (README, docs, resultados) continua bilíngue.
- **Alternativas:** arquivo gêmeo para cada spec.
- **Por quê:** specs são instruções para quem continua a construção e mudam muito; um gêmeo para
  cada dobra o custo sem leitor para ele. O CLAUDE.md pede documentação em português.
- **Reverter:** traduzir `specs/*.md` para `*.md` + `*.pt-BR.md`, como na D17.

## D23 — O limite de atraso é informado em duas formas; a apertada é o resultado
- **Decisão:** o piso de liquidez `max_s [CO_i(s) − CI_i(s+d)]` (`UB − piso` = limite apertado)
  é o limite que o estudo informa; a forma de janela `O_i[t* − d, t*]` fica como corolário e em
  todas as colunas de CSV que já existiam, para os resultados anteriores seguirem comparáveis.
- **Alternativas:** trocar a forma de janela em todo lugar; manter só a forma de janela.
- **Por quê:** o limite apertado é 14× menor para 10 s no cenário calibrado e é atingido por um
  participante sozinho, então é a afirmação mais forte e mais honesta; ele também mostrou que a
  afirmação 1f (o limite de janela explica varejo × alto valor) era artefato da forma de janela.
- **Reverter:** ignorar as colunas `tight_*` e `liquidity_floor`.

## D24 — Liquidez restrita: saldos fixos, duas regras, sem novas tentativas, comparação com serviço igual
- **Decisão:** o `liquidity-frontier` fixa os saldos de abertura por duas regras (`ub`:
  `α × UB_i`; `outflow`: `α × ΣUB × saída_i / Σsaída`), nunca tenta de novo um pagamento rejeitado
  e compara os desenhos pela *liquidez equivalente*: o menor `α` em que o valor rejeitado fica no
  máximo num alvo (0,01%, 0,1%, 1%), com interpolação linear na grade, por semente. Os desenhos
  rodam com prazo de 10 s e com prazo de uma hora. A fila simples (`queue:fifo|bypass`) é o motor
  de micro-ciclos no modo de falta de saldo com a busca de ciclos desligada, com nova tentativa a
  cada 100 ms (1 s nas rodadas de uma hora).
- **Alternativas:** saldos vindos de um modelo de comportamento; novas tentativas com alguma
  probabilidade; filas sem prazo liquidadas no fim do dia (a convenção do alto valor); liberação
  por evento em vez de um relógio de novas tentativas.
- **Por quê:** é o menor desenho que torna o LoopSettle comparável com a literatura de economia
  de liquidez (fila com liquidez restrita) mantendo o prazo de pagamento instantâneo como caso
  principal; toda escolha é um parâmetro de `experiments/liquidity-frontier.toml`.
- **Reverter:** o experimento é aditivo; nenhum resultado anterior depende dele.

## D25 — O ótimo offline é um exemplo com resolvedor só de teste, não um experimento do CLI
- **Decisão:** o programa linear do ótimo offline fica em
  `crates/loopsettle-sim/tests/common/optimum.rs` e é resolvido com o `minilp`, dependência só de
  desenvolvimento do `loopsettle-sim`. Os resultados saem de
  `cargo run --release -p loopsettle-sim --example optimality_gap` (que o `make all` também roda),
  não de `loopsettle experiment`.
- **Alternativas:** uma feature opcional `oracle` no CLI; um simplex escrito à mão.
- **Por quê:** o CLAUDE.md só permite resolvedor de PL como oráculo de teste, nunca no caminho
  principal; exemplos podem usar dependências de desenvolvimento, então a biblioteca e o CLI
  continuam sem dependências e todo número ainda sai de um comando.
- **Reverter:** apagar o exemplo e `results/optimality-gap/`; nada mais depende deles.
- **Atualização da D21, 12/11/2026:** o `--per-participant` agora grava rótulos `P001...` no lugar
  dos identificadores do arquivo (`--keep-names` os traz de volta) e é recusado para arquivos com
  menos de `--min-participants` participantes (padrão 5). O `--report` gera um relatório bilíngue
  só com agregados, que identifica a entrada por um hash FNV-1a. Não feito: suprimir linhas que
  revelariam um pagamento único (um participante cujo pico é um só pagamento).

## D26 — Pagamentos em eco como teste de estresse, desligados por padrão, com critério de morte fixado antes
- **Decisão:** o gerador pode fazer de uma parcela de todos os pagamentos uma resposta a um
  recebimento (`echo_share`, `echo_delay_ms`, `echo_return_prob`): quem recebe paga o mesmo valor
  depois de um atraso exponencial, adiante ou direto de volta. Os ecos usam um fluxo aleatório
  próprio e a taxa base é reduzida para o volume esperado não mudar; com `echo_share = 0` o fluxo
  é idêntico byte a byte ao de antes. O experimento fixou o critério antes de rodar: a afirmação
  central é condicional se o limite apertado de 10 s passar de 2% do UB com parcela de até 20%.
- **Alternativas:** chegadas de Hawkes; valores parciais; ecos de ecos; calibrar a parcela.
- **Por quê:** é o mecanismo mais simples que cria a circularidade de curto prazo que a
  compensação em segundos poderia usar, então é o teste mais adverso para a afirmação de que essa
  compensação não economiza nada.
- **Resultado:** o critério disparou para os ecos que voltam para quem pagou (ASSESSMENT,
  atualização 5).
- **Reverter:** `echo_share = 0` (o padrão).

## D27 — Resolução de gridlock no estilo de Bech & Soramäki, a partir de descrições secundárias
- **Decisão:** `gridlock:fifo|bypass:<janela>:<atraso>` enfileira pagamentos quando falta saldo e,
  a cada janela, liquida simultaneamente o maior conjunto de pagamentos na fila que é um prefixo
  da fila de cada pagador e não deixa saldo negativo (começa com tudo; enquanto um participante
  ficar abaixo de zero, tira o último pagamento ainda incluído da fila dele).
  `bilateral:<modo>:<janela>:<atraso>` é o motor de micro-ciclos restrito a ciclos de dois.
- **Alternativas:** as variantes exatas do algoritmo do artigo de 2001 (o artigo não está em
  `docs/references/` e não foi lido); liquidação parcial; resolvedores por otimização.
- **Por quê:** é o mecanismo clássico de economia de liquidez com que a literatura compara, e
  liquida lotes que não são ciclos, o que a busca de micro-ciclos não consegue.
- **Ressalva (resolvida em 13/11/2026):** implementado a partir de descrições secundárias e depois
  conferido com o artigo (Bank of Finland DP 9/2001, §3.3, cópia enviada pelo dono): Passo 1,
  incluir todos os pagamentos da fila; Passo 2, calcular os saldos finais; Passo 3, tirar o último
  pagamento de qualquer banco deficitário e repetir; o resultado não depende do banco escolhido
  (nota 9). O `run_gridlock` é esse algoritmo; o nome "Bech-Soramäki" pode ser usado. REVIEW 97.
- **Reverter:** não usar o motor `gridlock`; nada mais depende dele.

## D28 — Abastecimento como camada fora dos motores, com reservas fora do sistema
- **Decisão:** uma `FundingPolicy` age entre eventos dos motores, nos instantes que escolhe; o
  dinheiro que ela move vem de reservas fora do sistema (`Ledger::fund`), então a invariante 1
  passa a ser "contas mais reservas são constantes". Os motores são avisados quando saldos mudam
  de fora (`SettlementEngine::funded`), para que os pagamentos na fila sejam tentados de novo.
  Crédito intradiário é um limite inferior por conta (`with_credit_limits`). A remuneração dos
  saldos e o custo de oportunidade do pré-financiamento não são modelados (sem fonte).
- **Alternativas:** abastecimento dentro de cada motor; crédito como conta separada; um modelo de
  custo.
- **Por quê:** é a menor mudança que representa o que a D20 descreve (aportes só com o STR aberto)
  para todos os motores de uma vez, e mantém os resultados anteriores idênticos byte a byte (sem
  política, nada muda).
- **Reverter:** rodar sem política (o padrão).

## D29 — O desenho do Banco da Finlândia como experimento: ρ, π, níveis de liquidez, compensação completa
- **Decisão:** o `bof-replication` reproduz o desenho de Koponen & Soramäki (1998): saldo de
  abertura `LB_i + LL (UB_i − LB_i)` em 11 níveis (a equação 4 deles), pagamentos podem esperar até
  o fim do dia, e os desenhos são comparados por ρ (`RunMetrics::rho`, equação 5) e π
  (`metrics::pi`, equação 6). Um motor novo, `netq:fifo|bypass:<janela>:<atraso>[:<nova_tentativa>]`,
  é a compensação das filas deles: tudo de uma vez se todo participante cobre o seu líquido
  (equação 3); senão, nada. `gridlock` e `netq` aceitam um intervalo próprio de nova tentativa bruta
  (`MicroCycleConfig::batch_every`), para um desenho compensar a cada 20 minutos e tentar a fila de
  novo a cada segundo.
- **Escolhas internas:** (a) ρ em tempo contínuo (ms), não por minuto; (b) um pagamento rejeitado
  conta como esperando até o fim do dia (o arcabouço de 1998 não tem rejeição: tudo liquida até o
  fim do dia); (c) o ρ do sistema soma numeradores e denominadores entre os participantes, como o
  texto de 1998 (os pesos ficam sendo a área das saídas acumuladas de cada pagador, não exatamente
  a fatia de valor, como o texto diz); (d) o artigo de 2001 escreve os níveis como
  `α (UB_i − LB_i)` (equação 8), sem `+ LB_i`; seguimos 1998 e as próprias palavras do artigo de
  2001; (e) um cenário estilizado de alto valor com 1.500 pagamentos por dia (`ASSUMPTION`, o do
  `regimes`) confere que a implementação reproduz o efeito publicado onde os estudos o acharam.
- **Por que o intervalo de nova tentativa:** sem ele, "compensar a cada 20 minutos" também queria
  dizer "tentar a fila de novo a cada 20 minutos", o que aumentava o ρ frente a uma fila tentada a
  cada segundo (medido: +0,23 p.p. no nível mais baixo). O simulador de 1998 confere a fila a cada
  evento.
- **Alternativas:** ρ por minuto (mais perto do texto, mais grosseiro); excluir os rejeitados
  (aí o ρ premiaria rejeitar); pôr os níveis no `liquidity-frontier` (mais pesado, e mudaria os
  resultados de referência dele).
- **Reverter:** retirar o experimento; nada mais usa `netq`, `rho`, `pi` ou `batch_every`
  (`batch_every = 1` é o comportamento antigo, e todos os resultados de referência anteriores
  ficaram iguais).

## D30 — A distribuição de valores é ajustada aos percentis públicos
- **Decisão:** com `[value_percentiles]` no arquivo de calibração, o `calibrate::apply` ajusta a
  dispersão do corpo (`body_sigma`) e a fração da quantidade na cauda (`tail_prob`) aos p50, p90 e
  p99 do valor de um Pix interbancário (R$ 36 / 400 / 3.900, *Relatório Anual do SPI 2025*, p. 10,
  dezembro de 2025), por mínimos quadrados das razões em log numa grade de decimais exatos (cauda
  de 0,001 a 0,100 de 0,001 em 0,001; σ de 0,80 a 3,00 de 0,02 em 0,02), com todo candidato mantendo
  o ticket médio e a parcela de valor da cauda (B2B, 52%). Resultado: σ = 1,9, cauda 0,3%; p50
  R$ 35,76, p90 R$ 419, p99 R$ 3.784.
- **Antes:** σ = 1,4 (`ASSUMPTION`) e cauda = participação do B2B na quantidade (4,3%): média
  certa, forma errada (p50 R$ 91,5). Os pagamentos típicos saíam 2,5 vezes grandes demais.
- **Alternativas:** ajustar também o α da cauda de Pareto (os três percentis não o identificam: a
  cauda começa acima do p99); outra lei para o corpo; pesar os percentis de outro jeito.
- **Escolhas internas:** a CDF normal usa um `erfc` escrito à mão (Numerical Recipes, erro
  < 1,2e-7), para o ajuste não depender das funções especiais de cada plataforma; a grade é de
  decimais exatos, para o par escolhido ser o mesmo em toda máquina. Os percentis (dezembro de 2025)
  e os outros alvos (setembro de 2026) são de meses diferentes (`ASSUMPTION`).
- **Reverter:** `scenario.amounts_fit = "mean"` num arquivo de experimento, ou tirar o
  `[value_percentiles]` de `data/calibration/pix.toml`. Todos os resultados calibrados mudaram com
  esta decisão (REVIEW 99).

## D31 — O rascunho do preprint é escrito só em inglês
- **Decisão:** `paper/preprint-liquidity-floor.md`, o rascunho do artigo sobre o piso de liquidez,
  existe só em inglês, a língua do SSRN e da revista-alvo; ele está na lista de documentos de um
  idioma só em `scripts/check_twins.py`. É um rascunho para o autor e o revisor, com os pontos que
  pedem o julgamento deles marcados `[TODO]` (CLAUDE.md, fase 10: os autores escrevem o artigo).
- **Alternativas:** um gêmeo em português (dobra o trabalho num texto que será reescrito); escrever
  em português e traduzir no fim.
- **Reverter:** criar `paper/preprint-liquidity-floor.pt-BR.md` e tirar a entrada da lista.

## D32 — A licença continua Apache-2.0
- **Decisão:** o arquivo `LICENSE` é a Apache License 2.0, como declaram todos os manifestos, o
  `CITATION.cff`, o `.zenodo.json` e o README. Uma edição feita no GitHub em 13/11/2026 tinha trocado
  o arquivo pelo texto da GPL v3; o dono pediu a opção mais profissional, e ela foi restaurada.
- **Por quê:** uma licença permissiva deixa bancos centrais, bancos e fintechs rodarem a ferramenta
  nos próprios dados de pagamento e incorporá-la a sistemas internos sem abrir esses sistemas, que é
  o uso para o qual o estudo foi feito (`loopsettle bound`); traz concessão explícita de patente; o
  JOSS e o Zenodo a aceitam; e é o que o projeto declarou desde o início (CLAUDE.md, seção 3).
- **Alternativas:** GPL v3 (copyleft: qualquer derivado distribuído também precisa ser GPL, o que
  afasta a adoção por instituições); MIT (permissiva, sem concessão de patente).
- **Reverter:** trocar o `LICENSE` e o campo `license` em `Cargo.toml`, `web/package.json`,
  `CITATION.cff`, `.zenodo.json` e o selo e a seção do README, num commit só.
