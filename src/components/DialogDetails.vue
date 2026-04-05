<template>
  <Dialog v-model:visible="show" :header="header">
    <template v-if="kurs">
      <ol>
        <li v-for="(t,j) in kurs.teilnehmer">
          {{ t.nachname }}, {{ t.vorname }} [{{t.getWahlString(kurs.angebot)}}]
        </li>
      </ol>
    </template>
  </Dialog>
</template>

<script>


export default {
  props: {
    projekt: Object
  },
  computed: {
    header(){
      if(!this.kurs) return "";
      return this.kurs.getAngebotName();
    }
  },
  data(){
    return {
      kurs: null,
      show: false
    }
  },
  methods: {
    open(kurs){
      this.kurs=kurs;
      this.show=true;
    },
  }
};
</script>