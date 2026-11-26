# Kit MVP

> Da ideia ao MVP funcional com Claude Code — **Laravel + MySQL**.

Um skeleton reutilizável para construir MVPs que **funcionam e são entregáveis**: se o MVP provar a ideia, o time de desenvolvimento consegue adotar o código em vez de reescrevê-lo.

Não é um boilerplate e não ensina Laravel. É **condução**: ele corta o escopo, define o modelo de dados antes da primeira migration, escreve o `CLAUDE.md` do projeto, constrói em fatias testadas, ajuda a escolher a hospedagem e publicar, e termina com um documento de handover.

## Instalação

### Opção 1 — como plugin (recomendada)

Dentro do Claude Code, dois comandos:

```
/plugin marketplace add rclr-labs/plugins
/plugin install kit-mvp@rclr-labs
```

Vantagem: nada de copiar pasta, e atualizações chegam com `/plugin update kit-mvp`. Quem instalou pela Opção 2 atualiza com `git pull && ./instalar.sh kit-mvp` dentro da pasta clonada.

> **Instalou antes de 2026-11?** O kit morava em `rclr-labs/kit-mvp`, hoje arquivado — o `/plugin update` não traz mais nada de lá. Troque a origem uma vez: `/plugin marketplace remove rclr-labs`, depois os dois comandos acima.

(`kit-mvp` é o plugin; `rclr-labs` é o marketplace — daí o `@`. Instalada por aqui, a skill aparece como `kit-mvp:novo-mvp-laravel`; pelo script da Opção 2, como `novo-mvp-laravel`. Isso não muda nada no uso: você dispara pelas frases da tabela abaixo, não pelo nome.)

### Opção 2 — script de instalação

```bash
git clone https://github.com/rclr-labs/plugins.git
cd plugins
./instalar.sh kit-mvp
```

O script copia a skill para `~/.claude/skills/` — instalação **pessoal**: ela passa a valer em qualquer projeto Laravel que você abrir, sem copiar nada de novo. Rodar de novo atualiza. `./instalar.sh --help` explica as opções.

### Opção 3 — sem git, sem terminal

1. No GitHub, botão verde **Code** → **Download ZIP**.
2. Descompacte.
3. Arraste a pasta `plugins/kit-mvp/skills/novo-mvp-laravel` para dentro de `~/.claude/skills/`.
   (No Finder: `Shift + Cmd + G`, cole `~/.claude/skills`, Enter.)

## Como usar

Abra o Claude Code dentro da pasta do seu projeto Laravel e diga:

| O que você diz | O que acontece |
|---|---|
| "quero começar um MVP novo" | Calibração, escopo, modelo de dados, `CLAUDE.md` e a primeira fatia |
| "vamos continuar o MVP" | Lê onde parou e retoma na próxima fatia, sem recalibrar |
| "publicar o MVP" / "escolher hospedagem" | Três perguntas eliminatórias, recomendação de hospedagem, checklist de provisionamento e o roteiro de deploy — você roda os comandos, ele confere |
| "fazer o handover do MVP" | Escreve o documento de entrega para o time de desenvolvimento |

### O que ele cria no seu projeto

```
seu-projeto/
├── CLAUDE.md               # convenções e guard rails — lido em toda sessão
└── docs/mvp/
    ├── 01-escopo.md        # ideia, usuário, jornada única, FORA DO ESCOPO
    ├── 02-modelo.md        # tabelas e relações
    ├── 03-fatias.md        # checklist vivo da construção + diário de sessão
    ├── 04-handover.md      # entrega para os devs, com dívida declarada
    └── 05-publicacao.md    # onde está no ar e como republicar — sem senha
```

## As cinco ideias por trás disso

1. **O `CLAUDE.md` é o artefato de maior valor.** É o único arquivo que o Claude Code relê em *toda* sessão futura. Convenções que moram ali não se perdem; convenções ditas no chat se perdem na terceira sessão.

2. **Fatia vertical, nunca camada.** Uma fatia é um pedaço da jornada que funciona ponta a ponta (`migration → model → rota → controller → Form Request → view → testes`). Você sempre tem N jornadas completas, nunca meia tela — e é isso que impede o escopo de inflar.

3. **Escopo cortado por escrito.** Máximo 3 entidades, 1 fluxo, e uma seção "Fora do escopo" que nomeia o que ficou de fora. O que não está escrito volta sozinho.

4. **Guard rails nomeados, não princípios.** "Não rode `migrate:fresh`" é verificável. "Tenha cuidado com o banco" não é.

5. **A dívida é declarada, não escondida.** Um desenvolvedor sênior aceita "envio de e-mail síncrono, sem fila — dívida nº 3". O que ele rejeita é descobrir isso sozinho em produção.

## Alternativa sem instalar nada

`prompt-avulso/Prompt_MVP_Laravel.md` é a versão de uma página, para colar no início da conversa no Claude.ai ou em outra ferramenta. Funciona, mas não escreve arquivos nem controla os portões — use quando a skill não estiver disponível.

---

RCLR Labs · material da mentoria **IA com foco em MVP**
