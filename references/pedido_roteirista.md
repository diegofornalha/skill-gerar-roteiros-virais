# O pedido ao ROTEIRISTA: a versão em vigor está no motor

O modelo fica em `$R/ROTEIRISTA.md`, mas não o copie à mão. Monte o pedido já com os caminhos preenchidos:

    node "$R/pedido.mjs" "$T" NNN roteirista [--livro <livro> --cap <capítulo> --colecao <pasta>]

(`$R` é o motor dos Roteiros virais e `$T` é a pasta de trabalho dos roteiros na série, `<série>/roteiros-virais`.
As três opções só fazem falta para roteiro que ainda não existe.)

A saída inteira é o pedido do ajudante. No chat do app, ponha antes dela o parágrafo "Onde" do `SKILL.md`.
