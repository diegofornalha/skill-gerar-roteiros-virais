# O pedido ao REVISOR de fidelidade: a versão em vigor está no motor

O modelo fica em `$R/REVISOR.md`, mas não o copie à mão. Monte o pedido já com os caminhos preenchidos:

    node "$R/pedido.mjs" "$T" NNN revisor

(`$R` é o motor dos Roteiros virais e `$T` é a pasta de trabalho dos roteiros na série, `<série>/roteiros-virais`.)

O revisor é sempre um ajudante novo, que não escreveu o roteiro e não recebe o relatório de quem escreveu. Ele grava
`$T/revisoes/NNN.md` com `VEREDITO:`, `BLOQUEANTES:` e `OBSERVAÇÕES:`. O parecer só vale para o texto que ele leu:
roteiro mudado depois do parecer pede revisão nova.
