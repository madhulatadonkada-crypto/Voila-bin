
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Engineering Partner</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@500;600;700;800;900&family=Inter:wght@400;500;600;700&display=swap');

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    background: #fdfdfb;
    color: #292929;
    font-family: 'Inter', sans-serif;
    overflow-x: hidden;
}

/* NAVBAR */
nav {
    height: 85px;
    padding: 0 6%;
    display: flex;
    align-items: center;
    justify-content: space-between;
    border-bottom: 1px solid #eeeeec;
    animation: fadeDown 1s ease;
}

.logo {
    font-size: 25px;
    font-weight: 800;
    letter-spacing: -2px;
}

.logo span {
    color: #a88cbd;
}

.nav-links {
    display: flex;
    gap: 32px;
    align-items: center;
}

.nav-links a {
    text-decoration: none;
    font-size: 12px;
    font-weight: 600;
    color: #555;
    transition: .3s;
}

.nav-links a:hover {
    color: #a17cb8;
}

.contact {
    background: #a88cbd;
    color: white !important;
    padding: 12px 20px;
    border-radius: 25px;
}

/* HERO */
.hero {
    min-height: 80vh;
    padding: 65px 7% 40px;
    position: relative;
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
}

.hero-content {
    position: relative;
    z-index: 2;
}

.small-text {
    font-size: 10px;
    color: #999;
    letter-spacing: 3px;
    margin-bottom: 22px;
    animation: fadeUp 1s ease;
}

h1 {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: clamp(65px, 9vw, 125px);
    font-weight: 900;
    line-height: .78;
    letter-spacing: -2px;
    text-transform: uppercase;
    color: #b28d91;
}

h1 div {
    overflow: hidden;
    animation: reveal 1s ease both;
}

h1 div:nth-child(2) {
    animation-delay: .15s;
}

h1 div:nth-child(3) {
    animation-delay: .3s;
}

h1 div:nth-child(4) {
    animation-delay: .45s;
}

h1 div:nth-child(5) {
    animation-delay: .6s;
}

.outline {
    color: transparent;
    -webkit-text-stroke: 1.5px #b28d91;
}

/* CODE ANIMATION */
.code-art {
    position: absolute;
    right: 9%;
    top: 110px;
    display: flex;
    align-items: center;
    gap: 15px;
    font-family: monospace;
    font-size: clamp(60px, 8vw, 110px);
    font-weight: 300;
    color: #c6b2d9;
    animation: float 3s ease-in-out infinite;
}

.code-art span {
    display: inline-block;
    animation: rotate 4s ease-in-out infinite;
}

.code-art span:nth-child(2) {
    animation-delay: .4s;
}

.code-art span:nth-child(3) {
    animation-delay: .8s;
}

/* BOTTOM TEXT */
.bottom {
    padding: 30px 7%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    border-top: 1px solid #eee;
}

.bottom p {
    font-size: 12px;
    color: #888;
    line-height: 1.8;
}

.bottom button {
    border: 1px solid #b28d91;
    padding: 13px 25px;
    border-radius: 25px;
    background: transparent;
    color: #9d777b;
    cursor: pointer;
    transition: .3s;
}

.bottom button:hover {
    background: #b28d91;
    color: white;
}

/* ANIMATIONS */
@keyframes fadeDown {
    from {
        opacity: 0;
        transform: translateY(-25px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

@keyframes fadeUp {
    from {
        opacity: 0;
        transform: translateY(25px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

@keyframes reveal {
    from {
        opacity: 0;
        transform: translateY(70px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

@keyframes float {
    0%, 100% {
        transform: translateY(0);
    }
    50% {
        transform: translateY(-20px);
    }
}

@keyframes rotate {
    0%, 100% {
        transform: rotate(0deg);
    }
    50% {
        transform: rotate(12deg);
    }
}

/* MOBILE */
@media(max-width: 700px) {
    nav {
        padding: 0 5%;
    }

    .nav-links {
        gap: 12px;
    }

    .nav-links a {
        font-size: 9px;
    }

    .hero {
        min-height: 75vh;
        padding: 90px 5% 30px;
    }

    h1 {
        font-size: 17vw;
    }

    .code-art {
        right: 8%;
        top: 25px;
        font-size: 40px;
        opacity: .6;
    }

    .bottom {
        gap: 20px;
        flex-wrap: wrap;
    }
}
</style>
</head>

<body>

<nav>
    <div class="logo">V<span>✦</span> ENGINEERING</div>

    <div class="nav-links">
        <a href="#home">HOME</a>
        <a href="#about">ABOUT</a>
        <a href="#services">SERVICES</a>
        <a href="#contact" class="contact">LET'S TALK ↗</a>
    </div>
</nav>

<section class="hero" id="home">

    <div class="hero-content">

        <div class="small-text">
            INNOVATION • TECHNOLOGY • ENGINEERING
        </div>

        <h1>
            <div>YOUR</div>
            <div>ENGINEERING</div>
            <div>PARTNER</div>
            <div>FOR</div>
            <div class="outline">THE FUTURE.</div>
        </h1>

    </div>

    <div class="code-art">
        <span>&lt;</span>
        <span>/</span>
        <span>&gt;</span>
    </div>

</section>

<section class="bottom" id="about">

    <p>
        BUILDING IDEAS INTO REALITY.<br>
        ENGINEERING A BETTER TOMORROW.
    </p>

    <button onclick="alert('Welcome to our engineering world!')">
        EXPLORE MORE ↗
    </button>

</section>

</body>
</html>
