<template>
  <Button class="dont-print" label="Zurück" style="position: fixed; right: 0.5rem; top: 0.5rem" @click="back()"/>  
  <template v-if="kurse">
    <div v-for="(kurse,i) in kurse" class="dont-break-inside break-after">
      <h1>Zeitslot {{ i+1 }}</h1>
      <table>
        <tr><th>Kurs</th><th>ID</th><th>Teilnehmer</th><th v-for="(c,i) in captions">{{ c }}</th></tr>
        <tr v-for="(k,i) in kurse">
          <td>{{k.getAngebotName()}}</td>
          <td>{{k.getAngebotId()}}</td>
          <td>{{ k.getAnzahlTeilnehmer() }} / {{ k.angebot.maxTeilnehmer }}</td>
          <td v-for="(c,j) in captions">{{ k.getAnzahlTeilnehmerNachWahl(j+1) }} <span v-if="j<k.angebot.interessenten.length">/ {{ k.angebot.interessenten[j].length }}</span></td>
        </tr>
      </table>
    </div>
    <div v-for="(kurse,i) in kurse" class="dont-break-inside break-after">
      <h1>Zeitslot {{ i+1 }}</h1>
      <template v-for="(k,i) in kurse">
        <div v-if="k.teilnehmer.length>0" class="dont-break-inside">
          <h2>{{ k.getAngebotName() }}</h2>
          <ol>
            <li v-for="(t,j) in k.teilnehmer">
              {{ t.nachname }}, {{ t.vorname }}
            </li>
          </ol>
        </div>
      </template>
    </div>
  </template>
</template>

<script>
import { setBlockTracking } from 'vue';

export default{
  props: {
    kurse: Object,
    projekt: Object
  },
  computed: {
    captions(){
      let n=this.projekt.getAnzahlWahlen();
      let captions=[];
      for(let i=0;i<n;i++){
        captions.push((i+1)+". Wahl");
      }
      captions.push("Nicht gewählt");
      return captions;
    }
  },
  methods: {
    back(){
      this.$root.showPrint(null);
    }
  }
}
</script>

<style scoped>
  .dont-break-inside{
    break-inside: avoid;
  }
  .break-after{
    break-after: always;
  }

  @media print{
    .dont-print{
      display: none;
    }
  }
</style>