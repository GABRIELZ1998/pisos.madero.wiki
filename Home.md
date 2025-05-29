<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Pisos Madero</title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&family=Montserrat:wght@600;700&display=swap" rel="stylesheet">
    <style>
        /* --- Variables de Diseño --- */
        :root {
            --color-primary-text: #FFFFFF; /* Blanco puro para texto principal */
            --color-secondary-text: #D0D0D0; /* Gris claro para texto secundario */
            --color-accent-gold: #FFC300; /* Dorado vibrante para acentos */
            --color-dark-bg: #0A0A0A; /* Fondo casi negro para secciones */
            --glass-bg-light: rgba(255, 255, 255, 0.1); /* Fondo transparente claro para glassmorphism */
            --glass-bg-medium: rgba(255, 255, 255, 0.08); /* Fondo transparente medio */
            --glass-bg-dark: rgba(0, 0, 0, 0.7); /* Fondo oscuro transparente para barras */
            --blur-intensity-light: 8px;
            --blur-intensity-medium: 12px;
            --shadow-light: rgba(0, 0, 0, 0.2);
            --shadow-medium: rgba(0, 0, 0, 0.4);
            --shadow-strong: rgba(0, 0, 0, 0.7);
            --border-subtle: 1px solid rgba(255, 255, 255, 0.1);
            --border-radius-soft: 15px;
            --transition-speed: 0.4s;
            --transition-ease: ease-in-out;

            font-size: 16px; /* Base font size */
        }

        /* --- Reseteo y Estilos Base --- */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body, html {
            height: 100%;
            font-family: 'Poppins', sans-serif; /* Fuente general: Poppins */
            color: var(--color-primary-text);
            overflow: hidden; /* Evita el scroll global */
            -webkit-font-smoothing: antialiased;
            -moz-osx-font-smoothing: grayscale;
        }

        /* --- Carrusel de Fondos de Pantalla --- */
        .background-carousel {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            overflow: hidden;
            z-index: -2; /* Detrás de todo, incluso del overlay */
        }

        .bg-image-slide {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-size: cover;
            background-position: center;
            background-repeat: no-repeat;
            opacity: 0;
            transition: opacity 1.5s ease-in-out; /* Transición más larga para el fondo */
        }

        .bg-image-slide.active {
            opacity: 1;
        }

        /* --- Overlay general para desenfoque y oscuridad del fondo --- */
        .global-overlay {
            position: absolute;
            top: 0;
            left: 0;
            width: 0%;
            height: 100%;
            background: rgba(0, 0, 0, 0.45); /* Oscurece más la imagen de fondo */
            backdrop-filter: blur(var(--blur-intensity-medium)); /* Aplica el desenfoque al fondo */
            -webkit-backdrop-filter: blur(var(--blur-intensity-medium));
            z-index: -1; /* Detrás de todo lo demás */
        }

        /* --- Employee Image --- */
        .employee-image {
            position: fixed;
            left: 0;
            bottom: 85px; /* Altura de la bottom-bar */
            height: calc(100% - 60px - 85px); /* Altura de la ventana - navbar - bottom-bar */
            z-index: 4; /* Entre el overlay y el contenido principal */
            display: flex;
            align-items: flex-end; /* Alinea la imagen a la parte inferior del contenedor */
        }

        .employee-image img {
            height: 100%; /* La imagen llenará la altura disponible */
            width: auto; /* Mantiene la proporción */
            object-fit: contain; /* Asegura que la imagen se vea completa sin distorsión */
            max-width: 100%; /* Para que no se desborde en anchos pequeños */
        }


        /* --- Barra Superior (Navbar) --- */
        .navbar {
            position: fixed;
            top: 0;
            width: 100%;
            height: 60px; /* Altura de la barra superior */
            background: var(--glass-bg-dark); /* Negra con transparencia */
            backdrop-filter: blur(var(--blur-intensity-light)); /* Desenfoque sutil */
            -webkit-backdrop-filter: blur(var(--blur-intensity-light));
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0 4vw; /* Espaciado lateral */
            z-index: 1000; /* Siempre visible arriba */
            box-shadow: 0 3px 15px var(--shadow-strong); /* Sombra para profundidad */
            border-bottom: var(--border-subtle); /* Borde sutil inferior */
        }

        .navbar .logo {
            /* Logo de la empresa (imagen) */
            height: 45px; /* Altura del logo */
            width: auto; /* Mantiene la proporción */
            transition: transform 0.3s ease-in-out; /* Transición suave al pasar el ratón */
        }

        .navbar .logo:hover {
            transform: scale(1.05); /* Pequeño zoom al pasar el ratón */
        }

        .navbar nav ul {
            list-style: none;
            display: flex;
        }

        .navbar nav ul li {
            margin-left: 30px; /* Espacio entre ítems del menú */
        }

        .navbar nav ul li a {
            text-decoration: none;
            color: var(--color-secondary-text); /* Color de texto de los enlaces */
            font-weight: 500;
            font-size: 1em; /* Tamaño de la fuente de los enlaces */
            letter-spacing: 0.5px;
            transition: color var(--transition-speed) var(--transition-ease);
            position: relative;
        }

        /* RE-ACTIVADO: Subrayado de la navbar al pasar el cursor */
        .navbar nav ul li a::after {
            content: '';
            position: absolute;
            width: 0; /* Inicialmente 0 */
            height: 2px;
            background-color: var(--color-accent-gold);
            left: 50%;
            bottom: -5px;
            transform: translateX(-50%);
            transition: width var(--transition-speed) var(--transition-ease); /* Transición activada */
        }

        .navbar nav ul li a:hover {
            color: var(--color-primary-text); /* Color de texto al pasar el ratón */
        }
        
        .navbar nav ul li a:hover::after {
            width: 100%; /* Se expande al 100% al pasar el ratón */
        }

        /* --- Sección Hero (Contenido principal centrado) --- */
        .hero {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            text-align: center;
            z-index: 5;
            width: 90%; /* Ancho responsivo */
            max-width: 800px; /* Ancho máximo */
        }

        .hero h1 {
            font-family: 'Montserrat', sans-serif; /* Fuente moderna para el título principal */
            font-size: 3.8em;
            letter-spacing: 2px;
            text-shadow: 3px 3px 8px var(--shadow-strong);
            margin-bottom: 8px;
            font-weight: 700; /* Negrita para impacto */
        }

        .hero p {
            font-family: 'Poppins', sans-serif; /* Fuente para el subtítulo */
            font-size: 1.4em;
            margin-bottom: 25px;
            color: var(--color-secondary-text);
            text-shadow: 1px 1px 3px var(--shadow-medium);
            font-weight: 300;
        }

        .action-button {
            display: inline-block;
            padding: 13px 35px; /* Relleno del botón */
            background: var(--glass-bg-light); /* Fondo glassmorphism */
            border: var(--border-subtle); /* Borde sutil */
            border-radius: 50px; /* Bordes muy redondeados */
            color: var(--color-primary-text);
            font-size: 1.1em;
            font-weight: 600;
            text-decoration: none;
            backdrop-filter: blur(var(--blur-intensity-light));
            -webkit-backdrop-filter: blur(var(--blur-intensity-light));
            box-shadow: 0 4px 12px var(--shadow-medium);
            transition: all var(--transition-speed) var(--transition-ease);
            cursor: pointer;
        }

        .action-button:hover {
            background: rgba(255, 255, 255, 0.25);
            transform: translateY(-4px) scale(1.04);
            color: var(--color-accent-gold); /* Color dorado al pasar el ratón */
            box-shadow: 0 6px 20px rgba(0, 0, 0, 0.6);
        }

        /* --- Barra Inferior con Opciones (Floating Menu) --- */
        .bottom-bar {
            position: fixed;
            bottom: 0;
            width: 100%;
            height: auto;
            padding: 6px 2vw;
            height: 85px; /* Altura fija para la barra inferior */
            
            background: var(--glass-bg-dark); /* Negra con transparencia */
            backdrop-filter: blur(var(--blur-intensity-light));
            -webkit-backdrop-filter: blur(var(--blur-intensity-light));
            display: flex;
            justify-content: center; /* Centra los items */
            align-items: center;
            z-index: 1000; /* Siempre visible abajo */
            box-shadow: 0 -3px 15px var(--shadow-strong); /* Sombra hacia arriba */
            border-top: var(--border-subtle); /* Borde sutil superior */
            flex-wrap: wrap; /* Permite que los ítems salten de línea */
            gap: 10px; /* Espacio entre los ítems */
        }

        .menu-items-wrapper {
            display: flex;
            flex-wrap: wrap;
            gap: 10px; /* Consistencia con el gap de la bottom-bar */
            justify-content: center; /* Centra los items */
            align-items: center;
            flex-grow: 1; /* Permite que ocupe el espacio disponible */
        }

        .menu-item {
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            background: var(--glass-bg-medium); /* Fondo glassmorphism para los ítems */
            border-radius: var(--border-radius-soft);
            overflow: hidden;
            width: 120px;
            height: 75px; 
            cursor: pointer;
            box-shadow: 0 4px 12px var(--shadow-medium);
            transition: all var(--transition-speed) var(--transition-ease);
            border: var(--border-subtle);
        }

        .menu-item:hover {
            transform: translateY(-8px) scale(1.08); /* Levanta y escala al pasar el ratón */
            box-shadow: 0 8px 20px var(--shadow-strong), 0 0 12px var(--color-accent-gold);
            background: rgba(255, 255, 255, 0.12);
        }

        .menu-item img {
            width: 100%;
            height: 50px; 
            object-fit: cover; /* Ajusta la imagen al contenedor */
            transition: transform var(--transition-speed) var(--transition-ease);
        }

        .menu-item p {
            font-family: 'Poppins', sans-serif; /* Fuente para el texto del ítem */
            margin-top: 5px;
            font-size: 0.85em;
            font-weight: 500;
            color: var(--color-primary-text);
            text-shadow: 1px 1px 2px var(--shadow-light);
            padding-bottom: 5px;
            text-transform: uppercase; /* TEXTO EN MAYÚSCULAS */
            text-align: center; /* Centra el texto */
        }

        /* --- Estilos para el Botón de WhatsApp FLOTANTE --- */
        .whatsapp-fixed-button {
            position: fixed; /* Fijo en la pantalla */
            bottom: 25px; /* Separación desde abajo */
            right: 25px; /* Separación desde la derecha */
            z-index: 9999; /* Por encima de todo */
            
            display: flex;
            flex-direction: column; /* Icono arriba, texto abajo */
            align-items: center;
            justify-content: center;
            text-decoration: none; /* Sin subrayado */
            color: var(--color-primary-text); /* Color del texto */
            font-size: 0.9em;
            font-weight: 600;
            text-shadow: 1px 1px 3px rgba(0,0,0,0.7); /* Sombra para el texto */
            padding: 5px; /* Pequeño padding alrededor del contenido */
            cursor: pointer;

            /* Sin background, sin border, sin shadow para el contenedor */
            transition: transform 0.3s ease-in-out; /* Para efecto al pasar el ratón */
            animation: subtle-heartbeat 2s infinite ease-in-out; /* Animación de latido sutil */
        }

        .whatsapp-fixed-button img {
            width: 110px; /* Tamaño del icono */
            height: 90px;
            border-radius: 50%; /* Para que sea circular, asumiendo una imagen cuadrada */
            object-fit: cover;
            box-shadow: 0 4px 15px rgba(0,0,0,0.0); /* Sombra sutil para que resalte la imagen */
        }

        .whatsapp-fixed-button p {
            margin-top: 5px;
            text-transform: uppercase; /* Asegura que el texto sea mayúsculas */
        }

        .whatsapp-fixed-button:hover {
            transform: scale(1.08); /* Ligeramente más grande al pasar el ratón */
        }

        /* Keyframes para la animación de latido sutil */
        @keyframes subtle-heartbeat {
            0% { transform: scale(1); }
            50% { transform: scale(1.09); } /* Ligeramente más grande */
            100% { transform: scale(1); }
        }

        /* --- Sección de Detalle del Servicio (Nueva 'Pared') --- */
        .service-detail-section,
        .contact-modal-section { /* Aplica estilos comunes para el overlay */
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.8); /* Fondo oscuro transparente para el overlay */
            backdrop-filter: blur(var(--blur-intensity-medium)); /* Desenfoque del fondo */
            -webkit-backdrop-filter: blur(var(--blur-intensity-medium));
            z-index: 1001; /* Por encima de todo lo demás (pero debajo del botón de WhatsApp) */
            display: flex;
            justify-content: center;
            align-items: center;
            opacity: 0; /* Inicialmente oculto */
            visibility: hidden; /* Inicialmente oculto */
            transition: opacity var(--transition-speed) var(--transition-ease), visibility var(--transition-speed) var(--transition-ease);
        }

        .service-detail-section.active,
        .contact-modal-section.active {
            opacity: 1; /* Visible cuando está activo */
            visibility: visible;
        }

        .detail-content-wrapper,
        .contact-content-wrapper { /* Aplica estilos comunes para el contenedor */
            display: flex;
            width: 80%; /* Ancho del contenedor principal */
            height: 70%; /* Altura del contenedor principal */
            background: var(--glass-bg-light); /* Fondo glassmorphism para el contenedor */
            border-radius: var(--border-radius-soft);
            box-shadow: 0 10px 30px var(--shadow-strong);
            border: var(--border-subtle);
            overflow: hidden; /* Para contener bien el carrusel */
            transform: scale(0.9); /* Efecto de entrada/salida */
            opacity: 0;
            transition: transform var(--transition-speed) var(--transition-ease), opacity var(--transition-speed) var(--transition-ease);
        }

        .service-detail-section.active .detail-content-wrapper,
        .contact-modal-section.active .contact-content-wrapper {
            transform: scale(1); /* Escala normal al activarse */
            opacity: 1;
        }

        .detail-left {
            flex: 1; /* Ocupa la mitad izquierda */
            padding: 30px;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: flex-start; /* Alinea el texto a la izquierda */
            border-right: var(--border-subtle); /* Separador visual */
        }

        .detail-left h2,
        .contact-content-wrapper h2 {
            font-family: 'Montserrat', sans-serif; /* Misma fuente que el título principal */
            font-size: 2.5em;
            color: var(--color-primary-text);
            margin-bottom: 20px;
            text-shadow: 1px 1px 3px var(--shadow-medium);
        }

        .detail-left p {
            font-family: 'Poppins', sans-serif;
            font-size: 1.1em;
            color: var(--color-secondary-text);
            line-height: 1.6;
            text-align: left;
        }

        .detail-right {
            flex: 1; /* Ocupa la mitad derecha */
            overflow: hidden; /* Importante para el carrusel */
            position: relative;
        }

        /* Carrusel de imágenes */
        .carousel-container {
            width: 100%;
            height: 100%;
            position: relative;
            overflow: hidden;
            display: flex; /* Añadido para ayudar a centrar o alinear la imagen */
            justify-content: center; /* Centra la imagen horizontalmente si es más pequeña */
            align-items: center; /* Centra la imagen verticalmente si es más pequeña */
        }

        .carousel-track {
            display: flex;
            height: 100%;
            transition: transform 0.8s ease-in-out; /* Transición suave para el deslizamiento */
            /* El width de carousel-track se establecerá dinámicamente en JS */
        }

        .carousel-slide {
            width: 100%; /* Cada slide ocupa el 100% del contenedor visible */
            height: 100%;
            flex-shrink: 0; /* Evita que las imágenes se encojan */
            display: flex; /* Añadido para centrar la imagen dentro del slide */
            justify-content: center;
            align-items: center;
        }

        .carousel-slide img {
            width: 100%; /* La imagen intentará llenar el ancho de su slide */
            height: 100%; /* La imagen intentará llenar la altura de su slide */
            object-fit: cover; /* Hace zoom para cubrir todo el espacio, sin dejar barras negras */
            display: block; /* Para evitar espacios no deseados */
            max-width: 100%;
            max-height: 100%;
        }

        /* Botón de cerrar para la sección de detalle (X) */
        .close-button {
            position: absolute;
            top: 20px;
            right: 20px;
            background: rgba(255, 255, 255, 0.2);
            border: var(--border-subtle);
            border-radius: 50%;
            width: 40px;
            height: 40px;
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 1.5em;
            color: var(--color-primary-text);
            cursor: pointer;
            z-index: 10; /* Asegurar que esté por encima del contenido */
            transition: background 0.3s ease-in-out, transform 0.3s ease-in-out;
        }

        .close-button:hover {
            background: rgba(255, 255, 255, 0.4);
            transform: rotate(90deg);
        }

        /* Styles for Contact Modal */
        .contact-content-wrapper {
            flex-direction: column;
            justify-content: center;
            align-items: center;
            padding: 30px;
            text-align: center;
            height: auto; /* Altura auto para adaptarse al contenido */
            max-height: 80%; /* Máxima altura para evitar desbordamiento */
            width: 50%; /* Ancho adecuado para el modal de contacto */
            max-width: 500px;
        }

        .contact-info p {
            font-family: 'Poppins', sans-serif;
            font-size: 1.2em;
            color: var(--color-secondary-text);
            margin-bottom: 10px;
            line-height: 1.6;
        }
        .contact-info a {
            color: var(--color-accent-gold);
            text-decoration: none;
            transition: color 0.3s ease-in-out;
        }
        .contact-info a:hover {
            color: var(--color-primary-text);
        }

        /* --- Responsive Design --- */
        @media(max-width: 1024px) {
            :root { font-size: 15px; }
            .navbar { height: 55px; padding: 0 3.5vw; }
            .navbar .logo { height: 40px; }
            .navbar nav ul li { margin-left: 25px; font-size: 0.95em; }
            .hero h1 { font-size: 3.3em; }
            .hero p { font-size: 1.2em; }
            .action-button { padding: 10px 30px; font-size: 1em; }
            .bottom-bar { padding: 6px 3vw; gap: 10px; height: 75px; } /* Ajuste de altura */
            .menu-item { width: 110px; height: 70px; }
            .menu-item img { height: 45px; }
            .menu-item p { font-size: 0.8em; }

            .detail-content-wrapper { width: 90%; height: 80%; }
            .detail-left h2 { font-size: 2em; }
            .detail-left p { font-size: 1em; }
            .close-button { width: 35px; height: 35px; font-size: 1.3em; top: 15px; right: 15px; }

            .whatsapp-fixed-button { bottom: 20px; right: 20px; }
            .whatsapp-fixed-button img { width: 55px; height: 55px; }

            .employee-image { bottom: 75px; height: calc(100% - 55px - 75px); } /* Ajuste alturas */
            .contact-content-wrapper { width: 60%; }
        }

        @media(max-width: 768px) {
            :root { font-size: 14px; }
            .navbar { height: 48px; padding: 0 2.5vw; }
            .navbar .logo { display: none; } /* Oculta el logo en pantallas pequeñas si no hay espacio */
            .navbar nav { display: none; }
            .hero h1 { font-size: 2.5em; }
            .hero p { font-size: 1.1em; margin-bottom: 18px; }
            .action-button { padding: 9px 28px; font-size: 0.85em; }
            .bottom-bar { padding: 4px 2.5vw; gap: 8px; height: 65px; } /* Ajuste de altura */
            .menu-item { width: 90px; height: 65px; }
            .menu-item img { height: 40px; }
            .menu-item p { font-size: 0.7em; }

            .detail-content-wrapper {
                flex-direction: column; /* Coloca la descripción encima del carrusel */
                width: 95%;
                height: 90%; /* Ocupa más altura en móviles */
                overflow-y: auto; /* Permite scroll si el contenido es largo */
            }
            .detail-left {
                border-right: none;
                border-bottom: var(--border-subtle); /* Borde inferior */
                padding: 20px;
                flex: none; /* Eliminar flex-grow para dejar que el contenido defina la altura */
            }
            .detail-left h2 { font-size: 1.8em; margin-bottom: 15px; }
            .detail-left p { font-size: 0.95em; }
            .detail-right {
                flex: none; /* Eliminar flex-grow */
                height: 50%; /* Altura fija para el carrusel en móvil */
                min-height: 200px; /* Asegurar un mínimo */
            }
            .close-button { width: 30px; height: 30px; font-size: 1.2em; top: 10px; right: 10px; }

            .whatsapp-fixed-button { bottom: 15px; right: 15px; }
            .whatsapp-fixed-button img { width: 50px; height: 50px; }
            .whatsapp-fixed-button p { font-size: 0.8em; }

            .employee-image { bottom: 65px; height: calc(100% - 48px - 65px); } /* Ajuste alturas */
            .contact-content-wrapper { width: 80%; padding: 20px; }
            .contact-info p { font-size: 1.1em; }
            .contact-content-wrapper h2 { font-size: 2em; }
        }

        @media(max-width: 480px) {
            :root { font-size: 12px; }
            .navbar { height: 40px; padding: 0 2vw; }
            .hero h1 { font-size: 2em; }
            .hero p { font-size: 0.9em; margin-bottom: 12px; }
            .action-button { padding: 7px 20px; font-size: 0.75em; }
            .bottom-bar { padding: 2px 2vw; gap: 4px; height: 55px; } /* Ajuste de altura */
            .menu-item { width: 65px; height: 55px; border-radius: 8px; }
            .menu-item img { height: 35px; border-radius: 6px; }
            .menu-item p { font-size: 0.6em; }

            .detail-left { padding: 15px; }
            .detail-left h2 { font-size: 1.5em; margin-bottom: 10px; }
            .detail-left p { font-size: 0.85em; }
            .detail-right { min-height: 150px; }

            .whatsapp-fixed-button { bottom: 10px; right: 10px; }
            .whatsapp-fixed-button img { width: 45px; height: 45px; }
            .whatsapp-fixed-button p { font-size: 0.7em; margin-top: 3px; }

            .employee-image { bottom: 55px; height: calc(100% - 40px - 55px); } /* Ajuste alturas */
            .contact-content-wrapper { width: 90%; padding: 15px; }
            .contact-info p { font-size: 1em; }
            .contact-content-wrapper h2 { font-size: 1.5em; }
        }
    </style>
</head>
<body>
    <div class="background-carousel" id="background-carousel">
        </div>

    <div class="employee-image">
        <img src="https://lh3.googleusercontent.com/d/1Nkpl3Vz_KcCzvcvWzVYzhWK6o1ltvnCx" alt="Empleado Pisos Madero">
    </div>

    <div class="global-overlay"></div>

    <div class="navbar">
        <img src="https://lh3.googleusercontent.com/d/1sPUrf6DF7_jUgrowVkuQMTFh5b3DRw8S" alt="Pisos Madero Logo" class="logo">
        <nav>
            <ul>
                <li><a href="#inicio">Inicio</a></li>
                <li><a href="#servicios">Servicios</a></li>
                <li><a href="#" id="contact-nav-link">Contacto</a></li>
            </ul>
        </nav>
    </div>

    <div class="hero">
        <h1>PISOS MADERO</h1>
        <p>Pulidos - Plastificados - Hidrolaqueados</p>
        <a href="https://wa.me/541154961754" target="_blank" class="action-button">¡COTIZA AHORA!</a>
    </div>

    <div class="bottom-bar">
        <div class="menu-items-wrapper">
            <div class="menu-item" data-service="pulido">
                <img src="https://lh3.googleusercontent.com/d/1y-XgK0PvzrlmQ4R_1Fyz7UPTGsid-sWc" alt="Pulido">
                <p>Pulido</p>
            </div>
            <div class="menu-item" data-service="plastificado">
                <img src="https://lh3.googleusercontent.com/d/1sJCAV7NcJZwKM9-TxlRrHW9GReoYNRz9" alt="Plastificado">
                <p>Plastificado</p>
            </div>
            <div class="menu-item" data-service="hidrolaqueado">
                <img src="https://lh3.googleusercontent.com/d/18BW05SquPPVjEQjM-GFX4OQisi2Op5F5" alt="Hidrolaqueado">
                <p>Hidrolaqueado</p>
            </div>
            <div class="menu-item" data-service="reparaciones">
                <img src="https://lh3.googleusercontent.com/d/19JHaERTch-jnjr-_4Fp21NbIUf73r2K2" alt="Reparaciones">
                <p>Reparaciones</p>
            </div>
            <div class="menu-item" data-service="restauraciones">
                <img src="https://wallpapers.com/images/high/home-interior-pictures-1200-x-900-riyc6l8vpm121edc.webp" alt="Restauraciones">
                <p>Restauraciones</p>
            </div>
            <div class="menu-item" data-service="FLOTANTES">
                <img src="https://lh3.googleusercontent.com/d/1yPdqpKRPRl_Q-UrbFNvz1E8_ezj-_USL" alt="FLOTANTES">
                <p>FLOTANTES</p>
            </div>
        </div>
    </div>

    <a href="https://wa.me/541154961754" target="_blank" class="whatsapp-fixed-button">
        <img src="https://lh3.googleusercontent.com/d/1zJ66NOG58Nt80RkMo82Fl7PZpaO0QrdM" alt="WhatsApp Icon">
        <p>WhatsApp</p>
    </a>

    <div class="service-detail-section">
        <div class="detail-content-wrapper">
            <div class="close-button">×</div> <div class="detail-left">
                <h2 id="detail-title"></h2>
                <p id="detail-description"></p>
            </div>

            <div class="detail-right">
                <div class="carousel-container">
                    <div class="carousel-track" id="carousel-track">
                        </div>
                </div>
            </div>
        </div>
    </div>

    <div class="contact-modal-section">
        <div class="contact-content-wrapper">
            <div class="close-button" id="contact-close-button">×</div>
            <h2>CONTACTO</h2>
            <div class="contact-info">
                <p><strong>Dirección:</strong> Las Flores 360, Wilde</p>
                <p><strong>WhatsApp:</strong> <a href="https://wa.me/541154961754" target="_blank">11 5496 1754</a></p>
                <p><strong>Email:</strong> <a href="mailto:PISOSMADEROS@GMAIL.COM">PISOSMADEROS@GMAIL.COM</a></p>
                <p><strong>Instagram:</strong> <a href="https://instagram.com/pisosmadero" target="_blank">@PISOSMADERO</a></p>
            </div>
        </div>
    </div>

    <script>
        // --- Objeto con los Detalles de cada Servicio ---
        // IMPORTANTE: Modifica este objeto para personalizar el contenido de cada servicio.
        // Cada clave (ej. 'pulido') debe coincidir con el 'data-service' de los menu-item.
        const serviceDetails = {
            pulido: {
                title: "PULIDO PROFESIONAL DE PISOS", // TEXTO EN MAYÚSCULAS
                description: "Devolvemos el brillo original a tus pisos de madera mediante técnicas de pulido avanzadas, eliminando imperfecciones y preparando la superficie para un acabado duradero.",
                images: [
                    'https://lh3.googleusercontent.com/d/1y-XgK0PvzrlmQ4R_1Fyz7UPTGsid-sWc',
                    'https://lh3.googleusercontent.com/d/1I3YssR9_Z8GJeku9CmYWSBwMgG-dimie',
                    'https://lh3.googleusercontent.com/d/1qbANfpQpatEsh1krEwAIHGGqfr9rL00r'
                ]
            },
            plastificado: {
                title: "PLASTIFICADO DE ALTA RESISTENCIA", // TEXTO EN MAYÚSCULAS
                description: "Protege tus pisos de madera con nuestro servicio de plastificado. Una capa resistente que soporta el alto tránsito, la humedad y el desgaste, manteniendo la belleza de tu hogar por años.",
                images: [
                    'https://lh3.googleusercontent.com/d/1ILPI00XEzSs5SOw3ZgmrQCZ9c8EsKUkM',
                    'https://lh3.googleusercontent.com/d/159Y1r_EhJ2XCXZqRmdDd4VW4CkmiRvqD',
                    'https://lh3.googleusercontent.com/d/17IRHt6vm4TSB_soeeDrCcayL2UX0fWwC'
                ]
            },
            hidrolaqueado: {
                title: "HIDROLAQUEADO ECOLÓGICO Y DURADERO", // TEXTO EN MAYÚSCULAS
                description: "Ofrecemos hidrolaqueado con productos a base de agua, amigables con el medio ambiente y de secado rápido. Ideal para un acabado natural y una protección superior sin olores fuertes.",
                images: [
                    'https://lh3.googleusercontent.com/d/1iwpoBpL6lvcJnngSBIkeKIpiYVTh4hK-',
                    'https://lh3.googleusercontent.com/d/1SGm1Hjq-mGz-O_gWVBR2-NJmbQQwm9Of',
                    'https://lh3.googleusercontent.com/d/1PV9Tcl5pCliuEXH6x0MKrGFYbIXY6QSh'
                ]
            },
            reparaciones: {
                title: "REPARACIÓN INTEGRAL DE PISOS", // TEXTO EN MAYÚSCULAS
                description: "Solucionamos cualquier daño en tus pisos de madera: rayones profundos, abolladuras, piezas sueltas o rotas. Devolvemos la integridad y estética original a tus superficies.",
                images: [
                    'https://lh3.googleusercontent.com/d/1rUHACD523axPpjLw7EfRWiJt54FiVc5Q',
                    'https://lh3.googleusercontent.com/d/19JHaERTch-jnjr-_4Fp21NbIUf73r2K2',
                    'https://lh3.googleusercontent.com/d/1f0jg0Vmgh98cFA4TczTQQvMlPPPQx0_1'
                ]
            },
            restauraciones: {
                title: "RESTAURACIÓN DE PISOS ANTIGUOS", // TEXTO EN MAYÚSCULAS
                description: "Especialistas en la restauración de pisos de madera antiguos. Recuperamos la historia y el encanto de tus superficies, combinando técnicas tradicionales con acabados modernos.",
                images: [
                    'https://lh3.googleusercontent.com/d/1bWIbV-PEYoniKdqTnckU3dl1xaIjLjsp',
                    'https://lh3.googleusercontent.com/d/1bWIbV-PEYoniKdqTnckU3dl1xaIjLjsp',
                    'https://lh3.googleusercontent.com/d/1bWIbV-PEYoniKdqTnckU3dl1xaIjLjsp'
                ]
            },
            FLOTANTES: {
                title: "PISOS VINÍLICOS SPC ALTO TRÁNSITO", // TEXTO EN MAYÚSCULAS
                description: "Pisos vinílicos SPC de alto tránsito, resistentes al agua y la humedad. Cuentan con 5 mm de espesor más 1 mm de manta acústica integrada. Su sistema clic permite una instalación rápida y flotante, sin adhesivos ni obras. Ideales para uso residencial y comercial.",
                images: [
                    'https://lh3.googleusercontent.com/d/1M9u99jNJ8Uck3djVa6QnPjrgFWzlRC33',
                    'https://lh3.googleusercontent.com/d/1yPdqpKRPRl_Q-UrbFNvz1E8_ezj-_USL',
                    'https://lh3.googleusercontent.com/d/1Brca34wdprfBLEnnN1IldU-wJwSWDfTp'
                ]
            }
        };

        // --- Fondos de Pantalla para el Carrusel de Fondo ---
        // ¡IMPORTANTE: CAMBIA ESTAS URLs por tus propias imágenes de fondo!
        const backgroundImages = [
            'https://lh3.googleusercontent.com/d/1LMC3dBXKJUsEdZ5sDXYeDht2QWHkIUuO', // Tu imagen actual
            'https://lh3.googleusercontent.com/d/1OHeJ-3fexrv5As9qP1s-bDS_nWIqAUoC', // Reemplaza con tus otras imágenes
            'https://lh3.googleusercontent.com/d/1y8cO6qiWzHt3EH6MunCQXQGYMqiA4XIs',
            'https://lh3.googleusercontent.com/d/1XYJ4BfaIFrnL-U8G3KE-jTI0ijYG98pY'
        ];

        // --- Contact Details for Modal ---
        const contactDetails = {
            address: "Las Flores 360, Wilde",
            whatsapp: "11 5496 1754",
            whatsappLink: "https://wa.me/541154961754",
            email: "PISOSMADEROS@GMAIL.COM",
            instagram: "@PISOSMADERO",
            instagramLink: "https://instagram.com/pisosmadero"
        };


        // --- Elementos del DOM ---
        const serviceDetailSection = document.querySelector('.service-detail-section');
        const detailContentWrapper = document.querySelector('.detail-content-wrapper'); // Para cerrar al hacer clic fuera
        const closeButton = document.querySelector('.close-button'); // Botón de cerrar de la ventana de detalle
        const detailTitle = document.getElementById('detail-title');
        const detailDescription = document.getElementById('detail-description');
        const carouselTrack = document.getElementById('carousel-track');
        const menuItems = document.querySelectorAll('.menu-item[data-service]'); // Selecciona solo los items de servicio
        const backgroundCarousel = document.getElementById('background-carousel');

        const contactNavLink = document.getElementById('contact-nav-link');
        const contactModalSection = document.querySelector('.contact-modal-section');
        const contactCloseButton = document.getElementById('contact-close-button');
        const contactContentWrapper = document.querySelector('.contact-modal-section .contact-content-wrapper');

        let carouselInterval; // Variable para almacenar el intervalo del carrusel de servicio
        let bgCarouselInterval; // Variable para almacenar el intervalo del carrusel de fondos
        let currentBgIndex = 0; // Índice de la imagen de fondo actual

        // --- Funciones para el Carrusel de Fondos ---
        function loadBackgroundImages() {
            backgroundImages.forEach((url, index) => {
                const slide = document.createElement('div');
                slide.classList.add('bg-image-slide');
                slide.style.backgroundImage = `url('${url}')`;
                if (index === 0) {
                    slide.classList.add('active'); // Activa la primera imagen al inicio
                }
                backgroundCarousel.appendChild(slide);
            });
        }

        function startBackgroundCarousel() {
            const slides = document.querySelectorAll('.bg-image-slide');
            if (slides.length <= 1) return; // No iniciar si solo hay una o ninguna imagen

            clearInterval(bgCarouselInterval); // Limpiar cualquier intervalo anterior
            bgCarouselInterval = setInterval(() => {
                slides[currentBgIndex].classList.remove('active');
                currentBgIndex = (currentBgIndex + 1) % slides.length;
                slides[currentBgIndex].classList.add('active');
            }, 6000); // Cambia de fondo cada 6 segundos (ajusta este valor si quieres que sea más rápido/lento)
        }

        // --- Función para iniciar el carrusel de la ventana de detalle ---
        function startCarousel(images) {
            // Limpiar slides anteriores
            carouselTrack.innerHTML = '';
            
            const totalSlides = images.length;
            carouselTrack.style.width = `${totalSlides * 100}%`; 

            images.forEach(src => {
                const slide = document.createElement('div');
                slide.classList.add('carousel-slide');
                const img = document.createElement('img');
                img.src = src;
                slide.appendChild(img);
                carouselTrack.appendChild(slide);
            });

            carouselTrack.style.transform = 'translateX(0)';
            let slideIndex = 0;
            
            clearInterval(carouselInterval);

            if (totalSlides > 1) {
                carouselInterval = setInterval(() => {
                    slideIndex++;
                    if (slideIndex >= totalSlides) {
                        slideIndex = 0;
                    }
                    carouselTrack.style.transform = `translateX(-${slideIndex * 100}%)`;
                }, 3000); // Cambia de imagen cada 3 segundos
            } else {
                carouselTrack.style.transform = 'translateX(0)';
            }
        }

        // --- Función para abrir la sección de detalle ---
        function openServiceDetail(serviceKey) {
            const detail = serviceDetails[serviceKey];
            if (detail) {
                detailTitle.textContent = detail.title;
                detailDescription.textContent = detail.description;
                startCarousel(detail.images);
                serviceDetailSection.classList.add('active');
                document.body.style.overflow = 'hidden';
            }
        }

        // --- Función para cerrar la sección de detalle ---
        function closeServiceDetail() {
            serviceDetailSection.classList.remove('active');
            document.body.style.overflow = '';
            clearInterval(carouselInterval); // Detiene el carrusel de servicio
        }

        // --- Función para abrir el modal de contacto ---
        function openContactModal() {
            const contactInfoDiv = contactModalSection.querySelector('.contact-info');
            contactInfoDiv.innerHTML = `
                <p><strong>Dirección:</strong> ${contactDetails.address}</p>
                <p><strong>WhatsApp:</strong> <a href="${contactDetails.whatsappLink}" target="_blank">${contactDetails.whatsapp}</a></p>
                <p><strong>Email:</strong> <a href="mailto:${contactDetails.email}">${contactDetails.email}</a></p>
                <p><strong>Instagram:</strong> <a href="${contactDetails.instagramLink}" target="_blank">${contactDetails.instagram}</a></p>
            `;
            contactModalSection.classList.add('active');
            document.body.style.overflow = 'hidden';
        }

        // --- Función para cerrar el modal de contacto ---
        function closeContactModal() {
            contactModalSection.classList.remove('active');
            document.body.style.overflow = '';
        }

        // --- Event Listeners ---

        // Evento para los ítems del menú inferior
        menuItems.forEach(item => {
            item.addEventListener('click', () => {
                const serviceKey = item.dataset.service;
                openServiceDetail(serviceKey);
            });
        });

        // Evento para el botón de cerrar (la 'X') del detalle de servicio
        closeButton.addEventListener('click', closeServiceDetail);

        // Evento para cerrar el detalle de servicio al hacer clic fuera de la ventana de detalle
        serviceDetailSection.addEventListener('click', (event) => {
            if (!detailContentWrapper.contains(event.target)) {
                closeServiceDetail();
            }
        });

        // Evento para el enlace de contacto en la navbar
        contactNavLink.addEventListener('click', (event) => {
            event.preventDefault(); // Evita que el enlace salte a un ancla
            openContactModal();
        });

        // Evento para el botón de cerrar del modal de contacto
        contactCloseButton.addEventListener('click', closeContactModal);

        // Evento para cerrar el modal de contacto al hacer clic fuera
        contactModalSection.addEventListener('click', (event) => {
            if (!contactContentWrapper.contains(event.target)) {
                closeContactModal();
            }
        });

        // Evento para cerrar al presionar ESC en cualquier modal
        document.addEventListener('keydown', (event) => {
            if (event.key === 'Escape') {
                if (serviceDetailSection.classList.contains('active')) {
                    closeServiceDetail();
                }
                if (contactModalSection.classList.contains('active')) {
                    closeContactModal();
                }
            }
        });

        // Cargar y iniciar el carrusel de fondos al cargar la página
        document.addEventListener('DOMContentLoaded', () => {
            loadBackgroundImages();
            startBackgroundCarousel();
        });
    </script>
</body>
</html>
