# <!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Errand Boys NJ</title>

<style>
body {
    font-family: Arial;
    margin: 0;
    background: #111;
    color: white;
}
header {
    background: black;
    color: gold;
    padding: 25px;
    text-align: center;
}
.container {
    padding: 20px;
}
.button {
    display: block;
    background: gold;
    color: black;
    padding: 15px;
    margin: 10px 0;
    text-align: center;
    text-decoration: none;
    border-radius: 5px;
    font-weight: bold;
}
.card {
    background: #1c1c1c;
    padding: 15px;
    margin: 10px 0;
    border-radius: 8px;
}
input, select, textarea {
    width: 100%;
    padding: 10px;
    margin: 8px 0;
    border-radius: 5px;
    border: none;
}
button {
    background: gold;
    border: none;
    padding: 15px;
    width: 100%;
    font-weight: bold;
    border-radius: 5px;
}
#price {
    font-size: 20px;
    color: gold;
}
footer {
    text-align: center;
    padding: 15px;
    background: black;
}
</style>

<script>
function calculatePrice() {
    let service = document.getElementById("service").value;
    let stops = document.getElementById("stops").value;
    let price = 10;

    if (stops > 1) {
        price += (stops - 1) * 5;
    }

    if (service === "custom") {
        document.getElementById("price").innerText = "Custom Quote";
    } else {
        document.getElementById("price").innerText = "$" + price;
    }
}

function sendText() {
    let details = document.getElementById("details").value;
    let service = document.getElementById("service").value;
    let stops = document.getElementById("stops").value;

    let message = `New Order:%0AService: ${service}%0AStops: ${stops}%0ADetails: ${details}`;
    window.location.href = "sms:9089102347?body=" + message;
}
</script>

</head>

<body>

<header>
<h1>ERRAND BOYS</h1>
<p>Fast • Reliable • Local Delivery</p>
</header>

<div class="container">

<a href="tel:9089102347" class="button">📞 Call Now</a>
<a href="sms:9089102347" class="button">💬 Text Direct</a>

<div class="card">
<h2>Services</h2>
<ul>
<li>🍔 Food Pickup</li>
<li>🛒 Grocery Runs</li>
<li>💊 Pharmacy Pickup</li>
<li>📦 Store Errands</li>
<li>⚡ Custom Jobs</li>
</ul>
</div>

<div class="card">
<h2>Book an Errand</h2>

<label>Service</label>
<select id="service" onchange="calculatePrice()">
<option value="delivery">Standard Delivery</option>
<option value="custom">Custom Job</option>
</select>

<label>Number of Stops</label>
<input type="number" id="stops" value="1" min="1" onchange="calculatePrice()">

<label>Details</label>
<textarea id="details" placeholder="What do you need picked up or done?"></textarea>

<p>Estimated Price: <span id="price">$10</span></p>

<button onclick="sendText()">🚀 Submit Order</button>
</div>

<div class="card">
<h2>Service Area</h2>
<p>Brick • Toms River • Nearby Areas</p>
</div>

</div>

<footer>
<p>Text Orders: 908-910-2347</p>
<p>© 2026 Errand Boys NJ</p>
</footer>

</body>
</html>
