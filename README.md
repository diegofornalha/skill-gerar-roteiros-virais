# skill-gerar-roteiros-virais

Skill do Claude Code que gera o texto viral de um vídeo da série: um roteirista escreve na receita viral, um
conferidor mede a forma, um revisor independente lê o texto contra a fonte, e só o aprovado vai para
`entregas/1-textos`, pronto para a narração e com o painel atualizado.

É a skill que atende o pedido "Gere o texto viral do vNNN", o que o botão **Gerar** do Estúdio manda ao chat.

Ela é fina de propósito: a receita, os modelos de pedido e o conferidor moram no motor dos Roteiros virais (o módulo
`roteiros-virais`), e o Gerar e o painel moram no repositório da série,
[`meu-bot-video-flovatar`](https://github.com/diegofornalha/meu-bot-video-flovatar). A skill só diz como conduzir.

## Instalar

No meu-bot, importe a habilidade pelo link:

```
https://github.com/diegofornalha/skill-gerar-roteiros-virais
```

No terminal: clone em `~/.claude/skills/gerar-roteiros-virais`.

## O que ela espera na máquina que produz

- a pasta da série em `~/Desktop/vídeos/flovatar` (ou `SERIE_DIR`), com `motor/` = um clone de
  `meu-bot-video-flovatar` no ramo `main`, `roteiros-virais/` (a pasta de trabalho: `serie.json`, `REGRAS.md`,
  rascunhos, notas e pareceres) e `entregas/1-textos`;
- o motor dos Roteiros virais em `~/Desktop/meu-bot-roteiros-virais/roteiros-virais/motor` (ou `ROTEIROS_MOTOR`);
- o texto oficial dos capítulos na pasta que o `serie.json` chama de `referencia` (de terceiros: não vai para o git);
- Node 20+.

## O que ela não faz

Não narra (skill `pictory-mp3`) e não faz vídeo (skill `gerar-videos-flovatar`). A ordem da produção é texto, áudio,
vídeo, e a aprovação da pessoa vem depois de ouvir o áudio.
