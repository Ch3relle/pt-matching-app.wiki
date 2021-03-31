# Hoisting

De term 'hoisting' vertaalt in het Nederlands naar het omhoog hijsen van iets. Tijdens het programeren gaat het om het omhoog hijsen van bepaalde code, specifieke declarations (var, let & const) en functions. Wanneer je in een browser een pagina start dan worden declarations en functions als eerst ingeladen. De manier waarop je code schrijft kan bepalen hoe snel een pagina wordt geladen. Hoisting kan ervoor zorgen dat het laden van een pagina langzamer gaat.

Door dit te doen:

- Een declaration met een value
- Een declaration zonder meteen een value
- Een named function
- Een anounymous fuction
- Een function met een declaration er in 

Om dit te voorkomen is het besten om een declaration een function aan te wijzen. Anounymous function specifiek.

Normaal gesproken worden declerations en functions gehoist, ongeacht de positie. Maar door een declaration een function aan te wijzen wordt dat nu voorkomen; de pagina kan nu sneller laden.