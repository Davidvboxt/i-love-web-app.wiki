## Skeletons
Om de website minder saai te maken heb ik gebruik gemaakt van skeletons. Dit zorgt er namelijk voor dat de bezoeker ziet dat er meer content gaat komen waardoor het geen saai gevoel geeft. Dit bouw ik doormiddel van een array. Hierin geef ik een lenght in mee die bepaalt hoeveel skeletons gegenereerd wordt.

``` js
// Generate 10 events with skeleton content
const events = Array.from({ length: 8 }, (_, index) => ({
  id: index,
  title: `Event ${index + 1}`,
}));
```
## graphql
Om data uit mijn cms te halen moet ik in mijn file graphql aanroepen. Hierin roep ik alle data namen aan die ik heb aangemaakt in de cms contentfull.

``` js
export const query = graphql`
query MyQuery {
  contentfulPost {
    titel
    image {
      url
    }
    text {
      raw
    }
    date
  }
}
`
```

Om de cms contentfull te koppelen met mijn framework moet ik gebruik maken met api keys. Dit zorgt namelijk voor de connectie. Om dit te doen moet ik een plugin toevoegen. Hoe dit moet staat allemaal uitgelegd in de gatsby documentatie gelukkig. 

``` js       
resolve: `gatsby-source-contentful`,
      options: {
        spaceId: process.env.CONTENTFUL_SPACE_ID,
        accessToken: process.env.CONTENTFUL_ACCESS_TOKEN,
      },
```

De keys moet ik vervolgens beschermen. Want ik zou niet willen dat mensen toegang krijgen in mijn cms. Door dit te beschermen moet ik een aparte .env bestand maken. Hierin roep ik vervolgens de keys. 
