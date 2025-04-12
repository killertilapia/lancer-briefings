<template>
  <Header :header="this.header" />
  <div class="content-container">
    <section class="section-container" id="missions" style="width:435px; height:714px;">
      <div class="section-header clipped-medium-backward">
        <img src="/icons/mission-icon.svg" />
        <h1>Mission Log</h1>
      </div>
      <div class="section-content-container">
        <h3>{{ missionHeaderText }}</h3>
        <Markdown :source="current_md" class="markdown" />
        <h3>Mission List</h3>
        <div class="mission-list-container">
          <Mission
            v-for="item in this.missions"
            :key="item.slug"
            :mission="item"
            :selected="this.mission_slug"
            @click="selectMission(item)"
          />
        </div>
      </div>
    </section>
    <section class="section-container" id="events" style="width:435px; height:714px;">
      <div class="section-header clipped-medium-backward">
        <img src="/icons/events-icon.svg" />
        <h1>Events Log</h1>
      </div>
      <div class="section-content-container">
        <Markdown :source="events" class="markdown" />
      </div>
    </section>
    <section class="section-container" id="pilots" style="width:894px; height:714px;">
      <div style="height:52px; overflow:hidden;">
        <div class="section-header clipped-medium-backward-pilot">
          <img src="/icons/pilot-icon.svg" />
          <h1>Pilot Roster</h1>
        </div>
        <div class="rhombus-back">&nbsp;</div>
      </div>
      <div class="section-content-container">
        <div class="pilot-list-container">
          <Pilot v-for="item in this.pilots" :key="item.slug" :pilot="item" />
        </div>
      </div>
    </section>
  </div>
  <svg
    style="visibility: hidden; position: absolute;"
    width="0"
    height="0"
    xmlns="http://www.w3.org/2000/svg"
    version="1.1"
  >
    <defs>
      <filter id="round">
        <feGaussianBlur in="SourceGraphic" stdDeviation="5" result="blur" />
        <feColorMatrix
          in="blur"
          mode="matrix"
          values="1 0 0 0 0  0 1 0 0 0  0 0 1 0 0  0 0 0 19 -5"
          result="goo"
        />
        <feComposite in="SourceGraphic" in2="goo" operator="atop" />
      </filter>
    </defs>
  </svg>
  <audio autoplay>
    <source src="/startup.ogg" type="audio/ogg" />
  </audio>
  <Footer/>
</template>

<script>
import Header from './components/layout/Header.vue';
import Footer from './components/layout/Footer.vue';
import Mission from './components/Mission.vue';
import Pilot from './components/Pilot.vue';
import Markdown from 'vue3-markdown-it';

export default {
  components: {
    Header,
    Footer,
    Mission,
    Pilot,
    Markdown
  },

  data() {
    return {
      "mission_slug": "003",
      "current_md": "003",
      "events": "003",
      "missions": [      
        {
          "slug": "003",
          "name": "Blood, Money and Glory",
          "status": "start"
        },
        {
          "slug": "002",
          "name": "Miraby Station",
          "status": "partial-success"
        },        
        {
          "slug": "001",
          "name": "Scenario #65888",
          "status": "success"
        }
      ],
      "pilots": [
        {
          "callsign": "Daybreak",
          "alias": "Kael Torvex",
          "code": "98ca9616-c990-48ed-892f-e5468de724c4///RHO-EPSILON-IZ4BN//a98c3e28-ad4a-4f89-bcd9-501464e960da",
          "corpro": "GENERAL MASSIVE SYSTEMS",
          "frame": "EVEREST",
          "mech": "Amethyst_Titan",
          "mechtag": "BS-010"
        },        
        {
          "callsign": "H",
          "alias": "Albus Stroheim",
          "code": "98ca9616-bd0f-41c2-b667-cc75f3a59a96///RHO-EPSILON-IZ4BN//377308ad-ba23-410b-ae37-68a1fb5f8db4",
          "corpro": "GENERAL MASSIVE SYSTEMS",
          "frame": "Everest",
          "mech": "Grendel",
          "mechtag": "BS-017"
        },     
        {
          "callsign": "KalBU",
          "alias": "Ronald dela Corsa",
          "code": "98ca9616-0fa2-46df-b2d2-88e1cdb001e0///RHO-EPSILON-IZ4BN//29f08c05-0465-494c-a47f-b5c1f040584d",
          "corpro": "GENERAL MASSIVE SYSTEMS",
          "frame": "Everest",
          "mech": "Great_Catastrophe",
          "mechtag": "BS-018"
        },
      ],
      "header": {
        "planet": "Carduelis-V",
        "year": "5025u",
        "system": "Linnaeus",
        "gate": "Cerro Gordo",
        "ring": "Sierra Madre",
        "headerTitle": " Beshie's",
        "headerSubtitle": "Banshees",
        "subheaderTitle": "Union Lance Element",
        "subheaderSubtitle": "Bravo-Sierra-One-Three",
      },
      "options":{
        "eventsMarkdownPerMission": true
      }
    }
  },

  created() {
    this.loadMissionMarkdown()
    this.loadEventsMarkdown()
  },

  computed: {
    missionHeaderText(){
      let mission = this.missions.find(e => e.slug === this.mission_slug);
      return mission.status === 'start' ? "Current Assignment" : "Completed Assignment"
    }
  },

  methods: {
    selectMission(mission) {
      this.mission_slug = mission.slug;
      this.loadMissionMarkdown()
      if(this.options.eventsMarkdownPerMission){
        this.loadEventsMarkdown();
      }
    },
    loadMissionMarkdown() {
      let self = this;
      let md = `/missions/${self.mission_slug}.md`
      var client = new XMLHttpRequest();
      client.open('GET', md);
      client.onreadystatechange = function () {
        self.current_md = client.responseText;
      }
      client.send();
    },
    loadEventsMarkdown() {
      let self = this;
      let md = "";

      if(self.options.eventsMarkdownPerMission){
        md = `/events/${self.mission_slug}.md`
      }
      else {
        md = "/events.md"
      }

      var client = new XMLHttpRequest();
      client.open('GET', md);
      client.onreadystatechange = function () {
        self.events = client.responseText;
      }
      client.send();
    }
  }

}
</script>


<style lang="scss">
#app {
  width: 1902px;
  height: 910px;
  overflow: hidden;
}
</style>
