<!DOCTYPE html>
<html lang="nl" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>De Schatkamer | Kerst Aanbod & Schaatsactie € 2,50 p.s.</title>
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    
    <!-- Google Fonts: Playfair Display & Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Playfair+Display:ital,wght@0,600;0,700;0,800;1,600&display=swap" rel="stylesheet">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        pine: {
                            800: '#1b4332',
                            900: '#123124',
                            950: '#091c14',
                        },
                        gold: {
                            300: '#f5df9d',
                            400: '#e6c367',
                            500: '#d4af37',
                            600: '#b38b22',
                        },
                        berry: {
                            600: '#a8242b',
                            700: '#8b1e24',
                            800: '#6b1419',
                        },
                        snow: {
                            50: '#fcfaf7',
                            100: '#f6f1e9',
                            200: '#eae1d3',
                        }
                    },
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        serif: ['Playfair Display', 'serif'],
                    }
                }
            }
        }
    </script>

    <style>
        /* Subtiele animaties en kaarteffecten */
        @keyframes gentleFloat {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-6px); }
        }
        .animate-float {
            animation: gentleFloat 4.5s ease-in-out infinite;
        }
        .product-card {
            transition: transform 0.3s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.3s ease;
        }
        .product-card:hover {
            transform: translateY(-6px);
            box-shadow: 0 22px 30px -10px rgba(18, 49, 36, 0.14), 0 8px 12px -6px rgba(18, 49, 36, 0.08);
        }
        /* Sneeuwvlok decoratie in de hero */
        .snow-dot {
            position: absolute;
            background: rgba(255, 255, 255, 0.35);
            border-radius: 9999px;
            pointer-events: none;
        }
    </style>
</head>
<body class="bg-snow-50 text-pine-950 font-sans antialiased selection:bg-gold-500 selection:text-white">

    <!-- 1. Bovenste Actiebalk -->
    <div class="bg-berry-700 text-white py-2.5 px-4 text-center text-xs sm:text-sm font-medium tracking-wide shadow-sm relative z-50">
        <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-center gap-2">
            <span>❄️ <strong>Winter & Kerst Actie:</strong> Klassieke schaatsen (o.a. Viking) nu voor maar <span class="bg-gold-500 text-pine-950 font-extrabold px-2 py-0.5 rounded-md mx-0.5">€ 2,50 per stuk!</span> Op = Op ❄️</span>
            <a href="#schaats-actie" class="inline-flex items-center gap-1 text-gold-300 hover:text-white underline underline-offset-4 font-semibold ml-1 transition">
                Direct bekijken <i data-lucide="arrow-right" class="w-3.5 h-3.5"></i>
            </a>
        </div>
    </div>

    <!-- 2. Navigatiebalk -->
    <header class="sticky top-0 z-40 bg-pine-900/95 backdrop-blur-md text-snow-50 border-b border-gold-500/25 shadow-lg">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-20">
                <!-- Winkellogo -->
                <a href="#home" class="flex items-center gap-3.5 group">
                    <div class="w-11 h-11 rounded-2xl bg-gradient-to-br from-gold-400 to-gold-600 flex items-center justify-center text-pine-950 shadow-md group-hover:scale-105 transition-transform">
                        <i data-lucide="trees" class="w-6 h-6 stroke-[2.2]"></i>
                    </div>
                    <div>
                        <span class="font-serif text-xl sm:text-2xl font-bold text-white tracking-tight block leading-none">De Schatkamer</span>
                        <span class="text-[11px] uppercase tracking-[0.22em] text-gold-400 font-semibold mt-1 block">Kerst & Kringloop</span>
                    </div>
                </a>

                <!-- Desktop Links -->
                <nav class="hidden lg:flex items-center space-x-8 text-sm font-medium">
                    <a href="#home" class="text-snow-100 hover:text-gold-400 transition">Home</a>
                    <a href="#kerst-aanbod" class="text-gold-300 hover:text-white font-semibold inline-flex items-center gap-1.5 transition">
                        <i data-lucide="sparkles" class="w-4 h-4 text-gold-400"></i> Kerst Aanbod
                    </a>
                    <a href="#winkel-impressie" class="text-snow-100 hover:text-gold-400 transition">Winkel Impressie</a>
                    <a href="#over-ons" class="text-snow-100 hover:text-gold-400 transition">Over Ons & Openingstijden</a>
                </nav>

                <!-- Interesselijst / Reserveringsmandje knop & Mobiel Menu -->
                <div class="flex items-center gap-3">
                    <button onclick="toggleDrawer(true)" class="relative inline-flex items-center gap-2.5 bg-gold-500 hover:bg-gold-400 text-pine-950 font-bold px-4 py-2.5 rounded-xl text-sm shadow-md transition cursor-pointer">
                        <i data-lucide="shopping-bag" class="w-4 h-4 stroke-[2.5]"></i>
                        <span class="hidden sm:inline">Interesselijst</span>
                        <span id="cart-badge" class="bg-berry-700 text-white text-xs font-extrabold px-2 py-0.5 rounded-full min-w-[22px] text-center">0</span>
                    </button>

                    <button id="mobile-menu-toggle" class="lg:hidden p-2.5 rounded-xl text-snow-100 hover:bg-pine-800 transition cursor-pointer" aria-label="Menu openen">
                        <i data-lucide="menu" class="w-6 h-6"></i>
                    </button>
                </div>
            </div>
        </div>

        <!-- Mobiel Menu -->
        <div id="mobile-menu" class="hidden lg:hidden bg-pine-950 border-t border-pine-800 px-4 pt-3 pb-5 space-y-1.5">
            <a href="#home" class="mobile-link block px-3.5 py-2.5 rounded-xl text-snow-100 hover:bg-pine-800 font-medium">Home</a>
            <a href="#kerst-aanbod" class="mobile-link block px-3.5 py-2.5 rounded-xl bg-pine-800/80 text-gold-300 font-semibold">Kerst Aanbod</a>
            <a href="#winkel-impressie" class="mobile-link block px-3.5 py-2.5 rounded-xl text-snow-100 hover:bg-pine-800 font-medium">Winkel Impressie</a>
            <a href="#over-ons" class="mobile-link block px-3.5 py-2.5 rounded-xl text-snow-100 hover:bg-pine-800 font-medium">Over Ons & Openingstijden</a>
        </div>
    </header>

    <!-- 3. Sfeervolle Hero-Sectie -->
    <section id="home" class="relative overflow-hidden bg-gradient-to-br from-pine-950 via-pine-900 to-pine-800 text-snow-50">
        <!-- Decoratieve lichtgloed en sneeuwstippen -->
        <div class="absolute -top-24 -left-24 w-96 h-96 bg-gold-500/10 rounded-full blur-3xl pointer-events-none"></div>
        <div class="absolute bottom-0 right-0 w-[30rem] h-[30rem] bg-berry-700/15 rounded-full blur-3xl pointer-events-none"></div>
        <div class="snow-dot w-2 h-2 top-16 left-[12%]"></div>
        <div class="snow-dot w-1.5 h-1.5 top-32 left-[28%]"></div>
        <div class="snow-dot w-2.5 h-2.5 top-20 right-[18%]"></div>
        <div class="snow-dot w-1.5 h-1.5 bottom-24 left-[42%]"></div>
        <div class="snow-dot w-2 h-2 bottom-16 right-[32%]"></div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16 lg:py-24 relative z-10">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
                
                <!-- Linker kolom: Welkomsttekst & Schaatsactie -->
                <div class="lg:col-span-7 space-y-6">
                    <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-pine-800/90 border border-gold-500/40 text-gold-300 text-xs font-semibold uppercase tracking-wider shadow-sm">
                        <i data-lucide="gift" class="w-4 h-4 text-gold-400"></i> Kerstafdeling 2026 Nu Geopend
                    </div>

                    <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-extrabold text-white leading-[1.12]">
                        Sfeervol <span class="text-gold-400 italic">Kerst Aanbod</span> & Winterse Vondsten
                    </h1>

                    <p class="text-snow-200 text-lg sm:text-xl leading-relaxed max-w-2xl">
                        Kom gezellig rondsnuffelen tussen onze uitgebreide tafels vol kerstsfeer! Van verlichte bomen, complete kerstdorpen en gouden decoratie tot een grote voorraad klassieke schaatsen.
                    </p>

                    <!-- Opvallende Highlight-kaart voor Klassieke Schaatsen — € 2,50 per stuk -->
                    <div class="bg-pine-950/85 border-2 border-gold-500 rounded-3xl p-5 sm:p-6 shadow-2xl max-w-2xl relative overflow-hidden">
                        <div class="absolute top-0 right-0 bg-berry-700 text-white text-[11px] font-bold uppercase tracking-widest px-3.5 py-1 rounded-bl-2xl">
                            Topactie
                        </div>
                        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-5">
                            <div class="flex items-start gap-4">
                                <div class="w-14 h-14 rounded-2xl bg-berry-700 text-gold-300 flex items-center justify-center shrink-0 shadow-inner border border-gold-400/30">
                                    <i data-lucide="snowflake" class="w-7 h-7"></i>
                                </div>
                                <div>
                                    <span class="text-xs font-bold uppercase tracking-wider text-gold-400">Klassieke Leren Schaatsen (o.a. Viking)</span>
                                    <h2 class="font-serif text-xl sm:text-2xl font-bold text-white mt-0.5">
                                        Klassieke Schaatsen — € 2,50 per stuk
                                    </h2>
                                    <p class="text-snow-200/85 text-sm mt-1">
                                        Voor op het natuurijs of als nostalgische winterdecoratie bij de voordeur!
                                    </p>
                                </div>
                            </div>
                            <div class="flex sm:flex-col items-center justify-between sm:justify-center gap-3 shrink-0 bg-gold-500 text-pine-950 px-5 py-3 rounded-2xl font-extrabold shadow-lg">
                                <div class="text-center">
                                    <span class="text-[11px] uppercase tracking-wider block leading-none">Nu slechts</span>
                                    <span class="font-serif text-3xl block leading-tight">€ 2,50</span>
                                    <span class="text-xs font-bold block leading-none">per stuk</span>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- CTA Knoppen -->
                    <div class="flex flex-wrap items-center gap-4 pt-2">
                        <a href="#kerst-aanbod" class="inline-flex items-center justify-center gap-2 px-7 py-4 rounded-2xl bg-gold-500 hover:bg-gold-400 text-pine-950 font-bold text-base shadow-lg transition">
                            Bekijk het Kerst Aanbod <i data-lucide="arrow-down" class="w-4 h-4"></i>
                        </a>
                        <button onclick="addSkatesToCart(2)" class="inline-flex items-center justify-center gap-2 px-6 py-4 rounded-2xl bg-berry-700 hover:bg-berry-600 text-white font-semibold text-base border border-gold-400/30 shadow-lg transition cursor-pointer">
                            <i data-lucide="plus-circle" class="w-5 h-5 text-gold-300"></i> Zet 1 paar schaatsen op lijst (€ 5,00)
                        </button>
                    </div>
                </div>

                <!-- Rechter kolom: Visuele Kerst & Winkel Sfeerkaart -->
                <div class="lg:col-span-5">
                    <div class="bg-pine-800/60 backdrop-blur-md border border-gold-500/30 rounded-3xl p-6 sm:p-8 shadow-2xl animate-float relative">
                        <div class="absolute -top-3.5 -right-3.5 bg-gold-500 text-pine-950 font-serif font-extrabold text-sm px-4 py-1.5 rounded-2xl shadow-lg rotate-3">
                            Dagelijks nieuwe items!
                        </div>

                        <div class="bg-gradient-to-b from-pine-950 to-pine-900 rounded-2xl p-6 border border-gold-500/20 text-center space-y-5">
                            <!-- Sfeervolle Kerst SVG -->
                            <div class="mx-auto w-44 h-44 flex items-center justify-center">
                                <svg viewBox="0 0 200 200" class="w-full h-full drop-shadow-lg" fill="none" xmlns="http://www.w3.org/2000/svg">
                                    <path d="M100 12L106.5 29L124.5 29L110 39.5L115.5 56.5L100 46L84.5 56.5L90 39.5L75.5 29L93.5 29L100 12Z" fill="#d4af37"/>
                                    <path d="M100 36L50 92H150L100 36Z" fill="#1b4332" stroke="#d4af37" stroke-width="2"/>
                                    <path d="M100 70L38 132H162L100 70Z" fill="#143627" stroke="#d4af37" stroke-width="2"/>
                                    <path d="M100 104L26 170H174L100 104Z" fill="#0d261b" stroke="#d4af37" stroke-width="2"/>
                                    <rect x="88" y="170" width="24" height="18" rx="4" fill="#7c4d25"/>
                                    <!-- Kerstballen -->
                                    <circle cx="84" cy="80" r="5.5" fill="#8b1e24"/>
                                    <circle cx="116" cy="84" r="5.5" fill="#d4af37"/>
                                    <circle cx="70" cy="120" r="6" fill="#d4af37"/>
                                    <circle cx="101" cy="114" r="5" fill="#fcfaf7"/>
                                    <circle cx="130" cy="122" r="6" fill="#8b1e24"/>
                                    <circle cx="60" cy="154" r="6.5" fill="#8b1e24"/>
                                    <circle cx="96" cy="150" r="6.5" fill="#d4af37"/>
                                    <circle cx="136" cy="156" r="6.5" fill="#fcfaf7"/>
                                </svg>
                            </div>

                            <div>
                                <h3 class="font-serif text-2xl font-bold text-white">Kerst Aanbod in de Winkel</h3>
                                <p class="text-snow-200/80 text-sm mt-1.5 leading-relaxed">
                                    Honderden unieke kerstartikelen overzichtelijk uitgestald op onze thematafels. Betaalbaar, duurzaam en direct mee te nemen.
                                </p>
                            </div>

                            <div class="grid grid-cols-3 gap-2 pt-4 border-t border-gold-500/20 text-center">
                                <div>
                                    <span class="font-serif text-xl font-bold text-gold-400 block">€ 2,50</span>
                                    <span class="text-[11px] uppercase tracking-wider text-snow-200/75">Schaatsen p.s.</span>
                                </div>
                                <div class="border-x border-gold-500/20">
                                    <span class="font-serif text-xl font-bold text-gold-400 block">6 Thema's</span>
                                    <span class="text-[11px] uppercase tracking-wider text-snow-200/75">Volop keus</span>
                                </div>
                                <div>
                                    <span class="font-serif text-xl font-bold text-gold-400 block">Op = Op</span>
                                    <span class="text-[11px] uppercase tracking-wider text-snow-200/75">Unieke stuks</span>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

            </div>
        </div>
    </section>

    <!-- 4 & 5. Kerst Aanbod Sectie met Interactieve Filters & Productkaarten -->
    <section id="kerst-aanbod" class="py-16 sm:py-24 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        
        <!-- Sectie Titel -->
        <div class="text-center max-w-3xl mx-auto mb-10">
            <span class="inline-flex items-center gap-1.5 text-berry-700 font-bold text-xs uppercase tracking-[0.22em] mb-2">
                <i data-lucide="sparkles" class="w-4 h-4"></i> Uitgelicht Assortiment
            </span>
            <h2 class="font-serif text-3xl sm:text-4xl lg:text-5xl font-bold text-pine-900 mb-4">
                Ons Kerst Aanbod
            </h2>
            <p class="text-pine-800/80 text-base sm:text-lg">
                Filter op categorie en bekijk wat er momenteel op onze kerstafdeling staat. Klik op een item om het op je interesselijst te zetten voor een bezoek of reserveringsaanvraag!
            </p>
        </div>

        <!-- Optioneel hulpmiddel voor de winkeleigenaar om zijn 6 foto's live in de cards te laden -->
        <div class="mb-8 flex justify-center">
            <details class="bg-white border border-snow-200 rounded-2xl shadow-xs max-w-2xl w-full overflow-hidden">
                <summary class="px-5 py-3 text-xs sm:text-sm font-semibold text-pine-900 cursor-pointer flex items-center justify-between hover:bg-snow-100/60 transition">
                    <span class="inline-flex items-center gap-2">
                        <i data-lucide="camera" class="w-4 h-4 text-gold-600"></i>
                        Bent u de winkeleigenaar? Klik hier om uw eigen 6 winkel-foto's direct op de kaarten te tonen
                    </span>
                    <i data-lucide="chevron-down" class="w-4 h-4 text-pine-800"></i>
                </summary>
                <div class="p-5 bg-snow-100/70 border-t border-snow-200 grid grid-cols-1 sm:grid-cols-2 gap-3 text-xs">
                    <label class="block bg-white p-2.5 rounded-xl border border-snow-200">
                        <span class="font-bold text-pine-900 block mb-1">1. Foto Schaatsen (€ 2,50)</span>
                        <input type="file" accept="image/*" onchange="previewCustomImage(event, 'img-schaatsen')" class="w-full text-xs text-pine-800">
                    </label>
                    <label class="block bg-white p-2.5 rounded-xl border border-snow-200">
                        <span class="font-bold text-pine-900 block mb-1">2. Foto Kerstdorp & Sneeuwpop</span>
                        <input type="file" accept="image/*" onchange="previewCustomImage(event, 'img-kerstdorp')" class="w-full text-xs text-pine-800">
                    </label>
                    <label class="block bg-white p-2.5 rounded-xl border border-snow-200">
                        <span class="font-bold text-pine-900 block mb-1">3. Foto Kerstbomen & Gouden Decoratie</span>
                        <input type="file" accept="image/*" onchange="previewCustomImage(event, 'img-bomen')" class="w-full text-xs text-pine-800">
                    </label>
                    <label class="block bg-white p-2.5 rounded-xl border border-snow-200">
                        <span class="font-bold text-pine-900 block mb-1">4. Foto Houten Ski's & Pakketten</span>
                        <input type="file" accept="image/*" onchange="previewCustomImage(event, 'img-skis')" class="w-full text-xs text-pine-800">
                    </label>
                    <label class="block bg-white p-2.5 rounded-xl border border-snow-200">
                        <span class="font-bold text-pine-900 block mb-1">5. Foto Vintage Kerstblikken</span>
                        <input type="file" accept="image/*" onchange="previewCustomImage(event, 'img-blikken')" class="w-full text-xs text-pine-800">
                    </label>
                    <label class="block bg-white p-2.5 rounded-xl border border-snow-200">
                        <span class="font-bold text-pine-900 block mb-1">6. Foto Grote Kerstafdeling</span>
                        <input type="file" accept="image/*" onchange="previewCustomImage(event, 'img-afdeling')" class="w-full text-xs text-pine-800">
                    </label>
                </div>
            </details>
        </div>

        <!-- 4. Interactieve Categoriefilters -->
        <div class="flex flex-wrap items-center justify-center gap-2.5 sm:gap-3 mb-12" id="filter-bar">
            <button data-filter="all" class="filter-btn active px-5 py-2.5 rounded-full text-sm font-semibold bg-pine-900 text-white shadow-md transition cursor-pointer">
                Alles tonen
            </button>
            <button data-filter="schaatsen" class="filter-btn px-5 py-2.5 rounded-full text-sm font-bold bg-berry-700 text-white hover:bg-berry-800 shadow-sm transition cursor-pointer inline-flex items-center gap-1.5">
                <i data-lucide="tag" class="w-3.5 h-3.5 text-gold-300"></i> Schaatsen (€ 2,50 p.s.)
            </button>
            <button data-filter="kerstdorp" class="filter-btn px-5 py-2.5 rounded-full text-sm font-semibold bg-white text-pine-900 border border-snow-200 hover:border-gold-500 transition cursor-pointer">
                Kerstdorp & Sneeuwpop
            </button>
            <button data-filter="bomen-goud" class="filter-btn px-5 py-2.5 rounded-full text-sm font-semibold bg-white text-pine-900 border border-snow-200 hover:border-gold-500 transition cursor-pointer">
                Kerstbomen & Gouden Decoratie
            </button>
            <button data-filter="skis-pakketten" class="filter-btn px-5 py-2.5 rounded-full text-sm font-semibold bg-white text-pine-900 border border-snow-200 hover:border-gold-500 transition cursor-pointer">
                Houten Ski's & Cadeaupakketten
            </button>
            <button data-filter="vintage-blikken" class="filter-btn px-5 py-2.5 rounded-full text-sm font-semibold bg-white text-pine-900 border border-snow-200 hover:border-gold-500 transition cursor-pointer">
                Vintage Kerstblikken
            </button>
        </div>

        <!-- 5. Productoverzicht / Kerst Aanbod Kaarten -->
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8" id="products-grid">

            <!-- KAART 1: Klassieke Leren Schaatsen (€ 2,50 per stuk) -->
            <article data-category="schaatsen" class="product-card bg-white rounded-3xl overflow-hidden border-2 border-berry-700 shadow-md flex flex-col justify-between relative">
                <!-- Opvallende Prijsbadges -->
                <div class="absolute top-4 left-4 z-10 bg-berry-700 text-white text-xs font-extrabold uppercase tracking-wider px-3.5 py-1.5 rounded-full shadow-lg flex items-center gap-1.5">
                    <i data-lucide="flame" class="w-3.5 h-3.5 text-gold-300"></i> Topactie
                </div>
                <div class="absolute top-4 right-4 z-10 bg-gold-500 text-pine-950 font-serif font-extrabold px-4 py-1.5 rounded-2xl text-base shadow-lg border border-white/40">
                    € 2,50 <span class="font-sans text-xs font-bold">per stuk</span>
                </div>

                <div>
                    <!-- Visuele weergave (vervangbaar door eigen foto) -->
                    <div id="img-schaatsen" class="h-60 bg-gradient-to-br from-stone-800 via-stone-700 to-pine-950 relative flex items-center justify-center p-6 overflow-hidden">
                        <div class="absolute inset-0 opacity-15 bg-[radial-gradient(#d4af37_1px,transparent_1px)] [background-size:16px_16px]"></div>
                        <svg class="w-48 h-44 drop-shadow-xl" viewBox="0 0 220 180" fill="none" xmlns="http://www.w3.org/2000/svg">
                            <!-- IJzer -->
                            <path d="M22 144H196C207 144 214 136 214 126" stroke="#F1F5F9" stroke-width="6" stroke-linecap="round"/>
                            <path d="M55 123V144M156 123V144" stroke="#CBD5E1" stroke-width="8" stroke-linecap="round"/>
                            <!-- Leren Schoen -->
                            <path d="M44 54C44 54 68 62 85 52L96 92C126 94 176 100 186 114C191 121 181 125 166 125H44C37 125 34 117 37 104L44 54Z" fill="#1C1917" stroke="#57534E" stroke-width="2"/>
                            <path d="M37 122H183" stroke="#92400E" stroke-width="5" stroke-linecap="round"/>
                            <!-- Veters -->
                            <path d="M88 64L104 68M92 75L110 79M96 86L116 90M108 94L126 98" stroke="#FCFAF7" stroke-width="3.2" stroke-linecap="round"/>
                            <text x="48" y="109" fill="#d4af37" font-family="sans-serif" font-weight="bold" font-size="11" letter-spacing="1.2">VIKING</text>
                        </svg>
                    </div>

                    <div class="p-6">
                        <div class="flex items-center justify-between text-xs font-bold text-berry-700 uppercase tracking-wider mb-1.5">
                            <span>Wintersport & Kerstdecoratie</span>
                            <span>Diverse maten</span>
                        </div>
                        <h3 class="font-serif text-2xl font-bold text-pine-900 mb-2">
                            Klassieke Leren Schaatsen
                        </h3>
                        <p class="text-pine-800/80 text-sm leading-relaxed mb-4">
                            Grote partij authentieke leren noren en kunstschaatsen (o.a. Viking, Arrow & Zandstra). Geweldig om straks het ijs mee op te gaan of als winterse blikvanger aan een lint bij de voordeur.
                        </p>

                        <!-- Aantal kiezer direct op de kaart -->
                        <div class="bg-snow-100 rounded-2xl p-3.5 border border-snow-200 flex items-center justify-between">
                            <div>
                                <span class="text-xs font-semibold text-pine-900 block">Aantal stuks kiezen:</span>
                                <span class="text-xs text-berry-700 font-bold">€ 2,50 per stuk</span>
                            </div>
                            <div class="flex items-center gap-2">
                                <button type="button" onclick="adjustCardSkateQty(-1)" class="w-8 h-8 rounded-xl bg-white border border-snow-200 font-bold text-pine-900 hover:bg-snow-200 transition cursor-pointer">-</button>
                                <span id="card-skate-qty" class="w-7 text-center font-extrabold text-pine-950">2</span>
                                <button type="button" onclick="adjustCardSkateQty(1)" class="w-8 h-8 rounded-xl bg-pine-900 text-white font-bold hover:bg-pine-800 transition cursor-pointer">+</button>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="px-6 pb-6">
                    <button onclick="addSelectedCardSkates()" class="w-full py-3.5 px-4 rounded-2xl bg-berry-700 hover:bg-berry-800 text-white font-bold text-sm shadow-md transition flex items-center justify-center gap-2 cursor-pointer">
                        <i data-lucide="shopping-bag" class="w-4 h-4 text-gold-300"></i>
                        <span>Toevoegen aan interesselijst (<span id="card-skate-subtotal">€ 5,00</span>)</span>
                    </button>
                </div>
            </article>

            <!-- KAART 2: Uitgebreid Kerstdorp & Grote Sneeuwpop -->
            <article data-category="kerstdorp" class="product-card bg-white rounded-3xl overflow-hidden border border-snow-200 shadow-sm flex flex-col justify-between relative">
                <div class="absolute top-4 left-4 z-10 bg-pine-900/90 text-gold-300 text-xs font-semibold px-3.5 py-1.5 rounded-full shadow">
                    50+ Huisjes & Figuren
                </div>

                <div>
                    <div id="img-kerstdorp" class="h-60 bg-gradient-to-b from-sky-900 via-slate-800 to-slate-100 relative flex items-center justify-center p-6 overflow-hidden">
                        <svg class="w-52 h-44" viewBox="0 0 220 180" fill="none" xmlns="http://www.w3.org/2000/svg">
                            <!-- Sneeuwlandschap -->
                            <path d="M0 142Q110 116 220 142V180H0V142Z" fill="#FCFAF7"/>
                            <!-- Kersthuisje links -->
                            <rect x="28" y="96" width="44" height="42" rx="3" fill="#8b1e24"/>
                            <path d="M23 98L50 72L77 98H23Z" fill="#FCFAF7" stroke="#1E293B" stroke-width="2"/>
                            <rect x="38" y="108" width="9" height="9" fill="#FDE047"/>
                            <rect x="54" y="108" width="9" height="9" fill="#FDE047"/>
                            <!-- Reuzenrad midden -->
                            <circle cx="110" cy="84" r="28" stroke="#d4af37" stroke-width="3"/>
                            <circle cx="110" cy="84" r="18" stroke="#FCFAF7" stroke-width="1.5" stroke-dasharray="4 4"/>
                            <path d="M96 136L110 84L124 136" stroke="#94A3B8" stroke-width="3"/>
                            <!-- Grote Sneeuwpop rechts met zwarte hoed en sjaal -->
                            <circle cx="172" cy="122" r="18" fill="#FFFFFF" stroke="#CBD5E1" stroke-width="2"/>
                            <circle cx="172" cy="94" r="14" fill="#FFFFFF" stroke="#CBD5E1" stroke-width="2"/>
                            <circle cx="172" cy="72" r="10" fill="#FFFFFF" stroke="#CBD5E1" stroke-width="2"/>
                            <!-- Zwarte Sjaal -->
                            <rect x="160" y="81" width="24" height="6" rx="2" fill="#1E293B"/>
                            <path d="M174 85L180 104H172L168 85H174Z" fill="#1E293B"/>
                            <!-- Zwarte Hoed -->
                            <rect x="158" y="59" width="28" height="4" fill="#0F172A"/>
                            <rect x="163" y="46" width="18" height="13" fill="#0F172A"/>
                            <!-- Wortelneus -->
                            <path d="M172 72L184 74L172 76V72Z" fill="#F97316"/>
                        </svg>
                    </div>

                    <div class="p-6">
                        <div class="text-xs font-bold text-gold-600 uppercase tracking-wider mb-1.5">
                            Kerstdorp & Sneeuwpop
                        </div>
                        <h3 class="font-serif text-2xl font-bold text-pine-900 mb-2">
                            Uitgebreid Kerstdorp & Sneeuwpop
                        </h3>
                        <p class="text-pine-800/80 text-sm leading-relaxed mb-4">
                            Tientallen miniatuur kersthuisjes op een besneeuwd landschap, compleet met verlicht reuzenrad, carrousel, marktkraampjes, besneeuwde dennenboompjes en onze grote sneeuwpop met zwarte hoed & sjaal.
                        </p>
                        <div class="bg-snow-100 rounded-xl p-3 border border-snow-200 flex items-center justify-between text-xs">
                            <span class="font-medium text-pine-900">Verkrijgbaar:</span>
                            <span class="font-bold text-pine-900">Losse huisjes & accessoires</span>
                        </div>
                    </div>
                </div>

                <div class="px-6 pb-6">
                    <button onclick="addGenericItem('Kerstdorp Huisjes / Reuzenrad / Sneeuwpop', 'Kerstdorp & Sneeuwpop')" class="w-full py-3.5 px-4 rounded-2xl bg-pine-900 hover:bg-pine-800 text-white font-semibold text-sm shadow transition flex items-center justify-center gap-2 cursor-pointer">
                        <i data-lucide="plus" class="w-4 h-4 text-gold-400"></i> Zet op interesselijst
                    </button>
                </div>
            </article>

            <!-- KAART 3: Verlichte Kerstbomen & Gouden Decoratie -->
            <article data-category="bomen-goud" class="product-card bg-white rounded-3xl overflow-hidden border border-snow-200 shadow-sm flex flex-col justify-between relative">
                <div class="absolute top-4 left-4 z-10 bg-gold-500 text-pine-950 text-xs font-bold px-3.5 py-1.5 rounded-full shadow">
                    Goud & Verlichting
                </div>

                <div>
                    <div id="img-bomen" class="h-60 bg-gradient-to-br from-amber-900 via-pine-950 to-slate-900 relative flex items-center justify-center p-6 overflow-hidden">
                        <svg class="w-48 h-44" viewBox="0 0 200 180" fill="none" xmlns="http://www.w3.org/2000/svg">
                            <!-- Zwarte kerstboom met blauwe lichtjes & gouden ballen -->
                            <path d="M72 26L34 86H110L72 26Z" fill="#0F172A" stroke="#334155" stroke-width="1.5"/>
                            <path d="M72 64L24 134H120L72 64Z" fill="#090D16" stroke="#334155" stroke-width="1.5"/>
                            <rect x="65" y="134" width="14" height="16" fill="#451A03"/>
                            <!-- Blauwe lichtjes -->
                            <circle cx="64" cy="54" r="3" fill="#38BDF8"/>
                            <circle cx="82" cy="68" r="3" fill="#38BDF8"/>
                            <circle cx="52" cy="96" r="3" fill="#38BDF8"/>
                            <circle cx="92" cy="108" r="3" fill="#38BDF8"/>
                            <!-- Gouden kerstballen -->
                            <circle cx="74" cy="44" r="5" fill="#d4af37"/>
                            <circle cx="58" cy="76" r="6" fill="#d4af37"/>
                            <circle cx="86" cy="92" r="6" fill="#d4af37"/>
                            <circle cx="68" cy="118" r="6.5" fill="#d4af37"/>
                            <!-- Gouden Ornament & Rendier rechts -->
                            <circle cx="150" cy="122" r="24" fill="url(#goldOrb)" stroke="#f5df9d" stroke-width="1.5"/>
                            <path d="M150 48L156 66L175 66L160 77L165 95L150 84L135 95L140 77L125 66L144 66L150 48Z" fill="#d4af37"/>
                            <defs>
                                <radialGradient id="goldOrb" cx="0.35" cy="0.35" r="0.65">
                                    <stop offset="0%" stop-color="#FEF3C7"/>
                                    <stop offset="55%" stop-color="#d4af37"/>
                                    <stop offset="100%" stop-color="#78350F"/>
                                </radialGradient>
                            </defs>
                        </svg>
                    </div>

                    <div class="p-6">
                        <div class="text-xs font-bold text-gold-600 uppercase tracking-wider mb-1.5">
                            Kerstbomen & Gouden Decoratie
                        </div>
                        <h3 class="font-serif text-2xl font-bold text-pine-900 mb-2">
                            Verlichte Bomen & Gouden Decoratie
                        </h3>
                        <p class="text-pine-800/80 text-sm leading-relaxed mb-4">
                            Opvallende zwarte kunstkerstboom met blauwe lichtjes en gouden ballen, een witte winterboom met blauwe ballen, plus een tafel vol gouden engelenbeelden, gevlochten rendieren en kerstballen.
                        </p>
                        <div class="bg-snow-100 rounded-xl p-3 border border-snow-200 flex items-center justify-between text-xs">
                            <span class="font-medium text-pine-900">Stijl:</span>
                            <span class="font-bold text-pine-900">Chique Goud, Wit & Blauw</span>
                        </div>
                    </div>
                </div>

                <div class="px-6 pb-6">
                    <button onclick="addGenericItem('Verlichte Kerstboom / Gouden Kerstdecoratie', 'Kerstbomen & Gouden Decoratie')" class="w-full py-3.5 px-4 rounded-2xl bg-pine-900 hover:bg-pine-800 text-white font-semibold text-sm shadow transition flex items-center justify-center gap-2 cursor-pointer">
                        <i data-lucide="plus" class="w-4 h-4 text-gold-400"></i> Zet op interesselijst
                    </button>
                </div>
            </article>

            <!-- KAART 4: Decoratieve Houten Ski's & Kerstpakketten -->
            <article data-category="skis-pakketten" class="product-card bg-white rounded-3xl overflow-hidden border border-snow-200 shadow-sm flex flex-col justify-between relative">
                <div class="absolute top-4 left-4 z-10 bg-pine-900/90 text-white text-xs font-semibold px-3.5 py-1.5 rounded-full shadow">
                    Unieke Handgemaakte Stuks
                </div>

                <div>
                    <div id="img-skis" class="h-60 bg-gradient-to-br from-teal-900 via-pine-900 to-pine-950 relative flex items-center justify-center p-6 overflow-hidden">
                        <svg class="w-48 h-44" viewBox="0 0 200 180" fill="none" xmlns="http://www.w3.org/2000/svg">
                            <!-- Gekruiste Houten Ski's -->
                            <g transform="rotate(-18 100 90)">
                                <rect x="90" y="14" width="18" height="156" rx="8" fill="#C69C6D" stroke="#78350F" stroke-width="2"/>
                            </g>
                            <g transform="rotate(18 100 90)">
                                <rect x="92" y="14" width="18" height="156" rx="8" fill="#D7B182" stroke="#78350F" stroke-width="2"/>
                            </g>
                            <!-- Kerstkrans in het midden -->
                            <circle cx="100" cy="80" r="26" stroke="#1b4332" stroke-width="12"/>
                            <circle cx="100" cy="80" r="26" stroke="#2d6a4f" stroke-width="5" stroke-dasharray="6 4"/>
                            <!-- Strik -->
                            <path d="M87 60L100 71L113 60L109 77L100 71L91 77L87 60Z" fill="#d4af37"/>
                            <!-- Bordje Merry Christmas / XMAS -->
                            <rect x="66" y="110" width="68" height="20" rx="8" fill="#1C1917" stroke="#d4af37" stroke-width="1.5"/>
                            <text x="100" y="123" text-anchor="middle" fill="#FCFAF7" font-family="serif" font-size="8.5">Merry Christmas</text>
                        </svg>
                    </div>

                    <div class="p-6">
                        <div class="text-xs font-bold text-gold-600 uppercase tracking-wider mb-1.5">
                            Houten Ski's & Cadeaupakketten
                        </div>
                        <h3 class="font-serif text-2xl font-bold text-pine-900 mb-2">
                            Decoratieve Houten Ski's & Kerstpakketten
                        </h3>
                        <p class="text-pine-800/80 text-sm leading-relaxed mb-4">
                            Sfeervolle gekruiste houten ski's gedecoreerd met dennengroen, strikken, belletjes en 'Merry Christmas' & 'XMAS' borden. Ook hebben we mooi verpakte kerststukjes en cadeaumanden in folie.
                        </p>
                        <div class="bg-snow-100 rounded-xl p-3 border border-snow-200 flex items-center justify-between text-xs">
                            <span class="font-medium text-pine-900">Ideaal voor:</span>
                            <span class="font-bold text-pine-900">Voordeur, hal of cadeau</span>
                        </div>
                    </div>
                </div>

                <div class="px-6 pb-6">
                    <button onclick="addGenericItem('Decoratieve Houten Ski\'s / Cadeaupakket', 'Houten Ski\'s & Cadeaupakketten')" class="w-full py-3.5 px-4 rounded-2xl bg-pine-900 hover:bg-pine-800 text-white font-semibold text-sm shadow transition flex items-center justify-center gap-2 cursor-pointer">
                        <i data-lucide="plus" class="w-4 h-4 text-gold-400"></i> Zet op interesselijst
                    </button>
                </div>
            </article>

            <!-- KAART 5: Vintage Kerstblikken & Houten Boompjes -->
            <article data-category="vintage-blikken" class="product-card bg-white rounded-3xl overflow-hidden border border-snow-200 shadow-sm flex flex-col justify-between relative">
                <div class="absolute top-4 left-4 z-10 bg-berry-700 text-white text-xs font-semibold px-3.5 py-1.5 rounded-full shadow">
                    Nostalgie & Brocante
                </div>

                <div>
                    <div id="img-blikken" class="h-60 bg-gradient-to-br from-amber-800 via-stone-800 to-pine-950 relative flex items-center justify-center p-6 overflow-hidden">
                        <svg class="w-48 h-44" viewBox="0 0 200 180" fill="none" xmlns="http://www.w3.org/2000/svg">
                            <!-- Rond Vintage Kerstblik -->
                            <circle cx="76" cy="96" r="46" fill="#FCFAF7" stroke="#8b1e24" stroke-width="6"/>
                            <circle cx="76" cy="96" r="38" fill="#E0F2FE"/>
                            <!-- Winterlandschapje & Kerstman op het blik -->
                            <path d="M42 112Q76 100 110 112A38 38 0 0 1 42 112Z" fill="#FFFFFF"/>
                            <path d="M62 106L71 80L80 106H62Z" fill="#123124"/>
                            <circle cx="92" cy="96" r="6.5" fill="#8b1e24"/>
                            <!-- Rustiek Houten Kerstboompje -->
                            <path d="M150 44L126 82H138L120 112H134L116 140H184L166 112H180L162 82H174L150 44Z" fill="#8C6239" stroke="#D7B182" stroke-width="2"/>
                        </svg>
                    </div>

                    <div class="p-6">
                        <div class="text-xs font-bold text-gold-600 uppercase tracking-wider mb-1.5">
                            Vintage Kerstblikken
                        </div>
                        <h3 class="font-serif text-2xl font-bold text-pine-900 mb-2">
                            Vintage Kerstblikken & Houten Boompjes
                        </h3>
                        <p class="text-pine-800/80 text-sm leading-relaxed mb-4">
                            Nostalgische ronde koekblikken met sfeervolle winter- en kerstmantaferelen, een vrolijk kerstlaars-blik en warme rustiek houten kerstboompjes voor op de kast of vensterbank.
                        </p>
                        <div class="bg-snow-100 rounded-xl p-3 border border-snow-200 flex items-center justify-between text-xs">
                            <span class="font-medium text-pine-900">Collectie:</span>
                            <span class="font-bold text-pine-900">Diverse maten & prints</span>
                        </div>
                    </div>
                </div>

                <div class="px-6 pb-6">
                    <button onclick="addGenericItem('Vintage Kerstblik / Houten Kerstboompjes', 'Vintage Kerstblikken')" class="w-full py-3.5 px-4 rounded-2xl bg-pine-900 hover:bg-pine-800 text-white font-semibold text-sm shadow transition flex items-center justify-center gap-2 cursor-pointer">
                        <i data-lucide="plus" class="w-4 h-4 text-gold-400"></i> Zet op interesselijst
                    </button>
                </div>
            </article>

            <!-- KAART 6: Grote Kerstafdeling & Overige Kerstspullen -->
            <article data-category="bomen-goud skis-pakketten" class="product-card bg-white rounded-3xl overflow-hidden border border-snow-200 shadow-sm flex flex-col justify-between relative">
                <div class="absolute top-4 left-4 z-10 bg-pine-900/90 text-gold-300 text-xs font-semibold px-3.5 py-1.5 rounded-full shadow">
                    Volle Thematafels
                </div>

                <div>
                    <div id="img-afdeling" class="h-60 bg-gradient-to-br from-pine-800 via-pine-900 to-stone-900 relative flex items-center justify-center p-6 overflow-hidden">
                        <svg class="w-48 h-44" viewBox="0 0 200 180" fill="none" xmlns="http://www.w3.org/2000/svg">
                            <!-- Presentatietafel -->
                            <rect x="18" y="128" width="164" height="12" rx="4" fill="#FCFAF7"/>
                            <rect x="34" y="140" width="10" height="28" fill="#8C6239"/>
                            <rect x="156" y="140" width="10" height="28" fill="#8C6239"/>
                            <!-- Kerstmok -->
                            <rect x="40" y="96" width="28" height="32" rx="4" fill="#8b1e24"/>
                            <path d="M68 103H74C77 103 80 106 80 110V114C80 118 77 121 74 121H68" stroke="#FCFAF7" stroke-width="3"/>
                            <!-- Decoratie kegelboom -->
                            <path d="M104 50L83 128H125L104 50Z" fill="#d4af37"/>
                            <!-- Windlicht & Kaars -->
                            <rect x="142" y="84" width="12" height="34" rx="2" fill="#FCFAF7"/>
                            <path d="M148 68C152 74 152 80 148 82C144 80 144 74 148 68Z" fill="#F59E0B"/>
                            <rect x="136" y="118" width="24" height="10" rx="2" fill="#d4af37"/>
                        </svg>
                    </div>

                    <div class="p-6">
                        <div class="text-xs font-bold text-gold-600 uppercase tracking-wider mb-1.5">
                            Complete Kerstafdeling
                        </div>
                        <h3 class="font-serif text-2xl font-bold text-pine-900 mb-2">
                            Grote Kerstafdeling & Overige Kerstspullen
                        </h3>
                        <p class="text-pine-800/80 text-sm leading-relaxed mb-4">
                            Lange tafels boordevol kerstmokken, kransen, kaarsenhouders, notenkrakers, tafelboompjes en feestelijk servies. Ideaal om rustig rond te kijken en je eigen kerststijl samen te stellen.
                        </p>
                        <div class="bg-snow-100 rounded-xl p-3 border border-snow-200 flex items-center justify-between text-xs">
                            <span class="font-medium text-pine-900">Prijzen:</span>
                            <span class="font-bold text-pine-900">Vriendelijke kringloopprijzen</span>
                        </div>
                    </div>
                </div>

                <div class="px-6 pb-6">
                    <button onclick="addGenericItem('Overige Kerstversiering / Kerstmokken / Kransen', 'Grote Kerstafdeling')" class="w-full py-3.5 px-4 rounded-2xl bg-pine-900 hover:bg-pine-800 text-white font-semibold text-sm shadow transition flex items-center justify-center gap-2 cursor-pointer">
                        <i data-lucide="plus" class="w-4 h-4 text-gold-400"></i> Zet op interesselijst
                    </button>
                </div>
            </article>

        </div>
    </section>

    <!-- 6. Speciale Actie-Banner halverwege de pagina voor Schaatsen à € 2,50 p.s. -->
    <section id="schaats-actie" class="py-14 bg-pine-900 text-snow-50 border-y border-gold-500/30">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="bg-gradient-to-r from-berry-800 via-berry-700 to-berry-800 rounded-3xl p-8 sm:p-10 lg:p-12 shadow-2xl border-2 border-gold-400/50">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
                    
                    <!-- Tekst & Uitleg -->
                    <div class="lg:col-span-7 space-y-4">
                        <div class="inline-flex items-center gap-2 bg-gold-500 text-pine-950 text-xs font-extrabold uppercase tracking-wider px-3.5 py-1.5 rounded-full shadow">
                            <i data-lucide="snowflake" class="w-4 h-4"></i> Speciale Winteractie • Op = Op
                        </div>
                        <h2 class="font-serif text-3xl sm:text-4xl font-extrabold text-white leading-tight">
                            Klassieke Schaatsen voor slechts € 2,50 per stuk!
                        </h2>
                        <p class="text-snow-100 text-base sm:text-lg leading-relaxed">
                            Zowel voor op het natuurijs als prachtig als winterse kerstdecoratie aan de muur of bij de voordeur! Zoek zelf jouw favoriete paar uit onze grote voorraad leren noren en kunstschaatsen.
                        </p>
                        <div class="flex flex-wrap gap-4 text-xs sm:text-sm text-gold-300 font-medium pt-1">
                            <span class="inline-flex items-center gap-1.5"><i data-lucide="check-circle-2" class="w-4 h-4"></i> O.a. Viking, Zandstra & Arrow</span>
                            <span class="inline-flex items-center gap-1.5"><i data-lucide="check-circle-2" class="w-4 h-4"></i> Vaste prijs € 2,50 per stuk (€ 5,00 per paar)</span>
                        </div>
                    </div>

                    <!-- Snelle Calculator / Aantal-kiezer -->
                    <div class="lg:col-span-5">
                        <div class="bg-pine-950/90 backdrop-blur-md rounded-3xl p-6 border border-gold-400/40 shadow-xl space-y-5">
                            <div class="flex items-center justify-between border-b border-pine-800 pb-4">
                                <div>
                                    <span class="text-xs uppercase tracking-wider text-gold-400 font-bold block">Snelle Keuzehulp</span>
                                    <span class="font-serif text-xl font-bold text-white">Kies gewenst aantal</span>
                                </div>
                                <div class="text-right">
                                    <span class="text-xs text-snow-200 block">Prijs per stuk</span>
                                    <span class="font-serif text-2xl font-extrabold text-gold-400">€ 2,50</span>
                                </div>
                            </div>

                            <!-- Aantal knoppen -->
                            <div class="flex items-center justify-between bg-pine-900 p-3.5 rounded-2xl border border-pine-800">
                                <span class="text-sm font-medium text-snow-100">Aantal schaatsen:</span>
                                <div class="flex items-center gap-3">
                                    <button type="button" onclick="adjustBannerQty(-1)" class="w-10 h-10 rounded-xl bg-pine-800 hover:bg-pine-700 text-white font-bold text-lg transition cursor-pointer">-</button>
                                    <span id="banner-qty" class="w-8 text-center font-extrabold text-xl text-white">2</span>
                                    <button type="button" onclick="adjustBannerQty(1)" class="w-10 h-10 rounded-xl bg-gold-500 hover:bg-gold-400 text-pine-950 font-bold text-lg transition cursor-pointer">+</button>
                                </div>
                            </div>

                            <!-- Berekend totaal -->
                            <div class="flex items-center justify-between px-2">
                                <span class="text-sm text-snow-200">Totaalbedrag (<span id="banner-pairs-hint">1 paar</span>):</span>
                                <span id="banner-total" class="font-serif text-3xl font-extrabold text-gold-400">€ 5,00</span>
                            </div>

                            <button onclick="addBannerSkatesToCart()" class="w-full py-4 px-5 rounded-2xl bg-gold-500 hover:bg-gold-400 text-pine-950 font-extrabold text-base shadow-lg transition flex items-center justify-center gap-2 cursor-pointer">
                                <i data-lucide="shopping-bag" class="w-5 h-5"></i> Zet op mijn interesselijst
                            </button>
                        </div>
                    </div>

                </div>
            </div>
        </div>
    </section>

    <!-- 7. Winkel Impressie & Sfeer-sectie -->
    <section id="winkel-impressie" class="py-16 sm:py-24 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
                <span class="inline-flex items-center gap-1.5 text-berry-700 font-bold text-xs uppercase tracking-[0.22em]">
                    <i data-lucide="store" class="w-4 h-4"></i> Winkel Impressie
                </span>
                <h2 class="font-serif text-3xl sm:text-4xl font-bold text-pine-900 leading-tight">
                    Een ruime, gezellige winkelhal vol kerstschatten
                </h2>
                <p class="text-pine-800/80 text-base sm:text-lg leading-relaxed">
                    In onze grote winkelruimte hebben we een complete kerstwereld opgebouwd. Lange tafels vol kerstversiering, houten schappen met nostalgische kerstblikken, een etage-opstelling met tientallen verlichte kersthuisjes en natuurlijk onze grote bak vol klassieke schaatsen.
                </p>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-2">
                    <div class="bg-white p-5 rounded-2xl border border-snow-200 shadow-xs flex items-start gap-3.5">
                        <div class="w-10 h-10 rounded-xl bg-pine-900 text-gold-400 flex items-center justify-center shrink-0">
                            <i data-lucide="heart-handshake" class="w-5 h-5"></i>
                        </div>
                        <div>
                            <h3 class="font-serif font-bold text-lg text-pine-900">Betaalbaar & Duurzaam</h3>
                            <p class="text-xs text-pine-800/75 mt-1 leading-relaxed">Geef mooie kerstspullen en schaatsen een tweede leven voor kleine kringloopprijsjes.</p>
                        </div>
                    </div>

                    <div class="bg-white p-5 rounded-2xl border border-snow-200 shadow-xs flex items-start gap-3.5">
                        <div class="w-10 h-10 rounded-xl bg-pine-900 text-gold-400 flex items-center justify-center shrink-0">
                            <i data-lucide="sparkles" class="w-5 h-5"></i>
                        </div>
                        <div>
                            <h3 class="font-serif font-bold text-lg text-pine-900">Elke Week Nieuw Aanbod</h3>
                            <p class="text-xs text-pine-800/75 mt-1 leading-relaxed">We vullen onze kersttafels continu aan met verse binnenkomers.</p>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Overzichtskaart van de winkelafdelingen -->
            <div class="lg:col-span-6">
                <div class="bg-white rounded-3xl p-6 sm:p-8 border border-snow-200 shadow-xl space-y-5">
                    <div class="flex items-center justify-between border-b border-snow-200 pb-4">
                        <h3 class="font-serif text-2xl font-bold text-pine-900">Actueel in de winkel</h3>
                        <span class="text-xs font-bold uppercase tracking-wider bg-pine-900 text-gold-300 px-3 py-1 rounded-full">Kerst 2026</span>
                    </div>

                    <ul class="space-y-3 text-sm">
                        <li class="flex items-center justify-between p-3.5 rounded-2xl bg-berry-700/10 border border-berry-700/25">
                            <span class="font-bold text-pine-950 flex items-center gap-2.5">
                                <i data-lucide="snowflake" class="w-4 h-4 text-berry-700 shrink-0"></i>
                                Klassieke leren schaatsen (o.a. Viking)
                            </span>
                            <span class="bg-berry-700 text-white font-extrabold text-xs px-3 py-1 rounded-lg shrink-0">€ 2,50 p.s.</span>
                        </li>
                        <li class="flex items-center justify-between p-3.5 rounded-2xl bg-snow-100">
                            <span class="font-medium text-pine-900 flex items-center gap-2.5">
                                <i data-lucide="home" class="w-4 h-4 text-pine-800 shrink-0"></i>
                                Kerstdorp huisjes, reuzenrad & grote sneeuwpop
                            </span>
                            <span class="text-xs font-semibold text-pine-800/70">Op voorraad</span>
                        </li>
                        <li class="flex items-center justify-between p-3.5 rounded-2xl bg-snow-100">
                            <span class="font-medium text-pine-900 flex items-center gap-2.5">
                                <i data-lucide="trees" class="w-4 h-4 text-pine-800 shrink-0"></i>
                                Zwarte & witte kunstkerstbomen met verlichting
                            </span>
                            <span class="text-xs font-semibold text-pine-800/70">Op voorraad</span>
                        </li>
                        <li class="flex items-center justify-between p-3.5 rounded-2xl bg-snow-100">
                            <span class="font-medium text-pine-900 flex items-center gap-2.5">
                                <i data-lucide="gift" class="w-4 h-4 text-pine-800 shrink-0"></i>
                                Gekruiste houten decoratieski's & cadeaupakketten
                            </span>
                            <span class="text-xs font-semibold text-pine-800/70">Unieke stuks</span>
                        </li>
                        <li class="flex items-center justify-between p-3.5 rounded-2xl bg-snow-100">
                            <span class="font-medium text-pine-900 flex items-center gap-2.5">
                                <i data-lucide="star" class="w-4 h-4 text-pine-800 shrink-0"></i>
                                Vintage koekblikken, houten boompjes & gouden engelen
                            </span>
                            <span class="text-xs font-semibold text-pine-800/70">Op voorraad</span>
                        </li>
                    </ul>
                </div>
            </div>

        </div>
    </section>

    <!-- 8. Over Ons, Openingstijden & Contact / Route Sectie -->
    <footer id="over-ons" class="bg-pine-950 text-snow-100 pt-16 pb-12 border-t border-gold-500/30">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-10 pb-12 border-b border-pine-800">
                
                <!-- Over Ons -->
                <div class="space-y-4">
                    <div class="flex items-center gap-3">
                        <div class="w-10 h-10 rounded-xl bg-gold-500 flex items-center justify-center text-pine-950">
                            <i data-lucide="trees" class="w-5 h-5 stroke-[2.2]"></i>
                        </div>
                        <div>
                            <span class="font-serif text-xl font-bold text-white block leading-none">De Schatkamer</span>
                            <span class="text-[10px] uppercase tracking-[0.2em] text-gold-400 font-semibold">Kerst & Kringloop</span>
                        </div>
                    </div>
                    <p class="text-snow-200/80 text-sm leading-relaxed">
                        Welkom bij onze kringloopwinkel! In onze overzichtelijke en gezellige winkelhal vind je een uitgebreid Kerst Aanbod, woonaccessoires, vintage pareltjes en natuurlijk onze schaatsactie voor € 2,50 per stuk.
                    </p>
                    <div class="pt-1">
                        <button onclick="toggleDrawer(true)" class="inline-flex items-center gap-2 bg-gold-500 hover:bg-gold-400 text-pine-950 font-bold text-xs px-4 py-2.5 rounded-xl transition cursor-pointer">
                            <i data-lucide="clipboard-check" class="w-4 h-4"></i> Open Interesselijst / Reserveren
                        </button>
                    </div>
                </div>

                <!-- Openingstijden -->
                <div class="space-y-4">
                    <h4 class="font-serif text-xl font-bold text-white flex items-center gap-2">
                        <i data-lucide="clock" class="w-5 h-5 text-gold-400"></i> Openingstijden
                    </h4>
                    <ul class="space-y-2.5 text-sm text-snow-200/90">
                        <li class="flex justify-between border-b border-pine-900 pb-1.5">
                            <span>Maandag</span>
                            <span class="text-snow-200/50">Gesloten</span>
                        </li>
                        <li class="flex justify-between border-b border-pine-900 pb-1.5">
                            <span>Dinsdag t/m Vrijdag</span>
                            <span class="font-semibold text-white">09:30 – 17:00 uur</span>
                        </li>
                        <li class="flex justify-between border-b border-pine-900 pb-1.5">
                            <span>Zaterdag</span>
                            <span class="font-semibold text-white">10:00 – 16:30 uur</span>
                        </li>
                        <li class="flex justify-between">
                            <span>Zondag</span>
                            <span class="text-snow-200/50">Gesloten</span>
                        </li>
                    </ul>
                </div>

                <!-- Contact & Route -->
                <div class="space-y-4">
                    <h4 class="font-serif text-xl font-bold text-white flex items-center gap-2">
                        <i data-lucide="map-pin" class="w-5 h-5 text-gold-400"></i> Contact & Route
                    </h4>
                    <ul class="space-y-3 text-sm text-snow-200/90">
                        <li class="flex items-start gap-2.5">
                            <i data-lucide="navigation" class="w-4 h-4 text-gold-400 mt-1 shrink-0"></i>
                            <span>Industrieweg 14<br>9561 AB Ter Apel</span>
                        </li>
                        <li class="flex items-center gap-2.5">
                            <i data-lucide="phone" class="w-4 h-4 text-gold-400 shrink-0"></i>
                            <a href="tel:0599123456" class="hover:text-gold-300 transition">0599 - 123 456</a>
                        </li>
                        <li class="flex items-center gap-2.5">
                            <i data-lucide="mail" class="w-4 h-4 text-gold-400 shrink-0"></i>
                            <a href="mailto:info@kringloopdeschatkamer.nl" class="hover:text-gold-300 transition">info@kringloopdeschatkamer.nl</a>
                        </li>
                    </ul>
                    <div class="flex flex-wrap gap-2.5 pt-1">
                        <a href="https://maps.google.com/?q=Ter+Apel" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 px-4 py-2 rounded-xl bg-pine-800 hover:bg-pine-700 text-white text-xs font-semibold border border-gold-500/30 transition">
                            <i data-lucide="map" class="w-3.5 h-3.5 text-gold-400"></i> Plan route
                        </a>
                        <a href="tel:0599123456" class="inline-flex items-center gap-1.5 px-4 py-2 rounded-xl bg-pine-800 hover:bg-pine-700 text-white text-xs font-semibold border border-gold-500/30 transition">
                            <i data-lucide="phone-call" class="w-3.5 h-3.5 text-gold-400"></i> Bel de winkel
                        </a>
                    </div>
                </div>

            </div>

            <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-snow-200/60 gap-3">
                <p>&copy; 2026 De Schatkamer – Kerst & Kringloop. Alle rechten voorbehouden.</p>
                <p>Kerst Aanbod 2026 &bull; Klassieke schaatsen € 2,50 per stuk (zolang de voorraad strekt).</p>
            </div>
        </div>
    </footer>

    <!-- 9. Interactieve Slide-over Interesselijst / Reserveringsmandje -->
    <div id="drawer-backdrop" onclick="toggleDrawer(false)" class="fixed inset-0 bg-pine-950/75 backdrop-blur-xs z-50 hidden transition-opacity"></div>
    
    <aside id="interest-drawer" class="fixed top-0 right-0 h-full w-full max-w-md bg-white shadow-2xl z-50 transform translate-x-full transition-transform duration-300 ease-in-out flex flex-col">
        <!-- Drawer Header -->
        <div class="bg-pine-900 text-white px-6 py-5 flex items-center justify-between border-b border-gold-500/30">
            <div class="flex items-center gap-3">
                <div class="w-9 h-9 rounded-xl bg-gold-500 text-pine-950 flex items-center justify-center">
                    <i data-lucide="shopping-bag" class="w-5 h-5"></i>
                </div>
                <div>
                    <h3 class="font-serif text-xl font-bold leading-none">Jouw Interesselijst</h3>
                    <span class="text-xs text-gold-300 mt-1 block">Vrijblijvend reserveren of beschikbaarheid checken</span>
                </div>
            </div>
            <button onclick="toggleDrawer(false)" class="p-2 rounded-xl text-snow-200 hover:text-white hover:bg-pine-800 transition cursor-pointer" aria-label="Sluiten">
                <i data-lucide="x" class="w-5 h-5"></i>
            </button>
        </div>

        <!-- Drawer Body (Scrollbaar) -->
        <div class="flex-1 overflow-y-auto p-6 space-y-6">
            
            <!-- Schaatsen teller in het mandje -->
            <div class="bg-berry-700/10 border-2 border-berry-700/30 rounded-2xl p-4 space-y-3">
                <div class="flex items-center justify-between">
                    <div class="flex items-center gap-2.5">
                        <span class="w-8 h-8 rounded-lg bg-berry-700 text-white flex items-center justify-center">
                            <i data-lucide="snowflake" class="w-4 h-4"></i>
                        </span>
                        <div>
                            <h4 class="font-bold text-sm text-pine-950">Klassieke Leren Schaatsen</h4>
                            <span class="text-xs text-berry-700 font-semibold">Actieprijs: € 2,50 per stuk</span>
                        </div>
                    </div>
                    <div class="flex items-center gap-2">
                        <button type="button" onclick="updateCartSkates(-1)" class="w-7 h-7 rounded-lg bg-white border border-snow-200 font-bold text-pine-900 hover:bg-snow-100 cursor-pointer">-</button>
                        <span id="drawer-skate-qty" class="w-6 text-center font-extrabold text-sm text-pine-950">0</span>
                        <button type="button" onclick="updateCartSkates(1)" class="w-7 h-7 rounded-lg bg-berry-700 text-white font-bold hover:bg-berry-800 cursor-pointer">+</button>
                    </div>
                </div>
                <div class="flex items-center justify-between text-xs pt-2 border-t border-berry-700/15">
                    <span class="text-pine-800">Subtotaal schaatsen:</span>
                    <span id="drawer-skate-total" class="font-extrabold text-sm text-berry-700">€ 0,00</span>
                </div>
            </div>

            <!-- Overige geselecteerde kerstitems -->
            <div>
                <h4 class="text-xs font-bold uppercase tracking-wider text-pine-800 mb-2.5">Overige gekozen kerstitems</h4>
                <div id="drawer-items-list" class="space-y-2">
                    <p class="text-sm text-pine-800/60 italic bg-snow-100 p-4 rounded-2xl border border-snow-200">
                        Nog geen overige kerstartikelen geselecteerd. Klik op "Zet op interesselijst" bij een item naar keuze.
                    </p>
                </div>
            </div>

            <!-- Reserveringsaanvraag Formulier -->
            <form id="drawer-form" onsubmit="handleReservationSubmit(event)" class="space-y-3.5 pt-2 border-t border-snow-200">
                <h4 class="font-serif text-lg font-bold text-pine-900">Reserveringsaanvraag klaarzetten</h4>
                <div>
                    <label class="block text-xs font-semibold text-pine-900 mb-1">Naam *</label>
                    <input type="text" id="res-name" required placeholder="Bijv. Marieke Bakker" class="w-full px-3.5 py-2.5 rounded-xl border border-snow-200 focus:outline-none focus:border-pine-900 text-sm">
                </div>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-semibold text-pine-900 mb-1">E-mailadres *</label>
                        <input type="email" id="res-email" required placeholder="naam@voorbeeld.nl" class="w-full px-3.5 py-2.5 rounded-xl border border-snow-200 focus:outline-none focus:border-pine-900 text-sm">
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-pine-900 mb-1">Telefoonnummer</label>
                        <input type="tel" id="res-phone" placeholder="06 - 12345678" class="w-full px-3.5 py-2.5 rounded-xl border border-snow-200 focus:outline-none focus:border-pine-900 text-sm">
                    </div>
                </div>
                <div>
                    <label class="block text-xs font-semibold text-pine-900 mb-1">Wensen / Schoenmaat schaatsen</label>
                    <textarea id="res-note" rows="2" placeholder="Bijv. Graag 1 paar schaatsen (2 stuks) maat 40 apart leggen..." class="w-full px-3.5 py-2.5 rounded-xl border border-snow-200 focus:outline-none focus:border-pine-900 text-sm"></textarea>
                </div>
                <button type="submit" class="w-full py-3.5 px-4 rounded-2xl bg-gold-500 hover:bg-gold-400 text-pine-950 font-extrabold text-sm shadow-md transition flex items-center justify-center gap-2 cursor-pointer">
                    <i data-lucide="send" class="w-4 h-4"></i> Aanvraag versturen naar de winkel
                </button>
            </form>

            <!-- Bevestigingsbericht na verzenden -->
            <div id="drawer-success" class="hidden bg-pine-900 text-white p-5 rounded-2xl text-center space-y-2.5">
                <div class="w-11 h-11 rounded-full bg-gold-500 text-pine-950 flex items-center justify-center mx-auto">
                    <i data-lucide="check" class="w-6 h-6 stroke-[2.5]"></i>
                </div>
                <h4 class="font-serif text-xl font-bold">Aanvraag klaargezet!</h4>
                <p id="drawer-success-text" class="text-xs sm:text-sm text-snow-200 leading-relaxed">
                    Bedankt! We hebben je interesselijst ontvangen en kijken direct voor je op de kerstafdeling. Tot ziens bij De Schatkamer!
                </p>
                <button type="button" onclick="resetFormState()" class="text-xs text-gold-400 underline font-semibold pt-1 cursor-pointer">
                    Nog iets aanpassen
                </button>
            </div>

        </div>
    </aside>

    <!-- Toast Notificatie -->
    <div id="toast" class="fixed bottom-5 left-1/2 -translate-x-1/2 z-50 transform translate-y-24 opacity-0 transition-all duration-300 bg-pine-950 text-white px-5 py-3.5 rounded-2xl shadow-2xl border border-gold-500/50 flex items-center gap-3 text-sm max-w-[92vw]">
        <i data-lucide="check-circle-2" class="w-5 h-5 text-gold-400 shrink-0"></i>
        <span id="toast-msg">Toegevoegd aan interesselijst!</span>
    </div>

    <!-- JavaScript Functionaliteit -->
    <script>
        // Initialiseer Lucide Icons
        lucide.createIcons();

        // Winkelmand / Interesselijst State
        const SKATE_UNIT_PRICE = 2.50;
        let cartSkateQty = 0;
        let cartItems = []; // Array van { title, category }
        let cardSkateSelectorQty = 2;
        let bannerSkateSelectorQty = 2;

        // Helper om prijzen in Nederlands formaat te tonen (€ 2,50)
        function formatEuro(amount) {
            return '€ ' + amount.toFixed(2).replace('.', ',');
        }

        // Mobiel menu toggle
        const mobileToggle = document.getElementById('mobile-menu-toggle');
        const mobileMenu = document.getElementById('mobile-menu');
        mobileToggle.addEventListener('click', () => {
            mobileMenu.classList.toggle('hidden');
        });
        document.querySelectorAll('.mobile-link').forEach(link => {
            link.addEventListener('click', () => mobileMenu.classList.add('hidden'));
        });

        // Categorie Filters
        const filterBtns = document.querySelectorAll('.filter-btn');
        const productCards = document.querySelectorAll('.product-card');

        filterBtns.forEach(btn => {
            btn.addEventListener('click', () => {
                const chosenFilter = btn.getAttribute('data-filter');

                filterBtns.forEach(b => {
                    if (b.getAttribute('data-filter') === 'schaatsen') {
                        b.className = 'filter-btn px-5 py-2.5 rounded-full text-sm font-bold bg-berry-700 text-white hover:bg-berry-800 shadow-sm transition cursor-pointer inline-flex items-center gap-1.5';
                    } else {
                        b.className = 'filter-btn px-5 py-2.5 rounded-full text-sm font-semibold bg-white text-pine-900 border border-snow-200 hover:border-gold-500 transition cursor-pointer';
                    }
                });

                // Actieve stijl geven
                if (chosenFilter === 'schaatsen') {
                    btn.classList.add('ring-2', 'ring-gold-500', 'ring-offset-2');
                } else {
                    btn.className = 'filter-btn active px-5 py-2.5 rounded-full text-sm font-semibold bg-pine-900 text-white shadow-md transition cursor-pointer';
                }

                productCards.forEach(card => {
                    const cats = card.getAttribute('data-category').split(' ');
                    if (chosenFilter === 'all' || cats.includes(chosenFilter)) {
                        card.style.display = 'flex';
                    } else {
                        card.style.display = 'none';
                    }
                });
            });
        });

        // Aantal kiezer op Kaart 1 (Schaatsen)
        function adjustCardSkateQty(delta) {
            cardSkateSelectorQty = Math.max(1, cardSkateSelectorQty + delta);
            document.getElementById('card-skate-qty').textContent = cardSkateSelectorQty;
            document.getElementById('card-skate-subtotal').textContent = formatEuro(cardSkateSelectorQty * SKATE_UNIT_PRICE);
        }

        function addSelectedCardSkates() {
            addSkatesToCart(cardSkateSelectorQty);
        }

        // Aantal kiezer op Actie-banner halverwege de pagina
        function adjustBannerQty(delta) {
            bannerSkateSelectorQty = Math.max(1, bannerSkateSelectorQty + delta);
            document.getElementById('banner-qty').textContent = bannerSkateSelectorQty;
            document.getElementById('banner-total').textContent = formatEuro(bannerSkateSelectorQty * SKATE_UNIT_PRICE);
            
            const pairsText = bannerSkateSelectorQty === 2 
                ? '1 paar' 
                : (bannerSkateSelectorQty % 2 === 0 ? `${bannerSkateSelectorQty / 2} paar` : `${bannerSkateSelectorQty} stuks`);
            document.getElementById('banner-pairs-hint').textContent = pairsText;
        }

        function addBannerSkatesToCart() {
            addSkatesToCart(bannerSkateSelectorQty);
            toggleDrawer(true);
        }

        // Schaatsen toevoegen aan het mandje
        function addSkatesToCart(qtyToAdd) {
            cartSkateQty += qtyToAdd;
            syncCartUI();
            showToast(`${qtyToAdd}x Klassieke schaatsen (€ 2,50 p.s.) toegevoegd! Totaal: ${cartSkateQty} stuks.`);
        }

        function updateCartSkates(delta) {
            cartSkateQty = Math.max(0, cartSkateQty + delta);
            syncCartUI();
        }

        // Overig kerstitem toevoegen
        function addGenericItem(title, category) {
            const exists = cartItems.some(item => item.title === title);
            if (!exists) {
                cartItems.push({ title, category });
                syncCartUI();
                showToast(`"${title}" is op je interesselijst gezet!`);
            } else {
                showToast(`"${title}" staat al op je interesselijst.`);
                toggleDrawer(true);
            }
        }

        function removeGenericItem(index) {
            cartItems.splice(index, 1);
            syncCartUI();
        }

        // Synchroniseer teller en slide-over mandje
        function syncCartUI() {
            const totalBadgeCount = cartItems.length + (cartSkateQty > 0 ? 1 : 0);
            document.getElementById('cart-badge').textContent = totalBadgeCount;

            document.getElementById('drawer-skate-qty').textContent = cartSkateQty;
            document.getElementById('drawer-skate-total').textContent = formatEuro(cartSkateQty * SKATE_UNIT_PRICE);

            const listEl = document.getElementById('drawer-items-list');
            if (cartItems.length === 0) {
                listEl.innerHTML = `
                    <p class="text-sm text-pine-800/60 italic bg-snow-100 p-4 rounded-2xl border border-snow-200">
                        Nog geen overige kerstartikelen geselecteerd. Klik op "Zet op interesselijst" bij een item naar keuze.
                    </p>
                `;
            } else {
                listEl.innerHTML = cartItems.map((item, idx) => `
                    <div class="flex items-center justify-between bg-snow-50 px-3.5 py-2.5 rounded-xl border border-snow-200 text-sm">
                        <div>
                            <span class="font-semibold text-pine-950 block">${item.title}</span>
                            <span class="text-[11px] text-gold-600 font-medium">${item.category}</span>
                        </div>
                        <button type="button" onclick="removeGenericItem(${idx})" class="text-berry-700 hover:text-berry-800 text-xs font-bold px-2 py-1 rounded-lg hover:bg-berry-700/10 transition cursor-pointer">
                            Verwijder
                        </button>
                    </div>
                `).join('');
            }
        }

        // Slide-over Drawer openen/sluiten
        function toggleDrawer(open) {
            const backdrop = document.getElementById('drawer-backdrop');
            const drawer = document.getElementById('interest-drawer');
            if (open) {
                backdrop.classList.remove('hidden');
                drawer.classList.remove('translate-x-full');
            } else {
                backdrop.classList.add('hidden');
                drawer.classList.add('translate-x-full');
            }
        }

        // Formulier verzenden in drawer
        function handleReservationSubmit(e) {
            e.preventDefault();
            const name = document.getElementById('res-name').value.trim();
            document.getElementById('drawer-form').classList.add('hidden');
            
            const summaryParts = [];
            if (cartSkateQty > 0) {
                summaryParts.push(`${cartSkateQty}x klassieke schaatsen (${formatEuro(cartSkateQty * SKATE_UNIT_PRICE)})`);
            }
            if (cartItems.length > 0) {
                summaryParts.push(`${cartItems.length} overige kerstitem(s)`);
            }

            const detailText = summaryParts.length > 0 
                ? `We hebben jouw aanvraag voor ${summaryParts.join(' en ')} ontvangen, ${name}. We kijken direct voor je in de winkel!`
                : `Bedankt ${name}! We hebben je bericht ontvangen en nemen zo snel mogelijk contact met je op.`;

            document.getElementById('drawer-success-text').textContent = detailText;
            document.getElementById('drawer-success').classList.remove('hidden');
        }

        function resetFormState() {
            document.getElementById('drawer-success').classList.add('hidden');
            document.getElementById('drawer-form').classList.remove('hidden');
        }

        // Toast melding
        let toastTimer;
        function showToast(message) {
            const toast = document.getElementById('toast');
            document.getElementById('toast-msg').textContent = message;
            toast.classList.remove('translate-y-24', 'opacity-0');
            clearTimeout(toastTimer);
            toastTimer = setTimeout(() => {
                toast.classList.add('translate-y-24', 'opacity-0');
            }, 3200);
        }

        // Optionele functie om eigen winkel-foto's live in de kaarten te plaatsen
        function previewCustomImage(event, targetContainerId) {
            const file = event.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = function(e) {
                const container = document.getElementById(targetContainerId);
                container.innerHTML = `<img src="${e.target.result}" alt="Winkelfoto Kerst Aanbod" class="w-full h-full object-cover">`;
                showToast('Eigen foto succesvol op de kaart geplaatst!');
            };
            reader.readAsDataURL(file);
        }
    </script>
</body>
</html>
