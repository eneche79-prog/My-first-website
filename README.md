# My-first-website


<!DOCTYPE html>

<html lang="en">

<head>

    <meta charset="UTF-8">

    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>My First Website</title>

    <style>

        body {

            margin: 0;

            font-family: Arial, sans-serif;

            background: #f4f7fb;

            color: #222;

            text-align: center;

        }

        header {

            background: #123c69;

            color: white;

            padding: 25px;

        }

        nav {

            background: #092747;

            padding: 15px;

        }

        nav a {

            color: white;

            text-decoration: none;

            margin: 12px;

        }

        section {

            padding: 45px 20px;

        }

        .welcome {

            background: #dcecff;

        }

        button {

            background: #123c69;

            color: white;

            padding: 13px 25px;

            border: none;

            border-radius: 6px;

            cursor: pointer;

        }

        footer {

            background: #123c69;

            color: white;

            padding: 20px;

        }

    </style>

</head>

<body>

<header>

    <h1>Welcome to My Website</h1>

    <p>My First Website Built with GitHub</p>

</header>

<nav>

    <a href="#home">Home</a>

    <a href="#about">About</a>

    <a href="#services">Services</a>

    <a href="#contact">Contact</a>

</nav>

<section class="welcome" id="home">

    <h2>Hello, Welcome!</h2>

    <p>This is my first website. I am learning web development.</p>

    <button onclick="alert('Welcome to my website!')">

        Click Me

    </button>

</section>

<section id="about">

    <h2>About Us</h2>

    <p>We are learning how to create beautiful websites online.</p>

</section>

<section id="services">

    <h2>Our Services</h2>

    <p>Website Design | Technology | Digital Services</p>

</section>

<section id="contact">

    <h2>Contact Us</h2>

    <p>Email: yourname@example.com</p>

</section>

<footer>

    <p>Copyright © 2026 My First Website</p>

</footer>

</body>

</html>