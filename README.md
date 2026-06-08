# coolweb.com
info about cool_guy5881
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Cool_Guy5881 Official Store</title>

<style>
body{
    margin:0;
    font-family:Arial,sans-serif;
    background:#111;
    color:white;
    text-align:center;
}

header{
    background:linear-gradient(45deg,#000,#222);
    padding:60px 20px;
}

h1{
    font-size:4rem;
    margin:0;
}

.subtitle{
    font-size:1.3rem;
    color:#ccc;
}

.btn{
    display:inline-block;
    margin-top:20px;
    padding:15px 30px;
    background:white;
    color:black;
    text-decoration:none;
    border-radius:10px;
    font-weight:bold;
}

.products{
    padding:50px 20px;
}

.product-grid{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:20px;
    max-width:1200px;
    margin:auto;
}

.card{
    background:#1c1c1c;
    padding:20px;
    border-radius:20px;
}

.card img{
    width:100%;
    border-radius:15px;
}

.card h3{
    margin-top:15px;
}

.stats{
    padding:50px 20px;
    background:#181818;
}

.counter{
    font-size:3rem;
    font-weight:bold;
}

footer{
    padding:30px;
    background:black;
    color:#888;
}
</style>
</head>

<body>

<header>
<h1>😎 COOL_GUY5881</h1>
<p class="subtitle">Official Merch Store</p>

<a class="btn"
href="https://www.youtube.com/@Cool_guy5881">
Visit YouTube
</a>
</header>

<section class="products">
<h2>Featured Merch</h2>

<div class="product-grid">

<div class="card">
<img src="plushie.png" alt="Plushie">
<h3>Cool_Guy5881 Plushie</h3>
<p>Soft Roblox-style collectible plush.</p>
</div>

<div class="card">
<img src="hoodie.png" alt="Hoodie">
<h3>Official Hoodie</h3>
<p>Stay Cool Hoodie.</p>
</div>

<div class="card">
<img src="shirt.png" alt="Shirt">
<h3>Gaming Shirt</h3>
<p>Perfect for Roblox fans.</p>
</div>

</div>
</section>

<section class="stats">
<h2>Live Subscriber Goal</h2>

<div class="counter" id="subCount">
Loading...
</div>

<p>Join the Cool Crew!</p>
</section>

<footer>
© 2026 Cool_Guy5881 Official Store
</footer>

<script>
let fakeSubs = 5881;
document.getElementById("subCount").innerHTML =
fakeSubs.toLocaleString() + " Subscribers";
</script>

</body>
</html>