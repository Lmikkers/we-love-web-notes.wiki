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

> HTML

``` html

<div class="containerPersons">

  <div class="controls">
    <!-- Button voor de slider naar links -->
    <button class="prevBtn">
      <!-- svg gebruikt, hierdoor kan de color aangepast worden -->
      <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="currentColor" class="bi bi-chevron-left" viewBox="0 0 16 16">
        <path fill-rule="evenodd" d="M11.354 1.646a.5.5 0 0 1 0 .708L5.707 8l5.647 5.646a.5.5 0 0 1-.708.708l-6-6a.5.5 0 0 1 0-.708l6-6a.5.5 0 0 1 .708 0"/>
      </svg>
    </button>

    <!-- Button voor de slider naar rechts -->
    <button class="nextBtn">
      <!-- svg gebruikt, hierdoor kan de color aangepast worden -->
      <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="currentColor" class="bi bi-chevron-right" viewBox="0 0 16 16">
        <path fill-rule="evenodd" d="M4.646 1.646a.5.5 0 0 1 .708 0l6 6a.5.5 0 0 1 0 .708l-6 6a.5.5 0 0 1-.708-.708L10.293 8 4.646 2.354a.5.5 0 0 1 0-.708"/>
      </svg>
    </button>
  </div>

  <ul class="card-list slider">
    <% persons.forEach(person => { %>
      <div>
        <!-- Maak de kaart een link-->
        <a href="/person/<%=person.id %>">
          <li class="card-item">
            <div class="img-box">
              
              <!-- Laat person avatar zien en als de member geen avatar heeft laat de asset zien -->
              <img src="<%= person.avatar.includes('https') ? person.avatar : '/assets/person.png' %>" height="200px">
            </div>
            <hr>
            
            <!--Laat de member naam en achternaam zien-->
            <h2><%= person.name + " " + person.prefix + " " + person.surname %></h2>
              
            <!--Laat de member nickname zien als er geen nickname is komt de tekst-->
            <p>Nickname: <%= person.nickname != "" ? person.nickname : 'Ik heb geen...' %></p>
                
            <!--Laat een button naar github zien-->
            <div class="button-row">
                <a class="button" href="<%= person.github_handle.includes('github') ? person.github_handle : 'https://github.com/' + person.github_handle %>"><i class="fa-brands fa-github"></i> Github</a>
            </div>
          </li>
        </a>
      </div>
    <% }) %>
  </ul>

</div>


```


***

### CSS SVG
Ik wilde voor mijn project gebruik maken van een `svg` die ik kan aanpassen met `css`. Ik wist alleen niet hoe ik dit moest doen, dus ben ik gaan Googelen en kwam uit op dit artikel: https://css-tricks.com/using-svg/#:~:text=We%20can%20use%20SVG%20in,it%20will%20be%20added%20automagically.

Door dit artikel weet ik nu hoe ik een `svg` kan gebruiken en hem kan stylen met `css`, door hem als `<svg>` erin te zetten en van Illustrator de code te pakken bijvoorbeeld.

