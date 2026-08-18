## Hi there 👋

<!--
**DavisRvDetailing/DavisRvDetailing** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Davis RV Detailing | Mobile RV & Auto Spa | Angel Fire, NM</title>
    <style>
        :root {
            --primary: #0077b6;
            --secondary: #00b4d8;
            --dark: #1d3557;
            --light: #f8f9fa;
            --white: #ffffff;
            --text: #333333;
            --gray-border: #dee2e6;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: var(--light);
            color: var(--text);
            line-height: 1.6;
        }

        header {
            background: var(--white);
            padding: 15px 5%;
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-weight: 700;
            font-size: 1.5rem;
            color: var(--dark);
        }

        .logo span {
            color: var(--primary);
        }

        nav a {
            text-decoration: none;
            color: var(--dark);
            margin-left: 20px;
            font-weight: 600;
            transition: color 0.3s;
        }

        nav a:hover {
            color: var(--primary);
        }

        .hero {
            background: linear-gradient(rgba(29, 53, 87, 0.85), rgba(29, 53, 87, 0.85)), url('https://unsplash.com') no-repeat center center/cover;
            height: 75vh;
            color: var(--white);
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 0 20px;
            margin-top: 60px;
        }

        .hero h1 {
            font-size: 3rem;
            margin-bottom: 15px;
            font-weight: 800;
        }

        .hero p {
            font-size: 1.25rem;
            max-width: 600px;
            margin-bottom: 30px;
        }

        .cta-btn {
            background-color: var(--secondary);
            color: var(--white);
            padding: 12px 30px;
            border-radius: 5px;
            text-decoration: none;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 1px;
            transition: background 0.3s, transform 0.2s;
        }

        .cta-btn:hover {
            background-color: var(--primary);
            transform: translateY(-2px);
        }

        .section {
            padding: 80px 10%;
            text-align: center;
        }

        .section-title {
            font-size: 2.2rem;
            color: var(--dark);
            margin-bottom: 40px;
            position: relative;
        }

        .section-title::after {
            content: '';
            display: block;
            width: 60px;
            height: 3px;
            background: var(--primary);
            margin: 10px auto 0;
        }

        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 25px;
            margin-bottom: 20px;
        }

        .service-card {
            background: var(--white);
            padding: 25px;
            border-radius: 8px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.05);
            transition: transform 0.3s;
        }

        .service-card:hover {
            transform: translateY(-5px);
        }

        .service-card h3 {
            color: var(--dark);
            margin-bottom: 12px;
            font-size: 1.2rem;
        }

        .service-card p {
            font-size: 0.95rem;
            color: #666;
        }

        /* Pricing Table Styling */
        .table-responsive {
            overflow-x: auto;
            margin: 20px auto 40px auto;
            background: var(--white);
            border-radius: 8px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.05);
        }

        table {
            width: 100%;
            border-collapse: collapse;
            text-align: left;
            min-width: 800px;
        }

        th, td {
            padding: 15px 20px;
            border-bottom: 1px solid var(--gray-border);
        }

        th {
            background-color: var(--dark);
            color: var(--white);
            font-weight: 600;
            text-transform: uppercase;
            font-size: 0.9rem;
            letter-spacing: 0.5px;
        }

        tr:last-child td {
            border-bottom: none;
        }

        tr:nth-child(even) {
            background-color: #fcfcfc;
        }

        .vehicle-type {
            font-weight: 700;
            color: var(--dark);
        }

        .pricing-notes {
            max-width: 900px;
            margin: 0 auto;
            text-align: left;
            background: #fff3cd;
            border-left: 5px solid #ffc107;
            padding: 20px;
            border-radius: 4px;
            color: #664d03;
        }

        .pricing-notes h4 {
            margin-bottom: 8px;
            font-size: 1.1rem;
        }

        .pricing-notes ul {
            margin-left: 20px;
            font-size: 0.95rem;
        }

        .maintenance-banner {
            max-width: 900px;
            margin: 20px auto 0 auto;
            background: #d1e7dd;
            border-left: 5px solid #198754;
            padding: 15px 20px;
            border-radius: 4px;
            color: #0f5132;
            text-align: left;
            font-weight: 600;
        }

        .info-box {
            background: var(--dark);
            color: var(--white);
            border-radius: 8px;
            padding: 40px;
            max-width: 800px;
            margin: 0 auto;
        }

        .info-box h3 {
            margin-bottom: 15px;
            color: var(--secondary);
        }

        .contact-container {
            max-width: 600px;
            margin: 0 auto;
            background: var(--white);
            padding: 40px;
            border-radius: 8px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.05);
            text-align: left;
        }

        .form-group {
            margin-bottom: 20px;
        }

        .form-group label {
            display: block;
            margin-bottom: 5px;
            font-weight: 600;
            color: var(--dark);
        }

        .form-group input, .form-group textarea, .form-group select {
            width: 100%;
            padding: 10px;
            border: 1px solid #ccc;
            border-radius: 4px;
            font-size: 1rem;
        }

        .submit-btn {
            background-color: var(--primary);
            color: var(--white);
            border: none;
            padding: 12px 20px;
            width: 100%;
            font-size: 1rem;
            font-weight: 700;
            border-radius: 4px;
            cursor: pointer;
            transition: background 0.3s;
        }

        .submit-btn:hover {
            background-color: var(--dark);
        }

        .direct-links {
            text-align: center;
            margin-top: 30px;
        }

        .direct-links a {
            color: var(--primary);
            text-decoration: none;
            margin: 0 15px;
            font-weight: bold;
        }

        footer {
            background: var(--dark);
            color: rgba(255,255,255,0.7);
            text-align: center;
            padding: 20px;
            font-size: 0.9rem;
        }

        @media (max-width: 992px) {
            .section { padding: 60px 5%; }
        }

        @media (max-width: 768px) {
            header { flex-direction: column; }
            nav { margin-top: 15px; }
            .hero h1 { font-size: 2.2rem; }
            .hero p { font-size: 1.1rem; }
        }
    </style>
</head>
<body>

    <header>
        <div class="logo">Davis <span>RV Detailing</span></div>
        <nav>
            <a href="#services">Services</a>
            <a href="#pricing">Pricing</a>
            <a href="#about">About</a>
            <a href="#book">Book Now</a>
        </nav>
    </header>

    <section class="hero">
        <h1>Your Mobile RV Spa – We Come to You!</h1>
        <p>Bringing back that flawless, showroom shine directly to your campsite, home, or storage lot in Angel Fire, NM.</p>
        <a href="#book" class="cta-btn">Get A Free Quote</a>
    </section>

    <section id="services" class="section">
        <h2 class="section-title">Professional Care Packages</h2>
        <div class="services-grid">
            <div class="service-card">
                <h3>Exterior Wash</h3>
                <p>Complete removal of stubborn bugs, hard road grime, and streaks to preserve your clear coat finishes safely.</p>
            </div>
            <div class="service-card">
                <h3>Wash &amp; Hand Wax</h3>
                <p>Premium exterior decontamination finish topped with hand-applied wax for long-lasting UV barrier protections.</p>
            </div>
            <div class="service-card">
                <h3>Interior Detail</h3>
                <p>Deep vacuuming, hard surface sanitization, and conditioning treatments to keep your cabin looking pristine.</p>
            </div>
            <div class="service-card">
                <h3>Full Exterior/Interior</h3>
                <p>The ultimate bumper-to-bumper detailing package restoring absolute cosmetic perfection inside and out.</p>
            </div>
        </div>
    </section>

