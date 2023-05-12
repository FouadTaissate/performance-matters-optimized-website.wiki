# Teamcanvas
https://miro.com/app/board/uXjVMSKpxZ8=/?share_link_id=902584038602

# Nieuwe afspraken styleguide
Als je veel images op dezelfde pagina in wil laden, gebruik je loading: lazy.

``` ejs
 <img src="<%= method.template?.url %>" loading="lazy"/>

```

In de API kan je verschillende formaten van dezelfde image vinden, voor een betere performance gebruiken we .webp-bestanden.

# Samenwerken met projectboard
<img width="1127" alt="image" src="https://github.com/FouadTaissate/performance-matters-optimized-website/assets/112860051/1685830f-37e6-415b-9ef6-d9634c7c34c7">


# Analyseren
![image](https://user-images.githubusercontent.com/112855849/233938010-740bdb53-2851-447d-a752-3a372ac15305.png)

# Ontwerpen
![IMG_9962](https://user-images.githubusercontent.com/112855849/233948391-6f6232d8-1c14-4e04-95e2-0236923edd58.jpg)


# Bouwen
```css
<img src="<%= method.template?.url %>" loading="lazy" onerror="this.src='assets/logo.svg';" class="image-template" alt="foto van <%= method.title %>" />
```

## Performance verbeteren
We hebben images lazy in laten laden.
We hebben images als webp in laten laden.

# Integreren
# Testen
![image](https://github.com/FouadTaissate/performance-matters-optimized-website/assets/112855849/cee34926-fd58-4161-afad-8b100afce924)

feedback van Charley

<img width="670" alt="image" src="https://github.com/FouadTaissate/performance-matters-optimized-website/assets/112860051/7a12bec9-4e9f-4ec7-90b9-c8c29ef49d05">

## Eerste performancetest van oude code
https://pagespeed.web.dev/analysis/https-real-puce-wasp-slip-cyclic-app/yygohwm729?form_factor=desktop
![image](https://user-images.githubusercontent.com/112855849/233590501-2a660429-f9cc-4068-a859-d268fb39d619.png)

## Laatste performancetest van oude code
### Desktop
![image](https://github.com/FouadTaissate/performance-matters-optimized-website/assets/112855849/415c35b5-56e0-4967-b597-33ad4cdcbe8c)
### Mobiel
![image](https://github.com/FouadTaissate/performance-matters-optimized-website/assets/112855849/b786144c-5996-42db-9c62-1ae907a61072)

# Retrospect

<img width="852" alt="image" src="https://github.com/FouadTaissate/performance-matters-optimized-website/assets/112860051/dfa2cdac-905a-4937-8596-a7dfe166470f">

![IMG_0024](https://github.com/FouadTaissate/performance-matters-optimized-website/assets/112860051/834cee93-8db0-4826-b5e1-f76552f3b87e)


We hebben goed gecommuniceerd, als we niet kwamen of de les misten hebben we dat tegen elkaar gezegd. We hebben issues gemaakt en vervolgens vrijwel allemaal opgelost. Dit is de eerste keer dat we samen met project board werkten en het ging erg goed.

## tips tops voor Ivar:

tips: 1. Misschien volgende keer niet op vakantie gaan in het midden van een sprint
2. Voortaan vertellen als je nodemon gebruikt zodat je errors kan gaan voorkomen als je gaat samenwerken

tops: 1. Je bent actief aanwezig op school
2. Je kan goed communiceren met andere teamleden

## Tips en tops voor Fouad

Tip 1: Meer praten tijdens onze presentatie.

Tip 2: Meer issues aanmaken.

Top 1: Je hebt je goed aan de styleguide gehouden.

Top 2: Je hebt me de waterfall functie van chrome laten zien.

## Welke performance technieken hebben jullie toegepast?
Lazy loading op de homepage. Images inladen als webp. Pagespeed insights gebruikt. SVG in plaats van echte foto's. Tenslotte natuurlijk Dont Repeat Yourself.

## Hoe heeft de planning uitgepakt? Hebben jullie realistische doelen gesteld?
We begonnen de sprint met het maken van een project board. Tijdens de afgelopen weken hebben we ons er goed aan gehouden en ook nog nieuwe issues gemaakt. Achteraf is het enige wat we niet helemaal af hebben gekregen is het toepassen van de huisstijl; hier hebben we dan ook feedback van Charley op gekregen.

### Wishlist
* Huisstijl meer toepassen
* Websites van klasgenoten samenbrengen