<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>JerseyMart</title>

<style>
body {margin:0;font-family:Arial;background:#111;color:white;}
header {background:black;padding:15px;text-align:center;font-size:24px;color:#00ffcc;}
.tagline, .price {text-align:center;margin:5px;}
.container {display:flex;flex-wrap:wrap;justify-content:center;}
.card {background:#1c1c1c;margin:10px;padding:10px;border-radius:10px;width:170px;text-align:center;}
.card img {width:100%;border-radius:10px;}
select, button {margin-top:5px;padding:5px;width:100%;}
.cart-btn {background:#00ffcc;color:black;font-weight:bold;border:none;}
#cart {position:fixed;bottom:0;width:100%;background:black;padding:10px;text-align:center;}
</style>

</head>

<body>

<header>JerseyMart</header>
<div class="tagline">Premium Quality Jerseys</div>
<div class="price">Starting ₹650</div>

<div class="container">

<div class="card">
<img src="https://via.placeholder.com/150">
<h4>Barcelona Jersey</h4>
<p>₹650</p>

<select id="size1">
<option value="S">S</option>
<option value="M">M</option>
<option value="L">L</option>
<option value="XL">XL</option>
</select>

<button class="cart-btn" onclick="addToCart('Barcelona Jersey',650,'size1')">Add to Cart</button>
</div>

<div class="card">
<img src="https://via.placeholder.com/150">
<h4>Real Madrid Jersey</h4>
<p>₹650</p>

<select id="size2">
<option>S</option><option>M</option><option>L</option><option>XL</option>
</select>

<button class="cart-btn" onclick="addToCart('Real Madrid Jersey',650,'size2')">Add to Cart</button>
</div>

</div>

<div id="cart">
🛒 Cart: <span id="cartCount">0</span> items |
<button onclick="checkout()">Order on WhatsApp</button>
</div>

<script>
let cart = [];

function addToCart(name, price, sizeId){
    let size = document.getElementById(sizeId).value;
    cart.push({name, price, size});
    document.getElementById("cartCount").innerText = cart.length;
}

function checkout(){
    if(cart.length === 0){
        alert("Cart is empty!");
        return;
    }

    let message = "Order Details:%0A";
    cart.forEach(item => {
        message += item.name + " - Size: " + item.size + " - ₹" + item.price + "%0A";
    });

    window.open("https://wa.me/8879034328?text=" + message);
}
</script>

</body>
</html>
