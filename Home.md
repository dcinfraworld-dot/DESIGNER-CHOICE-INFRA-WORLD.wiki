<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>DESIGNER CHOICE INFRA WORLD | Interactive Modular Kitchen & Interior Design</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Font Awesome for Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <!-- Google Font - Inter -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;800&display=swap" rel="stylesheet">
    <!-- Three.js for 3D rendering -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <style>
        /* Custom Styling for the Brand */
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f8fafc; /* Light Slate Background */
        }
        .text-primary { color: #1e3a8a; } /* Deep Blue */
        .bg-primary { background-color: #1e3a8a; }
        .text-accent { color: #f59e0b; } /* Amber/Gold Accent */
        .bg-accent { background-color: #f59e0b; }
        .hero-bg {
            /* Placeholder background image, replace with your professional image */
            background-image: linear-gradient(rgba(0, 0, 0, 0.6), rgba(0, 0, 0, 0.6)), url('https://placehold.co/1200x600/1e3a8a/ffffff?text=Luxury+Interior+Design');
            background-size: cover;
            background-position: center;
        }
        /* Custom CSS for the 3D Canvas container */
        .canvas-container {
            width: 100%;
            height: 60vh; /* Set a fixed height for the 3D view */
            background-color: #222;
            border-radius: 12px;
            overflow: hidden;
        }

        /* Enhanced Hover Effects */
        .interactive-card {
            transition: all 0.4s cubic-bezier(0.25, 0.8, 0.25, 1);
        }
        .interactive-card:hover {
            box-shadow: 0 10px 20px rgba(0,0,0,0.19), 0 6px 6px rgba(0,0,0,0.23);
            transform: translateY(-5px);
        }
    </style>
</head>
<body class="scroll-smooth">

    <!-- 1. Navigation Bar -->
    <header class="sticky top-0 z-50 bg-white shadow-lg">
        <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex justify-between items-center h-20">
            <!-- Logo / Business Name -->
            <a href="#" class="text-xl md:text-2xl font-extrabold text-primary tracking-tight">
                DESIGNER CHOICE <span class="text-accent">INFRA WORLD</span>
            </a>
            
            <!-- Desktop Menu -->
            <div class="hidden md:flex space-x-8 text-lg items-center">
                <a href="#home" class="text-gray-600 hover:text-accent transition duration-300">Home</a>
                <a href="#portfolio" class="text-gray-600 hover:text-accent transition duration-300">Portfolio</a>
                <a href="#services" class="text-gray-600 hover:text-accent transition duration-300">Services</a>
                <a href="#contact" class="text-gray-600 hover:text-accent transition duration-300">Contact</a>
                <button onclick="openModal('paymentModal')" class="px-4 py-2 rounded-full bg-accent text-white font-semibold hover:bg-yellow-600 transition duration-300 shadow-md transform hover:scale-105">
                    Book Site Visit
                </button>
            </div>

            <!-- Mobile Menu Toggle Button -->
            <button id="menu-button" class="md:hidden text-primary focus:outline-none p-2 rounded-md hover:bg-gray-100 transition">
                <i class="fas fa-bars text-2xl"></i>
            </button>
        </nav>

        <!-- Mobile Menu Dropdown -->
        <div id="mobile-menu" class="hidden md:hidden bg-white shadow-xl">
            <a href="#home" class="block py-3 px-4 text-gray-700 hover:bg-gray-50 hover:text-accent transition duration-300 border-t">Home</a>
            <a href="#portfolio" class="block py-3 px-4 text-gray-700 hover:bg-gray-50 hover:text-accent transition duration-300 border-t">Portfolio</a>
            <a href="#services" class="block py-3 px-4 text-gray-700 hover:bg-gray-50 hover:text-accent transition duration-300 border-t">Services</a>
            <a href="#contact" class="block py-3 px-4 text-gray-700 hover:bg-gray-50 hover:text-accent transition duration-300 border-t">Contact</a>
            <button onclick="openModal('paymentModal')" class="w-full text-left py-3 px-4 bg-accent text-white font-semibold hover:bg-yellow-600 transition duration-300 border-t">
                Book Site Visit
            </button>
        </div>
    </header>

    <main>
        <!-- 2. Hero Section -->
        <section id="home" class="hero-bg h-screen flex items-center justify-center text-center">
            <div class="px-4 py-16 max-w-4xl">
                <h1 class="text-4xl sm:text-5xl lg:text-7xl font-extrabold text-white leading-tight mb-4">
                    Bring Your Dream Home to <span class="text-accent">Reality</span>.
                </h1>
                <p class="text-xl sm:text-2xl text-gray-200 mb-8">
                    Modular Kitchens, Luxury Interiors, and a blend of creativity, quality, and trust.
                </p>
                <!-- Interactive CTA Button -->
                <a href="#contact" class="inline-block px-10 py-4 text-lg font-bold rounded-full bg-accent text-white hover:bg-yellow-600 transition duration-300 shadow-2xl transform hover:scale-105 animate-pulse">
                    Book a Free Consultation Today <i class="fas fa-arrow-right ml-2"></i>
                </a>
            </div>
        </section>

        <!-- 3. Services Section -->
        <section id="services" class="py-16 sm:py-24 bg-white">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
                <h2 class="text-3xl sm:text-4xl font-bold text-primary mb-12">Our Core Services</h2>
                <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                    <!-- Service Card 1: Modular Kitchens -->
                    <div class="p-8 rounded-xl interactive-card shadow-xl border border-gray-100">
                        <i class="fas fa-kitchen-set text-5xl text-accent mb-4"></i>
                        <h3 class="text-2xl font-semibold text-primary mb-3">Modular Kitchens</h3>
                        <p class="text-gray-600">Latest designs and high-quality materials tailored to your space and style.</p>
                    </div>

                    <!-- Service Card 2: Luxury Interiors -->
                    <div class="p-8 rounded-xl interactive-card shadow-xl border border-gray-100">
                        <i class="fas fa-couch text-5xl text-accent mb-4"></i>
                        <h3 class="text-2xl font-semibold text-primary mb-3">Luxury Interior Design</h3>
                        <p class="text-gray-600">Stunning and comfortable interior solutions for the entire home, from living rooms to bedrooms.</p>
                    </div>

                    <!-- Service Card 3: Commercial Projects -->
                    <div class="p-8 rounded-xl interactive-card shadow-xl border border-gray-100">
                        <i class="fas fa-building text-5xl text-accent mb-4"></i>
                        <h3 class="text-2xl font-semibold text-primary mb-3">Commercial Projects</h3>
                        <p class="text-gray-600">Design and execution for offices, retail stores, and other commercial spaces.</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- 4. Portfolio Section (Interactive 3D Feature Added) -->
        <section id="portfolio" class="py-16 sm:py-24 bg-gray-50">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <h2 class="text-3xl sm:text-4xl font-bold text-primary text-center mb-12">Our Featured Work</h2>
                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                    
                    <!-- Portfolio Item 1: Interactive 3D View -->
                    <div class="bg-white rounded-xl interactive-card shadow-lg overflow-hidden">
                        <img src="https://placehold.co/600x400/1e3a8a/ffffff?text=Click+for+3D+View" alt="Modular Kitchen Design 3D Preview" class="w-full h-56 object-cover opacity-70">
                        <div class="p-6 text-center">
                            <h3 class="text-xl font-semibold text-primary mb-3">Explore Kitchen in 3D!</h3>
                            <button onclick="openModal('threeDModal'); initThreeD()" class="w-full px-6 py-3 font-bold rounded-lg bg-red-500 text-white hover:bg-red-600 transition duration-300 shadow-md transform hover:scale-[1.03]">
                                <i class="fas fa-cube mr-2"></i> Launch 3D Viewer
                            </button>
                        </div>
                    </div>

                    <!-- Other Portfolio Items -->
                    <div class="bg-white rounded-xl interactive-card shadow-lg overflow-hidden">
                        <img src="https://placehold.co/600x400/f59e0b/1e3a8a?text=Living+Room+Interior" alt="Living Room Interior" class="w-full h-56 object-cover">
                        <div class="p-6">
                            <h3 class="text-xl font-semibold text-primary mb-2">Luxury Living Room</h3>
                            <p class="text-gray-600 text-sm">With opulent furniture and sophisticated lighting schemes.</p>
                        </div>
                    </div>

                    <div class="bg-white rounded-xl interactive-card shadow-lg overflow-hidden">
                        <img src="https://placehold.co/600x400/1e3a8a/ffffff?text=Wardrobe+Design" alt="Wardrobe Design" class="w-full h-56 object-cover">
                        <div class="p-6">
                            <h3 class="text-xl font-semibold text-primary mb-2">Sliding Wardrobes</h3>
                            <p class="text-gray-600 text-sm">Space-saving design with maximum storage capacity.</p>
                        </div>
                    </div>
                    
                    <div class="bg-white rounded-xl interactive-card shadow-lg overflow-hidden">
                        <img src="https://placehold.co/600x400/f59e0b/1e3a8a?text=Office+Interior" alt="Office Interior" class="w-full h-56 object-cover">
                        <div class="p-6">
                            <h3 class="text-xl font-semibold text-primary mb-2">Corporate Office Design</h3>
                            <p class="text-gray-600 text-sm">Modern and functional workspace solutions.</p>
                        </div>
                    </div>

                    <div class="bg-white rounded-xl interactive-card shadow-lg overflow-hidden">
                        <img src="https://placehold.co/600x400/1e3a8a/ffffff?text=Bedrooms" alt="Bedroom Interior" class="w-full h-56 object-cover">
                        <div class="p-6">
                            <h3 class="text-xl font-semibold text-primary mb-2">Cozy Bedrooms</h3>
                            <p class="text-gray-600 text-sm">Relaxing and ergonomic design for restful spaces.</p>
                        </div>
                    </div>

                    <div class="bg-white rounded-xl interactive-card shadow-lg overflow-hidden">
                        <img src="https://placehold.co/600x400/f59e0b/1e3a8a?text=TV+Unit+Design" alt="TV Unit Design" class="w-full h-56 object-cover">
                        <div class="p-6">
                            <h3 class="text-xl font-semibold text-primary mb-2">Modern TV Unit Designs</h3>
                            <p class="text-gray-600 text-sm">Elegant wall-mounted and custom media units.</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- 5. Customer Enquiry Form (Google Sheets Mockup) -->
        <section id="contact" class="py-16 sm:py-24 bg-white">
            <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="text-center mb-12">
                    <h2 class="text-3xl sm:text-4xl font-bold text-primary">Ready to Design Your Space?</h2>
                    <p class="mt-4 text-lg text-gray-600">Tell us about your dream project and get a personalized quote.</p>
                </div>
                
                <div class="bg-gray-50 p-6 sm:p-10 rounded-xl shadow-2xl">
                    <form id="enquiryForm" class="space-y-6">
                        <!-- Form fields remain the same -->
                        <div>
                            <label for="name" class="block text-sm font-medium text-gray-700 mb-1">Full Name</label>
                            <input type="text" id="name" name="name" required class="w-full p-3 border border-gray-300 rounded-lg focus:ring-accent focus:border-accent transition duration-300">
                        </div>
                        <div>
                            <label for="email" class="block text-sm font-medium text-gray-700 mb-1">Email</label>
                            <input type="email" id="email" name="email" required class="w-full p-3 border border-gray-300 rounded-lg focus:ring-accent focus:border-accent transition duration-300">
                        </div>
                        <div>
                            <label for="phone" class="block text-sm font-medium text-gray-700 mb-1">Phone Number</label>
                            <input type="tel" id="phone" name="phone" required class="w-full p-3 border border-gray-300 rounded-lg focus:ring-accent focus:border-accent transition duration-300">
                        </div>
                        <div>
                            <label for="projectType" class="block text-sm font-medium text-gray-700 mb-1">Project Type</label>
                            <select id="projectType" name="projectType" required class="w-full p-3 border border-gray-300 rounded-lg focus:ring-accent focus:border-accent transition duration-300">
                                <option value="" disabled selected>Select an option</option>
                                <option value="Modular Kitchen">Modular Kitchen</option>
                                <option value="Full Home Interior">Full Home Interior</option>
                                <option value="Commercial Design">Commercial Design</option>
                                <option value="Other">Other</option>
                            </select>
                        </div>
                        <div>
                            <label for="message" class="block text-sm font-medium text-gray-700 mb-1">Message (Describe your requirement)</label>
                            <textarea id="message" name="message" rows="4" class="w-full p-3 border border-gray-300 rounded-lg focus:ring-accent focus:border-accent transition duration-300"></textarea>
                        </div>
                        <button type="submit" id="submitButton" class="w-full px-6 py-3 text-lg font-extrabold rounded-lg bg-primary text-white hover:bg-blue-900 transition duration-300 shadow-xl transform hover:scale-[1.01] flex items-center justify-center">
                            <i class="fas fa-hand-holding-usd mr-2"></i> Get Free Quote
                        </button>
                    </form>
                    <div id="formMessage" class="mt-4 text-center text-sm hidden p-3 rounded-lg"></div>
                </div>
            </div>
        </section>
        
        <!-- 6. Site Visit Charge and Booking Section -->
        <section id="site-visit" class="py-16 sm:py-24 bg-primary text-white">
            <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
                <h2 class="text-3xl sm:text-4xl font-bold mb-6 text-accent">Professional Site Visit</h2>
                <p class="text-xl mb-8">
                    Secure your design slot with a refundable fee of <span class="font-extrabold text-accent">₹ 500</span>.
                </p>
                <p class="mb-10 text-gray-200">
                    This fee ensures dedicated consultation and is fully adjusted (deducted) from your final project cost.
                </p>
                <button onclick="openModal('paymentModal')" class="px-10 py-4 text-lg font-bold rounded-full bg-accent text-primary hover:bg-yellow-600 transition duration-300 shadow-xl transform hover:scale-105">
                    Book Site Visit and Pay Fee
                </button>
            </div>
        </section>

    </main>

    <!-- Footer -->
    <footer class="bg-gray-800 text-white py-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid grid-cols-1 md:grid-cols-4 gap-8">
            <!-- Col 1: Logo & Description -->
            <div>
                <h3 class="text-2xl font-extrabold text-accent mb-4">DESIGNER CHOICE</h3>
                <p class="text-gray-400 text-sm">We design your dream spaces with creativity, quality, and reliability.</p>
            </div>
            <!-- Col 2: Quick Links -->
            <div>
                <h4 class="text-lg font-semibold mb-4 border-b border-accent pb-1">Quick Links</h4>
                <ul class="space-y-2">
                    <li><a href="#home" class="text-gray-400 hover:text-white transition duration-300">Home</a></li>
                    <li><a href="#portfolio" class="text-gray-400 hover:text-white transition duration-300">Portfolio</a></li>
                    <li><a href="#services" class="text-gray-400 hover:text-white transition duration-300">Services</a></li>
                </ul>
            </div>
            <!-- Col 3: Contact Details -->
            <div>
                <h4 class="text-lg font-semibold mb-4 border-b border-accent pb-1">Get in Touch</h4>
                <p class="text-gray-400">
                    <i class="fas fa-map-marker-alt mr-2 text-accent"></i> [Your Address Here]
                </p>
                <p class="text-gray-400 mt-2">
                    <i class="fas fa-phone mr-2 text-accent"></i> +91 98765 43210
                </p>
                <p class="text-gray-400 mt-2">
                    <i class="fas fa-envelope mr-2 text-accent"></i> info@designerchoice.com
                </p>
            </div>
            <!-- Col 4: Social Media -->
            <div>
                <h4 class="text-lg font-semibold mb-4 border-b border-accent pb-1">Follow Us</h4>
                <div class="flex space-x-4">
                    <a href="#" class="text-gray-400 hover:text-accent transition duration-300"><i class="fab fa-facebook-f text-2xl"></i></a>
                    <a href="#" class="text-gray-400 hover:text-accent transition duration-300"><i class="fab fa-instagram text-2xl"></i></a>
                    <a href="#" class="text-gray-400 hover:text-accent transition duration-300"><i class="fab fa-linkedin-in text-2xl"></i></a>
                </div>
            </div>
        </div>
        <div class="mt-8 pt-8 border-t border-gray-700 text-center text-gray-500 text-sm">
            &copy; 2025 DESIGNER CHOICE INFRA WORLD. All rights reserved.
        </div>
    </footer>

    <!-- 7. Site Visit Fee Payment Modal (Mockup) -->
    <div id="paymentModal" class="fixed inset-0 bg-gray-900 bg-opacity-75 hidden items-center justify-center z-[100] transition-opacity duration-300">
        <div class="bg-white rounded-xl shadow-2xl p-6 w-11/12 max-w-lg transform scale-100 transition-transform duration-300">
            <div class="flex justify-between items-center border-b pb-3 mb-4">
                <h3 class="text-2xl font-bold text-primary">Pay Site Visit Fee</h3>
                <button onclick="closeModal('paymentModal')" class="text-gray-400 hover:text-gray-700 text-3xl leading-none">
                    &times;
                </button>
            </div>
            <div class="text-center">
                <i class="fas fa-wallet text-6xl text-accent mb-4"></i>
                <p class="text-gray-600 text-lg mb-4">
                    Fee for Design Consultation & Measurement: <span class="font-bold text-primary">₹ 500</span>
                </p>
                <p class="text-sm text-red-500 mb-6">
                    This is a Mock-up. The live website will integrate with a payment gateway (e.g., Razorpay, Paytm) here.
                </p>
                <button id="mockPayButton" class="w-full py-3 text-lg font-bold rounded-lg bg-green-600 text-white hover:bg-green-700 transition duration-300 shadow-lg">
                    <i class="fas fa-money-check-alt mr-2"></i> Pay ₹ 500 (Mock)
                </button>
                <div id="paymentStatus" class="mt-4 text-sm text-center text-blue-600 hidden p-3 rounded-lg bg-blue-100"></div>
            </div>
        </div>
    </div>

    <!-- 8. Interactive 3D Viewer Modal -->
    <div id="threeDModal" class="fixed inset-0 bg-gray-900 bg-opacity-75 hidden items-center justify-center z-[100] transition-opacity duration-300">
        <div class="bg-white rounded-xl shadow-2xl p-4 w-11/12 max-w-4xl transform scale-100 transition-transform duration-300">
            <div class="flex justify-between items-center border-b pb-3 mb-4">
                <h3 class="text-2xl font-bold text-primary"><i class="fas fa-cube mr-2"></i> Interactive Kitchen View (3D)</h3>
                <button onclick="closeModal('threeDModal')" class="text-gray-400 hover:text-gray-700 text-3xl leading-none">
                    &times;
                </button>
            </div>
            <div class="text-center text-sm text-gray-500 mb-4">
                Drag the mouse to rotate the model. This demonstrates our visualization capabilities.
            </div>
            <div id="threeDContainer" class="canvas-container">
                <!-- 3D Canvas will be injected here -->
            </div>
            <div class="mt-4 text-center">
                 <button onclick="closeModal('threeDModal')" class="px-6 py-2 text-md font-semibold rounded-full bg-accent text-white hover:bg-yellow-600 transition duration-300">
                    Close Viewer
                </button>
            </div>
        </div>
    </div>


<script>
    // ** JavaScript Logic **

    // --- Google Sheets Integration Setup (Replace these placeholders!) ---
    const GOOGLE_FORM_URL = 'YOUR_GOOGLE_FORM_URL_HERE'; 
    const FIELD_MAPPINGS = {
        name: 'entry.1234567890', 
        email: 'entry.0987654321', 
        phone: 'entry.1122334455', 
        projectType: 'entry.5544332211', 
        message: 'entry.9988776655', 
    };
    // ----------------------------------------------------------------------

    // --- Global 3D Variables ---
    let scene, camera, renderer, animationFrameId, cube, isDragging = false, previousMousePosition = { x: 0, y: 0 };
    const threeDContainer = document.getElementById('threeDContainer');
    let isThreeDInitialized = false;

    // 1. Mobile Menu Toggle
    const menuButton = document.getElementById('menu-button');
    const mobileMenu = document.getElementById('mobile-menu');

    menuButton.addEventListener('click', () => {
        mobileMenu.classList.toggle('hidden');
    });

    // 2. Modal Functions
    function openModal(modalId) {
        document.getElementById(modalId).classList.remove('hidden');
        document.getElementById(modalId).classList.add('flex');
    }

    function closeModal(modalId) {
        document.getElementById(modalId).classList.add('hidden');
        document.getElementById(modalId).classList.remove('flex');
        // Stop 3D animation if it's the 3D modal being closed
        if (modalId === 'threeDModal' && animationFrameId) {
            cancelAnimationFrame(animationFrameId);
            animationFrameId = null;
        }
    }

    // 3. Three.js Initialization and Animation for 3D Viewer
    function initThreeD() {
        if (isThreeDInitialized) {
             // Restart animation loop if already initialized
            animate(); 
            return; 
        }

        // 3D Setup
        const container = threeDContainer;
        
        // Renderer Setup (Must clear container first)
        container.innerHTML = ''; 
        renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
        renderer.setSize(container.clientWidth, container.clientHeight);
        renderer.setClearColor(0x222222, 1); // Dark gray background for 3D
        container.appendChild(renderer.domElement);

        // Scene and Camera Setup
        scene = new THREE.Scene();
        camera = new THREE.PerspectiveCamera(50, container.clientWidth / container.clientHeight, 0.1, 1000);
        camera.position.set(2, 2, 4);

        // Lighting
        const ambientLight = new THREE.AmbientLight(0xffffff, 0.5);
        scene.add(ambientLight);
        const directionalLight = new THREE.DirectionalLight(0xffffff, 0.8);
        directionalLight.position.set(5, 10, 7.5);
        scene.add(directionalLight);

        // --- Kitchen Model Mockup (Simple Boxes) ---
        // 1. Base Cabinets (Grey)
        const baseMaterial = new THREE.MeshPhongMaterial({ color: 0x888888 });
        const baseGeometry = new THREE.BoxGeometry(3, 1, 1.5);
        const baseCabinets = new THREE.Mesh(baseGeometry, baseMaterial);
        baseCabinets.position.set(0, 0.5, 0);
        scene.add(baseCabinets);

        // 2. Countertop (White/Marble look)
        const counterMaterial = new THREE.MeshPhongMaterial({ color: 0xeeeeee });
        const counterGeometry = new THREE.BoxGeometry(3.1, 0.1, 1.6);
        const countertop = new THREE.Mesh(counterGeometry, counterMaterial);
        countertop.position.set(0, 1.05, 0);
        scene.add(countertop);
        
        // 3. Wall Cabinets (Accent Color - Blue)
        const wallMaterial = new THREE.MeshPhongMaterial({ color: 0x1e3a8a });
        const wallGeometry = new THREE.BoxGeometry(2, 1.5, 0.5);
        const wallCabinets = new THREE.Mesh(wallGeometry, wallMaterial);
        wallCabinets.position.set(0.5, 2.5, -0.5);
        scene.add(wallCabinets);

        // Floor Plane
        const floorGeometry = new THREE.PlaneGeometry(10, 10);
        const floorMaterial = new THREE.MeshPhongMaterial({ color: 0x444444, side: THREE.DoubleSide });
        const floor = new THREE.Mesh(floorGeometry, floorMaterial);
        floor.rotation.x = Math.PI / 2; // Rotate to lie flat
        floor.position.y = 0;
        scene.add(floor);
        
        // Look at the center of the kitchen
        camera.lookAt(baseCabinets.position);

        // --- Interaction Handlers (Mouse/Touch Rotation) ---
        function onMouseDown(event) { isDragging = true; previousMousePosition.x = event.clientX; previousMousePosition.y = event.clientY; }
        function onMouseUp() { isDragging = false; }
        function onMouseMove(event) {
            if (!isDragging) return;
            const deltaX = event.clientX - previousMousePosition.x;
            const deltaY = event.clientY - previousMousePosition.y;
            
            // Rotate the entire scene around the Y axis
            scene.rotation.y += deltaX * 0.005; 
            
            previousMousePosition.x = event.clientX;
            previousMousePosition.y = event.clientY;
            renderer.render(scene, camera);
        }

        // Touch Handlers
        function onTouchStart(event) { onMouseDown(event.touches[0]); }
        function onTouchEnd() { onMouseUp(); }
        function onTouchMove(event) { 
            event.preventDefault(); // Prevent scrolling
            onMouseMove(event.touches[0]); 
        }

        container.addEventListener('mousedown', onMouseDown, false);
        container.addEventListener('mouseup', onMouseUp, false);
        container.addEventListener('mousemove', onMouseMove, false);
        container.addEventListener('touchstart', onTouchStart, false);
        container.addEventListener('touchend', onTouchEnd, false);
        container.addEventListener('touchmove', onTouchMove, false);


        // Handle Resize
        window.addEventListener('resize', onResize, false);
        function onResize() {
            camera.aspect = container.clientWidth / container.clientHeight;
            camera.updateProjectionMatrix();
            renderer.setSize(container.clientWidth, container.clientHeight);
            renderer.render(scene, camera);
        }
        
        // Start Animation Loop
        animate();
        isThreeDInitialized = true;
    }

    // Animation Loop
    function animate() {
        animationFrameId = requestAnimationFrame(animate);

        // Add subtle constant rotation when not dragging
        if (!isDragging) {
            scene.rotation.y += 0.002;
        }

        renderer.render(scene, camera);
    }
    
    window.onload = function() {
        // Initial setup for the 3D container size when the page loads, in case the modal opens quickly
        if (threeDContainer) {
            window.addEventListener('resize', () => {
                if (isThreeDInitialized && renderer) {
                    renderer.setSize(threeDContainer.clientWidth, threeDContainer.clientHeight);
                    camera.aspect = threeDContainer.clientWidth / threeDContainer.clientHeight;
                    camera.updateProjectionMatrix();
                }
            });
        }
    };


    // 4. Form Submission Handling (Google Sheets Integration)
    const enquiryForm = document.getElementById('enquiryForm');
    const formMessage = document.getElementById('formMessage');
    const submitButton = document.getElementById('submitButton');

    enquiryForm.addEventListener('submit', async (e) => {
        e.preventDefault(); 
        
        // Basic validation and checking for placeholder values
        if (GOOGLE_FORM_URL === 'YOUR_GOOGLE_FORM_URL_HERE' || FIELD_MAPPINGS.name === 'entry.1234567890') {
             formMessage.textContent = 'Error: Please update GOOGLE_FORM_URL and FIELD_MAPPINGS in the script to enable Google Sheets integration.';
             formMessage.className = 'mt-4 text-center text-sm p-3 rounded-lg text-red-700 bg-red-100 block';
             return;
        }

        // Set loading state
        submitButton.disabled = true;
        submitButton.innerHTML = '<i class="fas fa-spinner fa-spin mr-2"></i> Sending Quote Request...';
        formMessage.classList.add('hidden');

        // Prepare data for Google Form submission
        const formData = new FormData(enquiryForm);
        const data = new URLSearchParams();

        for (const [key, value] of formData.entries()) {
            if (FIELD_MAPPINGS[key]) {
                data.append(FIELD_MAPPINGS[key], value);
            }
        }
        
        try {
            const response = await fetch(GOOGLE_FORM_URL, {
                method: 'POST',
                mode: 'no-cors', 
                body: data,
            });

            formMessage.textContent = 'Success! Your quote request has been received. We will contact you shortly.';
            formMessage.className = 'mt-4 text-center text-sm p-3 rounded-lg text-green-700 bg-green-100 block';
            enquiryForm.reset(); 

        } catch (error) {
            console.error("Form Submission Error:", error);
            formMessage.textContent = 'Submission failed! Please check your network and Google Form setup. Details: ' + error.message;
            formMessage.className = 'mt-4 text-center text-sm p-3 rounded-lg text-red-700 bg-red-100 block';
        } finally {
            // Reset button state
            submitButton.disabled = false;
            submitButton.innerHTML = '<i class="fas fa-hand-holding-usd mr-2"></i> Get Free Quote';

            // Hide message after 5 seconds
            setTimeout(() => {
                formMessage.classList.add('hidden');
            }, 5000);
        }
    });

    // 5. Mock Payment Handling
    const mockPayButton = document.getElementById('mockPayButton');
    const paymentStatus = document.getElementById('paymentStatus');

    mockPayButton.addEventListener('click', () => {
        mockPayButton.disabled = true;
        mockPayButton.innerHTML = '<i class="fas fa-spinner fa-spin mr-2"></i> Processing...';
        
        setTimeout(() => {
            paymentStatus.textContent = "Payment Successful! Your site visit is booked. Our team will contact you shortly.";
            paymentStatus.classList.remove('hidden');
            mockPayButton.textContent = "Payment Successful!";
            mockPayButton.classList.remove('bg-green-600', 'hover:bg-green-700');
            mockPayButton.classList.add('bg-gray-400');
            
            setTimeout(() => {
                closeModal('paymentModal');
                mockPayButton.disabled = false;
                mockPayButton.textContent = "Pay ₹ 500 (Mock)";
                mockPayButton.classList.add('bg-green-600', 'hover:bg-green-700');
                mockPayButton.classList.remove('bg-gray-400');
                paymentStatus.classList.add('hidden');
            }, 5000);
            
        }, 2000);
    });

    // 6. Close mobile menu when an anchor link is clicked
    document.querySelectorAll('#mobile-menu a').forEach(item => {
        item.addEventListener('click', () => {
            mobileMenu.classList.add('hidden');
        });
    });
    
</script>

</body>
</html>

