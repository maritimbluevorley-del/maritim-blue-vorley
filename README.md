<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>PT. Maritim Blue Vorley - Logistics and Supply Chain Management</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        html {
            scroll-behavior: smooth;
        }

        :root {
            --primary: #003366;
            --secondary: #00a8e8;
            --accent: #ff6b35;
            --dark: #001f3f;
            --light: #f4f4f4;
        }

        /* Navigation */
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            background: rgba(0, 31, 63, 0.95);
            padding: 15px 50px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            z-index: 1000;
            backdrop-filter: blur(10px);
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 15px;
            color: white;
        }

        .logo-icon {
            width: 50px;
            height: 50px;
            background: linear-gradient(135deg, var(--secondary), #0077b6);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 24px;
        }

        .logo-text h1 {
            font-size: 18px;
            margin: 0;
            line-height: 1.2;
        }

        .logo-text span {
            font-size: 12px;
            opacity: 0.9;
            color: var(--secondary);
        }

        .nav-links {
            display: flex;
            list-style: none;
            gap: 30px;
        }

        .nav-links a {
            color: white;
            text-decoration: none;
            font-weight: 500;
            transition: color 0.3s;
            text-transform: uppercase;
            font-size: 14px;
        }

        .nav-links a:hover {
            color: var(--secondary);
        }

        .mobile-menu {
            display: none;
            color: white;
            font-size: 24px;
            cursor: pointer;
        }

        /* Hero Section */
        .hero {
            height: 100vh;
            background: linear-gradient(135deg, rgba(0, 31, 63, 0.9), rgba(0, 51, 102, 0.8)), url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1440 320"><path fill="%2300a8e8" fill-opacity="0.1" d="M0,96L48,112C96,128,192,160,288,160C384,160,480,128,576,122.7C672,117,768,139,864,154.7C960,171,1056,181,1152,165.3C1248,149,1344,107,1392,85.3L1440,64L1440,320L1392,320C1344,320,1248,320,1152,320C1056,320,960,320,864,320C768,320,672,320,576,320C480,320,384,320,288,320C192,320,96,320,48,320L0,320Z"></path></svg>');
            background-size: cover;
            background-position: center;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            color: white;
            padding: 20px;
        }

        .hero-content h2 {
            font-size: 20px;
            color: var(--secondary);
            margin-bottom: 10px;
            text-transform: uppercase;
            letter-spacing: 3px;
        }

        .hero-content h1 {
            font-size: 64px;
            margin-bottom: 20px;
            line-height: 1.1;
        }

        .hero-content h1 span {
            color: var(--secondary);
        }

        .hero-content p {
            font-size: 20px;
            margin-bottom: 30px;
            opacity: 0.9;
        }

        .btn {
            display: inline-block;
            padding: 15px 40px;
            background: var(--accent);
            color: white;
            text-decoration: none;
            border-radius: 30px;
            font-weight: bold;
            transition: all 0.3s;
            margin: 10px;
        }

        .btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 20px rgba(255, 107, 53, 0.4);
        }

        .btn-outline {
            background: transparent;
            border: 2px solid white;
        }

        .btn-outline:hover {
            background: white;
            color: var(--primary);
        }

        /* Values */
        .values {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin-top: 40px;
            flex-wrap: wrap;
        }

        .value-tag {
            background: rgba(255, 255, 255, 0.1);
            padding: 10px 25px;
            border-radius: 25px;
            border: 1px solid var(--secondary);
            font-size: 14px;
        }

        /* Sections */
        section {
            padding: 80px 50px;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
        }

        .section-title {
            text-align: center;
            margin-bottom: 50px;
        }

        .section-title h2 {
            font-size: 36px;
            color: var(--primary);
            margin-bottom: 15px;
        }

        .section-title span {
            color: var(--secondary);
        }

        .section-title p {
            color: #666;
            font-size: 18px;
        }

        /* About */
        .about {
            background: white;
        }

        .about-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 50px;
            align-items: center;
        }

        .about-content h3 {
            font-size: 28px;
            color: var(--primary);
            margin-bottom: 20px;
        }

        .about-content p {
            color: #666;
            line-height: 1.8;
            margin-bottom: 20px;
        }

        .stats {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 20px;
            margin-top: 30px;
        }

        .stat-item {
            text-align: center;
            padding: 20px;
            background: var(--light);
            border-radius: 10px;
            border-left: 4px solid var(--secondary);
        }

        .stat-item h4 {
            font-size: 32px;
            color: var(--primary);
        }

        .stat-item p {
            color: #666;
            font-size: 14px;
        }

        .about-image {
            height: 400px;
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            border-radius: 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 80px;
            position: relative;
            overflow: hidden;
        }

        .about-image::before {
            content: '🚢';
            opacity: 0.3;
        }

        /* Vision Mission */
        .vision-mission {
            background: linear-gradient(135deg, var(--dark), var(--primary));
            color: white;
        }

        .vision-mission .section-title h2 {
            color: white;
        }

        .vision-mission .section-title p {
            color: rgba(255, 255, 255, 0.8);
        }

        .vm-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 40px;
        }

        .vm-card {
            background: rgba(255, 255, 255, 0.1);
            padding: 40px;
            border-radius: 20px;
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.2);
        }

        .vm-card h3 {
            font-size: 24px;
            margin-bottom: 20px;
            color: var(--secondary);
        }

        .vm-card p {
            line-height: 1.8;
            opacity: 0.9;
        }

        .mission-list {
            list-style: none;
            margin-top: 20px;
        }

        .mission-list li {
            padding: 10px 0;
            padding-left: 30px;
            position: relative;
        }

        .mission-list li::before {
            content: '✓';
            position: absolute;
            left: 0;
            color: var(--secondary);
            font-weight: bold;
        }

        /* Services */
        .services {
            background: var(--light);
        }

        .services-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 30px;
        }

        .service-card {
            background: white;
            border-radius: 20px;
            overflow: hidden;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
            transition: transform 0.3s;
            text-align: center;
        }

        .service-card:hover {
            transform: translateY(-10px);
        }

        .service-image {
            height: 180px;
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 60px;
        }

        .service-content {
            padding: 30px;
        }

        .service-content h3 {
            color: var(--primary);
            margin-bottom: 15px;
            font-size: 18px;
        }

        .service-content p {
            color: #666;
            font-size: 14px;
            line-height: 1.6;
        }

        /* Why Choose Us */
        .why-us {
            background: white;
        }

        .features-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 30px;
        }

        .feature-card {
            text-align: center;
            padding: 40px 30px;
            background: var(--light);
            border-radius: 20px;
            transition: all 0.3s;
            border-top: 4px solid var(--secondary);
        }

        .feature-card:hover {
            background: var(--primary);
            color: white;
        }

        .feature-card:hover h3,
        .feature-card:hover p {
            color: white;
        }

        .feature-icon {
            width: 80px;
            height: 80px;
            background: var(--secondary);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 20px;
            font-size: 36px;
        }

        .feature-card h3 {
            color: var(--primary);
            margin-bottom: 15px;
        }

        .feature-card p {
            color: #666;
            font-size: 14px;
            line-height: 1.6;
        }

        /* Process */
        .process {
            background: linear-gradient(135deg, var(--dark), var(--primary));
            color: white;
        }

        .process .section-title h2 {
            color: white;
        }

        .process-steps {
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: relative;
        }

        .process-steps::before {
            content: '';
            position: absolute;
            top: 50%;
            left: 0;
            right: 0;
            height: 2px;
            background: var(--secondary);
            z-index: 0;
        }

        .step {
            text-align: center;
            position: relative;
            z-index: 1;
            flex: 1;
        }

        .step-number {
            width: 80px;
            height: 80px;
            background: var(--secondary);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 20px;
            font-size: 30px;
            font-weight: bold;
            border: 4px solid white;
        }

        .step h3 {
            margin-bottom: 10px;
        }

        .step p {
            opacity: 0.9;
            font-size: 14px;
        }

        /* Contact */
        .contact {
            background: var(--light);
        }

        .contact-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 50px;
        }

        .contact-info h3 {
            font-size: 28px;
            color: var(--primary);
            margin-bottom: 30px;
        }

        .contact-item {
            display: flex;
            align-items: flex-start;
            gap: 20px;
            margin-bottom: 25px;
            padding: 20px;
            background: white;
            border-radius: 15px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
        }

        .contact-icon {
            width: 50px;
            height: 50px;
            background: var(--secondary);
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 24px;
            flex-shrink: 0;
        }

        .contact-text h4 {
            color: var(--primary);
            margin-bottom: 5px;
        }

        .contact-text p {
            color: #666;
        }

        .contact-form {
            background: white;
            padding: 40px;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
        }

        .form-group {
            margin-bottom: 20px;
        }

        .form-group label {
            display: block;
            margin-bottom: 8px;
            color: var(--primary);
            font-weight: 600;
        }

        .form-group input,
        .form-group textarea {
            width: 100%;
            padding: 15px;
            border: 2px solid #e0e0e0;
            border-radius: 10px;
            font-family: inherit;
            transition: border-color 0.3s;
        }

        .form-group input:focus,
        .form-group textarea:focus {
            outline: none;
            border-color: var(--secondary);
        }

        .submit-btn {
            width: 100%;
            padding: 15px;
            background: var(--accent);
            color: white;
            border: none;
            border-radius: 10px;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
            transition: background 0.3s;
        }

        .submit-btn:hover {
            background: #e55a2b;
        }

        /* Map */
        .map {
            height: 400px;
            background: #ddd;
        }

        .map iframe {
            width: 100%;
            height: 100%;
            border: none;
        }

        /* WhatsApp */
        .whatsapp {
            position: fixed;
            bottom: 30px;
            right: 30px;
            background: #25d366;
            color: white;
            width: 60px;
            height: 60px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            text-decoration: none;
            font-size: 30px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.3);
            z-index: 999;
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.1); }
        }

        /* Footer */
        footer {
            background: var(--dark);
            color: white;
            text-align: center;
            padding: 30px;
        }

        footer p {
            opacity: 0.8;
        }

        /* Responsive */
        @media (max-width: 1024px) {
            .services-grid,
            .features-grid {
                grid-template-columns: repeat(2, 1fr);
            }
        }

        @media (max-width: 768px) {
            .nav-links {
                display: none;
            }

            .mobile-menu {
                display: block;
            }

            .hero-content h1 {
                font-size: 36px;
            }

            .about-grid,
            .vm-grid,
            .contact-grid {
                grid-template-columns: 1fr;
            }

            .services-grid,
            .features-grid {
                grid-template-columns: 1fr;
            }

            .stats {
                grid-template-columns: 1fr;
            }

            .process-steps {
                flex-direction: column;
                gap: 30px;
            }

            .process-steps::before {
                display: none;
            }

            section {
                padding: 50px 20px;
            }

            nav {
                padding: 15px 20px;
            }
        }
    </style>
</head>
<body>

    <!-- Navigation -->
    <nav>
        <div class="logo">
            <div class="logo-icon">⚓</div>
            <div class="logo-text">
                <h1>PT MARITIM<br>BLUE VORLEY</h1>
                <span>Logistics Company</span>
            </div>
        </div>
        <ul class="nav-links">
            <li><a href="#home">Home</a></li>
            <li><a href="#about">About Us</a></li>
            <li><a href="#services">Services</a></li>
            <li><a href="#contact">Contact Us</a></li>
        </ul>
        <div class="mobile-menu">☰</div>
    </nav>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="hero-content">
            <h2>Logistics and Supply Chain Management</h2>
            <h1>PT. MARITIM<br><span>BLUE VORLEY</span></h1>
            <p>Solusi Logistik Terpadu yang Efisien, Terpercaya, dan Inovatif</p>
            <a href="#contact" class="btn">Hubungi Kami</a>
            <a href="#services" class="btn btn-outline">Layanan Kami</a>
            
            <div class="values">
                <span class="value-tag">✓ Efisien</span>
                <span class="value-tag">✓ Dapat Diandalkan</span>
                <span class="value-tag">✓ Transparan</span>
                <span class="value-tag">✓ Inovatif</span>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section class="about" id="about">
        <div class="container">
            <div class="section-title">
                <h2>Tentang <span>Kami</span></h2>
                <p>Perusahaan logistik terpercaya di Indonesia</p>
            </div>
            
            <div class="about-grid">
                <div class="about-content">
                    <h3>PT. Maritim Blue Vorley</h3>
                    <p>Adalah perusahaan berbadan hukum di Indonesia yang terdaftar di Cilegon, Banten. Kami menyediakan layanan logistik terpadu melalui jalur darat, laut, dan udara dengan jangkauan seluruh wilayah Indonesia dan berbagai negara.</p>
                    <p>Dengan memanfaatkan teknologi terkini, kami memastikan setiap pengiriman dapat dilacak secara real-time dan aman sampai tujuan.</p>
                    
                    <div class="stats">
                        <div class="stat-item">
                            <h4>950K+</h4>
                            <p>Cargo Delivery</p>
                        </div>
                        <div class="stat-item">
                            <h4>100+</h4>
                            <p>Branches</p>
                        </div>
                        <div class="stat-item">
                            <h4>450K+</h4>
                            <p>Happy Clients</p>
                        </div>
                    </div>
                </div>
                <div class="about-image"></div>
            </div>
        </div>
    </section>

    <!-- Vision Mission -->
    <section class="vision-mission">
        <div class="container">
            <div class="section-title">
                <h2>Visi & <span>Misi</span></h2>
                <p> Komitmen kami untuk memberikan yang terbaik</p>
            </div>
            
            <div class="vm-grid">
                <div class="vm-card">
                    <h3>🎯 Visi Kami</h3>
                    <p>Menjadi penyedia solusi logistik terpadu yang terdepan, tepercaya, dan inovatif di Indonesia.</p>
                </div>
                <div class="vm-card">
                    <h3>🚀 Misi Kami</h3>
                    <ul class="mission-list">
                        <li>Memberikan layanan pengiriman yang efisien dan aman melalui jalur darat, laut, dan udara.</li>
                        <li>Memanfaatkan teknologi terkini untuk melacak pengiriman secara real-time.</li>
                        <li>Membangun kemitraan yang kuat dengan pelanggan melalui layanan yang responsif dan personal.</li>
                    </ul>
                </div>
            </div>
        </div>
    </section>

    <!-- Services -->
    <section class="services" id="services">
        <div class="container">
            <div class="section-title">
                <h2>Layanan <span>Kami</span></h2>
                <p>Solusi lengkap untuk kebutuhan logistik Anda</p>
            </div>
            
            <div class="services-grid">
                <div class="service-card">
                    <div class="service-image">📦</div>
                    <div class="service-content">
                        <h3>PENGIRIMAN DOKUMEN DAN PAKET</h3>
                        <p>Layanan pengiriman dokumen dan paket dengan jaminan keamanan dan ketepatan waktu.</p>
                    </div>
                </div>
                <div class="service-card">
                    <div class="service-image">🚢</div>
                    <div class="service-content">
                        <h3>PENGIRIMAN KARGO</h3>
                        <p>Layanan FCL (Full Container Load) dan LCL (Less than Container Load) untuk kebutuhan bisnis Anda.</p>
                    </div>
                </div>
                <div class="service-card">
                    <div class="service-image">🏭</div>
                    <div class="service-content">
                        <h3>LAYANAN LOGISTIK PERUSAHAAN</h3>
                        <p>Solusi logistik terintegrasi untuk perusahaan dengan sistem manajemen yang efisien.</p>
                    </div>
                </div>
                <div class="service-card">
                    <div class="service-image">🔗</div>
                    <div class="service-content">
                        <h3>MANAJEMEN RANTAI PASOKAN</h3>
                        <p>Pengelolaan supply chain end-to-end untuk mengoptimalkan proses bisnis Anda.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Why Choose Us -->
    <section class="why-us">
        <div class="container">
            <div class="section-title">
                <h2>Mengapa Memilih <span>Kami?</span></h2>
                <p>Keunggulan yang kami tawarkan</p>
            </div>
            
            <div class="features-grid">
                <div class="feature-card">
                    <div class="feature-icon">🌍</div>
                    <h3>Jangkauan Luas</h3>
                    <p>Jangkauan pengiriman mencakup seluruh wilayah Indonesia dan berbagai negara.</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">📱</div>
                    <h3>Tracking Real-time</h3>
                    <p>Sistem pelacakan online memungkinkan pelanggan memantau status pengiriman 24/7.</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">👥</div>
                    <h3>Tim Profesional</h3>
                    <p>Tim berpengalaman dan ahli di bidangnya, siap membantu setiap kebutuhan logistik.</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">💎</div>
                    <h3>Layanan Kustom</h3>
                    <p>Layanan yang dapat disesuaikan dengan kebutuhan spesifik pelanggan.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Process -->
    <section class="process">
        <div class="container">
            <div class="section-title">
                <h2>Proses <span>Kerja</span></h2>
                <p>Langkah mudah untuk memulai pengiriman</p>
            </div>
            
            <div class="process-steps">
                <div class="step">
                    <div class="step-number">1</div>
                    <h3>DAPATKAN PERKIRAAN BIAYA</h3>
                    <p>Konsultasikan kebutuhan Anda</p>
                </div>
                <div class="step">
                    <div class="step-number">2</div>
                    <h3>PACKING</h3>
                    <p>Kemas barang dengan aman</p>
                </div>
                <div class="step">
                    <div class="step-number">3</div>
                    <h3>SHIPPING DAY</h3>
                    <p>Barang dikirim ke tujuan</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Map -->
    <div class="map">
        <iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3967.037042754198!2d106.87673631476857!3d-6.10699199556624!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x2e6a1f9a7f0e6c7b%3A0x4b5c5c5c5c5c5c5c!2sCilegon%2C%20Banten!5e0!3m2!1sen!2sid!4v1234567890" allowfullscreen="" loading="lazy"></iframe>
    </div>

    <!-- Contact -->
    <section class="contact" id="contact">
        <div class="container">
            <div class="section-title">
                <h2>Hubungi <span>Kami</span></h2>
                <p>Siap membantu kebutuhan logistik Anda</p>
            </div>
            
            <div class="contact-grid">
                <div class="contact-info">
                    <h3>Informasi Kontak</h3>
                    
                    <div class="contact-item">
                        <div class="contact-icon">📍</div>
                        <div class="contact-text">
                            <h4>Alamat Kantor</h4>
                            <p>Jl. Bukit Baja Sejahtera, Ciwedus,<br>Kec. Cilegon, Kota Cilegon,<br>Banten 42418</p>
                        </div>
                    </div>
                    
                    <div class="contact-item">
                        <div class="contact-icon">📞</div>
                        <div class="contact-text">
                            <h4>Telepon/WhatsApp</h4>
                            <p>+62 812-1430-3712</p>
                        </div>
                    </div>
                    
                    <div class="contact-item">
                        <div class="contact-icon">🌐</div>
                        <div class="contact-text">
                            <h4>Website</h4>
                            <p>www.maritimbluevorley.com</p>
                        </div>
                    </div>
                </div>
                
                <div class="contact-form">
                    <form onsubmit="event.preventDefault(); alert('Terima kasih! Pesan Anda telah terkirim.'); this.reset();">
                        <div class="form-group">
                            <label>Nama Lengkap</label>
                            <input type="text" placeholder="Nama Anda" required>
                        </div>
                        <div class="form-group">
                            <label>Email</label>
                            <input type="email" placeholder="email@anda.com" required>
                        </div>
                        <div class="form-group">
                            <label>No. Telepon</label>
                            <input type="tel" placeholder="+62 ..." required>
                        </div>
                        <div class="form-group">
                            <label>Pesan</label>
                            <textarea rows="4" placeholder="Tulis pesan Anda..." required></textarea>
                        </div>
                        <button type="submit" class="submit-btn">Kirim Pesan</button>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <!-- WhatsApp -->
    <a href="https://wa.me/6281214303712" class="whatsapp" target="_blank" title="Chat WhatsApp">💬</a>

    <!-- Footer -->
    <footer>
        <p>&copy; 2024 PT. Maritim Blue Vorley. All Rights Reserved. | Logistics and Supply Chain Management</p>
    </footer>

    <script>
        // Mobile menu toggle
        document.querySelector('.mobile-menu').addEventListener('click', function() {
            document.querySelector('.nav-links').classList.toggle('active');
        });

        // Smooth scroll
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                document.querySelector(this.getAttribute('href')).scrollIntoView({
                    behavior: 'smooth'
                });
            });
        });

        // Navbar background on scroll
        window.addEventListener('scroll', function() {
            const nav = document.querySelector('nav');
            if (window.scrollY > 50) {
                nav.style.background = 'rgba(0, 31, 63, 0.98)';
            } else {
                nav.style.background = 'rgba(0, 31, 63, 0.95)';
            }
        });
    </script>

</body>
</html>
