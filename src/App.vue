<template>
  <App ref="app"/>
</template>

<script>
import App from './components/App.vue';
import {version} from '../package.json';

export default{
  components: {
    App
  },
  data(){
    return{
      version: version
    }
  },
  methods: {
    showPrint(kurse){
      this.$refs.app.showPrint(kurse);
    }
  }
}
</script>