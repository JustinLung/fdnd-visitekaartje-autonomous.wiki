Eerst heb ik een Github Repository gemaakt en hierbij verder gegaan.

Eerst heb ik een HTML bestand gemaakt. Voordat ik op de opleiding FDND zat, heb ik niet gedacht aan de symmantiek van de code.

```
        <section id="card">
            <section id="card-front">
                <div class="circle">
                    <div class="inner-circle">
                        <h1>JUSTIN</h1>
                    </div>
                </div>
                <p class="top-left">Front-end Dev</p>
                <p class="top-right">Gamer</p>
                <p class="bottom-left">Weightlifting</p>
                <p class="bottom-right">Socialising</p>
            </section>
            <section id="card-back">
                <div class="container-text">
                    <ul>
                        <li><a href="http://justinlung.nl/" target="_blank">justinlung.nl <i
                                    class="fal fa-globe"></i></a></li>
                        <li><a href="https://www.linkedin.com/in/justin-lung-1a0753127/" target="_blank">LinkedIn <i class="fab fa-linkedin-in"></i></a>
                        </li>
                        <li><a href="https://github.com/JustinLung" target="_blank">Github <i class="fab fa-github"></i></a></li>
                        <li><a href="tel:0646021197" target="_blank">+31 6 46 02 11 97 <i
                                    class="far fa-phone"></i></a></li>
                    </ul>
                </div>
                <div class="container-image">
                    <div class="circle"></div>
                    <h2>Justin <span>Lung</span></h2>
                </div>
            </section>
        </section>
```

Ook heb ik wat CSS code geschreven voor dit project. Dit is de CSS code van de voorkant van het kaartje.

```
#card-front {
    position: relative;
    display: flex;
    justify-content: center;
    align-items: center;

    backface-visibility: hidden;

    height: 100%;
    width: 100%;

    pointer-events: none;
}

#card-front .circle {
    height: 220px;
    width: 220px;
    background-color: #bbb;
    border-radius: 50%;

    display: flex;
    justify-content: center;
    align-items: center;
}

.inner-circle {
    position: absolute;
    height: 180px;
    width: 180px;
    background-color: #353535;
    border-radius: 50%;

    display: flex;
    justify-content: center;
    align-items: center;
}

#card-front h1 {
    color: #fff;
    text-shadow: 0px 3px 7px #000;
    font-size: 70px;
    text-align: center;
}

#card-front p {
    position: absolute;
    color: #fff;
    font-size: 16px;
}

#card-front .top-left {
    top: 15px;
    left: 50px;
}

#card-front .top-right {
    top: 15px;
    right: 50px;
}

#card-front .bottom-left {
    bottom: 15px;
    left: 50px;
}

#card-front .bottom-right {
    bottom: 15px;
    right: 50px;
}

```

En verder heb ik ook een beetje JavaScript geschreven om het visitekaartje interactief te maken.

```
let card = document.querySelector("#card");

card.addEventListener("click", function() {
    this.classList.toggle("card-rotate")
})
```

De rest van de code is te zien op deze repo.
