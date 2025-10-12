<template>
  <v-app id="app">
    <Tictactoe />
  </v-app>
</template>


<script>
import Tictactoe from '@/components/Tictactoe.vue';

export default {
  name: "App",
  components: {
    Tictactoe
  }
};
</script>


<style>

</style>