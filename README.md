<!DOCTYPE html>
<html>
<head>
    <title>Cafe Management System</title>
    <style>
        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background: #f5e6d3;
        }

        header {
            background: #4b2e1e;
            color: white;
            padding: 20px;
            text-align: center;
        }

        nav {
            background: #8b5e3c;
            padding: 15px;
            text-align: center;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 20px;
            font-size: 17px;
        }

        .home {
            text-align: center;
            padding: 70px 20px;
        }

        .home h1 {
            color: #4b2e1e;
            font-size: 40px;
        }

        .home p {
            font-size: 20px;
            color: #5c4033;
        }

        button {
            background: #4b2e1e;
            color: white;
            padding: 12px 25px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }

        footer {
            background: #4b2e1e;
            color: white;
            text-align: center;
            padding: 15px;
            margin-top: 50px;
        }
    </style>
</head>

<body>

<header>
    <h1>☕ Cafe Management System</h1>
    <p>Welcome to Our Cafe</p>
</header>

<nav>
    <a href="#">Home</a>
    <a href="#">Menu</a>
    <a href="#">About Us</a>
    <a href="#">Contact</a>
    <a href="#">Login</a>
</nav>

<div class="home">
    <h1>Welcome to Our Cafe!</h1>
    <p>Enjoy Delicious Food & Fresh Coffee</p>
    <p>Good Food, Good Mood!</p>

    <button onclick="alert('Welcome to Our Cafe!')">
        Explore Now
    </button>
</div>

<footer>
    <p>© 2026 Cafe Management System</p>
    <p>All Rights Reserved</p>
</footer>

</body>
</html>
