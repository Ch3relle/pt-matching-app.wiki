# Hoisting

De term 'hoisting' vertaalt in het Nederlands naar het omhoog hijsen van iets. Tijdens het programmeren gaat het om het omhoog hijsen van bepaalde code, specifieke declarations (var, let & const) en functions. Wanneer je in een browser een pagina start dan worden declarations en functions als eerst ingeladen. De manier waarop je code schrijft kan bepalen hoe snel een pagina wordt geladen. Hoisting kan ervoor zorgen dat het laden van een pagina langzamer gaat en dit kan op verschillende manieren:

- Een declaration met een value

```javascript  
const dier = kat;
```

- Een declaration zonder meteen een value

```javascript  
const dier = ;
```

- Een named function

```javascript  
function kat() {

}
```

- Een anounymous function

```javascript  
function() {
 const dier;
}
```

- Een function met een declaration er in

```javascript  
function() {
 const dier;
}
``` 

Om dit te voorkomen is het besten om een declaration een function aan te wijzen. Anounymous function specifiek.

```javascript  
const dier = function() {
 const dier = kat;
 return kat;
}
``` 

Normaal gesproken worden declerations en functions gehoist, ongeacht de positie. Maar door een declaration een function aan te wijzen wordt dat nu voorkomen; er wordt geen plek vrijgehouden voor de declaration, de pagina kan hierdoor nu sneller laden.


***


### Bronnen:

18: Hoisting in JavaScript Explained | What is Hoisting in JavaScript | JavaScript Tutorial - YouTube: [https://www.youtube.com/watch?v=ppMlvGMT2qE](https://www.youtube.com/watch?v=ppMlvGMT2qE)

Hoisting in JavaScript 🔥(variables & functions) | Namaste JavaScript Ep. 3 - YouTube: [https://m.youtube.com/watch?v=Fnlnw8uY6jo](https://m.youtube.com/watch?v=Fnlnw8uY6jo)


