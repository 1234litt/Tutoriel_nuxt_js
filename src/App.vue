<template>
  <h1>Bonjour vue, <strong >{{ msg }} computed: {{ maFunction }}</strong> </h1>
  <h3>Name:{{ user.name }}: Age : {{ user.age }}</h3>
  <input :type="type" v-model='user.age'/><br>
  <n-button
  strong secondary round 
  type="warning" 
  v-on:click="handleClick"
  class="secondaryBtn"
  >
      Clique
  </n-button>
 
</template>

<script>
import {NButton} from 'naive-ui'

export default {
  name: 'App',
  data() {
    return {
      msg: 50,
      user: {
        name: 'Cherries',
        age: 24
      },
      type: 'password'
    }
  },

  components : {
      NButton
  },

  methods : {
    handleClick() {
      return this.msg++
    }
  },

  computed : {
    maFunction() {
      return this.msg + 5
    }
  }
}
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  margin: 50px;
}

.secondaryBtn{
  padding-inline: 25px;
  margin-top: 10px;
}

</style>
