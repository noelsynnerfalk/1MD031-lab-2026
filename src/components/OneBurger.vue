

<template>
  <section class="Burgare">
    <h3> {{burger.name}}</h3>
    <img v-bind:src = "burger.url" v-bind:alt="burger.name" style ="width: 200px">

    <p>{{burger.kCal}} kCal</p>

    <section class="Allergiinformation" v-if="burger.gluten || burger.lactose">
      <p> Allergiinformation </p>
      <ul>
        <li v-if="burger.gluten">Gluten</li>
        <li v-if="burger.lactose">Laktos</li>
      </ul>
    </section>

    <section class ="Antal">
    <p> Antal: {{amountOrdered}}</p>
    <button type="button" v-on:click="decreaseBurger">-</button>
    <button type="button" v-on:click="addBurger">+</button>
    </section>

  </section>
</template>

<script>


export default {
  name: 'OneBurger',
  props: {
    burger: Object
  },
  data: function () {
    return {
      amountOrdered: 0
    }
},


methods: {
  addBurger: function (){
    this.amountOrdered +=1;
    this.$emit('orderedBurger',{
      name: this.burger.name,
      amount: this.amountOrdered
    });
  },
  decreaseBurger: function (){
    if (this.amountOrdered > 0){
      this.amountOrdered -=1;
      this.$emit('orderedBurger',{
        name: this.burger.name,
        amount: this.amountOrdered
      });
    }
  }
}


}
</script>

<style scoped>
.Burgare {
  padding: 5px;
  margin: 2px;
}

.Allergiinformation {
  color: #ff5500;
  font-weight: bold;
}

</style>