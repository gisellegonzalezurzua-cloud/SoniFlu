<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Conciencia Fonológica - Juego Educativo</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
            min-height: 100vh;
            padding: 20px;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .container {
            max-width: 900px;
            width: 100%;
        }

        header {
            text-align: center;
            margin-bottom: 30px;
            color: #2c3e50;
        }

        h1 {
            font-size: 2.5em;
            margin-bottom: 10px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.1);
        }

        .subtitle {
            font-size: 1.1em;
            color: #555;
            margin-bottom: 20px;
        }

        .menu-principal {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 15px;
            margin-bottom: 30px;
        }

        .btn-nivel {
            padding: 20px;
            border: none;
            border-radius: 15px;
            font-size: 1em;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s ease;
            color: white;
            text-shadow: 1px 1px 2px rgba(0,0,0,0.2);
            box-shadow: 0 4px 8px rgba(0,0,0,0.2);
        }

        .btn-nivel:hover {
            transform: translateY(-5px);
            box-shadow: 0 6px 12px rgba(0,0,0,0.3);
        }

        .btn-lexico {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        }

        .btn-silabico {
            background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
        }

        .btn-rimas {
            background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
        }

        .btn-completar {
            background: linear-gradient(135deg, #f39c12 0%, #e74c3c 100%);
        }

        .btn-fonetico {
            background: linear-gradient(135deg, #43e97b 0%, #38f9d7 100%);
        }

        .game-screen {
            display: none;
            background: white;
            border-radius: 20px;
            padding: 30px;
            box-shadow: 0 8px 16px rgba(0,0,0,0.15);
        }

        .game-screen.active {
            display: block;
        }

        .timer-display {
            position: absolute;
            top: 20px;
            right: 20px;
            font-size: 1.5em;
            font-weight: bold;
            color: #e74c3c;
            background: rgba(255,255,255,0.9);
            padding: 10px 20px;
            border-radius: 10px;
            min-width: 80px;
            text-align: center;
        }

        .score-display {
            position: absolute;
            top: 20px;
            left: 20px;
            font-size: 1.2em;
            font-weight: bold;
            color: #27ae60;
            background: rgba(255,255,255,0.9);
            padding: 10px 20px;
            border-radius: 10px;
        }

        .header-game {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 30px;
            padding-bottom: 20px;
            border-bottom: 3px solid #ecf0f1;
        }

        .title-game {
            font-size: 2em;
            color: #2c3e50;
            flex: 1;
        }

        .game-content {
            text-align: center;
            margin-bottom: 30px;
        }

        .instruccion {
            font-size: 1.1em;
            color: #555;
            margin-bottom: 20px;
            padding: 15px;
            background: #ecf0f1;
            border-radius: 10px;
            border-left: 5px solid #3498db;
        }

        .palabra-principal {
            font-size: 2.5em;
            font-weight: bold;
            color: #2980b9;
            margin: 30px 0;
            padding: 20px;
            background: #ebf5fb;
            border-radius: 15px;
            min-height: 80px;
            display: flex;
            align-items: center;
            justify-content: center;
            animation: fadeIn 0.5s ease;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: scale(0.9); }
            to { opacity: 1; transform: scale(1); }
        }

        .opciones {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 15px;
            margin: 30px 0;
        }

        .opcion {
            padding: 20px;
            font-size: 1.2em;
            border: 3px solid #bdc3c7;
            border-radius: 15px;
            background: white;
            cursor: pointer;
            transition: all 0.3s ease;
            font-weight: bold;
            color: #2c3e50;
        }

        .opcion:hover {
            border-color: #3498db;
            background: #ebf5fb;
            transform: scale(1.05);
        }

        .opcion.seleccionada {
            background: #2ecc71;
            color: white;
            border-color: #27ae60;
        }

        .opcion.incorrecta {
            background: #e74c3c;
            color: white;
            border-color: #c0392b;
        }

        .botones-control {
            display: flex;
            gap: 15px;
            justify-content: center;
            margin-top: 30px;
        }

        button {
            padding: 15px 30px;
            font-size: 1em;
            border: none;
            border-radius: 10px;
            cursor: pointer;
            font-weight: bold;
            transition: all 0.3s ease;
        }

        .btn-siguiente {
            background: #3498db;
            color: white;
        }

        .btn-siguiente:hover {
            background: #2980b9;
            transform: translateY(-2px);
        }

        .btn-volver {
            background: #95a5a6;
            color: white;
        }

        .btn-volver:hover {
            background: #7f8c8d;
        }

        .feedback {
            font-size: 1.3em;
            font-weight: bold;
            margin: 20px 0;
            padding: 20px;
            border-radius: 10px;
            min-height: 40px;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .feedback.correcto {
            background: #d5f4e6;
            color: #27ae60;
        }

        .feedback.incorrecto {
            background: #fadbd8;
            color: #c0392b;
        }

        .resultado-final {
            text-align: center;
            padding: 40px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border-radius: 15px;
            margin-top: 30px;
        }

        .puntuacion {
            font-size: 3em;
            font-weight: bold;
            margin: 20px 0;
        }

        .emoji {
            font-size: 2em;
            margin: 10px 0;
        }

        @media (max-width: 768px) {
            .opciones {
                grid-template-columns: 1fr;
            }

            h1 {
                font-size: 1.8em;
            }

            .palabra-principal {
                font-size: 1.8em;
            }
        }

        .audio-control {
            position: fixed;
            bottom: 20px;
            right: 20px;
            z-index: 1000;
        }

        .btn-audio {
            background: rgba(255, 255, 255, 0.9);
            border: none;
            padding: 15px 20px;
            border-radius: 50%;
            width: 60px;
            height: 60px;
            font-size: 1.5em;
            cursor: pointer;
            box-shadow: 0 4px 8px rgba(0,0,0,0.2);
            transition: all 0.3s ease;
        }

        .btn-audio:hover {
            transform: scale(1.1);
            box-shadow: 0 6px 12px rgba(0,0,0,0.3);
        }

        .nivel-contador {
            position: absolute;
            top: 100px;
            left: 20px;
            font-size: 1em;
            font-weight: bold;
            color: #555;
            background: rgba(255,255,255,0.9);
            padding: 10px 20px;
            border-radius: 10px;
        }

        .timer-control {
            position: absolute;
            top: 80px;
            right: 20px;
            background: rgba(255,255,255,0.95);
            padding: 15px;
            border-radius: 10px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.1);
            display: flex;
            gap: 10px;
            align-items: center;
            z-index: 100;
        }

        .timer-control button {
            padding: 8px 12px;
            font-size: 0.9em;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-weight: bold;
            transition: all 0.3s ease;
        }

        .btn-tiempo-menos {
            background: #e74c3c;
            color: white;
        }

        .btn-tiempo-menos:hover {
            background: #c0392b;
            transform: scale(1.05);
        }

        .btn-tiempo-mas {
            background: #27ae60;
            color: white;
        }

        .btn-tiempo-mas:hover {
            background: #229954;
            transform: scale(1.05);
        }

        .tiempo-actual {
            font-weight: bold;
            color: #e74c3c;
            min-width: 40px;
            text-align: center;
            font-size: 1.1em;
        }

        .dibujo-decorativo {
            width: 100%;
            max-width: 100px;
            height: auto;
            margin: 10px auto;
            opacity: 0.9;
        }
    </style>
</head>
<body>
    <!-- CONTROL DE AUDIO -->
    <div class="audio-control">
        <button class="btn-audio" id="btnAudio" onclick="toggleAudio()" title="Activar/Desactivar música">🔊</button>
    </div>

    <audio id="audioFondo" loop>
        <source src="data:audio/wav;base64,UklGRiYAAABXQVZFZm10IBAAAAABAAEAQB8AAAB9AAACABAAZGF0YQIAAAAAAA==" type="audio/wav">
    </audio>

    <div class="container">
        <!-- MENÚ PRINCIPAL -->
        <div id="menuPrincipal" class="menu-principal">
            <h1 style="grid-column: 1/-1; text-align: center; margin-bottom: 20px;">🎮 Conciencia Fonológica</h1>
            <button class="btn-nivel btn-lexico" onclick="iniciarJuego('lexico')">📖 Palabras</button>
            <button class="btn-nivel btn-silabico" onclick="iniciarJuego('silabico')">👏 Sílabas</button>
            <button class="btn-nivel btn-rimas" onclick="iniciarJuego('rimas')">🎵 Rimas</button>
            <button class="btn-nivel btn-completar" onclick="iniciarJuego('completar')">✏️ Completar</button>
            <button class="btn-nivel btn-fonetico" onclick="iniciarJuego('fonetico')">🔤 Sonidos</button>
        </div>

        <!-- JUEGO LÉXICO -->
        <div id="juego-lexico" class="game-screen">
            <div class="nivel-contador" id="nivel-lexico">Pregunta: 1/12</div>
            <div class="timer-display" id="timer-lexico">⏱️ 30s</div>
            <div class="score-display" id="score-lexico">Puntos: 0</div>
            <div class="timer-control" id="timer-control-lexico">
                <button class="btn-tiempo-menos" onclick="disminuirTiempo('lexico')">⏱️ -10s</button>
                <div class="tiempo-actual" id="tiempo-lexico">30s</div>
                <button class="btn-tiempo-mas" onclick="aumentarTiempo('lexico')">⏱️ +10s</button>
            </div>
            <div class="header-game">
                <div class="title-game">📖 Conciencia Léxica</div>
            </div>
            <div style="text-align: center;">
                <svg class="dibujo-decorativo" viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
                    <circle cx="50" cy="50" r="40" fill="#667eea" opacity="0.2"/>
                    <text x="50" y="60" text-anchor="middle" font-size="40" fill="#667eea">📚</text>
                </svg>
            </div>
            <div class="game-content">
                <div class="instruccion">Cuenta las palabras en la frase</div>
                <div class="palabra-principal" id="frase-lexico"></div>
                <div id="feedback-lexico" class="feedback" style="display:none;"></div>
                <div class="opciones" id="opciones-lexico"></div>
            </div>
            <div class="botones-control">
                <button class="btn-siguiente" id="btn-siguiente-lexico" onclick="siguientePreguntaLexico()" style="display:none;">Siguiente</button>
                <button class="btn-volver" onclick="volverMenu()">Volver</button>
            </div>
        </div>

        <!-- JUEGO SILÁBICO -->
        <div id="juego-silabico" class="game-screen">
            <div class="nivel-contador" id="nivel-silabico">Pregunta: 1/25</div>
            <div class="timer-display" id="timer-silabico">⏱️ 30s</div>
            <div class="score-display" id="score-silabico">Puntos: 0</div>
            <div class="timer-control" id="timer-control-silabico">
                <button class="btn-tiempo-menos" onclick="disminuirTiempo('silabico')">⏱️ -10s</button>
                <div class="tiempo-actual" id="tiempo-silabico">30s</div>
                <button class="btn-tiempo-mas" onclick="aumentarTiempo('silabico')">⏱️ +10s</button>
            </div>
            <div class="header-game">
                <div class="title-game">👏 Conciencia Silábica</div>
            </div>
            <div style="text-align: center;">
                <svg class="dibujo-decorativo" viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
                    <circle cx="50" cy="50" r="40" fill="#f093fb" opacity="0.2"/>
                    <text x="50" y="60" text-anchor="middle" font-size="40" fill="#f5576c">👏</text>
                </svg>
            </div>
            <div class="game-content">
                <div class="instruccion">Cuenta las sílabas en la palabra</div>
                <div class="palabra-principal" id="palabra-silabico"></div>
                <div id="feedback-silabico" class="feedback" style="display:none;"></div>
                <div class="opciones" id="opciones-silabico"></div>
            </div>
            <div class="botones-control">
                <button class="btn-siguiente" id="btn-siguiente-silabico" onclick="siguientePreguntaSilabico()" style="display:none;">Siguiente</button>
                <button class="btn-volver" onclick="volverMenu()">Volver</button>
            </div>
        </div>

        <!-- JUEGO COMPLETAR -->
        <div id="juego-completar" class="game-screen">
            <div class="nivel-contador" id="nivel-completar">Pregunta: 1/14</div>
            <div class="timer-display" id="timer-completar">⏱️ 30s</div>
            <div class="score-display" id="score-completar">Puntos: 0</div>
            <div class="timer-control" id="timer-control-completar">
                <button class="btn-tiempo-menos" onclick="disminuirTiempo('completar')">⏱️ -10s</button>
                <div class="tiempo-actual" id="tiempo-completar">30s</div>
                <button class="btn-tiempo-mas" onclick="aumentarTiempo('completar')">⏱️ +10s</button>
            </div>
            <div class="header-game">
                <div class="title-game">✏️ Completar Palabras</div>
            </div>
            <div style="text-align: center;">
                <svg class="dibujo-decorativo" viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
                    <circle cx="50" cy="50" r="40" fill="#f39c12" opacity="0.2"/>
                    <text x="50" y="60" text-anchor="middle" font-size="40" fill="#e74c3c">✏️</text>
                </svg>
            </div>
            <div class="game-content">
                <div class="instruccion">¿Cuál es la letra que falta?</div>
                <div class="palabra-principal" id="palabra-completar" style="font-size: 3em; letter-spacing: 10px;"></div>
                <div id="feedback-completar" class="feedback" style="display:none;"></div>
                <div class="opciones" id="opciones-completar"></div>
            </div>
            <div class="botones-control">
                <button class="btn-siguiente" id="btn-siguiente-completar" onclick="siguientePreguntaCompletar()" style="display:none;">Siguiente</button>
                <button class="btn-volver" onclick="volverMenu()">Volver</button>
            </div>
        </div>

        <!-- JUEGO RIMAS -->
        <div id="juego-rimas" class="game-screen">
            <div class="nivel-contador" id="nivel-rimas">Pregunta: 1/14</div>
            <div class="timer-display" id="timer-rimas">⏱️ 30s</div>
            <div class="score-display" id="score-rimas">Puntos: 0</div>
            <div class="timer-control" id="timer-control-rimas">
                <button class="btn-tiempo-menos" onclick="disminuirTiempo('rimas')">⏱️ -10s</button>
                <div class="tiempo-actual" id="tiempo-rimas">30s</div>
                <button class="btn-tiempo-mas" onclick="aumentarTiempo('rimas')">⏱️ +10s</button>
            </div>
            <div class="header-game">
                <div class="title-game">🎵 Palabras que Riman</div>
            </div>
            <div style="text-align: center;">
                <svg class="dibujo-decorativo" viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
                    <circle cx="50" cy="50" r="40" fill="#4facfe" opacity="0.2"/>
                    <text x="50" y="60" text-anchor="middle" font-size="40" fill="#00f2fe">🎵</text>
                </svg>
            </div>
            <div class="game-content">
                <div class="instruccion">¿Cuál de estas palabras rima con la palabra mostrada?</div>
                <div class="palabra-principal" id="palabra-rimas"></div>
                <div id="feedback-rimas" class="feedback" style="display:none;"></div>
                <div class="opciones" id="opciones-rimas"></div>
            </div>
            <div class="botones-control">
                <button class="btn-siguiente" id="btn-siguiente-rimas" onclick="siguientePreguntaRimas()" style="display:none;">Siguiente</button>
                <button class="btn-volver" onclick="volverMenu()">Volver</button>
            </div>
        </div>

        <!-- JUEGO FONÉTICO -->
        <div id="juego-fonetico" class="game-screen">
            <div class="nivel-contador" id="nivel-fonetico">Pregunta: 1/24</div>
            <div class="timer-display" id="timer-fonetico">⏱️ 30s</div>
            <div class="score-display" id="score-fonetico">Puntos: 0</div>
            <div class="timer-control" id="timer-control-fonetico">
                <button class="btn-tiempo-menos" onclick="disminuirTiempo('fonetico')">⏱️ -10s</button>
                <div class="tiempo-actual" id="tiempo-fonetico">30s</div>
                <button class="btn-tiempo-mas" onclick="aumentarTiempo('fonetico')">⏱️ +10s</button>
            </div>
            <div class="header-game">
                <div class="title-game">🔤 Sonidos Iniciales</div>
            </div>
            <div style="text-align: center;">
                <svg class="dibujo-decorativo" viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
                    <circle cx="50" cy="50" r="40" fill="#43e97b" opacity="0.2"/>
                    <text x="50" y="60" text-anchor="middle" font-size="40" fill="#38f9d7">🔤</text>
                </svg>
            </div>
            <div class="game-content">
                <div class="instruccion">Escucha la palabra y selecciona su sonido inicial</div>
                <div class="palabra-principal" id="palabra-fonetico" style="font-size: 3em; background: #e8f8f5; border: 3px dashed #38f9d7;">🔊 Escucha</div>
                <button id="btn-reproducir" onclick="reproducirPalabraFonetico()" style="padding: 12px 30px; font-size: 1.1em; background: #38f9d7; color: white; border: none; border-radius: 10px; cursor: pointer; margin: 15px 0; font-weight: bold;">🔊 Reproducir de nuevo</button>
                <div id="feedback-fonetico" class="feedback" style="display:none;"></div>
                <div class="opciones" id="opciones-fonetico"></div>
            </div>
            <div class="botones-control">
                <button class="btn-siguiente" id="btn-siguiente-fonetico" onclick="siguientePreguntaFonetico()" style="display:none;">Siguiente</button>
                <button class="btn-volver" onclick="volverMenu()">Volver</button>
            </div>
        </div>
    </div>

    <script>
        // AUDIO BACKGROUND
        function toggleAudio() {
            const audio = document.getElementById('audioFondo');
            const btn = document.getElementById('btnAudio');
            if (audio.paused) {
                audio.play();
                btn.textContent = '🔊';
                btn.style.background = 'rgba(100, 200, 255, 0.3)';
            } else {
                audio.pause();
                btn.textContent = '🔇';
                btn.style.background = 'rgba(255, 255, 255, 0.9)';
            }
        }

        // Reproducir música automáticamente al cargar
        window.addEventListener('load', function() {
            const audio = document.getElementById('audioFondo');
            audio.volume = 0.3;
            audio.play().catch(e => console.log('Autoplay bloqueado'));
        });

        // DATOS DE LOS JUEGOS
        const juegos = {
            lexico: {
                frases: [
                    { frase: "Tulio es un conductor famoso", respuesta: 5 },
                    { frase: "Mickey y Minnie son amigos", respuesta: 4 },
                    { frase: "Woody juega con Buzz en la habitación", respuesta: 6 },
                    { frase: "Nemo nada en el océano azul", respuesta: 5 },
                    { frase: "Shrek vive en un pantano verde", respuesta: 5 },
                    { frase: "Elsa y Anna son hermanas de Frozen", respuesta: 5 },
                    { frase: "Simba es el rey de los animales", respuesta: 6 },
                    { frase: "Remy es un ratón chef famoso", respuesta: 5 },
                    { frase: "Po es el guerrero del kung fu", respuesta: 5 },
                    { frase: "Ariel es la princesa sirena del mar", respuesta: 6 },
                    { frase: "El gato corre rápido", respuesta: 4 },
                    { frase: "María juega en el parque", respuesta: 5 },
                    { frase: "Bodoque presenta noticias importantes", respuesta: 4 },
                    { frase: "Los personajes animados son divertidos", respuesta: 5 }
                ],
                indiceActual: 0,
                puntos: 0,
                tiempoRestante: 30,
                respondido: false
            },
            silabico: {
                palabras: [
                    { palabra: "Tulio", sílabas: 3, separado: "Tu-li-o" },
                    { palabra: "Bodoque", sílabas: 3, separado: "Bo-do-que" },
                    { palabra: "Policarpo", sílabas: 4, separado: "Po-li-car-po" },
                    { palabra: "Mickey", sílabas: 2, separado: "Mic-key" },
                    { palabra: "Minnie", sílabas: 2, separado: "Min-nie" },
                    { palabra: "Woody", sílabas: 2, separado: "Woo-dy" },
                    { palabra: "Nemo", sílabas: 2, separado: "Ne-mo" },
                    { palabra: "Dory", sílabas: 2, separado: "Do-ry" },
                    { palabra: "Remy", sílabas: 2, separado: "Re-my" },
                    { palabra: "Linguini", sílabas: 4, separado: "Lin-gui-ni" },
                    { palabra: "Sulley", sílabas: 2, separado: "Sul-ley" },
                    { palabra: "Shrek", sílabas: 1, separado: "Shrek" },
                    { palabra: "Donkey", sílabas: 2, separado: "Don-key" },
                    { palabra: "Simba", sílabas: 2, separado: "Sim-ba" },
                    { palabra: "Mufasa", sílabas: 3, separado: "Mu-fa-sa" },
                    { palabra: "Aladdin", sílabas: 3, separado: "A-lad-din" },
                    { palabra: "Tarzán", sílabas: 2, separado: "Tar-zán" },
                    { palabra: "Rapunzel", sílabas: 3, separado: "Ra-pun-zel" },
                    { palabra: "Blancanieves", sílabas: 4, separado: "Blan-ca-nie-ves" },
                    { palabra: "Cenicienta", sílabas: 4, separado: "Ce-ni-cien-ta" },
                    { palabra: "Ariel", sílabas: 2, separado: "A-riel" },
                    { palabra: "Elsa", sílabas: 2, separado: "El-sa" },
                    { palabra: "Hiccup", sílabas: 2, separado: "Hic-cup" },
                    { palabra: "Toothless", sílabas: 2, separado: "Tooth-less" },
                    { palabra: "Mérida", sílabas: 3, separado: "Mé-ri-da" },
                    { palabra: "Juanín", sílabas: 2, separado: "Jua-nín" },
                    { palabra: "Patana", sílabas: 3, separado: "Pa-ta-na" },
                    { palabra: "Buzz", sílabas: 1, separado: "Buzz" },
                    { palabra: "Marlin", sílabas: 2, separado: "Mar-lin" },
                    { palabra: "Linguine", sílabas: 3, separado: "Lin-gui-ne" },
                    { palabra: "Boo", sílabas: 1, separado: "Boo" },
                    { palabra: "Merida", sílabas: 3, separado: "Me-ri-da" },
                    { palabra: "Fiona", sílabas: 3, separado: "Fi-o-na" },
                    { palabra: "Toothless", sílabas: 2, separado: "Tooth-less" },
                    { palabra: "Astrid", sílabas: 2, separado: "As-trid" },
                    { palabra: "Stormfly", sílabas: 2, separado: "Storm-fly" },
                    { palabra: "Mantis", sílabas: 2, separado: "Man-tis" },
                    { palabra: "Viper", sílabas: 2, separado: "Vi-per" },
                    { palabra: "Tai", sílabas: 1, separado: "Tai" },
                    { palabra: "Shifu", sílabas: 2, separado: "Shi-fu" },
                    { palabra: "Zigzag", sílabas: 2, separado: "Zig-zag" },
                    { palabra: "Gloria", sílabas: 3, separado: "Glo-ria" },
                    { palabra: "Marty", sílabas: 2, separado: "Mar-ty" },
                    { palabra: "Melman", sílabas: 2, separado: "Mel-man" }
                ],
                indiceActual: 0,
                puntos: 0,
                tiempoRestante: 30,
                respondido: false
            },
            rimas: {
                palabras: [
                    { palabra: "Tulio", opciones: ["Julio", "Basilio", "Emilio"], respuesta: "Julio" },
                    { palabra: "Mickey", opciones: ["Tricky", "Sticky", "Lucky"], respuesta: "Tricky" },
                    { palabra: "Nemo", opciones: ["Semo", "Demo", "Fremo"], respuesta: "Demo" },
                    { palabra: "Woody", opciones: ["Goody", "Moody", "Buddy"], respuesta: "Buddy" },
                    { palabra: "Simba", opciones: ["Rumba", "Tumbá", "Samba"], respuesta: "Samba" },
                    { palabra: "Ariel", opciones: ["Cruel", "Moral", "Coral"], respuesta: "Coral" },
                    { palabra: "Shrek", opciones: ["Check", "Fleck", "Wreck"], respuesta: "Check" },
                    { palabra: "Remy", opciones: ["Emy", "Temí", "Semy"], respuesta: "Temí" },
                    { palabra: "Po", opciones: ["Go", "Mo", "Lo"], respuesta: "Go" },
                    { palabra: "gato", opciones: ["sombrero", "plato", "pelota"], respuesta: "plato" },
                    { palabra: "casa", opciones: ["mesa", "tasa", "libro"], respuesta: "tasa" },
                    { palabra: "perro", opciones: ["hierro", "corazón", "zapato"], respuesta: "hierro" },
                    { palabra: "luna", opciones: ["cuna", "mesa", "gato"], respuesta: "cuna" },
                    { palabra: "flor", opciones: ["color", "puerta", "mesa"], respuesta: "color" },
                    { palabra: "Buzz", opciones: ["Fuzz", "Muzz", "Tuzz"], respuesta: "Fuzz" },
                    { palabra: "Fiona", opciones: ["Hiona", "Kiona", "Liona"], respuesta: "Hiona" },
                    { palabra: "Marlin", opciones: ["Carlin", "Parlin", "Garlin"], respuesta: "Carlin" },
                    { palabra: "Shifu", opciones: ["Chifu", "Mifu", "Pifu"], respuesta: "Chifu" },
                    { palabra: "Gloria", opciones: ["Zoria", "Roria", "Moria"], respuesta: "Zoria" },
                    { palabra: "Shrek", opciones: ["Trek", "Fleck", "Wreck"], respuesta: "Trek" }
                ],
                indiceActual: 0,
                puntos: 0,
                tiempoRestante: 30,
                respondido: false
            },
            completar: {
                palabras: [
                    { palabra: "G_TO", faltante: "A", opciones: ["A", "E", "O"], respuesta: "A" },
                    { palabra: "P_RRO", faltante: "E", opciones: ["E", "I", "A"], respuesta: "E" },
                    { palabra: "C_SA", faltante: "A", opciones: ["A", "E", "O"], respuesta: "A" },
                    { palabra: "M_NO", faltante: "A", opciones: ["A", "O", "E"], respuesta: "A" },
                    { palabra: "SOL_CITO", faltante: "A", opciones: ["A", "E", "I"], respuesta: "A" },
                    { palabra: "P_JARO", faltante: "A", opciones: ["A", "E", "O"], respuesta: "A" },
                    { palabra: "L_NA", faltante: "U", opciones: ["U", "O", "A"], respuesta: "U" },
                    { palabra: "FL_R", faltante: "O", opciones: ["O", "A", "E"], respuesta: "O" },
                    { palabra: "L_BRO", faltante: "I", opciones: ["I", "E", "A"], respuesta: "I" },
                    { palabra: "M_SA", faltante: "E", opciones: ["E", "A", "O"], respuesta: "E" },
                    { palabra: "C_MISA", faltante: "A", opciones: ["A", "E", "O"], respuesta: "A" },
                    { palabra: "P_NTALÓN", faltante: "A", opciones: ["A", "O", "E"], respuesta: "A" },
                    { palabra: "Z_PATO", faltante: "A", opciones: ["A", "E", "O"], respuesta: "A" },
                    { palabra: "P_LO", faltante: "E", opciones: ["E", "A", "I"], respuesta: "E" }
                ],
                indiceActual: 0,
                puntos: 0,
                tiempoRestante: 30,
                respondido: false
            },
            fonetico: {
                palabras: [
                    { palabra: "Tulio", sonido: "T", opciones: ["P", "T", "M"] },
                    { palabra: "Bodoque", sonido: "B", opciones: ["D", "B", "V"] },
                    { palabra: "Policarpo", sonido: "P", opciones: ["T", "P", "B"] },
                    { palabra: "Mickey", sonido: "M", opciones: ["N", "M", "L"] },
                    { palabra: "Minnie", sonido: "M", opciones: ["N", "M", "P"] },
                    { palabra: "Woody", sonido: "W", opciones: ["V", "W", "J"] },
                    { palabra: "Nemo", sonido: "N", opciones: ["M", "N", "D"] },
                    { palabra: "Dory", sonido: "D", opciones: ["T", "D", "B"] },
                    { palabra: "Remy", sonido: "R", opciones: ["L", "R", "D"] },
                    { palabra: "Linguini", sonido: "L", opciones: ["R", "L", "T"] },
                    { palabra: "Sulley", sonido: "S", opciones: ["Z", "S", "C"] },
                    { palabra: "Shrek", sonido: "S", opciones: ["Z", "S", "T"] },
                    { palabra: "Donkey", sonido: "D", opciones: ["T", "D", "P"] },
                    { palabra: "Simba", sonido: "S", opciones: ["C", "S", "Z"] },
                    { palabra: "Mufasa", sonido: "M", opciones: ["N", "M", "B"] },
                    { palabra: "Aladdin", sonido: "A", opciones: ["E", "A", "O"] },
                    { palabra: "Tarzán", sonido: "T", opciones: ["D", "T", "P"] },
                    { palabra: "Rapunzel", sonido: "R", opciones: ["L", "R", "T"] },
                    { palabra: "Elsa", sonido: "E", opciones: ["A", "E", "I"] },
                    { palabra: "mano", sonido: "m", opciones: ["s", "m", "p"] },
                    { palabra: "perro", sonido: "p", opciones: ["b", "p", "g"] },
                    { palabra: "sol", sonido: "s", opciones: ["z", "s", "c"] },
                    { palabra: "casa", sonido: "c", opciones: ["g", "c", "k"] },
                    { palabra: "luna", sonido: "l", opciones: ["r", "l", "d"] },
                    { palabra: "Buzz", sonido: "B", opciones: ["P", "B", "V"] },
                    { palabra: "Fiona", sonido: "F", opciones: ["V", "F", "P"] },
                    { palabra: "Gloria", sonido: "G", opciones: ["C", "G", "K"] },
                    { palabra: "Shifu", sonido: "S", opciones: ["Z", "S", "C"] },
                    { palabra: "Marty", sonido: "M", opciones: ["N", "M", "L"] },
                    { palabra: "Astrid", sonido: "A", opciones: ["E", "A", "I"] },
                    { palabra: "Toothless", sonido: "T", opciones: ["D", "T", "P"] },
                    { palabra: "Merida", sonido: "M", opciones: ["N", "M", "B"] },
                    { palabra: "Zigzag", sonido: "Z", opciones: ["S", "Z", "C"] },
                    { palabra: "Mantis", sonido: "M", opciones: ["N", "M", "L"] }
                ],
                indiceActual: 0,
                puntos: 0,
                tiempoRestante: 30,
                respondido: false
            }
        };

        // FUNCIONES PRINCIPALES
        function iniciarJuego(tipo) {
            document.getElementById('menuPrincipal').style.display = 'none';
            document.getElementById(`juego-${tipo}`).classList.add('active');
            juegos[tipo].indiceActual = 0;
            juegos[tipo].puntos = 0;
            juegos[tipo].tiempoRestante = 30;
            juegos[tipo].respondido = false;

            if (tipo === 'lexico') {
                cargarPreguntaLexico();
                actualizarNivel('lexico');
            }
            else if (tipo === 'silabico') {
                cargarPreguntaSilabico();
                actualizarNivel('silabico');
            }
            else if (tipo === 'completar') {
                cargarPreguntaCompletar();
                actualizarNivel('completar');
            }
            else if (tipo === 'rimas') {
                cargarPreguntaRimas();
                actualizarNivel('rimas');
            }
            else if (tipo === 'fonetico') {
                cargarPreguntaFonetico();
                actualizarNivel('fonetico');
            }

            iniciarTimer(tipo);
        }

        function actualizarNivel(tipo) {
            const indice = juegos[tipo].indiceActual + 1;
            const total = juegos[tipo].frases?.length || juegos[tipo].palabras?.length;
            const nivelElement = document.getElementById(`nivel-${tipo}`);
            if (nivelElement) {
                nivelElement.textContent = `Pregunta: ${indice}/${total}`;
            }
        }

        function volverMenu() {
            document.querySelectorAll('.game-screen').forEach(screen => {
                screen.classList.remove('active');
            });
            document.getElementById('menuPrincipal').style.display = 'grid';
        }

        // TIMER
        let timerIntervals = {};

        function iniciarTimer(tipo) {
            const timerElement = document.getElementById(`timer-${tipo}`);
            const tiempoElement = document.getElementById(`tiempo-${tipo}`);
            
            timerIntervals[tipo] = setInterval(() => {
                juegos[tipo].tiempoRestante--;
                timerElement.textContent = `⏱️ ${juegos[tipo].tiempoRestante}s`;
                tiempoElement.textContent = `${juegos[tipo].tiempoRestante}s`;

                if (juegos[tipo].tiempoRestante <= 0) {
                    clearInterval(timerIntervals[tipo]);
                    mostrarResultadoFinal(tipo);
                }
            }, 1000);
        }

        // FUNCIONES PARA AJUSTAR EL TIEMPO
        function disminuirTiempo(tipo) {
            if (juegos[tipo].tiempoRestante > 10) {
                juegos[tipo].tiempoRestante -= 10;
                actualizarDisplayTiempo(tipo);
            }
        }

        function aumentarTiempo(tipo) {
            juegos[tipo].tiempoRestante += 10;
            actualizarDisplayTiempo(tipo);
        }

        function actualizarDisplayTiempo(tipo) {
            const timerElement = document.getElementById(`timer-${tipo}`);
            const tiempoElement = document.getElementById(`tiempo-${tipo}`);
            timerElement.textContent = `⏱️ ${juegos[tipo].tiempoRestante}s`;
            tiempoElement.textContent = `${juegos[tipo].tiempoRestante}s`;
        }

        // JUEGO LÉXICO
        function cargarPreguntaLexico() {
            const juego = juegos.lexico;
            if (juego.indiceActual >= juego.frases.length) {
                mostrarResultadoFinal('lexico');
                return;
            }

            const pregunta = juego.frases[juego.indiceActual];
            document.getElementById('frase-lexico').textContent = pregunta.frase;
            document.getElementById('feedback-lexico').style.display = 'none';
            document.getElementById('btn-siguiente-lexico').style.display = 'none';
            
            // Reproducir la frase en audio
            setTimeout(() => {
                reproducirAudio(pregunta.frase, 'es-ES');
            }, 300);

            const opciones = generarOpcionesNumericas(1, 6, pregunta.respuesta);
            const contenedor = document.getElementById('opciones-lexico');
            contenedor.innerHTML = '';

            opciones.forEach(opcion => {
                const btn = document.createElement('button');
                btn.className = 'opcion';
                btn.textContent = opcion;
                btn.onclick = () => verificarRespuestaLexico(opcion, pregunta.respuesta, btn);
                contenedor.appendChild(btn);
            });

            juego.respondido = false;
        }

        function verificarRespuestaLexico(respuesta, correcta, btnElement) {
            const juego = juegos.lexico;
            if (juego.respondido) return;

            juego.respondido = true;
            const feedback = document.getElementById('feedback-lexico');
            const correcta_num = parseInt(correcta);
            const respuesta_num = parseInt(respuesta);

            if (respuesta_num === correcta_num) {
                juego.puntos += 10;
                feedback.className = 'feedback correcto';
                feedback.textContent = '✅ ¡Correcto! Excelente trabajo';
                btnElement.classList.add('seleccionada');
            } else {
                feedback.className = 'feedback incorrecto';
                feedback.textContent = `❌ Incorrecto. La respuesta es ${correcta}`;
                btnElement.classList.add('incorrecta');
            }

            feedback.style.display = 'block';
            document.getElementById('score-lexico').textContent = `Puntos: ${juego.puntos}`;
            document.getElementById('btn-siguiente-lexico').style.display = 'inline-block';
        }

        function siguientePreguntaLexico() {
            juegos.lexico.indiceActual++;
            cargarPreguntaLexico();
            actualizarNivel('lexico');
        }

        // JUEGO SILÁBICO
        function cargarPreguntaSilabico() {
            const juego = juegos.silabico;
            if (juego.indiceActual >= juego.palabras.length) {
                mostrarResultadoFinal('silabico');
                return;
            }

            const pregunta = juego.palabras[juego.indiceActual];
            document.getElementById('palabra-silabico').textContent = pregunta.palabra;
            document.getElementById('feedback-silabico').style.display = 'none';
            document.getElementById('btn-siguiente-silabico').style.display = 'none';
            
            // Reproducir la palabra en audio
            setTimeout(() => {
                reproducirAudio(pregunta.palabra, 'es-ES');
            }, 300);

            const opciones = generarOpcionesNumericas(1, 5, pregunta.sílabas);
            const contenedor = document.getElementById('opciones-silabico');
            contenedor.innerHTML = '';

            opciones.forEach(opcion => {
                const btn = document.createElement('button');
                btn.className = 'opcion';
                btn.textContent = opcion;
                btn.onclick = () => verificarRespuestaSilabico(opcion, pregunta.sílabas, btn);
                contenedor.appendChild(btn);
            });

            juego.respondido = false;
        }

        function verificarRespuestaSilabico(respuesta, correcta, btnElement) {
            const juego = juegos.silabico;
            if (juego.respondido) return;

            juego.respondido = true;
            const feedback = document.getElementById('feedback-silabico');
            const correcta_num = parseInt(correcta);
            const respuesta_num = parseInt(respuesta);

            if (respuesta_num === correcta_num) {
                juego.puntos += 10;
                feedback.className = 'feedback correcto';
                feedback.textContent = '✅ ¡Muy bien! Contaste correctamente';
                btnElement.classList.add('seleccionada');
            } else {
                feedback.className = 'feedback incorrecto';
                feedback.textContent = `❌ Incorrecto. La palabra tiene ${correcta} sílabas`;
                btnElement.classList.add('incorrecta');
            }

            feedback.style.display = 'block';
            document.getElementById('score-silabico').textContent = `Puntos: ${juego.puntos}`;
            document.getElementById('btn-siguiente-silabico').style.display = 'inline-block';
        }

        function siguientePreguntaSilabico() {
            juegos.silabico.indiceActual++;
            cargarPreguntaSilabico();
            actualizarNivel('silabico');
        }

        // JUEGO RIMAS
        function cargarPreguntaRimas() {
            const juego = juegos.rimas;
            if (juego.indiceActual >= juego.palabras.length) {
                mostrarResultadoFinal('rimas');
                return;
            }

            const pregunta = juego.palabras[juego.indiceActual];
            document.getElementById('palabra-rimas').textContent = pregunta.palabra;
            document.getElementById('feedback-rimas').style.display = 'none';
            document.getElementById('btn-siguiente-rimas').style.display = 'none';
            
            // Reproducir la palabra en audio
            setTimeout(() => {
                reproducirAudio(pregunta.palabra, 'es-ES');
            }, 300);

            const opciones = pregunta.opciones.sort(() => Math.random() - 0.5);
            const contenedor = document.getElementById('opciones-rimas');
            contenedor.innerHTML = '';

            opciones.forEach(opcion => {
                const btn = document.createElement('button');
                btn.className = 'opcion';
                btn.textContent = opcion;
                btn.onclick = () => verificarRespuestaRimas(opcion, pregunta.respuesta, btn);
                contenedor.appendChild(btn);
            });

            juego.respondido = false;
        }

        function verificarRespuestaRimas(respuesta, correcta, btnElement) {
            const juego = juegos.rimas;
            if (juego.respondido) return;

            juego.respondido = true;
            const feedback = document.getElementById('feedback-rimas');

            if (respuesta === correcta) {
                juego.puntos += 10;
                feedback.className = 'feedback correcto';
                feedback.textContent = '✅ ¡Correcto! Estas palabras riman';
                btnElement.classList.add('seleccionada');
            } else {
                feedback.className = 'feedback incorrecto';
                feedback.textContent = `❌ Incorrecto. La palabra que rima es: ${correcta}`;
                btnElement.classList.add('incorrecta');
            }

            feedback.style.display = 'block';
            document.getElementById('score-rimas').textContent = `Puntos: ${juego.puntos}`;
            document.getElementById('btn-siguiente-rimas').style.display = 'inline-block';
        }

        function siguientePreguntaRimas() {
            juegos.rimas.indiceActual++;
            cargarPreguntaRimas();
            actualizarNivel('rimas');
        }

        // JUEGO COMPLETAR
        function cargarPreguntaCompletar() {
            const juego = juegos.completar;
            if (juego.indiceActual >= juego.palabras.length) {
                mostrarResultadoFinal('completar');
                return;
            }

            const pregunta = juego.palabras[juego.indiceActual];
            document.getElementById('palabra-completar').textContent = pregunta.palabra;
            document.getElementById('feedback-completar').style.display = 'none';
            document.getElementById('btn-siguiente-completar').style.display = 'none';

            const opciones = pregunta.opciones.sort(() => Math.random() - 0.5);
            const contenedor = document.getElementById('opciones-completar');
            contenedor.innerHTML = '';

            opciones.forEach(opcion => {
                const btn = document.createElement('button');
                btn.className = 'opcion';
                btn.textContent = opcion;
                btn.onclick = () => verificarRespuestaCompletar(opcion, pregunta.respuesta, btn);
                contenedor.appendChild(btn);
            });

            juego.respondido = false;
            
            // Reproducir la palabra completa
            setTimeout(() => {
                const palabraCompleta = pregunta.palabra.replace('_', pregunta.respuesta);
                reproducirAudio(palabraCompleta, 'es-ES');
            }, 300);
        }

        function verificarRespuestaCompletar(respuesta, correcta, btnElement) {
            const juego = juegos.completar;
            if (juego.respondido) return;

            juego.respondido = true;
            const feedback = document.getElementById('feedback-completar');

            if (respuesta === correcta) {
                juego.puntos += 10;
                feedback.className = 'feedback correcto';
                feedback.textContent = '✅ ¡Correcto! Excelente trabajo';
                btnElement.classList.add('seleccionada');
            } else {
                feedback.className = 'feedback incorrecto';
                feedback.textContent = `❌ Incorrecto. La letra es: ${correcta}`;
                btnElement.classList.add('incorrecta');
            }

            feedback.style.display = 'block';
            document.getElementById('score-completar').textContent = `Puntos: ${juego.puntos}`;
            document.getElementById('btn-siguiente-completar').style.display = 'inline-block';
        }

        function siguientePreguntaCompletar() {
            juegos.completar.indiceActual++;
            cargarPreguntaCompletar();
            actualizarNivel('completar');
        }

        // JUEGO FONÉTICO
        function cargarPreguntaFonetico() {
            const juego = juegos.fonetico;
            if (juego.indiceActual >= juego.palabras.length) {
                mostrarResultadoFinal('fonetico');
                return;
            }

            const pregunta = juego.palabras[juego.indiceActual];
            // NO mostrar el texto, solo el emoji
            document.getElementById('palabra-fonetico').innerHTML = '🔊 Escucha';
            document.getElementById('palabra-fonetico').style.fontSize = '3em';
            document.getElementById('feedback-fonetico').style.display = 'none';
            document.getElementById('btn-siguiente-fonetico').style.display = 'none';

            const opciones = pregunta.opciones.sort(() => Math.random() - 0.5);
            const contenedor = document.getElementById('opciones-fonetico');
            contenedor.innerHTML = '';

            opciones.forEach(opcion => {
                const btn = document.createElement('button');
                btn.className = 'opcion';
                btn.textContent = opcion;
                btn.onclick = () => verificarRespuestaFonetico(opcion, pregunta.sonido, btn);
                contenedor.appendChild(btn);
            });

            juego.respondido = false;
            
            // Reproducir automáticamente la palabra
            setTimeout(() => {
                reproducirPalabraFonetico();
            }, 500);
        }

        // FUNCIÓN GENÉRICA PARA REPRODUCIR AUDIO
        function reproducirAudio(texto, idioma = 'es-ES') {
            const utterance = new SpeechSynthesisUtterance(texto);
            utterance.lang = idioma;
            utterance.rate = 0.8; // Velocidad más lenta para claridad
            utterance.pitch = 1;
            utterance.volume = 1;

            window.speechSynthesis.cancel(); // Cancelar cualquier reproducción anterior
            window.speechSynthesis.speak(utterance);
        }

        // FUNCIÓN PARA REPRODUCIR LA PALABRA CON AUDIO
        function reproducirPalabraFonetico() {
            const juego = juegos.fonetico;
            const pregunta = juego.palabras[juego.indiceActual];
            const palabra = pregunta.palabra;
            reproducirAudio(palabra, 'es-ES');
        }

        function verificarRespuestaFonetico(respuesta, correcta, btnElement) {
            const juego = juegos.fonetico;
            if (juego.respondido) return;

            juego.respondido = true;
            const feedback = document.getElementById('feedback-fonetico');

            if (respuesta === correcta) {
                juego.puntos += 10;
                feedback.className = 'feedback correcto';
                feedback.textContent = '✅ ¡Excelente! Identificaste el sonido correcto';
                btnElement.classList.add('seleccionada');
            } else {
                feedback.className = 'feedback incorrecto';
                feedback.textContent = `❌ Incorrecto. El sonido es: ${correcta}`;
                btnElement.classList.add('incorrecta');
            }

            feedback.style.display = 'block';
            document.getElementById('score-fonetico').textContent = `Puntos: ${juego.puntos}`;
            document.getElementById('btn-siguiente-fonetico').style.display = 'inline-block';
        }

        function siguientePreguntaFonetico() {
            juegos.fonetico.indiceActual++;
            cargarPreguntaFonetico();
            actualizarNivel('fonetico');
        }

        // UTILIDADES
        function generarOpcionesNumericas(min, max, respuestaCorrecta) {
            const opciones = new Set([respuestaCorrecta]);
            while (opciones.size < 4) {
                const num = Math.floor(Math.random() * (max - min + 1)) + min;
                if (num !== respuestaCorrecta) {
                    opciones.add(num);
                }
            }
            return Array.from(opciones).sort(() => Math.random() - 0.5);
        }

        function mostrarResultadoFinal(tipo) {
            const puntos = juegos[tipo].puntos;
            const gameScreen = document.getElementById(`juego-${tipo}`);
            const gameContent = gameScreen.querySelector('.game-content');

            let mensaje = '';
            let emoji = '';

            if (puntos >= 40) {
                emoji = '🏆';
                mensaje = '¡Fantástico trabajo! Eres un campeón';
            } else if (puntos >= 30) {
                emoji = '😄';
                mensaje = '¡Muy bien! Lo hiciste excelente';
            } else if (puntos >= 20) {
                emoji = '😊';
                mensaje = 'Buen trabajo, sigue practicando';
            } else {
                emoji = '💪';
                mensaje = 'Sigue practicando, ¡lo harás mejor!';
            }

            gameContent.innerHTML = `
                <div class="resultado-final">
                    <div class="emoji">${emoji}</div>
                    <div style="font-size: 2em; margin: 20px 0;">${mensaje}</div>
                    <div class="puntuacion">${puntos} puntos</div>
                </div>
            `;

            document.querySelector(`#juego-${tipo} .botones-control`).innerHTML = `
                <button class="btn-siguiente" onclick="volverMenu()" style="background: #27ae60;">Volver al Menú</button>
            `;
        }
    </script>
</body>
</html>
