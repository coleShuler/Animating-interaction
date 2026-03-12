<template>
  <div class="grid">
    <div
      v-for="card in cards"
      :key="card.id"
      class="flip-card"
      @click="toggle(card)"
    >
      <div class="flip-card-inner" :class="{ flipped: card.flipped }">
        
        <div class="flip-card-front">
          <Card>
            <template #title>{{ card.title }}</template>
            <template #content>
              <img :src="card.image" class="card-img"/>
            </template>
          </Card>
        </div>

        <div class="flip-card-back">
          <Card>
            <template #title>Details</template>
            <template #content>
              <p>{{ card.description }}</p>
            </template>
          </Card>
        </div>

      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: "FlipCards",
  data() {
    return {
      cards: [
        { id:1,title:"Laptop",image:"https://picsum.photos/200?1",description:"A powerful laptop.",flipped:false},
        { id:2,title:"Phone",image:"https://picsum.photos/200?2",description:"A modern smartphone.",flipped:false},
        { id:3,title:"Headphones",image:"https://picsum.photos/200?3",description:"Noise cancelling.",flipped:false},
        { id:4,title:"Keyboard",image:"https://picsum.photos/200?4",description:"Mechanical keyboard.",flipped:false},
        { id:5,title:"Mouse",image:"https://picsum.photos/200?5",description:"Gaming mouse.",flipped:false},
        { id:6,title:"Monitor",image:"https://picsum.photos/200?6",description:"4K monitor.",flipped:false},
        { id:7,title:"Tablet",image:"https://picsum.photos/200?7",description:"Drawing tablet.",flipped:false},
        { id:8,title:"Camera",image:"https://picsum.photos/200?8",description:"DSLR camera.",flipped:false}
      ]
    }
  },
  methods:{
    toggle(card){
      card.flipped = !card.flipped
    }
  }
}
</script>

<style scoped>

.grid{
  display:grid;
  grid-template-columns:repeat(4,1fr);
  gap:20px;
  padding:20px;
}

.flip-card{
  perspective:1000px;
  cursor:pointer;
}

.flip-card-inner{
  position:relative;
  width:100%;
  height:220px;
  transition:transform 0.6s;
  transform-style:preserve-3d;
}

.flip-card-inner.flipped{
  transform:rotateY(180deg);
}

.flip-card-front,
.flip-card-back{
  position:absolute;
  width:100%;
  height:100%;
  backface-visibility:hidden;
}

.flip-card-back{
  transform:rotateY(180deg);
}

.card-img{
  width:100%;
  border-radius:8px;
}

</style>
