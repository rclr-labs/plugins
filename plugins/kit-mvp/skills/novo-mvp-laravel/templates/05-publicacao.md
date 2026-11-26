# Publicação — [NOME DO MVP]

Onde o MVP está no ar e como publicar de novo. **Leia este arquivo antes de toda republicação.**

Nenhuma senha mora aqui. Este arquivo vai para o git; senha não vai.

## Onde está

| | |
|---|---|
| Endereço público | [https://...] |
| Hospedagem | [nome] · família: [gerenciada / compartilhada / VPS] |
| Por que esta | [1 linha — ex: "já tinha a conta e as três perguntas deram sim"] |
| Painel | [URL do painel — login e senha ficam com a dona, não aqui] |
| PHP no servidor | [versão de `php -v`] · exigido pelo `composer.json`: [versão] |
| Banco | MySQL [versão] · nome do banco: [nome] |
| Como o código chega | [git: repositório + branch / upload manual] |
| Publicado pela primeira vez em | [AAAA-MM-DD] |

## As três perguntas eliminatórias

- [ ] Linha de comando: [SSH / terminal do painel / comandos de deploy da plataforma]
- [ ] PHP atende o `composer.json`: [versão do servidor] ≥ [versão exigida]
- [ ] HTTPS incluído: [sim — como]

## Variáveis de produção

Só os **nomes**. Os valores ficam no [painel da plataforma / `.env` do servidor].

| Variável | Valor esperado |
|---|---|
| `APP_ENV` | `production` |
| `APP_DEBUG` | `false` |
| `APP_URL` | [endereço público com https] |
| `APP_KEY` | gerada uma vez no servidor em [AAAA-MM-DD] — **não gerar de novo** |
| `DB_*` | banco [nome] |
| `LOG_LEVEL` | `error` |
| [outra] | [o que é — sem o valor] |

## Como republicar

Na ordem. O primeiro comando é o que salva o dado se algo der errado.

```bash
[comando de backup — mysqldump ou "backup do painel em ..."]
[como o código novo chega — git pull / deploy pela plataforma]
composer install --no-dev --optimize-autoloader
php artisan migrate --force
php artisan config:cache
php artisan route:cache
php artisan view:cache
[npm run build ou envio de public/build, se for o caso]
```

## Onde ver o que deu errado

- Log: [storage/logs/laravel.log no servidor / aba de logs da plataforma]
- Erro 500 em branco: [`APP_KEY` vazia ou permissão em `storage/` e `bootstrap/cache/`]

## Portão de publicação — [AAAA-MM-DD]

- [ ] `https://` sem aviso do navegador
- [ ] Endereço inexistente mostra erro genérico, sem código
- [ ] Jornada inteira salvando de verdade no publicado
- [ ] Caso ruim (campo vazio) mostra mensagem e não grava
- [ ] Abre no celular
- [ ] Outra pessoa, outro aparelho, outra rede: [quem abriu]
- [ ] Log aberto uma vez
- [ ] Dado de teste apagado

## Dívida de publicação

Vai também para a dívida declarada do `04-handover.md`.

| nº | Atalho | Consequência | Como resolver |
|---|---|---|---|
| [ex] | [backup manual, só antes de publicar] | [dado do intervalo entre publicações não tem cópia] | [backup diário automático] |

## Histórico de publicações

| Data | O que subiu | Backup feito? | Quem publicou |
|---|---|---|---|
| [AAAA-MM-DD] | [primeira publicação — fatia 1] | [não havia dado] | [nome] |
