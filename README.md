!DOCTYPE html>
<html lang="hu">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Zaphire X Store</title>
  <link rel="stylesheet" href="style.css">
  <script src="https://js.stripe.com/v3/"></script>
</head>
<body>
  <header>
    <div class="logo">Zaphire X</div>
    <nav>
      <button id="toggle-lang">HU / EN</button>
      <div class="cart-icon" onclick="toggleCart()">🛒 <span id="cart-count">0</span></div>
    </nav>
  </header>

  <section class="hero">
    <div class="hero-content">
      <h1>Luxus Gaming & Lifestyle</h1>
      <p>Cinematic design, minimal stílus</p>
    </div>
  </section>

  <section class="products" id="products-container"></section>

  <div class="cart" id="cart">
    <h2>Kosár</h2>
    <div id="cart-items"></div>
    <div class="cart-total">
      <strong>Összesen: $<span id="cart-total">0</span></strong>
    </div>
    <button id="checkout-button">Fizetés</button>
    <button onclick="toggleCart()">Bezárás</button>
  </div>

  <script src="products.js"></script>
  <script src="script.js"></script>
</body>
</html>body {
  margin: 0;
  font-family: 'Helvetica Neue', sans-serif;
  background: #0b0b0b;
  color: #fff;
}

header {
  display: flex;
  justify-content: space-between;
  padding: 1rem 2rem;
  background: rgba(0,0,0,0.8);
  position: fixed;
  width: 100%;
  z-index: 100;
}

.logo {
  font-size: 1.5rem;
  font-weight: bold;
  color: #00d084;
}

nav button, .cart-icon {
  background: none;
  border: none;
  color: #fff;
  cursor: pointer;
  margin-left: 1rem;
  font-size: 1rem;
}

.hero {
  height: 80vh;
  background: url('images/hero.jpg') center/cover no-repeat;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
}

.hero h1 {
  font-size: 3rem;
  margin: 0;
  color: #00d084;
}

.products {
  display: grid;
  grid-template-columns: repeat(auto-fit,minmax(250px,1fr));
  gap: 2rem;
  padding: 2rem;
  margin-top: 90px;
}

.product-card {
  background: #111;
  border-radius: 10px;
  overflow: hidden;
  transition: transform 0.3s;
}

.product-card:hover {
  transform: scale(1.05);
}

.product-card img {
  width: 100%;
  height: 200px;
  object-fit: cover;
}

.info {
  padding: 1rem;
}

.info button {
  margin-top: 0.5rem;
  padding: 0.5rem 1rem;
  background: #00d084;
  border: none;
  color: #fff;
  cursor: pointer;
  border-radius: 5px;
}

.cart {
  position: fixed;
  top: 0;
  right: -100%;
  width: 300px;
  height: 100%;
  background: #111;
  transition: right 0.3s;
  padding: 1rem;
  overflow-y: auto;
}

.cart.open {
  right: 0;
}

.cart button {
  margin-top: 1rem;
  padding: 0.5rem 1rem;
  background: #00d084;
  border: none;
  color: #fff;
  cursor: pointer;
  width: 100%;
}const products = [
{ id: 1,name:"LED Gaming Mouse Pad",price:30.00,image:"images/mousepad1.jpg"},
{ id: 2,name:"Custom Logo Desk Mat",price:38.99,image:"images/custommat.jpg"},
{ id: 3,name:"Glass Coffee Mug",price:27.99,image:"images/mug1.jpg"},
{ id: 4,name:"Mason Jar",price:14.72,image:"images/masonjar.jpg"},
{ id: 5,name:"Insulated 40oz Travel Mug",price:57.34,image:"images/travelmug.jpg"},
{ id: 6,name:"Zaphire X Apron",price:34.99,image:"images/apron.jpg"},
{ id: 7,name:"Carry-On Suitcase",price:170.51,image:"images/suitcase.jpg"},
{ id: 8,name:"Magnesium Zinc Supplement",price:16.15,image:"images/supp1.jpg"},
{ id: 9,name:"Beetroot Supplement",price:10.99,image:"images/supp2.jpg"},
{ id:10,name:"Collagen Peptides",price:33.99,image:"images/collagen.jpg"},
{ id:11,name:"Pre-Workout",price:19.18,image:"images/preworkout.jpg"},
{ id:12,name:"Creatine Monohydrate",price:32.99,image:"images/creatine.jpg"},
{ id:13,name:"Columbia Fleece Jacket",price:74.49,image:"images/fleece.jpg"},
{ id:14,name:"Monogram Crew Socks",price:19.93,image:"images/socks.jpg"},
{ id:15,name:"Women's Cropped Sweatshirt",price:44.27,image:"images/sweatshirt.jpg"},
{ id:16,name:"Soft Shell Jacket",price:68.66,image:"images/softshell.jpg"},
{ id:17,name:"Swim Shorts",price:31.82,image:"images/swimshorts.jpg"},
{ id:18,name:"Raglan Shirt",price:30.99,image:"images/raglan.jpg"},
{ id:19,name:"Sapphire Rise T-Shirt",price:44.05,image:"images/tshirt.jpg"},
{ id:20,name:"Trucker Cap",price:19.99,image:"images/trucker.jpg"},
{ id:21,name:"Canvas Sneakers",price:51.87,image:"images/sneakers.jpg"},
{ id:22,name:"Bluetooth Speaker",price:31.99,image:"images/speaker.jpg"},
{ id:23,name:"Wireless Charger",price:45.99,image:"images/charger.jpg"},
{ id:24,name:"Wireless Earbuds",price:39.99,image:"images/earbuds.jpg"},
{ id:25,name:"Bath Mat",price:42.99,image:"images/bathmat.jpg"},
{ id:26,name:"Steering Wheel Cover",price:7.40,image:"images/steering.jpg"},
{ id:27,name:"Monogram Phone Case",price:12.33,image:"images/phonecase.jpg"},
{ id:28,name:"Tough Phone Case",price:30.99,image:"images/toughphone.jpg"},
{ id:29,name:"Color-Changing Mug",price:14.82,image:"images/colorchangingmug.jpg"},
{ id:30,name:"Jesus Ascending Sticker",price:3.99,image:"images/sticker.jpg"},
];let cart = [];

function renderProducts(){
  const container=document.getElementById("products-container");
  container.innerHTML="";
  products.forEach(p=>{
    container.innerHTML+=`
      <div class="product-card">
        <img src="${p.image}" alt="${p.name}">
        <div class="info">
          <h3>${p.name}</h3>
          <p>$${p.price.toFixed(2)}</p>
          <button onclick="addToCart(${p.id})">Kosárba</button>
        </div>
      </div>`;
  });
}

function addToCart(id){
  const prod=products.find(p=>p.id===id);
  const exists=cart.find(i=>i.id===id);
  if(exists) exists.qty++;
  else cart.push({...prod,qty:1});
  updateCart();
}

function updateCart(){
  let total=0;
  document.getElementById("cart-items").innerHTML="";
  cart.forEach(item=>{
    total+=item.qty*item.price;
    document.getElementById("cart-items").innerHTML+=
      `<p>${item.name} x ${item.qty} = $${(item.qty*item.price).toFixed(2)}</p>`;
  });
  document.getElementById("cart-total").innerText=total.toFixed(2);
  document.getElementById("cart-count").innerText=cart.reduce((a,b)=>a+b.qty,0);
}

function toggleCart(){
  document.getElementById("cart").classList.toggle("open");
}

const stripe = Stripe("YOUR_STRIPE_PUBLIC_KEY");

document.getElementById("checkout-button")
.addEventListener("click",()=>{
  fetch("/create-checkout-session", {
    method:"POST",
    headers:{"Content-Type":"application/json"},
    body:JSON.stringify({items:cart})
  })
  .then(res=>res.json())
  .then(data=>stripe.redirectToCheckout({sessionId:data.id}))
  .catch(err=>console.error(err));
});

renderProducts();const express=require("express");
const app=express();
const stripe=require("stripe")("YOUR_STRIPE_SECRET_KEY");
app.use(express.json());
app.use(express.static("./"));

app.post("/create-checkout-session",async(req,res)=>{
  const session=await stripe.checkout.sessions.create({
    payment_method_types:["card"],
    line_items:req.body.items.map(i=>({
      price_data:{
        currency:"usd",
        product_data:{name:i.name},
        unit_amount:Math.round(i.price*100)
      },
      quantity:i.qty
    })),
    mode:"payment",
    success_url:"https://YOURDOMAIN.com/success",
    cancel_url:"https://YOURDOMAIN.com/cancel"
  });
  res.json({id:session.id});
});

app.listen(4242,()=>console.log("Server running on 4242"));
