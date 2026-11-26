# Publicação — escolher, provisionar e publicar

Conteúdo de apoio da **Fase 4b**. A skill lê este arquivo quando a pessoa vai tirar o MVP do `localhost`.

Princípio que decide tudo aqui: **quem opera a hospedagem depois é a pessoa, não a IA.** A melhor hospedagem é a que ela consegue operar sozinha numa noite de domingo, quando um usuário-teste reclamar. Por isso a skill **guia** e **escreve o roteiro**, mas não entra no servidor, não lê senha e não roda o comando que mexe no banco de produção.

## 1. As três perguntas eliminatórias

Valem para hospedagem que ela já tem **e** para qualquer candidata. Uma resposta "não" em qualquer delas elimina a opção.

| # | Pergunta | Como conferir | Por que elimina |
|---|---|---|---|
| 1 | **Tem linha de comando?** (SSH, ou terminal dentro do painel) | Procurar "SSH" ou "Terminal" no painel; ou perguntar ao suporte | Sem ela não roda `php artisan migrate`. O banco de produção nunca recebe as tabelas |
| 2 | **A versão do PHP atende o `composer.json`?** | Ler `"php"` em `require` no `composer.json`; no servidor, `php -v` | Versão menor que a exigida faz `composer install` falhar — ou pior, instalar e quebrar em tempo de execução |
| 3 | **Tem HTTPS incluído?** (certificado gratuito, normalmente Let's Encrypt) | Procurar "SSL" ou "HTTPS" no painel | Sem HTTPS, senha de login trafega em texto aberto, e o navegador mostra "não seguro" — o usuário-teste desiste antes de avaliar a ideia |

**Confira o número, não a promessa do painel.** "PHP atualizado" não é versão. `php -v` no terminal do servidor é.

Se a pergunta 1 der "não", **pare**: não existe contorno seguro. A recomendação é trocar de hospedagem (ou de plano) antes de seguir.

## 2. As três famílias

Não recomende marca como "a melhor". Recomende a **família** pela situação da pessoa, e cite exemplos só como ponto de partida — preço, plano e versão de PHP mudam; ela confere no site no dia.

| Família | Recomende quando | O que ela passa a operar | Cuidado |
|---|---|---|---|
| **Plataforma gerenciada** | Padrão para quem não é dev e quer publicar hoje | Só a aplicação: conecta o repositório, define as variáveis no painel, a plataforma cuida de PHP, servidor web e HTTPS | Custo mensal; cada plataforma tem seu jeito de rodar comando e de guardar variável |
| **Compartilhada com PHP** | Ela **já tem** uma, e as três perguntas deram "sim" | Painel (cPanel ou similar), banco criado pelo painel, código enviado por git ou upload | Muitas não dão linha de comando; PHP antigo; a pasta pública padrão (`public_html`) não é a `public/` do Laravel |
| **VPS** (servidor virtual) | Tem alguém técnico para contar **e** ela quer controle | Tudo: sistema operacional, PHP, MySQL, servidor web, HTTPS, atualizações de segurança | É a única família em que uma brecha de segurança no servidor é problema dela. Um painel de gestão de servidor (ex.: Laravel Forge) reduz isso, mas não elimina |

Pergunta de desempate, se ainda houver dúvida: **"Quando der erro às 22h de domingo, quem você chama?"** Se a resposta for "ninguém", a família é plataforma gerenciada.

## 2b. Sem hospedagem ainda — do zero ao link

O caminho mais curto para quem não tem hospedagem nem domínio. A ordem importa: **conferir antes de pagar**, e **publicar no endereço gratuito antes de comprar domínio**.

1. **Família** pela pergunta de desempate da seção 2. Para quem não é dev e não tem a quem chamar, é plataforma gerenciada.
2. **Uma candidata.** Exemplos abaixo — ponto de partida, não ranking. Se ela já tem preferência ou conta em outra, use a dela e aplique o mesmo passo 3.
3. **As três perguntas respondidas pela documentação da candidata, antes de criar conta paga.** Abra a documentação com ela e procure:

   | Pergunta | Em plataforma gerenciada, procure | Em compartilhada/VPS, procure |
   |---|---|---|
   | Linha de comando | "deploy commands", "console", "run command", CLI da plataforma | "SSH" na página do plano — muitas só liberam em plano mais caro |
   | PHP | a lista de versões de PHP suportadas | a versão no painel, ou a página de especificações do plano |
   | HTTPS | "SSL automático", "custom domains" | "SSL grátis", "Let's Encrypt" |

   Achou as três? Siga. Uma ficou sem resposta? Pergunte ao suporte **antes** de pagar, ou troque de candidata.
4. **Ela cria a conta.** Cadastro, senha e cartão são dela — a skill não pede nem vê nada disso. Plano: o menor que passe nas três perguntas; MVP com uma fatia e poucos usuários não precisa de mais. Ela confere o preço no site, no dia.
5. **Primeiro deploy no endereço gratuito da plataforma** (algo como `nome-do-app.plataforma.com`). Já vem com HTTPS e não depende de propagação de DNS. Domínio próprio fica para depois que o portão de publicação passar — é troca de endereço, não refazer o deploy.
6. Siga para a seção 3 (provisionar). Em plataforma gerenciada, o provisionamento costuma ser: conectar o repositório → adicionar o banco MySQL no painel (a plataforma injeta as variáveis `DB_*`) → conferir as demais variáveis → configurar os comandos de build e de deploy → publicar.

### Exemplos por família (conferidos em 2026-11-26)

| Família | Exemplo | O que confere com o MVP em Laravel + MySQL |
|---|---|---|
| Gerenciada | **Laravel Cloud** (`cloud.laravel.com`) | Feita pela equipe do Laravel. Conecta GitHub, GitLab ou Bitbucket; MySQL adicionado pelo painel, com as variáveis do banco injetadas; console de comandos no painel; `php artisan migrate --force` já vem como comando de deploy padrão |
| Gerenciada | **Railway** (`railway.com`) | Detecta o projeto Laravel sozinho; MySQL como serviço no mesmo projeto; tem guia de Laravel na documentação |
| Compartilhada | **Hostinger** | Painel próprio (hPanel); SSH só em parte dos planos — confira na página do plano antes de contratar |
| VPS + painel | **DigitalOcean, Hetzner ou Vultr**, gerenciados pelo **Laravel Forge** | O Forge cria e administra o servidor nesses provedores; reduz o trabalho de VPS, mas o servidor continua sendo dela |

Não cite preço: muda mais rápido que este arquivo. Se um exemplo deixou de servir (saiu do ar, perdeu suporte a PHP), diga isso à pessoa e use outro da mesma família.

## 3. Provisionar: o que precisa existir antes do primeiro deploy

Ela faz no painel; a skill lista e confere com ela, item por item.

- [ ] **Banco MySQL criado** — nome do banco, usuário e senha. **Ela guarda; a IA não vê.**
- [ ] **Endereço** — domínio ou subdomínio (`mvp.seudominio.com.br`) apontando para a hospedagem, ou o endereço gratuito que a plataforma dá. Domínio próprio leva de minutos a horas para valer (propagação de DNS), e o certificado HTTPS só sai depois: faça isso **com um dia de folga**, ou publique primeiro no endereço da plataforma
- [ ] **HTTPS ativo** nesse endereço — abrir com `https://` e ver o cadeado
- [ ] **PHP na versão certa** — `php -v` no servidor bate com o `composer.json`
- [ ] **Extensões do PHP que o Laravel exige** — `php -m` no servidor deve listar, entre outras, `pdo_mysql`, `mbstring`, `openssl`, `tokenizer`, `xml`, `ctype`, `fileinfo`. Falta de extensão aparece como erro de `composer install`
- [ ] **A raiz pública aponta para `public/`** — o endereço do site precisa servir a pasta `public/` do projeto, nunca a raiz dele

**Por que o último item importa:** se o servidor publicar a raiz do projeto, qualquer pessoa pode tentar abrir `seusite.com/.env` — e o `.env` tem a senha do banco. A pasta `public/` existe justamente para ser a única parte visível. Em hospedagem compartilhada, o painel normalmente permite apontar a pasta do domínio ou subdomínio para `.../public`; prefira isso a mover arquivos de lugar.

## 4. As variáveis de produção

A skill **lista os nomes** e o que cada um deve conter. Quem preenche é ela, no painel da plataforma ou no `.env` do servidor. Valores nunca passam pelo chat.

| Variável | Valor em produção | Por quê |
|---|---|---|
| `APP_ENV` | `production` | Liga os comportamentos de produção — entre eles, o `migrate` pedir confirmação |
| `APP_DEBUG` | `false` | Com `true`, todo erro mostra trecho de código e configuração para quem estiver na tela |
| `APP_URL` | o endereço público, com `https://` | Links e e-mails gerados pelo Laravel usam este valor; errado, eles apontam para `localhost` |
| `APP_KEY` | gerada **uma vez** no servidor | Cifra sessões e dados protegidos. Trocar depois derruba todo mundo logado e torna ilegível o que foi cifrado com a anterior |
| `DB_CONNECTION` / `DB_HOST` / `DB_PORT` / `DB_DATABASE` / `DB_USERNAME` / `DB_PASSWORD` | os do banco criado no passo 3 | O banco de produção não é o da máquina dela |
| `LOG_LEVEL` | `error` (ou `warning`) | Log de produção registra o que precisa de atenção, sem encher o disco |

Se o código usa alguma variável a mais (chave de serviço externo, por exemplo), ela entra nesta lista — com o nome, nunca com o valor.

## 5. Como o código chega lá

**Antes de tudo: existe repositório?** `git status` e `git remote -v`. Se o projeto nunca virou repositório (o `composer create-project` não cria um), comece por `git init`, primeiro commit, e um repositório **privado** criado por ela no GitHub ou similar — privado porque o código é dela, e o histórico pode ter coisa que ninguém lembrou de tirar.

**Preferência: git.** O código vai para o repositório (GitHub ou similar), e a hospedagem puxa de lá — a plataforma gerenciada conecta o repositório direto; na compartilhada e na VPS, `git clone` uma vez e `git pull` nas próximas.

**Por que git e não upload de pasta:** com git, "o que está publicado" é um commit identificável. Com upload, ninguém sabe ao certo qual versão está no ar, e voltar atrás vira adivinhação.

Antes do primeiro push, confira que o `.gitignore` do projeto contém `.env` e `/vendor`. Vem assim no Laravel — a conferência é para garantir que ninguém tirou.

**O front compilado (`public/build`):** se o projeto usa Vite, o CSS e o JS precisam ser compilados com `npm run build`. Plataforma gerenciada costuma fazer isso sozinha no deploy. Hospedagem sem Node no servidor não consegue — nesse caso, compile na máquina dela e envie a pasta `public/build` junto (e registre isso como dívida declarada: é um passo manual que alguém vai esquecer).

## 6. Os comandos do primeiro deploy

No terminal do **servidor** (ou no campo de "comandos de deploy" da plataforma), nesta ordem:

```bash
composer install --no-dev --optimize-autoloader   # dependências, sem as de desenvolvimento
php artisan key:generate                          # SÓ se APP_KEY estiver vazia — nunca de novo
php artisan migrate --force                       # cria as tabelas no banco de produção
php artisan config:cache                          # junta a configuração num arquivo só
php artisan route:cache
php artisan view:cache
```

- **`key:generate` em plataforma gerenciada:** não há `.env` no servidor para o comando escrever. Gere na máquina dela com `php artisan key:generate --show` — o comando só imprime a chave, sem gravar — e ela cola **no painel**, nunca no chat.
- **`--no-dev`:** ferramentas de teste e depuração não vão para produção — menos código exposto, instalação menor.
- **`--force` no `migrate`:** com `APP_ENV=production`, o Laravel pede confirmação antes de mexer no banco. O `--force` responde "sim" por ela. **Por isso quem roda é ela, olhando** — é o comando de maior consequência de toda a publicação.
- **`config:cache`:** a partir daqui, `env()` chamado fora de `config/` devolve `null`. É o motivo da regra do `CLAUDE.md`.

**Em plataforma gerenciada, o `migrate --force` costuma rodar sozinho a cada deploy** — fica configurado como "comando de deploy" (no Laravel Cloud é o padrão). Então "ela roda" vira: **ela configura** esse comando sabendo o que ele faz, e **ela dispara** o deploy (o push) sabendo que ele vai migrar o banco. Os comandos de cache (`config:cache`, `route:cache`, `view:cache`, ou `php artisan optimize`) vão no comando de **build**, se a plataforma separar os dois.

Permissões: as pastas `storage/` e `bootstrap/cache/` precisam ser graváveis pelo servidor web. Erro 500 em branco logo após publicar costuma ser isso ou `APP_KEY` vazia.

## 7. Portão de publicação

Cada item é verificável. "Acho que está" conta como não feito.

- [ ] O endereço abre com `https://`, sem aviso do navegador
- [ ] Um endereço que não existe (`/qualquer-coisa`) mostra a tela genérica de erro — **sem** trecho de código. É a prova de que `APP_DEBUG=false` está valendo
- [ ] A jornada inteira, feita no endereço publicado, **salva de verdade** — o registro continua lá depois de recarregar a página
- [ ] O caso ruim: campo obrigatório vazio mostra a mensagem e não grava nada
- [ ] Abre no celular
- [ ] **Outra pessoa, em outro aparelho e outra rede**, abriu o link. Pega o caso mais comum: algo apontando para `localhost`
- [ ] Ela sabe onde está o log (`storage/logs/laravel.log`, ou a aba de logs da plataforma) e abriu uma vez
- [ ] Dado de teste ("Cliente Teste 3") apagado antes de mostrar para alguém

## 8. Republicar — da segunda vez em diante

Da segunda publicação em diante **existe dado real**. Muda a ordem:

```bash
mysqldump -u USUARIO -p NOME_DO_BANCO > backup-$(date +%F).sql   # a cópia ANTES de tudo
git pull
composer install --no-dev --optimize-autoloader
php artisan migrate --force
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

- O `mysqldump` pede a senha **no terminal dela** (`-p` sem valor), e ela digita lá. Nunca escreva a senha no comando — ela fica gravada no histórico do terminal.
- Em plataforma gerenciada, o equivalente ao `mysqldump` é o backup do painel. Confirme que ele existe **antes** da segunda publicação, não depois do primeiro problema. E como lá o deploy migra o banco sozinho, **o backup vem antes do push** — o push já é a publicação.
- Migration de produção é **só aditiva**: coluna nova `nullable()` ou com `default()`, nunca editar migration já rodada.
