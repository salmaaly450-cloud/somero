<!DOCTYPE html>
<html lang="en" dir="ltr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My First Website</title>
    <!-- Link CSS File -->
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header>
        <h1>Welcome to the store somero❤️</h1>
    </header>

    <main>
        <p>somero made with love❤️🥰</p>
        
    


  
<a href="page2.html" class="btn">Go to the store</a>

<style>
  .btn {
    display: inline-block;
    padding: 10px 20px;
    background-color: #000911;
    color: white;
    text-decoration: none;
    border-radius: 5px;
    font-family: Arial, sans-serif;
  }

  .btn:hover {
    background-color: #0f0f0f;
  }
</style>

<footer>
    
    <p>call,01276305045</p>
</footer>
<link rel="stylesheet" href="https://www.instagram.com/somero_bridal_accessories?igsh=bzZrbzFvMmo2NjAy">


</html>






<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>somero❤️</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: Arial, sans-serif;
        }

        body {
            background-color: #f4f6f9;
        }

        /* 1. Header */
        header {
            background-color: #b1b7c4;
            color: rgb(255, 255, 255);
            padding: 15px 30px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: sticky;
            top: 0;
            z-index: 100;
        }

        header h1 {
            font-size: 22px;
        }

        .cart-status {
            background-color: #0a0800;
            color: white;
            padding: 8px 16px;
            border-radius: 20px;
            font-weight: bold;
            cursor: pointer;
            transition: transform 0.2s;
        }

        .cart-status:hover {
            transform: scale(1.05);
        }

        /* 2. Container */
        .store-container {
            max-width: 1100px;
            margin: 30px auto;
            padding: 0 20px;
        }

        .back-link {
            display: inline-block;
            margin-bottom: 20px;
            color: #1b2a4a;
            text-decoration: none;
            font-weight: bold;
        }

        /* 3. Products Grid */
        .products-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 25px;
        }

        .product-card {
            background: white;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 4px 10px rgba(0,0,0,0.08);
            text-align: center;
            padding: 20px;
            transition: transform 0.2s;
        }

        .product-card:hover {
            transform: translateY(-5px);
        }

        .product-card img {
            width: 100%;
            height: 200px;
            object-fit: cover;
            border-radius: 8px;
        }

        .product-title {
            font-size: 18px;
            margin: 15px 0 10px;
            color: #333;
        }

        .product-price {
            font-size: 20px;
            color: #b12704;
            font-weight: bold;
            margin-bottom: 15px;
        }

        .btn-add-cart {
            width: 100%;
            padding: 12px;
            background-color: #1b2a4a;
            border: none;
            border-radius: 5px;
            color: white;
            font-weight: bold;
            cursor: pointer;
            transition: background 0.3s;
        }

        .btn-add-cart:hover {
            background-color: #2c416e;
        }

        /* 4. Cart Popup Modal Design */
        .cart-modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0, 0, 0, 0.5);
            justify-content: center;
            align-items: center;
            z-index: 1000;
        }

        .cart-content {
            background: white;
            width: 90%;
            max-width: 500px;
            border-radius: 10px;
            padding: 20px;
            position: relative;
            max-height: 80vh;
            overflow-y: auto;
        }

        .cart-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 2px solid #eee;
            padding-bottom: 10px;
            margin-bottom: 15px;
        }

        .close-btn {
            font-size: 24px;
            cursor: pointer;
            color: #888;
        }

        .cart-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 12px;
            padding-bottom: 10px;
            border-bottom: 1px solid #f0f0f0;
        }

        .cart-item-title {
            font-weight: bold;
            font-size: 14px;
        }

        .cart-item-price {
            color: #b12704;
        }

        .remove-btn {
            background: #ff4d4d;
            color: white;
            border: none;
            padding: 4px 8px;
            border-radius: 4px;
            cursor: pointer;
        }

        .total-price {
            font-size: 18px;
            font-weight: bold;
            margin-top: 15px;
            text-align: right;
            color: #1b2a4a;
        }
    </style>
</head>
<body>

    <!-- Header / Navbar -->
    <header>
        <h1>somero❤️ </h1>
        <!-- Click here to open the cart -->
        <div class="cart-status" onclick="toggleCart()">
            🛍️ Cart (<span id="cart-count">0</span>)
        </div>
    </header>

    <div class="store-container">
        <a href="index.html" class="back-link">← Back to Main Page</a>
        <h2 style="margin-bottom: 20px;">✨ Featured Collection</h2>

        <!-- Products Grid -->
        <div class="products-grid">

            <!-- Product 1 -->
            <div class="product-card">
                <img src="images/WhatsApp Image 2026-08-02 at 10.09.38 AM.jpeg">
                <h3 class="product-title"></h3>
                <div class="product-price">$450</div>
                <button class="btn-add-cart" onclick="addToCart()">🛒 Add to Cart</button>
            </div>

            <!-- Product 2 -->
            <div class="product-card">
                <img src="images/WhatsApp Image 2026-08-01 at 7.18.23 PM.jpeg">
                <h3 class="product-title"></h3>
                <div class="product-price">$500</div>
                <button class="btn-add-cart" onclick="addToCart()">🛒 Add to Cart</button>
            </div>

            <!-- Product 3 -->
            <div class="product-card">
                <img src="images/WhatsApp Image 2026-08-01 at 7.18.24 PM (1).jpeg">
                <h3 class="product-title"></h3>
                <div class="product-price">$500</div>
                <button class="btn-add-cart" onclick="addToCart()">🛒 Add to Cart</button>
            </div>

            <!-- Product 4 -->
          <div class="product-card">
                <img src="images/WhatsApp Image 2026-08-03 at 10.47.31 PM.jpeg">
                <h3 class="product-title"></h3>
                <div class="product-price">$550</div>
                <button class="btn-add-cart" onclick="addToCart('golden',550)">🛒 Add to Cart</button>
            </div>
            <div class="product-card">
                <img src="images/WhatsApp Image 2026-08-03 at 2.28.35 PM.jpeg">
                <h3 class="product-title"></h3>
                <div class="product-price">$550</div>
                <button class="btn-add-cart" onclick="addToCart('white',550)">🛒 Add to Cart</button>
            </div>
          <div class="product-card">
              <img src="images/WhatsApp Image 2026-08-03 at 2.30.54 PM.jpeg">
                <h3 class="product-title"></h3>
                <div class="product-price">$550</div>
                <button class="btn-add-cart" onclick="addToCart('',550)">🛒 Add to Cart</button>
            </div>


        </div>
    </div>

    <!-- Cart Popup Modal -->
    <div class="cart-modal" id="cartModal">
        <div class="cart-content">
            <div class="cart-header">
                <h2>Your Cart</h2>
                <span class="close-btn" onclick="toggleCart()">&times;</span>
            </div>
            
            <div id="cart-items-list">
                <p style="text-align: center; color: #777;">Your cart is empty.</p>
            </div>

            <div class="total-price">
                Total: $<span id="total-amount">0.00</span>
            </div>
        </div>
    </div>

    <!-- JavaScript Logic -->
    <script>
        let cart = [];

        // 1. Add item to cart array and refresh UI
        function addToCart(title, price) {
            cart.push({ title: title, price: price });
            updateCartUI();
        }

        // 2. Remove item from cart
        function removeFromCart(index) {
            cart.splice(index, 1);
            updateCartUI();
        }

        // 3. Update cart count, items list, and total amount
        function updateCartUI() {
            document.getElementById('cart-count').textContent = cart.length;

            const listContainer = document.getElementById('cart-items-list');
            const totalElement = document.getElementById('total-amount');

            if (cart.length === 0) {
                listContainer.innerHTML = '<p style="text-align: center; color: #777;">Your cart is empty.</p>';
                totalElement.textContent = '0.00';
                return;
            }

            let html = '';
            let total = 0;

            cart.forEach((item, index) => {
                total += item.price;
                html += `
                    <div class="cart-item">
                        <div>
                            <div class="cart-item-title">${item.title}</div>
                            <div class="cart-item-price">$${item.price.toFixed(2)}</div>
                        </div>
                        <button class="remove-btn" onclick="removeFromCart(${index})">Remove</button>
                    </div>
                `;
            });

            listContainer.innerHTML = html;
            totalElement.textContent = total.toFixed(2);
        }

        // 4. Toggle Cart Modal Display
        function toggleCart() {
            const modal = document.getElementById('cartModal');
            if (modal.style.display === 'flex') {
                modal.style.display = 'none';
            } else {
                modal.style.display = 'flex';
            }
        }
    </script>
</body>
</html>






<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>somero❤️</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: Arial, sans-serif;
        }

        body {
            background-color: #f4f6f9;
        }

        /* 1. Header */
        header {
            background-color: #b1b7c4;
            color: rgb(255, 255, 255);
            padding: 15px 30px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: sticky;
            top: 0;
            z-index: 100;
        }

        header h1 {
            font-size: 22px;
        }

        .cart-status {
            background-color: #0a0800;
            color: white;
            padding: 8px 16px;
            border-radius: 20px;
            font-weight: bold;
            cursor: pointer;
            transition: transform 0.2s;
        }

        .cart-status:hover {
            transform: scale(1.05);
        }

        /* 2. Container */
        .store-container {
            max-width: 1100px;
            margin: 30px auto;
            padding: 0 20px;
        }

        .back-link {
            display: inline-block;
            margin-bottom: 20px;
            color: #1b2a4a;
            text-decoration: none;
            font-weight: bold;
        }

        /* 3. Products Grid */
        .products-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 25px;
        }

        .product-card {
            background: white;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 4px 10px rgba(0,0,0,0.08);
            text-align: center;
            padding: 20px;
            transition: transform 0.2s;
        }

        .product-card:hover {
            transform: translateY(-5px);
        }

        .product-card img {
            width: 100%;
            height: 200px;
            object-fit: cover;
            border-radius: 8px;
        }

        .product-title {
            font-size: 18px;
            margin: 15px 0 10px;
            color: #333;
        }

        .product-price {
            font-size: 20px;
            color: #b12704;
            font-weight: bold;
            margin-bottom: 15px;
        }

        .btn-add-cart {
            width: 100%;
            padding: 12px;
            background-color: #1b2a4a;
            border: none;
            border-radius: 5px;
            color: white;
            font-weight: bold;
            cursor: pointer;
            transition: background 0.3s;
        }

        .btn-add-cart:hover {
            background-color: #2c416e;
        }

        /* 4. Cart Popup Modal Design */
        .cart-modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0, 0, 0, 0.5);
            justify-content: center;
            align-items: center;
            z-index: 1000;
        }

        .cart-content {
            background: white;
            width: 90%;
            max-width: 500px;
            border-radius: 10px;
            padding: 20px;
            position: relative;
            max-height: 80vh;
            overflow-y: auto;
        }

        .cart-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 2px solid #eee;
            padding-bottom: 10px;
            margin-bottom: 15px;
        }

        .close-btn {
            font-size: 24px;
            cursor: pointer;
            color: #888;
        }

        .cart-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 12px;
            padding-bottom: 10px;
            border-bottom: 1px solid #f0f0f0;
        }

        .cart-item-title {
            font-weight: bold;
            font-size: 14px;
        }

        .cart-item-price {
            color: #b12704;
        }

        .remove-btn {
            background: #ff4d4d;
            color: white;
            border: none;
            padding: 4px 8px;
            border-radius: 4px;
            cursor: pointer;
        }

        .total-price {
            font-size: 18px;
            font-weight: bold;
            margin-top: 15px;
            text-align: right;
            color: #1b2a4a;
        }
    </style>
</head>
<body>

    <!-- Header / Navbar -->
    <header>
       
    </header>

    <div class="store-container">
        <a href="index.html" class="back-link">← Back to Main Page</a>
        <h2 style="margin-bottom: 20px;">✨ Featured Collection</h2>

        <!-- Products Grid -->
        <div class="products-grid">

            <!-- Product 1 -->
            <div class="product-card">
                <img src="images/WhatsApp Image 2026-08-03 at 2.30.57 PM.jpeg">
                <h3 class="product-title"></h3>
                <div class="product-price">$750</div>
                <button class="btn-add-cart" onclick="addToCart('rose',750)">🛒 Add to Cart</button>
            </div>

            <!-- Product 2 -->
            <div class="product-card">
                <img src="images/WhatsApp Image 2026-08-03 at 2.30.56 PM.jpeg">
                <h3 class="product-title"></h3>
                <div class="product-price">$550</div>
                <button class="btn-add-cart" onclick="addToCart('rose',550)">🛒 Add to Cart</button>
            </div>

            <!-- Product 3 -->
            <div class="product-card">
                <img src="images/WhatsApp Image 2026-08-03 at 2.30.56 PM (3).jpeg">
                <h3 class="product-title"></h3>
                <div class="product-price">$750</div>
                <button class="btn-add-cart" onclick="addToCart('rose',750)">🛒 Add to Cart</button>
            </div>

            <!-- Product 4 -->
          <div class="product-card">
                <img src="images/WhatsApp Image 2026-08-03 at 2.30.56 PM (2).jpeg">
                <h3 class="product-title"></h3>
                <div class="product-price">$750</div>
                <button class="btn-add-cart" onclick="addToCart('rose',750)">🛒 Add to Cart</button>
            </div>
            <div class="product-card">
                <img src="images/WhatsApp Image 2026-08-03 at 2.30.58 PM.jpeg">
                <h3 class="product-title"></h3>
                <div class="product-price">$700</div>
                <button class="btn-add-cart" onclick="addToCart('rose',700)">🛒 Add to Cart</button>
            </div>
<div class="product-card">
                <img src="images/WhatsApp Image 2026-08-03 at 2.30.56 PM (1).jpeg">
                <h3 class="product-title"></h3>
                <div class="product-price">$750</div>
                <button class="btn-add-cart" onclick="addToCart('rose',750)">🛒 Add to Cart</button>
            </div>


        </div>
    </div>

    <!-- Cart Popup Modal -->
    <div class="cart-modal" id="cartModal">
        <div class="cart-content">
            <div class="cart-header">
                <h2>Your Cart</h2>
                <span class="close-btn" onclick="toggleCart()">&times;</span>
            </div>
            
            <div id="cart-items-list">
                <p style="text-align: center; color: #777;">Your cart is empty.</p>
            </div>

            <div class="total-price">
                Total: $<span id="total-amount">0.00</span>
            </div>
        </div>
    </div>

    <!-- JavaScript Logic -->
    <script>
        

        // 1. Add item to cart array and refresh UI
        function addToCart(title, price) {
            cart.push({ title: title, price: price });
            updateCartUI();
        }

        // 2. Remove item from cart
        function removeFromCart(index) {
            cart.splice(index, 1);
            updateCartUI();
        }

        // 3. Update cart count, items list, and total amount
        function updateCartUI() {
            document.getElementById('cart-count').textContent = cart.length;

            const listContainer = document.getElementById('cart-items-list');
            const totalElement = document.getElementById('total-amount');

            if (cart.length === 0) {
                listContainer.innerHTML = '<p style="text-align: center; color: #777;">Your cart is empty.</p>';
                totalElement.textContent = '0.00';
                return;
            }

            let html = '';
            let total = 0;

            cart.forEach((item, index) => {
                total += item.price;
                html += `
                    <div class="cart-item">
                        <div>
                            <div class="cart-item-title">${item.title}</div>
                            <div class="cart-item-price">$${item.price.toFixed(2)}</div>
                        </div>
                        <button class="remove-btn" onclick="removeFromCart(${index})">Remove</button>
                    </div>
                `;
            });

            listContainer.innerHTML = html;
            totalElement.textContent = total.toFixed(2);
        }

        // 4. Toggle Cart Modal Display
        function toggleCart() {
            const modal = document.getElementById('cartModal');
            if (modal.style.display === 'flex') {
                modal.style.display = 'none';
            } else {
                modal.style.display = 'flex';
            }
        }
    </script>
</body>
</html>









