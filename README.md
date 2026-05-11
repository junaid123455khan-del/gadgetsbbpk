<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>gadgets.bb.pk</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
body{
  margin:0;
  font-family:Arial;
  background:#f4f4f4;
}

header{
  background:black;
  color:white;
  padding:15px;
  text-align:center;
  position:sticky;
  top:0;
}

.hero{
  background:url('https://images.unsplash.com/photo-1519389950473-47ba0277781c') center/cover;
  height:280px;
  display:flex;
  justify-content:center;
  align-items:center;
  color:white;
  text-align:center;
}

.hero h2{
  background:rgba(0,0,0,0.6);
  padding:15px;
  border-radius:10px;
}

.controls{
  display:flex;
  gap:10px;
  justify-content:center;
  padding:10px;
  flex-wrap:wrap;
}

input, select{
  padding:10px;
}

.products{
  display:flex;
  flex-wrap:wrap;
  justify-content:center;
  padding:20px;
}

.card{
  background:white;
  width:240px;
  margin:10px;
  border-radius:10px;
  overflow:hidden;
  box-shadow:0 0 10px rgba(0,0,0,0.2);
  text-align:center;
}

.card img{
  width:100%;
  height:150px;
  object-fit:cover;
}

.price{color:green;font-weight:bold;}

button{
  background:black;
  color:white;
  border:none;
  padding:10px;
  margin:5px;
  cursor:pointer;
  width:90%;
}

button:hover{background:gray;}

#cartBox{
  position:fixed;
  right:10px;
  top:80px;
  width:260px;
  background:white;
  padding:10px;
  box-shadow:0 0 10px rgba(0,0,0,0.3);
}

#adminOverlay{
  display:none;
  position:fixed;
  top:0;
  left:0;
  width:100%;
  height:100%;
  background:#111;
  color:white;
  z-index:9999;
  overflow:auto;
}

.adminBox{
  background:#222;
  padding:15px;
  margin:10px;
  border-radius:10px;
}

.table{
  width:100%;
  border-collapse:collapse;
  background:#222;
}

.table th,.table td{
  border:1px solid #444;
  padding:8px;
  text-align:center;
}

footer{
  background:black;
  color:white;
  text-align:center;
  padding:10px;
}
</style>
</head>

<body>

<header>
  <h1>gadgets.bb.pk</h1>
  <p>Pakistan No.1 Gadget Store</p>
  <button onclick="openAdmin()">Admin Dashboard</button>
</header>

<div class="hero">
  <h2>Latest Tech & Gadgets in Pakistan</h2>
</div>

<div class="controls">
  <input id="search" placeholder="Search products" onkeyup="render()">
</div>

<div id="cartBox">
  <h3>🛒 Cart</h3>
  <div id="cartItems"></div>
  <p><b>Total: Rs <span id="total">0</span></b></p>
  <button onclick="checkout()">Place Order</button>
</div>

<!-- ADMIN DASHBOARD -->
<div id="adminOverlay">

  <div class="adminBox">
    <h2>Admin Dashboard</h2>
    <button onclick="closeAdmin()" style="background:red">Close</button>
  </div>

  <div class="adminBox">
    <h3>Add Product</h3>
    <input id="pname" placeholder="Name">
    <input id="pprice" placeholder="Price">
    <input type="file" id="pimgFile">
    <button onclick="addProduct()">Add</button>
  </div>

  <div class="adminBox">
    <h3>Edit Product</h3>
    <input id="editIndex" placeholder="Product Index">
    <input id="editName" placeholder="New Name">
    <input id="editPrice" placeholder="New Price">
    <button onclick="editProduct()">Update</button>
  </div>

  <div class="adminBox">
    <h3>Orders</h3>
    <p id="orderBox"></p>
  </div>

  <div class="adminBox">
    <h3>Products</h3>
    <table class="table">
      <thead>
        <tr><th>#</th><th>Name</th><th>Price</th><th>Action</th></tr>
      </thead>
      <tbody id="adminTable"></tbody>
    </table>
  </div>

</div>

<div class="products" id="products"></div>

<footer>
  © 2026 gadgets.bb.pk
</footer>

<script>

let products = JSON.parse(localStorage.getItem("products")) || [
  {name:"Wireless Earbuds", price:6999, img:"https://images.unsplash.com/photo-1588423771073-b8903fbb85b5"},
  {name:"Gaming Keyboard", price:12500, img:"https://images.unsplash.com/photo-1511467687858-23d96c32e4ae"}
];

let cart=[];
let orders = JSON.parse(localStorage.getItem("orders")) || [];

function save(){
  localStorage.setItem("products",JSON.stringify(products));
}

function saveOrders(){
  localStorage.setItem("orders",JSON.stringify(orders));
}

function render(){
  let s=document.getElementById("search").value.toLowerCase();
  let box=document.getElementById("products");
  box.innerHTML="";

  products.filter(p=>p.name.toLowerCase().includes(s)).forEach((p,i)=>{
    box.innerHTML+=`
    <div class='card'>
      <img src='${p.img}'>
      <h3>${p.name}</h3>
      <p class='price'>Rs ${p.price}</p>
      <button onclick="add(${i})">Add</button>
    </div>`;
  });

  updateAdmin();
}

function add(i){
  cart.push(products[i]);
  updateCart();
}

function updateCart(){
  let box=document.getElementById("cartItems");
  let total=0;
  box.innerHTML="";

  cart.forEach(c=>{
    box.innerHTML+=`<p>${c.name} Rs ${c.price}</p>`;
    total+=c.price;
  });

  document.getElementById("total").innerText=total;
}

function checkout(){
  let orderId = "ORD" + Math.floor(Math.random()*1000000);
  let total=0;
  let msg="Order ID: "+orderId+"%0A";

  cart.forEach(c=>{
    msg+=c.name+" Rs "+c.price+"%0A";
    total+=c.price;
  });

  msg+="%0ATotal: Rs "+total;
  msg+="%0A%0APayment Options:%0AJazzCash: 03XX-XXXXXXX%0AEasypaisa: 03XX-XXXXXXX";

  orders.push({id:orderId,total:total,items:cart});
  saveOrders();

  window.open("https://wa.me/923143911065?text="+msg);
}

function openAdmin(){
  let pass=prompt("Admin Password:");
  if(pass=="Junaid@3455"){
    document.getElementById("adminOverlay").style.display="block";
    updateAdmin();
  }
}

function closeAdmin(){
  document.getElementById("adminOverlay").style.display="none";
}

function addProduct(){
  let name=document.getElementById("pname").value;
  let price=parseInt(document.getElementById("pprice").value);
  let file=document.getElementById("pimgFile").files[0];

  let reader=new FileReader();
  reader.onload=function(e){
    products.push({name:name,price:price,img:e.target.result});
    save();
    render();
  }
  reader.readAsDataURL(file);
}

function editProduct(){
  let i=document.getElementById("editIndex").value;
  products[i].name=document.getElementById("editName").value;
  products[i].price=parseInt(document.getElementById("editPrice").value);
  save();
  render();
}

function deleteProduct(i){
  products.splice(i,1);
  save();
  render();
}

function updateAdmin(){
  let table=document.getElementById("adminTable");
  table.innerHTML="";

  products.forEach((p,i)=>{
    table.innerHTML+=`
      <tr>
        <td>${i}</td>
        <td>${p.name}</td>
        <td>${p.price}</td>
        <td><button onclick="deleteProduct(${i})" style='background:red'>Delete</button></td>
      </tr>
    `;
  });

  document.getElementById("orderBox").innerText=orders.length + " orders";
}

render();

</script>

</body>
</html>
