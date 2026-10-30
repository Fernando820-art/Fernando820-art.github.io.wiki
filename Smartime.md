Welcome to the Fernando820-art.github.io wiki!

<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mi Página Web</title>

    <style>
        /* CONFIGURACIÓN GENERAL */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background: #0d1117;
            color: white;
        }

        /* BARRA DE NAVEGACIÓN */
        header {
            background: #161b22;
            padding: 20px 8%;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        header h1 {
            color: #58a6ff;
            font-size: 25px;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin-left: 20px;
            transition: 0.3s;
        }

        nav a:hover {
            color: #58a6ff;
        }

        /* SECCIÓN PRINCIPAL */
        .inicio {
            min-height: 85vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 30px;
        }

        .inicio h2 {
            font-size: 48px;
            margin-bottom: 20px;
        }

        .inicio span {
            color: #58a6ff;
        }

        .inicio p {
            color: #c9d1d9;
            font-size: 18px;
            max-width: 600px;
            line-height: 1.6;
        }

        /* BOTÓN */
        .boton {
            display: inline-block;
            margin-top: 30px;
            padding: 14px 30px;
            background: #238636;
            color: white;
            text-decoration: none;
            border-radius: 8px;
            transition: 0.3s;
        }

        .boton:hover {
            background: #2ea043;
            transform: scale(1.05);
        }

        /* TARJETAS */
        .proyectos {
            padding: 60px 8%;
            text-align: center;
        }

        .proyectos h2 {
            margin-bottom: 35px;
            color: #58a6ff;
        }

        .contenedor {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 25px;
        }

        .tarjeta {
            background: #161b22;
            border: 1px solid #30363d;
            padding: 30px;
            border-radius: 12px;
            width: 280px;
            transition: 0.3s;
        }

        .tarjeta:hover {
            transform: translateY(-8px);
            border-color: #58a6ff;
        }

        .tarjeta h3 {
            margin-bottom: 15px;
            color: #58a6ff;
        }

        .tarjeta p {
            color: #c9d1d9;
            line-height: 1.5;
        }

        /* PIE DE PÁGINA */
        footer {
            background: #161b22;
            text-align: center;
            padding: 25px;
            color: #8b949e;
        }

        /* ADAPTACIÓN A MÓVILES */
        @media (max-width: 600px) {
            header {
                flex-direction: column;
                gap: 15px;
            }

            nav a {
                margin: 0 7px;
            }

            .inicio h2 {
                font-size: 34px;
            }
        }
    </style>
</head>

<body>

    <header>
        <h1>MiWeb</h1>

        <nav>
            <a href="#inicio">Inicio</a>
            <a href="#proyectos">Proyectos</a>
            <a href="#contacto">Contacto</a>
        </nav>
    </header>

    <section class="inicio" id="inicio">
        <h2>Bienvenido a <span>Mi Página</span></h2>

        <p>
            Este es mi espacio digital.
            Aquí podrás conocer mis proyectos,
            diseños y trabajos de desarrollo web.
        </p>

        <a href="#proyectos" class="boton">
            Ver proyectos
        </a>
    </section>

    <section class="proyectos" id="proyectos">
        <h2>Mis proyectos</h2>

        <div class="contenedor">

            <div class="tarjeta">
                <h3>Proyecto 1</h3>
                <p>Diseño de una página web moderna utilizando HTML y CSS.</p>
            </div>

            <div class="tarjeta">
                <h3>Proyecto 2</h3>
                <p>Desarrollo de una interfaz adaptable a dispositivos móviles.</p>
            </div>

            <div class="tarjeta">
                <h3>Proyecto 3</h3>
                <p>Creación de diseños creativos y profesionales.</p>
            </div>

        </div>
    </section>

    <footer id="contacto">
        <p>© 2026 MiWeb | Creado con HTML y CSS</p>
    </footer>

</body>
</html>
