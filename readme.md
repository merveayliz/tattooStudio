🖋️ Ink & Soul | Tattoo Art Studio

Bu proje, AylizDev tarafından geliştirilen, modern UI/UX prensiplerini geleneksel dövme sanatı estetiğiyle birleştiren "Premium" bir tek sayfa (Single Page) web uygulamasıdır.

🚀 Öne Çıkan Özellikler / Key Features

1. Ultra-Performance: Single File Architecture

Tüm proje; HTML5, CSS3 (Tailwind CSS) ve JavaScript (Vanilla) kullanılarak tek bir dosyada optimize edilmiştir. Bu, HTTP isteklerini minimize eder ve sayfa yükleme hızını (LCP) zirveye taşır.

The entire project is optimized in a single file to minimize HTTP requests and maximize loading speed.

2. High-End Animation: Brand Reveal (Intro)

Girişte kullanıcıyı karşılayan brand-reveal animasyonu, UnifrakturMaguntia fontu ve CSS @keyframes ile kurgulanmıştır. blur(20px) ve scale geçişleri, markaya gizemli ve prestijli bir hava katar.

The entry animation uses blur and scaling effects to create a high-end, prestigious brand feeling.

3. Smart Masonry Portfolio

Galeri bölümünde kullanılan CSS Grid Layout, resimlerin üzerine gelindiğinde (hover) grayscale(0%) ve scale(1.05) efektleriyle canlanır. Bu dinamik etkileşim, kullanıcının odak noktasını sanat eserine çeker.

Images transition from grayscale to color on hover, enhancing the visual focus on the artwork.

4. Adaptive & Mobile First Design

Proje, her ekran boyutunda kusursuz görünmesi için Tailwind'in Responsive Design (sm, md, lg) sınıflarıyla inşa edilmiştir. Mobilde tipografi ölçeklendirilmiş, grid yapısı 2 sütuna optimize edilerek kullanıcı deneyimi (UX) en üst seviyeye çıkarılmıştır.

Fully responsive layout optimized for mobile with fluid typography and adaptive grid structures.

🛠️ Kullanılan Teknolojiler / Tech Stack

Tailwind CSS: Modern ve hızlı stil yönetimi.

Lucide React (Icons): Minimalist ve vektörel ikon seti.

Intersection Observer API: Bölümlerin ekrana gelme anını yakalayan (reveal-on-scroll) akıllı animasyon yönetimi.

Vanilla JavaScript: Hafif ve hızlı etkileşimler.

Google Fonts: UnifrakturMaguntia, Plus Jakarta Sans ve Outfit kombinasyonu ile tipografik hiyerarşi.

👨‍💻 Teknik Detaylar / Technical Breakdown

Scroll Animation (JavaScript)

Kodun içerisinde bulunan IntersectionObserver fonksiyonu, sayfa kaydırıldıkça bölümlerin yumuşak bir şekilde belirmesini sağlar:

const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
        if (entry.isIntersecting) {
            entry.target.classList.add('opacity-100', 'translate-y-0');
        }
    });
}, { threshold: 0.1 });


Custom Cursor

Masaüstü kullanıcıları için markanın imzası olan var(--tattoo-red) renginde, fareyi takip eden bir halka imleç (custom cursor) entegre edilmiştir.

📬 İletişim / Contact

Developer: AylizDev (Ayliz Azaklı)

LinkedIn: linkedin.com/in/ayliz-azaklı-74579b318/

GitHub: github.com/merveayliz

Designed & Coded with ❤️ by AylizDev






 
🖋️ Ink & Soul | Tattoo Art Studio

This project is a "Premium" Single Page web application developed by AylizDev, blending modern UI/UX principles with the aesthetic of traditional tattoo artistry.

🚀 Key Features

1. Ultra-Performance: Single File Architecture

The entire project is optimized within a single file using HTML5, CSS3 (Tailwind CSS), and Vanilla JavaScript. This architecture minimizes HTTP requests and pushes the Largest Contentful Paint (LCP) performance to its peak.

2. High-End Animation: Brand Reveal (Intro)

The entry experience features a custom brand-reveal animation crafted with the UnifrakturMaguntia typeface and CSS @keyframes. Subtle blur(20px) and scale transitions lend the brand a mysterious and prestigious atmosphere.

3. Smart Masonry Portfolio

Utilizing CSS Grid Layout, the gallery section comes to life through dynamic hover effects. Images transition from grayscale(100%) to full color (grayscale(0%)) with a smooth scale(1.05) transform, drawing the user's focus directly to the artwork.

4. Adaptive & Mobile-First Design

Engineered with Tailwind’s Responsive Design utility classes (sm, md, lg), the project ensures a seamless experience across all devices. Typography is fluidly scaled, and the grid structure is optimized for mobile (2-column layout) to provide superior UX.

🛠️ Tech Stack & Licensing

This project utilizes industry-standard open-source libraries via CDN (Content Delivery Network), ensuring rapid deployment and reliability:

Tailwind CSS (MIT License): High-speed styling via JIT (Just-In-Time) compiler.

Lucide Icons (ISC License): Lightweight, scalable vector graphics.

Intersection Observer API: Browser-native API for scroll-reveal performance.

Google Fonts: Licensed for free commercial use (Open Font License).

👨‍💻 Technical Breakdown

Scroll Animation (JavaScript)

The implementation utilizes the IntersectionObserver API to trigger entrance animations as sections enter the viewport:

const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
        if (entry.isIntersecting) {
            entry.target.classList.add('opacity-100', 'translate-y-0');
        }
    });
}, { threshold: 0.1 });


Custom Cursor

For desktop users, a brand-signature ring cursor (custom cursor) in var(--tattoo-red) follows the mouse movement, adding a layer of interactive luxury.

📬 Contact

Developer: AylizDev (Ayliz Azaklı)
LinkedIn: linkedin.com/in/ayliz-azaklı-74579b318/
GitHub: github.com/merveayliz

Designed & Coded with ❤️ by AylizDev