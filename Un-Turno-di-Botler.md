# Un Turno di Botler

Cos'è un turno? Un turno è semplicemente l'invio di un messaggio da parte dell'utente.
Il **Bot Framework v4** ha semplificato molto questo aspetto implementativo, fornendo metodi di alto livello, ad ogni arrivo di un messaggio il bot far partire il seguente metodo:

``` c#
public async Task OnTurnAsync(ITurnContext turnContext, CancellationToken cancellationToken)
 {
      await TurnController.TurnHandlerAsync(turnContext, cancellationToken);
 }
```

Il TurnController si occupa di gestire tutte le possibili _ActivityTypes_ di un messaggio, vediamo ora l'_entry point_ di questa classe:

```c#
      public async Task TurnHandlerAsync(ITurnContext turn, CancellationToken cancellationToken = default(CancellationToken))
        {
            currentTurn = turn;
            currentActivity = turn.Activity;

            switch (currentActivity.Type)
            {
                case ActivityTypes.Message:
                    await StartMessageActivityAsync(cancellationToken: cancellationToken);
                    break;
                case ActivityTypes.ConversationUpdate:
                    await StartConversationUpdateActivityAsync(cancellationToken: cancellationToken);
                    break;
                case ActivityTypes.Event:
                    await StartEventActivityAsync(cancellationToken: cancellationToken);
                    break;
            }
         }

```

* Un _ActivityTypes.Message_ è un generico messaggio ricevuto dall'utente
* Un _ActivityTypes.ConversationUpdate_ avviene all'inizio di una converazione o al suo restart, e qui che il bot manderà il suo messaggio di benvenuto
* Un _ActivityTypes.Event_ sono tipologie presenti molto nella chat tipo Teams