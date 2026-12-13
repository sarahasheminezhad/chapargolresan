<script setup>
import {ref,onMounted,provide} from 'vue'
import Hero from './Hero.vue'
const pages=import.meta.glob('./pages/*.vue',{eager:true})
const route=location.pathname.slice(import.meta.env.BASE_URL.length).replace(/index.html$/,'').replace(/^\/|\/$/g,'')
const page=pages['./pages/'+(route.replaceAll('/','-')||'home')+'.vue'].default
const active=url=>url.split('/')[1]===route.split('/')[0]?'page':undefined
const box=ref(), area=ref(),label=ref('کپی متن')
function openGuide(){box.value.showModal()}
provide('openGuide',openGuide)
async function copyText(){
 try{await navigator.clipboard.writeText(area.value.value);label.value='کپی شد'}
 catch{area.value.select();label.value='متن انتخاب شد، آن را کپی کنید'}
}
onMounted(()=>{
if(matchMedia('(prefers-reduced-motion: reduce)').matches)return
const io=new IntersectionObserver(entries=>entries.forEach(({target,isIntersecting})=>{
 if(isIntersecting){target.classList.remove('waiting');target.classList.add('appear');io.unobserve(target)}
}))
document.querySelectorAll('.steps>div,details,section h2,.bar,footer,.card,.split>*,.story p').forEach(el=>{
 if(el.getBoundingClientRect().top>innerHeight*.85){el.classList.add('waiting');io.observe(el)}
})
})
</script>
<template>
<header>
<a class="logo" :href="$base+''">
<img :src="$base+'logo.png'" alt="گل‌رسان چاپار">
</a>
<nav>
<a :aria-current="active('/')" :href="$base+''">خانه</a>
<a :aria-current="active('/blog/')" :href="$base+'blog/'">وبلاگ</a>
<a :aria-current="active('/tariff')" :href="$base+'tariff'">تعرفه</a>
<a :aria-current="active('/about')" :href="$base+'about'">درباره ما</a>
<a :aria-current="active('/contact')" :href="$base+'contact'">تماس با ما</a>
</nav>
<button @click="openGuide">راهنمای ارسال</button>
</header>
<Hero v-if="!route"/>
<div v-if="!route" class="quick">
<a href="#journey">مراحل حمل گل</a><a href="https://portal.chaparnet.com/">پرتال مشتریان چاپار</a><a href="https://www.chaparnet.com/agencies">نمایندگی‌های چاپار</a><a :href="$base+'contact/'">تماس با چاپار</a>
</div>
<component :is="page"/>
<footer>
<div><strong>گل‌رسان چاپار</strong><br>عضو خانواده گروه بین‌المللی زنجیره</div>
<a href="https://www.chaparnet.com/">وب‌سایت چاپار</a><a href="tel:+982164085" dir="ltr">۰۲۱ ـ ۶۴۰۸۵</a>
<a href="#">بازگشت به بالای صفحه</a>
</footer>
<dialog ref="box">
<button class="close" aria-label="بستن" @click="box.close()">×</button>
<h2>راهنمای ارسال گل</h2>
<p>این متن را کامل کنید و برای هماهنگی در اختیار چاپار بگذارید. اینجا سفارشی ثبت نمی‌شود.</p>
<textarea ref="area" @input="label='کپی متن'" rows="7" aria-label="اطلاعات ارسال">نام بازار و شماره غرفه‌: 
نام و تلفن فروشنده: 
تاریخ و ساعت آماده شدن: 
نوع گل: 
تعداد و ابعاد جعبه‌ها: 
نشانی گل‌فروشی: 
نام و تلفن گیرنده: </textarea>
<button @click="copyText">{{label}}</button>
</dialog>
</template>