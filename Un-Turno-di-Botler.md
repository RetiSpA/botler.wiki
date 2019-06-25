# Un Turno di Botler

Cos'è un turno? Un turno è semplicemente l'invio di un messaggio da parte dell'utente.
Il **Bot Framework v4** ha semplificato molto questo aspetto implementativo, fornendo metodi di alto livello, ad ogni arrivo di un messaggio il bot far partire il seguente metodo:

`public async Task OnTurnAsync(ITurnContext turnContext, CancellationToken cancellationToken)
 {
            await TurnController.TurnHandlerAsync(turnContext, cancellationToken);
 }
`