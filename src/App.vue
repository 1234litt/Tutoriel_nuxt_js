<template>
  <h1>Bonjour vue, <strong>{{ msg }}</strong> </h1>
  <h3>Name:{{ user.name }}: Age : {{ user.age }}</h3>
</template>

<script>

export default {
  name: 'App',
  data() {
    return {
      msg: 'manger de la bonne nourriture',
      user: {
        name: 'Cherries',
        age: 24
      }
    }
  }
}
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  color: red;
  margin: 50px;
}
strong {
  color: black;
  opacity: .3;
  display: block;
}
</style>
