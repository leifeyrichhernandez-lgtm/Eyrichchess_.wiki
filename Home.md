Welcome to the Eyrichchess

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Eyrichchess | Improve. Attack. Win.</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: #101713;
    color: white;
}

/* Navigation */

header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 22px 8%;
    background: #17231c;
}

.logo {
    font-size: 27px;
    font-weight: bold;
    color: #d9b66d;
}

nav a {
    color: white;
    text-decoration: none;
    margin-left: 25px;
    font-size: 15px;
}

nav a:hover {
    color: #d9b66d;
}

/* Homepage */

.hero {
    min-height: 85vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center;
    padding: 40px 20px;
    background: linear-gradient(
        120deg,
        #1c3024,
        #101713
    );
}

.hero h1 {
    font-size: 60px;
    margin-bottom: 20px;
}

.hero h1 span {
    color: #d9b66d;
}

.hero p {
    color: #c3c9c4;
    font-size: 20px;
    margin-bottom: 35px;
    line-height: 1.6;
}

.btn {
    display: inline-block;
    background: #d9b66d;
    color: #101713;
    padding: 16px 35px;
    border: none;
    border-radius: 6px;
    font-size: 16px;
    font-weight: bold;
    cursor: pointer;
    text-decoration: none;
    transition: 0.3s;
}

.btn:hover {
    background: #f0d38f;
    transform: scale(1.05);
}

/* Chess decoration */

.chess-icon {
    font-size: 100px;
    color: #d9b66d;
    margin-bottom: 25px;
}

/* Bottom section */

.features {
    padding: 60px 8%;
    text-align: center;
}

.features h2 {
    font-size: 32px;
    margin-bottom: 35px;
}

.feature-container {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 25px;
}

.feature {
    background: #1c2921;
    padding: 30px;
    border-radius: 10px;
    border: 1px solid #334439;
}

.feature h3 {
    color: #d9b66d;
    margin-bottom: 15px;
}

.feature p {
    color: #b5c0b8;
    line-height: 1.6;
}

/* Footer */

footer {
    text-align: center;
    padding: 25px;
    background: #0b100d;
    color: #9da79f;
}

/* Mobile */

@media(max-width: 600px) {
    header {
        flex-direction: column;
        gap: 20px;
    }

    nav a {
        margin: 8px;
    }

    .hero h1 {
        font-size: 38px;
    }

    .hero p {
        font-size: 16px;
    }
}
</style>
</head>

<body>

<header>

    <div class="logo">♟ Eyrichchess</div>

    <nav>
        <a href="index.html">Home</a>
        <a href="courses.html">Courses</a>
        <a href="#about">About</a>
    </nav>

</header>

<!-- Main Homepage -->

<section class="hero">

    <div class="chess-icon">♛</div>

    <h1>Improve. <span>Attack.</span> Win.</h1>

    <p>
        Welcome to Eyrichchess.
        <br>
        Master chess, improve your skills
        and dominate the board.
    </p>

    <a href="courses.html" class="btn">
        Explore Courses
    </a>

</section>

<!-- Features -->

<section class="features" id="about">

    <h2>Why Eyrichchess?</h2>

    <div class="feature-container">

        <div class="feature">
            <h3>♟ Improve</h3>
            <p>
                Develop your chess skills with structured
                lessons and professional strategies.
            </p>
        </div>

        <div class="feature">
            <h3>⚔ Attack</h3>
            <p>
                Learn powerful tactics, combinations
                and attacking techniques.
            </p>
        </div>

        <div class="feature">
            <h3>♛ Win</h3>
            <p>
                Turn your knowledge into victories
                and become a stronger chess player.
            </p>
        </div>

    </div>

</section>

<footer>
    © 2026 Eyrichchess. All rights reserved.
    <br><br>
    Improve. Attack. Win.
</footer>

</body>
</html>

