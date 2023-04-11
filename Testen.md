## Testen op oude apparaten

Tijdens de code/design review in de 2e week hebben we ons product getest op verschillende oudere apparaten om te weten of deze nog steeds werken zoals verwacht. Ik heb hier persoonlijk getest op een ipod touch wat heel veel moeite kosten voor zo'n simpele opgave. Maar na dit opgezet te hebben en de pagina te laden, realiseerde ik me dat de pagina bijna niet geladen werd. Dit kwam omdat mijn hoofdelement bestaat uit JS en dit niet ondersteund wordt. Omdat de lijst hier aan vast zat werd deze niet geladen omdat het element niet bestond. Dit zorgde voor de volgende resultaten:

Safari 6.0 getest op ipod touch (1e generatie).

![20230331_104837](https://user-images.githubusercontent.com/45001009/229087682-e12dfc9a-cc9f-42c6-ae6a-1f93bf9fe747.jpg)
![20230331_104848](https://user-images.githubusercontent.com/45001009/229087689-eefc0c0c-15ac-45c5-b191-aa23b2d3ce84.jpg)


## Testen op verschillende browsers.

Om mijn implementatie op verschillende browsers te verkennen heb ik meerdere verschillende browsers getest. Helaas werkte mijn website overal hetzelfde en kon ik geen goede data krijgen uit deze test. De volgende browsers heb ik getest:

Chrome Versie 111.0.5563.147 getest

Firefox Versie 111.0.1 getest

Microsoft Edge Version 111.0.1661.54 getest

## Screenshot van webpagina zonder JS
Om een situatie te simuleren zoals de 1e generatie Ipod na mijn stijl veranderingen, heb ik Javascript uitgezet in mijn browser om te kijken wat er weergeven zou worden. Na mijn nieuwe implementatie van de lijst blijft deze staan en word alleen de kaart niet geladen zoals verwacht.

![image](https://user-images.githubusercontent.com/45001009/230802398-64b83ba0-c44c-4a94-8bfb-5e80c70e92f9.png)
