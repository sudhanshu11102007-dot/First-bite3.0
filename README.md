<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>First Bite | Restaurant PDF Code</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
<style>
    body{margin:0;font-family: 'Segoe UI', Arial, sans-serif;background:#f8f8f8}
    header{background: linear-gradient(rgba(0,0,0,0.6), rgba(0,0,0,0.6)), url('https://images.unsplash.com/photo-1600891964599-f61ba0e24092') center/cover;
    height:100vh;color:white;text-align:center;display:flex;flex-direction:column;justify-content:center;position:relative}
    .lang{position:absolute;top:20px;right:20px}
    .lang button{padding:8px 14px;border:none;border-radius:20px;margin:2px;cursor:pointer; font-weight:bold}
    .btn{background:#ff5722;color:white;padding:14px 30px;margin:10px;border-radius:30px;text-decoration:none;display:inline-block; transition: 0.3s;}
    section{padding:60px 20px;max-width:1100px;margin:auto}
    h2{text-align:center;color:#ff5722; font-size: 2rem;}
    .menu{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:20px}
    .card{background:white;padding:20px;border-radius:15px;box-shadow:0 5px 15px rgba(0,0,0,.1); text-align: center;}
    .price{color:#ff5722;font-weight:bold; font-size: 1.2rem;}
    .qr-section { text-align: center; background: #fff; padding: 40px; border-radius: 20px; box-shadow: 0 4px 10px rgba(0,0,0,0.1); }
    #qrcode { display: flex; justify-content: center; margin-top: 20px; }
    footer{background:#222;color:white;text-align:center;padding:40px 20px}
    .whatsapp{position:fixed;bottom:20px;right:20px;background:#25d366;color:white;padding:15px 18px;border-radius:50%;font-size:24px;text-decoration:none;}
</style>
<script>
    function setLang(l){ document.querySelectorAll('[data-en]').forEach(e=>{ e.innerText=e.getAttribute('data-'+l); }); }
    window.onload = function() { new QRCode(document.getElementById("qrcode"), { text: window.location.href, width: 150, height: 150 }); };
</script>
</head>
<body>
<header>
    <div class="lang"><button onclick="setLang('en')">EN</button><button onclick="setLang('hi')">हिंदी</button></div>
    <h1 style="font-size: 4rem; margin:0;" data-en="FIRST BITE" data-hi="फर्स्ट बाइट">FIRST BITE</h1>
    <p style="font-size: 1.5rem;" data-en="Fresh • Tasty • Hygienic Food" data-hi="ताज़ा • स्वादिष्ट • स्वच्छ भोजन"></p>
    <div class="btns">
        <a href="#menu" class="btn" data-en="View Menu" data-hi="मेन्यू देखें">View Menu</a>
        <a href="https://wa.me/91XXXXXXXXXX" class="btn" data-en="Order on WhatsApp" data-hi="व्हाट्सऐप से ऑर्डर करें">Order on WhatsApp</a>
    </div>
</header>
<section id="menu">
    <h2 data-en="Our Delicious Menu" data-hi="हमारा स्वादिष्ट मेन्यू">Our Delicious Menu</h2>
    <div class="menu">
        <div class="card"><h3>Veg Thali</h3><p class="price">₹120</p></div>
        <div class="card"><h3>Chicken Curry</h3><p class="price">₹180</p></div>
        <div class="card"><h3>Paneer Butter Masala</h3><p class="price">₹150</p></div>
        <div class="card"><h3>Chowmein</h3><p class="price">₹70</p></div>
    </div>
</section>
<section><div class="qr-section"><h2 data-en="Scan for Digital Menu" data-hi="डिजिटल मेन्यू के लिए स्कैन करें"></h2><div id="qrcode"></div></div></section>
<footer><p>© 2025 First Bite Restaurant | Nayagaon, Bihar</p></footer>
<a class="whatsapp" href="https://wa.me/91XXXXXXXXXX">💬</a>
</body>
</html>
