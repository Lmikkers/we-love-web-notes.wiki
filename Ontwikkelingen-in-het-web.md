Om goed op de hoogte te zijn van de nieuwste ontwikkelingen in het web/ frontend Developer gebied, ben ik gaan kijken hoe ik het best op de hoogte kan blijven, want nieuwe ontwikkelingen kunnen best snel gaan in dit gebied. Ik heb gegoogled hoe ik dit het beste kan doen, blogs volgen, artikelen lezen en online cursussen volgen. 

## Blogs volgen
> CSS
Ik heb me ingeschreven op CSS-Weekly, hierdoor krijg ik elke week artikels, tutorials, experiments, and tools. Ik hoop dat dit gaat helpen met het op de hoogte te houden van css. Ik kijk ook af en toe op CSS-tricks. Ik gebruik namelijk veel `CSS` met mij projecten.

## Artikelen
### JS ul li slider
Voor ons project squadpage, wilde we een horizontale slider maken met buttons. Zelf had ik al wel een horizontale slider kunnen maken met `<ul>` `<li>` en dan een `overflow-x: scroll` te geven. 
Maar hoe het werkte met de buttons wist ik nog niet dus heb ik dit artikel gelezen: https://www.testkarts.com/blog/horizontal-card-scroll-with-arrow. 

Door het artikel te lezen is het me gelukt om een werkende slider met buttons te maken, zie code hieronder:

``` js

console.log("Dit is de client");

const slider = document.querySelector(".slider")
const prevBtn = document.querySelector(".prevBtn");
const nextBtn = document.querySelector(".nextBtn");

prevBtn.addEventListener('click', slideLeft);

function slideLeft() {
    console.log("klikt op previous button (left)")

    slider.scrollBy({
        left: -500, // scroll distance
        behavior: 'smooth'
    });
}   


nextBtn.addEventListener('click', slideRight);

function slideRight() {
    console.log("klikt op next button (right)")

    slider.scrollBy({
        left: 500, // scroll distance
        behavior: 'smooth'
    });
}  

```



