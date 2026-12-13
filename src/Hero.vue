<script setup>
import {computed,ref} from 'vue'
import slides from './slides.js'
const index=ref(0), item=computed(()=>slides[index.value]),x=ref(0),y=ref(0)
const start=ref(0)
function turn(n){index.value=(n+slides.length)%slides.length}
function move(e){
 if(e.pointerType!=='mouse')return
 const r=e.currentTarget.getBoundingClientRect()
 x.value=(e.clientX-r.left)/r.width-.5
 y.value=(e.clientY-r.top)/r.height-.5
}
function end(e){const dx=e.changedTouches[0].clientX-start.value;if(Math.abs(dx)>60)turn(index.value+Math.sign(dx))}
</script>
<template>
<main id="about" @pointermove="move" @pointerleave="x=y=0" @keydown.left.prevent="turn(index+1)" @keydown.right.prevent="turn(index-1)" @touchstart.passive="start=$event.touches[0].clientX" @touchend="end">
<article>
<div :key="index" aria-live="polite" class="appear">
<small>{{item[0]}}</small>
<h1>{{item[1]}}<br><em>{{item[2]}}</em></h1>
<p>{{item[3]}}</p><a :href="item[5].startsWith('/')?$base+item[5].slice(1):item[5]" class="btn">{{item[4]}}</a>
</div>
<div class="controls"><button v-for="(slide,i) in slides" :key="slide[6]" :aria-label="slide[0]" :aria-pressed="index===i" @click="turn(i)"></button></div>
</article>
<div class="stage" :style="{'--x':x,'--y':y}">
<div :class="['frame',item[6]]" :key="index">
<div class="back"></div>
<div class="photo"><img :src="$base+item[6]+'.webp'" :alt="item[0]"></div>
<div class="front" aria-hidden="true"><img :src="$base+item[6]+'.webp'" alt=""></div>
</div>
</div>
</main>
</template>
<style scoped>
.stage{margin:8% 3% 8% 10%;perspective:1000px;direction:ltr}
.frame{position:relative;aspect-ratio:1.55;transform-style:preserve-3d;transform:rotateY(-6deg) rotateX(3deg);transition:transform .65s ease-out}
.back,.photo,.front{position:absolute;inset:0}
.back{background:#004802;inset:4% 1% 14% 0;border-radius:32px;transform:translateZ(-26px) rotate(-4deg);box-shadow:0 30px 45px #003d2038}
.photo{clip-path:inset(5% 0 16% round 28px)}
.frame img{width:100%;height:100%;object-fit:fill;min-height:0}
.front{filter:drop-shadow(0 13px 7px #12241842);transform:translateZ(1px)}
.front{mask-image:linear-gradient(transparent 73%,black 83%)}
.Lilies .front{mask-image:linear-gradient(black 26%,transparent 34%)}
.Corrected .front img{clip-path:polygon(13% 70%,33% 70%,32% 87%,31% 89%,30% 93%,28% 94%,27% 92%,25% 94%,24% 97%,22% 97%,21% 94%,18% 93%,17% 95%,15% 95%,14% 92%,14% 86%)}
.Market{aspect-ratio:1.34}
.Market .front img{clip-path:polygon(1% 75%,33% 75%,32% 86%,32% 92%,30% 94%,28% 94%,28% 90%,18% 90%,18% 94%,16% 96%,14% 95%,14% 91%,11% 93%,11% 97%,4% 97%,4% 94%,0 93%)}
.Lilies .photo{clip-path:inset(26% 0 2% round 26px)}
.Lilies .back{inset:24% 0 1%}
.Lilies .front img{clip-path:polygon(8% 34%,12% 25%,13% 31%,18% 25%,20% 28%,25% 22%,27% 27%,29% 21%,30% 20%,31% 21%,32% 27%,37% 23%,38% 30%,41% 20%,42% 19%,43% 21%,44% 30%,46% 19%,48% 17%,49% 20%,50% 27%,52% 21%,54% 26%,56% 21%,58% 23%,59% 29%,62% 22%,64% 21%,65% 24%,66% 33%,62% 42%,20% 42%)}
.Roses{aspect-ratio:1.3}
.Roses img{object-fit:cover;object-position:center 73%}
.Roses .photo{clip-path:inset(0 0 18% round 28px)}
.Roses .front img{clip-path:polygon(25% 71%,72% 71%,73% 93%,51% 99%,42% 99%,31% 91%)}
@media(prefers-reduced-motion:no-preference){
.frame{transform:rotateY(calc(-6deg + var(--x)*15deg)) rotateX(calc(3deg - var(--y)*12deg));animation:fade .65s}
.back{transition:translate .7s;translate:calc(var(--x)*-30px) calc(var(--y)*-18px)}
@keyframes fade{from{opacity:0}}
}
@media(max-width:800px){.stage{margin:4% 7% 9%}}
</style>
