<script setup>
import {inject,ref} from 'vue'
const openGuide=inject('openGuide')
const filter=ref('همه')
</script>
<template><section class="inner">
<h1>وبلاگ گل‌رسان</h1>
<div class="filters">
<button v-for="cat in ['همه','خرید','حمل','تحویل']" :key="cat" :aria-pressed="filter===cat" @click="filter=cat">{{cat}}</button>
</div>
<div class="grid">
<a class="card" v-show="filter==='همه'||filter==='خرید'"  :href="$base+'blog/buy/'">
<img loading="lazy" :src="$base+'Lilies.webp'" alt="">
<small>خرید</small>
<h3>چطور از راه دور گل بخریم؟</h3>
<p>پیش از پرداخت، درباره رنگ، تعداد و میزان باز بودن غنچه‌ها با غرفه‌دار توافق کنید.</p>
<b>خواندن مقاله</b>
</a>
<a class="card" v-show="filter==='همه'||filter==='حمل'"  :href="$base+'blog/transport/'">
<img loading="lazy" :src="$base+'Market.webp'" alt="">
<small>حمل</small>
<h3>برای حمل گل چه اطلاعاتی لازم است؟</h3>
<p>با ثبت مشخصات غرفه، زمان آماده شدن و ابعاد جعبه‌ها، تحویل بار را از قبل هماهنگ کنید.</p>
<b>خواندن مقاله</b>
</a>
<a class="card" v-show="filter==='همه'||filter==='تحویل'"  :href="$base+'blog/receive/'">
<img loading="lazy" :src="$base+'Roses.webp'" alt="">
<small>تحویل</small>
<h3>چک‌لیست تحویل گل در فروشگاه</h3>
<p>از آماده کردن فضای تخلیه تا بررسی جعبه‌ها، وظایف همکار تحویل‌گیرنده را مشخص کنید.</p>
<b>خواندن مقاله</b>
</a>
</div>
</section></template>