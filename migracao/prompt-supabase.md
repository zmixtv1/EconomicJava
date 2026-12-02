# Prompt para reescrever o Controle de Despesas em Supabase + front estático

> Copie deste ponto até o fim do arquivo e cole na IA que vai construir.

---

Quero que você construa, do zero, um app web de **orçamento pessoal mensal** em
português do Brasil. Existe hoje uma versão em Java/Spring Boot + PostgreSQL que
roda numa VPS com Docker e Caddy. **O app funciona bem; o problema é a
hospedagem.** Não tenho VPS e não quero manter servidor, Docker, SSH nem
certificado. Por isso a reescrita.

Você não vai ver o código antigo e não precisa dele. Tudo que importa — modelo de
dados, regras de negócio, cálculos e telas — está descrito aqui. O que **não pode
mudar** são as regras das seções 3, 4 e 5: elas são o app.

É para meu uso pessoal, mas o modelo é multiusuário (cada conta vê só os próprios
dados) e isso precisa ser garantido pelo banco, não pelo front.

---

## 1. Stack obrigatória

| Camada | Tecnologia |
|---|---|
| Banco + API | **Supabase** (PostgreSQL gerenciado + PostgREST + RLS) |
| Autenticação | **Supabase Auth**, provedor **Google**, e só ele |
| Front | **React 19 + TypeScript + Vite**, build estático |
| Acesso aos dados | `@supabase/supabase-js` v2 |
| Estilo | CSS puro com variáveis (`:root`), sem biblioteca de componentes |
| Hospedagem do front | Vercel (ou Netlify / Cloudflare Pages), via `git push` |

Sem backend próprio. Sem Docker. Sem servidor Node em produção. O front é um
pacote de arquivos estáticos; o "back" é o Supabase.

Não use biblioteca de gráficos: a rosca é **SVG escrito à mão** (seção 8.3).
Não use router: a navegação é pelo **hash da URL** (seção 7.2).

---

## 2. A regra que organiza tudo: a lógica fica no banco

Esta é a decisão mais importante do projeto, e ela é deliberada.

Numa arquitetura "Supabase + front estático" existe a tentação de deixar o front
somar os totais e validar os campos, porque não há camada de servidor. **Não
faça isso.** O front é código que roda na máquina de quem acessa: qualquer pessoa
com o DevTools aberto pode chamar a API direto, com o mesmo token, e pular toda
validação que exista só em TypeScript.

Então:

- **Integridade** → `CHECK`, `FOREIGN KEY` e um **trigger** de validação.
- **Isolamento entre contas** → **RLS** (Row Level Security), em toda tabela.
- **Cálculos (totais, percentuais, parcela do mês)** → **funções SQL** chamadas
  por RPC.
- O front só desenha, formata e chama. Ele **nunca** soma dinheiro.

---

## 3. Modelo de dados

Entregue tudo como **um único arquivo SQL** (`supabase/migracao.sql`) que eu colo
no SQL Editor do Supabase e rodo de uma vez, numa transação, num projeto novo.
Comente no SQL o *porquê* de cada constraint, não o *o quê*.

### 3.1 Tipos de lançamento (tabela de referência)

Tabela `tipos`, com estas cinco linhas e nesta ordem:

| nome | rotulo | compromete_receita | mensal | ordem |
|---|---|---|---|---|
| `RECEITA` | Receita | false | false | 1 |
| `DESPESA_FIXA` | Despesa fixa | true | **true** | 2 |
| `DESPESA_VARIAVEL` | Despesa variável | true | false | 3 |
| `ECONOMIA` | Economia | true | false | 4 |
| `DIVIDA` | Dívida | true | false | 5 |

- `compromete_receita` = entra na conta do que consome a receita do mês. Tudo que
  não é receita compromete, inclusive economia (dinheiro guardado também sai do
  disponível).
- `mensal` = o tipo é mensal por natureza (despesa fixa é a única).

### 3.2 Categorias (tabela de referência)

Tabela `categorias` com `nome` (PK), `tipo` (FK para `tipos`), `rotulo`, `ordem`.
**Cada categoria pertence a um tipo**, e essa amarração é o que torna impossível
cadastrar "Salário" como dívida.

```
RECEITA           SALARIO                "Salário"
                  FREELANCE              "Freelance"
                  RENDIMENTOS            "Rendimentos"
                  OUTRAS_RECEITAS        "Outras receitas"

DESPESA_FIXA      MORADIA                "Moradia"
                  CONTAS_BASICAS         "Água, luz e gás"
                  INTERNET_TELEFONE      "Internet e telefone"
                  ASSINATURAS            "Assinaturas"
                  EDUCACAO               "Educação"
                  SEGUROS                "Seguros"
                  OUTRAS_FIXAS           "Outras fixas"

DESPESA_VARIAVEL  ALIMENTACAO            "Alimentação"
                  TRANSPORTE             "Transporte"
                  LAZER                  "Lazer"
                  SAUDE                  "Saúde"
                  COMPRAS                "Compras"
                  OUTRAS_VARIAVEIS       "Outras variáveis"

ECONOMIA          RESERVA_EMERGENCIA     "Reserva de emergência"
                  INVESTIMENTOS          "Investimentos"
                  OBJETIVOS              "Objetivos"

DIVIDA            FINANCIAMENTO_VEICULO  "Financiamento de veículo"
                  FINANCIAMENTO_IMOVEL   "Financiamento de imóvel"
                  CARTAO_CREDITO         "Cartão de crédito"
                  EMPRESTIMO             "Empréstimo"
                  OUTRAS_DIVIDAS         "Outras dívidas"
```

Mantenha a ordem acima no campo `ordem` — é a ordem dos `<select>` do front.

As duas tabelas de referência têm RLS ligada com política de **leitura para
qualquer usuário autenticado** e **nenhuma** política de escrita (só eu altero,
pelo painel). O front lê daqui em vez de duplicar as listas em TypeScript.

### 3.3 `lancamentos`

| coluna | tipo | regra |
|---|---|---|
| `id` | `bigint` identity | PK |
| `user_id` | `uuid` | `not null`, `default auth.uid()`, FK → `auth.users(id) on delete cascade` |
| `tipo` | texto | `not null` |
| `categoria` | texto | `not null` |
| `descricao` | `varchar(120)` | `not null`, não pode ser só espaço |
| `valor` | `numeric(12,2)` | `not null`, **> 0** |
| `data` | `date` | preenchida **só** nos pontuais |
| `vigencia_inicio` | `date` | preenchida **só** nos recorrentes |
| `vigencia_fim` | `date` | só nos recorrentes; nula = sem previsão de fim |
| `parcelas` | `integer` | só em dívida recorrente; > 0 |
| `criado_em` | `timestamptz` | `not null default now()` |
| `atualizado_em` | `timestamptz` | `not null default now()`, atualizada por trigger |

Dinheiro é `numeric`, **nunca** `float`/`double`: `float` perde centavo na soma.

Constraints que o banco precisa cobrar (além do trigger da seção 3.5):

1. **Par (tipo, categoria) válido** → chave única `(nome, tipo)` em `categorias`
   e **FK composta** `(categoria, tipo) → categorias(nome, tipo)`. Isso faz o
   banco recusar "Salário" como dívida sem nenhum código.
2. **Pontual OU recorrente, nunca os dois**:
   ```sql
   check (
        (data is not null and vigencia_inicio is null and vigencia_fim is null and parcelas is null)
     or (data is null     and vigencia_inicio is not null)
   )
   ```
3. `vigencia_fim is null or vigencia_fim >= vigencia_inicio`
4. `parcelas is null or parcelas > 0`

Índices (as consultas do mês percorrem os dois formatos, então cada um tem o seu):

```sql
create index on lancamentos (user_id, tipo);
create index on lancamentos (user_id, data desc) where data is not null;
create index on lancamentos (user_id, vigencia_inicio, vigencia_fim) where data is null;
```

### 3.4 RLS em `lancamentos` — o ponto mais importante do SQL

```sql
alter table lancamentos enable row level security;
```

Quatro políticas (`select`, `insert`, `update`, `delete`), todas com
`user_id = auth.uid()`, e a de `insert` com `with check (user_id = auth.uid())`.

Por que isso é indispensável: o front carrega a **chave anônima**, que é pública
por definição. Sem RLS, essa chave lê a tabela inteira de todo mundo. Com RLS, a
própria chave anônima só alcança as linhas de quem está autenticado — o filtro
por dono não é algo que o front possa esquecer, porque não é o front que aplica.

Depois de criar, **teste**: autenticado como usuário A, um `update` ou `delete`
no `id` de uma linha do usuário B tem que afetar **0 linhas**, e o `select` do
`id` dele tem que vir vazio (não "proibido" — vazio: dizer "existe, mas não é
seu" já entrega informação).

### 3.5 Trigger de validação e normalização

`before insert or update on lancamentos`, e é aqui que ficam as regras que
dependem da combinação dos campos. Em ordem:

1. `descricao` recebe `btrim`.
2. Se `(data is null) = (vigencia_inicio is null)` →
   erro: *"Informe uma data (lançamento pontual) ou um mês de início (lançamento mensal)"*.
3. Lê `tipos.mensal` do tipo informado. Se for mensal e vier pontual →
   erro: *"&lt;rótulo&gt; é mensal: informe o mês de início"*.
4. Se o tipo é `DESPESA_VARIAVEL` e vier recorrente →
   erro: *"Despesa variável é pontual: informe a data"*.
5. Se `parcelas` não é nula e o tipo não é `DIVIDA` →
   erro: *"Só lançamentos do tipo Dívida têm número de parcelas"*.
6. **Pontual**: zera `vigencia_inicio`, `vigencia_fim` e `parcelas`.
7. **Recorrente**: zera `data`; `vigencia_inicio` vira o **dia 1** do mês
   informado; e o fim:
   - com `parcelas` → `vigencia_fim` é o **último dia** do mês
     `vigencia_inicio + (parcelas - 1) meses`. Com parcelas, o fim é
     consequência: não aceite os dois.
   - sem `parcelas`, com `vigencia_fim` → arredonda para o **último dia** do mês
     informado; se ficar antes do início, erro
     *"O fim da vigência não pode ser antes do início"*.
   - sem nenhum dos dois → `vigencia_fim` nula (recorrência sem fim).
8. `atualizado_em = now()`.

Normalizar a vigência para primeiro/último dia do mês é o que permite a consulta
do mês ignorar que dia a pessoa digitou.

Levante os erros com `raise exception using errcode = 'PT400', message = '...'`
— o PostgREST traduz `PTxxx` em status HTTP, então a mensagem chega ao front
como **400** com texto pronto para exibir. Confirme esse comportamento na prática
(versões antigas respondem 400 com `P0001` também) e me diga qual você usou.

---

## 4. Regras de negócio

### 4.1 O conceito central: pontual x mensal

Cada lançamento é **pontual** (tem `data`) **ou mensal** (tem vigência). Nunca os
dois, nunca nenhum.

O recorrente **não gera uma linha por mês**: ele vale em todo mês dentro da
vigência. Um aluguel de 3 anos é **uma linha**, não 36. Isso não é detalhe de
implementação — é o que faz o app ser usável, e é o que o front precisa explicar
visualmente (selo "mensal", coluna "Todo mês desde 01/2026").

### 4.2 O predicado do mês

Um lançamento entra no mês consultado se:

```sql
   (data is not null and data between :inicio and :fim)
or (data is null and vigencia_inicio <= :fim
                 and (vigencia_fim is null or vigencia_fim >= :inicio))
```

onde `:inicio` é o dia 1 e `:fim` o último dia do mês. Esse predicado aparece nas
três consultas (lista, total por tipo, total por categoria) e precisa ser
**idêntico** nas três — se divergir, o total do topo deixa de bater com as linhas
de baixo. Escreva-o uma vez, numa view ou numa função, e reutilize.

### 4.3 Parcela do mês

Para um lançamento com `parcelas`, a parcela do mês consultado é:

```
numero = (meses entre vigencia_inicio e o mês consultado) + 1
```

Devolve `null` se não é parcelado ou se `numero` cai fora de `1..parcelas`.
É esse número que escreve **"Parcela 8 de 48"**, e ele muda conforme o mês que a
pessoa navega.

### 4.4 O resumo do mês

```
receitas            = soma dos RECEITA do mês
despesas_fixas      = soma dos DESPESA_FIXA do mês
despesas_variaveis  = soma dos DESPESA_VARIAVEL do mês
economia            = soma dos ECONOMIA do mês
dividas             = soma dos DIVIDA do mês

comprometido = despesas_fixas + despesas_variaveis + economia + dividas
disponivel   = receitas - comprometido
```

`disponivel` **pode ser negativo**, e é exatamente aí que o número serve para
alguma coisa. Nunca trunque em zero no cálculo (só na fatia do gráfico, 4.5).

Tipo sem lançamento no mês é **zero**, não ausente.

`por_categoria`: total por categoria no mês, **excluindo as receitas** (é "saídas
por categoria"), ordenado por total decrescente.

### 4.5 As fatias do gráfico ("para onde foi o dinheiro")

Regras, todas obrigatórias:

1. **Ordem fixa**, sempre esta: `DESPESA_FIXA`, `DESPESA_VARIAVEL`, `DIVIDA`,
   `ECONOMIA`, `DISPONIVEL`. **Não reordene por valor.** A cor segue a
   categoria, não a posição — senão as cores trocam de lugar a cada mês e o
   gráfico fica ilegível entre meses. A validação de contraste também foi feita
   nesta ordem.
2. `DISPONIVEL` é uma fatia, com rótulo "Disponível", porque o gráfico mostra o
   **destino da receita**, não a divisão dos gastos.
3. Fatia com valor zero ou negativo **não entra**. Logo, mês no vermelho
   simplesmente **não tem** a fatia "Disponível" — o rombo aparece no número, não
   na pizza.
4. Se a soma de todas as fatias for zero, `destino` é uma **lista vazia** (o
   front mostra o estado vazio do gráfico).
5. O **percentual vem pronto do servidor**, com **1 casa decimal**, e a soma tem
   que fechar **exatamente 100,0**. Arredondar cada fatia isolada dá 99,9 ou
   100,1, e um gráfico que não fecha em 100% é a primeira coisa que alguém
   repara. Então: arredonde cada fatia, some, e jogue a diferença na **maior
   fatia**, onde 0,1 ponto não muda a leitura.

O front **não recalcula** percentual. Se ele recalculasse, o número da legenda
poderia divergir do tamanho do arco.

---

## 5. As funções que o front chama (RPC)

Duas funções, as duas `security invoker` (o padrão) para que **a RLS continue
valendo dentro delas**, as duas com `set search_path = ''` e nomes de tabela
qualificados (`public.lancamentos`) — recomendação do próprio Supabase.

O parâmetro de mês é texto no formato **`'YYYY-MM'`** (ex.: `'2026-08'`). Se
vier nulo, use o mês corrente em `America/Sao_Paulo`. Formato inválido → erro
*"Mês inválido. Use o formato aaaa-MM, por exemplo 2026-08"*.

### 5.1 `lancamentos_do_mes(p_mes text, p_tipo text default null)`

Devolve as linhas que valem no mês (predicado 4.2), filtrando por tipo quando
informado, com estas colunas:

`id, tipo, tipo_rotulo, categoria, categoria_rotulo, descricao, valor,
recorrente (data is null), data, vigencia_inicio, vigencia_fim, parcelas,
parcela_atual (4.3), criado_em, atualizado_em`

Ordem: `data desc nulls first, descricao asc` — os mensais ficam no topo, que é
onde fazem sentido, e os pontuais descem do mais recente.

**Sem paginação, de propósito.** Um mês de orçamento pessoal cabe numa tela, e
paginar quebraria o total da aba.

### 5.2 `resumo_mensal(p_mes text)`

Devolve **um `jsonb`** com chaves em `camelCase` (para o front não precisar de
camada de tradução):

```json
{
  "mes": "2026-08",
  "inicio": "2026-08-01",
  "fim": "2026-08-31",
  "receitas": 8300.00,
  "despesasFixas": 3174.60,
  "despesasVariaveis": 1151.65,
  "economia": 1200.00,
  "dividas": 980.00,
  "comprometido": 6506.25,
  "disponivel": 1793.75,
  "destino": [
    { "chave": "DESPESA_FIXA", "rotulo": "Despesa fixa", "valor": 3174.60, "percentual": 38.2 }
  ],
  "porCategoria": [
    { "categoria": "MORADIA", "categoriaRotulo": "Moradia", "tipo": "DESPESA_FIXA", "total": 1850.00 }
  ]
}
```

Escrever e ler são operações diferentes: **escrita** (criar, editar, remover) o
front faz com `supabase.from('lancamentos').insert/update/delete` direto, porque
trigger + constraints + RLS já cobrem tudo. **Leitura com cálculo** passa pelas
RPCs acima.

---

## 6. Autenticação

### 6.1 Só Google

- `supabase.auth.signInWithOAuth({ provider: 'google' })`.
- Sem senha, sem cadastro, sem confirmação de e-mail, sem recuperação, sem SMTP.
  Nada disso existe neste app.
- A sessão é administrada pelo `supabase-js` (`persistSession`). **Não** guarde
  nem leia token à mão, não invente `localStorage` de token.
- `onAuthStateChange` controla o que a tela mostra: carregando → entrada → app.
- "Sair" chama `supabase.auth.signOut()`.

### 6.2 Tela de entrada

Uma tela pública só com o nome do app, uma frase curta e o botão **"Continuar com
o Google"**. Nada de formulário de e-mail/senha.

### 6.3 Variáveis de ambiente

Só duas, as duas públicas por natureza:

```
VITE_SUPABASE_URL=...
VITE_SUPABASE_ANON_KEY=...
```

**A chave `service_role` nunca entra no front**, em nenhuma hipótese, nem em
arquivo de exemplo, nem comentada. Ela ignora RLS: no front equivale a publicar
o banco aberto. Deixe isso escrito no README.

### 6.4 Opcional — travar o app no meu e-mail

Como é uso pessoal, me entregue **comentado no final do SQL** (desligado por
padrão) um jeito de permitir só o meu endereço: tabela `permitidos(email)` e um
trigger em `auth.users` que recusa quem não está nela. Explique em uma linha como
ligar e qual o efeito de ligar (quem não está na lista faz login no Google e
recebe erro).

---

## 7. Front-end

### 7.1 Os 6 passos

O app é um roteiro de montagem do orçamento, **nesta ordem**, com "Avançar" no
rodapé:

| # | Seção | Tipo | Frase de ajuda (mostrada no topo) |
|---|---|---|---|
| 1 | Receitas | `RECEITA` | "Comece pelo que entra no mês: salário, freelas, rendimentos." |
| 2 | Despesas fixas | `DESPESA_FIXA` | "O que se repete todo mês com valor previsível: aluguel, contas, assinaturas." |
| 3 | Despesas variáveis | `DESPESA_VARIAVEL` | "Os gastos deste mês em particular: mercado, transporte, lazer." |
| 4 | Economia | `ECONOMIA` | "Quanto sai para reserva de emergência e investimentos." |
| 5 | Dívidas | `DIVIDA` | "Parcelas e financiamentos. Informe o total de parcelas e o app conta o resto." |
| 6 | Visão geral | — | "O fechamento: quanto sobrou e para onde foi o dinheiro." |

A ordem não muda: primeiro o que entra, depois o que já tem destino certo, e o
resumo só no fim, quando os números existem.

### 7.2 Navegação e estrutura fixa

- **Hash da URL** (`#/despesas-fixas`), sem router. Isso já dá link direto para
  um passo, botão voltar do navegador funcionando e recarregar sem perder o
  lugar.
- **Menu lateral** de 236px, numerado de 1 a 6, com o passo atual destacado e os
  visitados marcados; recolhe para 62px (só ícones) no hambúrguer; abaixo de
  900px vira gaveta sobreposta.
- **Barra superior**: hambúrguer, título da seção, alternador de tema e
  **seletor de mês** (sempre visível). Trocar o mês recarrega tudo.
- **Rodapé de passos**: "Voltar" (com o nome do passo anterior), "Passo N de 6"
  com barra de progresso, "Avançar". No passo 5 o botão vira **"Ver o resumo"**;
  no passo 6 vira **"Recomeçar"** (volta ao passo 1).
- O resumo e a lista do mês são buscados **juntos** (`Promise.all`), porque
  precisam refletir o mesmo mês — vindo em momentos diferentes, o total do topo
  poderia não bater com as linhas logo abaixo.

### 7.3 Passos 1 a 5 — mesma estrutura

1. **Cartão de destaque**: rótulo do tipo, valor grande do tipo no mês, nº de
   lançamentos.
2. **Formulário "Novo lançamento"** (vira "Editando #12" ao editar).
3. **Tabela** com Editar / Remover.

O formulário muda conforme o tipo:

| Tipo | Campos |
|---|---|
| Receitas, Economia | caixa "Repete todo mês", **marcada por padrão** |
| Despesas fixas | sempre mensal, **sem** a caixa |
| Despesas variáveis | sempre pontual, só campo **Data** |
| Dívidas | mensal + campo **Parcelas** (o fim é calculado sozinho) |

- Mensal → campos "A partir de" e "Até (opcional)" em **mês/ano** (`input[type=month]`).
- Pontual → campo **Data**, com o padrão no mês que a pessoa está navegando
  (não no mês atual do calendário).
- O campo de valor aceita as três formas que a pessoa digita: `1.234,56`,
  `1234,56` e `1234.56`. Se tem vírgula, ela é o decimal e os pontos são milhar.
- Erro de campo vindo do banco aparece embaixo do campo; erro geral, numa faixa.
- Ao salvar com sucesso, o formulário volta ao estado inicial.

Tabela: colunas **Descrição | Categoria | Quando | Valor | ações**.
A coluna "Quando" escreve:

- pontual → `15/08/2026`
- parcelado → `Parcela 7 de 48`
- recorrente com fim → `Mensal, 03/2026 a 02/2029`
- recorrente sem fim → `Todo mês desde 03/2026`

Lançamento recorrente leva um **selo "mensal"** ao lado da descrição. Remover um
recorrente **pede confirmação** com o aviso de que ele sai de **todos** os meses,
não só daquele.

Datas: nunca use `new Date('2026-08-15')` para exibir — isso interpreta como UTC
e mostra o dia anterior. Quebre a string.

### 7.4 Passo 6 — Visão geral

Nesta ordem vertical:

1. **Cartão "Disponível para gastar"** com o valor grande e sozinho — é o número
   que a pessoa abriu o app para ver. Embaixo:
   - positivo: *"De R$ 8.300,00 que entraram, R$ 6.506,25 já têm destino."*
   - negativo: valor em **vermelho** e *"As saídas passam as entradas em R$ X neste mês."*
2. **Cinco tiras**: Receitas, Despesas fixas, Despesas variáveis, Economia, Dívidas.
3. **Rosca "Para onde foi o dinheiro"**, com o disponível no buraco do meio e
   legenda em texto com rótulo, percentual e valor.
4. **"Saídas por categoria"**: barras horizontais, a maior categoria como 100% da
   largura, valor à direita.

---

## 8. Identidade visual

Ciano e azul sobre cinza-azulado. O cinza carrega a interface, o azul comanda a
ação, o ciano marca o que é dado (total, barras, foco). Cor só onde significa
algo.

### 8.1 Tema claro

```
cinza:  #f7fafc #eef3f8 #dfe8f0 #c6d4e1 #93a8ba #64798d #33485c #0f1f2d
azul:   #1f7ae0 #1265c6 #0d4d9c
ciano:  #6fe0f2 #23c9e3 #0aa9c7 #0a89a3

fundo #eef3f8 · superfície #ffffff · borda #dfe8f0
texto #0f1f2d · texto suave #64798d
primária #1265c6 · acento #0aa9c7 · perigo #c33a34
gradiente de ação: linear-gradient(135deg, #1265c6, #0aa9c7)
raio 14px (9px nos campos)
```

### 8.2 Tema escuro

O escuro **não é o claro invertido** — tem seus próprios tons, e os dois recebem
o mesmo cuidado:

```
fundo #0a131b · superfície #101d28 · superfície suave #152430
borda #21323f · borda forte #2e4354
texto #e7eff6 · texto suave #8ba2b6
primária #2f8cec · acento #2ad2ec · perigo #f0776e
```

Claro por padrão, com alternador. O tema é **escolhido pela pessoa e guardado no
navegador**, não herdado do sistema (quem quer o app claro num Windows escuro
consegue). `localStorage` pode estourar em janela anônima: proteja leitura e
escrita com `try/catch` e, no pior caso, abra no claro.

### 8.3 Cores das fatias da rosca

Validadas para protanopia, deuteranopia e contraste, **nesta ordem** (fixa, 4.5):

```
claro:  #0891b2  #1e40af  #0d9488  #1d4ed8  #0f766e
escuro: #4dd8ee  #3b82f6  #2dd4bf  #2563eb  #14b8a6
```

Se mudar a paleta, fatias vizinhas têm que continuar distinguíveis — e me diga o
que mudou e por quê.

A rosca é SVG: cada fatia é um arco com `stroke-dasharray` proporcional ao valor,
com ~2px de respiro na cor da superfície entre fatias (separa sem precisar de
borda).

### 8.4 Tipografia

`system-ui` no corpo. **Números de dinheiro em fonte tabular**
(`font-variant-numeric: tabular-nums`), para as colunas alinharem. Moeda sempre
por `Intl.NumberFormat('pt-BR', { style: 'currency', currency: 'BRL' })`.

---

## 9. Estados, acessibilidade, responsivo, movimento

**Cada tela precisa dos quatro estados:**

- **Carregando** → esqueleto no lugar do conteúdo, não spinner no meio da tela.
- **Vazio** → "Nada lançado neste mês.", sem parecer erro. No gráfico: "Lance uma
  receita e uma despesa para o gráfico aparecer."
- **Erro** → faixa com a mensagem do servidor e botão **"Tentar de novo"**.
- **Saldo negativo** → tratado em 7.4 e 4.5.

**Acessibilidade:** nada identificado só por cor (a legenda traz rótulo,
percentual e valor em texto); foco visível em todo elemento interativo; `label`
em todo campo; a rosca com `role="img"` e um `aria-label` que descreva as fatias.

**Responsivo:** nada de `transform: scale()` na tela inteira. Abaixo de 900px o
conteúdo empilha e a **tabela vira cartões**, com rótulo à esquerda e valor à
direita (`data-rotulo` + `::before` no CSS resolve sem JS).

**Movimento, discreto e explicando de onde a coisa veio:** blocos entrando em
cascata, a rosca se desenhando do zero (arcos nascem com comprimento zero), o
número principal contando até o valor ao trocar de mês. **Tudo desligado** sob
`prefers-reduced-motion: reduce`.

---

## 10. Estrutura de arquivos esperada

```
supabase/
  migracao.sql           schema + referência + RLS + trigger + funções, numa transação
src/
  main.tsx
  App.tsx                sessão, menu, barra, seletor de mês, roteamento por hash
  supabase.ts            o client (uma instância só, exportada)
  types.ts               espelho do contrato: se o SQL mudar, o TS quebra aqui
  navegacao.ts           as 6 seções e o hook do hash
  tema.ts                claro/escuro + persistência protegida
  api/orcamento.ts       as chamadas: RPCs e insert/update/delete
  hooks/useOrcamento.ts  busca resumo + lista juntos, expõe criar/atualizar/remover
  components/
    Entrada.tsx          tela pública com o botão do Google
    SecaoTipo.tsx        destaque + formulário + tabela (passos 1 a 5)
    FormularioLancamento.tsx
    TabelaLancamentos.tsx
    VisaoGeral.tsx       passo 6
    GraficoDestino.tsx   a rosca em SVG
    PassoNavegacao.tsx   rodapé de passos
    Icones.tsx
  index.css              variáveis dos dois temas + estilos
.env.example             só as duas VITE_*
README.md                o passo a passo da seção 11
```

TypeScript em modo estrito. Sem `any`. Nada de `@ts-ignore`.

---

## 11. O que escrever no README (é por aqui que eu vou subir)

Passo a passo numerado, do zero até no ar, assumindo que eu não conheço o
Supabase:

1. Criar projeto no Supabase (free tier, região South America / São Paulo) e
   guardar a senha do banco.
2. **SQL Editor** → colar `supabase/migracao.sql` → Run. Diga o que deve
   aparecer quando dá certo.
3. **Google OAuth**: criar o ID do cliente OAuth (Web) no Google Cloud Console,
   onde colar a URL de callback do Supabase
   (`https://<projeto>.supabase.co/auth/v1/callback`), e onde colar Client ID e
   Secret no Supabase (Authentication → Providers → Google).
4. **Authentication → URL Configuration**: Site URL e Redirect URLs, com
   `http://localhost:5173` para desenvolvimento e o domínio da Vercel para
   produção. Avise que esquecer esse passo é o motivo mais comum de o login
   "voltar para a tela de entrada sem erro".
5. Copiar Project URL e **anon key** (Settings → API) para `.env.local`.
6. `npm install && npm run dev`.
7. Deploy: importar o repositório na Vercel, definir as duas variáveis de
   ambiente, deploy. A partir daí, `git push` publica.
8. Backup: onde ficam os backups automáticos do Supabase no free tier e como
   exportar meus dados por conta própria (`pg_dump` ou a UI).
9. Um aviso honesto sobre o free tier: projeto sem acesso por alguns dias entra
   em pausa e precisa ser retomado no painel. Diga como retomar.

---

## 12. O que não fazer

- ❌ **Somar dinheiro no front.** Totais, percentuais e parcela do mês vêm do
  banco. O front formata.
- ❌ Validar só em TypeScript. Toda regra da seção 3.5 vive no trigger.
- ❌ Desligar RLS, "só para testar", em qualquer tabela.
- ❌ Pôr `service_role` no front, no `.env.example` ou em comentário.
- ❌ Gerar 36 linhas para um aluguel de 3 anos. Recorrência é **uma** linha.
- ❌ Reordenar as fatias da rosca por valor.
- ❌ Recalcular percentual no front.
- ❌ `float`/`double` para dinheiro.
- ❌ `new Date(isoDate)` para exibir data.
- ❌ Biblioteca de gráficos, de componentes, de formulário, de router ou de
  estado. O app é pequeno; as dependências são React, React-DOM e
  `@supabase/supabase-js`.
- ❌ Duplicar as listas de tipos e categorias em TypeScript. Elas vêm do banco.

---

## 13. Critérios de aceitação

Teste cada item **de verdade** antes de me entregar, e me diga o resultado de
cada um:

**Isolamento (o mais importante)**
1. Com duas contas Google diferentes, A não vê nenhum lançamento de B na lista
   nem no resumo.
2. A tentando `update`/`delete` direto no `id` de uma linha de B afeta 0 linhas.
3. `select` de A no `id` de B volta **vazio** (não "forbidden").
4. Um `select` na tabela usando só a chave anônima, sem sessão, não devolve nada.

**Regras**
5. Cadastrar "Salário" como `DIVIDA` → recusado pelo banco.
6. Lançamento com `data` **e** `vigencia_inicio` → recusado.
7. `DESPESA_FIXA` pontual → recusado com a mensagem da seção 3.5.
8. `DESPESA_VARIAVEL` recorrente → recusado.
9. `parcelas` em tipo que não é dívida → recusado.
10. Valor 0 ou negativo → recusado.
11. Dívida com início 03/2026 e 48 parcelas: `vigencia_fim` calculado para o
    último dia de 02/2030, sem eu informar nada.

**Recorrência**
12. Despesa fixa lançada em 03/2026 sem fim aparece em 03/2026, 08/2026 e
    01/2030 — sem relançar.
13. A mesma dívida mostra "Parcela 1 de 48" em 03/2026 e "Parcela 6 de 48" em
    08/2026, mudando ao navegar pelos meses.
14. Vigência encerrada em 12/2026 não aparece em 01/2027.
15. Lançamento criado com vigência começando dia 17 é normalizado para dia 1.

**Cálculo**
16. Com receitas 8.300,00, fixas 3.174,60, variáveis 1.151,65, economia 1.200,00
    e dívidas 980,00: `comprometido` = 6.506,25 e `disponivel` = 1.793,75, em
    centavos exatos.
17. Os percentuais de `destino` somam **exatamente 100,0**.
18. Mês com mais saída que entrada: `disponivel` negativo, fatia "Disponível"
    **ausente** do gráfico, número em vermelho e a frase do rombo.
19. Mês sem nenhum lançamento: todos os totais zero, `destino` vazio, tela de
    vazio em vez de erro.
20. O total do cartão de destaque de cada passo bate com a soma das linhas da
    tabela daquele passo.

**Interface**
21. Os 6 passos navegam na ordem; o passo 5 mostra "Ver o resumo" e o 6,
    "Recomeçar".
22. Recarregar a página em `#/dividas` volta no passo 5.
23. Trocar o mês recarrega resumo e lista, e o seletor continua visível.
24. Tema escuro aplicado em todas as telas, inclusive na entrada e nos esqueletos,
    e sobrevive a recarregar a página.
25. Em 390px de largura: nenhuma rolagem horizontal, tabela como cartões, menu
    como gaveta.
26. Com `prefers-reduced-motion: reduce`, nenhuma animação roda.
27. Navegação só por teclado alcança e opera todos os controles, com foco
    visível.
28. Supabase fora do ar (desligue a rede): faixa de erro com "Tentar de novo",
    sem tela branca.

---

## 14. Como me entregar

1. **Comece pelo SQL** e me mostre `supabase/migracao.sql` antes do front. Se
   alguma regra das seções 3 a 5 ficar ambígua, pergunte **antes** de escrever.
2. Depois o front, em arquivos completos (não trechos).
3. No fim, me diga em texto curto:
   - o que você decidiu e eu não especifiquei;
   - onde você discordou da minha especificação e por quê;
   - o resultado de cada item da seção 13 que **não** passou;
   - o que ficou de fora.
4. Comentários no código explicam **por que**, não o que. Se um comentário
   apenas repete a linha de baixo, apague.
5. Textos de interface, mensagens de erro, nomes de variáveis e de colunas em
   **português do Brasil**.

Se algo aqui estiver internamente contraditório, aponte em vez de escolher em
silêncio.
