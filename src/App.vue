<template>
  <input v-model.trim="fname" placeholder="Entre ton nom">
   <input v-model="lname" placeholder="Entre ton prénom">
  <p> Hello {{ fullName }}</p>
  <MenuComponent></MenuComponent>
  <MenuComponent></MenuComponent>
  <HelloWorldComponent></HelloWorldComponent>
</template>

<script>
import MenuComponent from './components/Menu.vue';
import HelloWorldComponent from './components/HelloWorld.vue';

export default {
  name: 'App',
  data() {
    return {
      fname:'',
      lname:''
    }
  },
  watch:{
    fname(){
      this.updateFullName()
    },
    lname(){
      this.updateFullName()
    }
  },
  methods:{
    updateFullName(){
      this.fullName = this.fname + ' ' + this.lname
    }
  },
  components:{
    MenuComponent,
    HelloWorldComponent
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
