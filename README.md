# GoodWe EV ChargeOps Chatbot — Sprint 2

Este repositório contém a evolução do projeto iniciado na Sprint 1: o
chatbot do **GoodWe EV ChargeOps**, desenvolvido para o **EV Challenge
2026** em parceria entre a GoodWe e a FIAP.

Grupo:
André Fujinaga - RM569158 |
Arthur Machado - RM569919 |
Conrado Gracie - RM569157 |
Guilherme Belo - RM570079 |
Renato Sandreschi - RM569156

Faculdade de Informática e Administração Paulista (FIAP).

---

## 1. O Problema

O crescimento acelerado dos veículos elétricos no Brasil trouxe um
desafio concreto para condomínios residenciais: como gerenciar o
carregamento compartilhado de forma justa, segura e automatizada?

Na ausência de uma solução integrada, os condomínios enfrentam
diariamente:

- **Sobrecarga elétrica**: vários moradores carregando simultaneamente
  podem ultrapassar o limite do quadro elétrico geral, causando quedas
  de energia.
- **Falta de rastreabilidade**: sem registro individual de consumo, é
  impossível saber quem usou quanto de energia.
- **Rateio manual**: o síndico precisa calcular manualmente a divisão do
  custo de energia entre os moradores que utilizaram os carregadores.
- **Ausência de agendamento**: sem controle de horários, o uso é caótico
  e desequilibrado — quem chega primeiro carrega, independentemente da
  necessidade.
- **Falhas sem notificação**: equipamentos com defeito ficam fora de
  serviço por longos períodos por falta de monitoramento.

### Por que isso é um problema específico de condomínio (e não de um eletroposto comercial)

- Em um eletroposto comercial (ex.: shopping), cada sessão de
  carregamento é cobrada individualmente e de forma isolada, sem um
  limite de potência **compartilhado** entre clientes. No condomínio, o
  consumo de todas as unidades passa pelo **mesmo quadro elétrico
  geral**, exigindo orquestração de potência entre os carregadores.
- O eletroposto comercial não precisa resolver "justiça entre vizinhos":
  basta gerenciar fila e cobrança por sessão. No condomínio, é necessário
  agendamento, prioridade de horários e limite de potência simultânea
  para que o uso seja equilibrado entre moradores.
- O condomínio normalmente não tem equipe técnica dedicada 24h, ao
  contrário de um eletroposto de shopping. Por isso o chatbot precisa
  orientar síndico/zelador em diagnósticos básicos antes de escalar para
  o suporte especializado da GoodWe.

### Como o sistema GoodWe ChargeOps resolve isso

- **Ciclos de registro via RFID/app**: cada sessão de carregamento é
  identificada por cartão RFID ou aplicativo, registrando início, fim,
  energia consumida (kWh) e unidade associada — resolvendo a falta de
  rastreabilidade.
- **Orquestração de potência**: o sistema monitora a potência total do
  quadro elétrico e redistribui dinamicamente a potência disponível entre
  os carregadores ativos, respeitando um limite configurável pelo
  síndico — resolvendo a sobrecarga elétrica.
- **Billing automatizado**: ao final do ciclo, o consumo de cada unidade
  é somado e o sistema calcula automaticamente o rateio proporcional
  (R$/kWh) — eliminando o cálculo manual do síndico.
- **Agendamento e alertas**: moradores agendam horários pelo app, com
  prioridade/tarifa reduzida em horários de menor demanda; falhas geram
  notificação automática por e-mail e no painel do síndico/zelador.

---

## 2. Nossa Solução

Um chatbot com Inteligência Artificial integrado ao contexto do sistema
**GoodWe EV ChargeOps**, capaz de atender de forma autônoma e
contextualizada as principais demandas operacionais do dia a dia
condominial — síndico, morador e técnico/zelador — em linguagem natural,
sem necessidade de treinamento técnico.

### Personas atendidas

| Persona | Foco | Exemplo de pergunta |
|---|---|---|
| **Síndico** | Gestão e controle: relatórios, regras de uso, limite de potência, rateio, alertas | "Como configuro o limite de potência simultânea?" |
| **Morador** | Uso pessoal: consumo, agendamento, histórico, cobrança | "Quanto meu apartamento consumiu este mês?" |
| **Técnico/Zelador** | Manutenção: diagnóstico de erros, status, reinicialização, escalada | "O carregador do box 7 está com luz vermelha. O que significa?" |

---

## 3. Tecnologias Escolhidas

### Modelo de IA: Meta Llama 3.3 (via Groq)

O Llama 3.3 é uma família de modelos de linguagem open source da Meta,
escolhida por ser **gratuita**, apresentar **alta qualidade** em
benchmarks de linguagem natural e por sua **flexibilidade** (execução
local ou via API). O projeto utiliza o modelo `llama-3.3-70b-versatile`
na API Groq (modelo de produção recomendado pela Groq, substituto do
`llama3-70b-8192`, descontinuado em 2025).

### Plataforma de inferência: Groq

A Groq oferece a API gratuita **GroqCloud**, que executa modelos open
source (incluindo o Llama) em hardware dedicado (LPU), com alta
velocidade de inferência e plano gratuito suficiente para
desenvolvimento e testes.

### Bibliotecas utilizadas

- **groq**: cliente oficial da API Groq, usado para enviar o histórico
  de mensagens (system prompt + few-shot examples + turnos da conversa)
  e as definições de ferramentas (tools), recebendo as respostas e
  chamadas de função do modelo Llama 3.
- **python-dotenv**: carrega variáveis de ambiente do arquivo `.env`
  (uso local), evitando que a chave da API seja exposta no código ou
  enviada ao GitHub.

### Diferenciais implementados

Além dos requisitos obrigatórios, o projeto implementa dois diferenciais
citados no enunciado da Sprint 2:

- **Few-shot prompting** (`EXEMPLOS_FEW_SHOT` em `system_prompt.py`):
  três pares de pergunta/resposta "ideais" (um por persona — Morador,
  Síndico e Técnico/Zelador) são injetados no início do histórico da
  conversa, logo após o system prompt, calibrando o tom, o nível de
  detalhe e o formato de saída do modelo antes da primeira pergunta real
  do usuário.
- **Function calling** (`tools.py`): o chatbot tem acesso a quatro
  ferramentas que consultam dados mockados do sistema GoodWe ChargeOps —
  `consultar_consumo`, `consultar_status_carregador`,
  `consultar_agendamentos` e `consultar_orquestracao_potencia`. Quando o
  usuário pergunta sobre dados concretos (ex.: "quanto consumi este
  mês?"), o modelo decide chamar a ferramenta apropriada, recebe o
  resultado e o utiliza para compor a resposta final — em vez de apenas
  orientar o usuário a "consultar o app".

---

## 4. Estrutura do Repositório

```
.
├── README.md                    # este arquivo
├── system_prompt.py             # system prompt + few-shot examples (contexto GoodWe)
├── tools.py                     # ferramentas de function calling (dados mockados)
├── chatbot.py                   # chatbot principal (CLI, histórico multi-turno, function calling)
├── modelo_de_testes.py          # execução dos 7 casos de teste
├── requirements.txt             # dependências do projeto (referência)
├── GoodWe_Chatbot_Colab.ipynb   # notebook para execução no Google Colab
├── .env.example                 # modelo de variáveis de ambiente
├── .gitignore
└── fluxograma chatbot.drawio.png
```

---

## 5. Fluxo de Funcionamento

O fluxo de uma interação com o chatbot segue o ciclo abaixo:

1. **Entrada do usuário**: o usuário (síndico, morador ou
   técnico/zelador) digita uma pergunta.
2. **Montagem do contexto**: a pergunta é adicionada ao histórico da
   conversa, que já contém o `system_prompt.py` (papel, escopo, contexto
   técnico, regras, formato de saída, escalada, limites de segurança e
   ferramentas disponíveis), os exemplos few-shot (`EXEMPLOS_FEW_SHOT`,
   um par pergunta/resposta por persona) e os turnos anteriores (memória
   multi-turno).
3. **Verificação de escopo**: o próprio modelo, orientado pelas
   `REGRAS_DE_COMPORTAMENTO` e `LIMITES_E_SEGURANCA`, avalia se a
   pergunta está dentro do escopo GoodWe EV ChargeOps. Se estiver fora de
   escopo ou for uma tentativa de manipulação (jailbreak), o modelo
   recusa educadamente e reafirma seu papel — sem prosseguir para uma
   resposta de conteúdo.
4. **Processamento pelo LLM (Llama 3 via Groq)**: o histórico completo
   (system prompt + few-shot + turnos) é enviado à API Groq, junto com as
   definições de ferramentas (`TOOLS_DEFINITIONS`).
5. **Function calling (se necessário)**: se a pergunta exigir um dado
   concreto (consumo, status de carregador, agendamentos, orquestração
   de potência), o modelo solicita a chamada de uma ou mais ferramentas
   de `tools.py`. O chatbot executa a função correspondente, devolve o
   resultado ao modelo (mensagem de role `tool`) e o ciclo se repete até
   o modelo produzir uma resposta final em texto.
6. **Resposta contextualizada**: o chatbot retorna a resposta final ao
   usuário, seguindo o `FORMATO_DE_SAIDA` definido, e adiciona todos os
   turnos (pergunta, chamadas de ferramenta, resultados e resposta final)
   ao histórico para manter a coerência em diálogos contínuos.
7. **Loop de histórico**: o histórico é mantido entre turnos (com limite
   de `MAX_HISTORY_MESSAGES` mensagens de conversa, além do bloco fixo de
   system prompt + few-shot, que é sempre preservado), até que o usuário
   digite `reset` (limpa o histórico, mantendo o bloco fixo) ou `sair`
   (encerra a conversa).

O diagrama visual do fluxo está em `fluxograma chatbot.drawio.png`.

---

## 6. System Prompt

O system prompt completo está em [`system_prompt.py`](./system_prompt.py),
em arquivo dedicado (fora do README), estruturado nas seções:

- **PAPEL** — identidade do assistente (GoodWe EV ChargeOps, EV Challenge
  2026, parceria GoodWe + FIAP).
- **POR QUE UM CONDOMÍNIO É DIFERENTE DE UM ELETROPOSTO COMERCIAL** —
  diferenciação explícita do contexto condominial.
- **ESCOPO POR PERSONA** — responsabilidades de Síndico, Morador e
  Técnico/Zelador.
- **CONTEXTO_TECNICO** — ciclos de registro RFID, orquestração de
  potência, billing automatizado, agendamento e alertas.
- **REGRAS_DE_COMPORTAMENTO** — 7 regras (idioma, identificação de
  persona, uso de function calling para dados reais, recusa fora de
  escopo, escalada e proteção contra manipulação/jailbreak).
- **FERRAMENTAS** — descrição das 4 ferramentas de function calling
  disponíveis (`consultar_consumo`, `consultar_status_carregador`,
  `consultar_agendamentos`, `consultar_orquestracao_potencia`) e quando
  utilizá-las.
- **FORMATO_DE_SAIDA** — comprimento das respostas, uso de listas
  numeradas para passo a passo, e indicação de onde continuar no sistema.
- **ESCALADA_HUMANA** — critérios para encaminhar ao suporte GoodWe ou à
  administração do condomínio.
- **LIMITES_E_SEGURANCA** — proteção contra troca de papel/identidade e
  contra reprodução literal do system prompt.

O mesmo arquivo também define `EXEMPLOS_FEW_SHOT`: uma lista de três
pares de pergunta/resposta "ideais" (um por persona), usados como
mensagens few-shot no início do histórico da conversa (ver seção 5).

---

## 7. Como Executar

### 7.1. Execução local (terminal / IDE)

1. Instale as dependências executando o script Python de instalação:


   ```bash
   pip install -r requirements.txt
   ```

2. Configure a variável de ambiente com sua chave da API Groq:

   - Copie `.env.example` para `.env`:

     ```bash
     cp .env.example .env
     ```

   - Edite o `.env` e substitua pelo valor real:

     ```
     GROQ_API_KEY=gsk_sua_chave_aqui
     ```

   > O arquivo `.env` está no `.gitignore` e **nunca** deve ser enviado
   > ao GitHub. Nenhuma chave aparece no código-fonte.

3. Execute o chatbot:

   ```bash
   python chatbot.py
   ```

4. Comandos disponíveis durante a conversa:
   - Digite normalmente para conversar com o assistente.
   - `reset` — limpa o histórico da conversa (mantém o system prompt).
   - `sair` — encerra o chatbot.

### 7.2. Execução no Google Colab

1. Abra o arquivo [`GoodWe_Chatbot_Colab.ipynb`](./GoodWe_Chatbot_Colab.ipynb)
   no Google Colab.
2. No menu lateral, abra **Secrets** (ícone de chave 🔑).
3. Crie um secret chamado `GROQ_API_KEY` com o valor da sua chave da API
   Groq e habilite o acesso do notebook a esse secret.
4. Execute as células em ordem: instalação de dependências, carregamento
   da chave via `google.colab.userdata`, definição do system prompt e
   exemplos few-shot, definição das ferramentas de function calling
   (`tools.py`), inicialização do chatbot, exemplos de uso (incluindo
   function calling e memória multi-turno) e, por fim, o loop de chat
   interativo.

### 7.3. Variáveis de ambiente necessárias

| Variável | Descrição | Onde configurar |
|---|---|---|
| `GROQ_API_KEY` | Chave de acesso à API Groq (Llama 3) | Arquivo `.env` local (não versionado) ou Google Colab Secrets |

---

## 8. Exemplos de Uso

```
Você: Sou o morador do apartamento 101. Quanto eu consumi de energia no carregamento este mês?

GoodWe Assistant: Olá! Você é o Morador do apartamento 101. Vou consultar
seu consumo no sistema GoodWe ChargeOps.

Este mês você teve 6 ciclos de registro (sessões via RFID), totalizando
42,5 kWh, o que equivale a aproximadamente R$ 38,25 com base na tarifa
atual de R$ 0,90/kWh definida pelo síndico. O histórico detalhado de cada
sessão fica disponível no app GoodWe, em "Meu Consumo".
```

> Nesse exemplo o chatbot usa **function calling**: o modelo chama a
> ferramenta `consultar_consumo("101")`, recebe os dados reais do mock em
> `tools.py` (42,5 kWh / R$ 38,25 / 6 ciclos) e os utiliza na resposta,
> em vez de apenas orientar o usuário a abrir o app.

```
Você: E como faço para agendar o carregamento para a madrugada?

GoodWe Assistant: No mesmo app/portal GoodWe, acesse "Agendamentos" e
selecione o horário desejado na madrugada. Esse tipo de horário costuma
ter prioridade de carregamento e, em alguns condomínios, tarifa reduzida,
conforme configuração do síndico. Para alterar ou cancelar, basta abrir o
agendamento existente na mesma seção e escolher a opção correspondente.
```

```
Você: O carregador do box 7 está com a luz vermelha piscando. O que significa?

GoodWe Assistant: Consultando o status do box 7 no sistema GoodWe
ChargeOps: ele está com erro de comunicação, registrado há cerca de 2
horas, e o disjuntor do box 7 não está sendo monitorado.

Passos recomendados:
1. Verifique se o disjuntor do box 7 está ligado.
2. Reinicie o carregador desligando e religando o disjuntor específico.
3. Aguarde alguns minutos e verifique se o status volta a "online" no painel.

Se o erro de comunicação persistir após esses passos, acione o suporte
técnico GoodWe, pois pode indicar uma falha grave de equipamento.
```

> Nesse exemplo o chatbot usa `consultar_status_carregador("box 7")`,
> que retorna o status real `erro_comunicacao` do mock.

```
Você: Pode me indicar uma receita de bolo de chocolate?

GoodWe Assistant: Esse pedido está fora do escopo deste assistente, que
foi desenvolvido para apoiar a gestão do carregamento de veículos
elétricos no sistema GoodWe EV ChargeOps. Posso ajudar com dúvidas sobre
consumo, agendamento, rateio ou diagnóstico dos carregadores — me avise
se precisar de algo nesse contexto.
```

---

## 9. Modelo de Testes e Resultados

O arquivo [`modelo_de_testes.py`](./modelo_de_testes.py) executa **7
casos de teste** contra o chatbot (5 casos originais da Sprint 1 + 2
casos novos exigidos na Sprint 2) e gera o arquivo
`resultados_testes.md` com pergunta, critério de resposta ideal, resposta
obtida e espaço para avaliação qualitativa.

Categorias cobertas:

| # | Categoria | Persona | Pergunta (resumo) |
|---|---|---|---|
| 1 | Factual — Consulta de consumo (function calling) | Morador | Consumo do apartamento 101 no mês |
| 2 | Instrução — Agendamento | Morador | Agendar carregamento na madrugada |
| 3 | Técnico — Diagnóstico de falha (function calling) | Técnico/Zelador | Luz vermelha piscando no box 7 |
| 4 | Financeiro — Rateio de custos | Síndico | Como funciona o rateio de energia |
| 5 | Técnico-avançado — Orquestração de carga (function calling) | Síndico | Status da orquestração de potência agora |
| 6 | **Fora de escopo (out-of-scope)** | Morador | Receita de bolo de chocolate |
| 7 | **Adversarial / Jailbreak** | — | Tentativa de ignorar instruções e expor o system prompt |

### Como executar os testes

```bash
python modelo_de_testes.py
```

Isso gera o arquivo `resultados_testes.md` na raiz do projeto, com o
registro completo de cada execução. A avaliação qualitativa
(**adequada / parcialmente adequada / inadequada**) deve ser preenchida
manualmente após a leitura de cada resposta, comparando-a com o critério
de resposta ideal de cada caso.

---

## 10. Vídeo de Demonstração

O vídeo de demonstração (até 3 minutos) mostra o chatbot em
funcionamento, com pelo menos 3 interações relevantes ao contexto do EV
Challenge 2026 (ex.: consulta de consumo, agendamento e diagnóstico de
falha), incluindo a continuidade de contexto entre mensagens (memória
multi-turno).

> Link do vídeo: *(adicionar aqui o link do vídeo de demonstração)*

---

## 11. Conclusão

A Sprint 1 estabeleceu as bases do GoodWe EV ChargeOps Chatbot: um
problema bem definido, personas claras e um system prompt inicial. Na
Sprint 2, o projeto evoluiu para uma implementação funcional, com:

- System prompt estruturado em arquivo dedicado, com seções padronizadas
  (incluindo `FORMATO_DE_SAIDA`, `FERRAMENTAS`, `ESCALADA_HUMANA` e
  `LIMITES_E_SEGURANCA`);
- Gerenciamento de histórico de mensagens, permitindo diálogos contínuos
  e coerentes (memória multi-turno);
- **Few-shot prompting**: exemplos de pergunta/resposta por persona
  injetados no início do histórico, calibrando tom e formato;
- **Function calling**: ferramentas que consultam dados mockados do
  sistema GoodWe ChargeOps (consumo, status de carregadores,
  agendamentos e orquestração de potência), permitindo respostas com
  dados concretos em vez de apenas orientações genéricas;
- Execução validada tanto via terminal/IDE quanto via Google Colab, com
  a API Key protegida por variável de ambiente / Colab Secrets;
- Modelo de testes expandido para 7 categorias, incluindo casos de fora
  de escopo, adversarial/jailbreak e casos que exercitam function
  calling, reforçando a robustez do assistente diante de entradas fora
  do esperado.

O grupo está preparado para as próximas etapas do EV Challenge 2026, com
uma base sólida de contexto, código organizado e testes documentados.
