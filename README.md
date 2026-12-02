<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>RAYAN Fruit Delivery Dubai</title>
    <style>
        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background: #f8faf5;
            color: #26352b;
        }

        header {
            background: #176b45;
            color: white;
            padding: 25px;
            text-align: center;
        }

        nav {
            background: white;
            padding: 18px;
            text-align: center;
        }

        nav a {
            margin: 12px;
            color: #176b45;
            text-decoration: none;
            font-weight: bold;
        }

        .hero {
            text-align: center;
            padding: 75px 20px;
            background: #e7f4e9;
        }

        .hero h1 {
            font-size: 38px;
            color: #176b45;
        }

        button {
            background: #176b45;
            color: white;
            border: none;
            padding: 14px 28px;
            border-radius: 8px;
            cursor: pointer;
        }

        .products {
            padding: 40px 20px;
            text-align: center;
        }

        .product {
            display: inline-block;
            background: white;
            padding: 25px;
            margin: 12px;
            border-radius: 12px;
            width: 220px;
        }

        footer {
            background: #176b45;
            color: white;
            padding: 25px;
            text-align: center;
        }
    </style>
</head>

<body>

<header>
    <h1>RAYAN</h1>
    <p>Fresh Fruits & Vegetables Delivery in Dubai</p>
</header>

<nav>
    <a href="#">Home</a>
    <a href="#products">Products</a>
    <a href="#contact">Contact</a>

    <select id="language" onchange="changeLanguage()">
        <option value="en">English</option>
        <option value="fa">فارسی</option>
        <option value="ar">العربية</option>
    </select>
</nav>

<section class="hero">
    <h1 id="welcome">Freshness Delivered to Your Door</h1>
    <p id="description">The best fresh fruits and vegetables in Dubai.</p>
    <button id="shop" onclick="location.href='#products'">
        Shop Now
    </button>
</section>

<section class="products" id="products">
    <h2>Our Products</h2>

    <div class="product">
        <h2>🍎</h2>
        <h3>Fresh Apples</h3>
        <p>10 AED / kg</p>
        <button onclick="order('Fresh Apples')">Order</button>
    </div>

    <div class="product">
        <h2>🍌</h2>
        <h3>Fresh Bananas</h3>
        <p>7 AED / kg</p>
        <button onclick="order('Fresh Bananas')">Order</button>
    </div>

    <div class="product">
        <h2>🍊</h2>
        <h3>Fresh Oranges</h3>
        <p>8 AED / kg</p>
        <button onclick="order('Fresh Oranges')">Order</button>
    </div>
</section>

<footer id="contact">
    <h3>RAYAN FRUIT DELIVERY</h3>
    <p>Fresh Products, Delivered with Care.</p>
    <p>Dubai, United Arab Emirates</p>
</footer>

<script>
function order(product) {
    alert("You selected: " + product);
}

function changeLanguage() {
    const lang = document.getElementById("language").value;

    const content = {
        en: {
            welcome: "Freshness Delivered to Your Door",
            description: "The best fresh fruits and vegetables in Dubai.",
            shop: "Shop Now"
        },
        fa: {
            welcome: "تازگی را در خانه تحویل بگیرید",
            description: "بهترین میوه و سبزیجات تازه در دبی",
            shop: "خرید کنید"
        },
        ar: {
            welcome: "الطازج حتى باب منزلك",
            description: "أفضل الفواكه والخضروات الطازجة في دبي",
            shop: "تسوق الآن"
        }
    };

    document.getElementById("welcome").textContent = content[lang].welcome;
    document.getElementById("description").textContent = content[lang].description;
    document.getElementById("shop").textContent = content[lang].shop;

    document.body.dir = lang === "en" ? "ltr" : "rtl";
}
</script>

</body>
</html>
