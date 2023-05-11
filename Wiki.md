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

## Eerste performancetest van oude code
https://pagespeed.web.dev/analysis/https-real-puce-wasp-slip-cyclic-app/yygohwm729?form_factor=desktop
![image](https://user-images.githubusercontent.com/112855849/233590501-2a660429-f9cc-4068-a859-d268fb39d619.png)


