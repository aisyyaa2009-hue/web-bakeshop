# web-bakeshop
"From the oven to the heart: warm bread is a hug in edible form."
[gemini-code-1796267907567.html](https://github.com/user-attachments/files/35777040/gemini-code-1796267907567.html)
<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Crème &amp; Cacao Bakeshop | Artisan Pastry, Cakes &amp; Coffee</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Playfair Display & Plus Jakarta Sans -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,500;0,600;0,700;1,500&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        beige: {
                            50: '#FDFBF7',   // Warm White / Cream
                            100: '#F5EBE0',  // Warm Cream Signature
                            200: '#EADBC8',  // Warm Sand Beige
                            300: '#D8C3A5',  // Accent Toasted Wheat
                        },
                        choco: {
                            500: '#8D5B4C',  // Milk Chocolate
                            600: '#5C3A21',  // Warm Cocoa
                            700: '#4A3525',  // Rich Chocolate Palette
                            800: '#3E2723',  // Dark Rich Chocolate
                        }
                    },
                    fontFamily: {
                        serif: ['"Playfair Display"', 'serif'],
                        sans: ['"Plus Jakarta Sans"', 'sans-serif'],
                    }
                }
            }
        }
    </script>

    <style>
        .menu-book-paper {
            background-color: #FDFBF7;
            background-image: 
                linear-gradient(to right, rgba(74, 53, 37, 0.04) 1px, transparent 1px),
                linear-gradient(to bottom, rgba(74, 53, 37, 0.04) 1px, transparent 1px);
            background-size: 24px 24px;
        }
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #F5EBE0;
        }
        ::-webkit-scrollbar-thumb {
            background: #C5A880;
            border-radius: 9999px;
        }
    </style>
</head>
<body class="bg-beige-50 text-choco-800 font-sans antialiased selection:bg-choco-800 selection:text-beige-50">

    <!-- Toast Notification -->
    <div id="toast-notification" class="fixed bottom-5 right-5 z-50 transform translate-y-24 opacity-0 transition-all duration-300 pointer-events-none">
        <div class="bg-choco-800 text-beige-50 px-5 py-3.5 rounded-2xl shadow-xl border border-beige-300/30 flex items-center gap-3">
            <i data-lucide="check-circle-2" class="w-5 h-5 text-beige-200 shrink-0"></i>
            <span id="toast-message" class="text-sm font-medium">Item added to cart!</span>
        </div>
    </div>

    <!-- Navigation Bar -->
    <header class="sticky top-0 z-40 bg-beige-50/90 backdrop-blur-md border-b border-beige-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center h-20">
                <a href="#home" class="flex items-center gap-3 group">
                    <div class="w-10 h-10 rounded-full bg-choco-800 text-beige-50 flex items-center justify-center font-serif font-bold text-lg shadow-sm group-hover:bg-choco-700 transition">
                        C&amp;C
                    </div>
                    <div>
                        <span class="font-serif font-bold text-xl sm:text-2xl tracking-tight text-choco-800 block leading-none">Crème &amp; Cacao</span>
                        <span class="text-[11px] uppercase tracking-[0.2em] text-choco-600 font-semibold">Artisan Bakeshop</span>
                    </div>
                </a>

                <nav class="hidden md:flex items-center gap-7 text-sm font-medium text-choco-800">
                    <a href="#home" class="hover:text-choco-500 transition">Home</a>
                    <a href="#about" class="hover:text-choco-500 transition">About Us</a>
                    <a href="#gallery" class="hover:text-choco-500 transition">Gallery</a>
                    <a href="#menu" class="hover:text-choco-500 transition">Menu Book</a>
                    <a href="#contact" class="hover:text-choco-500 transition">Contact &amp; Social</a>
                </nav>

                <div class="flex items-center gap-3">
                    <button onclick="toggleCartDrawer()" class="relative inline-flex items-center gap-2 bg-beige-100 hover:bg-beige-200 text-choco-800 border border-beige-300 px-4 py-2.5 rounded-full text-sm font-semibold transition">
                        <i data-lucide="shopping-bag" class="w-4 h-4"></i>
                        <span class="hidden sm:inline">Order Bag</span>
                        <span id="cart-badge" class="bg-choco-800 text-beige-50 text-xs w-5 h-5 rounded-full flex items-center justify-center font-bold">0</span>
                    </button>

                    <button id="mobile-menu-btn" onclick="toggleMobileMenu()" class="md:hidden p-2.5 rounded-xl bg-beige-100 text-choco-800 hover:bg-beige-200 transition" aria-label="Open Menu">
                        <i data-lucide="menu" class="w-5 h-5"></i>
                    </button>
                </div>
            </div>
        </div>

        <div id="mobile-nav" class="hidden md:hidden bg-beige-100 border-b border-beige-200 px-6 py-4 space-y-3">
            <a href="#home" onclick="toggleMobileMenu()" class="block py-2 text-choco-800 font-medium">Home</a>
            <a href="#about" onclick="toggleMobileMenu()" class="block py-2 text-choco-800 font-medium">About Us</a>
            <a href="#gallery" onclick="toggleMobileMenu()" class="block py-2 text-choco-800 font-medium">Gallery</a>
            <a href="#menu" onclick="toggleMobileMenu()" class="block py-2 text-choco-800 font-medium">Digital Menu Book</a>
            <a href="#contact" onclick="toggleMobileMenu()" class="block py-2 text-choco-800 font-medium">Contact &amp; Social</a>
        </div>
    </header>

    <main>
        <!-- Hero Section -->
        <section id="home" class="relative overflow-hidden bg-gradient-to-b from-beige-100 via-beige-50 to-beige-50 pt-12 pb-20 lg:pt-16 lg:pb-28">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="grid lg:grid-cols-12 gap-12 items-center">
                    <div class="lg:col-span-6 space-y-6 text-center lg:text-left">
                        <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-white border border-beige-200 shadow-sm text-xs font-semibold tracking-wider uppercase text-choco-700">
                            <span class="w-2 h-2 rounded-full bg-choco-700 animate-pulse"></span>
                            Aesthetic Warm Beige Bakeshop • South Jakarta
                        </div>
                        <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-bold text-choco-800 leading-[1.15]">
                            The Warmth of Pastry &amp; Cocoa in Every Bite.
                        </h1>
                        <p class="text-base sm:text-lg text-choco-700/90 max-w-xl mx-auto lg:mx-0 leading-relaxed">
                            Enjoy crispy saltbread, melted soft cookies, artisan cakes, and fine coffee &amp; chocolate beverages in our cozy classic European-styled cafe.
                        </p>
                        <div class="flex flex-wrap items-center justify-center lg:justify-start gap-4 pt-2">
                            <a href="#menu" class="inline-flex items-center gap-2 bg-choco-800 hover:bg-choco-700 text-beige-50 px-7 py-3.5 rounded-full font-semibold text-sm shadow-md transition">
                                <i data-lucide="book-open" class="w-4 h-4"></i>
                                Open Digital Menu Book
                            </a>
                            <a href="https://wa.me/6281234567890?text=Hello%20Crème%20&%20Cacao%20Bakeshop,%20I%20would%20like%20to%20inquire%20about%20your%20menu%20and%20orders." target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 bg-emerald-700 hover:bg-emerald-800 text-white px-7 py-3.5 rounded-full font-semibold text-sm shadow-md transition">
                                <i data-lucide="message-circle" class="w-4 h-4"></i>
                                WhatsApp Chat
                            </a>
                        </div>
                    </div>

                    <div class="lg:col-span-6">
                        <div class="grid grid-cols-12 gap-4 items-end">
                            <div class="col-span-7 relative group">
                                <div class="overflow-hidden rounded-t-[120px] rounded-b-3xl border-4 border-white shadow-xl bg-beige-200 aspect-[3/4]">
                                    <img 
                                        src="image_da232b.png" 
                                        alt="Crème & Cacao Bakeshop storefront exterior in warm beige with flower decorations" 
                                        class="w-full h-full object-cover group-hover:scale-105 transition duration-700">
                                </div>
                                <div class="absolute bottom-4 left-4 right-4 bg-white/95 backdrop-blur-sm px-4 py-2.5 rounded-2xl shadow-md border border-beige-200">
                                    <p class="text-[11px] uppercase tracking-wider text-choco-600 font-bold">Storefront</p>
                                    <p class="font-serif font-semibold text-sm text-choco-800">Exterior Front View</p>
                                </div>
                            </div>

                            <div class="col-span-5 space-y-4">
                                <div class="overflow-hidden rounded-3xl border-4 border-white shadow-xl bg-beige-200 aspect-[3/4] relative group">
                                    <img 
                                        src="image_da268f.png" 
                                        alt="Interior of Crème & Cacao Bakeshop with pastel pendant lamps and pastry display" 
                                        class="w-full h-full object-cover group-hover:scale-105 transition duration-700">
                                    <div class="absolute bottom-3 left-3 right-3 bg-white/95 backdrop-blur-sm px-3 py-2 rounded-xl shadow-md border border-beige-200">
                                        <p class="text-[10px] uppercase tracking-wider text-choco-600 font-bold">Cozy Interior</p>
                                        <p class="font-serif font-semibold text-xs text-choco-800">Indoor Ambiance</p>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- About Us -->
        <section id="about" class="py-20 bg-white border-t border-beige-200">
            <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
                <span class="text-xs font-bold uppercase tracking-[0.2em] text-choco-600">About Us</span>
                <h2 class="font-serif text-3xl sm:text-4xl font-bold text-choco-800">Crafted with Care &amp; Premium Ingredients</h2>
                <p class="text-choco-700 text-base sm:text-lg leading-relaxed">
                    Crème &amp; Cacao Bakeshop stems from a deep passion for artisan baking and high-quality chocolate. Every morning, our ovens fire up to bake buttery saltbread, melty soft cookies, and classic cakes designed to greet your day with absolute warmth.
                </p>
            </div>
        </section>

        <!-- Gallery Section: Storefront & Interior -->
        <section id="gallery" class="py-20 bg-beige-100/70 border-t border-beige-200">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="text-center max-w-2xl mx-auto mb-14">
                    <span class="text-xs font-bold uppercase tracking-[0.2em] text-choco-600">Gallery &amp; Architecture</span>
                    <h2 class="font-serif text-3xl sm:text-4xl font-bold text-choco-800 mt-2">Exterior &amp; Interior Views</h2>
                    <p class="text-choco-700 mt-3 text-sm sm:text-base">
                        Explore our aesthetic cafe corners combining classic European architecture with calming beige, warm cream, and rich chocolate tones.
                    </p>
                </div>

                <div class="grid md:grid-cols-2 gap-8 lg:gap-10">
                    <!-- Storefront Card -->
                    <article class="bg-white rounded-3xl overflow-hidden border border-beige-200 shadow-md group">
                        <div class="relative aspect-[4/3] overflow-hidden bg-beige-200">
                            <img src="image_da232b.png" alt="Crème & Cacao Bakeshop Exterior" class="w-full h-full object-cover group-hover:scale-105 transition duration-700">
                            <span class="absolute top-4 left-4 bg-choco-800 text-beige-50 text-xs font-semibold px-3.5 py-1.5 rounded-full shadow">
                                Storefront Exterior
                            </span>
                        </div>
                        <div class="p-6 sm:p-8">
                            <h3 class="font-serif text-2xl font-bold text-choco-800">Classic Cream Facade &amp; Wooden Entrance</h3>
                            <p class="text-choco-700 text-sm sm:text-base mt-2.5 leading-relaxed">
                                Featuring a cozy beige awning, a large glass display window showcasing freshly baked goods, and natural flower vine decor flanking the wooden door.
                            </p>
                        </div>
                    </article>

                    <!-- Interior Card -->
                    <article class="bg-white rounded-3xl overflow-hidden border border-beige-200 shadow-md group">
                        <div class="relative aspect-[4/3] overflow-hidden bg-choco-800">
                            <img src="image_da268f.png" alt="Crème & Cacao Bakeshop Interior" class="w-full h-full object-cover group-hover:scale-105 transition duration-700">
                            <span class="absolute top-4 left-4 bg-choco-800 text-beige-50 text-xs font-semibold px-3.5 py-1.5 rounded-full shadow">
                                Indoor Interior
                            </span>
                        </div>
                        <div class="p-6 sm:p-8">
                            <h3 class="font-serif text-2xl font-bold text-choco-800">Warm Ambiance, Pendant Lamps &amp; Coffee Bar</h3>
                            <p class="text-choco-700 text-sm sm:text-base mt-2.5 leading-relaxed">
                                A welcoming indoor setting featuring neatly arranged pastry counters, classic wooden tables, and aesthetic pendant lighting creating ultimate comfort.
                            </p>
                        </div>
                    </article>
                </div>
            </div>
        </section>

        <!-- Digital Menu Book -->
        <section id="menu" class="py-20 bg-white border-t border-beige-200">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="text-center max-w-3xl mx-auto mb-10">
                    <span class="text-xs font-bold uppercase tracking-[0.2em] text-choco-600">Illustrated Digital Menu Book</span>
                    <h2 class="font-serif text-3xl sm:text-4xl lg:text-5xl font-bold text-choco-800 mt-2">Crème &amp; Cacao Menu Book</h2>
                    <p class="text-choco-700 mt-3 text-sm sm:text-base">
                        Complete with illustrations and real picture references. Click <strong>"+ Add"</strong> to order or build your shopping list.
                    </p>
                </div>

                <!-- Menu Category Tabs -->
                <div class="flex flex-wrap justify-center gap-2.5 sm:gap-3 mb-10">
                    <button onclick="filterMenu('all')" data-category="all" class="menu-tab active px-5 py-2.5 rounded-full text-sm font-semibold bg-choco-800 text-beige-50 shadow-sm transition">
                        All Items
                    </button>
                    <button onclick="filterMenu('pastry')" data-category="pastry" class="menu-tab px-5 py-2.5 rounded-full text-sm font-semibold bg-beige-100 text-choco-800 border border-beige-300 hover:bg-beige-200 transition">
                        Bakery &amp; Pastry
                    </button>
                    <button onclick="filterMenu('cookies')" data-category="cookies" class="menu-tab px-5 py-2.5 rounded-full text-sm font-semibold bg-beige-100 text-choco-800 border border-beige-300 hover:bg-beige-200 transition">
                        Soft Cookies
                    </button>
                    <button onclick="filterMenu('cakes')" data-category="cakes" class="menu-tab px-5 py-2.5 rounded-full text-sm font-semibold bg-beige-100 text-choco-800 border border-beige-300 hover:bg-beige-200 transition">
                        Artisan Cakes
                    </button>
                    <button onclick="filterMenu('beverages')" data-category="beverages" class="menu-tab px-5 py-2.5 rounded-full text-sm font-semibold bg-beige-100 text-choco-800 border border-beige-300 hover:bg-beige-200 transition">
                        Beverages
                    </button>
                </div>

                <!-- Digital Menu Book Paper -->
                <div class="menu-book-paper rounded-[2rem] border-2 border-beige-300 shadow-2xl p-5 sm:p-8 lg:p-12">
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 pb-6 mb-8 border-b-2 border-dashed border-choco-800/20">
                        <div>
                            <span class="font-serif italic text-choco-600 text-sm">Handcrafted Daily with Real Picture Reference</span>
                            <h3 id="active-chapter-title" class="font-serif text-2xl sm:text-3xl font-bold text-choco-800">Complete Menu Catalog</h3>
                        </div>
                    </div>

                    <!-- Menu Items Grid -->
                    <div id="menu-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6 lg:gap-8">
                        <!-- Rendered dynamically via JavaScript -->
                    </div>
                </div>
            </div>
        </section>

        <!-- Social Media, Contact & Online Ordering -->
        <section id="contact" class="py-20 bg-beige-100/90 border-t border-beige-200">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="bg-choco-800 text-beige-50 rounded-[2rem] p-8 sm:p-12 lg:p-16 shadow-xl relative overflow-hidden">
                    <div class="relative z-10 grid lg:grid-cols-12 gap-10 items-center">
                        <div class="lg:col-span-6 space-y-6">
                            <span class="inline-block px-4 py-1.5 rounded-full bg-white/10 border border-white/20 text-beige-200 text-xs font-semibold uppercase tracking-widest">
                                More Info &amp; Custom Orders
                            </span>
                            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-white leading-tight">
                                Reach Out via WhatsApp, Instagram &amp; Email
                            </h2>
                            <p class="text-beige-100/90 text-sm sm:text-base leading-relaxed">
                                Have questions regarding our menu, custom birthday cakes, hampers, or online orders for your local area? Our team is ready to assist you through the channels below:
                            </p>

                            <!-- Social Media & Contact Buttons -->
                            <div class="flex flex-wrap gap-3 pt-2">
                                <a href="https://wa.me/6281234567890?text=Hello%20Crème%20&%20Cacao%20Bakeshop,%20I%20would%20like%20to%20inquire%20about%20a%20custom%20order." target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 bg-emerald-600 hover:bg-emerald-700 text-white px-6 py-3.5 rounded-full font-bold text-sm shadow transition">
                                    <i data-lucide="message-circle" class="w-4 h-4"></i>
                                    Official WhatsApp
                                </a>
                                <a href="https://www.instagram.com/amoonaa4_?knvt=MWpmbmdkNDh0dG9odQ==" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 bg-gradient-to-r from-purple-600 via-pink-600 to-amber-500 hover:opacity-95 text-white px-6 py-3.5 rounded-full font-bold text-sm shadow transition">
                                    <i data-lucide="instagram" class="w-4 h-4"></i>
                                    Instagram (@amoonaa4_)
                                </a>
                                <a href="mailto:order@cremecacaobakeshop.id" class="inline-flex items-center gap-2 bg-white hover:bg-beige-100 text-choco-800 px-6 py-3.5 rounded-full font-bold text-sm shadow transition">
                                    <i data-lucide="mail" class="w-4 h-4"></i>
                                    Official Email
                                </a>
                            </div>
                        </div>

                        <!-- E-Commerce & Delivery Cards -->
                        <div class="lg:col-span-6 grid sm:grid-cols-2 gap-4">
                            <div class="bg-white text-choco-800 p-5 rounded-2xl shadow flex flex-col justify-between">
                                <div class="flex items-center justify-between mb-3">
                                    <span class="w-10 h-10 rounded-xl bg-amber-600 text-white flex items-center justify-center font-bold text-sm">SF</span>
                                    <span class="text-xs font-semibold text-emerald-700 bg-emerald-50 px-2.5 py-1 rounded-full">Active</span>
                                </div>
                                <div>
                                    <h3 class="font-serif font-bold text-lg">ShopeeFood</h3>
                                    <p class="text-xs text-choco-700 mt-1">Instant food and beverage delivery for nearby local areas.</p>
                                </div>
                            </div>

                            <div class="bg-white text-choco-800 p-5 rounded-2xl shadow flex flex-col justify-between">
                                <div class="flex items-center justify-between mb-3">
                                    <span class="w-10 h-10 rounded-xl bg-emerald-700 text-white flex items-center justify-center font-bold text-sm">GF</span>
                                    <span class="text-xs font-semibold text-emerald-700 bg-emerald-50 px-2.5 py-1 rounded-full">Active</span>
                                </div>
                                <div>
                                    <h3 class="font-serif font-bold text-lg">GoFood</h3>
                                    <p class="text-xs text-choco-700 mt-1">Fast delivery directly from our baking kitchen to your doorstep.</p>
                                </div>
                            </div>

                            <div class="bg-white text-choco-800 p-5 rounded-2xl shadow flex flex-col justify-between sm:col-span-2">
                                <div class="flex items-center justify-between mb-3">
                                    <div class="flex items-center gap-2">
                                        <span class="w-10 h-10 rounded-xl bg-choco-700 text-white flex items-center justify-center font-bold text-sm">TP</span>
                                        <span class="font-serif font-bold text-base">Tokopedia &amp; Shopee Mall</span>
                                    </div>
                                    <span class="text-xs font-semibold text-amber-700 bg-amber-50 px-2.5 py-1 rounded-full">Nationwide Shipping</span>
                                </div>
                                <p class="text-xs text-choco-700">Available for Soft Cookies jar delivery and special hampers across regions.</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Store Address & Map -->
        <section class="py-20 bg-white border-t border-beige-200">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="grid lg:grid-cols-12 gap-10 items-center">
                    <div class="lg:col-span-5 space-y-6">
                        <span class="text-xs font-bold uppercase tracking-[0.2em] text-choco-600">Location &amp; Hours</span>
                        <h2 class="font-serif text-3xl sm:text-4xl font-bold text-choco-800">Store Address</h2>
                        <div class="space-y-4 bg-beige-50 p-6 rounded-3xl border border-beige-200 shadow-sm">
                            <div class="flex items-start gap-3.5">
                                <div class="w-10 h-10 rounded-xl bg-beige-100 text-choco-800 flex items-center justify-center shrink-0 mt-0.5">
                                    <i data-lucide="map-pin" class="w-5 h-5"></i>
                                </div>
                                <div>
                                    <h3 class="font-serif font-bold text-base text-choco-800">Cafe Address</h3>
                                    <p class="text-sm text-choco-700 mt-0.5">Jl. Melawai Raya No. 28, Melawai, Kebayoran Baru, South Jakarta City, Jakarta 12160</p>
                                </div>
                            </div>
                            <div class="flex items-start gap-3.5 pt-3 border-t border-beige-200">
                                <div class="w-10 h-10 rounded-xl bg-beige-100 text-choco-800 flex items-center justify-center shrink-0 mt-0.5">
                                    <i data-lucide="clock" class="w-5 h-5"></i>
                                </div>
                                <div>
                                    <h3 class="font-serif font-bold text-base text-choco-800">Opening Hours</h3>
                                    <p class="text-sm text-choco-700 mt-0.5">Everyday: 07:00 AM – 09:00 PM WIB</p>
                                </div>
                            </div>
                        </div>
                        <button onclick="copyAddress()" class="inline-flex items-center gap-2 bg-choco-800 hover:bg-choco-700 text-beige-50 px-6 py-3 rounded-full text-sm font-semibold transition shadow">
                            <i data-lucide="copy" class="w-4 h-4"></i>
                            Copy Full Address
                        </button>
                    </div>

                    <div class="lg:col-span-7">
                        <div class="bg-beige-100 p-3 rounded-[2rem] border border-beige-200 shadow-lg">
                            <div class="rounded-[1.5rem] overflow-hidden aspect-[16/10] bg-beige-200">
                                <iframe title="Crème & Cacao Bakeshop Location" src="https://www.openstreetmap.org/export/embed.html?bbox=106.7950%2C-6.2485%2C106.8050%2C-6.2415&amp;layer=mapnik&amp;marker=-6.2450%2C106.8000" class="w-full h-full border-0" loading="lazy"></iframe>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- Footer -->
    <footer class="bg-choco-800 text-beige-200 py-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex flex-col md:flex-row items-center justify-between gap-6 pb-8 border-b border-beige-200/15">
                <div class="text-center md:text-left">
                    <span class="font-serif font-bold text-2xl text-white">Crème &amp; Cacao Bakeshop</span>
                    <p class="text-xs text-beige-300 mt-1">Jl. Melawai Raya No. 28, Kebayoran Baru, South Jakarta • Instagram: @amoonaa4_</p>
                </div>
                <div class="flex items-center gap-4">
                    <a href="https://wa.me/6281234567890" target="_blank" rel="noopener noreferrer" class="w-10 h-10 rounded-full bg-white/10 hover:bg-white/20 flex items-center justify-center text-white transition" aria-label="WhatsApp">
                        <i data-lucide="message-circle" class="w-5 h-5"></i>
                    </a>
                    <a href="https://www.instagram.com/amoonaa4_?knvt=MWpmbmdkNDh0dG9odQ==" target="_blank" rel="noopener noreferrer" class="w-10 h-10 rounded-full bg-white/10 hover:bg-white/20 flex items-center justify-center text-white transition" aria-label="Instagram">
                        <i data-lucide="instagram" class="w-5 h-5"></i>
                    </a>
                    <a href="mailto:order@cremecacaobakeshop.id" class="w-10 h-10 rounded-full bg-white/10 hover:bg-white/20 flex items-center justify-center text-white transition" aria-label="Email">
                        <i data-lucide="mail" class="w-5 h-5"></i>
                    </a>
                </div>
            </div>
            <div class="pt-6 flex flex-col sm:flex-row items-center justify-between gap-3 text-xs text-beige-300/80">
                <p>&copy; 2026 Crème &amp; Cacao Bakeshop. All Rights Reserved.</p>
                <p>Warm Beige, Cream, White &amp; Chocolate Aesthetic</p>
            </div>
        </div>
    </footer>

    <!-- Cart Drawer -->
    <div id="cart-drawer" class="fixed inset-0 z-50 hidden">
        <div onclick="toggleCartDrawer()" class="absolute inset-0 bg-choco-800/60 backdrop-blur-xs"></div>
        <div class="absolute right-0 top-0 bottom-0 w-full max-w-md bg-beige-50 shadow-2xl flex flex-col border-l border-beige-300">
            <div class="p-6 bg-white border-b border-beige-200 flex items-center justify-between">
                <div>
                    <h3 class="font-serif font-bold text-xl text-choco-800">Order Bag</h3>
                    <p class="text-xs text-choco-600">Order directly via WhatsApp or Email</p>
                </div>
                <button onclick="toggleCartDrawer()" class="p-2 rounded-full bg-beige-100 hover:bg-beige-200 text-choco-800">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>

            <div id="cart-items-container" class="flex-1 overflow-y-auto p-6 space-y-4">
                <!-- Filled via JS -->
            </div>

            <div class="p-6 bg-white border-t border-beige-200 space-y-4">
                <div class="flex items-center justify-between text-base font-bold text-choco-800">
                    <span>Estimated Total</span>
                    <span id="cart-total-price" class="font-serif text-xl">Rp 0</span>
                </div>
                <div class="space-y-2">
                    <input type="text" id="customer-name" placeholder="Your Name" class="w-full px-3.5 py-2 text-sm rounded-xl bg-beige-50 border border-beige-300 focus:outline-none focus:border-choco-800">
                    <input type="text" id="customer-address" placeholder="Nearby Delivery Address" class="w-full px-3.5 py-2 text-sm rounded-xl bg-beige-50 border border-beige-300 focus:outline-none focus:border-choco-800">
                </div>
                <div class="grid grid-cols-1 gap-2 pt-1">
                    <button onclick="checkoutViaWhatsApp()" class="w-full inline-flex items-center justify-center gap-2 bg-emerald-700 hover:bg-emerald-800 text-white py-3 rounded-xl font-semibold text-sm shadow transition">
                        <i data-lucide="message-circle" class="w-4 h-4"></i>
                        Order via Official WhatsApp
                    </button>
                    <button onclick="checkoutViaEmail()" class="w-full inline-flex items-center justify-center gap-2 bg-choco-800 hover:bg-choco-700 text-beige-50 py-3 rounded-xl font-semibold text-sm shadow transition">
                        <i data-lucide="mail" class="w-4 h-4"></i>
                        Send Order to Email
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- JavaScript & Menu Data -->
    <script>
        const menuItems = [
            // Bakery & Pastry
            { id: 1, category: 'pastry', categoryLabel: 'Bakery & Pastry', name: 'Saltbread (Shio Pan)', price: 22000, badge: 'Best Seller', description: 'Signature buttery saltbread with golden crispy crust and sea salt topping.', image: 'image_daa302.png' },
            { id: 2, category: 'pastry', categoryLabel: 'Bakery & Pastry', name: 'Chocolate Pastry & Saltbread Choco', price: 28000, badge: 'Signature', description: 'Buttery laminated pastry filled with melty Belgian dark chocolate.', image: 'image_daa302.png' },
            { id: 3, category: 'pastry', categoryLabel: 'Bakery & Pastry', name: 'Cream and Berry Fruit Pastry', price: 34000, badge: 'Fresh Fruit', description: 'Crispy puff pastry with vanilla diplomat cream and fresh raspberries & blueberries.', image: 'image_daa2e6.png' },

            // Soft Cookies
            { id: 4, category: 'cookies', categoryLabel: 'Soft Cookies', name: 'Soft Cookies Original (Classic)', price: 20000, badge: 'Classic', description: 'Thick soft-baked cookies loaded with premium dark chocolate chunks.', image: 'image_da9f41.png' },
            { id: 5, category: 'cookies', categoryLabel: 'Soft Cookies', name: 'Matcha Soft Cookies', price: 24000, badge: 'Uji Matcha', description: 'Cookies infused with authentic Japanese Uji Matcha powder and white chocolate.', image: 'image_da9f41.png' },
            { id: 6, category: 'cookies', categoryLabel: 'Soft Cookies', name: 'S\'mores Cookies', price: 22000, badge: 'Marshmallow', description: 'Classic soft cookies combined with gooey melted marshmallow.', image: 'image_da9f41.png' },
            { id: 7, category: 'cookies', categoryLabel: 'Soft Cookies', name: 'Lotus Cookies', price: 25000, badge: 'Biscoff', description: 'Soft cookies stuffed with signature Lotus Biscoff spread and biscuit.', image: 'image_da9f41.png' },
            { id: 8, category: 'cookies', categoryLabel: 'Soft Cookies', name: 'Monster Cookies', price: 25000, badge: 'Fun Mix', description: 'A delightful combination of several popular dessert ingredients.', image: 'image_da9f41.png' },
            { id: 9, category: 'cookies', categoryLabel: 'Soft Cookies', name: 'Red Velvet Cookies', price: 22000, badge: 'Red Velvet', description: 'Transforming the iconic red velvet dessert into delectable soft cookies.', image: 'image_da9f41.png' },

            // Artisan Cakes
            { id: 10, category: 'cakes', categoryLabel: 'Artisan Cakes', name: 'Chocolate Red Velvet Cake', price: 42000, badge: 'Best Cake', description: 'Moist red velvet cake layered with sweet cream cheese and chocolate touch.', image: 'image_daa364.png' },
            { id: 11, category: 'cakes', categoryLabel: 'Artisan Cakes', name: 'London Cake', price: 45000, badge: 'Chef Special', description: 'Classic London-style butter sponge cake with smooth cream and berries.', image: 'image_daa364.png' },
            { id: 12, category: 'cakes', categoryLabel: 'Artisan Cakes', name: 'Mint and Choco Cake', price: 40000, badge: 'Refreshing', description: 'Moist dark chocolate cake paired with fresh mint cream and chocolate ganache.', image: 'image_daa364.png' },

            // Beverages
            { id: 13, category: 'beverages', categoryLabel: 'Beverages', name: 'Mineral Water', price: 10000, badge: 'Pure', description: 'Fresh mountain mineral water served chilled or room temperature.', image: 'https://images.unsplash.com/photo-1548839140-29a749e1cf4d?auto=format&fit=crop&w=700&q=85' },
            { id: 14, category: 'beverages', categoryLabel: 'Beverages', name: 'Milkshake (Chocolate & Vanilla)', price: 32000, badge: 'Creamy', description: 'Thick milkshake made with premium dairy ice cream and your favorite flavor.', image: 'https://images.unsplash.com/photo-1572490122747-3968b75cc699?auto=format&fit=crop&w=700&q=85' },
            { id: 15, category: 'beverages', categoryLabel: 'Beverages', name: 'Coffee Varieties (Café Latte / Palm Sugar Latte)', price: 26000, badge: 'Arabica', description: 'Signature espresso brewed from selected Arabica beans with fresh milk.', image: 'https://images.unsplash.com/photo-1541167760496-1628856ab772?auto=format&fit=crop&w=700&q=85' },
            { id: 16, category: 'beverages', categoryLabel: 'Beverages', name: 'Chocolate Drink (Hot / Iced)', price: 30000, badge: 'Rich Cocoa', description: 'Rich chocolate drink made from melted dark chocolate and fresh milk.', image: 'https://images.unsplash.com/photo-1542990253-0d0f5be5f0ed?auto=format&fit=crop&w=700&q=85' },
            { id: 17, category: 'beverages', categoryLabel: 'Beverages', name: 'Milk-based Drink (Berry & Matcha Milk)', price: 28000, badge: 'Non-Coffee', description: 'Creamy fresh milk blended with real berry puree or matcha.', image: 'https://images.unsplash.com/photo-1515823064-d6e0c04616a7?auto=format&fit=crop&w=700&q=85' }
        ];

        let cart = [];

        function formatRupiah(angka) {
            return 'Rp ' + angka.toLocaleString('id-ID');
        }

        function renderMenu(category = 'all') {
            const menuGrid = document.getElementById('menu-grid');
            const chapterTitle = document.getElementById('active-chapter-title');

            const titles = {
                all: 'All Bakery, Cookies, Cake & Beverage Items',
                pastry: 'Page I • Bakery & Artisan Pastry',
                cookies: 'Page II • Freshly Baked Soft Cookies',
                cakes: 'Page III • Signature Artisan Cakes',
                beverages: 'Page IV • Beverages & Coffee'
            };
            chapterTitle.textContent = titles[category] || titles.all;

            const filtered = category === 'all' ? menuItems : menuItems.filter(i => i.category === category);

            menuGrid.innerHTML = filtered.map(item => `
                <article class="bg-white rounded-2xl border border-beige-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col group">
                    <div class="relative aspect-[4/3] overflow-hidden bg-beige-200">
                        <img src="${item.image}" alt="${item.name}" class="w-full h-full object-cover group-hover:scale-105 transition duration-500" onerror="this.src='https://placehold.co/600x450/F5EBE0/4A3525?text=Bakeshop+Menu'">
                        <span class="absolute top-3 left-3 bg-white/90 text-choco-800 text-[11px] font-bold px-3 py-1 rounded-full shadow-xs">${item.badge}</span>
                        <span class="absolute bottom-3 right-3 bg-choco-800 text-beige-50 text-xs font-bold px-3 py-1.5 rounded-xl shadow">${formatRupiah(item.price)}</span>
                    </div>
                    <div class="p-5 flex-1 flex flex-col justify-between">
                        <div>
                            <span class="text-[11px] font-semibold uppercase tracking-wider text-choco-600">${item.categoryLabel}</span>
                            <h4 class="font-serif font-bold text-lg text-choco-800 mt-0.5">${item.name}</h4>
                            <p class="text-xs sm:text-sm text-choco-700/90 mt-2">${item.description}</p>
                        </div>
                        <div class="mt-5 pt-3.5 border-t border-beige-100 flex items-center justify-between">
                            <span class="font-serif font-bold text-base text-choco-800">${formatRupiah(item.price)}</span>
                            <button onclick="addToCart(${item.id})" class="inline-flex items-center gap-1.5 bg-beige-100 hover:bg-choco-800 text-choco-800 hover:text-beige-50 border border-beige-300 hover:border-choco-800 px-3.5 py-2 rounded-full text-xs font-bold transition">
                                <i data-lucide="plus" class="w-3.5 h-3.5"></i> Add
                            </button>
                        </div>
                    </div>
                </article>
            `).join('');

            if (window.lucide) lucide.createIcons();
        }

        function filterMenu(category) {
            document.querySelectorAll('.menu-tab').forEach(btn => {
                if (btn.dataset.category === category) {
                    btn.classList.remove('bg-beige-100', 'text-choco-800', 'border', 'border-beige-300');
                    btn.classList.add('bg-choco-800', 'text-beige-50', 'shadow-sm');
                } else {
                    btn.classList.add('bg-beige-100', 'text-choco-800', 'border', 'border-beige-300');
                    btn.classList.remove('bg-choco-800', 'text-beige-50', 'shadow-sm');
                }
            });
            renderMenu(category);
        }

        function addToCart(itemId) {
            const product = menuItems.find(m => m.id === itemId);
            if (!product) return;
            const existing = cart.find(c => c.id === itemId);
            if (existing) existing.qty += 1;
            else cart.push({ ...product, qty: 1 });
            updateCartUI();
            showToast(`"${product.name}" added to cart.`);
        }

        function updateQty(itemId, delta) {
            const index = cart.findIndex(c => c.id === itemId);
            if (index === -1) return;
            cart[index].qty += delta;
            if (cart[index].qty <= 0) cart.splice(index, 1);
            updateCartUI();
        }

        function updateCartUI() {
            const totalQty = cart.reduce((sum, item) => sum + item.qty, 0);
            const totalPrice = cart.reduce((sum, item) => sum + (item.price * item.qty), 0);
            document.getElementById('cart-badge').textContent = totalQty;
            document.getElementById('cart-total-price').textContent = formatRupiah(totalPrice);

            const container = document.getElementById('cart-items-container');
            if (cart.length === 0) {
                container.innerHTML = `
                    <div class="text-center py-12 space-y-3">
                        <div class="w-14 h-14 rounded-full bg-beige-200 text-choco-800 flex items-center justify-center mx-auto">
                            <i data-lucide="shopping-bag" class="w-6 h-6"></i>
                        </div>
                        <p class="font-serif font-bold text-lg text-choco-800">Your Cart is Empty</p>
                        <p class="text-xs text-choco-600 max-w-xs mx-auto">Please choose items from the Digital Menu Book catalog.</p>
                    </div>
                `;
            } else {
                container.innerHTML = cart.map(item => `
                    <div class="bg-white p-3.5 rounded-2xl border border-beige-200 flex items-center gap-3.5 shadow-xs">
                        <img src="${item.image}" alt="${item.name}" class="w-14 h-14 rounded-xl object-cover bg-beige-200 shrink-0">
                        <div class="flex-1 min-w-0">
                            <h4 class="font-serif font-bold text-sm text-choco-800 truncate">${item.name}</h4>
                            <p class="text-xs text-choco-600 font-semibold">${formatRupiah(item.price)}</p>
                            <div class="flex items-center gap-2.5 mt-2">
                                <button onclick="updateQty(${item.id}, -1)" class="w-6 h-6 rounded-full bg-beige-100 hover:bg-beige-200 text-choco-800 flex items-center justify-center font-bold text-xs">-</button>
                                <span class="text-xs font-bold text-choco-800 w-4 text-center">${item.qty}</span>
                                <button onclick="updateQty(${item.id}, 1)" class="w-6 h-6 rounded-full bg-choco-800 text-beige-50 flex items-center justify-center font-bold text-xs">+</button>
                            </div>
                        </div>
                        <div class="text-right">
                            <p class="text-xs font-bold text-choco-800">${formatRupiah(item.price * item.qty)}</p>
                        </div>
                    </div>
                `).join('');
            }
            if (window.lucide) lucide.createIcons();
        }

        function toggleCartDrawer() {
            document.getElementById('cart-drawer').classList.toggle('hidden');
        }

        function toggleMobileMenu() {
            document.getElementById('mobile-nav').classList.toggle('hidden');
        }

        function buildOrderText() {
            const name = document.getElementById('customer-name').value.trim() || '[Customer Name]';
            const address = document.getElementById('customer-address').value.trim() || '[Delivery Address]';
            const totalPrice = cart.reduce((sum, item) => sum + (item.price * item.qty), 0);
            const itemsList = cart.map((item, idx) => `${idx + 1}. ${item.name} (${item.qty}x) - ${formatRupiah(item.price * item.qty)}`).join('\n');
            return `Hello Crème & Cacao Bakeshop,\n\nI would like to place an order:\n${itemsList}\n\nTotal: ${formatRupiah(totalPrice)}\nName: ${name}\nAddress: ${address}\n\nThank you!`;
        }

        function checkoutViaWhatsApp() {
            const text = encodeURIComponent(buildOrderText());
            window.open(`https://wa.me/6281234567890?text=${text}`, '_blank');
        }

        function checkoutViaEmail() {
            const subject = encodeURIComponent('Online Order - Crème & Cacao Bakeshop');
            const body = encodeURIComponent(buildOrderText());
            window.location.href = `mailto:order@cremecacaobakeshop.id?subject=${subject}&body=${body}`;
        }

        function copyAddress() {
            const addr = 'Crème & Cacao Bakeshop - Jl. Melawai Raya No. 28, Kebayoran Baru, South Jakarta';
            const textarea = document.createElement('textarea');
            textarea.value = addr;
            document.body.appendChild(textarea);
            textarea.select();
            document.execCommand('copy');
            document.body.removeChild(textarea);
            showToast('Address copied to clipboard!');
        }

        let toastTimeout;
        function showToast(message) {
            const toast = document.getElementById('toast-notification');
            document.getElementById('toast-message').textContent = message;
            toast.classList.remove('translate-y-24', 'opacity-0');
            clearTimeout(toastTimeout);
            toastTimeout = setTimeout(() => {
                toast.classList.add('translate-y-24', 'opacity-0');
            }, 3000);
        }

        window.addEventListener('DOMContentLoaded', () => {
            renderMenu('all');
            updateCartUI();
            if (window.lucide) lucide.createIcons();
        });
    </script>
</body>
</html>
