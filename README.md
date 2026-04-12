[table-1776032162570.csv](https://github.com/user-attachments/files/26662713/table-1776032162570.csv)
[alqumairi_store (1).zip](https://github.com/user-attachments/files/26662712/alqumairi_store.1.zip)
الملف,الحجم,الرابط
**index.html**,234 KB,[تحميل](sandbox:///mnt/kimi/output/index.html)
**alqumairi\_store.zip**,147 KB,[تحميل ZIP](sandbox:///mnt/kimi/output/alqumairi_store.zip)<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>القميري للمعاوز والشيلان | الأفضل في تعز</title>
    <link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@400;500;700;800;900&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary-gold: #D4AF37;
            --dark-gold: #B8860B;
            --royal-purple: #4A0E4E;
            --deep-purple: #2D0A31;
            --cream: #F5F0E8;
            --white: #FFFFFF;
            --gradient-royal: linear-gradient(135deg, #4A0E4E 0%, #2D0A31 50%, #1A0A1F 100%);
            --gradient-gold: linear-gradient(135deg, #D4AF37 0%, #B8860B 50%, #D4AF37 100%);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Tajawal', sans-serif;
            background: var(--cream);
            overflow-x: hidden;
        }

        .header {
            background: var(--gradient-royal);
            padding: 1rem 0;
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            box-shadow: 0 4px 20px rgba(74, 14, 78, 0.3);
        }

        .header-content {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 2rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 1rem;
        }

        .logo-icon {
            width: 60px;
            height: 60px;
            background: var(--gradient-gold);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.8rem;
            color: var(--royal-purple);
        }

        .logo-text h1 {
            color: var(--primary-gold);
            font-size: 1.8rem;
            font-weight: 900;
        }

        .logo-text p {
            color: var(--cream);
            font-size: 0.9rem;
        }

        .btn-whatsapp {
            background: #25D366;
            color: white;
            padding: 0.8rem 1.5rem;
            border-radius: 50px;
            text-decoration: none;
            display: flex;
            align-items: center;
            gap: 0.5rem;
            font-weight: 700;
        }

        .hero {
            margin-top: 100px;
            background: var(--gradient-royal);
            padding: 0;
        }

        .hero-content {
            max-width: 1200px;
            margin: 0 auto;
            padding: 3rem 2rem;
            text-align: center;
        }

        .hero-badge {
            display: inline-block;
            background: var(--gradient-gold);
            color: var(--royal-purple);
            padding: 0.5rem 2rem;
            border-radius: 50px;
            font-weight: 800;
            font-size: 1.1rem;
            margin-bottom: 1.5rem;
        }

        .hero h2 {
            color: var(--white);
            font-size: 3rem;
            font-weight: 900;
            margin-bottom: 1rem;
        }

        .hero-subtitle {
            color: var(--primary-gold);
            font-size: 1.5rem;
            font-weight: 700;
            margin-bottom: 1.5rem;
        }

        .hero-text {
            color: var(--cream);
            font-size: 1.3rem;
            max-width: 800px;
            margin: 0 auto 2rem;
            line-height: 1.8;
        }

        .store-showcase {
            background: linear-gradient(135deg, rgba(74, 14, 78, 0.95) 0%, rgba(45, 10, 49, 0.95) 100%);
            padding: 3rem 2rem;
        }

        .store-image-container {
            max-width: 900px;
            margin: 0 auto;
            position: relative;
            border-radius: 25px;
            overflow: hidden;
            box-shadow: 0 25px 60px rgba(0,0,0,0.4);
            border: 5px solid var(--primary-gold);
        }

        .store-image {
            width: 100%;
            height: auto;
            display: block;
        }

        .store-image-overlay {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            background: linear-gradient(to top, rgba(45, 10, 49, 0.95) 0%, transparent 100%);
            padding: 2rem;
            text-align: center;
        }

        .store-location-badge {
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            background: var(--gradient-gold);
            color: var(--royal-purple);
            padding: 1rem 2rem;
            border-radius: 50px;
            font-weight: 800;
            font-size: 1.2rem;
        }

        .urgency {
            background: linear-gradient(135deg, #8B0000 0%, #DC143C 100%);
            padding: 2rem;
            text-align: center;
            color: white;
        }

        .urgency h3 {
            font-size: 2rem;
            font-weight: 900;
            margin-bottom: 0.5rem;
        }

        .products {
            padding: 4rem 2rem;
            background: var(--cream);
        }

        .section-header {
            text-align: center;
            margin-bottom: 3rem;
        }

        .section-header h2 {
            color: var(--royal-purple);
            font-size: 2.5rem;
            font-weight: 900;
            margin-bottom: 1rem;
        }

        .products-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 2rem;
            max-width: 1200px;
            margin: 0 auto;
        }

        .product-card {
            background: white;
            border-radius: 20px;
            overflow: hidden;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            transition: all 0.4s ease;
        }

        .product-card:hover {
            transform: translateY(-10px);
        }

        .product-image {
            width: 100%;
            height: 350px;
            position: relative;
            overflow: hidden;
            background: #f0f0f0;
        }

        .product-image img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .product-badge {
            position: absolute;
            top: 15px;
            right: 15px;
            background: var(--gradient-gold);
            color: var(--royal-purple);
            padding: 0.4rem 1rem;
            border-radius: 20px;
            font-weight: 800;
            font-size: 0.85rem;
        }

        .product-info {
            padding: 1.5rem;
        }

        .product-name {
            color: var(--royal-purple);
            font-size: 1.2rem;
            font-weight: 800;
            margin-bottom: 0.5rem;
        }

        .product-desc {
            color: #666;
            font-size: 0.95rem;
            margin-bottom: 1rem;
        }

        .product-price {
            display: flex;
            align-items: center;
            gap: 1rem;
            margin-bottom: 1rem;
        }

        .original-price {
            text-decoration: line-through;
            color: #999;
            font-size: 1rem;
        }

        .discounted-price {
            color: #DC143C;
            font-size: 1.4rem;
            font-weight: 900;
        }

        .btn-order {
            width: 100%;
            background: #25D366;
            color: white;
            border: none;
            padding: 1rem;
            border-radius: 12px;
            font-family: 'Tajawal', sans-serif;
            font-size: 1.1rem;
            font-weight: 800;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 0.5rem;
        }

        .shipping {
            background: var(--gradient-royal);
            padding: 4rem 2rem;
        }

        .shipping-content {
            max-width: 1200px;
            margin: 0 auto;
        }

        .shipping-header {
            text-align: center;
            margin-bottom: 3rem;
        }

        .shipping-header h2 {
            color: var(--primary-gold);
            font-size: 2.5rem;
            font-weight: 900;
            margin-bottom: 1rem;
        }

        .shipping-header p {
            color: var(--cream);
            font-size: 1.3rem;
        }

        .shipping-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }

        .shipping-card {
            background: rgba(255,255,255,0.1);
            border: 2px solid var(--primary-gold);
            border-radius: 20px;
            padding: 2rem;
            text-align: center;
        }

        .shipping-icon {
            font-size: 3.5rem;
            margin-bottom: 1rem;
        }

        .shipping-card h3 {
            color: var(--primary-gold);
            font-size: 1.5rem;
            font-weight: 800;
            margin-bottom: 0.5rem;
        }

        .shipping-card p {
            color: var(--cream);
            font-size: 1.1rem;
        }

        .discount-banner {
            background: linear-gradient(135deg, #FF6B6B 0%, #DC143C 100%);
            color: white;
            padding: 2rem;
            border-radius: 20px;
            text-align: center;
            margin-top: 3rem;
        }

        .discount-banner h3 {
            font-size: 2.5rem;
            font-weight: 900;
            margin-bottom: 0.5rem;
        }

        .contact {
            background: var(--gradient-royal);
            padding: 4rem 2rem;
            text-align: center;
        }

        .contact-content {
            max-width: 800px;
            margin: 0 auto;
        }

        .contact h2 {
            color: var(--primary-gold);
            font-size: 2.5rem;
            font-weight: 900;
            margin-bottom: 1rem;
        }

        .contact > div > p {
            color: var(--cream);
            font-size: 1.3rem;
            margin-bottom: 2rem;
        }

        .contact-buttons {
            display: flex;
            gap: 1.5rem;
            justify-content: center;
            flex-wrap: wrap;
        }

        .btn-large {
            padding: 1.2rem 3rem;
            border-radius: 50px;
            font-size: 1.3rem;
            font-weight: 800;
            text-decoration: none;
            display: flex;
            align-items: center;
            gap: 0.8rem;
        }

        .btn-whatsapp-large {
            background: #25D366;
            color: white;
        }

        .btn-phone {
            background: var(--gradient-gold);
            color: var(--royal-purple);
        }

        .footer {
            background: #0F0510;
            padding: 3rem 2rem 2rem;
            border-top: 3px solid var(--primary-gold);
        }

        .footer-content {
            max-width: 1200px;
            margin: 0 auto;
            text-align: center;
        }

        .footer-logo h3 {
            color: var(--primary-gold);
            font-size: 2rem;
            font-weight: 900;
            margin-bottom: 0.5rem;
        }

        .footer-logo p {
            color: var(--cream);
            font-size: 1.1rem;
        }

        .yemen-boom {
            background: linear-gradient(135deg, rgba(212, 175, 55, 0.1) 0%, rgba(74, 14, 78, 0.2) 100%);
            border: 2px solid var(--primary-gold);
            border-radius: 20px;
            padding: 2rem;
            margin: 2rem 0;
        }

        .yemen-boom h4 {
            color: var(--primary-gold);
            font-size: 1.5rem;
            font-weight: 800;
            margin-bottom: 1rem;
        }

        .yemen-boom p {
            color: var(--cream);
            font-size: 1.1rem;
            margin-bottom: 1rem;
        }

        .developer-contact {
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            background: #25D366;
            color: white;
            padding: 0.8rem 1.5rem;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 700;
        }

        .copyright {
            color: #666;
            margin-top: 2rem;
            padding-top: 2rem;
            border-top: 1px solid rgba(212, 175, 55, 0.2);
        }

        @media (max-width: 768px) {
            .header-content {
                flex-direction: column;
                gap: 1rem;
            }

            .hero {
                margin-top: 140px;
            }

            .hero h2 {
                font-size: 1.8rem;
            }

            .products-grid {
                grid-template-columns: 1fr;
            }

            .contact-buttons {
                flex-direction: column;
                align-items: center;
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header class="header">
        <div class="header-content">
            <div class="logo">
                <div class="logo-icon">👑</div>
                <div class="logo-text">
                    <h1>القميري</h1>
                    <p>للمعاوز والشيلان</p>
                </div>
            </div>
            <div class="nav-contact">
                <a href="https://wa.me/967777129912" class="btn-whatsapp" target="_blank">
                    <i class="fab fa-whatsapp"></i>
                    <span>اطلب الآن</span>
                </a>
            </div>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero">
        <div class="hero-content">
            <div class="hero-badge">🏆 الأفضل في تعز</div>
            <h2>أقطب.. الوقت يداهمنا والعيد قرب!</h2>
            <p class="hero-subtitle">تشتي الهيبة؟ أبشر بعزك</p>
            <p class="hero-text">
                محلات القميري وجهتك الأولى للمعاوز والشيلان الفاخرة في تعز. 
                نقدم لك تشكيلة حصرية من أجود الأقمشة الإندونيسية واليمنية الأصيلة.
            </p>
        </div>

        <!-- Store Image Showcase -->
        <div class="store-showcase">
            <div class="store-image-container">
                <!-- ضع هنا رابط صورة الواجهة أو استبدل src -->
                <img src="wajha.jpg" alt="واجهة محل القميري للمعاوز والشيلان - التحرير الأعلى تعز" class="store-image">
                <div class="store-image-overlay">
                    <div class="store-location-badge">
                        <i class="fas fa-map-marker-alt"></i>
                        <span>التحرير الأعلى - تعز</span>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Urgency Section -->
    <section class="urgency">
        <div class="urgency-content">
            <h3><i class="fas fa-clock"></i> العيد على الأبواب!</h3>
            <p>لا تفوت الفرصة - اطلب الآن واحصل على خصم 20% على جميع الطلبات</p>
        </div>
    </section>

    <!-- Products Section -->
    <section class="products">
        <div class="section-header">
            <h2>تشكيلتنا الفاخرة</h2>
            <p>أكثر من 70 ألبوم و7000 صنف من المعاوز والشيلان الفاخرة</p>
        </div>

        <div class="products-grid">
            <!-- Product 1 -->
            <div class="product-card">
                <div class="product-image">
                    <img src="product1.jpg" alt="معوز إندونيسي">
                    <span class="product-badge">جديد</span>
                </div>
                <div class="product-info">
                    <h3 class="product-name">معوز إندونيسي فاخر</h3>
                    <p class="product-desc">حرير طبيعي 100% - نقشة فاخرة</p>
                    <div class="product-price">
                        <span class="original-price">25,000 ر.ي</span>
                        <span class="discounted-price">20,000 ر.ي</span>
                    </div>
                    <button class="btn-order" onclick="window.open('https://wa.me/967777129912?text=أريد طلب: معوز إندونيسي', '_blank')">
                        <i class="fab fa-whatsapp"></i>
                        اطلب عبر واتساب
                    </button>
                </div>
            </div>

            <!-- Product 2 -->
            <div class="product-card">
                <div class="product-image">
                    <img src="product2.jpg" alt="معوز يمني">
                    <span class="product-badge">تراثي</span>
                </div>
                <div class="product-info">
                    <h3 class="product-name">معوز يمني أصيل</h3>
                    <p class="product-desc">صناعة يدوية يمنية تقليدية</p>
                    <div class="product-price">
                        <span class="original-price">15,000 ر.ي</span>
                        <span class="discounted-price">12,000 ر.ي</span>
                    </div>
                    <button class="btn-order" onclick="window.open('https://wa.me/967777129912?text=أريد طلب: معوز يمني', '_blank')">
                        <i class="fab fa-whatsapp"></i>
                        اطلب عبر واتساب
                    </button>
                </div>
            </div>

            <!-- Product 3 -->
            <div class="product-card">
                <div class="product-image">
                    <img src="product3.jpg" alt="شيلة فاخرة">
                    <span class="product-badge">VIP</span>
                </div>
                <div class="product-info">
                    <h3 class="product-name">شيلة فاخرة</h3>
                    <p class="product-desc">أجود أنواع الشيلان العالمية</p>
                    <div class="product-price">
                        <span class="original-price">35,000 ر.ي</span>
                        <span class="discounted-price">28,000 ر.ي</span>
                    </div>
                    <button class="btn-order" onclick="window.open('https://wa.me/967777129912?text=أريد طلب: شيلة فاخرة', '_blank')">
                        <i class="fab fa-whatsapp"></i>
                        اطلب عبر واتساب
                    </button>
                </div>
            </div>
        </div>
    </section>

    <!-- Shipping Section -->
    <section class="shipping">
        <div class="shipping-content">
            <div class="shipping-header">
                <h2><i class="fas fa-shipping-fast"></i> خدمة الشحن والتوصيل</h2>
                <p>نوصلك أينما كنت - بسرعة فائقة وأمان تام</p>
            </div>

            <div class="shipping-grid">
                <div class="shipping-card">
                    <div class="shipping-icon">🚚</div>
                    <h3>توصيل سريع في تعز</h3>
                    <p>خدمة توصيل فائقة السرعة داخل مدينة تعز والتحرير الأعلى</p>
                </div>

                <div class="shipping-card">
                    <div class="shipping-icon">🚛</div>
                    <h3>جميع المحافظات</h3>
                    <p>شحن لجميع محافظات الجمهورية اليمنية بأسعار منافسة</p>
                </div>

                <div class="shipping-card">
                    <div class="shipping-icon">🇸🇦</div>
                    <h3>المملكة العربية السعودية</h3>
                    <p>خدمة شحن خاصة للمملكة العربية السعودية - وصول آمن وسريع</p>
                </div>
            </div>

            <div class="discount-banner">
                <h3><i class="fas fa-percentage"></i> خصم 20%</h3>
                <p>على جميع الطلبات عبر الموقع الإلكتروني لفترة محدودة!</p>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section class="contact">
        <div class="contact-content">
            <h2>تواصل معنا الآن</h2>
            <p>أرسل طلبك مباشرة عبر واتساب أو اتصل بنا للاستفسار</p>
            
            <div class="contact-buttons">
                <a href="https://wa.me/967777129912" class="btn-large btn-whatsapp-large" target="_blank">
                    <i class="fab fa-whatsapp"></i>
                    واتساب: 777129912
                </a>
                <a href="https://wa.me/967773891354" class="btn-large btn-whatsapp-large" target="_blank">
                    <i class="fab fa-whatsapp"></i>
                    واتساب: 773891354
                </a>
                <a href="tel:+967777129912" class="btn-large btn-phone">
                    <i class="fas fa-phone"></i>
                    اتصل بنا
                </a>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="footer">
        <div class="footer-content">
            <div class="footer-logo">
                <h3>القميري للمعاوز والشيلان</h3>
                <p>نأخذكم إلى عالم البدخة والفخامة</p>
            </div>

            <div class="yemen-boom">
                <h4><i class="fas fa-code"></i> من أعمال: إشهار أونلاين (Yemen Boom)</h4>
                <p>للتسويق الرقمي والبرمجة - نحول أفكارك إلى واقع رقمي مبهج</p>
                <a href="https://wa.me/967738643667" class="developer-contact" target="_blank">
                    <i class="fab fa-whatsapp"></i>
                    تواصل مع المطور: الحسين الحميري
                </a>
            </div>

            <div class="copyright">
                <p>© 2026 القميري للمعاوز والشيلان - جميع الحقوق محفوظة</p>
                <p style="margin-top: 0.5rem; color: var(--primary-gold);">التجربة تبدأ من التحرير الأعلى</p>
            </div>
        </div>
    </footer>
</body>
</html>
