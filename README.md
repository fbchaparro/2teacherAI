<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>EducaMinds | Plataforma de Cursos Online con Asistente IA</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <style>
        body { font-family: 'Inter', sans-serif; background-color: #f7fafc; }
        .modal-overlay { transition: opacity 0.3s ease-in-out; }
        .modal-content { transition: transform 0.3s ease-in-out; }
        
        #ai-chat-widget {
            position: fixed;
            bottom: 1.5rem;
            right: 1.5rem;
            width: 90%;
            max-width: 400px;
            border-radius: 1rem;
            box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04);
            transition: all 0.3s ease-in-out;
            z-index: 50;
            overflow: hidden;
        }
        #ai-chat-body {
            max-height: 50vh;
            transition: max-height 0.3s ease-in-out, opacity 0.3s ease-in-out;
            opacity: 1;
        }
        #ai-chat-widget.minimized {
            width: 64px;
            height: 64px;
            background-color: transparent;
            box-shadow: none;
        }
        #ai-chat-widget.minimized #ai-chat-header {
            padding: 0;
            border: none;
            background-color: transparent;
        }
        #ai-chat-widget.minimized #expanded-view { display: none; }
        #ai-chat-widget.minimized #minimized-icon { display: flex; }
        #ai-chat-widget.minimized #ai-chat-body {
            max-height: 0;
            opacity: 0;
        }
        .ai-chat-bubble { max-width: 85%; }
        .insight-bubble {
            background-color: #e9f5ff;
            border-left: 4px solid #4a90e2;
        }
        .highlighted-course {
            box-shadow: 0 0 0 3px #4A90E2, 0 10px 15px -3px rgba(74, 144, 226, 0.3);
            transform: scale(1.03);
            transition: all 0.3s ease-in-out;
        }
        .highlighted-course h4 {
            color: #2563eb;
            font-weight: 800;
            transition: all 0.3s ease-in-out;
        }
        #ai-voice-btn.is-listening {
            background-color: #ef4444;
            color: white;
        }
    </style>
</head>
<body class="text-gray-800">

    <!-- Header -->
    <header class="bg-white shadow-md sticky top-0 z-40">
        <div class="container mx-auto px-6 py-4 flex justify-between items-center">
            <h1 class="text-3xl font-bold text-blue-600">EducaMinds</h1>
            <nav>
                <a href="#categories" class="text-gray-600 hover:text-blue-600 font-medium">Categorías</a>
            </nav>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="py-20 bg-white">
        <div class="container mx-auto px-6 text-center">
            <h2 class="text-5xl font-bold mb-4">Encuentra tu Próximo Gran Aprendizaje</h2>
            <p class="text-xl text-gray-600 max-w-3xl mx-auto">Explora cientos de cursos en línea y obtén ayuda de nuestro asistente de IA para trazar tu camino educativo.</p>
        </div>
    </section>

    <!-- Categories Section -->
    <section id="categories" class="py-16">
        <div class="container mx-auto px-6">
            <h3 class="text-3xl font-bold text-center mb-10">Explora Nuestras Categorías</h3>
            <div id="category-grid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-5 gap-6">
                <!-- Las categorías se insertarán aquí dinámicamente -->
            </div>
        </div>
    </section>

    <!-- Courses Section -->
    <section id="courses" class="py-16 bg-white">
        <div class="container mx-auto px-6">
            <h3 id="courses-title" class="text-3xl font-bold text-center mb-10">Cursos Populares</h3>
            <div id="course-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                <!-- Los cursos se insertarán aquí dinámicamente -->
            </div>
        </div>
    </section>

    <!-- Course Details Modal -->
    <div id="modal" class="hidden fixed inset-0 bg-black bg-opacity-60 z-50 flex justify-center items-center p-4 modal-overlay">
        <div id="modal-content" class="bg-white rounded-lg shadow-2xl w-full max-w-2xl max-h-[90vh] overflow-y-auto transform scale-95 modal-content">
            <!-- El contenido del modal se insertará aquí dinámicamente -->
        </div>
    </div>

    <!-- AI Assistant Widget -->
    <div id="ai-chat-widget" class="bg-white flex flex-col">
        <div id="ai-chat-header" class="flex justify-between items-center p-3 border-b bg-gray-50 cursor-pointer">
            <div id="expanded-view" class="flex items-center space-x-3">
                <div class="w-12 h-12 flex items-center justify-center">
                    <svg viewBox="0 0 200 200" xmlns="http://www.w3.org/2000/svg">
                        <path fill="#4A90E2" d="M168.5 78.4c-3.1-4.1-4.7-9.2-4.1-14.3 1.2-11.4-2.2-22.9-10.3-30.8 -8.1-8-19.4-11.6-30.8-10.3 -5.1.6-10.2-1-14.3-4.1 -8.2-6.2-18.9-9.5-29.5-9.5s-21.3 3.3-29.5 9.5c-4.1 3.1-9.2 4.7-14.3 4.1 -11.4-1.2-22.9 2.2-30.8 10.3 -8 8.1-11.6 19.4-10.3 30.8 .6 5.1-1 10.2-4.1 14.3 -6.2 8.2-9.5 18.9-9.5 29.5s3.3 21.3 9.5 29.5c3.1 4.1 4.7 9.2 4.1 14.3 -1.2 11.4 2.2 22.9 10.3 30.8 8.1 8 19.4 11.6 30.8 10.3 5.1-.6 10.2 1 14.3 4.1 8.2 6.2 18.9 9.5 29.5 9.5s21.3-3.3 29.5-9.5c4.1-3.1 9.2-4.7 14.3-4.1 11.4 1.2 22.9-2.2 30.8-10.3 8-8.1 11.6-19.4 10.3-30.8 -.6-5.1 1-10.2 4.1-14.3 6.2-8.2 9.5-18.9 9.5-29.5s-3.3-21.3-9.5-29.5z" transform="translate(0, -10) scale(1.1)"></path>
                        <g transform="translate(45, 55)"><path d="M42.2,4.3c-2.3-2-5-3.2-7.9-3.2c-3.4,0-6.6,1.6-8.7,4.3c-1,1.3-2.7,3.6-2.7,3.6c-2.9-3.1-6.9-4.9-11.2-4.9 c-3.9,0-7.6,1.4-10.5,4c-1.1,1-2,2.3-2.5,3.7c-2.3,6,0.3,12.6,5.8,15.9c0,0,2.1,1.2,2.1,1.2c-1.2,2.1-1.8,4.4-1.8,6.9 c0,7.9,6.4,14.3,14.3,14.3s14.3-6.4,14.3-14.3c0-2.3-0.6-4.6-1.6-6.6c0,0,2.1-1.2,2.1-1.2c5.5-3.3,8.1-9.9,5.8-15.9 C43.8,6.5,43.2,5.4,42.2,4.3z" fill="#FFFFFF"></path></g>
                    </svg>
                </div>
                <h3 class="text-lg font-bold text-blue-600">2teacherAI</h3>
            </div>
            <div id="minimized-icon" class="hidden w-16 h-16 items-center justify-center">
                <svg width="64" height="64" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
                    <defs><radialGradient id="glow" cx="50%" cy="50%" r="50%" fx="50%" fy="50%"><stop offset="0%" style="stop-color:#A7C7E7; stop-opacity:0.8"/><stop offset="100%" style="stop-color:#4A90E2; stop-opacity:0" /></radialGradient></defs>
                    <circle cx="12" cy="12" r="11" fill="url(#glow)"/><circle cx="12" cy="12" r="2" fill="#FFFFFF" class="animate-pulse"/><ellipse cx="12" cy="12" rx="10" ry="4" stroke="#FFFFFF" stroke-width="1.5" stroke-linecap="round"/><ellipse cx="12" cy="12" rx="10" ry="4" transform="rotate(60 12 12)" stroke="#FFFFFF" stroke-width="1.5" stroke-linecap="round"/><ellipse cx="12" cy="12" rx="10" ry="4" transform="rotate(120 12 12)" stroke="#FFFFFF" stroke-width="1.5" stroke-linecap="round"/>
                </svg>
            </div>
        </div>
        <div id="ai-chat-body" class="flex flex-col">
            <div id="ai-chat-log" class="flex-1 p-4 overflow-y-auto space-y-4 bg-white"></div>
            <div class="p-4 border-t bg-gray-50">
                <div class="flex items-center space-x-2">
                    <input type="text" id="ai-input" placeholder="Escribe tu consulta..." class="flex-grow p-3 border rounded-lg focus:ring-2 focus:ring-blue-500 focus:outline-none">
                    <button id="ai-voice-btn" class="p-3 bg-gray-200 text-gray-600 rounded-full hover:bg-gray-300 transition-colors flex-shrink-0">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 11a7 7 0 01-7 7m0 0a7 7 0 01-7-7m7 7v4m0 0H8m4 0h4m-4-8a3 3 0 01-3-3V5a3 3 0 116 0v6a3 3 0 01-3 3z" /></svg>
                    </button>
                    <button id="ai-send-btn" class="p-3 bg-blue-600 text-white rounded-full hover:bg-blue-700 transition-colors flex-shrink-0">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 transform rotate-45" viewBox="0 0 20 20" fill="currentColor"><path d="M10.894 2.553a1 1 0 00-1.788 0l-7 14a1 1 0 001.169 1.409l5-1.428A1 1 0 009.894 15V4.106A1 1 0 0010.894 2.553z" /></svg>
                    </button>
                </div>
            </div>
        </div>
    </div>

    <script>
    document.addEventListener('DOMContentLoaded', () => {
        const courseData = [
            { id: 1, category: 'Tecnología', title: 'Desarrollo Web Full-Stack', price: 120, description: 'Aprende a construir aplicaciones web completas desde cero con las tecnologías más demandadas.', profile: 'Principiantes con interés en programación.', skills: 'HTML, CSS, JavaScript, Node.js, React, SQL.' },
            { id: 2, category: 'Tecnología', title: 'Introducción a la Ciencia de Datos con Python', price: 150, description: 'Descubre cómo analizar datos y extraer insights valiosos utilizando Python y sus librerías.', profile: 'Estudiantes y profesionales de cualquier área.', skills: 'Python, Pandas, Matplotlib, Scikit-learn.' },
            { id: 3, category: 'Tecnología', title: 'Ciberseguridad Esencial', price: 130, description: 'Protege sistemas y redes contra amenazas digitales. Conoce los fundamentos de la seguridad informática.', profile: 'Cualquier persona interesada en la seguridad digital.', skills: 'Análisis de vulnerabilidades, redes, criptografía.' },
            { id: 4, category: 'Ciencia', title: 'Astronomía para Principiantes', price: 80, description: 'Explora las maravillas del universo, desde planetas y estrellas hasta galaxias y agujeros negros.', profile: 'Aficionados a la ciencia y el espacio.', skills: 'Identificación de constelaciones, principios de astrofísica.' },
            { id: 5, category: 'Ciencia', title: 'Genética Moderna', price: 110, description: 'Entiende el ADN, la herencia y las últimas tecnologías de edición genética como CRISPR.', profile: 'Estudiantes de biología y ciencias de la salud.', skills: 'Biología molecular, análisis genético.' },
            { id: 6, category: 'Matemáticas', title: 'Cálculo para Ingeniería', price: 90, description: 'Domina los conceptos de cálculo diferencial e integral aplicados a problemas de ingeniería.', profile: 'Estudiantes de ingeniería y ciencias exactas.', skills: 'Límites, derivadas, integrales, series.' },
            { id: 7, category: 'Biología', title: 'Ecología y Sostenibilidad', price: 95, description: 'Analiza las interacciones entre los seres vivos y su entorno, y aprende sobre desarrollo sostenible.', profile: 'Interesados en el medio ambiente.', skills: 'Análisis de ecosistemas, principios de sostenibilidad.' },
            { id: 8, category: 'Historia', title: 'Historia de las Civilizaciones Antiguas', price: 75, description: 'Un viaje desde Mesopotamia y Egipto hasta Grecia y Roma, descubriendo sus legados.', profile: 'Público general con interés en la historia.', skills: 'Análisis histórico, pensamiento crítico.' },
            { id: 9, 'category': 'Metodologías', title: 'Gestión de Proyectos con Scrum', price: 140, description: 'Aprende a gestionar proyectos de forma ágil, maximizando el valor entregado al cliente.', profile: 'Profesionales y líderes de equipo.', skills: 'Scrum, Agile, Kanban, gestión de sprints.' },
            { id: 10, category: 'Cocina', title: 'Fundamentos de la Cocina Francesa', price: 100, description: 'Domina las técnicas y recetas clásicas que son la base de la gastronomía mundial.', profile: 'Aficionados y profesionales de la cocina.', skills: 'Técnicas de corte, salsas madre, pastelería básica.' },
            { id: 11, category: 'Arte', title: 'Introducción a la Fotografía Digital', price: 85, description: 'Aprende a manejar tu cámara en modo manual y a componer imágenes de gran impacto visual.', profile: 'Principiantes en fotografía.', skills: 'Manejo de cámara, composición, edición básica.' },
            { id: 12, category: 'Idiomas', title: 'Inglés Conversacional para Negocios', price: 115, description: 'Mejora tu fluidez y confianza para comunicarte en inglés en un entorno profesional.', profile: 'Profesionales que necesitan mejorar su inglés.', skills: 'Vocabulario de negocios, presentaciones, negociación.' },
            { id: 13, category: 'Liderazgo', title: 'Liderazgo y Gestión de Equipos Remotos', price: 160, description: 'Desarrolla las habilidades para liderar y motivar equipos que trabajan a distancia de forma efectiva.', profile: 'Líderes y managers de equipos.', skills: 'Comunicación asertiva, herramientas colaborativas, gestión del desempeño.' },
            { id: 14, category: 'Tecnología', title: 'Desarrollo de Apps con Swift', price: 145, description: 'Crea tus propias aplicaciones para iOS desde cero utilizando el lenguaje de programación de Apple.', profile: 'Desarrolladores aspirantes a iOS.', skills: 'Swift, SwiftUI, Xcode, patrones de diseño móvil.' },
            { id: 15, category: 'Ciencia', title: 'Física Cuántica para Curiosos', price: 105, description: 'Desmitifica los conceptos más extraños y fascinantes de la física cuántica sin necesidad de matemáticas complejas.', profile: 'Cualquier persona con una mente curiosa.', skills: 'Entendimiento conceptual de la dualidad onda-partícula, entrelazamiento.' },
            { id: 16, category: 'Matemáticas', title: 'Estadística Aplicada a Negocios', price: 125, description: 'Aprende a tomar mejores decisiones de negocio basadas en el análisis estadístico de datos.', profile: 'Emprendedores, analistas y gerentes.', skills: 'Estadística descriptiva, inferencial, test de hipótesis.' },
            { id: 17, category: 'Biología', title: 'Neurociencia del Aprendizaje', price: 135, description: 'Descubre cómo funciona el cerebro al aprender y aplica técnicas basadas en la ciencia para estudiar mejor.', profile: 'Estudiantes, educadores y profesionales.', skills: 'Principios de neuroplasticidad, técnicas de memorización.' },
            { id: 18, category: 'Historia', title: 'La Era de las Revoluciones', price: 80, description: 'Analiza las grandes revoluciones (Americana, Francesa, Industrial) que moldearon el mundo moderno.', profile: 'Estudiantes y aficionados a la historia.', skills: 'Análisis de fuentes primarias, conexión de eventos históricos.' },
            { id: 19, category: 'Metodologías', title: 'Design Thinking para la Innovación', price: 130, description: 'Aprende a resolver problemas de forma creativa y centrada en el usuario aplicando la metodología Design Thinking.', profile: 'Innovadores, diseñadores, emprendedores.', skills: 'Empatía, prototipado, testeo con usuarios.' },
            { id: 20, category: 'Cocina', title: 'Panadería Artesanal en Casa', price: 90, description: 'Elabora panes deliciosos y de alta calidad con masa madre y técnicas profesionales en tu propia cocina.', profile: 'Amantes del pan y la cocina casera.', skills: 'Manejo de masa madre, fermentación, horneado.' },
            { id: 21, category: 'Arte', title: 'Pintura Acrílica: De Cero a Experto', price: 100, description: 'Desarrolla tu creatividad y técnica con la pintura acrílica, desde la teoría del color hasta tu obra final.', profile: 'Artistas principiantes e intermedios.', skills: 'Mezcla de colores, técnicas de pincelada, composición pictórica.' },
            { id: 22, category: 'Idiomas', title: 'Francés Básico para Viajeros', price: 70, description: 'Aprende las frases y el vocabulario esencial para desenvolverte con soltura en tu próximo viaje a un país francófono.', profile: 'Viajeros y turistas.', skills: 'Frases de supervivencia, pedir en restaurantes, orientarse.' },
            { id: 23, category: 'Liderazgo', title: 'Inteligencia Emocional para Líderes', price: 155, description: 'Potencia tu liderazgo a través del autoconocimiento, la empatía y la gestión de las emociones propias y de tu equipo.', profile: 'Líderes actuales y aspirantes.', skills: 'Autoconciencia, autorregulación, empatía, habilidades sociales.' },
            { id: 24, category: 'Tecnología', title: 'Cloud Computing con AWS', price: 160, description: 'Conoce los servicios fundamentales de Amazon Web Services y aprende a desplegar aplicaciones en la nube.', profile: 'Desarrolladores y administradores de sistemas.', skills: 'EC2, S3, RDS, Lambda.' },
            { id: 25, category: 'Cocina', title: 'Cocina Vegana Saludable', price: 105, description: 'Aprende a crear platos veganos deliciosos, nutritivos y llenos de sabor para el día a día.', profile: 'Personas interesadas en una dieta basada en plantas.', skills: 'Sustitución de ingredientes, balance nutricional, cocina creativa.' },
            { id: 26, category: 'Arte', title: 'Diseño Gráfico con Canva', price: 60, description: 'Crea diseños profesionales para redes sociales, presentaciones y más, sin necesidad de experiencia previa.', profile: 'Emprendedores, marketers, estudiantes.', skills: 'Composición, tipografía, branding visual con Canva.' },
            { id: 27, category: 'Idiomas', title: 'Alemán A1', price: 110, description: 'Inicia tu viaje en el idioma alemán, aprendiendo el alfabeto, saludos y estructuras básicas.', profile: 'Principiantes absolutos.', skills: 'Gramática básica, vocabulario inicial, pronunciación.' },
            { id: 28, category: 'Liderazgo', title: 'Oratoria y Presentaciones de Alto Impacto', price: 120, description: 'Vence el miedo escénico y aprende a estructurar y exponer discursos que cautiven a tu audiencia.', profile: 'Profesionales, estudiantes y cualquiera que desee mejorar su comunicación.', skills: 'Storytelling, lenguaje corporal, diseño de diapositivas.' },
            { id: 29, category: 'Historia', title: 'La Guerra Fría: Un Mundo Dividido', price: 85, description: 'Comprende el conflicto ideológico, político y militar entre EE.UU. y la URSS que definió la segunda mitad del siglo XX.', profile: 'Interesados en la historia contemporánea.', skills: 'Análisis geopolítico, comprensión de la propaganda.' },
            { id: 30, category: 'Metodologías', title: 'Lean Startup para Emprendedores', price: 140, description: 'Aprende a lanzar tu negocio de forma más rápida y con menos riesgo, validando tus ideas con clientes reales.', profile: 'Emprendedores y fundadores de startups.', skills: 'MVP, pivotar, métricas de innovación.' }
        ];

        const categories = [...new Set(courseData.map(course => course.category))];
        const categoryGrid = document.getElementById('category-grid');
        const courseGrid = document.getElementById('course-grid');
        const coursesTitle = document.getElementById('courses-title');
        const modal = document.getElementById('modal');
        const modalContent = document.getElementById('modal-content');
        
        const aiChatWidget = document.getElementById('ai-chat-widget');
        const aiChatHeader = document.getElementById('ai-chat-header');
        const aiChatLog = document.getElementById('ai-chat-log');
        const aiInput = document.getElementById('ai-input');
        const aiSendBtn = document.getElementById('ai-send-btn');
        const aiVoiceBtn = document.getElementById('ai-voice-btn');

        let hoverTimeout;
        let lastHoveredCourseId = null;
        let conversationState = {
            currentAction: null, // 'enrollment_prompt', 'form_filling'
            courseTarget: null,
            formFields: [],
            currentFieldIndex: 0,
            formData: {}
        };

        const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
        let recognition;
        let isListening = false;

        if (SpeechRecognition) {
            recognition = new SpeechRecognition();
            recognition.lang = 'es-ES';
            recognition.interimResults = false;

            recognition.onstart = () => {
                isListening = true;
                aiVoiceBtn.classList.add('is-listening');
                aiInput.placeholder = 'Escuchando...';
            };

            recognition.onresult = (event) => {
                const transcript = event.results[0][0].transcript;
                aiInput.value = transcript;
                handleAiQuery(transcript);
            };

            recognition.onerror = (event) => {
                console.error('Error de reconocimiento de voz:', event.error);
                appendMessage('ai', 'Hubo un error al reconocer tu voz. Por favor, intenta de nuevo.');
            };

            recognition.onend = () => {
                isListening = false;
                aiVoiceBtn.classList.remove('is-listening');
                aiInput.placeholder = 'Escribe tu consulta...';
            };
        } else {
            console.log("El reconocimiento de voz no es compatible con este navegador.");
            aiVoiceBtn.disabled = true;
        }


        function renderCategories() {
            categoryGrid.innerHTML = categories.map(category => `<div class="bg-white p-6 rounded-lg shadow-lg text-center cursor-pointer hover:shadow-xl hover:-translate-y-1 transform transition-all" data-category="${category}"><h4 class="text-xl font-bold">${category}</h4></div>`).join('');
        }

        function renderCourses(filter = 'all') {
            const filteredCourses = filter === 'all' ? courseData.slice(0, 6) : courseData.filter(c => c.category === filter);
            coursesTitle.textContent = filter === 'all' ? 'Cursos Populares' : `Cursos de ${filter}`;
            courseGrid.innerHTML = filteredCourses.map(course => `<div class="bg-white rounded-lg shadow-md overflow-hidden transform hover:-translate-y-2 transition-transform duration-300 cursor-pointer" data-course-id="${course.id}"><div class="p-6"><h5 class="text-sm font-semibold text-blue-500 mb-1">${course.category}</h5><h4 class="text-xl font-bold mb-2">${course.title}</h4><p class="text-gray-600 text-sm mb-4">${course.description.substring(0, 80)}...</p><div class="flex justify-between items-center"><span class="text-2xl font-bold text-blue-600">$${course.price}</span><button class="bg-blue-600 text-white font-semibold py-2 px-4 rounded-lg hover:bg-blue-700 transition-colors">Ver Detalles</button></div></div></div>`).join('');
        }

        function showModal() { modal.classList.remove('hidden'); }
        function hideModal() { modal.classList.add('hidden'); conversationState.currentAction = null; }

        function openCourseDetails(courseId, initiatedByAI = false) {
            const course = courseData.find(c => c.id === courseId);
            if (!course) return;

            modalContent.innerHTML = `<div class="p-8"><div class="flex justify-between items-start"><h3 class="text-3xl font-bold mb-4">${course.title}</h3><button id="close-modal-btn" class="text-3xl text-gray-500 hover:text-gray-800">&times;</button></div><p class="text-blue-600 font-semibold mb-4">${course.category}</p><p class="mb-6">${course.description}</p><div class="grid grid-cols-1 md:grid-cols-2 gap-6 mb-8"><div><h4 class="font-bold text-lg mb-2">Perfil del Participante</h4><p class="text-gray-600">${course.profile}</p></div><div><h4 class="font-bold text-lg mb-2">Capacidades Generadas</h4><p class="text-gray-600">${course.skills}</p></div></div><div class="flex justify-between items-center bg-gray-100 p-4 rounded-lg"><span class="text-2xl font-bold text-blue-600">$${course.price}</span><button id="inscription-btn" class="bg-green-500 text-white font-bold py-3 px-6 rounded-lg hover:bg-green-600 transition-colors">Inscribirme Ahora</button></div></div>`;
            showModal();
            document.getElementById('close-modal-btn').addEventListener('click', hideModal);
            document.getElementById('inscription-btn').addEventListener('click', () => openInscriptionForm(course));

            if (initiatedByAI) {
                const summary = `Este es el curso de ${course.title}. Trata sobre ${course.description.substring(0, 100)}... y tiene un costo de ${course.price} dólares. ¿Te gustaría inscribirte o prefieres volver al menú principal?`;
                appendMessage('ai', summary, 'insight');
                conversationState.currentAction = 'enrollment_prompt';
                conversationState.courseTarget = course;
            }
        }

        function openInscriptionForm(course) {
            const captchaNum1 = Math.floor(Math.random() * 10) + 1;
            const captchaNum2 = Math.floor(Math.random() * 10) + 1;
            modalContent.innerHTML = `<div class="p-8"><div class="flex justify-between items-start"><h3 class="text-2xl font-bold mb-4">Formulario de Inscripción: ${course.title}</h3><button id="close-modal-btn" class="text-3xl text-gray-500 hover:text-gray-800">&times;</button></div><form id="inscription-form" class="space-y-4"><div class="grid grid-cols-1 md:grid-cols-2 gap-4"><input type="text" name="nombres" placeholder="Nombres" class="w-full p-3 border rounded-lg" required><input type="text" name="apellidos" placeholder="Apellidos" class="w-full p-3 border rounded-lg" required></div><div class="grid grid-cols-1 md:grid-cols-2 gap-4"><input type="text" name="nacionalidad" placeholder="Nacionalidad" class="w-full p-3 border rounded-lg" required><input type="date" name="fecha_nacimiento" placeholder="Fecha de Nacimiento" class="w-full p-3 border rounded-lg" required></div><div class="grid grid-cols-1 md:grid-cols-2 gap-4"><input type="text" name="documento_identidad" placeholder="Documento de Identidad" class="w-full p-3 border rounded-lg" required><input type="text" name="pais" placeholder="País de Residencia" class="w-full p-3 border rounded-lg" required></div><div class="grid grid-cols-1 md:grid-cols-2 gap-4"><input type="email" name="correo" placeholder="Correo Electrónico" class="w-full p-3 border rounded-lg" required><input type="tel" name="celular" placeholder="Celular" class="w-full p-3 border rounded-lg" required></div><div><label class="font-semibold block mb-2">Forma de Pago</label><select name="pago" class="w-full p-3 border rounded-lg"><option>Tarjeta de Crédito</option><option>PayPal</option><option>Transferencia Bancaria</option></select></div><div class="bg-gray-100 p-4 rounded-lg"><label for="captcha" class="font-semibold block mb-2 text-center">Verificación (Captcha)</label><div class="flex justify-center items-center space-x-2"><span id="captcha-num1" class="text-xl font-bold">${captchaNum1}</span><span class="text-xl font-bold">+</span><span id="captcha-num2" class="text-xl font-bold">${captchaNum2}</span><span class="text-xl font-bold">=</span><input type="number" id="captcha-input" class="w-24 p-2 border rounded-lg text-center"></div></div><div class="pt-4 flex justify-end"><button type="submit" class="bg-blue-600 text-white font-bold py-3 px-8 rounded-lg hover:bg-blue-700 transition-colors">Finalizar Inscripción</button></div></form></div>`;
            document.getElementById('close-modal-btn').addEventListener('click', hideModal);
            document.getElementById('inscription-form').addEventListener('submit', handleFormSubmit);
        }

        function handleFormSubmit(e) {
            e.preventDefault();
            const num1 = parseInt(document.getElementById('captcha-num1').textContent);
            const num2 = parseInt(document.getElementById('captcha-num2').textContent);
            const userAnswer = parseInt(document.getElementById('captcha-input').value);
            if (userAnswer !== (num1 + num2)) {
                const captchaContainer = document.querySelector('.bg-gray-100');
                let errorMsg = captchaContainer.querySelector('.error-msg');
                if (!errorMsg) {
                    errorMsg = document.createElement('p');
                    errorMsg.className = 'error-msg text-red-500 text-center mt-2';
                    captchaContainer.appendChild(errorMsg);
                }
                errorMsg.textContent = 'Resultado incorrecto. Intenta de nuevo.';
                return;
            }
            const formData = new FormData(e.target);
            const data = Object.fromEntries(formData.entries());
            modalContent.innerHTML = `<div class="p-12 text-center"><h3 class="text-3xl font-bold text-green-500 mb-4">¡Inscripción Exitosa!</h3><p class="text-lg">Gracias, ${data.nombres}. Hemos enviado un correo de confirmación a ${data.correo}.</p><p class="mt-4">¡Bienvenido/a a EducaMinds!</p><button id="close-final-btn" class="mt-8 bg-blue-600 text-white font-bold py-3 px-8 rounded-lg hover:bg-blue-700 transition-colors">Cerrar</button></div>`;
            document.getElementById('close-final-btn').addEventListener('click', hideModal);
        }

        function speak(text) {
            window.speechSynthesis.cancel();
            const tempDiv = document.createElement('div');
            tempDiv.innerHTML = text;
            const cleanText = tempDiv.textContent || tempDiv.innerText || "";
            const utterance = new SpeechSynthesisUtterance(cleanText);
            utterance.lang = 'es-ES';
            window.speechSynthesis.speak(utterance);
        }

        function appendMessage(sender, message, type = 'chat') {
            let bubbleClass = sender === 'user' ? 'bg-blue-500 text-white self-end' : 'bg-gray-200 text-gray-800 self-start';
            let finalMessage = message;

            if (type === 'insight') {
                bubbleClass = 'insight-bubble text-gray-800 self-start';
                finalMessage = `<div class="flex items-start space-x-2"><div class="flex-shrink-0">💡</div><div>${message}</div></div>`;
            }
            
            const messageElement = `<div class="ai-chat-bubble p-3 rounded-lg ${bubbleClass}">${finalMessage}</div>`;
            aiChatLog.innerHTML += messageElement;
            aiChatLog.scrollTop = aiChatLog.scrollHeight;
            
            if (sender === 'ai') {
                speak(message);
            }
        }

        async function handleAiQuery(query) {
            appendMessage('user', query);
            aiInput.value = '';

            // --- Manejo de conversación por estados ---
            if (conversationState.currentAction === 'enrollment_prompt') {
                if (query.toLowerCase().includes('inscribir') || query.toLowerCase().includes('sí')) {
                    appendMessage('ai', '¡Perfecto! Iniciando el proceso de inscripción.');
                    document.getElementById('inscription-btn')?.click();
                    startGuidedFormFilling();
                } else {
                    appendMessage('ai', 'Entendido, volviendo al menú.');
                    hideModal();
                }
                return;
            }

            if (conversationState.currentAction === 'form_filling') {
                fillNextFormField(query);
                return;
            }
            
            // --- Interpretación de comandos generales ---
            const commandMatch = query.toLowerCase().match(/detalles del curso de (.*)/);
            if (commandMatch && commandMatch[1]) {
                const courseTitleQuery = commandMatch[1].trim();
                const course = courseData.find(c => c.title.toLowerCase().includes(courseTitleQuery));
                if (course) {
                    openCourseDetails(course.id, true);
                } else {
                    appendMessage('ai', `No encontré un curso con el título "${courseTitleQuery}".`);
                }
                return;
            }

            // --- Llamada a Gemini para preguntas generales ---
            appendMessage('ai', 'Pensando...');
            const apiKey = "";
            const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-05-20:generateContent?key=${apiKey}`;
            const contextPrompt = `Eres "2teacherAI", un asesor de cursos. Responde a la pregunta del usuario basándote en esta lista de cursos: ${JSON.stringify(courseData)}. Pregunta: "${query}"`;
            const payload = { contents: [{ parts: [{ text: contextPrompt }] }] };

            try {
                const response = await fetch(apiUrl, { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify(payload) });
                if (!response.ok) throw new Error(`Error de la API: ${response.statusText}`);
                const result = await response.json();
                const thinkingBubble = Array.from(aiChatLog.children).find(child => child.textContent.includes('Pensando...'));
                if (thinkingBubble) thinkingBubble.remove();
                if (result.candidates && result.candidates.length > 0) {
                    appendMessage('ai', result.candidates[0].content.parts[0].text);
                } else {
                    appendMessage('ai', 'No pude procesar tu solicitud.');
                }
            } catch (error) {
                console.error("Error al llamar a la API de Gemini:", error);
                const thinkingBubble = Array.from(aiChatLog.children).find(child => child.textContent.includes('Pensando...'));
                if (thinkingBubble) thinkingBubble.remove();
                appendMessage('ai', 'Hubo un problema de conexión.');
            }
        }
        
        function startGuidedFormFilling() {
            conversationState.currentAction = 'form_filling';
            conversationState.formFields = [
                { name: 'nombres', question: '¿Cuáles son tus nombres?' },
                { name: 'apellidos', question: '¿Y tus apellidos?' },
                { name: 'correo', question: 'Por favor, dime tu correo electrónico.' },
                { name: 'celular', question: '¿Cuál es tu número de celular?' }
            ];
            conversationState.currentFieldIndex = 0;
            conversationState.formData = {};

            // Pregunta por el primer campo
            setTimeout(() => {
                 appendMessage('ai', conversationState.formFields[0].question, 'insight');
            }, 500);
        }

        function fillNextFormField(answer) {
            const currentField = conversationState.formFields[conversationState.currentFieldIndex];
            
            // Llena el campo en el formulario y guarda el dato
            const inputElement = modalContent.querySelector(`input[name="${currentField.name}"]`);
            if (inputElement) {
                inputElement.value = answer;
            }
            conversationState.formData[currentField.name] = answer;
            
            // Pasa al siguiente campo
            conversationState.currentFieldIndex++;

            if (conversationState.currentFieldIndex < conversationState.formFields.length) {
                const nextField = conversationState.formFields[conversationState.currentFieldIndex];
                appendMessage('ai', `¡Entendido! Ahora, ${nextField.question}`, 'insight');
            } else {
                appendMessage('ai', '¡Perfecto! He completado la información principal por ti. Por favor, revisa los datos y completa el resto del formulario para finalizar.', 'insight');
                conversationState.currentAction = null; // Termina el modo de llenado
            }
        }


        function highlightCard(courseId, temporary = false) {
            const card = document.querySelector(`[data-course-id="${courseId}"]`);
            if (card) {
                card.classList.add('highlighted-course');
                if (temporary) {
                    setTimeout(() => card.classList.remove('highlighted-course'), 2000);
                }
            }
        }

        function removeAllHighlights() {
            document.querySelectorAll('.highlighted-course').forEach(card => {
                card.classList.remove('highlighted-course');
            });
        }

        function getAIInsight(course) {
            if (conversationState.currentAction) return; // No interrumpir si ya hay una acción
            if (aiChatWidget.classList.contains('minimized')) {
                aiChatWidget.classList.remove('minimized');
            }
            removeAllHighlights();
            highlightCard(course.id);

            const insights = aiChatLog.querySelectorAll('.insight-bubble');
            insights.forEach(insight => insight.remove());

            appendMessage('ai', `Te recomiendo el curso de <strong>${course.title}</strong>. ¿Deseas saber algo más sobre este curso?`, 'insight');
        }
        
        aiChatHeader.addEventListener('click', () => { aiChatWidget.classList.toggle('minimized'); });
        aiSendBtn.addEventListener('click', (e) => { e.stopPropagation(); if (aiInput.value.trim()) handleAiQuery(aiInput.value.trim()); });
        aiInput.addEventListener('keypress', (e) => { if (e.key === 'Enter' && aiInput.value.trim()) handleAiQuery(aiInput.value.trim()); });
        
        aiVoiceBtn.addEventListener('click', (e) => {
            e.stopPropagation();
            if (!recognition) {
                appendMessage('ai', 'Lo siento, el reconocimiento de voz no es compatible con tu navegador.');
                return;
            }
            if (isListening) {
                recognition.stop();
            } else {
                recognition.start();
            }
        });

        function initAiChat() { appendMessage('ai', '¿Puedo asesorarte? Escríbeme, háblame o mueve el curso por tus intereses.'); }

        document.addEventListener('mousemove', (e) => {
            const courseCard = e.target.closest('[data-course-id]');
            if (courseCard) {
                const courseId = parseInt(courseCard.dataset.courseId);
                if (courseId !== lastHoveredCourseId) {
                    lastHoveredCourseId = courseId;
                    clearTimeout(hoverTimeout);
                    hoverTimeout = setTimeout(() => {
                        const course = courseData.find(c => c.id === courseId);
                        getAIInsight(course);
                    }, 1500);
                }
            } else {
                if (lastHoveredCourseId !== null) {
                   lastHoveredCourseId = null;
                   clearTimeout(hoverTimeout);
                   removeAllHighlights();
                }
            }
        });

        categoryGrid.addEventListener('click', (e) => {
            const categoryCard = e.target.closest('[data-category]');
            if (categoryCard) {
                const category = categoryCard.dataset.category;
                renderCourses(category);
                window.scrollTo({ top: document.getElementById('courses').offsetTop - 80, behavior: 'smooth' });
            }
        });
        courseGrid.addEventListener('click', (e) => {
            const courseCard = e.target.closest('[data-course-id]');
            if (courseCard) { openCourseDetails(parseInt(courseCard.dataset.courseId)); }
        });
        modal.addEventListener('click', (e) => { if (e.target === modal) hideModal(); });

        renderCategories();
        renderCourses();
        initAiChat();
    });
    </script>
</body>
</html>
