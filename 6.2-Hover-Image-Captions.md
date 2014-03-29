Hover Image Captions  
CSS only (Hongkiat), jQuery Captall script, jQuery Mate-Hover script, jQuery Hoveralls script

Learned:
- Hoveralls working within Wordpress  
- Easing effects with jquery.easing.js  
- Debugging deprecated functions with jquery.migrate.js  
- Gebruik van jQuery.noConflict() en het omschrijven van aanroepende functies  

- The sequence of scripts is important and can be controlled with the dependency parameter ($deps) of wp_enqueue_script(). Use array('string')  
- Hoveralls gaf een bug doordat het script nog de .live() functie aanriep. Deze wordt niet meer gebruikt sinds jquery 1.7. Het laden van jquery.migrate.js zorgt voor het repareren en genereert een duidelijke melding in de browserconsole.  

### Wat is een 'hover rollover image caption'?  

### Welke stappen zijn doorlopen?
1. testpagina's op basis van HTML om te kijken of de scripts werken en om precies de code te strippen tot wat voor een effect nodig is.  
2. dan een implementatie in een Wordpress single site installatie met de bij de scripts geleverde jquery versie  
3. dan het omzetten naar het gebruik van de Wordpress jquery versie in noConflict modus. Hiervoor moeten de aanroepende functies aangepast worden.  

### Zelfbouw  
Uiteindelijk toch besloten om zelf een hover caption te bouwen om eht principe beter te begrijpen en om de minimale code te bepalen. Ook hierin hetzelfde pad in oplopende complexiteit gevolgd:  
1. alleen CSS 2. jquery 3. jquery.easing  
