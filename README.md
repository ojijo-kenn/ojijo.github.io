<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Supporting Communities in Kenya</title>
    <!-- Use the Inter font from Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
    <!-- Load Tailwind CSS from CDN for styling -->
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        body {
            font-family: 'Inter', sans-serif;
        }
        /* Custom scrollbar for a cleaner look */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #f1f5f9; /* slate-100 */
        }
        ::-webkit-scrollbar-thumb {
            background: #94a3b8; /* slate-400 */
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #64748b; /* slate-500 */
        }
    </style>
</head>
<body class="bg-slate-50 text-slate-800">
    <!-- Navbar -->
    <header class="bg-white shadow-sm sticky top-0 z-50">
        <nav class="container mx-auto px-4 py-4 flex justify-between items-center">
            <!-- Logo/CBO Name -->
            <a href="#" class="text-xl md:text-2xl font-bold text-teal-600">
                Kenya CBO
            </a>
            
            <!-- Mobile Menu Button (Hamburger) -->
            <div class="md:hidden">
                <button id="menu-button" class="text-slate-600 focus:outline-none">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16m-7 6h7"></path>
                    </svg>
                </button>
            </div>

            <!-- Desktop Menu -->
            <ul class="hidden md:flex space-x-8 text-lg font-medium">
                <li><a href="#about" class="text-slate-600 hover:text-teal-600 transition-colors">About</a></li>
                <li><a href="#projects" class="text-slate-600 hover:text-teal-600 transition-colors">Projects</a></li>
                <li><a href="#partnerships" class="text-slate-600 hover:text-teal-600 transition-colors">Partnerships</a></li>
                <li><a href="#contact" class="text-slate-600 hover:text-teal-600 transition-colors">Contact</a></li>
                <li><a href="#" class="px-4 py-2 bg-teal-600 text-white rounded-full hover:bg-teal-700 transition-colors">Donate</a></li>
            </ul>
        </nav>
        <!-- Mobile Menu (Dropdown) -->
        <div id="mobile-menu" class="hidden md:hidden bg-white shadow-lg py-2">
            <ul class="text-center space-y-4 text-base font-medium">
                <li><a href="#about" class="block py-2 text-slate-600 hover:text-teal-600 transition-colors">About</a></li>
                <li><a href="#projects" class="block py-2 text-slate-600 hover:text-teal-600 transition-colors">Projects</a></li>
                <li><a href="#partnerships" class="block py-2 text-slate-600 hover:text-teal-600 transition-colors">Partnerships</a></li>
                <li><a href="#contact" class="block py-2 text-slate-600 hover:text-teal-600 transition-colors">Contact</a></li>
                <li><a href="#" class="block py-2 text-teal-600 hover:text-teal-700 font-bold">Donate</a></li>
            </ul>
        </div>
    </header>

    <main class="container mx-auto px-4 py-12 md:py-16">

        <!-- Hero Section -->
        <section class="text-center py-16 md:py-24 bg-white rounded-3xl shadow-lg mb-12 transform hover:scale-105 transition-transform duration-300">
            <h1 class="text-3xl md:text-5xl font-extrabold text-slate-900 leading-tight mb-4">
                Empowering Communities in Kenya
            </h1>
            <p class="text-base md:text-xl text-slate-600 max-w-2xl mx-auto mb-8">
                We are a Community-Based Organization dedicated to providing a brighter future for vulnerable children and inspiring the next generation of leaders.
            </p>
            <a href="#projects" class="inline-block px-8 py-4 bg-teal-600 text-white font-bold rounded-full shadow-lg hover:bg-teal-700 transform hover:-translate-y-1 transition-all duration-300">
                Learn More
            </a>
        </section>

        <!-- About Us Section -->
        <section id="about" class="bg-white rounded-3xl shadow-lg p-8 md:p-12 mb-12">
            <div class="flex flex-col md:flex-row gap-8 items-center">
                <div class="md:w-1/2">
                    <img src="https://placehold.co/600x400/86efac/1f2937?text=CBO+in+Kenya" alt="Children and adults in a community setting" class="rounded-2xl w-full h-auto object-cover shadow-md">
                </div>
                <div class="md:w-1/2">
                    <h2 class="text-2xl md:text-3xl font-bold text-slate-900 mb-4">About Our Mission</h2>
                    <p class="text-slate-600 mb-4 leading-relaxed">
                        Founded on the principles of compassion and empowerment, our CBO works tirelessly to uplift marginalized groups. Our journey began with a simple goal: to create a safe haven and educational opportunities for orphans and vulnerable children in our community.
                    </p>
                    <p class="text-slate-600 leading-relaxed">
                        We believe that every child deserves a chance to thrive, and that every young person has the potential to make a positive impact. By combining direct support with mentorship and inspiration, we aim to build a stronger, more resilient future for Kenya.
                    </p>
                </div>
            </div>
        </section>

        <!-- Projects Section -->
        <section id="projects" class="mb-12">
            <h2 class="text-2xl md:text-3xl font-bold text-center text-slate-900 mb-8">Our Projects</h2>
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                <!-- Project Card: Vulnerable & Orphans -->
                <div class="bg-white rounded-3xl shadow-lg p-6 transform hover:scale-105 transition-transform duration-300">
                    <img src="https://placehold.co/400x250/34d399/1f2937?text=Orphans+Care" alt="Children receiving help" class="w-full h-48 object-cover rounded-2xl mb-4">
                    <h3 class="text-xl font-bold text-slate-900 mb-2">Support for Vulnerable Children</h3>
                    <p class="text-slate-600 text-sm">
                        We provide essential resources such as food, education, and healthcare to orphans and children from vulnerable backgrounds, ensuring they have a foundation for a brighter future.
                    </p>
                </div>

                <!-- Project Card: Motivational Talks -->
                <div class="bg-white rounded-3xl shadow-lg p-6 transform hover:scale-105 transition-transform duration-300">
                    <img src="https://placehold.co/400x250/fde047/1f2937?text=School+Talks" alt="A person giving a talk in a high school" class="w-full h-48 object-cover rounded-2xl mb-4">
                    <h3 class="text-xl font-bold text-slate-900 mb-2">High School Motivation Talks</h3>
                    <p class="text-slate-600 text-sm">
                        Our team of mentors and volunteers visits high schools to inspire students, provide career guidance, and encourage them to pursue their goals with passion and determination.
                    </p>
                </div>

                <!-- Project Card: University Partnerships -->
                <div class="bg-white rounded-3xl shadow-lg p-6 transform hover:scale-105 transition-transform duration-300">
                    <img src="https://placehold.co/400x250/a5b4fc/1f2937?text=University+Students" alt="University students collaborating" class="w-full h-48 object-cover rounded-2xl mb-4">
                    <h3 class="text-xl font-bold text-slate-900 mb-2">University Student Partnerships</h3>
                    <p class="text-slate-600 text-sm">
                        We partner with university students who volunteer their time and skills, creating a mentorship network that bridges the gap between high school and higher education.
                    </p>
                </div>
            </div>
        </section>

        <!-- Partnerships Section -->
        <section id="partnerships" class="bg-slate-100 rounded-3xl shadow-lg p-8 md:p-12 mb-12">
            <h2 class="text-2xl md:text-3xl font-bold text-center text-slate-900 mb-8">Our Partnerships</h2>
            <div class="flex flex-wrap justify-center items-center gap-8">
                <!-- Partnership Logos (Placeholder) -->
                <div class="w-24 h-24 bg-white rounded-full flex items-center justify-center p-4 shadow-md">
                    <span class="text-slate-400 text-xs">Partner Logo 1</span>
                </div>
                <div class="w-24 h-24 bg-white rounded-full flex items-center justify-center p-4 shadow-md">
                    <span class="text-slate-400 text-xs">Partner Logo 2</span>
                </div>
                <div class="w-24 h-24 bg-white rounded-full flex items-center justify-center p-4 shadow-md">
                    <span class="text-slate-400 text-xs">Partner Logo 3</span>
                </div>
            </div>
            <p class="text-center text-slate-600 mt-6">
                Interested in partnering with us? <a href="#contact" class="text-teal-600 font-bold hover:underline">Get in touch.</a>
            </p>
        </section>

        <!-- Contact Form Section -->
        <section id="contact" class="bg-white rounded-3xl shadow-lg p-8 md:p-12 mb-12">
            <h2 class="text-2xl md:text-3xl font-bold text-center text-slate-900 mb-8">Contact Us</h2>
            <form class="max-w-xl mx-auto space-y-4">
                <input type="text" placeholder="Your Name" class="w-full p-4 border border-slate-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-teal-500">
                <input type="email" placeholder="Your Email" class="w-full p-4 border border-slate-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-teal-500">
                <textarea rows="5" placeholder="Your Message" class="w-full p-4 border border-slate-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-teal-500"></textarea>
                <button type="submit" class="w-full p-4 bg-teal-600 text-white font-bold rounded-xl hover:bg-teal-700 transition-colors">
                    Send Message
                </button>
            </form>
        </section>

    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white py-8">
        <div class="container mx-auto px-4 text-center text-sm md:flex md:justify-between md:items-center">
            <p>&copy; <span id="current-year"></span> Kenya CBO. All Rights Reserved.</p>
            <div class="mt-4 md:mt-0 space-x-4">
                <a href="#" class="hover:text-teal-400 transition-colors">Privacy Policy</a>
                <a href="#" class="hover:text-teal-400 transition-colors">Terms of Service</a>
            </div>
        </div>
    </footer>

    <!-- JavaScript for Mobile Menu & Dynamic Year -->
    <script>
        document.addEventListener('DOMContentLoaded', () => {
            // Mobile menu functionality
            const menuButton = document.getElementById('menu-button');
            const mobileMenu = document.getElementById('mobile-menu');

            menuButton.addEventListener('click', () => {
                mobileMenu.classList.toggle('hidden');
            });

            // Set current year in the footer
            const currentYearSpan = document.getElementById('current-year');
            const currentYear = new Date().getFullYear();
            currentYearSpan.textContent = currentYear;
        });
    </script>
</body>
</html>
