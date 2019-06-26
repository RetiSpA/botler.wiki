# Aggiungere una Hero Card

Aggiungere una Hero Card è molto semplice, va creata la seguente classe, prendiamo un esempio di una classe già presente in Botler:

```c#
    public class SendMenuDipendentiCard : SendHeroCard
    {
        public override Attachment CreateAttachement()
        {
            var heroCard = new HeroCard()
            {
                Title = "Botler - Area Riservata -",
                Subtitle = "Menu riservato ai dipedenti di Reti S.p.A, ecco le principali azioni:",
                Buttons = new List<CardAction> {

                    new CardAction(ActionTypes.PostBack, "Parcheggio Aziendale", value: CommandParking),
                    new CardAction(ActionTypes.PostBack, "QnA e F.A.Q Aziendale", value: CommandQnA),
                    new CardAction(ActionTypes.PostBack, "Outlook - Mail e Calendar - ", value: CommandOutlook),
                    new CardAction(ActionTypes.PostBack, "Ticket Supporto", value: Supporto),
                },

            };

            return heroCard.ToAttachment();
        }
    }
```

Quindi basterà implementare solo il metodo _abstract_ nella classe _SendHeroCard_ con le _CardAction_ che vogliamo inserire.

E Aggiungere come abbiamo già visto con altre classi, il controllo nella relativa classe _Factory_ 

```c#
    public class SendAttachmentFactory
    {
        public static ISendAttachment FactoryMethod(string menu)
        {
            ...

            if (menu.Equals(MenuDipedenti))
            {
                return new SendMenuDipendentiCard();
            }
           
            ...
        }
}

```

Dove _MenuDipedenti_ è una stringa che rappresenta la relativa _HeroCard_