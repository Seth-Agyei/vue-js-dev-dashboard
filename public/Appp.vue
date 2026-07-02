
<script setup>
 import {ref, computed} from 'Vue'

 import ProfileCard from "./components/ProfileCard"
 import StatsCard from "./components/StatsCard"
 import TechCard from "./components/TechCard"

 import {technologies} from "./data/technologies"

 const search = ref("")

 const filterTechnologies = computed(() => {
    return technologies.filter((tech) => tech.name.toLowerCase().includes(
    search.value.toLowerCase()
  ))
  })
</script>

<template>

  <div class="container">
    
    <header class="hero">
      <h1> Vue Developer Dashboard </h1>
      <p> Building modern interfaces with Vue.js </p>
    </header>

    <section class="top-section">
      <ProfileCard/>

      <div class= "stats-grid"> 
         <StatsCard 
            title="Project"
            :value="12"
         />

         <StatsCard 
            title="Students"
            :value="150"
         />

         <StatsCard 
            title="Years Experience"
            :value="3"
         />

      
      </div>
        
    </section>

     <section class="search-section">
      <input
        v-model="search"
        type="text"
        placeholder="search technology..."
      />
    </section>
  

    <section class="tech-grid">
      <TechCard
        v-for="tech in filterTechnologies"
        key="tech.id"
        :technology="tech"
      />
    </section>
  
  
  </div>
</template>
