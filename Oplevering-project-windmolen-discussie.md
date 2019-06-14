Bij de oplevering van het project op 14-06-2019 zijn de volgende producten opgeleverd.

# Sentimentanalyse
Om het lectoraat datascience meer inzicht te geven in de meningen rondom windmolens hebben we er voor gekozen om sentiment analyse uit te voeren. Dit hebben we gedaan aan de hand van een gevonden package die een lexicon bevat met Nederlandse sentimentwoorden. Aan elk sentimentwoord is een polariteit en subjectiviteitscore gekoppeld. Er wordt gekeken naar welke sentimentwoorden er voorkomen in de content van de berichten. Aan de hand van deze woorden en bijbehorende scores wordt er een polariteit en subjectiviteitscore berekend. Dit is om de huidige dataset toegepast en bij elk andere dataset ook kunnen worden toegepast. 

# Clusteren met polariteit en subjectiviteitscores 
Nadat de subjectiviteit en polariteit scores aan de dataset is toegevoegd, is er aan de hand van deze scores geclusterd. Dit om te bepalen of er groepen zijn met een bepaalde polariteit en subjectiviteit. De volgende stap is om iets met topic detectie te doen. De eerste stap is om de onderwerpen aan de hand van de data te bepalen. Vervolgens moet achterhaald worden wat hier achter speelde. oftewel, bepalen of de mensen voor objectief of subjectief schreven over een bepaald onderwerp en of de mensen over het algemeen positief, negatief of neutraal waren over dat onderwerp.
 
# Polariteit voorspelling
Nadat de polariteitscores waren bepaald aan de hand van het sentimentwoorden lexicon zijn er doormiddel van het lasso model voorspellingen gemaakt over de polariteit van nog niet bekende polariteiten. 
Om een zo hoog mogelijke zekerheidsscore terug te krijgen uit het model is geprobeerd met alle mogelijke features het polariteit target te voorspellen. Helaas is ondervonden dat uit alle mogelijke feature combinaties een maximale zekerheidsscore van 10% terug kwam. Ook bij de voorspellingen voor weekdagen was deze lage zekerheid duidelijk terug te zien. De voorspellingen liggen hierdoor maar net boven de nul lijn (het middelpunt).
 
# Clusteren door middel van woorden
Na het onderzoek vonden we K-means een zeer geschikt model. Voor ons script werkte we ook met TFIDF om de woorden in onze dataset te wegen. Daarna werden de woorden in clusters ingedeeld op basis van hoe belangrijk een woord is voor een bepaald cluster. Vervolgens kijken we hoe belangrijk de woorden ‘energie’ en ‘windmolens’ voor de clusters zijn en wat beide woorden met elkaar gemeen hebben. 

De gegenereerde clusters kunnen een resultaat geven wat je misschien niet zou verwachten. Je zou dit resultaat kunnen onderzoeken en hier conclusies uit trekken, wat K-means erg nuttig maakt.


# Conclusie
Uiteindelijk hebben we drie modellen en een sentimentanalyse opgeleverd. Onze modellen zijn gebaseerd op een kleine dataset. Daarom zeggen ze nog niet zo veel. Wanneer de organisatie de modellen toepassen op een grotere dataset, verwachten wij dat ze betere inzichten geven. Het onderzoek en de uitvoering van de sentimentanalyse kan erg handig zijn in andere projecten. De lexicon (package) gebruiken kan snel goede inzichten geven wanneer je Nederlandse tekst wilt analyseren.

Ook willen wij nog even benadrukken dat social media eerder gebruikt wordt om negativiteit te uiten dan positiviteit. Wij denken dat het belangrijk is om hier rekening mee te houden omdat dit anders een verkeerd beeld kan weergeven.

De volgende stappen kort samengevat zijn:
-	Dataset vergroten met meer berichten van meer bronnen voor een realistischer beeld te schetsen.
-	K-means met scores koppelen aan onderwerpen (zie hierboven)
-	Lasso niet gebruiken voor voorspellingen betreft positiviteit en negativiteit (zie hierboven)
-	K-means met woorden proberen weer te geven met word cloud (zie boven)
-       Bij de K-means met woorden ervoor zorgen ieder cluster een aparte bron bevat.
