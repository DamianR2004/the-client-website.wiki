# CSS Grid Layout # 

In deze opdracht moesten we oefenen met grid in css, aan het begin vond ik dit erg lastig aangezien ik het nog nooit heb gedaan. Gelukkig kon ik goed onderweg door de tips van de 2e-jaars en van docenten. Ik heb 2 verschillende layouts gebruikt namelijk: Grid-template-rows/columns en  grid-template-areas. Door middel van schetsen was het erg duidelijk te zien welke afmetingen ik moeste gebruiken. Hieronder heb ik 1 van mijn schetsten toegevoegd:

![IMG_4069](https://github.com/DamianR2004/the-client-website/assets/144007686/9fb5a46d-2731-4485-9649-84bdcd3f069c)

# HTML/CSS Conventies # 

In deze opdracht moesten we 5 conventies opzoeken die we later willen toepassen. Via de styleguide van google heb ik er 5 uitgekozen namelijk:

1

Dit is het gebruiken van kleine letters binnen de HTML, af en toe gebruik ik hoofdletters in mijn HTML-code en dat vooral als ik classes een naam geef. Vanaf nu ga ik deze aanpassen en ook niet meer gebruiken. Binnen de samenwerking is dit helemaal handig want als verschillende classes een naam krijgen met/zonder hoofdletter kan dat problemen opleveren met het stijlen.

2

Dit gaat om het gebruiken van comments tijdens het schrijven van de code, ik gebruik dit nu nog niet. Het is wel handig om dat vanaf nu te gebruiken zo weet ik precies wat alles doet. Daarnaast is het ook wat overzichtelijker mocht ik nog wat aanpassen. Qua samenwerking is dit ook fijn om te gebruiken. Zo kan je nog schrijven wat er veranderd moet worden en is het dus overzichtelijker. 

3

Deze regel gaat over het kleiner maken van verschillende selecteren binnen CSS. Nu gebruik ik nog te veel regels om alles overzichtelijk te hebben maar ik kan ook dezelfde functies laten werken door spaties te gebruiken. Dit zorgt er binnen de samenwerking voor dat alles wat kleiner is en zo makkelijker te vinden. 

4 

Een ander probleem is dat ik te weinig spaties gebruik binnen mijn CSS. Zo schrijf ik bijvoorbeeld 

h3 {
  font-size:sans-serif;
}


terwijl 99% van de developers een spatie zou gebruiken, dus is het handig dat ik dat ook ga doen. Dan kan je namelijk betere afspraken maken.

5 

Ten slotte moet ik meer gebruik maken van de W3C validator. Nu doe ik dat ook al maar wel te weinig. Ook is het gebruik maken van deze validator erg handig aangezien ik dan snel alle fouten en suggesties binnen mijn code kan zien, en deze zo nodig kan aanpassen. Binnen de samenwerking is dit ook erg handig om te gebruiken aangezien je dan afspraken kan maken wie wat gaat aanpassen/verbeteren. 


# CSS Challenge FLEX # 

In deze CSS challenge hebben we geleerd om flex te gebruiken, voorheen kon ik dit niet. Door middel van flex heb ik het voor elkaar gekregen om mijn avatars naast elkaar te zetten i.p.v. boven elkaar. Hieronder heb ik dat stukje code neergezet: 


```css
.avatars{
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 1em;    
   
}
```