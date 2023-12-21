# Toegepast:
* Feedback, Feedforward
* Wireflow
* Usertesting
* UI events
* Forms
* Nesting
* Custom properties
* Labels
* ClassList, QuerySelector, function()
* CSS states

# Gelukt:
* Feedback, Feedforward
> Deze principes heb ik uitlegt op mijn microinteractie: [link](https://github.com/Anna-Kyra/fix-the-flow-interactive-website/wiki/3.-Bouwen#user-interface)

* Wireflow
> Heb een wireflow gemaakt voor mijn micro interactie van de vragenlijst pagina: [link](https://github.com/Anna-Kyra/fix-the-flow-interactive-website/wiki/2.-Ontwerpen#wireflow)

* Usertesting
> De microinteractie is twee keer getest en voor de tweede keer met een scenario die twee eerste en één tweede jaars: [link](https://github.com/Anna-Kyra/fix-the-flow-interactive-website/wiki/5.-Testen)

* UI events
> Heb de deeltaak gemaakt met mouse events waar ik 10 knoppen een interactie heb gegeven: [link](https://anna-kyra.github.io/fix-the-flow-ui-events/)

**Voorbeeld knop 1:**
```JS
// BACKGROUND COLOR VERANDEREN VAN BODY - CLICK
let frontend = document.querySelector('a:nth-of-type(1)')
let body = document.querySelector('body')

frontend.addEventListener('click', bgcolor)

function bgcolor() {
  body.classList.toggle("green");
  console.log("green")

  if(this.innerHTML === "Frontend") {
    this.innerHTML = "Groen"; // als er Frontend staat veranderd de innerHTML in Groen
    console.log("groen_schrijf")
  } else {
    this.innerHTML = "Frontend"; // als er geen Frontend staat veranderd de innerHTML in Groen
    console.log("frontend_schrijf")
  }
}
```
[Permalink](https://github.com/Anna-Kyra/fix-the-flow-ui-events/blob/e6b0c09bedf90baa4965075406a205dd0287e4d9/assets/script/main.js#L11C1-L28C2)

* Forms
> Heb een begin van een form gemaakt voor de eerste vraag van voor de vragenlijst van de opleiding. Dit kan nog meer uitgebreid worden: [permalink](https://github.com/Anna-Kyra/fix-the-flow-interactive-website/blob/6fd4eb30ebcf9ba929e2b4dbcbe3ff7c0d480f34/vragenlijst.html#L25-L117)

* Nesting
> Heb nu voor al mijn css nesting gebruikt. Ik vind dit erg handig voor het overzicht: voorbeeld [permalink ](https://github.com/Anna-Kyra/fix-the-flow-interactive-website/blob/6fd4eb30ebcf9ba929e2b4dbcbe3ff7c0d480f34/styles/vragenlijst.css#L37C1-L85C27)

* Custom properties
> Heb de custom properties die we voor de styleguide hebben gemaakt toegepast op mijn eigen site: [permalink](https://github.com/Anna-Kyra/fix-the-flow-interactive-website/blob/6fd4eb30ebcf9ba929e2b4dbcbe3ff7c0d480f34/styles/style.css#L43-L74)

* Labels
> heb labels gebruikt voor de micro interactie/vragenlijst van de website: [permalink](https://github.com/Anna-Kyra/fix-the-flow-interactive-website/blob/6fd4eb30ebcf9ba929e2b4dbcbe3ff7c0d480f34/vragenlijst.html#L25-L117)

```HTML
<label>
  <input type="checkbox">
  <!-- Goal-01 -->
  <img src="styles/assets/images/SDG Icons 2019_WEB/E-WEB-Goal-01.png" alt="bedrijf">
</label>
```

* ClassList, QuerySelector, function()
> Deze principes zijn toegepast op de UI event deeltaak: [link](https://anna-kyra.github.io/fix-the-flow-ui-events/)
```JS
// BACKGROUND COLOR VERANDEREN VAN BODY - CLICK
let frontend = document.querySelector('a:nth-of-type(1)')
let body = document.querySelector('body')

frontend.addEventListener('click', bgcolor)

function bgcolor() {
  body.classList.toggle("green");
  console.log("green")

  if(this.innerHTML === "Frontend") {
    this.innerHTML = "Groen"; // als er Frontend staat veranderd de innerHTML in Groen
    console.log("groen_schrijf")
  } else {
    this.innerHTML = "Frontend"; // als er geen Frontend staat veranderd de innerHTML in Groen
    console.log("frontend_schrijf")
  }
}
```

> Deze principes zijn ook toegepast bij de micro interactie: [permalink](https://github.com/Anna-Kyra/fix-the-flow-interactive-website/blob/6fd4eb30ebcf9ba929e2b4dbcbe3ff7c0d480f34/scripts/script.js#L1-L43)
```JS
let cijfer = document.querySelector('output')
let goal = document.querySelectorAll("input[type='checkbox']")


let bereken = function() {
    let totaal = 0;


    let geselecteerdeGoals = document.querySelectorAll('input[type="checkbox"]:checked');
    let nietGoals = document.querySelectorAll('input[type="checkbox"]:not(:checked)');


    geselecteerdeGoals.forEach(function(item) {
        totaal = totaal += 1;
    });


    cijfer.innerHTML = totaal;
}




goal.forEach(function(){
    this.addEventListener('click', function(){
        bereken();


        let geselecteerdeGoals = document.querySelectorAll('input[type="checkbox"]:checked');
        let nietGoals = document.querySelectorAll('input[type="checkbox"]:not(:checked)');


        let max = 5;


        if(geselecteerdeGoals.length >= max) {
            nietGoals.forEach(function(otherCheckbox){
                if(!otherCheckbox.checked){
                    otherCheckbox.disabled = true;
                    otherCheckbox.required = false;
                }
            });
            console.log(nietGoals.length + "<")
        } else {
            nietGoals.forEach(function(otherCheckbox){
                    otherCheckbox.disabled = false;
                    otherCheckbox.required = true;
            });
            console.log(nietGoals.length + ">")
        }
    });
});
```

* CSS states
> CSS states zijn toegepast bij de buttons een de multiplechoice vragen van de micro interactie

```CSS
    &:hover {
        filter: var(--btn-hover);
    }

    &:active{
        filter: var(--btn-active);
    }

    &:disabled {
        cursor: not-allowed;
        opacity: 50%;
    }

    &:disabled:hover {
        filter: none;
    }

```
[permalink](https://github.com/Anna-Kyra/fix-the-flow-interactive-website/blob/6fd4eb30ebcf9ba929e2b4dbcbe3ff7c0d480f34/styles/style.css#L143C1-L215)

```CSS
            & img {
                max-width: 7em;
                border-radius: var(--sec-radius);

                &:hover {
                    filter: var(--btn-hover);
                }

                &:active {
                    filter: var(--btn-active);
                }


            }
```
[Permalink](https://github.com/Anna-Kyra/fix-the-flow-interactive-website/blob/6fd4eb30ebcf9ba929e2b4dbcbe3ff7c0d480f34/styles/vragenlijst.css#L93-L106)

# Niet gelukt:
* Progressive disclosure
> Heb nog geen progressive disclosure toegepast in de website.

# Voor de volgende keer:
* Progressive disclosure
* From
> Wil deze nog meer uitbreiden