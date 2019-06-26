# Interfaccia IScenario
Questa interfaccia rappresenta con le sue proprietà uno scenario di conversazione, uno scenario è un insieme di dialoghi, anche con fini diversi, ma che fanno parte dello stesso argomento, come lo scenario che riguarda Outlook avrà vari dialoghi tra cui '_LeggiMail_' o '_VisualizzaAppuntamento_'.

## Classi astratte che estendono IScenario
Esistono due classi astratte che estodono l'interfaccia IScenario: 
* DescritpionScenario : il quale rappresenta uno stato in cui l'utente vuole svolgere un attività, ma non ha abbastanza informazioni per concluderla ( crea un ticket e.g ), per cui il bot in questo stato controllerà se sono state raggiunte le entità necessario per l'azione (un azione è un Intent in LUIS, nel bot viene mappata con una classe model _Intent_ che rappresenterà tutte le caratteristiche) in caso il bot avrò raccolto le entità necessarie per continuare, cambierà stato.

* ExecutionScenario : Stato in cui vengono eseguite le azioni, e quindi i dialoghi, con le entità raccolte, eventualmente precedentemente dallo scenario DescriptionScenario.

### Casi in cui uno stato può cambiare
1. _ExecutionScenario_ -> DescriptionScenario:
 Nel turno viene riconosciuto un TopIntent con Score > 0.75 , ma non ci sono tutte le entità necessarie.

Prendiamo un frammento di codice preso nel metodo nella classe
```c#
public static class ScenarioRecognizer
{
   private static IScenario GetScenarioFromLuis(LuisServiceResult luisServiceResult, BotlerAccessors accessors, 
     ITurnContext turn)
}
```

```c#
// Se è stato riconosciuto un (topIntent.Equals(RichiestaSupportoIntent) && (score >= 0.75))
if (isASupportIntent(luisServiceResult))
{
   // Controlla se il turno e quindi il messaggio contiene le entità necessarie per continuare
   // Crea e ritorna lo scenario Description relativo al supporto 
    if (intent.EntitiesCollected.Count < intent.EntityLowerBound)
    {
         return ScenarioFactory.FactoryMethod(accessors, turn, SupportoDescription, intent);
    }
    // Altrimenti ritorna lo scenario Execution relativo
    else
    {
         return ScenarioFactory.FactoryMethod(accessors, turn, Supporto, intent);
    }
}
```