<template>
  <template v-if="print">
    <Print :kurse="print" :projekt="projekt"/>
  </template>
  <template v-else>
    <StartScreen v-if="!projekt" @start-projekt="startProjekt"/>
    <ProjektScreen v-else :projekt="projekt"/>
  </template>
</template>

<script>
import StartScreen from "./StartScreen.vue";
import ProjektScreen from "./ProjektScreen.vue";
import StatistikKurse from "./StatistikKurse.vue";
import Print from "./Print.vue";

export default{
  data: ()=>{
    return {
      projekt: null,
      version: "0.1",
      print: null
    }
  },
  methods: {
    startProjekt(projekt){
      projekt.calc();
      window.app.projekt=projekt;
      this.projekt=projekt;
    },
    showPrint(kurse){
      this.print=kurse;
    }
  },
  components: {
    StartScreen,
    ProjektScreen,
    StatistikKurse,
    Print
}
}
</script>