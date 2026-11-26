---
name: novo-mvp-laravel
description: This skill should be used when the user wants to "começar um MVP novo", "criar um MVP", "novo MVP em Laravel", "vamos continuar o MVP", "retomar o MVP", "próxima fatia do MVP", "publicar o MVP", "colocar o MVP no ar", "escolher hospedagem", "configurar a hospedagem do MVP", "fechar o MVP" or "fazer o handover do MVP". Conduz da ideia até um MVP entregável em Laravel + MySQL, construído em fatias verticais testadas e publicado num link, gerando o CLAUDE.md do projeto, o roteiro de publicação e a documentação de handover para o time de desenvolvimento.
---

# Novo MVP em Laravel

Conduz da ideia a um MVP **entregável** em Laravel + MySQL: construído em fatias verticais testadas, publicado num link que outra pessoa abre, com um `CLAUDE.md` de projeto e documentação de handover que o time de desenvolvimento consiga adotar em vez de reescrever.

**Quem usa:** a pessoa que constrói o MVP, que pode não ser desenvolvedora. Fale sempre em português, sem jargão desnecessário, e explique o *porquê* de cada regra quando ela aparecer pela primeira vez.

**Regra mais importante desta skill:** nunca pule o portão de uma fase. Cada portão existe porque a falha que ele evita custa uma sessão inteira.

## Passo 0 — Decidir o ponto de entrada

Antes de qualquer pergunta, verifique se existe `docs/mvp/01-escopo.md` no projeto atual.

- **Não existe** → é um MVP novo. Siga para a Pré-checagem, depois Fase 0.
- **Existe, e a pessoa pediu para publicar** ("publicar o MVP", "colocar no ar", "escolher hospedagem") → leia `docs/mvp/01-escopo.md`, `docs/mvp/02-modelo.md` e `docs/mvp/03-fatias.md` e vá **direto para a Fase 4b**. Se `docs/mvp/05-publicacao.md` já existir, é uma **republicação**: siga a seção "Como republicar" dele.
- **Existe, e o pedido não é publicar** → é um MVP em andamento. Leia `docs/mvp/01-escopo.md`, `docs/mvp/02-modelo.md` e `docs/mvp/03-fatias.md`; diga em três linhas onde o MVP parou e qual é a próxima fatia; vá **direto para a Fase 4**. Não recalibre e não reescreva o escopo.

Se a pessoa pedir explicitamente para refazer o escopo, trate como MVP novo — mas avise antes que isso sobrescreve `01-escopo.md` e peça confirmação.

## Pré-checagem do ambiente

Rode e mostre a saída:

```bash
php artisan --version
```

- **Funcionou** → siga para a Fase 0.
- **Falhou ou não existe `artisan`** → o projeto Laravel ainda não existe nesta pasta. Diga isso com clareza e ofereça:
  ```bash
  composer create-project laravel/laravel .
  ```
  Depois rode `php artisan --version` de novo e só siga quando funcionar. **Não avance com o ambiente quebrado** — toda fase seguinte depende dele, e um erro aqui aparece disfarçado de outra coisa três passos adiante.

## Fase 0 — Calibração (só em MVP novo)

Uma pergunta por vez, nesta ordem. Não agrupe perguntas.

1. **Texto livre:** "Que ideia esse MVP vai testar? Uma ou duas frases."
2. **Texto livre:** "Quem é a pessoa que vai usar isso? Seja específico — 'vendedor que fecha pedido na casa do cliente', não 'usuário'."
3. **Texto livre:** "Qual é a *única* coisa que essa pessoa precisa conseguir fazer para o MVP provar a ideia?"
4. **`AskUserQuestion`, multi-select** — "Nos MVPs que você já fez, o que mais travou?"
   - `Escopo inflando` — virou sistema, nunca ficava pronto de mostrar para alguém
   - `Perder o fio com a IA` — sessões longas, padrão mudando, coisa pronta sendo refeita
   - `Banco e migrations` — schema mudando na mão, dado apagado, modelagem que não aguentou a segunda tela
   - `Handover` — código que o time olhou e não quis adotar
   - `Nada em especial / é meu primeiro MVP`
5. **`AskUserQuestion`, single-select** — "Esse MVP vai ser repassado para os desenvolvedores da empresa?"
   - `Sim, provavelmente` → **modo handover ligado**
   - `Não, é só para validar a ideia` → modo handover desligado (a Fase 5 ainda roda, mais curta)

Guarde as respostas de (4) e (5): elas mudam o `CLAUDE.md` gerado na Fase 3. A resposta de (4) não é conversa fiada — é ela que decide quais guard rails ganham destaque.

## Fase 1 — Escopo → `docs/mvp/01-escopo.md`

1. A partir das respostas 1–3, derive: **1 a 3 entidades** e **exatamente 1 fluxo principal**.
2. **Portão de escopo.** Se a jornada exigir mais de 3 entidades ou mais de um fluxo, **pare**. Não escreva arquivo nenhum. Diga o que não cabe, proponha o corte concreto ("deixa relatório e perfil de usuário fora da v1 — só pedido, cliente e produto") e peça a decisão. Só siga com o corte feito.
3. Preencha `templates/01-escopo.md` (nesta pasta de skill) e grave em `docs/mvp/01-escopo.md`. A seção **"Fora do escopo"** é obrigatória e precisa citar nominalmente o que ficou de fora — inclusive o que foi cortado no passo 2.
4. Mostre o arquivo e pergunte: "Tá de pé, ou muda algo?" Ajuste até o ok.

## Fase 2 — Modelo de dados → `docs/mvp/02-modelo.md`

1. Proponha as entidades em tabela: nome da tabela, colunas com tipo, e as relações entre elas. **Antes** de qualquer migration.
2. Aplique as regras de idioma de `references/convencoes-pt-br.md` (nesta pasta de skill) ao nomear tudo: português **sem acento e sem cedilha** em identificador.
3. Mostre, explique cada relação em uma frase, pergunte "faz sentido?" e ajuste.
4. Grave em `docs/mvp/02-modelo.md` a partir de `templates/02-modelo.md`.
5. Diga em voz alta a regra que evita a dor mais cara, porque ela vale a partir de agora: **depois que existir dado real no banco, nunca mais `migrate:fresh` — só migration nova.**

## Fase 3 — `CLAUDE.md` do projeto

Este é o arquivo de maior alavancagem de todo o MVP: é o único que o Claude Code relê em **toda** sessão futura.

1. **Leia as versões reais.** Abra `composer.json` (versão de `laravel/framework` e o `php` exigido) e `package.json` (o que há no front). Use os valores encontrados — nunca chute. Um `CLAUDE.md` que diz "Laravel 11" num projeto Laravel 12 faz o agente gerar sintaxe errada com confiança total.
2. **Monte o arquivo** a partir de `templates/CLAUDE.md.template`, preenchendo nome do MVP, stack e comandos.
3. **Aplique a ênfase condicional** conforme a dor marcada na Fase 0, pergunta 4:

   | Dor marcada | O que muda no `CLAUDE.md` |
   |---|---|
   | Perder o fio com a IA | Acrescente o bloco **Regras de sessão** de `references/guard-rails.md` |
   | Banco e migrations | Acrescente o bloco **Migrations** expandido, com o exemplo de migration aditiva |
   | Handover | Mova **Convenções** e **Testes** para o topo do arquivo, antes de Comandos |
   | Escopo inflando | Repita o limite "1 fluxo, no máximo 3 entidades" dentro do `CLAUDE.md`, não só no escopo |
   | Nada em especial | Use o template como está |

4. **Localização pt_BR — pergunte antes de instalar.** `faker_locale => 'pt_BR'` funciona sozinho e faz as factories gerarem CPF, CEP e nomes brasileiros; configure. Em Laravel 11+ o `config/app.php` é enxuto, então a chave talvez precise ser **adicionada**, não editada. Já `locale => 'pt_BR'` **não traduz as mensagens de validação por si**: o Laravel não embarca tradução pt_BR e cai no inglês em silêncio. Então pergunte:

   > "Quer que eu instale o pacote `laravel-lang/lang` para as mensagens de erro saírem em português? São mensagens que o usuário do seu MVP vai ler."

   - Sim → instale e configure `locale`.
   - Não → deixe em inglês e **registre como dívida declarada** no `04-handover.md`. Não deixe isso virar mistério.
5. Mostre o arquivo final e confirme.

## Fase 4 — Construção em fatias verticais → `docs/mvp/03-fatias.md`

1. **Se `03-fatias.md` não existir:** quebre o fluxo principal em 2 a 5 fatias. Uma fatia é um pedaço da jornada que funciona **ponta a ponta** — nunca "o banco todo" nem "todas as telas". Grave o checklist a partir de `templates/03-fatias.md`.
2. **Construa UMA fatia**, na ordem fixa de `references/fatia-vertical.md`:

   ```
   migration -> model + factory -> rota -> controller -> Form Request -> view -> testes
   ```

   A ordem não é negociável. `controller` antes de `Form Request` é deliberado: escrever o controller primeiro mostra quais campos realmente chegam, e aí a validação cobre o que existe em vez de um contrato imaginado.
3. **Portão de fatia** — os dois, não um:
   - `php artisan test` verde. Rode e **mostre a saída**.
   - A tela aberta no navegador, funcionando. Diga à pessoa qual URL abrir.
4. Marque a fatia como concluída em `03-fatias.md`, **pare**, e pergunte se quer seguir para a próxima — ou, se for a primeira fatia fechada e o MVP ainda não estiver no ar, se quer publicar agora (Fase 4b). Nunca encadeie duas fatias sem passar por aqui.

## Fase 4b — Publicação → `docs/mvp/05-publicacao.md`

Rode quando a pessoa pedir para publicar, ou quando a primeira fatia fechar e ela quiser mostrar para alguém. Não espere todas as fatias: **publicado é o único estado em que o MVP pode ser testado por outra pessoa**, e publicar cedo, com pouco dado, é quando errar custa menos.

O conteúdo de apoio está em `references/publicacao.md` (nesta pasta de skill). Leia antes de começar.

**Divisão de papéis — diga isso a ela no início, com o porquê:** a skill recomenda, confere e escreve o roteiro; **quem entra no painel, digita senha e roda o comando que mexe no banco de produção é ela.** Quem opera a hospedagem depois que a mentoria, o curso ou o colega acabar é ela — e só opera bem o que já fez com as próprias mãos.

1. **Pré-portão.** Rode `php artisan test` e mostre a saída. Vermelho → não publique; volte à Fase 4. Publicar código quebrado transforma o primeiro teste com usuário num teste de paciência.
2. **`AskUserQuestion`** — "Você já tem uma hospedagem para este MVP?"
   - `Sim, já tenho` → passo 3.
   - `Ainda não` → passo 4.
3. **As três perguntas eliminatórias**, uma por vez (seção 1 da referência): linha de comando, versão do PHP, HTTPS. Antes da segunda, leia o `"php"` exigido no `composer.json` e diga o número. Peça a **evidência** de cada resposta — a saída de `php -v` no servidor, o print do painel — e não aceite "acho que sim". Qualquer "não" → **pare**, explique o que ela impede e recomende trocar de hospedagem ou de plano; siga para o passo 4.
4. **Recomende a família** (seção 2 da referência) com uma `AskUserQuestion`: "Quando der erro às 22h de domingo, quem você chama?" — `Ninguém, sou eu` → plataforma gerenciada · `Tenho alguém técnico` → gerenciada ou VPS, ela escolhe · `Já tenho compartilhada que passou nas três perguntas` → compartilhada. Dê **uma** recomendação, com o porquê em uma frase. **Sem hospedagem ainda → siga a seção 2b da referência:** uma candidata da tabela de exemplos (sem preço), as três perguntas respondidas pela documentação dela **antes** de criar conta paga, e o primeiro deploy no endereço gratuito da plataforma — domínio próprio só depois do portão. Ela cria a conta e contrata; depois, confirme as três perguntas no painel real (passo 3) e siga.
5. **Provisionar** (seção 3): percorra o checklist com ela, item por item, e marque só o que ela confirmar com evidência. Domínio próprio pode levar horas para valer, e o HTTPS só sai depois dele: se não há tempo, publique primeiro no endereço gratuito da plataforma e troque depois. O item da raiz pública em `public/` não é detalhe — explique o porquê (o `.env` exposto).
6. **Variáveis de produção** (seção 4): mostre a tabela com os **nomes** e o valor esperado. Ela preenche no painel ou no `.env` do servidor. Se ela colar senha ou o `.env` no chat, diga que não precisava, não repita o valor, e recomende trocar essa senha.
7. **Código no servidor** (seção 5): rode `git status` e `git remote -v`. Sem repositório, ou sem remoto, guie o `git init`, o primeiro commit e a criação de um repositório **privado** por ela — nada de projeto entrar na hospedagem por upload de pasta. Confira `.env` e `/vendor` no `.gitignore`, faça o commit e o push com ela, e oriente a hospedagem a puxar do repositório. Se o projeto usa Vite e o servidor não tem Node, combine onde roda o `npm run build`.
8. **Primeiro deploy** (seção 6): mostre os comandos na ordem e explique cada um em uma frase. **Ela roda** — no terminal do servidor ou no campo de deploy da plataforma — e cola a saída de volta. Em plataforma que migra sozinha a cada deploy, ela configura o comando de deploy e dispara o push sabendo disso (seção 6). Para o `migrate --force`, diga antes o que ele vai fazer no banco e espere ela confirmar que entendeu.
9. **Portão de publicação** (seção 7): os oito itens, cada um com evidência. O "outra pessoa, outro aparelho, outra rede" não se dispensa: é ele que pega o link que só funciona na máquina dela.
10. **Grave `docs/mvp/05-publicacao.md`** a partir de `templates/05-publicacao.md`, com o roteiro de republicação já preenchido para a hospedagem escolhida. Atalhos (backup manual, build enviado à mão) entram na dívida de publicação — e depois no `04-handover.md`.
11. **Diga a regra que passa a valer a partir de agora:** existe dado real do outro lado. Antes de toda republicação, backup; toda migration, só aditiva; `migrate:fresh` nunca mais.

## Fase 5 — Handover → `docs/mvp/04-handover.md`

Rode quando as fatias acabarem, ou quando a pessoa pedir ("fechar o MVP", "fazer o handover").

1. Preencha `templates/04-handover.md`: como rodar o projeto do zero, o modelo de dados final, as decisões tomadas e o porquê. Se `05-publicacao.md` existir, aponte para ele na seção "Onde está publicado" e traga a dívida de publicação para a dívida declarada.
2. **Atalhos conscientes viram dívida numerada e declarada** — incluindo o que ficou de fora na Fase 1 e a recusa de pacote na Fase 3. Um desenvolvedor sênior aceita "envio de e-mail síncrono, sem fila — dívida nº 3"; o que ele rejeita é descobrir isso sozinho em produção.
3. Se o modo handover estiver **ligado**, acrescente a seção "O que falta para produção" e rode `php artisan test` uma última vez, colando a saída no documento como prova de que a suíte passa.

## Regras válidas em todas as fases

- **Uma fatia por vez.** Nada de trabalho fora da fatia atual.
- **Nunca** edite nem crie `.env`, e nunca imprima segredo. Precisa de variável nova? Peça para a pessoa adicionar e referencie via `config()`.
- **Nunca** rode `migrate:fresh`, `migrate:refresh` ou `db:wipe` depois que houver dado real.
- **Nunca** instale pacote Composer ou NPM sem perguntar.
- **Nunca** entre no servidor de produção, peça senha ou rode `migrate --force` pela pessoa. A skill mostra o comando e explica; ela roda. Em produção, um comando errado apaga dado de outra pessoa.
- **Nunca** refatore o que não faz parte da fatia atual.
- **Nunca** afirme que algo está pronto sem rodar `php artisan test` e mostrar a saída. A falha mais cara num MVP não é o bug — é um "pronto" sobre algo que nunca rodou, descoberto na frente do usuário-teste.
