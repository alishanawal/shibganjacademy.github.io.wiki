<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>শিবগঞ্জ ইসলামী একাডেমি - একটি আদর্শ শিক্ষা প্রতিষ্ঠান</title>
    <style>
        /* Global Styles */
        :root {
            --primary-color: #2c5f2d;
            --secondary-color: #97bc62;
            --accent-color: #f0c14b;
            --text-color: #333;
            --light-color: #f9f9f9;
            --dark-color: #222;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'SolaimanLipi', 'Siyam Rupali', Arial, sans-serif;
        }
        
        body {
            background-color: var(--light-color);
            color: var(--text-color);
            line-height: 1.6;
        }
        
        .container {
            width: 90%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }
        
        /* Header Styles */
        header {
            background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
            color: white;
            padding: 1rem 0;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
            position: sticky;
            top: 0;
            z-index: 100;
        }
        
        .header-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .logo {
            display: flex;
            align-items: center;
        }
        
        .logo img {
            height: 60px;
            margin-right: 15px;
        }
        
        .logo-text h1 {
            font-size: 1.8rem;
            margin-bottom: 5px;
        }
        
        .logo-text p {
            font-size: 0.9rem;
            opacity: 0.9;
        }
        
        /* Navigation */
        nav ul {
            display: flex;
            list-style: none;
        }
        
        nav ul li {
            margin-left: 20px;
        }
        
        nav ul li a {
            color: white;
            text-decoration: none;
            font-weight: 500;
            font-size: 1.1rem;
            transition: all 0.3s ease;
            padding: 5px 10px;
            border-radius: 4px;
        }
        
        nav ul li a:hover {
            background-color: rgba(255, 255, 255, 0.2);
        }
        
        /* Hero Section */
        .hero {
            height: 80vh;
            background: url('https://images.unsplash.com/photo-1523050854058-8df90110c9f1?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80') no-repeat center center/cover;
            display: flex;
            align-items: center;
            position: relative;
        }
        
        .hero::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.5);
        }
        
        .hero-content {
            position: relative;
            z-index: 2;
            color: white;
            max-width: 600px;
        }
        
        .hero-content h2 {
            font-size: 2.5rem;
            margin-bottom: 20px;
            line-height: 1.3;
        }
        
        .hero-content p {
            font-size: 1.1rem;
            margin-bottom: 30px;
        }
        
        .btn {
            display: inline-block;
            background-color: var(--accent-color);
            color: var(--dark-color);
            padding: 12px 30px;
            border-radius: 4px;
            text-decoration: none;
            font-weight: 600;
            transition: all 0.3s ease;
            border: none;
            cursor: pointer;
        }
        
        .btn:hover {
            background-color: #ddb347;
            transform: translateY(-2px);
        }
        
        /* About Section */
        .about {
            padding: 80px 0;
            background-color: white;
        }
        
        .section-title {
            text-align: center;
            margin-bottom: 50px;
            position: relative;
        }
        
        .section-title h2 {
            font-size: 2.2rem;
            color: var(--primary-color);
            display: inline-block;
            padding-bottom: 10px;
        }
        
        .section-title h2::after {
            content: '';
            position: absolute;
            width: 80px;
            height: 3px;
            background-color: var(--accent-color);
            bottom: 0;
            left: 50%;
            transform: translateX(-50%);
        }
        
        .about-content {
            display: flex;
            align-items: center;
            gap: 40px;
        }
        
        .about-img {
            flex: 1;
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
        }
        
        .about-img img {
            width: 100%;
            height: auto;
            display: block;
            transition: transform 0.5s ease;
        }
        
        .about-img:hover img {
            transform: scale(1.05);
        }
        
        .about-text {
            flex: 1;
        }
        
        .about-text h3 {
            font-size: 1.8rem;
            margin-bottom: 20px;
            color: var(--primary-color);
        }
        
        .about-text p {
            margin-bottom: 15px;
        }
        
        /* Features Section */
        .features {
            padding: 80px 0;
            background-color: var(--light-color);
        }
        
        .features-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
            margin-top: 40px;
        }
        
        .feature-card {
            background-color: white;
            border-radius: 8px;
            padding: 30px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
            transition: transform 0.3s ease, box-shadow 0.3s ease;
            text-align: center;
        }
        
        .feature-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.1);
        }
        
        .feature-icon {
            font-size: 3rem;
            color: var(--primary-color);
            margin-bottom: 20px;
        }
        
        .feature-card h3 {
            font-size: 1.5rem;
            margin-bottom: 15px;
            color: var(--primary-color);
        }
        
        /* Gallery Section */
        .gallery {
            padding: 80px 0;
            background-color: white;
        }
        
        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            margin-top: 40px;
        }
        
        .gallery-item {
            position: relative;
            border-radius: 8px;
            overflow: hidden;
            height: 250px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
        }
        
        .gallery-item img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s ease;
        }
        
        .gallery-item:hover img {
            transform: scale(1.1);
        }
        
        .gallery-overlay {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(44, 95, 45, 0.7);
            display: flex;
            align-items: center;
            justify-content: center;
            opacity: 0;
            transition: opacity 0.3s ease;
        }
        
        .gallery-item:hover .gallery-overlay {
            opacity: 1;
        }
        
        .gallery-overlay i {
            color: white;
            font-size: 2rem;
        }
        
        /* Contact Section */
        .contact {
            padding: 80px 0;
            background-color: var(--light-color);
        }
        
        .contact-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 40px;
            margin-top: 40px;
        }
        
        .contact-info {
            background-color: white;
            padding: 30px;
            border-radius: 8px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
        }
        
        .contact-info h3 {
            font-size: 1.5rem;
            margin-bottom: 20px;
            color: var(--primary-color);
        }
        
        .contact-details {
            margin-bottom: 30px;
        }
        
        .contact-details div {
            display: flex;
            align-items: center;
            margin-bottom: 15px;
        }
        
        .contact-details i {
            font-size: 1.2rem;
            color: var(--primary-color);
            margin-right: 15px;
            width: 20px;
            text-align: center;
        }
        
        .social-links {
            display: flex;
            gap: 15px;
        }
        
        .social-links a {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            width: 40px;
            height: 40px;
            background-color: var(--primary-color);
            color: white;
            border-radius: 50%;
            font-size: 1.2rem;
            transition: all 0.3s ease;
        }
        
        .social-links a:hover {
            background-color: var(--secondary-color);
            transform: translateY(-3px);
        }
        
        .contact-form {
            background-color: white;
            padding: 30px;
            border-radius: 8px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
        }
        
        .form-group {
            margin-bottom: 20px;
        }
        
        .form-group label {
            display: block;
            margin-bottom: 8px;
            font-weight: 500;
        }
        
        .form-group input,
        .form-group textarea {
            width: 100%;
            padding: 12px 15px;
            border: 1px solid #ddd;
            border-radius: 4px;
            font-size: 1rem;
            transition: border-color 0.3s ease;
        }
        
        .form-group input:focus,
        .form-group textarea:focus {
            border-color: var(--primary-color);
            outline: none;
        }
        
        .form-group textarea {
            resize: vertical;
            min-height: 120px;
        }
        
        /* Footer */
        footer {
            background-color: var(--dark-color);
            color: white;
            padding: 50px 0 20px;
        }
        
        .footer-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 30px;
            margin-bottom: 40px;
        }
        
        .footer-col h3 {
            font-size: 1.3rem;
            margin-bottom: 20px;
            position: relative;
            padding-bottom: 10px;
        }
        
        .footer-col h3::after {
            content: '';
            position: absolute;
            left: 0;
            bottom: 0;
            width: 50px;
            height: 2px;
            background-color: var(--accent-color);
        }
        
        .footer-col p {
            margin-bottom: 15px;
            opacity: 0.8;
        }
        
        .footer-links {
            list-style: none;
        }
        
        .footer-links li {
            margin-bottom: 10px;
        }
        
        .footer-links a {
            color: white;
            text-decoration: none;
            opacity: 0.8;
            transition: all 0.3s ease;
        }
        
        .footer-links a:hover {
            opacity: 1;
            padding-left: 5px;
        }
        
        .copyright {
            text-align: center;
            padding-top: 20px;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            opacity: 0.7;
        }
        
        /* Responsive Design */
        @media (max-width: 768px) {
            .header-container {
                flex-direction: column;
                text-align: center;
            }
            
            .logo {
                margin-bottom: 20px;
                justify-content: center;
            }
            
            nav ul {
                flex-direction: column;
                align-items: center;
            }
            
            nav ul li {
                margin: 5px 0;
            }
            
            .hero-content {
                text-align: center;
            }
            
            .about-content {
                flex-direction: column;
            }
            
            .about-img {
                margin-bottom: 30px;
            }
        }
    </style>
    <!-- Font Awesome for icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <!-- Google Fonts for Bengali -->
    <link href="https://fonts.maateen.me/solaiman-lipi/font.css" rel="stylesheet">
</head>
<body>
    <!-- Header Section -->
    <header>
        <div class="container header-container">
            <div class="logo">
                <img src="https://via.placeholder.com/60x60" alt="শিবগঞ্জ ইসলামী একাডেমি লোগো">
                <div class="logo-text">
                    <h1>শিবগঞ্জ ইসলামী একাডেমি</h1>
                    <p>জ্ঞানই শক্তি, শিক্ষাই আলো</p>
                </div>
            </div>
            <nav>
                <ul>
                    <li><a href="#home">হোম</a></li>
                    <li><a href="#about">আমাদের সম্পর্কে</a></li>
                    <li><a href="#features">সুবিধাসমূহ</a></li>
                    <li><a href="#gallery">গ্যালারি</a></li>
                    <li><a href="#contact">যোগাযোগ</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="container">
            <div class="hero-content">
                <h2>শিবগঞ্জ ইসলামী একাডেমিতে আপনাকে স্বাগতম</h2>
                <p>আমরা শিক্ষা ও নৈতিক মূল্যবোধের সমন্বয়ে একটি আদর্শ প্রজন্ম গড়ে তোলার লক্ষ্যে কাজ করছি। আমাদের প্রতিষ্ঠানে আধুনিক শিক্ষার পাশাপাশি ইসলামী শিক্ষা ও মূল্যবোধের চর্চা করা হয়।</p>
                <a href="#contact" class="btn">আমাদের সাথে যোগাযোগ করুন</a>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section class="about" id="about">
        <div class="container">
            <div class="section-title">
                <h2>আমাদের সম্পর্কে</h2>
            </div>
            <div class="about-content">
                <div class="about-img">
                    <img src="https://images.unsplash.com/photo-1523240795612-9a054b0db644?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80" alt="শিবগঞ্জ ইসলামী একাডেমি">
                </div>
                <div class="about-text">
                    <h3>একটি আদর্শ শিক্ষা প্রতিষ্ঠান</h3>
                    <p>শিবগঞ্জ ইসলামী একাডেমি ১৯৯৫ সালে প্রতিষ্ঠিত একটি স্বনামধন্য শিক্ষা প্রতিষ্ঠান। আমরা শিক্ষার্থীদেরকে আধুনিক শিক্ষার পাশাপাশি ইসলামী আদর্শ ও নৈতিক মূল্যবোধে শিক্ষিত করে গড়ে তুলতে প্রতিশ্রুতিবদ্ধ।</p>
                    <p>আমাদের প্রতিষ্ঠানে অভিজ্ঞ ও প্রশিক্ষিত শিক্ষকমণ্ডলী দ্বারা শিক্ষাদান করা হয়। আমরা শুধুমাত্র পাঠ্যবইয়ের জ্ঞানই নয়, বরং জীবনবোধ ও চরিত্র গঠনের উপর বিশেষ গুরুত্ব দেই।</p>
                    <p>আমাদের লক্ষ্য হল এমন প্রজন্ম গড়ে তোলা যারা জ্ঞান-বিজ্ঞানে সমৃদ্ধ হবে এবং নৈতিক মূল্যবোধে বলীয়ান হবে।</p>
                    <a href="#features" class="btn">আমাদের সুবিধাসমূহ</a>
                </div>
            </div>
        </div>
    </section>

    <!-- Features Section -->
    <section class="features" id="features">
        <div class="container">
            <div class="section-title">
                <h2>আমাদের বিশেষ সুবিধাসমূহ</h2>
            </div>
            <div class="features-grid">
                <div class="feature-card">
                    <div class="feature-icon">
                        <i class="fas fa-book-open"></i>
                    </div>
                    <h3>আধুনিক পাঠ্যক্রম</h3>
                    <p>জাতীয় শিক্ষাক্রমের পাশাপাশি ইসলামী শিক্ষার সমন্বয়ে আমাদের পাঠ্যক্রম প্রণয়ন করা হয়েছে।</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">
                        <i class="fas fa-user-graduate"></i>
                    </div>
                    <h3>প্রশিক্ষিত শিক্ষক</h3>
                    <p>অভিজ্ঞ ও প্রশিক্ষিত শিক্ষকমণ্ডলী দ্বারা শিক্ষাদান করা হয় যারা শিক্ষার্থীদের প্রতি বিশেষ যত্নবান।</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">
                        <i class="fas fa-laptop"></i>
                    </div>
                    <h3>প্রযুক্তি সমৃদ্ধ শ্রেণিকক্ষ</h3>
                    <p>আধুনিক প্রযুক্তি সমৃদ্ধ শ্রেণিকক্ষে মাল্টিমিডিয়া প্রজেক্টর ও কম্পিউটার ল্যাব সুবিধা রয়েছে।</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">
                        <i class="fas fa-mosque"></i>
                    </div>
                    <h3>ইসলামী পরিবেশ</h3>
                    <p>প্রতিদিনের নামাজ, কুরআন শিক্ষা ও ইসলামী মূল্যবোধ চর্চার মাধ্যমে ইসলামী পরিবেশ বজায় রাখা হয়।</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">
                        <i class="fas fa-futbol"></i>
                    </div>
                    <h3>ক্রীড়া সুবিধা</h3>
                    <p>বৃহৎ খেলার মাঠ ও বিভিন্ন ইনডোর গেমসের সুব্যবস্থা রয়েছে শিক্ষার্থীদের শারীরিক বিকাশের জন্য।</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">
                        <i class="fas fa-bus"></i>
                    </div>
                    <h3>যানবাহন সুবিধা</h3>
                    <p>আমাদের নিজস্ব ট্রান্সপোর্ট সিস্টেম রয়েছে যা আশেপাশের এলাকাগুলোতে শিক্ষার্থীদের পরিবহন করে।</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Gallery Section -->
    <section class="gallery" id="gallery">
        <div class="container">
            <div class="section-title">
                <h2>আমাদের গ্যালারি</h2>
            </div>
            <div class="gallery-grid">
                <div class="gallery-item">
                    <img src="https://images.unsplash.com/photo-1523050854058-8df90110c9f1?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80" alt="বিদ্যালয় ভবন">
                    <div class="gallery-overlay">
                        <i class="fas fa-search-plus"></i>
                    </div>
                </div>
                <div class="gallery-item">
                    <img src="https://images.unsplash.com/photo-1523240795612-9a054b0db644?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80" alt="শ্রেণিকক্ষ">
                    <div class="gallery-overlay">
                        <i class="fas fa-search-plus"></i>
                    </div>
                </div>
                <div class="gallery-item">
                    <img src="https://images.unsplash.com/photo-1546410531-bb4caa6b424d?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80" alt="লাইব্রেরি">
                    <div class="gallery-overlay">
                        <i class="fas fa-search-plus"></i>
                    </div>
                </div>
                <div class="gallery-item">
                    <img src="https://images.unsplash.com/photo-1541178735493-479c1a27ed24?ixlib=rb-1.2.1&auto=format&fit=crop&w=1351&q=80" alt="বিজ্ঞান ল্যাব">
                    <div class="gallery-overlay">
                        <i class="fas fa-search-plus"></i>
                    </div>
                </div>
                <div class="gallery-item">
                    <img src="https://images.unsplash.com/photo-1542621334-a254cf47733d?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80" alt="খেলার মাঠ">
                    <div class="gallery-overlay">
                        <i class="fas fa-search-plus"></i>
                    </div>
                </div>
                <div class="gallery-item">
                    <img src="https://images.unsplash.com/photo-1524179091875-bf99a9a6af57?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80" alt="প্রার্থনা">
                    <div class="gallery-overlay">
                        <i class="fas fa-search-plus"></i>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section class="contact" id="contact">
        <div class="container">
            <div class="section-title">
                <h2>যোগাযোগ করুন</h2>
            </div>
            <div class="contact-container">
                <div class="contact-info">
                    <h3>আমাদের ঠিকানা</h3>
                    <div class="contact-details">
                        <div>
                            <i class="fas fa-map-marker-alt"></i>
                            <span>শিবগঞ্জ বাজার, শিবগঞ্জ, চাঁপাইনবাবগঞ্জ</span>
                        </div>
                        <div>
                            <i class="fas fa-phone"></i>
                            <span>+880 1234 567890</span>
                        </div>
                        <div>
                            <i class="fas fa-envelope"></i>
                            <span>info@shibganjislamiacademy.edu.bd</span>
                        </div>
                        <div>
                            <i class="fas fa-clock"></i>
                            <span>শনি - বৃহস্পতিবার: সকাল ৮টা - বিকাল ৫টা</span>
                        </div>
                    </div>
                    <h3>সামাজিক যোগাযোগ</h3>
                    <div class="social-links">
                        <a href="#"><i class="fab fa-facebook-f"></i></a>
                        <a href="#"><i class="fab fa-youtube"></i></a>
                        <a href="#"><i class="fab fa-twitter"></i></a>
                        <a href="#"><i class="fab fa-instagram"></i></a>
                    </div>
                </div>
                <div class="contact-form">
                    <h3>আমাদেরকে বার্তা পাঠান</h3>
                    <form id="messageForm">
                        <div class="form-group">
                            <label for="name">আপনার নাম</label>
                            <input type="text" id="name" name="name" required>
                        </div>
                        <div class="form-group">
                            <label for="email">ইমেইল ঠিকানা</label>
                            <input type="email" id="email" name="email" required>
                        </div>
                        <div class="form-group">
                            <label for="phone">ফোন নম্বর</label>
                            <input type="tel" id="phone" name="phone">
                        </div>
                        <div class="form-group">
                            <label for="message">বার্তা</label>
                            <textarea id="message" name="message" required></textarea>
                        </div>
                        <button type="submit" class="btn">বার্তা পাঠান</button>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-container">
                <div class="footer-col">
                    <h3>শিবগঞ্জ ইসলামী একাডেমি</h3>
                    <p>জ্ঞানই শক্তি, শিক্ষাই আলো - এই মূলমন্ত্রে বিশ্বাসী হয়ে আমরা শিক্ষার্থীদেরকে আদর্শ নাগরিক হিসেবে গড়ে তুলতে কাজ করছি।</p>
                    <p>আধুনিক শিক্ষা ও ইসলামী মূল্যবোধের সমন্বয়ে আমরা একটি আলোকিত প্রজন্ম গড়ে তুলতে প্রতিশ্রুতিবদ্ধ।</p>
                </div>
                <div class="footer-col">
                    <h3>দ্রুত লিংক</h3>
                    <ul class="footer-links">
                        <li><a href="#home">হোম</a></li>
                        <li><a href="#about">আমাদের সম্পর্কে</a></li>
                        <li><a href="#features">সুবিধাসমূহ</a></li>
                        <li><a href="#gallery">গ্যালারি</a></li>
                        <li><a href="#contact">যোগাযোগ</a></li>
                    </ul>
                </div>
                <div class="footer-col">
                    <h3>গুরুত্বপূর্ণ লিংক</h3>
                    <ul class="footer-links">
                        <li><a href="#">ভর্তি তথ্য</a></li>
                        <li><a href="#">শিক্ষকবৃন্দ</a></li>
                        <li><a href="#">একাডেমিক ক্যালেন্ডার</a></li>
                        <li><a href="#">ফলাফল</a></li>
                        <li><a href="#">নোটিশ বোর্ড</a></li>
                    </ul>
                </div>
                <div class="footer-col">
                    <h3>নিউজলেটার</h3>
                    <p>আমাদের সর্বশেষ খবর ও আপডেট পেতে ইমেইল সাবস্ক্রাইব করুন।</p>
                    <form class="newsletter-form">
                        <div class="form-group">
                            <input type="email" placeholder="আপনার ইমেইল" required>
                        </div>
                        <button type="submit" class="btn">সাবস্ক্রাইব</button>
                    </form>
                </div>
            </div>
            <div class="copyright">
                <p>&copy; 2023 শিবগঞ্জ ইসলামী একাডেমি। সর্বস্বত্ব সংরক্ষিত।</p>
            </div>
        </div>
    </footer>

    <script>
        // Smooth scrolling for anchor links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                
                document.querySelector(this.getAttribute('href')).scrollIntoView({
                    behavior: 'smooth'
                });
            });
        });
        
        // Form submission handling
        const messageForm = document.getElementById('messageForm');
        if (messageForm) {
            messageForm.addEventListener('submit', function(e) {
                e.preventDefault();
                
                // Get form values
                const name = document.getElementById('name').value;
                const email = document.getElementById('email').value;
                const message = document.getElementById('message').value;
                
                // Here you would typically send the data to a server
                // For this example, we'll just show an alert
                alert(`ধন্যবাদ ${name}, আপনার বার্তা পেয়েছি। আমরা শীঘ্রই আপনার সাথে যোগাযোগ করব।`);
                
                // Reset the form
                messageForm.reset();
            });
        }
        
        // Gallery image click handler
        const galleryItems = document.querySelectorAll('.gallery-item');
        galleryItems.forEach(item => {
            item.addEventListener('click', function() {
                // In a real implementation, this would open a lightbox/modal
                alert('গ্যালারি ছবিটি সম্পূর্ণ স্ক্রিনে দেখানো হবে।');
            });
        });
        
        // Mobile menu toggle (would be implemented in a real site)
        // This is a placeholder for when you'd add a mobile menu
    </script>
</body>
</html>