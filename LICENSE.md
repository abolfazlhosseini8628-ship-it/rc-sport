rc-sport/
│
├── index.html
├── style.css
├── app.js
├── products.js
└── cart.html<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>RC SPORT | فروشگاه لوازم اسپرت خودرو</title>
<link rel="stylesheet" href="style.css">
</head>

<body>

<header>
<div class="logo">RC SPORT</div>

<div class="menu" onclick="toggleMenu()">☰</div>
</header>

<!-- Sidebar -->
<nav id="sidebar">
<a href="#">خانه</a>
<a href="#">محصولات</a>
<a href="cart.html">سبد خرید 🛒</a>
<a href="#">پیگیری سفارش</a>
<a href="#">پشتیبانی</a>
</nav>

<h2 class="title">محصولات پیشنهادی</h2>

<div id="products" class="grid"></div>

<script src="products.js"></script>
<script src="app.js"></script>

</body>
</html>body{
margin:0;
font-family:tahoma;
background:#0f0f0f;
color:white;
}

header{
background:#d10000;
padding:15px;
display:flex;
justify-content:space-between;
align-items:center;
}

.logo{
font-weight:bold;
font-size:20px;
}

.menu{
font-size:28px;
cursor:pointer;
}

#sidebar{
position:fixed;
right:-250px;
top:0;
width:250px;
height:100%;
background:#1c1c1c;
transition:0.3s;
padding:20px;
}

#sidebar a{
display:block;
color:white;
padding:10px;
text-decoration:none;
border-bottom:1px solid #333;
}

.title{
padding:15px;
}

.grid{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(200px,1fr));
gap:15px;
padding:15px;
}

.card{
background:#1f1f1f;
padding:10px;
border-radius:10px;
}

button{
width:100%;
padding:8px;
background:#d10000;
border:none;
color:white;
cursor:pointer;
}const products = [
{ name:"هدلایت LED", price:1200000 },
{ name:"چراغ اسپرت نئون دار", price:2500000 },
{ name:"دویل لنز", price:3000000 },
{ name:"هدرز ایران خودرو", price:4500000 },
{ name:"مکش سایپا", price:1800000 },
{ name:"اگزوز اسپرت", price:2200000 }
];

const container = document.getElementById("products");

products.forEach((p, i) => {
container.innerHTML += `
<div class="card">
<h3>${p.name}</h3>
<p>${p.price.toLocaleString()} تومان</p>
<button onclick="addToCart(${i})">افزودن به سبد</button>
</div>
`;
});let cart = JSON.parse(localStorage.getItem("cart")) || [];

function toggleMenu(){
let menu = document.getElementById("sidebar");
menu.style.right = menu.style.right === "0px" ? "-250px" : "0px";
}

function addToCart(index){
cart.push(products[index]);
localStorage.setItem("cart", JSON.stringify(cart));
alert("اضافه شد به سبد خرید");
}<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<title>سبد خرید RC SPORT</title>
<style>
body{
font-family:tahoma;
background:#0f0f0f;
color:white;
margin:0;
padding:20px;
}

h2{color:#d10000;}

.item{
background:#1f1f1f;
padding:10px;
margin:10px 0;
border-radius:10px;
display:flex;
justify-content:space-between;
align-items:center;
}

button{
background:#d10000;
color:white;
border:none;
padding:8px;
cursor:pointer;
}

.pay{
margin-top:20px;
background:green;
padding:10px;
text-align:center;
cursor:pointer;
}
</style>
</head>

<body>

<h2>سبد خرید شما</h2>

<div id="cart"></div>

<div class="pay" onclick="checkout()">
پرداخت نهایی (اتصال به درگاه)
</div>

<script>
let cart = JSON.parse(localStorage.getItem("cart")) || [];

function renderCart(){
let container = document.getElementById("cart");
container.innerHTML = "";

cart.forEach((item, index) => {
container.innerHTML += `
<div class="item">
<span>${item.name} - ${item.price.toLocaleString()} تومان</span>
<button onclick="removeItem(${index})">حذف</button>
</div>
`;
});
}

function removeItem(i){
cart.splice(i,1);
localStorage.setItem("cart", JSON.stringify(cart));
renderCart();
}

function checkout(){
alert("در مرحله بعد به درگاه پرداخت متصل می‌شه (زرین‌پال)");
}

renderCart();
</script>

</body>
</html>function addToCart(index){
let cart = JSON.parse(localStorage.getItem("cart")) || [];

let product = products[index];

cart.push(product);

localStorage.setItem("cart", JSON.stringify(cart));

alert("محصول اضافه شد ✅");
}rc-sport/
│
├── index.html
├── cart.html
├── style.css
├── app.js
│
├── api/
│   ├── db.php
│   ├── register.php
│   ├── login.php
│   └── order.php
│
└── database.sqlCREATE DATABASE rcsport;

USE rcsport;

CREATE TABLE users (
id INT AUTO_INCREMENT PRIMARY KEY,
name VARCHAR(100),
phone VARCHAR(20),
password VARCHAR(100)
);

CREATE TABLE orders (
id INT AUTO_INCREMENT PRIMARY KEY,
user_id INT,
products TEXT,
total INT,
status VARCHAR(50)
);<?php

$host = "localhost";
$user = "root";
$pass = "";
$db = "rcsport";

$conn = new mysqli($host, $user, $pass, $db);

if($conn->connect_error){
die("DB Error");
}

?><?php
include "db.php";

$name = $_POST['name'];
$phone = $_POST['phone'];
$password = $_POST['password'];

$sql = "INSERT INTO users (name, phone, password)
VALUES ('$name','$phone','$password')";

$conn->query($sql);

echo "OK";
?><?php
include "db.php";

$phone = $_POST['phone'];
$password = $_POST['password'];

$result = $conn->query("SELECT * FROM users WHERE phone='$phone' AND password='$password'");

if($result->num_rows > 0){
echo "LOGIN_OK";
}else{
echo "FAIL";
}
?><?php
include "db.php";

$user_id = $_POST['user_id'];
$products = $_POST['products'];
$total = $_POST['total'];

$sql = "INSERT INTO orders (user_id, products, total, status)
VALUES ('$user_id','$products','$total','pending')";

$conn->query($sql);

echo "ORDER_OK";
?>function register(){
fetch("api/register.php", {
method:"POST",
body:new URLSearchParams({
name:"Ali",
phone:"09000000000",
password:"1234"
})
}).then(res=>res.text()).then(data=>{
alert(data);
});
}

function sendOrder(){
let cart = JSON.parse(localStorage.getItem("cart")) || [];

fetch("api/order.php", {
method:"POST",
body:new URLSearchParams({
user_id:1,
products:JSON.stringify(cart),
total:5000000
})
}).then(res=>res.text()).then(data=>{
alert("سفارش ثبت شد");
});
}
