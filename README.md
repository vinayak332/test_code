<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Vinayak Ojha - Business Analyst</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: #333;
            overflow-x: hidden;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* Header & Navigation */
        header {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 1rem 0;
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            backdrop-filter: blur(10px);
            box-shadow: 0 2px 20px rgba(0,0,0,0.1);
        }

        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 1.5rem;
            font-weight: bold;
            background: linear-gradient(45deg, #ff6b6b, #feca57);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .nav-links {
            display: flex;
            list-style: none;
            gap: 2rem;
        }

        .nav-links a {
            color: white;
            text-decoration: none;
            transition: all 0.3s ease;
            position: relative;
        }

        .nav-links a:hover {
            transform: translateY(-2px);
        }

        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 0;
            height: 2px;
            background: #feca57;
            transition: width 0.3s ease;
        }

        .nav-links a:hover::after {
            width: 100%;
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 120px 0 80px;
            text-align: center;
            position: relative;
            overflow: hidden;
        }

        .hero::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100"><defs><pattern id="grain" width="100" height="100" patternUnits="userSpaceOnUse"><circle cx="25" cy="25" r="1" fill="white" opacity="0.1"/><circle cx="75" cy="75" r="1" fill="white" opacity="0.1"/><circle cx="50" cy="10" r="1" fill="white" opacity="0.1"/><circle cx="10" cy="60" r="1" fill="white" opacity="0.1"/><circle cx="90" cy="40" r="1" fill="white" opacity="0.1"/></pattern></defs><rect width="100" height="100" fill="url(%23grain)"/></svg>');
            opacity: 0.5;
        }

        .hero-content {
            position: relative;
            z-index: 2;
        }

        .hero h1 {
            font-size: 3.5rem;
            margin-bottom: 1rem;
            animation: fadeInUp 1s ease;
        }

        .hero .subtitle {
            font-size: 1.3rem;
            margin-bottom: 2rem;
            opacity: 0.9;
            animation: fadeInUp 1s ease 0.2s both;
        }

        .contact-info {
            display: flex;
            justify-content: center;
            gap: 2rem;
            margin-bottom: 2rem;
            animation: fadeInUp 1s ease 0.4s both;
        }

        .contact-item {
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .cta-button {
            display: inline-block;
            padding: 12px 30px;
            background: linear-gradient(45deg, #ff6b6b, #feca57);
            color: white;
            text-decoration: none;
            border-radius: 30px;
            font-weight: bold;
            transition: all 0.3s ease;
            animation: fadeInUp 1s ease 0.6s both;
            box-shadow: 0 4px 15px rgba(255,107,107,0.4);
        }

        .cta-button:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 25px rgba(255,107,107,0.6);
        }

        /* Sections */
        section {
            padding: 80px 0;
        }

        .section-title {
            text-align: center;
            font-size: 2.5rem;
            margin-bottom: 3rem;
            color: #333;
            position: relative;
        }

        .section-title::after {
            content: '';
            position: absolute;
            bottom: -10px;
            left: 50%;
            transform: translateX(-50%);
            width: 60px;
            height: 3px;
            background: linear-gradient(45deg, #ff6b6b, #feca57);
            border-radius: 2px;
        }

        /* About Section */
        .about {
            background: #f8f9fa;
        }

        .about-content {
            display: grid;
            grid-template-columns: 1fr 2fr;
            gap: 4rem;
            align-items: center;
        }

        .about-text {
            font-size: 1.1rem;
            line-height: 1.8;
        }

        .skills-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 1rem;
        }

        .skill-item {
            background: white;
            padding: 1.5rem;
            border-radius: 10px;
            text-align: center;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            transition: all 0.3s ease;
            border: 2px solid transparent;
        }

        .skill-item:hover {
            transform: translateY(-5px);
            border-color: #667eea;
            box-shadow: 0 10px 25px rgba(102,126,234,0.2);
        }

        /* Experience Section */
        .experience-timeline {
            position: relative;
            max-width: 800px;
            margin: 0 auto;
        }

        .timeline-item {
            background: white;
            padding: 2rem;
            border-radius: 15px;
            margin-bottom: 2rem;
            box-shadow: 0 5px 20px rgba(0,0,0,0.1);
            position: relative;
            border-left: 4px solid #667eea;
            transition: all 0.3s ease;
        }

        .timeline-item:hover {
            transform: translateX(10px);
            box-shadow: 0 10px 30px rgba(102,126,234,0.2);
        }

        .timeline-date {
            color: #667eea;
            font-weight: bold;
            font-size: 0.9rem;
            margin-bottom: 0.5rem;
        }

        .timeline-company {
            font-size: 1.2rem;
            font-weight: bold;
            color: #333;
            margin-bottom: 0.5rem;
        }

        .timeline-role {
            color: #666;
            margin-bottom: 1rem;
        }

        .timeline-description {
            color: #555;
            line-height: 1.6;
        }

        /* Education & Certifications */
        .education-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }

        .education-card {
            background: white;
            padding: 2rem;
            border-radius: 15px;
            box-shadow: 0 5px 20px rgba(0,0,0,0.1);
            transition: all 0.3s ease;
            border-top: 4px solid #feca57;
        }

        .education-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 15px 35px rgba(254,202,87,0.3);
        }

        .cert-list {
            list-style: none;
        }

        .cert-list li {
            padding: 0.5rem 0;
            border-bottom: 1px solid #eee;
            position: relative;
            padding-left: 20px;
        }

        .cert-list li::before {
            content: '✓';
            position: absolute;
            left: 0;
            color: #28a745;
            font-weight: bold;
        }

        /* Contact Section */
        .contact {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            text-align: center;
        }

        .contact .section-title {
            color: white;
        }

        .contact-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            margin-top: 2rem;
        }

        .contact-card {
            background: rgba(255,255,255,0.1);
            padding: 2rem;
            border-radius: 15px;
            backdrop-filter: blur(10px);
            transition: all 0.3s ease;
        }

        .contact-card:hover {
            background: rgba(255,255,255,0.2);
            transform: translateY(-5px);
        }

        /* Footer */
        footer {
            background: #333;
            color: white;
            text-align: center;
            padding: 2rem 0;
        }

        /* Animations */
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

        /* Responsive Design */
        @media (max-width: 768px) {
            .nav-links {
                display: none;
            }

            .hero h1 {
                font-size: 2.5rem;
            }

            .contact-info {
                flex-direction: column;
                gap: 1rem;
            }

            .about-content {
                grid-template-columns: 1fr;
                gap: 2rem;
            }

            .skills-grid {
                grid-template-columns: 1fr;
            }

            .timeline-item:hover {
                transform: none;
            }
        }

        /* Scroll animations */
        .fade-in {
            opacity: 0;
            transform: translateY(30px);
            transition: all 0.6s ease;
        }

        .fade-in.visible {
            opacity: 1;
            transform: translateY(0);
        }
    </style>
</head>
<body>
    <header>
        <nav class="container">
            <div class="logo">Vinayak Ojha</div>
            <ul class="nav-links">
                <li><a href="#home">Home</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#experience">Experience</a></li>
                <li><a href="#education">Education</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </header>

    <section id="home" class="hero">
        <div class="container">
            <div class="hero-content">
                <h1>Vinayak Ojha</h1>
                <p class="subtitle">Business Analyst & Data Specialist</p>
                <div class="contact-info">
                    <div class="contact-item">
                        <span>📧</span>
                        <span>v17k12@gmail.com</span>
                    </div>
                    <div class="contact-item">
                        <span>📱</span>
                        <span>9651438312</span>
                    </div>
                    <div class="contact-item">
                        <span>📍</span>
                        <span>Uttar Pradesh, India</span>
                    </div>
                </div>
                <a href="#contact" class="cta-button">Let's Connect</a>
            </div>
        </div>
    </section>

    <section id="about" class="about">
        <div class="container">
            <h2 class="section-title fade-in">About Me</h2>
            <div class="about-content fade-in">
                <div class="about-text">
                    <p>Detail-oriented and analytical Business Analyst with a strong foundation in requirements gathering, process modeling, stakeholder engagement, and data analysis. Certified IBM Business Analyst with a proven ability to translate business needs into technical specifications and leverage data to support strategic decision-making.</p>
                    <br>
                    <p>I combine technical proficiency in SQL, Python, and Tableau with project management skills to bridge the gap between business stakeholders and technical teams, ensuring project alignment with organizational goals.</p>
                </div>
                <div class="skills-grid">
                    <div class="skill-item fade-in">
                        <h4>Data Analysis</h4>
                        <p>Advanced analytics and insights</p>
                    </div>
                    <div class="skill-item fade-in">
                        <h4>Statistical Modeling</h4>
                        <p>Predictive analytics</p>
                    </div>
                    <div class="skill-item fade-in">
                        <h4>Data Visualization</h4>
                        <p>Tableau & Power BI</p>
                    </div>
                    <div class="skill-item fade-in">
                        <h4>Business Analysis</h4>
                        <p>Process optimization</p>
                    </div>
                    <div class="skill-item fade-in">
                        <h4>Project Management</h4>
                        <p>End-to-end delivery</p>
                    </div>
                    <div class="skill-item fade-in">
                        <h4>Technical Tools</h4>
                        <p>SQL, Python, Design Tools</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <section id="experience">
        <div class="container">
            <h2 class="section-title fade-in">Professional Experience</h2>
            <div class="experience-timeline">
                <div class="timeline-item fade-in">
                    <div class="timeline-date">09/2025 - 10/2025</div>
                    <div class="timeline-company">Edunet Foundation</div>
                    <div class="timeline-role">Data Analyst Intern</div>
                    <div class="timeline-description">
                        <p>• Analyzed business operations data across Agri-tech, Manufacturing, and F&B sectors to identify process inefficiencies and opportunities for improvement.</p>
                        <p>• Translated complex business problems into data-driven solutions, presenting findings and recommendations to project leaders.</p>
                        <p>• Engaged with technical documentation and masterclasses to understand Conversational Data Models (LLMs) for business applications.</p>
                    </div>
                </div>

                <div class="timeline-item fade-in">
                    <div class="timeline-date">09/2025 - 09/2025</div>
                    <div class="timeline-company">UpSkill Campus</div>
                    <div class="timeline-role">Digital Marketing Intern</div>
                    <div class="timeline-description">
                        <p>• Gathered and analyzed campaign performance data to identify key business trends and inform marketing strategy.</p>
                        <p>• Developed and monitored lead generation funnels, providing reports on performance against business goals.</p>
                    </div>
                </div>

                <div class="timeline-item fade-in">
                    <div class="timeline-date">07/2025 - 09/2025</div>
                    <div class="timeline-company">Pehchaan (The Street School)</div>
                    <div class="timeline-role">Graphic Designer Intern</div>
                    <div class="timeline-description">
                        <p>• Worked with stakeholders to define communication goals and design requirements for promotional materials.</p>
                        <p>• Analyzed engagement metrics to measure content effectiveness and recommended data-informed design adjustments.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <section id="education" class="about">
        <div class="container">
            <h2 class="section-title fade-in">Education & Certifications</h2>
            <div class="education-grid">
                <div class="education-card fade-in">
                    <h3>Education</h3>
                    <div style="margin: 1.5rem 0;">
                        <h4>Master of Arts - Geography</h4>
                        <p>Allahabad State University</p>
                        <p>Pratapgarh, Uttar Pradesh, India</p>
                    </div>
                    <div>
                        <h4>Bachelor of Arts - Geography</h4>
                        <p>Allahabad State University</p>
                        <p>Pratapgarh, Uttar Pradesh, India</p>
                    </div>
                </div>

                <div class="education-card fade-in">
                    <h3>Professional Certifications</h3>
                    <ul class="cert-list">
                        <li>IBM Business Analyst Professional Certificate</li>
                        <li>Google Project Management Professional Certificate</li>
                        <li>Google Data Analytics Professional Certificate</li>
                        <li>Google Business Intelligence Professional Certificate</li>
                        <li>Microsoft AI & ML Engineering Professional Certificate</li>
                        <li>Data Analytics Essentials (Cisco Networking Academy)</li>
                        <li>NIELIT 'O' Level (DOEACC)</li>
                    </ul>
                </div>

                <div class="education-card fade-in">
                    <h3>Diplomas</h3>
                    <div style="margin: 1rem 0;">
                        <h4>Web Development (Grade A)</h4>
                        <p>STP Computer Education</p>
                        <p>Duration: 12 Months (Aug 2023 – Aug 2024)</p>
                    </div>
                    <div>
                        <h4>Computer Application (Grade B)</h4>
                        <p>STP Computer Education</p>
                        <p>Duration: 6 Months (Nov 2023 – May 2024)</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <section id="contact" class="contact">
        <div class="container">
            <h2 class="section-title fade-in">Get In Touch</h2>
            <p class="fade-in">Ready to collaborate on your next data-driven project? Let's connect!</p>
            <div class="contact-grid">
                <div class="contact-card fade-in">
                    <h3>📧 Email</h3>
                    <p>v17k12@gmail.com</p>
                </div>
                <div class="contact-card fade-in">
                    <h3>📱 Phone</h3>
                    <p>+91 9651438312</p>
                </div>
                <div class="contact-card fade-in">
                    <h3>📍 Location</h3>
                    <p>Uttar Pradesh 230001<br>India</p>
                </div>
            </div>
        </div>
    </section>

    <footer>
        <div class="container">
            <p>&copy; 2025 Vinayak Ojha. All rights reserved.</p>
        </div>
    </footer>

    <script>
        // Smooth scrolling for navigation links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                }
            });
        });

        // Scroll animations
        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -50px 0px'
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('visible');
                }
            });
        }, observerOptions);

        document.querySelectorAll('.fade-in').forEach(el => {
            observer.observe(el);
        });

        // Add active nav link highlighting
        window.addEventListener('scroll', () => {
            let current = '';
            const sections = document.querySelectorAll('section');
            
            sections.forEach(section => {
                const sectionTop = section.offsetTop;
                const sectionHeight = section.clientHeight;
                if (pageYOffset >= sectionTop - 200) {
                    current = section.getAttribute('id');
                }
            });

            document.querySelectorAll('.nav-links a').forEach(link => {
                link.classList.remove('active');
                if (link.getAttribute('href') === '#' + current) {
                    link.classList.add('active');
                }
            });
        });

        // Add parallax effect to hero section
        window.addEventListener('scroll', () => {
            const scrolled = window.pageYOffset;
            const hero = document.querySelector('.hero');
            if (hero) {
                hero.style.transform = `translateY(${scrolled * 0.5}px)`;
            }
        });

        // Add typing effect to hero title
        const heroTitle = document.querySelector('.hero h1');
        if (heroTitle) {
            const text = heroTitle.textContent;
            heroTitle.textContent = '';
            
            let i = 0;
            const typeWriter = () => {
                if (i < text.length) {
                    heroTitle.textContent += text.charAt(i);
                    i++;
                    setTimeout(typeWriter, 100);
                }
            };
            
            setTimeout(typeWriter, 1000);
        }
    </script>
</body>
</html>
