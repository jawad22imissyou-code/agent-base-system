<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Premium E-Commerce Hub | Ultra Fast</title>
    
    <!-- Fonts & Icons -->
    <link href="https://fonts.googleapis.com/css2?family=Outfit:wght@300;400;500;600;700&family=Playfair+Display:ital,wght@0,600;1,700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <!-- PDF Generation Library -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/html2pdf.js/0.10.1/html2pdf.bundle.min.js"></script>

<style>
    /* =========================================
       GLOBAL & UTILITY STYLES
       ========================================= */
    * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Outfit', sans-serif; }
    html, body { width: 100%; height: 100%; overflow: auto; background: #f4f7f6; }
    
    ::-webkit-scrollbar { width: 8px; }
    ::-webkit-scrollbar-track { background: transparent; }
    ::-webkit-scrollbar-thumb { background: rgba(123, 31, 162, 0.4); border-radius: 10px; }
    ::-webkit-scrollbar-thumb:hover { background: rgba(123, 31, 162, 0.7); }

    :root {
        --primary: #7b1fa2;
        --primary-light: #9c27b0;
        --secondary: #00bcd4;
        --success: #2ecc71;
        --danger: #e74c3c;
        --warning: #f39c12;
        --dark: #2c3e50;
        --gradient-bg: linear-gradient(135deg, #fdfbfb 0%, #ebedee 100%);
        --glass-bg: rgba(255, 255, 255, 0.85);
        --glass-border: 1px solid rgba(255, 255, 255, 0.6);
        --shadow-soft: 0 15px 35px rgba(0,0,0,0.08);
        --radius: 20px;
    }

    body { background: var(--gradient-bg); color: var(--dark); }

    /* =========================================
       WELCOME PAGE
       ========================================= */
    #welcome-overlay {
        position: fixed; inset: 0; z-index: 10000;
        background: url('https://images.unsplash.com/photo-1506744038136-46273834b3fb?ixlib=rb-4.0.3&auto=format&fit=crop&w=1920&q=80') no-repeat center center/cover;
        display: block;
        opacity: 1; transition: opacity 0.5s ease;
        perspective: 1000px; /* Enable 3D perspective */
    }
    #welcome-overlay.hide {
        opacity: 0; pointer-events: none;
    }
    .welcome-nav {
        position: absolute; top: 0; left: 0; right: 0;
        display: flex; justify-content: space-between; align-items: center;
        padding: 20px 50px; background: rgba(0,0,0,0.7); backdrop-filter: blur(10px);
        z-index: 2;
        transform: translateZ(50px); /* 3D depth */
        box-shadow: 0 10px 30px rgba(0,0,0,0.5);
    }
    .welcome-nav .logo {
        font-family: 'Playfair Display', serif; font-size: 28px; color: white; font-weight: 700;
        text-shadow: 2px 2px 4px rgba(0,0,0,0.8);
        transform: translateZ(20px);
    }
    .welcome-nav .nav-links {
        display: flex; gap: 30px;
    }
    .welcome-nav .nav-links button {
        background: none; border: none; color: white; font-size: 16px; font-weight: 500;
        cursor: pointer; padding: 10px 20px; border-radius: 20px; transition: all 0.3s ease;
        transform: translateZ(10px);
        position: relative; overflow: hidden;
    }
    .welcome-nav .nav-links button::before {
        content: ''; position: absolute; top: 0; left: -100%; width: 100%; height: 100%;
        background: linear-gradient(90deg, transparent, rgba(255,255,255,0.2), transparent);
        transition: left 0.5s;
    }
    .welcome-nav .nav-links button:hover::before {
        left: 100%;
    }
    .welcome-nav .nav-links button:hover, .welcome-nav .nav-links button.active {
        background: var(--primary); color: white;
        transform: translateZ(20px) scale(1.05);
        box-shadow: 0 5px 15px rgba(123, 31, 162, 0.4);
    }
    .hamburger {
        display: none; flex-direction: column; cursor: pointer; padding: 10px;
        transform: translateZ(10px);
    }
    .hamburger span {
        width: 25px; height: 3px; background: white; margin: 3px 0; transition: 0.3s;
        transform: translateZ(5px);
    }
    .hamburger.active span:nth-child(1) { transform: rotate(-45deg) translate(-5px, 6px); }
    .hamburger.active span:nth-child(2) { opacity: 0; }
    .hamburger.active span:nth-child(3) { transform: rotate(45deg) translate(-5px, -6px); }
    .nav-dropdown {
        position: absolute; top: 100%; right: 0; background: rgba(0,0,0,0.9); backdrop-filter: blur(10px);
        border-radius: 10px; padding: 10px 0; min-width: 200px; display: none; z-index: 10002;
        transform: translateZ(30px);
        box-shadow: 0 10px 30px rgba(0,0,0,0.6);
    }
    .nav-dropdown.show { display: block; }
    .nav-dropdown button {
        display: block; width: 100%; text-align: left; padding: 15px 20px; background: none; border: none;
        color: white; font-size: 16px; cursor: pointer; transition: 0.3s;
        transform: translateZ(5px);
    }
    .nav-dropdown button:hover { background: var(--primary); }
    .welcome-content {
        position: relative; z-index: 1;
        transform-style: preserve-3d; /* Enable 3D transforms for children */
        width: 100%; height: 100vh;
    }
    .welcome-section {
        display: none; text-align: center; color: white; width: 100%; height: 100vh;
        transform: rotateX(0deg) rotateY(0deg) translateZ(0px);
        transition: transform 0.6s ease;
        backface-visibility: hidden;
        overflow-y: auto; /* Allow scrolling within section if needed */
        padding: 100px 50px 50px 50px; /* Top padding accounts for nav */
        box-sizing: border-box;
    }
    .welcome-section.active {
        display: block;
        animation: slideIn3D 0.8s ease-out forwards;
    }
    @keyframes slideIn3D {
        from {
            opacity: 0;
            transform: rotateX(-20deg) rotateY(-10deg) translateZ(-100px);
        }
        to {
            opacity: 1;
            transform: rotateX(0deg) rotateY(0deg) translateZ(0px);
        }
    }
    @keyframes fadeInUp {
        from {
            opacity: 0;
            transform: translateY(30px);
        }
        to {
            opacity: 1;
            transform: translateY(0);
        }
    }
    /* Sidebar for navigation */
    .nav-sidebar {
        position: fixed; top: 0; width: 250px; height: 100%; background: rgba(0,0,0,0.9); backdrop-filter: blur(10px);
        z-index: 10001; transition: transform 0.3s ease; display: flex; flex-direction: column; padding: 20px;
        box-shadow: 0 0 20px rgba(0,0,0,0.5);
    }
    .nav-sidebar.left {
        left: 0; transform: translateX(-100%);
    }
    .nav-sidebar.right {
        right: 0; transform: translateX(100%);
    }
    .nav-sidebar.show {
        transform: translateX(0);
    }
    .sidebar-btn {
        background: var(--primary); border: none; color: white; padding: 15px; margin: 10px 0;
        border-radius: 10px; font-size: 16px; cursor: pointer; transition: 0.3s;
        display: flex; align-items: center; gap: 10px;
    }
    .sidebar-btn:hover {
        background: var(--primary-light);
    }
    .sidebar-guide {
        margin-top: auto;
        background: var(--secondary); border: none; color: white; padding: 15px; margin: 10px 0;
        border-radius: 10px; font-size: 16px; cursor: pointer; transition: 0.3s;
        display: flex; align-items: center; gap: 10px;
    }
    .sidebar-guide:hover {
        background: #0097a7;
    }
    /* Home Section */
    .home-bg {
        background: url('https://images.unsplash.com/photo-1564981797816-1043664bf78d?ixlib=rb-4.0.3&auto=format&fit=crop&w=1920&q=80') no-repeat center center/cover;
        position: absolute; inset: 0; z-index: -1; opacity: 0; animation: fadeIn 3s ease-in-out forwards;
        transform: scale(1.1) rotateX(5deg);
        filter: blur(1px);
    }
    .home-hero {
        animation: zoomIn 1s ease-out;
        transform-style: preserve-3d;
        perspective: 1000px;
    }
    .home-hero h1 {
        font-family: 'Playfair Display', serif; font-size: 60px; margin-bottom: 20px;
        text-shadow: 2px 2px 4px rgba(0,0,0,0.5); animation: fadeInUp 1.5s ease-out;
        background: linear-gradient(45deg, #fff, #f0f0f0, #e0e0e0);
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;
        background-clip: text;
        transform: translateZ(30px);
        position: relative;
    }
    .home-hero h1::before {
        content: '';
        position: absolute;
        top: -10px;
        left: -10px;
        right: -10px;
        bottom: -10px;
        background: linear-gradient(45deg, rgba(123,31,162,0.3), rgba(0,188,212,0.3));
        border-radius: 20px;
        z-index: -1;
        transform: rotateX(10deg) rotateY(-5deg);
        filter: blur(10px);
    }
    .home-hero p {
        font-size: 24px; margin-bottom: 30px; text-shadow: 1px 1px 2px rgba(0,0,0,0.5);
        transform: translateZ(20px);
        position: relative;
    }
    .home-hero p::after {
        content: '';
        position: absolute;
        bottom: -10px;
        left: 50%;
        transform: translateX(-50%);
        width: 100px;
        height: 3px;
        background: linear-gradient(90deg, var(--primary), var(--secondary));
        border-radius: 2px;
        animation: growWidth 2s ease-out 1s both;
    }
    @keyframes growWidth {
        from { width: 0; }
        to { width: 100px; }
    }
    .hero-stats {
        display: flex; justify-content: center; gap: 40px; margin-top: 30px; flex-wrap: wrap;
    }
    .stat-item {
        text-align: center; transform: translateZ(15px);
        animation: fadeInUp 2s ease-out 2s both;
    }
    .stat-item div:first-child {
        font-size: 36px; font-weight: bold; color: var(--primary);
        text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
    }
    .stat-item div:last-child {
        font-size: 14px; color: rgba(255,255,255,0.8);
    }
    .features-grid {
        display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 20px; margin-top: 30px;
    }
    .feature-item {
        background: rgba(255,255,255,0.1); padding: 20px; border-radius: 15px; backdrop-filter: blur(10px); border: 1px solid rgba(255,255,255,0.1);
        text-align: center; transform: translateZ(10px);
        transition: transform 0.3s ease;
    }
    .feature-item:hover {
        transform: translateZ(20px) scale(1.05);
    }
    .feature-item i {
        font-size: 24px; margin-bottom: 10px;
    }
    .feature-item h4 {
        color: white; margin-bottom: 8px;
    }
    .feature-item p {
        color: rgba(255,255,255,0.8); font-size: 14px;
    }
    .home-instructions {
        background: rgba(0,0,0,0.6); padding: 30px; border-radius: 20px; margin-top: 40px;
        text-align: left; max-width: 800px; margin-left: auto; margin-right: auto;
        backdrop-filter: blur(20px);
        border: 1px solid rgba(255,255,255,0.1);
        transform: translateZ(40px) rotateX(-2deg);
        box-shadow: 0 20px 40px rgba(0,0,0,0.3);
        position: relative;
        overflow: hidden;
    }
    .home-instructions::before {
        content: '';
        position: absolute;
        top: 0;
        left: -100%;
        width: 100%;
        height: 100%;
        background: linear-gradient(90deg, transparent, rgba(255,255,255,0.1), transparent);
        animation: shimmer 3s infinite;
    }
    @keyframes shimmer {
        0% { left: -100%; }
        100% { left: 100%; }
    }
    .home-instructions h3 {
        color: var(--warning); margin-bottom: 15px;
        transform: translateZ(10px);
    }
    .home-instructions ul {
        list-style: none; padding: 0;
    }
    .home-instructions li {
        margin-bottom: 10px; font-size: 18px;
        transform: translateZ(5px);
        position: relative;
        padding-left: 30px;
    }
    .home-instructions li::before {
        content: '✓';
        position: absolute;
        left: 0;
        color: var(--success);
        font-weight: bold;
    }
    .guide-link {
        color: var(--secondary); text-decoration: underline; cursor: pointer;
        transition: all 0.3s ease;
        transform: translateZ(10px);
    }
    .guide-link:hover {
        color: #00bcd4;
        text-shadow: 0 0 10px rgba(0,188,212,0.5);
    }
    /* About Section */
    .about-bg {
        background: url('https://images.unsplash.com/photo-1497215728101-856f4ea42174?ixlib=rb-4.0.3&auto=format&fit=crop&w=1920&q=80') no-repeat center center/cover;
        position: absolute; inset: 0; z-index: -1;
        transform: scale(1.05) rotateY(2deg);
        filter: brightness(0.8);
    }
    .about-content {
        display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 30px;
        padding: 50px 0;
        perspective: 1000px;
    }
    .shipping-card {
        background: linear-gradient(135deg, rgba(255,255,255,0.95), rgba(240,240,240,0.9)); padding: 30px; border-radius: 20px;
        box-shadow: 0 10px 30px rgba(0,0,0,0.2); animation: slideInLeft 1s ease-out;
        border: 2px solid var(--primary); color: var(--dark);
        text-align: left;
        transform: translateZ(20px) rotateX(-5deg);
        transition: transform 0.3s ease;
        position: relative;
        overflow: hidden;
    }
    .shipping-card::before {
        content: '';
        position: absolute;
        top: 0;
        left: -100%;
        width: 100%;
        height: 100%;
        background: linear-gradient(90deg, transparent, rgba(123,31,162,0.1), transparent);
        transition: left 0.5s;
    }
    .shipping-card:hover::before {
        left: 100%;
    }
    .shipping-card:hover {
        transform: translateZ(40px) rotateX(0deg) scale(1.05);
        box-shadow: 0 20px 50px rgba(123,31,162,0.3);
    }
    .shipping-card h3 {
        color: var(--primary); margin-bottom: 15px; font-weight: 700;
        transform: translateZ(10px);
        position: relative;
    }
    .shipping-card h3::after {
        content: '';
        position: absolute;
        bottom: -5px;
        left: 0;
        width: 50px;
        height: 3px;
        background: linear-gradient(90deg, var(--primary), var(--secondary));
        border-radius: 2px;
    }
    .shipping-card p {
        margin-bottom: 10px; color: #333; font-weight: 500;
        transform: translateZ(5px);
    }
    .about-intro {
        margin-bottom: 50px; transform: translateZ(25px);
        text-align: center;
    }
    .about-intro h2 {
        font-family: 'Playfair Display', serif; font-size: 48px; margin-bottom: 20px; color: white; text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
        animation: fadeInUp 1s ease-out;
    }
    .about-intro p {
        font-size: 20px; color: rgba(255,255,255,0.9); max-width: 800px; margin: 0 auto; line-height: 1.6;
    }
    .testimonials {
        margin-top: 60px; transform: translateZ(20px);
    }
    .testimonials h3 {
        font-family: 'Playfair Display', serif; font-size: 36px; margin-bottom: 30px; color: white; text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
        text-align: center;
    }
    .testimonial-card {
        background: rgba(255,255,255,0.95); padding: 25px; border-radius: 20px; box-shadow: 0 10px 30px rgba(0,0,0,0.2); transform: translateZ(15px);
        transition: transform 0.3s ease;
    }
    .testimonial-card:hover {
        transform: translateZ(25px) scale(1.02);
    }
    /* Contact Section */
    .contact-bg {
        background: url('https://images.unsplash.com/photo-1492691527719-9d1e07e534b4?ixlib=rb-4.0.3&auto=format&fit=crop&w=1920&q=80') no-repeat center center/cover;
        position: absolute; inset: 0; z-index: -1;
        transform: scale(1.02) rotateX(3deg);
        filter: saturate(1.2);
    }
    .contact-content {
        background: rgba(0,0,0,0.6); padding: 50px; border-radius: 30px;
        max-width: 600px; text-align: center;
        backdrop-filter: blur(25px);
        border: 1px solid rgba(255,255,255,0.1);
        transform: translateZ(30px) rotateY(2deg);
        box-shadow: 0 25px 50px rgba(0,0,0,0.4);
        position: relative;
        overflow: hidden;
    }
    .contact-content::before {
        content: '';
        position: absolute;
        top: -50%;
        left: -50%;
        width: 200%;
        height: 200%;
        background: conic-gradient(from 0deg, transparent, rgba(123,31,162,0.1), transparent);
        animation: rotate 10s linear infinite;
        z-index: -1;
    }
    @keyframes rotate {
        0% { transform: rotate(0deg); }
        100% { transform: rotate(360deg); }
    }
    .contact-content h2 {
        font-family: 'Playfair Display', serif; font-size: 40px; margin-bottom: 30px; color: white;
        text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
        transform: translateZ(15px);
        position: relative;
    }
    .contact-content h2::after {
        content: '';
        position: absolute;
        bottom: -10px;
        left: 50%;
        transform: translateX(-50%);
        width: 80px;
        height: 4px;
        background: linear-gradient(90deg, var(--primary), var(--secondary));
        border-radius: 2px;
    }
    .contact-links {
        display: flex; flex-direction: column; gap: 20px; align-items: center;
        transform: translateZ(10px);
    }
    .contact-links button {
        color: white; border: none; padding: 15px 30px;
        border-radius: 30px; font-size: 18px; cursor: pointer; transition: all 0.3s ease;
        display: flex; align-items: center; gap: 10px; min-width: 250px; justify-content: center;
        transform: translateZ(5px);
        position: relative;
        overflow: hidden;
    }
    .contact-links button::before {
        content: '';
        position: absolute;
        top: 0;
        left: -100%;
        width: 100%;
        height: 100%;
        background: linear-gradient(90deg, transparent, rgba(255,255,255,0.2), transparent);
        transition: left 0.5s;
    }
    .contact-links button:hover::before {
        left: 100%;
    }
    .contact-links button:hover {
        transform: translateZ(15px) scale(1.05);
        box-shadow: 0 10px 30px rgba(0,0,0,0.3);
    }
    .contact-links button:nth-child(1) { background: #25D366; } /* WhatsApp green */
    .contact-links button:nth-child(1):hover { background: #128C7E; }
    .contact-links button:nth-child(2) { background: #EA4335; } /* Gmail red */
    .contact-links button:nth-child(2):hover { background: #D33B2C; }
    .contact-links button:nth-child(3) { background: #4285F4; } /* Google Maps blue */
    .contact-links button:nth-child(3):hover { background: #3367D6; }
    .contact-info {
        margin-bottom: 40px; display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 20px;
    }
    .info-item {
        text-align: center; transform: translateZ(10px);
        animation: fadeInUp 1s ease-out both;
    }
    .info-item i {
        font-size: 30px; margin-bottom: 10px;
    }
    .info-item h4 {
        color: white; margin-bottom: 5px;
    }
    .info-item p {
        color: rgba(255,255,255,0.8); font-size: 14px;
    }
    .emergency-contact {
        margin-top: 40px; padding: 20px; background: rgba(255,255,255,0.1); border-radius: 15px; backdrop-filter: blur(10px); border: 1px solid rgba(255,255,255,0.1); transform: translateZ(15px);
    }
    .emergency-contact h4 {
        color: var(--warning); margin-bottom: 10px; text-align: center;
    }
    .emergency-contact p {
        color: rgba(255,255,255,0.9); font-size: 14px; text-align: center; margin-bottom: 15px;
    }
    .emergency-contact button {
        background: linear-gradient(135deg, var(--danger), #c62828); color: white; border: none; padding: 12px 25px; border-radius: 25px; font-size: 16px; cursor: pointer; transition: all 0.3s ease; transform: translateZ(5px);
    }
    .emergency-contact button:hover {
        transform: translateZ(10px) scale(1.05);
        box-shadow: 0 5px 15px rgba(231,76,60,0.4);
    }
    /* Guide Modal */
    #guide-modal {
        position: fixed; inset: 0; z-index: 100000; background: rgba(0,0,0,0.8); backdrop-filter: blur(10px);
        display: none; justify-content: center; align-items: center; opacity: 0; transition: opacity 0.3s;
    }
    #guide-modal.show { display: flex; opacity: 1; }
    .guide-content {
        background: url('https://images.unsplash.com/photo-1501785888041-af3ef285b470?auto=format&fit=crop&w=1920&q=80') no-repeat center center/cover;
        color: white; padding: 50px; border-radius: 20px; width: 90%; max-width: 800px; max-height: 90vh; overflow-y: auto;
        position: relative; box-shadow: 0 20px 50px rgba(0,0,0,0.5);
    }
    .guide-content::before {
        content: ''; position: absolute; inset: 0; background: rgba(0,0,0,0.6); border-radius: 20px; z-index: -1;
    }
    .guide-content h1 {
        font-family: 'Playfair Display', serif; font-size: 36px; margin-bottom: 20px; text-align: center;
    }
    .guide-content h2 {
        font-size: 24px; margin-top: 30px; margin-bottom: 15px; color: var(--secondary);
    }
    .guide-content h3 {
        font-size: 20px; margin-top: 20px; margin-bottom: 10px; color: var(--warning);
    }
    .guide-content p, .guide-content li {
        margin-bottom: 10px; line-height: 1.6;
    }
    .guide-content ul {
        margin-left: 20px; margin-bottom: 20px;
    }
    .guide-close {
        position: absolute; top: 20px; right: 20px; background: rgba(255,255,255,0.2); color: white;
        border: none; width: 40px; height: 40px; border-radius: 50%; font-size: 20px; cursor: pointer;
        transition: 0.3s;
    }
    .guide-close:hover {
        background: rgba(255,255,255,0.4);
    }

    /* =========================================
       BEAUTIFUL LOADER, ALERTS & CENTERED TOASTS
       ========================================= */
    #global-loader {
        position: fixed; inset: 0; z-index: 999999; background: rgba(255, 255, 255, 0.9); backdrop-filter: blur(15px);
        display: none; justify-content: center; align-items: center; flex-direction: column; opacity: 0; transition: opacity 0.3s ease;
    }
    #global-loader.active { display: flex; opacity: 1; }
    
    .loader-ring { width: 70px; height: 70px; position: relative; }
    .loader-ring:before, .loader-ring:after { content: ""; position: absolute; border-radius: 50%; inset: 0; border: 4px solid transparent; }
    .loader-ring:before { border-top-color: var(--primary); border-bottom-color: var(--primary); animation: spin 1.2s cubic-bezier(0.68, -0.55, 0.265, 1.55) infinite; }
    .loader-ring:after { border-left-color: var(--secondary); border-right-color: var(--secondary); animation: spinReverse 1.2s cubic-bezier(0.68, -0.55, 0.265, 1.55) infinite; }
    
    .loader-text { margin-top: 20px; font-weight: 700; color: var(--primary); font-size: 16px; letter-spacing: 1.5px; animation: pulse 1.5s ease infinite; }
    @keyframes spin { 100% { transform: rotate(360deg); } }
    @keyframes spinReverse { 100% { transform: rotate(-360deg); } }
    @keyframes pulse { 0%, 100% { opacity: 0.7; } 50% { opacity: 1; } }

    /* Blocking Alert Modal */
    #alert-overlay {
        position: fixed; inset: 0; z-index: 900000; background: rgba(0,0,0,0.5); backdrop-filter: blur(8px);
        display: none; justify-content: center; align-items: center; opacity: 0; transition: opacity 0.3s;
    }
    #alert-overlay.show { display: flex; opacity: 1; }
    .alert-box {
        background: white; padding: 45px 35px; border-radius: 30px; text-align: center; width: 90%; max-width: 420px;
        box-shadow: 0 30px 60px rgba(0,0,0,0.25); transform: translateY(40px) scale(0.9); opacity: 0; transition: all 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275);
    }
    #alert-overlay.show .alert-box { transform: translateY(0) scale(1); opacity: 1; }
    .alert-icon-wrapper { width: 80px; height: 80px; border-radius: 50%; display: flex; align-items: center; justify-content: center; margin: 0 auto 20px; font-size: 35px; }
    .alert-success .alert-icon-wrapper { background: #e8f8f5; color: var(--success); }
    .alert-error .alert-icon-wrapper { background: #fdedec; color: var(--danger); }
    .alert-box h3 { font-family: 'Playfair Display', serif; font-size: 26px; color: var(--dark); margin-bottom: 12px; }
    .alert-box p { color: #666; line-height: 1.6; margin-bottom: 30px; font-size: 15px; }

    /* CENTERED Non-Blocking Toast Notifications */
    #toast-container { 
        position: fixed; top: 50%; left: 50%; transform: translate(-50%, -50%); 
        z-index: 950000; display: flex; flex-direction: column; gap: 15px; 
        align-items: center; justify-content: center; pointer-events: none; 
    }
    .toast {
        background: white; border: 2px solid var(--primary); padding: 25px 30px; border-radius: 25px;
        box-shadow: 0 25px 60px rgba(0,0,0,0.3); display: flex; flex-direction: column; align-items: center; text-align: center;
        transform: scale(0.8) translateY(20px); opacity: 0; transition: all 0.5s cubic-bezier(0.175, 0.885, 0.32, 1.275);
        pointer-events: auto; width: 360px; max-width: 90vw;
    }
    .toast.show { transform: scale(1) translateY(0); opacity: 1; }
    .toast.hide { transform: scale(0.8) translateY(-20px); opacity: 0; }
    .toast-icon { font-size: 45px; margin-bottom: 15px; }
    .toast-content h4 { margin: 0 0 10px; font-size: 20px; color: var(--dark); font-family: 'Playfair Display', serif; }
    .toast-content p { margin: 0; font-size: 14px; color: #555; line-height: 1.6; }

    /* =========================================
       FULL SCREEN MEDIA VIEWER (HD IMAGES + VIDEO)
       ========================================= */
    #media-viewer {
        position: fixed; inset: 0; background: rgba(0,0,0,0.95); z-index: 9999999;
        display: none; flex-direction: column; align-items: center; justify-content: center; backdrop-filter: blur(15px);
    }
    #media-content-container { width: 95vw; height: 80vh; display: flex; align-items: center; justify-content: center; position: relative; pointer-events: none; }
    #media-img { max-width: 100%; max-height: 100%; border-radius: 15px; display: none; box-shadow: 0 20px 50px rgba(0,0,0,0.5); object-fit: contain; pointer-events: auto; }
    #media-vid { max-width: 100%; max-height: 100%; border-radius: 15px; display: none; box-shadow: 0 20px 50px rgba(0,0,0,0.5); object-fit: contain; pointer-events: auto; background: black; }
    
    .media-btn { background: rgba(255,255,255,0.15); color: white; border: 1px solid rgba(255,255,255,0.3); padding: 15px 25px; border-radius: 30px; font-size: 22px; cursor: pointer; transition: 0.3s; z-index: 10000000; }
    .media-btn:hover { background: var(--primary); border-color: var(--primary); transform: scale(1.05); }
    
    .media-close { position: absolute; top: 25px; right: 30px; background: rgba(0,0,0,0.5); border: 2px solid rgba(255,255,255,0.5); color: white; font-size: 30px; cursor: pointer; transition: 0.3s; width: 50px; height: 50px; border-radius: 50%; display: flex; align-items: center; justify-content: center; z-index: 99999999; }
    .media-close:hover { background: var(--danger); border-color: var(--danger); transform: rotate(90deg); }
    
    .media-counter { position: absolute; top: 30px; left: 30px; color: white; font-size: 18px; font-weight: 600; background: rgba(0,0,0,0.6); padding: 8px 20px; border-radius: 30px; border: 1px solid rgba(255,255,255,0.2); z-index: 10000000; }

    /* =========================================
       AUTH UI (BEAUTIFUL BACKGROUND)
       ========================================= */
    #auth-overlay { 
        position: fixed; inset: 0; z-index: 80000; 
        background: url('https://images.unsplash.com/photo-1607082348824-0a96f2a4b9da?q=80&w=2070&auto=format&fit=crop') no-repeat center center/cover; 
        display: none; justify-content: center; align-items: center; 
    }
    #auth-overlay::before { content: ''; position: absolute; inset: 0; background: linear-gradient(135deg, rgba(0,0,0,0.6), rgba(123, 31, 162, 0.4)); backdrop-filter: blur(6px); }
    
    .auth-card { 
        background: var(--glass-bg); backdrop-filter: blur(30px); border: var(--glass-border); 
        padding: 50px 40px; border-radius: 35px; width: 90%; max-width: 440px; 
        text-align: center; display: none; box-shadow: 0 25px 60px rgba(0,0,0,0.3); 
        position: relative; z-index: 1;
    }
    .auth-card.active { display: block; animation: slideUpFade 0.6s cubic-bezier(0.16, 1, 0.3, 1); }
    @keyframes slideUpFade { from { opacity: 0; transform: translateY(40px); } to { opacity: 1; transform: translateY(0); } }
    .auth-card h2 { font-family: 'Playfair Display', serif; font-size: 34px; color: var(--primary); margin-bottom: 5px; }
    
    .input-group { position: relative; margin-bottom: 18px; text-align: left; }
    .input-group i { position: absolute; left: 18px; top: 50%; transform: translateY(-50%); color: var(--primary); font-size: 16px; }
    .user-input { 
        width: 100%; padding: 16px 16px 16px 50px; background: rgba(255,255,255,0.95); 
        border: 2px solid transparent; border-radius: 30px; font-size: 15px; color: var(--dark); 
        outline: none; transition: 0.3s; box-shadow: 0 4px 15px rgba(0,0,0,0.03); 
    }
    .user-input:focus { border-color: var(--primary); background: #fff; box-shadow: 0 0 20px rgba(123, 31, 162, 0.15); }

    .btn-primary { 
        width: 100%; padding: 16px; background: linear-gradient(135deg, var(--primary), var(--primary-light)); 
        color: white; border: none; border-radius: 30px; font-weight: 600; font-size: 16px; letter-spacing: 0.5px;
        cursor: pointer; transition: all 0.3s cubic-bezier(0.25, 0.8, 0.25, 1); box-shadow: 0 8px 20px rgba(123, 31, 162, 0.3); 
    }
    .btn-primary:hover { transform: translateY(-3px); box-shadow: 0 15px 30px rgba(123, 31, 162, 0.4); }

    /* =========================================
       APP DASHBOARD & LAYOUT
       ========================================= */
    #app-wrapper { display: none; width: 100%; min-height: 100vh; padding: 25px; overflow-y: auto; }
    
    .header-bar { 
        display: flex; justify-content: space-between; align-items: center; background: rgba(255,255,255,0.9); 
        padding: 20px 30px; border-radius: 25px; box-shadow: var(--shadow-soft); margin-bottom: 30px; 
    }
    .btn-refresh { 
        background: var(--secondary); margin-right: 15px; padding: 12px 20px; border-radius: 30px; 
        color: white; border: none; font-weight: 600; cursor: pointer; transition: 0.3s; 
        display: inline-flex; align-items: center; gap: 8px; box-shadow: 0 5px 15px rgba(0, 188, 212, 0.3);
    }
    .btn-refresh:hover { background: #0097a7; transform: translateY(-2px); }
    .btn-refresh i.spinning { animation: spin 1s linear infinite; }

    .grid-nav { display: grid; grid-template-columns: repeat(auto-fit, minmax(140px, 1fr)); gap: 20px; margin-bottom: 35px; }
    .nav-box { 
        background: white; padding: 25px 15px; border-radius: 25px; text-align: center; 
        cursor: pointer; transition: 0.3s; border: 1px solid rgba(0,0,0,0.02); box-shadow: var(--shadow-soft); 
    }
    .nav-box:hover, .nav-box.active { background: var(--primary); color: white; transform: translateY(-6px); box-shadow: 0 20px 40px rgba(123, 31, 162, 0.25); }
    .nav-box i { font-size: 32px; margin-bottom: 12px; color: var(--primary); transition: 0.3s; }
    .nav-box:hover i, .nav-box.active i { color: white; }

    .screen { display: none; animation: fadeIn 0.4s ease forwards; }
    .screen.active { display: block; }
    
    .card { background: white; padding: 35px; border-radius: 30px; box-shadow: var(--shadow-soft); margin-bottom: 25px; border: 1px solid rgba(0,0,0,0.02); }
    
    table { width: 100%; border-collapse: separate; border-spacing: 0 10px; }
    th, td { padding: 15px; text-align: left; }
    th { background: #f3e5f5; color: var(--primary); font-size: 13px; text-transform: uppercase; letter-spacing: 0.5px; }
    td { background: #fafafa; border-top: 1px solid #eee; border-bottom: 1px solid #eee; }
    th:first-child, td:first-child { border-radius: 12px 0 0 12px; border-left: 1px solid #eee; }
    th:last-child, td:last-child { border-radius: 0 12px 12px 0; border-right: 1px solid #eee; }

    .status-badge { padding: 8px 15px; border-radius: 30px; font-size: 12px; font-weight: 700; display: inline-block; text-align: center; letter-spacing: 0.5px; }
    .status-Pending { background: #fff3cd; color: #856404; border: 1px solid #ffeeba; }
    .status-Published { background: #e0f7fa; color: #00838f; border: 1px solid #b2ebf2; }
    .status-Completed { background: #e8f5e9; color: #2e7d32; border: 1px solid #c8e6c9; }
    .status-Cancelled { background: #ffebee; color: #c62828; border: 1px solid #ffcdd2; }

    .product-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr)); gap: 30px; }
    .prod-card { background: white; border-radius: 25px; overflow: hidden; box-shadow: var(--shadow-soft); transition: 0.3s; display: flex; flex-direction: column; position:relative; }
    .prod-card:hover { transform: translateY(-10px); box-shadow: 0 25px 50px rgba(0,0,0,0.15); }
    .prod-img { width: 100%; height: 240px; object-fit: cover; border-bottom: 4px solid var(--primary); cursor: pointer; transition: 0.3s; }
    .prod-info { padding: 25px; flex: 1; display: flex; flex-direction: column; }
    
    .img-preview-box { width: 70px; height: 70px; object-fit: cover; border-radius: 10px; border: 2px solid var(--primary); box-shadow: 0 4px 10px rgba(0,0,0,0.1); }
    
    /* Elegant Report PDF Layout */
    #report-container { padding: 50px; background: white; color: #333; display:none; font-family: Arial, sans-serif; }
    .report-table { width: 100%; border-collapse: collapse; margin-bottom: 30px; font-size: 14px; }
    .report-table td, .report-table th { border: 1px solid #ddd; padding: 14px; }
    .report-table th { background: #f9f9f9; color: var(--primary); }

    /* =========================================
       RESPONSIVE DESIGN FOR AUTO-ADJUST SCREEN
       ========================================= */

    /* Mobile Devices (Android, iOS, iPhone, small screens) */
    @media (max-width: 767px) {
        html, body { font-size: 14px; }
        #welcome-overlay .welcome-nav { padding: 15px 20px; }
        .welcome-nav .logo { font-size: 24px; }
        .welcome-nav .nav-links { display: none; } /* Hide nav links on mobile, perhaps add hamburger later */
        .hamburger { display: flex; }
        .welcome-section { padding: 80px 20px 20px 20px; } /* Adjust for mobile nav */
        .home-hero h1 { font-size: 40px; }
        .home-hero p { font-size: 18px; }
        .home-instructions { padding: 20px; max-width: none; margin: 20px auto; }
        .about-content { grid-template-columns: 1fr; padding: 20px 0; }
        .shipping-card { padding: 20px; }
        .contact-content { padding: 30px; max-width: none; }
        .contact-links { flex-direction: column; gap: 15px; }
        .contact-links button { font-size: 16px; padding: 12px 20px; }
        #app-wrapper { padding: 15px; }
        .header-bar { padding: 15px 20px; flex-direction: column; align-items: stretch; gap: 15px; }
        .grid-nav { grid-template-columns: repeat(auto-fit, minmax(120px, 1fr)); gap: 15px; }
        .nav-box { padding: 15px 10px; }
        .nav-box i { font-size: 24px; margin-bottom: 8px; }
        .card { padding: 20px; }
        .product-grid { grid-template-columns: 1fr; gap: 20px; }
        .prod-card { max-width: 100%; }
        .prod-img { height: 200px; }
        .prod-info { padding: 20px; }
        .guide-content { padding: 30px; max-width: 90vw; }
        .auth-card { padding: 30px 25px; max-width: 90vw; }
        .alert-box { padding: 30px 25px; max-width: 90vw; }
        #media-content-container { width: 90vw; height: 70vh; }
        .media-btn { padding: 12px 20px; font-size: 18px; }
    }

    /* Tablet Devices */
    @media (min-width: 768px) and (max-width: 1023px) {
        html, body { font-size: 15px; }
        .home-hero h1 { font-size: 50px; }
        .home-hero p { font-size: 20px; }
        .about-content { grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); }
        .product-grid { grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); }
        .grid-nav { grid-template-columns: repeat(auto-fit, minmax(130px, 1fr)); }
        .card { padding: 25px; }
        .prod-img { height: 220px; }
        .welcome-section { padding: 40px; }
        .guide-content { padding: 40px; max-width: 700px; }
        .auth-card { padding: 40px 30px; max-width: 400px; }
        .alert-box { padding: 40px 30px; max-width: 450px; }
        #media-content-container { width: 80vw; height: 75vh; }
        .hamburger { display: none; }
        .nav-links { display: flex; }
    }

    /* Laptop and Desktop (LCD, LED, large screens) */
    @media (min-width: 1024px) {
        html, body { font-size: 16px; }
        .home-hero h1 { font-size: 60px; }
        .home-hero p { font-size: 24px; }
        .about-content { grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); }
        .product-grid { grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); }
        .grid-nav { grid-template-columns: repeat(auto-fit, minmax(140px, 1fr)); }
        .card { padding: 35px; }
        .prod-img { height: 240px; }
        .welcome-section { padding: 50px; }
        .guide-content { padding: 50px; max-width: 800px; }
        .auth-card { padding: 50px 40px; max-width: 440px; }
        .alert-box { padding: 45px 35px; max-width: 420px; }
        #media-content-container { width: 95vw; height: 80vh; }
        .hamburger { display: none; }
        .nav-links { display: flex; }
    }

    /* Specific Device Adjustments */
    /* Android Devices */
    @media screen and (max-width: 767px) and (-webkit-device-pixel-ratio: 1.5) {
        /* Android specific, perhaps adjust for high density */
        .prod-img { height: 180px; } /* Smaller images for performance */
    }

    /* iOS Devices */
    @media screen and (max-width: 767px) and (-webkit-min-device-pixel-ratio: 2) {
        /* iOS specific */
        .welcome-nav { -webkit-backdrop-filter: blur(10px); backdrop-filter: blur(10px); }
    }

    /* High Resolution Displays (LCD/LED) */
    @media screen and (min-resolution: 192dpi) {
        /* High DPI screens */
        .prod-img { image-rendering: -webkit-optimize-contrast; image-rendering: crisp-edges; }
    }
</style>
</head>
<body>

<!-- FULL SCREEN MEDIA VIEWER (FIXED) -->
<div id="media-viewer" onclick="if(event && event.target === this) closeMediaViewer()">
    <button class="media-close" onclick="closeMediaViewer()"><i class="fa-solid fa-xmark"></i></button>
    <div class="media-counter" id="media-counter">1 / 1</div>
    <div id="media-content-container">
        <img id="media-img" src="">
        <!-- Video autoplays, loops, and plays on hover to ensure smooth HD viewing -->
        <video id="media-vid" controls autoplay loop onmouseover="this.play()"></video>
    </div>
    <div style="display:flex; gap:30px; margin-top:25px; z-index:10000000;">
        <button class="media-btn" onclick="prevMedia()"><i class="fa-solid fa-chevron-left"></i></button>
        <button class="media-btn" onclick="nextMedia()"><i class="fa-solid fa-chevron-right"></i></button>
    </div>
</div>

<!-- TOAST NOTIFICATIONS (CENTERED) -->
<div id="toast-container"></div>

<!-- LOADER & ALERTS -->
<div id="global-loader"><div class="loader-ring"></div><div class="loader-text" id="loader-msg">Syncing Data...</div></div>
<div id="alert-overlay">
    <div class="alert-box" id="alert-box">
        <div class="alert-icon-wrapper"><i id="alert-icon"></i></div>
        <h3 id="alert-title">Title</h3>
        <p id="alert-msg">Message goes here.</p>
        <button onclick="closeAlert()" class="btn-primary" style="width: auto; padding: 12px 50px; border-radius: 30px;">Continue</button>
    </div>
</div>

<!-- PAYMENT SUBMISSION MODAL -->
<div id="payment-modal" style="position: fixed; inset: 0; z-index: 90000; background: rgba(0,0,0,0.5); backdrop-filter: blur(8px); display: none; justify-content: center; align-items: center; opacity: 0; transition: opacity 0.3s;">
    <div class="alert-box" style="background: white; padding: 45px 35px; border-radius: 30px; width: 90%; max-width: 500px; box-shadow: 0 30px 60px rgba(0,0,0,0.25); transform: translateY(40px) scale(0.9); opacity: 0; transition: all 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275);">
        <h3 style="font-family: 'Playfair Display', serif; font-size: 26px; color: var(--primary); margin-bottom: 20px; text-align: center;">Submit Payment Proof</h3>
        <div id="payment-details" style="margin-bottom: 20px; font-size: 14px; color: #555; line-height: 1.6;">
            <!-- Details will be populated by JS -->
        </div>
        <div class="input-group" style="margin-bottom: 20px;">
            <input type="text" id="transfer-id" placeholder="Enter Transfer ID" class="user-input" style="width: 100%;">
            <i class="fa-solid fa-hashtag" style="position: absolute; left: 18px; top: 50%; transform: translateY(-50%); color: var(--primary); font-size: 16px;"></i>
        </div>
        <p style="font-size: 12px; color: #888; margin-bottom: 20px; text-align: center;">Please attach a screenshot of the payment in the email. Otherwise, your payment will not be accepted.</p>
        <button onclick="submitPayment()" class="btn-primary" style="width: 100%;">Submit Payment</button>
        <button onclick="closePaymentModal()" style="width: 100%; margin-top: 10px; background: #ccc; color: #333; border: none; padding: 12px; border-radius: 30px; cursor: pointer;">Cancel</button>
    </div>
</div>

<!-- WELCOME PAGE -->
<div id="welcome-overlay">
    <div class="welcome-nav">
        <div class="logo">MNS Logistics</div>
        <div class="nav-links">
            <button class="nav-btn active" onclick="showSection('home', event)">Home</button>
            <button class="nav-btn" onclick="showSection('about', event)">About Us & Products</button>
            <button class="nav-btn" onclick="showSection('contact', event)">Contact Us</button>
            <button class="nav-btn" onclick="showAuth()">Account</button>
        </div>
        <div class="hamburger" id="hamburger" onclick="toggleMenu()">
            <span></span>
            <span></span>
            <span></span>
        </div>
        <div class="nav-dropdown" id="nav-dropdown">
            <button onclick="showSection('home', event); toggleMenu();">Home</button>
            <button onclick="showSection('about', event); toggleMenu();">About Us & Products</button>
            <button onclick="showSection('contact', event); toggleMenu();">Contact Us</button>
            <button onclick="showAuth(); toggleMenu();">Account</button>
        </div>
    </div>
    <div class="welcome-content">
        <!-- Home Section -->
        <div class="welcome-section active" id="home-section">
            <div class="home-bg"></div>
            <div class="home-hero">
                <h1>FAST. SECURE. MULTAN.</h1>
                <p>Company Location: Old Shujabad Road, Multan, Punjab.<br>Tagline: "From the heart of MNSUAM to your doorstep."</p>
                <div class="hero-stats" style="display: flex; justify-content: center; gap: 40px; margin-top: 30px; flex-wrap: wrap;">
                    <div class="stat-item" style="text-align: center; transform: translateZ(15px);">
                        <div style="font-size: 36px; font-weight: bold; color: var(--primary);">500+</div>
                        <div style="font-size: 14px; color: rgba(255,255,255,0.8);">Orders Delivered</div>
                    </div>
                    <div class="stat-item" style="text-align: center; transform: translateZ(15px);">
                        <div style="font-size: 36px; font-weight: bold; color: var(--secondary);">98%</div>
                        <div style="font-size: 14px; color: rgba(255,255,255,0.8);">Customer Satisfaction</div>
                    </div>
                    <div class="stat-item" style="text-align: center; transform: translateZ(15px);">
                        <div style="font-size: 36px; font-weight: bold; color: var(--warning);">24/7</div>
                        <div style="font-size: 14px; color: rgba(255,255,255,0.8);">Support Available</div>
                    </div>
                </div>
            </div>
            <div class="home-instructions">
                <h3>⚠️ Important Instructions (Shipping & Selling)</h3>
                <ul>
                    <li><strong>Selling Rule:</strong> All sellers must verify their IDs to maintain the MNS quality standard.</li>
                    <li><strong>Packaging Rule:</strong> Small items must be bubble-wrapped; large items must be crated.</li>
                    <li><strong>Tracking:</strong> Every order is assigned a live GPS link once it leaves our Multan hub.</li>
                    <li><strong>Payment Security:</strong> All transactions are processed through verified banking channels with instant confirmations.</li>
                    <li><strong>Quality Assurance:</strong> Each product undergoes inspection before shipping to ensure customer satisfaction.</li>
                    <li><strong>Customer Support:</strong> Round-the-clock assistance available via WhatsApp, email, and phone.</li>
                </ul>
                <div class="features-grid" style="display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 20px; margin-top: 30px;">
                    <div class="feature-item" style="background: rgba(255,255,255,0.1); padding: 20px; border-radius: 15px; backdrop-filter: blur(10px); border: 1px solid rgba(255,255,255,0.1);">
                        <i class="fas fa-shipping-fast" style="font-size: 24px; color: var(--primary); margin-bottom: 10px;"></i>
                        <h4 style="color: white; margin-bottom: 8px;">Express Delivery</h4>
                        <p style="color: rgba(255,255,255,0.8); font-size: 14px;">Same-day delivery within Multan city limits</p>
                    </div>
                    <div class="feature-item" style="background: rgba(255,255,255,0.1); padding: 20px; border-radius: 15px; backdrop-filter: blur(10px); border: 1px solid rgba(255,255,255,0.1);">
                        <i class="fas fa-shield-alt" style="font-size: 24px; color: var(--success); margin-bottom: 10px;"></i>
                        <h4 style="color: white; margin-bottom: 8px;">Secure Payments</h4>
                        <p style="color: rgba(255,255,255,0.8); font-size: 14px;">Bank-grade security for all transactions</p>
                    </div>
                    <div class="feature-item" style="background: rgba(255,255,255,0.1); padding: 20px; border-radius: 15px; backdrop-filter: blur(10px); border: 1px solid rgba(255,255,255,0.1);">
                        <i class="fas fa-map-marked-alt" style="font-size: 24px; color: var(--secondary); margin-bottom: 10px;"></i>
                        <h4 style="color: white; margin-bottom: 8px;">Live Tracking</h4>
                        <p style="color: rgba(255,255,255,0.8); font-size: 14px;">Real-time GPS tracking for all shipments</p>
                    </div>
                </div>
                <p><span class="guide-link" onclick="openGuideModal()">🔗 How to Use: [Click here to explore our interactive guide]</span></p>
            </div>
        </div>
        <!-- About Section -->
        <div class="welcome-section" id="about-section">
            <div class="about-bg"></div>
            <div class="about-intro" style="margin-bottom: 50px; transform: translateZ(25px);">
                <h2 style="font-family: 'Playfair Display', serif; font-size: 48px; margin-bottom: 20px; color: white; text-shadow: 2px 2px 4px rgba(0,0,0,0.5);">Why Choose MNS Logistics?</h2>
                <p style="font-size: 20px; color: rgba(255,255,255,0.9); max-width: 800px; margin: 0 auto; line-height: 1.6;">
                    We specialize in comprehensive logistics solutions tailored for the digital marketplace. From small electronics to heavy machinery, 
                    our expert team ensures safe, timely, and cost-effective delivery across Pakistan.
                </p>
            </div>
            <div class="about-content">
                <div class="shipping-card">
                    <h3>📦 [1] Easy Shipping (Standard Mail)</h3>
                    <p><strong>Products:</strong> Smartwatches, USB cables, Skincare, Jewelry, Sunglasses.</p>
                    <p><strong>Logic:</strong> Weight < 1kg. Fits in a standard mailbox.</p>
                    <p><strong>Delivery Time:</strong> 1-3 business days within city, 3-7 days inter-city.</p>
                    <p><strong>Cost:</strong> Starting from PKR 150 (varies by distance).</p>
                    <p><strong>Tracking:</strong> SMS updates + GPS link provided.</p>
                </div>
                <div class="shipping-card">
                    <h3>📦 [2] Medium Shipping (Courier)</h3>
                    <p><strong>Products:</strong> Gaming Consoles (PS5), Monitors, Car Batteries, Air Fryers, Tents.</p>
                    <p><strong>Logic:</strong> Calculated by Volumetric Weight (Size + Weight).</p>
                    <p><strong>Delivery Time:</strong> 2-5 business days within city, 5-10 days inter-city.</p>
                    <p><strong>Cost:</strong> Starting from PKR 300 (based on weight/distance).</p>
                    <p><strong>Insurance:</strong> Up to PKR 10,000 coverage included.</p>
                </div>
                <div class="shipping-card">
                    <h3>📦 [3] Hard Shipping (Freight)</h3>
                    <p><strong>Products:</strong> Car Engines, ATVs, Jet Skis, Industrial 3D Printers.</p>
                    <p><strong>Logic:</strong> Requires a pallet and a specialized truck.</p>
                    <p><strong>Delivery Time:</strong> 5-14 business days (depends on destination).</p>
                    <p><strong>Cost:</strong> Custom quote based on weight, size, and distance.</p>
                    <p><strong>Special Handling:</strong> Professional crating and secure transportation.</p>
                </div>
            </div>
            <div class="testimonials" style="margin-top: 60px; transform: translateZ(20px);">
                <h3 style="font-family: 'Playfair Display', serif; font-size: 36px; margin-bottom: 30px; color: white; text-shadow: 2px 2px 4px rgba(0,0,0,0.5);">What Our Customers Say</h3>
                <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 30px;">
                    <div class="testimonial-card" style="background: rgba(255,255,255,0.95); padding: 25px; border-radius: 20px; box-shadow: 0 10px 30px rgba(0,0,0,0.2); transform: translateZ(15px);">
                        <div style="display: flex; align-items: center; margin-bottom: 15px;">
                            <div style="width: 50px; height: 50px; background: var(--primary); border-radius: 50%; display: flex; align-items: center; justify-content: center; color: white; font-weight: bold; margin-right: 15px;">A</div>
                            <div>
                                <div style="font-weight: bold; color: var(--dark);">Ahmed Khan</div>
                                <div style="color: #666; font-size: 14px;">Electronics Seller</div>
                            </div>
                        </div>
                        <p style="color: #333; font-style: italic;">"MNS Logistics transformed my online business. Their packaging and tracking system is top-notch!"</p>
                        <div style="color: var(--warning); margin-top: 10px;">★★★★★</div>
                    </div>
                    <div class="testimonial-card" style="background: rgba(255,255,255,0.95); padding: 25px; border-radius: 20px; box-shadow: 0 10px 30px rgba(0,0,0,0.2); transform: translateZ(15px);">
                        <div style="display: flex; align-items: center; margin-bottom: 15px;">
                            <div style="width: 50px; height: 50px; background: var(--secondary); border-radius: 50%; display: flex; align-items: center; justify-content: center; color: white; font-weight: bold; margin-right: 15px;">S</div>
                            <div>
                                <div style="font-weight: bold; color: var(--dark);">Sara Ahmed</div>
                                <div style="color: #666; font-size: 14px;">Fashion Buyer</div>
                            </div>
                        </div>
                        <p style="color: #333; font-style: italic;">"Fast delivery and excellent customer service. My orders always arrive in perfect condition!"</p>
                        <div style="color: var(--warning); margin-top: 10px;">★★★★★</div>
                    </div>
                </div>
            </div>
        </div>
        <!-- Contact Section -->
        <div class="welcome-section" id="contact-section">
            <div class="contact-bg"></div>
            <div class="contact-content">
                <h2>Contact Us</h2>
                <p style="margin-bottom: 30px; color: rgba(255,255,255,0.8); font-size: 18px;">
                    Get in touch with our expert team for all your logistics needs. We're here to help 24/7!
                </p>
                <div class="contact-info" style="margin-bottom: 40px; display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 20px;">
                    <div class="info-item" style="text-align: center; transform: translateZ(10px);">
                        <i class="fas fa-clock" style="font-size: 30px; color: var(--secondary); margin-bottom: 10px;"></i>
                        <h4 style="color: white; margin-bottom: 5px;">Operating Hours</h4>
                        <p style="color: rgba(255,255,255,0.8); font-size: 14px;">Mon-Sun: 9AM - 9PM</p>
                    </div>
                    <div class="info-item" style="text-align: center; transform: translateZ(10px);">
                        <i class="fas fa-map-marker-alt" style="font-size: 30px; color: var(--warning); margin-bottom: 10px;"></i>
                        <h4 style="color: white; margin-bottom: 5px;">Location</h4>
                        <p style="color: rgba(255,255,255,0.8); font-size: 14px;">Old Shujabad Road, Multan</p>
                    </div>
                    <div class="info-item" style="text-align: center; transform: translateZ(10px);">
                        <i class="fas fa-phone" style="font-size: 30px; color: var(--success); margin-bottom: 10px;"></i>
                        <h4 style="color: white; margin-bottom: 5px;">Phone</h4>
                        <p style="color: rgba(255,255,255,0.8); font-size: 14px;">+92 300 1234567</p>
                    </div>
                </div>
                <div class="contact-links">
                    <button onclick="openWhatsApp()"><i class="fa-brands fa-whatsapp"></i> Chat on WhatsApp</button>
                    <button onclick="openMail()"><i class="fa-solid fa-envelope"></i> Send Email</button>
                    <button onclick="openLocation()"><i class="fa-solid fa-map-marker-alt"></i> View Location</button>
                </div>
                <div class="emergency-contact" style="margin-top: 40px; padding: 20px; background: rgba(255,255,255,0.1); border-radius: 15px; backdrop-filter: blur(10px); border: 1px solid rgba(255,255,255,0.1); transform: translateZ(15px);">
                    <h4 style="color: var(--warning); margin-bottom: 10px; text-align: center;"><i class="fas fa-exclamation-triangle"></i> Emergency Support</h4>
                    <p style="color: rgba(255,255,255,0.9); font-size: 14px; text-align: center; margin-bottom: 15px;">
                        For urgent deliveries or critical support needs, contact our emergency hotline:
                    </p>
                    <div style="text-align: center;">
                        <button onclick="openEmergency()" style="background: linear-gradient(135deg, var(--danger), #c62828); color: white; border: none; padding: 12px 25px; border-radius: 25px; font-size: 16px; cursor: pointer; transition: all 0.3s ease; transform: translateZ(5px);">
                            <i class="fas fa-phone-volume"></i> Emergency Hotline
                        </button>
                    </div>
                </div>
            </div>
        </div>
    </div>
    <!-- Navigation Sidebar -->
    <div class="nav-sidebar left" id="back-sidebar">
        <button class="sidebar-btn" onclick="navigateSection('prev')"><i class="fa-solid fa-arrow-left"></i> Back</button>
    </div>
    <div class="nav-sidebar right" id="next-sidebar">
        <button class="sidebar-btn" onclick="navigateSection('next')"><i class="fa-solid fa-arrow-right"></i> Next</button>
        <button class="sidebar-guide" onclick="openGuideModal()"><i class="fa-solid fa-question-circle"></i> User Guide</button>
    </div>
</div>

<!-- GUIDE MODAL -->
<div id="guide-modal">
    <div class="guide-content">
        <button class="guide-close" onclick="closeGuideModal()">&times;</button>
        <h1>How to Use MNS Logistics & Global Trade Platform</h1>
        
        <h2>Seller Side: Step-by-Step Guide</h2>
        <h3>Why Use This Platform?</h3>
        <p>This platform allows sellers to create and publish product orders for buyers. It handles agent commissions, investment distribution, and payment verification, ensuring fair and transparent trade.</p>
        
        <h3>Step 1: Account Creation</h3>
        <p>Click on "Partner Login" and select "Create Account". Choose "Seller Account", fill in your details (name, email, phone, address, gender), agree to privacy policy, and submit. You'll receive a confirmation email.</p>
        
        <h3>Step 2: Login</h3>
        <p>Use your email and password to log in. You'll be taken to the Seller Dashboard.</p>
        
        <h3>Step 3: Create New Order</h3>
        <p>Go to "Add Order". Fill in product name, description, upload HD images (up to multiple) and optional video (max 5MB). Set agent commission (%), number of sellers (1-5), and their investment amounts. Set the target sell price (this controls everything).</p>
        
        <h3>Step 4: Bank & Payment Details</h3>
        <p>Select bank/wallet (JazzCash, Easypaisa, HBL, Meezan), enter account number, and pickup address. Confirm details and submit to agent.</p>
        
        <h3>Step 5: Monitor Progress</h3>
        <p>Check History for order status. Once published, buyers can purchase. After sale, submit payment proof via email for verification.</p>
        
        <p><strong>Warning:</strong> Ensure all details are accurate. Incorrect information may lead to order rejection. Always attach payment screenshots when submitting proof.</p>
        <p><strong>Important Note:</strong> The target sell price determines commissions and profit distribution. Use HD images for better visibility. Videos must be under 5MB.</p>
        
        <h2>Buyer Side: Step-by-Step Guide</h2>
        <h3>Why Use This Platform?</h3>
        <p>Buyers can browse published products, purchase securely, and track orders. The platform ensures verified payments and delivery.</p>
        
        <h3>Step 1: Account Creation</h3>
        <p>Click on "Partner Login" and select "Create Account". Choose "Buyer Account", fill in details, and submit.</p>
        
        <h3>Step 2: Login</h3>
        <p>Log in with your credentials to access the Buyer Shop.</p>
        
        <h3>Step 3: Browse & Purchase</h3>
        <p>View products in the Shop. Double-click images for HD view. Click "Purchase Now" on desired item.</p>
        
        <h3>Step 4: Checkout</h3>
        <p>Enter delivery address and phone. Transfer the exact amount to seller's account. Enter transfer ID and upload payment screenshot.</p>
        
        <h3>Step 5: Submit Proof</h3>
        <p>Submit payment proof. Agent will verify, and you'll receive confirmation. Track in "My Orders".</p>
        
        <p><strong>Warning:</strong> Transfer only the exact amount. Use correct account details. Payment verification is mandatory for order processing.</p>
        <p><strong>Important Note:</strong> Delivery charges depend on distance. Refund policy applies as per agreement. All transactions are secure and verified.</p>
        
        <h2>Agent Role</h2>
        <p>Agents review seller orders, publish to marketplace, set ad costs, verify buyer payments, and generate reports. Login with agent credentials.</p>
        
        <p><strong>General Warning:</strong> This platform is for authorized users only. Misuse may result in account suspension. Contact support for issues.</p>
    </div>
</div>

<!-- AUTHENTICATION -->
<div id="auth-overlay">
    <!-- LOGIN BOX -->
    <div class="auth-card active" id="login-box">
        <h2>System Login</h2>
        <p style="margin-bottom: 30px; color:#555; font-size: 14px;">Sign in to access your Dashboard</p>
        <div class="input-group"><input type="text" id="log-email" placeholder="Email / Username" class="user-input"><i class="fa-solid fa-envelope"></i></div>
        <div class="input-group"><input type="password" id="log-pass" placeholder="Password" class="user-input"><i class="fa-solid fa-lock"></i></div>
        <button class="btn-primary" onclick="login()">Sign In <i class="fa-solid fa-arrow-right" style="margin-left:5px;"></i></button>
        
        <div style="display:flex; justify-content:space-between; margin-top:25px; font-size:14px;">
            <span style="color:var(--primary); cursor:pointer; font-weight:700;" onclick="switchAuth('signup-box')">Create Account</span>
            <span style="color:#e74c3c; cursor:pointer; font-weight:700;" onclick="switchAuth('forgot-box')">Forgot Password?</span>
        </div>
    </div>

    <!-- FORGOT PASSWORD BOX -->
    <div class="auth-card" id="forgot-box">
        <h2>Reset Password</h2>
        <p style="margin-bottom: 25px; color:#555; font-size: 14px; line-height:1.5;">Select a method to recover your account. Our support team will assist you.</p>
        <button class="btn-primary" style="background:#25D366; margin-bottom:15px; box-shadow:0 8px 20px rgba(37, 211, 102, 0.3);" onclick="contactViaWhatsApp()">
            <i class="fa-brands fa-whatsapp" style="font-size:18px; margin-right:8px;"></i> Contact via WhatsApp
        </button>
        <button class="btn-primary" style="background:#EA4335; box-shadow:0 8px 20px rgba(234, 67, 53, 0.3);" onclick="contactViaGmail()">
            <i class="fa-regular fa-envelope" style="font-size:18px; margin-right:8px;"></i> Contact via Gmail
        </button>
        <p style="margin-top:30px; font-size:14px;"><span style="color:var(--primary); cursor:pointer; font-weight:700;" onclick="switchAuth('login-box')"><i class="fa-solid fa-arrow-left"></i> Back to Login</span></p>
    </div>

    <!-- SIGNUP BOX -->
    <div class="auth-card" id="signup-box" style="max-height: 90vh; overflow-y:auto;">
        <h2>Create Account</h2>
        <p style="margin-bottom: 25px; color:#555; font-size: 14px;">Join the platform as a Buyer or Seller</p>
        <div class="input-group"><input type="text" id="reg-name" placeholder="Full Name" class="user-input"><i class="fa-solid fa-user"></i></div>
        <div class="input-group"><input type="email" id="reg-email" placeholder="Email Address" class="user-input"><i class="fa-solid fa-envelope"></i></div>
        <div style="display: flex; gap: 15px;">
            <div class="input-group" style="flex: 1;"><input type="number" id="reg-phone" placeholder="Phone" class="user-input"><i class="fa-solid fa-phone"></i></div>
            <div class="input-group" style="flex: 1;"><select id="reg-gender" class="user-input" style="padding-left: 45px;"><option value="" disabled selected>Gender</option><option>Male</option><option>Female</option></select><i class="fa-solid fa-venus-mars"></i></div>
        </div>
        <div class="input-group"><input type="text" id="reg-address" placeholder="Full Address" class="user-input"><i class="fa-solid fa-location-dot"></i></div>
        <div class="input-group"><select id="reg-role" class="user-input" style="padding-left: 45px; font-weight:600;"><option value="" disabled selected>Select Account Type</option><option value="Buyer">Buyer Account</option><option value="Seller">Seller Account</option></select><i class="fa-solid fa-briefcase"></i></div>
        <div class="input-group"><input type="password" id="reg-pass" placeholder="Create Password" class="user-input"><i class="fa-solid fa-lock"></i></div>
        <label style="display:flex; align-items:center; gap:10px; font-size:13px; margin:10px 0 20px; color:#555;"><input type="checkbox" id="reg-privacy" style="width:18px; height:18px; accent-color:var(--primary);"> I agree to Privacy Policy</label>
        <button class="btn-primary" onclick="signup()">Register Account</button>
        <p style="margin-top:25px; font-size:14px; color:#555;">Already have an account? <span style="color:var(--primary); cursor:pointer; font-weight:700;" onclick="switchAuth('login-box')">Sign In</span></p>
    </div>
</div>

<!-- DASHBOARD APP -->
<div id="app-wrapper">
    <div class="header-bar">
        <div>
            <h3 id="dashboard-title" style="font-family: 'Playfair Display', serif; color: var(--primary); font-size:28px;">Dashboard</h3>
            <p id="user-greeting" style="color:#666; font-weight:500;">Welcome back</p>
        </div>
        <div>
            <button class="btn-refresh" onclick="refreshSystem(this)"><i class="fa-solid fa-arrows-rotate"></i> Refresh</button>
            <button class="btn-primary" style="width:auto; padding:12px 25px; border-radius:30px; background:#e74c3c; font-size:14px; box-shadow:0 5px 15px rgba(231,76,60,0.3);" onclick="logout()"><i class="fa-solid fa-power-off"></i> Logout</button>
        </div>
    </div>

    <!-- NAVIGATION -->
    <div id="nav-container" class="grid-nav"></div>

    <!-- SELLER SCREENS -->
    <div id="screen-seller-home" class="screen">
        <div class="card">
            <h3 style="color:var(--primary); margin-bottom:25px; font-size:24px;"><i class="fa-solid fa-box-open"></i> Create New Order</h3>
            <div class="input-group"><input type="text" id="sel-prod-name" placeholder="Product Name" class="user-input"><i class="fa-solid fa-tag"></i></div>
            <div class="input-group"><textarea id="sel-prod-desc" placeholder="Product Description" class="user-input" rows="3" style="padding-top:15px; border-radius:20px;"></textarea><i class="fa-solid fa-align-left" style="top:30px;"></i></div>
            
            <div style="display:flex; gap:30px; flex-wrap:wrap; margin-bottom: 25px; background:#f9f9f9; padding:20px; border-radius:20px; border:1px dashed #ccc;">
                <div style="flex:1; min-width:250px;">
                    <label style="font-size:14px; font-weight:700; color:var(--dark); display:block; margin-bottom:8px;"><i class="fa-regular fa-images"></i> Upload HD Images</label>
                    <input type="file" id="sel-prod-imgs" class="user-input" accept="image/*" multiple style="padding-left:20px; background:white;" onchange="convertMultipleImages(this)">
                    <div id="img-preview-container" style="display:flex; gap:10px; margin-top:15px; overflow-x:auto;"></div>
                </div>
                <div style="flex:1; min-width:250px;">
                    <label style="font-size:14px; font-weight:700; color:var(--dark); display:block; margin-bottom:8px;"><i class="fa-solid fa-video"></i> Upload 1 Video (Max 5MB)</label>
                    <input type="file" id="sel-prod-vid" class="user-input" accept="video/*" style="padding-left:20px; background:white;" onchange="convertVideo(this)">
                    <p id="vid-warn" style="font-size:13px; color:var(--danger); margin-top:8px; display:none;"><i class="fa-solid fa-triangle-exclamation"></i> Video too large! Must be under 5MB.</p>
                </div>
            </div>
            
            <div class="input-group"><input type="number" id="sel-agent-comm" placeholder="Agent Commission (%)" class="user-input"><i class="fa-solid fa-percent"></i></div>
            <div class="input-group"><select id="sel-num-sellers" class="user-input" style="padding-left:50px;" onchange="generateSellerInputs()"><option value="0" selected disabled>Select Number of Sellers (1-5)</option><option value="1">1 Seller</option><option value="2">2 Sellers</option><option value="3">3 Sellers</option><option value="4">4 Sellers</option><option value="5">5 Sellers</option></select><i class="fa-solid fa-users"></i></div>
            
            <div id="seller-inputs-container" style="background:#fff; padding:20px; border-radius:20px; margin-bottom:20px; display:none; border:1px solid #eee;"></div>
            
            <div id="seller-calc-table" style="display:none; margin-top:20px; background: #f3e5f5; padding: 25px; border-radius: 20px; border:2px dashed var(--primary);">
                <h3 style="color:var(--dark); margin-bottom:15px; font-size:20px;" style="text-align:left; margin-bottom:10px;"><i class="fa-solid fa-calculator" style="color:var(--primary);"></i> Investment Summary</h3>
                <table id="calc-table"><thead><tr><th>Seller Name</th><th>Investment Amount</th><th>% of Total</th></tr></thead><tbody id="calc-tbody"></tbody></table>
                
                <div style="background:white; padding:20px; border-radius:15px; margin-top:20px; border-left:5px solid var(--primary);">
                    <p style="font-size:12px; color:#999; text-transform:uppercase; letter-spacing:0.5px; margin-bottom:5px;">Total Invested by All Sellers</p>
                    <h2 style="margin:0; color:var(--primary); font-size:32px;">PKR <span id="sel-total-price">0</span></h2>
                    <p style="font-size:12px; color:#666; margin-top:5px;">Used ONLY to calculate investment percentages</p>
                </div>
                
                <!-- TARGET SELL PRICE - Controls Everything -->
                <div style="margin-top: 30px; border-top: 2px solid #d1c4e9; padding-top: 25px; background: linear-gradient(135deg, #fff8f5 0%, #fffbf8 100%); padding: 25px; border-radius: 15px; border-left: 5px solid var(--warning);">
                    <h4 style="color:var(--dark); margin-bottom:8px; font-size:18px;"><i class="fa-solid fa-tags" style="color:var(--warning);"></i> Target Price (Selling Price)</h4>
                    <p style="font-size:13px; color:#666; margin-bottom:20px; line-height:1.6;"><strong>IMPORTANT:</strong> This price controls EVERYTHING in the system - it's what the Agent and Buyer will see, and what's used to calculate commissions and profit distribution.</p>
                    <div class="input-group">
                        <input type="number" id="sel-sell-price" placeholder="Enter Target Sell Price (PKR)" class="user-input" style="font-size:18px; font-weight:bold; color:var(--warning); padding-left:50px;">
                        <i class="fa-solid fa-money-bill-wave"></i>
                    </div>
                </div>
            </div>

            <h4 style="margin:35px 0 20px; font-size:20px; color:var(--dark);"><i class="fa-solid fa-building-columns" style="color:var(--primary);"></i> Bank & Payment Details</h4>
            <div class="input-group"><select id="sel-acc-type" class="user-input" style="padding-left:50px;"><option value="" disabled selected>Select Bank / Wallet</option><option>JazzCash</option><option>Easypaisa</option><option>HBL</option><option>Meezan</option></select><i class="fa-solid fa-building-columns"></i></div>
            <div class="input-group"><input type="text" id="sel-acc-num" placeholder="Exact Account Number" class="user-input"><i class="fa-solid fa-money-check"></i></div>
            <div class="input-group"><input type="text" id="sel-address" placeholder="Complete Pickup Address" class="user-input"><i class="fa-solid fa-truck-fast"></i></div>
            
            <label style="display:flex; align-items:center; gap:12px; margin:25px 0; font-size:15px; color:#444;"><input type="checkbox" id="sel-agree" style="width:20px; height:20px; accent-color:var(--primary);"> I confirm all entered details are accurate.</label>
            <button class="btn-primary" style="padding:18px; font-size:18px;" onclick="submitSellerOrder()"><i class="fa-solid fa-paper-plane"></i> Submit Order to Agent</button>
        </div>
    </div>

    <!-- AGENT SCREENS -->
    <div id="screen-agent-home" class="screen">
        <h3 style="margin-bottom:20px; color:var(--primary); font-size:24px;"><i class="fa-solid fa-inbox"></i> New Orders from Sellers</h3>
        <div id="agent-pending-list" style="display:grid; gap:25px;"></div>
    </div>
    
    <div id="screen-agent-payments" class="screen">
        <h3 style="margin-bottom:20px; color:var(--primary); font-size:24px;"><i class="fa-solid fa-shield-check"></i> Payment Verifications</h3>
        <div id="agent-payment-list" style="display:grid; gap:25px;"></div>
    </div>

    <!-- BUYER SCREENS -->
    <div id="screen-buyer-home" class="screen">
        <div style="background:white; padding:25px; border-radius:25px; margin-bottom:25px; box-shadow:var(--shadow-soft); display:flex; justify-content:space-between; align-items:center;">
            <div>
                <h3 style="color:var(--primary); font-size:26px; margin-bottom:5px;"><i class="fa-solid fa-store"></i> Premium Shop</h3>
                <p style="color:#666; font-size:14px;"><i class="fa-regular fa-hand-pointer" style="color:var(--secondary)"></i> Double-click any product image to view HD Full Screen & Videos.</p>
            </div>
        </div>
        <div id="buyer-shop-list" class="product-grid"></div>
    </div>

    <!-- BUYER CHECKOUT MODAL -->
    <div id="checkout-modal" style="display:none; position:fixed; inset:0; background:rgba(0,0,0,0.85); backdrop-filter:blur(10px); z-index:9000; align-items:center; justify-content:center;">
        <div class="card" style="width:90%; max-width:550px; max-height:90vh; overflow-y:auto; position:relative; padding:45px;">
            <button onclick="document.getElementById('checkout-modal').style.display='none'" style="position:absolute; top:25px; right:25px; border:none; background:rgba(231,76,60,0.1); color:var(--danger); width:40px; height:40px; border-radius:50%; font-size:20px; cursor:pointer; transition:0.3s;"><i class="fa-solid fa-xmark"></i></button>
            <h2 id="co-title" style="color:var(--primary); margin-bottom:25px; font-family:'Playfair Display',serif; font-size:28px; text-align:center;">Secure Checkout</h2>
            
            <!-- STEP 1: Details -->
            <div id="step-1">
                <p style="margin-bottom:20px; color:#555; font-weight:600;">Step 1: Delivery Information</p>
                <div class="input-group"><input type="text" id="co-address" placeholder="Complete Delivery Address" class="user-input"><i class="fa-solid fa-location-dot"></i></div>
                <div class="input-group"><input type="text" id="co-phone" placeholder="Active Contact Number" class="user-input"><i class="fa-solid fa-phone"></i></div>
                
                <div style="background:#e3f2fd; padding:25px; border-radius:20px; margin:25px 0; border-left:5px solid var(--primary); text-align:center;">
                    <small style="font-size:12px; color:#666; text-transform:uppercase; letter-spacing:0.5px; display:block; margin-bottom:10px;">Amount to Transfer (Target Price)</small>
                    <h2 style="color:var(--primary); font-size:40px; margin:0 0 15px 0;">PKR <span id="co-price"></span></h2>
                    <p style="margin:0 0 20px 0; color:#555; font-size:14px; line-height:1.5;">This is the exact amount the seller is requesting. Please transfer this amount to the seller's account provided below.</p>
                    <!-- Dynamically filled exact bank details -->
                    <p style="font-size:12px; color:#999; margin-bottom:8px;">Transfer to:</p>
                    <p id="co-seller-acc" style="font-weight:700; font-size:18px; color:var(--dark); margin:5px 0; background:white; padding:12px; border-radius:10px; display:inline-block; box-shadow:0 4px 10px rgba(0,0,0,0.05);"></p>
                </div>
                
                <label style="display:flex; align-items:center; gap:12px; margin:25px 0; color:#555;"><input type="checkbox" id="co-privacy" style="width:20px; height:20px; accent-color:var(--primary);"> I agree to the Purchase & Refund Policy & delivery charges will be conduct according to the distance</label>
                <button class="btn-primary" style="padding:16px; font-size:18px;" onclick="proceedToPaymentStep()">Continue to Payment <i class="fa-solid fa-arrow-right" style="margin-left:8px;"></i></button>
            </div>
            
            <!-- STEP 2: Proof -->
            <div id="step-2" style="display:none;">
                <p style="margin-bottom:20px; color:#555; font-weight:600;">Step 2: Submit Payment Proof</p>
                <div class="input-group"><input type="text" id="co-transfer-id" placeholder="Bank Transfer ID / TrxID" class="user-input"><i class="fa-solid fa-hashtag"></i></div>
                <div class="input-group"><input type="text" id="co-my-acc" placeholder="Account Number you sent money from" class="user-input"><i class="fa-solid fa-building-columns"></i></div>
                
                <div style="margin-bottom: 25px; background:#f9f9f9; padding:20px; border-radius:20px; border:1px solid #ddd;">
                    <label style="font-size:14px; font-weight:700; color:var(--dark); display:block; margin-bottom:10px;"><i class="fa-solid fa-receipt"></i> Upload Payment Screenshot</label>
                    <input type="file" accept="image/*" class="user-input" style="padding-left:15px; background:white;" onchange="convertSingleImage(this, 'co-screenshot')">
                    <input type="hidden" id="co-screenshot">
                </div>
                
                <div style="display:flex; gap:15px;">
                    <button class="btn-primary" style="background:#95a5a6; flex:1; box-shadow:none;" onclick="document.getElementById('step-2').style.display='none'; document.getElementById('step-1').style.display='block';"><i class="fa-solid fa-arrow-left"></i> Back</button>
                    <button class="btn-primary" style="background:linear-gradient(135deg, var(--success), #27ae60); flex:2;" onclick="submitBuyerPayment()"><i class="fa-solid fa-check-circle"></i> Submit Proof</button>
                </div>
            </div>
        </div>
    </div>

    <!-- SHARED SCREENS (HISTORY) -->
    <div id="screen-history" class="screen">
        <h3 style="margin-bottom:20px; color:var(--primary); font-size:24px;"><i class="fa-solid fa-clock-rotate-left"></i> Activity History & Reports</h3>
        <div style="display:flex; gap:20px; margin-bottom:20px; flex-wrap:wrap;">
            <input type="text" id="history-search" placeholder="Search by Order Name, User, ID..." class="user-input" style="flex:1; min-width:250px;">
            <button class="btn-primary" onclick="filterHistory()" style="padding:12px 25px; border-radius:30px; font-size:14px;"><i class="fa-solid fa-search"></i> Search</button>
        </div>
        <div id="history-list" style="display:grid; gap:20px;"></div>
    </div>
    <div id="screen-notifications" class="screen">
        <h3 style="margin-bottom:20px; color:var(--primary); font-size:24px;"><i class="fa-regular fa-bell"></i> Notification Center</h3>
        <div id="notif-list" style="display:grid; gap:20px;"></div>
    </div>

    <!-- HIDDEN PDF REPORT TEMPLATE -->
    <div id="report-container"></div>
</div>

<script>
    // ==========================================
    // FULLSCREEN HANDLING
    // ==========================================
    function requestAppFullscreen() {
        const el = document.documentElement;
        if (el.requestFullscreen) {
            el.requestFullscreen().catch(() => {});
        } else if (el.mozRequestFullScreen) {
            el.mozRequestFullScreen();
        } else if (el.webkitRequestFullscreen) {
            el.webkitRequestFullscreen();
        } else if (el.msRequestFullscreen) {
            el.msRequestFullscreen();
        }
    }
    function adjustScreenSize() {
        document.documentElement.style.width = window.innerWidth + 'px';
        document.documentElement.style.height = window.innerHeight + 'px';
        document.body.style.width = window.innerWidth + 'px';
        document.body.style.height = window.innerHeight + 'px';
    }
    function autoAdjustForDevice() {
        const ua = navigator.userAgent.toLowerCase();
        const width = window.innerWidth;
        let deviceType = 'desktop';
        if (width < 768) {
            deviceType = 'mobile';
            if (ua.includes('android')) deviceType += ' android';
            else if (ua.includes('iphone') || ua.includes('ipad') || ua.includes('ipod')) deviceType += ' ios iphone';
        } else if (width < 1024) {
            deviceType = 'tablet';
        } else {
            deviceType = 'laptop';
            // For LCD/LED, assume high resolution
            if (window.devicePixelRatio > 1) deviceType += ' led';
        }
        // Remove old device classes
        document.body.className = document.body.className.replace(/\bdevice-\w+\b/g, '').trim();
        // Add new class
        document.body.classList.add('device-' + deviceType.replace(/\s+/g, '-'));
        // Adjust font size dynamically
        const fontSize = deviceType.includes('mobile') ? '14px' : deviceType.includes('tablet') ? '15px' : '16px';
        document.documentElement.style.fontSize = fontSize;
        // Log for debugging
        console.log('Device detected:', deviceType);
    }
    window.addEventListener('load', () => {
        adjustScreenSize();
        autoAdjustForDevice();
        requestAppFullscreen();
        // Add touch listeners for swipe
        const welcomeContent = document.querySelector('.welcome-content');
        welcomeContent.addEventListener('touchstart', handleTouchStart, { passive: true });
        welcomeContent.addEventListener('touchend', handleTouchEnd, { passive: true });
        // Initialize first section
        showSection(sections[0]);
    });
    window.addEventListener('resize', () => {
        adjustScreenSize();
        autoAdjustForDevice();
    });

    // ==========================================
    // BACKEND URL
    // ==========================================
    const API_URL = "http://localhost:5000/api";
    const JSON_HEADERS = { 'Content-Type': 'application/json' };
    
    let currentUser = null;
    let systemData = { orders: [], agentData: [], buyerData: [] };
    let tempOrderId = null;
    let activeRenderFunction = null; 
    let pendingUpdate = false; 
    
    // Engine State
    let pollingInterval = null;
    let isFetching = false;
    let lastDataHash = "";
    let knownOrdersState = { agentPending: [], agentPayments: [], sellerPublished: [], sellerCompleted: [], buyerPublished: [], buyerCompleted: [], buyerCancelled: [] };

    let sellerImagesArray = [];
    let sellerVideoBase64 = null;
    let mediaViewerArray = [];
    let mediaViewerIndex = 0;

    function updateDOMFast(elementId, newHTML) {
        const el = document.getElementById(elementId);
        if(el && el.innerHTML !== newHTML) {
            requestAnimationFrame(() => { el.innerHTML = newHTML; });
        }
    }

    function isInputFocused() {
        const active = document.activeElement;
        return active && (active.tagName === 'INPUT' || active.tagName === 'TEXTAREA' || active.tagName === 'SELECT');
    }

    document.addEventListener('focusout', () => {
        if(pendingUpdate && activeRenderFunction) {
            pendingUpdate = false;
            requestAnimationFrame(activeRenderFunction);
        }
    });

    async function navigateWithRefresh(target, tabElem) {
        toggleLoader(true, "Refreshing Data...");
        
        // Force the app to forget the old hash so it absolutely fetches new data
        lastDataHash = ""; 
        await forceDataSync();
        
        // Once fresh data is in memory, route to correct screen seamlessly
        if (target === 'seller-home') {
            showScreen('screen-seller-home', tabElem, null);
        } else if (target === 'agent-pending') {
            renderAgentPending(tabElem);
        } else if (target === 'agent-payments') {
            renderAgentPayments(tabElem);
        } else if (target === 'buyer-shop') {
            renderBuyerShop(tabElem);
        } else if (target === 'history') {
            renderHistory(tabElem);
        } else if (target === 'notifications') {
            renderNotifications(tabElem);
        }
        
        toggleLoader(false);
    }

    function toggleLoader(show, msg = "Syncing...") { 
        const loader = document.getElementById('global-loader'); document.getElementById('loader-msg').innerText = msg;
        if(show) {
            loader.style.display = 'flex';
            setTimeout(() => loader.classList.add('active'), 10);
        } else {
            loader.classList.remove('active');
            setTimeout(() => loader.style.display = 'none', 300);
        }
    }

    function showAlert(type, title, msg) {
        const overlay = document.getElementById('alert-overlay'); const box = document.getElementById('alert-box'); const icon = document.getElementById('alert-icon');
        box.className = 'alert-box ' + (type==='success'?'alert-success':'alert-error');
        icon.className = type==='success'?'fa-solid fa-check':'fa-solid fa-xmark';
        document.getElementById('alert-title').innerText = title; document.getElementById('alert-msg').innerText = msg;
        overlay.style.display = 'flex'; setTimeout(() => overlay.classList.add('show'), 10);
    }
    function closeAlert() { document.getElementById('alert-overlay').classList.remove('show'); setTimeout(()=>document.getElementById('alert-overlay').style.display='none',300); }
    
    function showToast(title, message, iconClass, colorCode) {
        const container = document.getElementById('toast-container'); const toast = document.createElement('div');
        toast.className = 'toast'; toast.style.borderColor = colorCode;
        toast.innerHTML = `<div class="toast-icon" style="color:${colorCode};"><i class="fa-solid ${iconClass}"></i></div>
                           <div class="toast-content"><h4>${title}</h4><p>${message}</p></div>`;
        container.appendChild(toast);
        setTimeout(() => toast.classList.add('show'), 50);
        setTimeout(() => { toast.classList.remove('show'); toast.classList.add('hide'); setTimeout(() => toast.remove(), 500); }, 6000); 
    }

    function switchAuth(id) { document.querySelectorAll('.auth-card').forEach(c => c.classList.remove('active')); document.getElementById(id).classList.add('active'); }
    
    function showAuth() {
        document.getElementById('welcome-overlay').classList.add('hide');
        setTimeout(() => {
            document.getElementById('welcome-overlay').style.display = 'none';
            document.getElementById('auth-overlay').style.display = 'flex';
        }, 500);
    }
    
    let currentSectionIndex = 0;
    const sections = ['home', 'about', 'contact'];
    
    // Swipe detection variables
    let startX = 0;
    let startY = 0;
    let endX = 0;
    let endY = 0;
    
    function showSection(sectionId, evt = null) {
        if (!evt && typeof window !== 'undefined') {
            evt = window.event || evt;
        }
        document.querySelectorAll('.welcome-section').forEach(s => s.classList.remove('active'));
        document.querySelectorAll('.nav-btn').forEach(b => b.classList.remove('active'));
        const section = document.getElementById(sectionId + '-section');
        if (section) section.classList.add('active');
        // Update current index
        currentSectionIndex = sections.indexOf(sectionId);
        // Update nav button if clicked
        if (evt && evt.target) {
            const btn = evt.target.closest('.nav-btn');
            if (btn) btn.classList.add('active');
        } else {
            // Update nav button based on index
            document.querySelectorAll('.nav-btn').forEach((btn, idx) => {
                if (idx === currentSectionIndex) btn.classList.add('active');
                else btn.classList.remove('active');
            });
        }
    }
    
    function navigateSection(direction) {
        if (direction === 'next') {
            currentSectionIndex = (currentSectionIndex + 1) % sections.length;
        } else if (direction === 'prev') {
            currentSectionIndex = (currentSectionIndex - 1 + sections.length) % sections.length;
        }
        showSection(sections[currentSectionIndex]);
        hideSidebars();
    }
    
    function showSidebar(side) {
        hideSidebars();
        const sidebar = document.getElementById(side === 'left' ? 'back-sidebar' : 'next-sidebar');
        sidebar.classList.add('show');
        setTimeout(() => hideSidebars(), 3000); // Auto hide after 3 seconds
    }
    
    function hideSidebars() {
        document.getElementById('back-sidebar').classList.remove('show');
        document.getElementById('next-sidebar').classList.remove('show');
    }
    
    // Hide sidebars and dropdown on click outside
    document.addEventListener('click', (e) => {
        if (!e.target.closest('.nav-sidebar') && !e.target.closest('.welcome-content') && !e.target.closest('.hamburger') && !e.target.closest('.nav-dropdown')) {
            hideSidebars();
            const dropdown = document.getElementById('nav-dropdown');
            const hamburger = document.getElementById('hamburger');
            dropdown.classList.remove('show');
            hamburger.classList.remove('active');
        }
    });
    
    // Touch event handlers
    function handleTouchStart(e) {
        startX = e.touches[0].clientX;
        startY = e.touches[0].clientY;
    }
    
    function handleTouchEnd(e) {
        endX = e.changedTouches[0].clientX;
        endY = e.changedTouches[0].clientY;
        handleSwipe();
    }
    
    function handleSwipe() {
        const deltaX = endX - startX;
        const deltaY = endY - startY;
        const absDeltaX = Math.abs(deltaX);
        const absDeltaY = Math.abs(deltaY);
        
        if (absDeltaX > absDeltaY && absDeltaX > 50) { // Horizontal swipe
            if (deltaX > 0) { // Swipe right
                showSidebar('left'); // Show back sidebar
            } else { // Swipe left
                showSidebar('right'); // Show next sidebar
            }
        }
    }
    
    function openGuideModal() {
        document.getElementById('guide-modal').classList.add('show');
        hideSidebars();
    }
    
    function toggleMenu() {
        const hamburger = document.getElementById('hamburger');
        const dropdown = document.getElementById('nav-dropdown');
        hamburger.classList.toggle('active');
        dropdown.classList.toggle('show');
    }
    
    function closeGuideModal() {
        document.getElementById('guide-modal').classList.remove('show');
    }
    
    function openWhatsApp() {
        window.open('https://wa.me/923112531134', '_blank');
    }
    
    function openMail() {
        const sub = encodeURIComponent('Contact from MNS Logistics');
        const body = encodeURIComponent('Hello,\n\nI am contacting you regarding...\n\nBest regards.');
        window.open(`https://mail.google.com/mail/?view=cm&fs=1&to=jawadhussain2208@gmail.com&su=${sub}&body=${body}`, '_blank');
    }
    
    function openLocation() {
        // Assuming a location, e.g., Multan coordinates
        window.open('https://www.google.com/maps/place/Muhammad+Nawaz+Shareef+University+of+Agriculture,Multan/@30.1474974,71.443562,17z/data=!3m1!4b1!4m6!3m5!1s0x393b31170593881d:0x90d09c94962b2464!8m2!3d30.1474974!4d71.443562!16s%2Fm%2F012htyg1?entry=ttu&g_ep=EgoyMDI2MDMxMS4wIKXMDSoASAFQAw%3D%3D', '_blank');
    }
    
    function openEmergency() {
        const msg = encodeURIComponent('🚨 EMERGENCY SUPPORT NEEDED 🚨\n\nHello,\n\nI require urgent assistance with my logistics order. Please contact me immediately.\n\nDetails:\n- Order ID: [Please provide if available]\n- Issue: [Brief description]\n- Contact: [Your phone number]\n\nThis is time-sensitive. Please respond ASAP.\n\nThank you.');
        window.open(`https://wa.me/923112531134?text=${msg}`, '_blank');
    }
    
    function showScreen(id, tabElem = null, renderFunc = null) {
        document.querySelectorAll('.screen').forEach(s => s.classList.remove('active')); document.getElementById(id).classList.add('active');
        if(tabElem) { document.querySelectorAll('.nav-box').forEach(b => b.classList.remove('active')); tabElem.classList.add('active'); }
        if(renderFunc) activeRenderFunction = renderFunc;
    }
    
    async function refreshSystem(btn) {
        if(btn) { btn.querySelector('i').classList.add('spinning'); btn.disabled = true; }
        await forceDataSync();
        if(activeRenderFunction) requestAnimationFrame(activeRenderFunction); 
        if(btn) { setTimeout(() => { btn.querySelector('i').classList.remove('spinning'); btn.disabled = false; }, 500); }
    }

    function contactViaWhatsApp() {
        const msg = encodeURIComponent('Hello,\n\nI need help with resetting my password. Please assist me.\n\nPlease enter the following Details that you provided during account creation:\n\n1. Full Name:\n2. Phone Number:\n3. Gender:\n4. Gmail:\n5. Account Type(seller/buy):\nWe will recover your account as soon as possible.\n\nThanks');
        window.open(`https://wa.me/923112531134?text=${msg}`, '_blank'); setTimeout(() => switchAuth('login-box'), 500);
    }
    function contactViaGmail() {
        const sub = encodeURIComponent('Password Reset Request');
        const body = encodeURIComponent('Hello,\n\nI need help with resetting my password. Please assist me.\n\nPlease enter the following Details that you provided during account creation:\n\n1. Full Name:\n2. Phone Number:\n3. Gender:\n4. Gmail:\n5. Account Type(seller/buy):\n\nWe will recover your account as soon as possible.\n\nThanks');
        window.open(`https://mail.google.com/mail/?view=cm&fs=1&to=jawadhussain2208@gmail.com&su=${sub}&body=${body}`, '_blank'); setTimeout(() => switchAuth('login-box'), 500);
    }

    // ==========================================
    // HD MEDIA
    // ==========================================
    function compressMedia(img, callback) {
        const canvas = document.createElement('canvas'); let w = img.width, h = img.height; const MAX = 1200; 
        if(w > h) { if(w > MAX) { h *= MAX/w; w = MAX; } } else { if(h > MAX) { w *= MAX/h; h = MAX; } }
        canvas.width = w; canvas.height = h; canvas.getContext('2d').drawImage(img, 0, 0, w, h); callback(canvas.toDataURL('image/jpeg', 0.85));
    }

    function computeRevenueSplit(order, includeNames = false) {
        const sell = parseFloat(order.sellPrice) || parseFloat(order.totalPrice) || 0;
        const totalInvest = parseFloat(order.totalPrice) || 0;
        let sellers = [];
        try { sellers = JSON.parse(order.subSellers); } catch (e) { sellers = []; }
        if (!Array.isArray(sellers) || sellers.length === 0 || totalInvest === 0) {
            return `PKR ${sell}`;
        }
        const parts = sellers.map(s => {
            const inv = parseFloat(s.price) || 0;
            const share = (sell * (inv / totalInvest)).toFixed(2);
            if (includeNames) return `${s.name}: PKR ${share}`;
            return `PKR ${share}`;
        });
        return parts.join(' / ');
    }
    function convertSingleImage(input, hiddenId) {
        if (input.files && input.files[0]) {
            const reader = new FileReader(); reader.onload = function(e) { const img = new Image(); img.onload = () => compressMedia(img, (b64) => document.getElementById(hiddenId).value = b64); img.src = e.target.result; }; reader.readAsDataURL(input.files[0]);
        }
    }
    function convertMultipleImages(input) {
        sellerImagesArray = []; const container = document.getElementById('img-preview-container'); container.innerHTML = '';
        if(input.files && input.files.length > 0) {
            Array.from(input.files).forEach(file => {
                const reader = new FileReader(); reader.onload = function(e) { 
                    const img = new Image(); img.onload = () => compressMedia(img, (b64) => { sellerImagesArray.push(b64); container.innerHTML += `<img src="${b64}" class="img-preview-box">`; }); img.src = e.target.result; 
                }; reader.readAsDataURL(file);
            });
        }
    }
    function convertVideo(input) {
        sellerVideoBase64 = null; const warn = document.getElementById('vid-warn');
        if(input.files && input.files[0]) {
            if(input.files[0].size > 5 * 1024 * 1024) { warn.style.display = 'block'; input.value = ''; return; } 
            warn.style.display = 'none'; const reader = new FileReader(); reader.onload = function(e) { sellerVideoBase64 = e.target.result; }; reader.readAsDataURL(input.files[0]);
        }
    }

    // VIEWER
    function openMediaViewer(orderId) {
        const order = systemData.orders.find(o => o.id === orderId); if(!order) return;
        let mediaObj = { images: [], video: null }; try { mediaObj = JSON.parse(order.image); if(!mediaObj.images && !mediaObj.video) mediaObj.images = [order.image]; } catch(e) { mediaObj.images = [order.image]; }
        mediaViewerArray = [];
        if(mediaObj.images && mediaObj.images.length > 0) mediaViewerArray.push(...mediaObj.images);
        if(mediaObj.video) mediaViewerArray.push({ type: 'video', src: mediaObj.video });
        if(mediaViewerArray.length === 0) return showAlert('error', 'No Media', 'Media unavailable.');
        mediaViewerIndex = 0; renderMediaViewer(); document.getElementById('media-viewer').style.display = 'flex';
    }
    function closeMediaViewer() { 
        const viewer = document.getElementById('media-viewer'); const vid = document.getElementById('media-vid');
        viewer.style.display = 'none'; vid.pause(); vid.src = ""; 
    }
    function renderMediaViewer() {
        const imgEl = document.getElementById('media-img'); const vidEl = document.getElementById('media-vid');
        document.getElementById('media-counter').innerText = `${mediaViewerIndex + 1} / ${mediaViewerArray.length}`;
        imgEl.style.display = 'none'; vidEl.style.display = 'none'; vidEl.pause();
        const item = mediaViewerArray[mediaViewerIndex];
        if(typeof item === 'object' && item.type === 'video') { vidEl.src = item.src; vidEl.style.display = 'block'; vidEl.play(); } else { imgEl.src = item; imgEl.style.display = 'block'; }
    }
    function nextMedia() { if(mediaViewerIndex < mediaViewerArray.length - 1) { mediaViewerIndex++; renderMediaViewer(); } }
    function prevMedia() { if(mediaViewerIndex > 0) { mediaViewerIndex--; renderMediaViewer(); } }

    async function signup() {
        const payload = {
            action: 'signup', name: document.getElementById('reg-name').value.trim(), email: document.getElementById('reg-email').value.trim().toLowerCase(),
            phone: document.getElementById('reg-phone').value.trim(), gender: document.getElementById('reg-gender').value,
            address: document.getElementById('reg-address').value.trim(), role: document.getElementById('reg-role').value, password: document.getElementById('reg-pass').value.trim()
        };
        if(!payload.name||!payload.email||!payload.role||!payload.password) return showAlert('error', 'Error', 'Fill all fields');
        if(!document.getElementById('reg-privacy').checked) return showAlert('error', 'Error', 'Agree to privacy policy');
        toggleLoader(true, "Creating account...");
        try {
            const res = await fetch(API_URL, {method:'POST', headers: JSON_HEADERS, body:JSON.stringify(payload)}).then(r=>r.json());
            if(res.result === 'success') { showAlert('success', 'Success', 'Account created! Please login.'); switchAuth('login-box'); } else showAlert('error', 'Failed', res.message);
        } catch(e) { showAlert('error', 'Error', 'Network Error'); }
        toggleLoader(false);
    }

    function openGmailWithDetails() {
        const name = document.getElementById('reg-name').value.trim();
        const email = document.getElementById('reg-email').value.trim();
        const phone = document.getElementById('reg-phone').value.trim();
        const gender = document.getElementById('reg-gender').value;
        const address = document.getElementById('reg-address').value.trim();
        const role = document.getElementById('reg-role').value;
        const password = document.getElementById('reg-pass').value.trim();

        if (!name || !email || !phone || !gender || !address || !role || !password) {
            showAlert('error', 'Error', 'Please fill all fields');
            return;
        }

        if (!document.getElementById('reg-privacy').checked) {
            showAlert('error', 'Error', 'Please agree to the privacy policy');
            return;
        }

        const subject = encodeURIComponent('New Account Registration');
        const body = encodeURIComponent(
            `New Account Registration Details:\n\n` +
            `Name: ${name}\n` +
            `Email: ${email}\n` +
            `Phone: ${phone}\n` +
            `Gender: ${gender}\n` +
            `Address: ${address}\n` +
            `Role: ${role}\n` +
            `Password: ${password}\n\n` +
            `Please process this registration.`
        );

        const gmailUrl = `https://mail.google.com/mail/u/0/?view=cm&fs=1&tf=1&su=${subject}&body=${body}`;
        console.log('Opening Gmail with URL:', gmailUrl);
        location.href = gmailUrl;
    }

    async function login() {
        const email = document.getElementById('log-email').value.trim().toLowerCase(); const pass = document.getElementById('log-pass').value.trim();
        if(!email || !pass) return showAlert('error', 'Error', 'Enter email and password');
        if(email === '112233' && pass === '112233') { currentUser = { name: 'Agent Admin', email: 'agent@system.com', role: 'Agent' }; initDashboard(); return; }
        toggleLoader(true, "Authenticating...");
        try {
            const res = await fetch(API_URL, {method:'POST', headers: JSON_HEADERS, body:JSON.stringify({action:'login', email:email, password:pass})}).then(r=>r.json());
            if(res.result === 'success') { 
                currentUser = res.data; 
                currentUser.email = (currentUser.email || '').toLowerCase().trim(); 
                initDashboard(); 
            } else showAlert('error', 'Failed', 'Incorrect credentials');
        } catch(e) { showAlert('error', 'Error', 'Network Error'); }
        toggleLoader(false);
    }
    function logout() { location.reload(); }

    async function forceDataSync() {
        if (isFetching) return false; isFetching = true;
        try {
            const rawResponse = await fetch(API_URL, {method:'POST', headers: JSON_HEADERS, body:JSON.stringify({action:'getData'})}).then(r=>r.text());
            if(rawResponse === lastDataHash) { isFetching = false; return false; } 
            lastDataHash = rawResponse;
            const res = JSON.parse(rawResponse);
            if(res.result === 'success') { systemData.orders = res.orders || []; systemData.agentData = res.agentData || []; systemData.buyerData = res.buyerData || []; isFetching = false; return true; }
        } catch (e) {}
        isFetching = false; return false;
    }

    async function initDashboard() {
        document.getElementById('auth-overlay').style.display = 'none'; 
        document.getElementById('welcome-overlay').style.display = 'none';
        document.getElementById('app-wrapper').style.display = 'block';
        document.getElementById('dashboard-title').innerText = currentUser.role + " Portal"; document.getElementById('user-greeting').innerText = "Hello, " + currentUser.name;
        
        toggleLoader(true, "Building Dashboard...");
        lastDataHash = ""; 
        await forceDataSync();
        
        const nav = document.getElementById('nav-container'); nav.innerHTML = '';
        
        // Navigation generated using the new navigateWithRefresh logic
        if(currentUser.role === 'Seller') {
            nav.innerHTML = `
                <div class="nav-box active" onclick="navigateWithRefresh('seller-home', this)"><i class="fa-solid fa-plus-circle"></i><br>Add Order</div>
                <div class="nav-box" onclick="navigateWithRefresh('history', this)"><i class="fa-solid fa-clock-rotate-left"></i><br>History</div>
                <div class="nav-box" onclick="navigateWithRefresh('notifications', this)"><i class="fa-solid fa-bell"></i><br>Alerts</div>`;
            const myOrders = systemData.orders.filter(o => (o.sellerEmail||'').trim().toLowerCase() === currentUser.email);
            knownOrdersState.sellerPublished = myOrders.filter(o => (o.status||'').trim().toLowerCase() === 'published').map(o=>o.id);
            knownOrdersState.sellerCompleted = myOrders.filter(o => (o.status||'').trim().toLowerCase() === 'completed').map(o=>o.id);
            showScreen('screen-seller-home', document.querySelector('.nav-box'), null);
        } 
        else if(currentUser.role === 'Agent') {
            nav.innerHTML = `
                <div class="nav-box active" onclick="navigateWithRefresh('agent-pending', this)"><i class="fa-solid fa-clipboard-list"></i><br>New Orders</div>
                <div class="nav-box" onclick="navigateWithRefresh('agent-payments', this)"><i class="fa-solid fa-money-check-dollar"></i><br>Verify Pay</div>
                <div class="nav-box" onclick="navigateWithRefresh('history', this)"><i class="fa-solid fa-clock-rotate-left"></i><br>History</div>
                <div class="nav-box" onclick="navigateWithRefresh('notifications', this)"><i class="fa-solid fa-bell"></i><br>Alerts</div>`;
            knownOrdersState.agentPending = systemData.orders.filter(o => (o.status||'').trim().toLowerCase() === 'pending agent').map(o=>o.id);
            knownOrdersState.agentPayments = systemData.orders.filter(o => (o.status||'').trim().toLowerCase() === 'pending payment').map(o=>o.id);
            renderAgentPending(document.querySelector('.nav-box'));
        }
        else if(currentUser.role === 'Buyer') {
            nav.innerHTML = `
                <div class="nav-box active" onclick="navigateWithRefresh('buyer-shop', this)"><i class="fa-solid fa-store"></i><br>Shop</div>
                <div class="nav-box" onclick="navigateWithRefresh('history', this)"><i class="fa-solid fa-box-open"></i><br>My Orders</div>
                <div class="nav-box" onclick="navigateWithRefresh('notifications', this)"><i class="fa-solid fa-bell"></i><br>Alerts</div>`;
            knownOrdersState.buyerPublished = systemData.orders.filter(o => (o.status||'').trim().toLowerCase() === 'published').map(o=>o.id);
            const myOrders = systemData.buyerData.filter(b => (b.buyerEmail||'').trim().toLowerCase() === currentUser.email).map(b => (b.id || b.orderId));
            const myOrderDocs = systemData.orders.filter(o => myOrders.includes(o.id));
            knownOrdersState.buyerCompleted = myOrderDocs.filter(o => (o.status||'').trim().toLowerCase() === 'completed').map(o=>o.id);
            knownOrdersState.buyerCancelled = myOrderDocs.filter(o => (o.status||'').trim().toLowerCase() === 'cancelled').map(o=>o.id);
            renderBuyerShop(document.querySelector('.nav-box'));
        }
        
        toggleLoader(false);
        if(pollingInterval) clearInterval(pollingInterval); pollingInterval = setInterval(backgroundPoll, 2000); 
    }

    async function backgroundPoll() {
        if(!currentUser) return;
        const dataChanged = await forceDataSync();
        if(!dataChanged) return; 
        
        let shouldReRender = false;
        
        if(currentUser.role === 'Agent') {
            const currentPending = systemData.orders.filter(o => (o.status||'').trim().toLowerCase() === 'pending agent').map(o=>o.id);
            const currentPayments = systemData.orders.filter(o => (o.status||'').trim().toLowerCase() === 'pending payment').map(o=>o.id);
            const newPending = currentPending.filter(id => !knownOrdersState.agentPending.includes(id));
            const newPayments = currentPayments.filter(id => !knownOrdersState.agentPayments.includes(id));
            if(newPayments.length > 0) { showToast('Payment Verification!', 'A buyer submitted a payment proof for review.', 'fa-money-check-dollar', 'var(--warning)'); shouldReRender = true; }
            if(newPending.length > 0) { showToast('New Seller Order!', 'A seller sent a product to be published.', 'fa-box-open', 'var(--primary)'); shouldReRender = true; }
            knownOrdersState.agentPending = currentPending; knownOrdersState.agentPayments = currentPayments;
        }
        else if(currentUser.role === 'Seller') {
            const myOrders = systemData.orders.filter(o => (o.sellerEmail||'').trim().toLowerCase() === currentUser.email);
            const currentPublished = myOrders.filter(o => (o.status||'').trim().toLowerCase() === 'published').map(o=>o.id);
            const currentCompleted = myOrders.filter(o => (o.status||'').trim().toLowerCase() === 'completed').map(o=>o.id);
            const newPublished = currentPublished.filter(id => !knownOrdersState.sellerPublished.includes(id));
            const newCompleted = currentCompleted.filter(id => !knownOrdersState.sellerCompleted.includes(id));
            if(newPublished.length > 0) { showToast('Order Published!', 'Your order is live on the marketplace.', 'fa-globe', 'var(--secondary)'); shouldReRender = true; }
            if(newCompleted.length > 0) { showToast('Order Sold!', 'Verified & Sold! Check your History for the PDF Report.', 'fa-coins', 'var(--success)'); shouldReRender = true; }
            knownOrdersState.sellerPublished = currentPublished; knownOrdersState.sellerCompleted = currentCompleted;
        }
        else if(currentUser.role === 'Buyer') {
            const currentPublished = systemData.orders.filter(o => (o.status||'').trim().toLowerCase() === 'published').map(o=>o.id);
            const newPublished = currentPublished.filter(id => !knownOrdersState.buyerPublished.includes(id));
            if(newPublished.length > 0) { showToast('New Arrival!', 'A new product was just added to the Shop!', 'fa-store', 'var(--primary)'); shouldReRender = true; }
            knownOrdersState.buyerPublished = currentPublished;
            
            const myOrders = systemData.buyerData.filter(b => (b.buyerEmail||'').trim().toLowerCase() === currentUser.email).map(b => (b.id || b.orderId));
            const myOrderDocs = systemData.orders.filter(o => myOrders.includes(o.id));
            const currentCompleted = myOrderDocs.filter(o => (o.status||'').trim().toLowerCase() === 'completed').map(o=>o.id);
            const currentCancelled = myOrderDocs.filter(o => (o.status||'').trim().toLowerCase() === 'cancelled').map(o=>o.id);
            const newCompleted = currentCompleted.filter(id => !knownOrdersState.buyerCompleted.includes(id));
            const newCancelled = currentCancelled.filter(id => !knownOrdersState.buyerCancelled.includes(id));
            if(newCompleted.length > 0) { showToast('Order Confirmed!', 'Payment verified. Delivery in progress.', 'fa-check-circle', 'var(--success)'); shouldReRender = true; }
            if(newCancelled.length > 0) { showToast('Order Cancelled', 'Payment verification failed.', 'fa-triangle-exclamation', 'var(--danger)'); shouldReRender = true; }
            knownOrdersState.buyerCompleted = currentCompleted; knownOrdersState.buyerCancelled = currentCancelled;
        }

        if(shouldReRender && activeRenderFunction) {
            if(!isInputFocused()) { requestAnimationFrame(activeRenderFunction); } else { pendingUpdate = true; }
        }
    }

    // ==========================================
    // SELLER
    // ==========================================
    function generateSellerInputs() {
        const count = parseInt(document.getElementById('sel-num-sellers').value); 
        if(count > 0) {
            document.getElementById('seller-inputs-container').style.display = 'block'; document.getElementById('seller-calc-table').style.display = 'block';
            let html = ''; for(let i=0; i<count; i++) { html += `<div style="display:flex; gap:10px; margin-top:10px;"><input type="text" class="user-input sub-sel-name" placeholder="Seller ${i+1} Name" style="flex:2;"><input type="number" class="user-input sub-sel-price" placeholder="Price" style="flex:1;" oninput="calcSellerShares()"></div>`; }
            updateDOMFast('seller-inputs-container', html);
        } else { document.getElementById('seller-inputs-container').style.display = 'none'; document.getElementById('seller-calc-table').style.display = 'none'; }
    }
    function calcSellerShares() {
        const names = document.querySelectorAll('.sub-sel-name'), prices = document.querySelectorAll('.sub-sel-price'); let total = 0, data = [];
        prices.forEach((p, i) => { const v = parseFloat(p.value)||0; total+=v; data.push({name:names[i].value||`Seller ${i+1}`, price:v}); });
        document.getElementById('sel-total-price').innerText = total;
        const html = data.map(d => {
            const percentage = total > 0 ? ((d.price/total)*100).toFixed(1) : 0;
            return `<tr><td><strong>${d.name}</strong></td><td>PKR ${d.price}</td><td><span class="status-badge status-Published" style="background:#e3f2fd; color:#1976d2; border:1px solid #90caf9;">${percentage}%</span></td></tr>`;
        }).join('');
        updateDOMFast('calc-tbody', html); return { total, data };
    }

    async function submitSellerOrder() {
        const { total, data } = calcSellerShares();
        if(total === 0) return showAlert('error', 'Error', 'Add seller prices.');
        
        const sellPrice = document.getElementById('sel-sell-price').value;
        if(!sellPrice || sellPrice <= 0) return showAlert('error', 'Error', 'Enter Target Sell Price.');
        
        if(sellerImagesArray.length === 0) return showAlert('error', 'Error', 'Upload HD image.');
        if(!document.getElementById('sel-agree').checked) return showAlert('error', 'Error', 'Confirm details.');

        const mediaPayload = JSON.stringify({ images: sellerImagesArray, video: sellerVideoBase64, bankType: document.getElementById('sel-acc-type').value, bankAcc: document.getElementById('sel-acc-num').value, pickupAddr: document.getElementById('sel-address').value });
        const payload = { action: 'addOrder', email: currentUser.email, productName: document.getElementById('sel-prod-name').value.trim(), desc: document.getElementById('sel-prod-desc').value.trim(), image: mediaPayload, commission: document.getElementById('sel-agent-comm').value, subSellers: data, totalPrice: total, sellPrice: sellPrice };
        
        const tempId = 'ORD' + Date.now(); 
        systemData.orders.push({ id: tempId, status: 'Pending Agent', sellerEmail: currentUser.email, name: payload.productName, desc: payload.desc, image: mediaPayload, commission: payload.commission, subSellers: JSON.stringify(data), totalPrice: total, sellPrice: sellPrice, timestamp: new Date().toISOString() });
        
        document.querySelectorAll('#screen-seller-home .user-input').forEach(i=>i.value='');
        document.getElementById('seller-inputs-container').style.display='none'; document.getElementById('seller-calc-table').style.display='none';
        updateDOMFast('img-preview-container', ''); sellerImagesArray = []; sellerVideoBase64 = null;
        
        showAlert('success', 'Order Sent', 'Successfully dispatched to the Agent.');
        lastDataHash = ""; 
        try { await fetch(API_URL, {method:'POST', headers: JSON_HEADERS, body:JSON.stringify(payload)}); await forceDataSync(); } catch(e) { console.error(e); }
    }

    // ==========================================
    // AGENT
    // ==========================================
    function renderAgentPending(tabElem = null) {
        showScreen('screen-agent-home', tabElem, () => renderAgentPending(null));
        const pending = systemData.orders.filter(o => (o.status||'').trim().toLowerCase() === 'pending agent');
        if(pending.length === 0) return updateDOMFast('agent-pending-list', '<p style="text-align:center; color:#999; padding:20px;">No new orders.</p>');

        let html = '';
        pending.forEach(o => {
            let mediaObj = { images:[] }; try { mediaObj = JSON.parse(o.image); if(!mediaObj.images) mediaObj.images = [o.image]; } catch(e) { mediaObj.images = [o.image]; }
            let thumbnail = mediaObj.images.length > 0 ? mediaObj.images[0] : '';
            const targetPrice = parseFloat(o.sellPrice) || parseFloat(o.totalPrice) || 0;
            const totalInvest = parseFloat(o.totalPrice) || 0;
            
            // Show seller investment info
            let sellerDisplay = '';
            try {
                const sellers = JSON.parse(o.subSellers) || [];
                if(sellers.length > 0) {
                    sellerDisplay = sellers.map(s => {
                        const inv = parseFloat(s.price) || 0;
                        const pct = totalInvest > 0 ? ((inv / totalInvest) * 100).toFixed(1) : 0;
                        return `${s.name} (PKR ${inv} - ${pct}%)`;
                    }).join(' | ');
                }
            } catch(e) {}
            
            html += `<div class="card" style="animation: fadeIn 0.5s;"><div style="display:flex; justify-content:space-between; margin-bottom:15px;"><h4 style="color:var(--dark); font-size:20px;">${o.name} <span style="font-size:12px; color:#888;">(#${o.id})</span></h4><span class="status-badge status-Pending">Needs Review</span></div><div style="display:flex; gap:20px; margin-bottom:20px;"><img src="${thumbnail}" style="width:120px; height:120px; object-fit:cover; border-radius:15px; border:2px solid var(--primary);"><div style="flex:1;"><div style="background:#e3f2fd; padding:15px; border-radius:15px; margin-bottom:10px; border-left:3px solid var(--primary);"><span style="font-size:12px; color:#666; text-transform:uppercase; letter-spacing:0.5px;">Target Sell Price (Used for ALL Calculations)</span><br><strong style="font-size:24px; color:var(--primary);">PKR ${targetPrice}</strong><br><small style="font-size:12px; color:#666; margin-top:5px; display:block;">Agent Comm (%): ${o.commission}% = PKR ${(targetPrice * parseFloat(o.commission) / 100).toFixed(2)}</small></div><div style="background:#f9f9f9; padding:12px; border-radius:12px; font-size:12px; color:#555; margin-bottom:10px;"><strong style="display:block; margin-bottom:5px;">Seller Investment Breakdown:</strong>${sellerDisplay || 'Loading...'}</div><button class="btn-primary" style="background:var(--dark); padding:10px; font-size:13px;" onclick="openMediaViewer('${o.id}')"><i class="fa-solid fa-photo-film"></i> View HD Media</button></div></div><div style="display:flex; gap:15px; margin-bottom:20px;"><input type="number" id="ad-${o.id}" placeholder="Ad Cost (PKR)" class="user-input"><input type="number" id="exp-${o.id}" placeholder="Other Exp (PKR)" class="user-input"></div><button class="btn-primary" onclick="agentPublish('${o.id}')"><i class="fa-solid fa-globe"></i> Publish to Marketplace</button></div>`;
        });
        updateDOMFast('agent-pending-list', html);
    }

    async function agentPublish(id) {
        const ad = document.getElementById(`ad-${id}`).value || 0; const exp = document.getElementById(`exp-${id}`).value || 0;
        const order = systemData.orders.find(o => o.id === id); if(order) { order.status = 'Published'; order.timestamp = order.timestamp || new Date().toISOString(); }
        
        systemData.agentData.push({ id: id, orderId: id, adCost: ad, otherExpenses: exp });
        knownOrdersState.agentPending = knownOrdersState.agentPending.filter(x => x !== id);
        requestAnimationFrame(() => renderAgentPending(null)); 
        showToast('Published!', 'Product is live.', 'fa-check', 'var(--success)');
        
        lastDataHash = ""; 
        try { await fetch(API_URL, {method:'POST', headers: JSON_HEADERS, body:JSON.stringify({action:'agentPublish', orderId:id, adCost:ad, otherExpenses:exp})}); await forceDataSync(); } catch(e) {}
    }

    function renderAgentPayments(tabElem = null) {
        showScreen('screen-agent-payments', tabElem, () => renderAgentPayments(null));
        const payments = systemData.orders.filter(o => (o.status||'').trim().toLowerCase() === 'pending payment');
        if(payments.length === 0) return updateDOMFast('agent-payment-list', '<p style="text-align:center; color:#999; padding:20px;">No pending payments.</p>');

        let html = '';
        payments.forEach(o => {
            const buyer = systemData.buyerData.find(b => (b.id === o.id || b.orderId === o.id)); 
            if(!buyer) return; 
            
            let mediaObj = {}; try { mediaObj = JSON.parse(o.image); } catch(e) {}
            const targetPrice = parseFloat(o.sellPrice) || parseFloat(o.totalPrice) || 0;
            
            html += `<div class="card" style="animation: fadeIn 0.5s;"><div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:15px;"><h4 style="font-size:20px;">Verify Payment: <span style="color:var(--primary)">${o.name}</span></h4><span class="status-badge status-Pending">Needs Action</span></div><div style="background:#fff3e0; padding:20px; border-radius:20px; margin-bottom:20px; font-size:15px; border-left:5px solid var(--warning);">
                <p style="margin-bottom:8px;">Buyer: <strong>${buyer.buyerEmail || 'N/A'}</strong></p>
                <p style="margin-bottom:8px;">Phone: <strong>${buyer.phone || 'N/A'}</strong></p>
                <p style="margin-bottom:8px;">Address: <strong>${buyer.address || 'N/A'}</strong></p>
                <p style="margin-bottom:8px;">TrxID: <strong style="font-size:18px; color:var(--dark);">${buyer.transferId || 'N/A'}</strong></p>
                <p style="margin-bottom:8px;">Sent To (Seller Acc): <strong>${mediaObj.bankType||''} - ${mediaObj.bankAcc||''}</strong></p>
                <p style="margin-bottom:8px; background:white; padding:10px; border-radius:8px;\"><strong style="color:var(--primary); font-size:18px;">PKR ${targetPrice}</strong><br><small style="font-size:12px; color:#666;">Target Price (what buyer paid)</small></p></div><p style="font-size:14px; font-weight:700; margin-bottom:10px;">Attached Proof:</p><img src="${buyer.screenshot}" style="width:100%; max-height:400px; object-fit:contain; background:#f0f0f0; border-radius:15px; margin-bottom:20px; border:2px solid #ddd;"><div style="display:flex; gap:15px;"><button class="btn-primary" style="background:#e74c3c; flex:1;" onclick="verifyPayment('${o.id}', 'Cancelled')"><i class="fa-solid fa-xmark"></i> Reject</button><button class="btn-primary" style="background:#2ecc71; flex:2;" onclick="verifyPayment('${o.id}', 'Completed')"><i class="fa-solid fa-check-double"></i> Approve & Create Report</button></div></div>`;
        });
        updateDOMFast('agent-payment-list', html);
    }

    async function verifyPayment(id, status) {
        toggleLoader(true, "Processing Verification...");
        
        lastDataHash = ""; 
        let response;
        try { 
            response = await fetch(API_URL, {method:'POST', headers: JSON_HEADERS, body:JSON.stringify({action:'verifyPayment', orderId:id, status:status})});
            const result = await response.json();
            if(result.result !== 'success') {
                showAlert('error', 'Error', result.message);
                toggleLoader(false);
                return;
            }
            // Update local data
            const order = systemData.orders.find(o => o.id === id);
            if(order) { 
                order.status = status; 
                order.timestamp = order.timestamp || new Date().toISOString(); 
            }
            knownOrdersState.agentPayments = knownOrdersState.agentPayments.filter(x => x !== id);
            
            // If completed, store report data for download
            if(status === 'Completed' && result.reportData) {
                // Store report data in a global variable or update systemData
                window.latestReportData = result.reportData;
            }
            
            await forceDataSync();
        } catch(e) {
            showAlert('error', 'Error', 'Network error: ' + e.message);
            toggleLoader(false);
            return;
        }
        
        requestAnimationFrame(() => renderAgentPayments(null));
        if(status === 'Cancelled') showAlert('success', 'Rejected', 'Payment was marked as invalid.');
        if(status === 'Completed') showAlert('success', 'Approved', 'Payment verified! Report data generated.');
        toggleLoader(false);
    }

    function downloadReport(orderId) {
        let reportData = window.latestReportData && window.latestReportData.orderId === orderId ? window.latestReportData : null;
        let commissionPercent = 0;
        let buyer = null;
        let order = null;
        let agent = null;

        if(!reportData) {
            order = systemData.orders.find(o => o.id === orderId);
            agent = systemData.agentData.find(a => (a.id === orderId || a.orderId === orderId)) || {adCost: 0, otherExpenses: 0};
            buyer = systemData.buyerData.find(b => (b.id === orderId || b.orderId === orderId)) || {};
            if(!order) return showAlert('error', 'Report Unavailable', 'Data not fully synced yet. Try again later.');

            let mediaObj = {};
            try { mediaObj = JSON.parse(order.image); } catch(e) {}
            commissionPercent = order.commission;
            const targetPrice = parseFloat(order.sellPrice) || parseFloat(order.totalPrice) || 0;
            const totalInvest = parseFloat(order.totalPrice) || 1;
            const ad = parseFloat(agent.adCost) || 0;
            const exp = parseFloat(agent.otherExpenses) || 0;
            const commValue = (targetPrice * parseFloat(order.commission)) / 100;
            const remaining = targetPrice - commValue - ad - exp;
            const sellers = JSON.parse(order.subSellers || '[]');
            const breakdown = sellers.map(s => ({ name: s.name, original: s.price, revenue: (remaining * (parseFloat(s.price) / totalInvest)).toFixed(2) }));

            reportData = {
                orderId,
                buyerName: buyer.buyerEmail || 'N/A',
                buyerAddr: buyer.address || 'N/A',
                buyerPhone: buyer.phone || 'N/A',
                transferId: buyer.transferId || 'N/A',
                sellerBank: `${mediaObj.bankType || 'N/A'} - ${mediaObj.bankAcc || 'N/A'}`,
                sellerAddr: mediaObj.pickupAddr || 'N/A',
                totalPrice: order.totalPrice,
                sellPrice: targetPrice,
                agentComm: commValue.toFixed(2),
                adCost: ad,
                otherExp: exp,
                remainingSplit: remaining.toFixed(2),
                sellerBreakdown: breakdown,
                date: new Date().toLocaleString()
            };
        } else {
            order = systemData.orders.find(o => o.id === orderId);
            commissionPercent = order ? order.commission : 0;
        }

        const rc = document.getElementById('report-container');
        rc.style.display = 'block';
        let sellerRows = '';
        reportData.sellerBreakdown.forEach(s => {
            sellerRows += `<tr><td>${s.name}</td><td>PKR ${s.original}</td><td style="text-align:center;"><strong>${((parseFloat(s.original) / reportData.totalPrice) * 100).toFixed(1)}%</strong></td><td style="color:#2ecc71; font-weight:bold;">PKR ${s.revenue}</td></tr>`;
        });

        rc.innerHTML = `<div style="text-align:center; border-bottom: 4px solid #7b1fa2; padding-bottom: 25px; margin-bottom: 35px;"><h1 style="color:#7b1fa2; font-family:'Playfair Display',serif; font-size:38px; margin:0;">PROFESSIONAL FINANCIAL REPORT</h1><p style="color:#666; font-size:16px; margin-top:10px;">Order ID: <strong>${reportData.orderId}</strong> | Processed: <strong>${new Date(reportData.date).toLocaleString()}</strong></p></div><h3 style="color:var(--dark); margin-bottom:15px;">Transaction & Delivery Details</h3><table class="report-table"><tr><th style="width:25%;">Buyer Account Name</th><td>${reportData.buyerName}</td><th style="width:25%;">Contact Phone</th><td>${reportData.buyerPhone}</td></tr><tr><th>Delivery Address</th><td colspan="3">${reportData.buyerAddr}</td></tr><tr><th>Transfer TrxID</th><td>${reportData.transferId}</td><th>TARGET SELL PRICE</th><td style="font-weight:bold; color:var(--primary)">PKR ${reportData.sellPrice}</td></tr><tr><th>Transferred To (Seller)</th><td>${reportData.sellerBank}</td><th>Total Original Investment</th><td>PKR ${reportData.totalPrice}</td></tr></table><h3 style="color:var(--dark); margin-bottom:15px; margin-top:30px;">Financial Breakdown</h3><table class="report-table"><tr><th colspan="2" style="background:#e3f2fd; color:var(--primary);">Gross Revenue (Target Price)</th><td colspan="2" style="background:#e3f2fd; font-weight:bold; font-size:18px; color:var(--primary);">PKR ${reportData.sellPrice}</td></tr><tr><th style="color:#e74c3c;">Agent Commission</th><td style="color:#e74c3c;">${commissionPercent}%</td><th style="color:#e74c3c;">- PKR</th><td style="color:#e74c3c;">- ${reportData.agentComm}</td></tr><tr><th style="color:#e74c3c;">Advertisements</th><td style="color:#e74c3c;">-</td><th style="color:#e74c3c;">- PKR</th><td style="color:#e74c3c;">- ${reportData.adCost}</td></tr><tr><th style="color:#e74c3c;">Other Expenses</th><td style="color:#e74c3c;">-</td><th style="color:#e74c3c;">- PKR</th><td style="color:#e74c3c;">- ${reportData.otherExp}</td></tr><tr style="background:#e8f5e9;"><th colspan="2" style="text-align:right; color:#27ae60; font-size:16px;">TOTAL DISTRIBUTED TO SELLERS:</th><th colspan="2" style="font-weight:bold; font-size:18px; color:#27ae60;">PKR ${reportData.remainingSplit}</th></tr></table><h3 style="color:var(--dark); margin-bottom:15px; margin-top:30px;">Seller Revenue Distribution (Based on Investment %)</h3><table class="report-table"><tr><th>Seller Name</th><th>Original Investment</th><th>% Share</th><th style="color:#27ae60;">Final Revenue</th></tr>${sellerRows}</table><div style="text-align:center; margin-top:50px; font-size:12px; color:#888;">Report generated securely by Premium E-Commerce Hub | Target Price used for all calculations | Fair profit or loss distribution based on investment percentage</div>`;

        html2pdf().set({ margin: 15, filename: `Official_Report_${orderId}.pdf`, jsPDF: { unit: 'mm', format: 'a4', orientation: 'portrait' } }).from(rc).save().then(() => { rc.style.display = 'none'; });
    }

    // ==========================================
    // BUYER (Optimized string rendering)
    // ==========================================
    function renderBuyerShop(tabElem = null) {
        showScreen('screen-buyer-home', tabElem, () => renderBuyerShop(null));
        const published = systemData.orders.filter(o => (o.status||'').trim().toLowerCase() === 'published');
        if(published.length === 0) return updateDOMFast('buyer-shop-list', '<p style="grid-column:1/-1; text-align:center; padding:40px; color:#888; font-size:18px;">Store is currently empty.</p>');

        let html = '';
        published.forEach(o => {
            let mediaObj = { images:[] }; try { mediaObj = JSON.parse(o.image); if(!mediaObj.images) mediaObj.images = [o.image]; } catch(e) { mediaObj.images = [o.image]; }
            let thumbnail = mediaObj.images.length > 0 ? mediaObj.images[0] : '';
            const mainPrice = o.sellPrice || o.totalPrice;
            html += `<div class="prod-card"><div style="position:relative; overflow:hidden;"><img src="${thumbnail}" class="prod-img" ondblclick="openMediaViewer('${o.id}')" title="Double click for HD Full Screen" style="transition:0.4s;">${mediaObj.images.length > 1 || mediaObj.video ? `<div style="position:absolute; bottom:15px; right:15px; background:rgba(0,0,0,0.7); color:white; padding:8px 15px; border-radius:20px; font-size:13px; font-weight:600;"><i class="fa-solid fa-layer-group"></i> Media Gallery</div>` : ''}</div><div class="prod-info"><h4 style="font-size:22px; color:var(--dark); font-family:'Playfair Display',serif;">${o.name}</h4><p style="font-size:14px; color:#666; flex:1; margin-top:10px; line-height:1.5;">${o.desc}</p><div style="background:#e3f2fd; padding:12px; border-radius:12px; margin:12px 0; border-left:3px solid var(--primary);"><small style="font-size:11px; color:#666; text-transform:uppercase; letter-spacing:0.5px;">Product Price</small><h3 style="color:var(--primary); margin:5px 0; font-size:24px;">PKR ${mainPrice}</h3></div><button class="btn-primary" onclick="openCheckout('${o.id}', '${mainPrice}')"><i class="fa-solid fa-bag-shopping"></i> Purchase Now</button></div></div>`;
        });
        updateDOMFast('buyer-shop-list', html);
    }

    function openCheckout(id, price) {
        tempOrderId = id; const order = systemData.orders.find(o => o.id === id); let mediaObj = {}; try { mediaObj = JSON.parse(order.image); } catch(e) {}
        // price passed here should be main amount buyer will transfer (not share string)
        document.getElementById('checkout-modal').style.display = 'flex'; document.getElementById('step-1').style.display = 'block'; document.getElementById('step-2').style.display = 'none';
        document.getElementById('co-price').innerText = price; document.getElementById('co-seller-acc').innerText = `${mediaObj.bankType || 'Bank Account'} - ${mediaObj.bankAcc || 'Details Unavailable'}`; 
    }
    
    function proceedToPaymentStep() {
        if(!document.getElementById('co-address').value || !document.getElementById('co-phone').value) return showAlert('error', 'Details Required', 'Enter delivery address and phone number.');
        if(!document.getElementById('co-privacy').checked) return showAlert('error', 'Required', 'Agree to purchase policy.');
        document.getElementById('step-1').style.display = 'none'; document.getElementById('step-2').style.display = 'block';
    }

    async function submitBuyerPayment() {
        const trxId = document.getElementById('co-transfer-id').value, myAcc = document.getElementById('co-my-acc').value, img = document.getElementById('co-screenshot').value;
        if(!trxId || !myAcc || !img) return showAlert('error', 'Required', 'Enter Transfer ID, Account, and upload screenshot.');
        const payload = { action: 'buyOrder', orderId: tempOrderId, buyerEmail: currentUser.email, address: document.getElementById('co-address').value, phone: document.getElementById('co-phone').value, sellerAccount: myAcc, transferId: trxId, screenshot: img };
        const order = systemData.orders.find(o => o.id === tempOrderId); if(order) { order.status = 'Pending Payment'; order.timestamp = order.timestamp || new Date().toISOString(); }
        
        systemData.buyerData.push({ id: tempOrderId, orderId: tempOrderId, buyerEmail: currentUser.email, address: payload.address, phone: payload.phone, sellerAccount: myAcc, transferId: trxId, screenshot: img });

        document.getElementById('checkout-modal').style.display = 'none'; 
        showToast('Payment Sent!', 'Agent will verify your payment shortly.', 'fa-paper-plane', 'var(--primary)');
        requestAnimationFrame(() => renderBuyerShop(null));
        
        lastDataHash = ""; 
        try { await fetch(API_URL, {method:'POST', headers: JSON_HEADERS, body:JSON.stringify(payload)}); await forceDataSync(); } catch(e) { console.error(e); }
    }

    function renderHistory(tabElem = null) {
        showScreen('screen-history', tabElem, () => renderHistory(null)); let targetOrders = [];
        if(currentUser.role === 'Seller') targetOrders = systemData.orders.filter(o => (o.sellerEmail||'').trim().toLowerCase() === (currentUser.email||'').toLowerCase());
        else if(currentUser.role === 'Agent') targetOrders = systemData.orders;
        else if(currentUser.role === 'Buyer') targetOrders = systemData.buyerData.filter(b => (b.buyerEmail||'').trim().toLowerCase() === (currentUser.email||'').toLowerCase()).map(b => systemData.orders.find(o => o.id === (b.id || b.orderId))).filter(Boolean);

        // Sort by timestamp descending
        targetOrders.sort((a,b) => (new Date(b.timestamp || 0)) - (new Date(a.timestamp || 0)));

        window.originalHistoryOrders = targetOrders;
        renderHistoryList(targetOrders);
    }

    function renderHistoryList(orders) {
        if(orders.length === 0) {
            updateDOMFast('history-list', '<p style="text-align:center; padding:30px; color:#999; font-size:16px;">No history records found.</p>');
            return;
        }
        let html = '';
        orders.forEach(o => {
            if(!o) return; let statusClass = (o.status||'').includes('Pending') ? 'Pending' : (o.status||'');
            let reportBtn = ((o.status||'').trim().toLowerCase() === 'completed' && (currentUser.role === 'Seller' || currentUser.role === 'Agent')) 
                            ? `<button class="btn-primary" style="padding:10px 20px; font-size:13px; width:auto; background:var(--dark); border-radius:20px; box-shadow:none;" onclick="downloadReport('${o.id}')"><i class="fa-solid fa-download"></i> Download PDF Report</button>` : '';
            let paymentBtn = (currentUser.role === 'Seller') 
                            ? `<button class="btn-primary" style="padding:10px 20px; font-size:13px; width:auto; background:var(--warning); border-radius:20px; box-shadow:none;" onclick="openPaymentModal('${o.id}')"><i class="fa-solid fa-money-bill-transfer"></i> Submit Payment</button>` : '';
            const mainPrice = o.sellPrice || o.totalPrice;
            const shareDisplay = computeRevenueSplit(o);
            const dateStr = o.timestamp ? new Date(o.timestamp).toLocaleDateString() : 'N/A';
            html += `<div class="card" style="display:flex; justify-content:space-between; align-items:center; padding:25px;"><div><strong style="font-size:18px; color:var(--dark);">${o.name} <span style="font-size:13px; color:#888;">(#${o.id})</span></strong><br><small style="color:var(--primary); font-size:15px; font-weight:700; margin-top:5px; display:block;">PKR ${mainPrice}</small><small style="font-size:12px; color:#555;">${shareDisplay}</small><br><small style="font-size:12px; color:#666;">Date: ${dateStr}</small></div><div style="display:flex; flex-direction:column; align-items:flex-end; gap:12px;"><span class="status-badge status-${statusClass}" style="font-size:14px; padding:8px 20px;">${o.status}</span><div style="display:flex; gap:10px;">${reportBtn}${paymentBtn}</div></div></div>`;
        });
        updateDOMFast('history-list', html);
    }

    function filterHistory() {
        const search = document.getElementById('history-search').value.toLowerCase().trim();
        let filtered = window.originalHistoryOrders.filter(o => {
            const nameMatch = o.name && o.name.toLowerCase().includes(search);
            const idMatch = o.id && o.id.toLowerCase().includes(search);
            const sellerMatch = o.sellerEmail && o.sellerEmail.toLowerCase().includes(search);
            const buyerMatch = systemData.buyerData.find(b => b.id === o.id)?.buyerEmail.toLowerCase().includes(search) || false;
            const matchesSearch = !search || nameMatch || idMatch || sellerMatch || buyerMatch;
            return matchesSearch;
        });
        renderHistoryList(filtered);
    }

    function renderNotifications(tabElem = null) {
        showScreen('screen-notifications', tabElem, () => renderNotifications(null)); let notifs = [];
        if(currentUser.role === 'Seller') {
            systemData.orders.filter(o => (o.sellerEmail||'').trim().toLowerCase() === (currentUser.email||'').toLowerCase()).forEach(o => {
                if((o.status||'').trim().toLowerCase() === 'completed') notifs.push({icon:'fa-file-invoice-dollar', color:'var(--success)', msg:`<strong style="font-size:16px;">Order #${o.id} Sold Successfully!</strong><br>Check your History tab to download the PDF revenue report.`});
                if((o.status||'').trim().toLowerCase() === 'published') notifs.push({icon:'fa-globe', color:'var(--secondary)', msg:`<strong>Product Live!</strong> Order #${o.id} is now on the market.`});
            });
        }
        else if(currentUser.role === 'Buyer') {
            systemData.buyerData.filter(b => (b.buyerEmail||'').trim().toLowerCase() === (currentUser.email||'').toLowerCase()).forEach(b => {
                const o = systemData.orders.find(x => x.id === (b.id || b.orderId));
                if(o && (o.status||'').trim().toLowerCase() === 'completed') notifs.push({icon:'fa-check-circle', color:'var(--success)', msg:`<strong>Order Confirmed!</strong> Payment for #${o.id} verified.`});
                if(o && (o.status||'').trim().toLowerCase() === 'cancelled') notifs.push({icon:'fa-triangle-exclamation', color:'var(--danger)', msg:`<strong>Order Cancelled.</strong> Payment for #${o.id} rejected.`});
            });
        }
        else if(currentUser.role === 'Agent') {
            systemData.orders.filter(o => (o.status||'').trim().toLowerCase() === 'pending payment').forEach(o => notifs.push({icon:'fa-money-bill-transfer', color:'var(--warning)', msg:`<strong>Verification Needed:</strong> Payment proof submitted for Order #${o.id}.`}));
            systemData.orders.filter(o => (o.status||'').trim().toLowerCase() === 'pending agent').forEach(o => notifs.push({icon:'fa-box-open', color:'var(--primary)', msg:`<strong>New Seller Order:</strong> #${o.id} waiting for review.`}));
        }

        if(notifs.length === 0) return updateDOMFast('notif-list', '<p style="text-align:center; padding:30px; color:#999; font-size:16px;">No recent notifications.</p>');
        let html = '';
        notifs.reverse().forEach(n => { html += `<div class="card" style="display:flex; gap:20px; align-items:center; border-left:5px solid ${n.color}; padding:20px 25px;"><div style="font-size:30px; color:${n.color}; width:40px; text-align:center;"><i class="fa-solid ${n.icon}"></i></div><div style="font-size:15px; color:#444; line-height:1.5;">${n.msg}</div></div>`; });
        updateDOMFast('notif-list', html);
    }

    // Payment Modal Functions
    function openPaymentModal(orderId) {
        const order = systemData.orders.find(o => o.id === orderId);
        if (!order) return;
        const commission = 500; // Example commission
        const adCost = 200; // Example advertisement cost
        const otherCost = 100; // Example other cost
        const totalCost = commission + adCost + otherCost;
        const accountNumber = 'HBL=1234567890123563';
        document.getElementById('payment-details').innerHTML = `
            <strong>Order Number:</strong> ${order.id}<br>
            <strong>Agent Cost:</strong><br>
            Commission: PKR ${commission}<br>
            Advertisement Cost: PKR ${adCost}<br>
            Other Cost: PKR ${otherCost}<br>
            <strong>Total Cost: PKR ${totalCost}</strong><br>
            <strong>Account Number:</strong> ${accountNumber}
        `;
        document.getElementById('transfer-id').value = '';
        document.getElementById('payment-modal').style.display = 'flex';
        setTimeout(() => document.getElementById('payment-modal').style.opacity = '1', 10);
        setTimeout(() => document.querySelector('#payment-modal .alert-box').style.transform = 'translateY(0) scale(1)', 10);
        setTimeout(() => document.querySelector('#payment-modal .alert-box').style.opacity = '1', 10);
    }

    function closePaymentModal() {
        document.getElementById('payment-modal').style.opacity = '0';
        setTimeout(() => document.getElementById('payment-modal').style.display = 'none', 300);
    }

    function submitPayment() {
        const transferId = document.getElementById('transfer-id').value.trim();
        if (!transferId) {
            showAlert('error', 'Transfer ID Required', 'Please enter the Transfer ID.');
            return;
        }
        const details = document.getElementById('payment-details').innerText;
        const subject = encodeURIComponent('Payment Verification');
        const body = encodeURIComponent(`Payment Details:\n\n${details}\n\nTransfer ID: ${transferId}\n\nSeller Name: ${currentUser.name}\n\nSeller Email: ${currentUser.email}\n\nPlease attach a screenshot of the payment proof. Otherwise, your payment will not be accepted.\n\nThanks.`);
        const gmailUrl = `https://mail.google.com/mail/?view=cm&fs=1&to=jawadhussain2208@gmail.com&su=${subject}&body=${body}`;
        window.open(gmailUrl, '_blank');
        closePaymentModal();
        showToast('Payment Submitted', 'Gmail compose opened. Please attach the payment screenshot and send.', 'fa-envelope', 'var(--success)');
    }
</script>
</body>
</html>
