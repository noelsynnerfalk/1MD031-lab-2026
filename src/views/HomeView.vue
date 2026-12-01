
<template>

   <main>

        <header>
                        <div class="Rubrik">
            <h1>Noels nattkrubb</h1>
                        </div>
        </header>

        
        <section class = "Burgardel">
            <h2> Välj din burgare   </h2>
            <div class="Burger_row">
              <Burger
                v-for = "burger in burgers"
                v-bind:key = "burger.name"
                v-bind:burger ="burger"
                v-on:orderedBurger="addToOrder($event)"/>
     </div>
     </section>
    

    <section class ="Beställningsuppgifter">
        <h2> Beställningsuppgifter   </h2>

        <form>
            <p>
                <label 
                    for="namn">Namn
                </label><br>
                
                <input 
                    type="text" 
                    id="namn" 
                    v-model="namn" 
                    required="required" 
                    placeholder="Fullständigt namn">
            </p>

            <p>
                <label for="email">E-mail</label><br>

                <input 
                    type="email" 
                    id="email" 
                    v-model="email"
                    required
                    placeholder="Fullständig e-post">
            </p>



            <div>
            <fieldset>
                <legend> Vad är ditt kön</legend>
                    <div>
                        <input 
                            type="radio" 
                            id="Man" 
                            v-model="kon" 
                            value="man">
                        <label for="Man">Man</label>
                    </div>

                    <div>
                        <input 
                            type="radio" 
                            id="Kvinna" 
                            v-model="kon" 
                            value="kvinna" />
                        <label for="Kvinna">Kvinna</label>
                    </div>

                    <div>
                        <input 
                            type="radio" 
                            id="NA" 
                            v-model="kon" 
                            value="N/A">
                        <label for="NA">Vill ej ange</label>
                    </div>
            </fieldset>
            </div>

            <div>
                <h2>
                    Betalningsmetod
                </h2>

                <p>
                    <label for="kund">Betalsätt</label><br>
                    <select id="kund" v-model="betalsatt" required>

                        <option>Kort</option>

                        <option>Swish</option>

                        <option>Betala på plats</option>

                    </select>
                </p>

            </div>

        <div class="Karta">
          <h3>Välj plats för leverans</h3>
          <div class="map-wrapper">
            <div id="map" v-on:click="setLocation">
              <div
                class="target"
                v-bind:style ="{left: location.x + 'px', top: location.y+'px'}">
                T
              </div>
            </div>
          </div>
        </div>

        </form>

    </section>

    <button type="button" v-on:click="logOrderDetails">
        <img 
            src="https://cdn-icons-png.flaticon.com/512/3500/3500833.png" 
            style = "width: 30px;">
        Klar med beställning
    </button>

</main>

<hr>
    <p>
        &copy; Noels nattkrubb AB
    </p>

</template>

<script>
import Burger from '../components/OneBurger.vue'
import io from 'socket.io-client'
import menu from '../assets/menu.json'

const socket = io("localhost:3000");

function MenuItem(name, kCal, url, lactose, gluten) {
  this.name = name;
  this.kCal = kCal;
  this.url = url;
  this.lactose = lactose;
  this.gluten = gluten;
}


export default {
  name: 'HomeView',
  components: {
    Burger
  },
  data: function () {
    return {
      burgers: menu,
      orderedBurgers: {},
      namn: "",
      email: "",
      kon:"",
      betalsatt:"",
      location: {x:0, y:0}
    }
  },
  methods: {
    getOrderNumber: function () {
      return Math.floor(Math.random()*100000);
    },

    logOrderDetails: function() {
      const orderNumber = this.getOrderNumber();
      
      console.log({
        orderNumber: orderNumber,
        orderedBurgers: this.orderedBurgers,
        namn: this.namn,
        email: this.email,
        kon: this.kon,
        betalsatt: this.betalsatt,
        location: this.location
      });

      socket.emit("addOrder",{
        orderId: orderNumber,
        details: {
          x: this.location.x,
          y: this.location.y,
          namn: this.namn,
          email: this.email,
          kon: this.kon,
          betalsatt: this.betalsatt
        },
        orderItems: this.orderedBurgers
      })
    },

    addToOrder: function (event) {
      this.orderedBurgers[event.name] = event.amount;
    },

    setLocation: function (event) {
      var offset = {x: event.currentTarget.getBoundingClientRect().left,
                    y: event.currentTarget.getBoundingClientRect().top};
      
      const posX = event.clientX - 10 - offset.x;
      const posY = event.clientY - 10 - offset.y;

      this.location.x = posX;
      this.location.y=posY;
    }
  }
}
</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Agbalumo&family=Cormorant:wght@700&display=swap');
body {
    font-size: 12pt;
    font-family: arial;
}

p {
    color: red;
}

h1 {
    font-family: 'Agbalumo';
    font-size: 32pt;
    text-align: center;
}
main, header, footer, nav ul {
    max-width: 100rem;
    margin: 0 auto 0 auto;
}
main {
    background-color: bisque;
}

/* nav ul li {
    display: inline-block;
    background-color: grey;
    padding: 1em;
    margin: 1em;
} */

header {
    background-image: url(https://www.shutterstock.com/image-photo/burger-wide-banner-flyer-place-260nw-1102462919.jpg);
    background-size: cover;
    overflow: hidden;
    width: 100%;
    height: 200px;
    opacity: 1;
    color: white;
    position: relative;
}

head {
    width:40rem;
    margin: 0 auto;
    text-align: center;
}

nav ul {
    display: grid;
    grid-template-columns: repeat(auto-fill, 9.25em);
    gap: 1em;
    padding: 0;
}

nav li {
    display: block;
    background-color: grey;
    padding: 1em;
}

.Very-good {
    color: green;
}

.Master {
    color: green;
    font-weight: bold;
}

.Allergiinformation {
    color: #ff5500;
    font-weight: bold;
}


.Beställningsuppgifter {
    background-color: black;
    color: white;
}

.Beställningsuppgifter p {
    color: white;
}

button:hover {
    background-color: lightgreen;
    cursor:pointer;
}

section {
    margin: 1px;
    border: 4px dashed;
    margin-left: 5px;
    padding: 5px
}

button {
    margin: 5px;
}

.Burgare {
    padding: 5px;
    margin: 2px;
    

}

.Burger_row {
    display: grid;
    align-items: center;
    grid-template-columns: 1fr 1fr 1fr;
    gap:30px
}

.Rubrik {
    margin-top: 4rem;
}

.Burgardel {
    background-color: beige;
    color: darkred;
}

  .map-wrapper {
    width: 600px;
    height: 400px;
    overflow: auto;
    border: 2px solid white;
    margin-left: 50px;
  }

  #map {
    width: 1920px;
    height: 1078px;
    background: url("/img/polacks.jpg");
    position: relative;
  }

.target {
  position: absolute;
  background: black;
  color: white;
  border-radius: 10px;
  width: 20px;
  height: 20px;
  text-align: center;
  line-height: 20px;
  font-weight: bold;
}

</style>