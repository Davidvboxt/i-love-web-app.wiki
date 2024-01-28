## Skeletons
Om de website minder saai te maken heb ik gebruik gemaakt van skeletons. Dit zorgt er namelijk voor dat de bezoeker ziet dat er meer content gaat komen waardoor het geen saai gevoel geeft. Dit bouw ik doormiddel van een array. Hierin geef ik een lenght in mee die bepaalt hoeveel skeletons gegenereerd wordt.

``` js
// Generate 10 events with skeleton content
const events = Array.from({ length: 8 }, (_, index) => ({
  id: index,
  title: `Event ${index + 1}`,
}));
```