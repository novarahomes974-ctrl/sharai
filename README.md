<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>شراي | السوق السوري</title>

<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:Arial}
body{direction:rtl;background:#f5f5f5}

/* HEADER */
header{
background:linear-gradient(90deg,#000,#c00);
color:#fff;
padding:15px;
text-align:center;
font-size:22px;
font-weight:bold;
}

/* SEARCH */
.search-box{
padding:10px;
display:flex;
gap:10px;
}
.search-box input{
flex:1;
padding:10px;
border-radius:8px;
border:1px solid #ccc;
}
.search-box select{
padding:10px;
border-radius:8px;
}

/* CATEGORIES */
.categories{
display:grid;
grid-template-columns:repeat(4,1fr);
gap:10px;
padding:10px;
}
.cat{
background:#fff;
padding:10px;
text-align:center;
border-radius:10px;
cursor:pointer;
font-size:14px;
}

/* LISTINGS */
.listings{
padding:10px;
}
.card{
background:#fff;
margin-bottom:10px;
padding:10px;
border-radius:10px;
}
.card h3{margin-bottom:5px}
.card p{font-size:14px;color:#555}

/* BUTTONS */
.actions{
display:flex;
gap:10px;
margin-top:10px;
}
.actions a{
flex:1;
text-align:center;
padding:8px;
border-radius:6px;
text-decoration:none;
color:#fff;
font-size:14px;
}
.call{background:#333}
.whatsapp{background:#25D366}

/* ADD BUTTON */
.add-btn{
position:fixed;
bottom:20px;
left:20px;
background:#c00;
color:#fff;
padding:15px;
border-radius:50%;
font-size:20px;
cursor:pointer;
}

/* MODAL */
.modal{
position:fixed;
top:0;
left:0;
width:100%;
height:100%;
background:rgba(0,0,0,0.6);
display:none;
justify-content:center;
align-items:center;
}
.modal-content{
background:#fff;
padding:20px;
border-radius:10px;
width:90%;
}
.modal input, .modal select{
width:100%;
margin-bottom:10px;
padding:10px;
}
</style>

</head>
<body>

<header>🇸🇾 شراي</header>

<div class="search-box">
<input id="search" placeholder="ابحث...">
<select id="city">
<option value="">كل المحافظات</option>
<option>دمشق</option>
<option>حلب</option>
<option>حمص</option>
<option>اللاذقية</option>
<option>دير الزور</option>
</select>
</div>

<div class="categories">
<div class="cat" onclick="filterCat('سيارات')">🚗 سيارات</div>
<div class="cat" onclick="filterCat('آليات')">🚜 آليات</div>
<div class="cat" onclick="filterCat('عقارات')">🏠 عقارات</div>
<div class="cat" onclick="filterCat('الكترونيات')">📱 إلكترونيات</div>
<div class="cat" onclick="filterCat('خدمات')">🛠 خدمات</div>
<div class="cat" onclick="filterCat('أخرى')">📦 أخرى</div>
</div>

<div class="listings" id="listings"></div>

<div class="add-btn" onclick="openModal()">+</div>

<!-- MODAL -->
<div class="modal" id="modal">
<div class="modal-content">
<h3>إضافة إعلان</h3>
<input id="title" placeholder="عنوان">
<input id="price" placeholder="السعر">
<select id="category">
<option>سيارات</option>
<option>آليات</option>
<option>عقارات</option>
<option>الكترونيات</option>
<option>خدمات</option>
<option>أخرى</option>
</select>
<select id="cityAdd">
<option>دمشق</option>
<option>حلب</option>
<option>حمص</option>
<option>اللاذقية</option>
<option>دير الزور</option>
</select>
<input id="phone" placeholder="رقم الهاتف">
<input id="whatsapp" placeholder="واتساب">
<button onclick="addItem()">نشر</button>
</div>
</div>

<script>

let data = JSON.parse(localStorage.getItem("shray")) || []

function render(items){
let html=""
items.forEach(i=>{
html+=`
<div class="card">
<h3>${i.title}</h3>
<p>${i.category} - ${i.city}</p>
<p>${i.price}</p>

<div class="actions">
<a class="call" href="tel:${i.phone}">اتصال</a>
<a class="whatsapp" href="https://wa.me/${i.whatsapp}">واتساب</a>
</div>

</div>
`
})
document.getElementById("listings").innerHTML = html
}

render(data)

/* SEARCH */
document.getElementById("search").oninput = function(){
let val = this.value
let city = document.getElementById("city").value

let filtered = data.filter(i=>{
return i.title.includes(val) &&
(city=="" || i.city==city)
})

render(filtered)
}

/* CATEGORY */
function filterCat(cat){
let filtered = data.filter(i=>i.category==cat)
render(filtered)
}

/* MODAL */
function openModal(){
document.getElementById("modal").style.display="flex"
}

/* ADD */
function addItem(){
let item = {
title:document.getElementById("title").value,
price:document.getElementById("price").value,
category:document.getElementById("category").value,
city:document.getElementById("cityAdd").value,
phone:document.getElementById("phone").value,
whatsapp:document.getElementById("whatsapp").value
}

data.push(item)
localStorage.setItem("shray", JSON.stringify(data))

document.getElementById("modal").style.display="none"
render(data)
}

</script>

</body>
