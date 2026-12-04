# DRIVER LIFE SIMULATOR
## Game Design Document v2.1 — Visión de producto y especificación de desarrollo
**4 de diciembre de 2026 | Proyecto en fase de prototipo**

### 1. Resumen ejecutivo
Driver Life Simulator combina carreras arcade tridimensionales, gestión económica y narrativa deportiva emergente. El jugador comienza a los 16 años en karting y debe conseguir un asiento titular en Fórmula 1 para ganar la historia. No basta con acumular dinero: deberá conducir bien, administrar recursos, desarrollar habilidades y competir contra rivales que también evolucionan. Llegar a F1 es la victoria, no necesariamente ganar su campeonato. La posibilidad de continuar después como modo libre queda abierta.

La propuesta diferencial es combinar controles sencillos con fuerzas físicas convincentes, daños visibles y funcionales, una economía con consecuencias y un universo deportivo que cambia en cada partida. El catálogo de pistas será reducido y permanente para favorecer el aprendizaje y la comparación de tiempos. Time Attack será un modo independiente.

### 2. Requisitos centrales y alcance
- Inicio a los 16 años; progresión principal Karting → F4 → F3 → F2 → F1. No garantizar ascensos ni imponer que todos los jugadores ganen.
- Rally, GT, WEC y Dakar son posibles rutas alternativas o expansiones; no sustituyen la condición de victoria del Story Mode.
- Cuatro botones: acelerar, frenar, izquierda y derecha; teclado y controles táctiles. Cambio automático inicial.
- Gráficos 3D retro low-poly con identidad propia, no gráficos rudimentarios por defecto.
- Prioridades máximas: motor físico y gráfico, dificultad, rivales dinámicos, historia y economía.
- Plataforma inicial: navegador, GitHub Pages; partida individual. Clasificaciones compartidas requieren infraestructura adicional.

### 3. Dificultad y evolución del jugador
Configurar la dificultad al iniciar la historia. Separar dificultad deportiva, exigencia económica y asistencias de conducción; ofrecer perfiles preestablecidos y configuración personalizada. Propuesta de perfiles (valores sujetos a balance):

| Perfil | IA | Desarrollo del jugador | Economía |
|---|---|---|---|
| Iniciación | Ritmo moderado, más errores | Aprendizaje rápido | Mayor margen financiero |
| Competitivo | Ritmo exigente, errores plausibles | Progresión normal | Recursos limitados |
| Profesional | Rivales consistentes y tácticos | Mejora lenta, especialización | Contratos y costes exigentes |
| Élite | Campo altamente competitivo | Rendimientos decrecientes, poca tolerancia al error | Oportunidades escasas y riesgo elevado |

La dificultad no debe consistir en aumentar artificialmente la velocidad de los adversarios ni hacer que el coche del jugador pierda agarre arbitrariamente. Debe modificar la distribución de habilidades de los rivales, calidad de sus decisiones, ritmo de aprendizaje, acceso a recursos y exigencia contractual. La física fundamental será común. No utilizar rubber-banding oculto. Las ayudas de conducción se configuran aparte y se registran en los récords.

El personaje desarrolla frenada, precisión, consistencia, gestión de neumáticos, adelantamientos, conducción bajo lluvia, concentración y capacidad técnica. Entrenamiento, experiencia y resultados contribuyen a mejorar; existen rendimientos decrecientes, especialización y posibles retrocesos. La habilidad virtual no debe sustituir la habilidad real del usuario: puede mejorar la estabilidad o la eficacia del entrenamiento, pero no regalar vueltas rápidas. La evolución debe ser perceptible y estar vinculada al perfil de dificultad.

### 4. Rivales y mundo deportivo dinámico
Generar una población de pilotos al crear cada partida, con una semilla reproducible. Cada piloto tiene identidad persistente, edad, talento potencial oculto, habilidades actuales, velocidad de aprendizaje, personalidad, recursos, equipo, reputación, salud deportiva y relaciones. Un mismo nombre puede representar un futuro campeón en una partida y un piloto mediocre en otra; no asignar destinos fijos.

Simular el desarrollo de todos los pilotos, incluso fuera de la categoría del jugador. Entrenan, mejoran, se estancan, cambian de equipo, consiguen patrocinadores, sufren averías, pierden oportunidades y se retiran. Los equipos tienen presupuesto, calidad técnica, plazas limitadas y estrategias de contratación. Los ascensos se deciden por mérito, financiación, potencial y disponibilidad de asientos. Los rivales compiten por las mismas oportunidades que el usuario.

En pista, utilizar el mismo modelo físico básico para IA y jugador. La IA planifica velocidad, frenada, trayectoria, defensa, adelantamientos y gestión de neumáticos. Debe anticipar curvas y tráfico, dejar espacio, reaccionar a incidentes y cometer errores coherentes con sus atributos. Personalidades: agresivo, técnico, conservador, defensivo, irregular y especialista. Evitar trenes de coches idénticos, colisiones repetitivas y ventajas físicas invisibles. Los resultados fuera de pantalla pueden simularse estadísticamente con parámetros calibrados mediante carreras reales.

### 5. Story Mode
Prólogo: creación del piloto, origen familiar, nacionalidad, recursos y dificultad. Primer kart, primera inscripción, primeras relaciones. El origen puede elegirse o sortearse; afecta a oportunidades, no determina el destino. Presupuesto inicial del prototipo: $3.500; cifra de juego, no estimación real.

El relato se construye a partir de acontecimientos causales: resultados, accidentes, contratos, rivalidades, necesidades financieras, decisiones de entrenamiento y oportunidades. Personajes recurrentes: familia, mecánico, mentor, representante, compañero, rival, periodista, patrocinador y director de equipo. Cada uno conserva memoria de decisiones y cambia de opinión o posición con el tiempo. El mismo personaje puede tener un rol distinto en otra partida.

Ejemplo: a los 17 años llega una invitación a una prueba de F4. El dinero disponible alcanza para la prueba o para renovar el kart, pero no para ambas. El mecánico recomienda consolidar resultados; el representante aconseja asumir el riesgo. La decisión cambia el presupuesto, las relaciones y las oportunidades, sin una respuesta universalmente correcta.

El paddock y el garaje evolucionan visualmente desde una carpa amateur hasta instalaciones profesionales. Noticias, entrevistas, mensajes y ofertas se generan a partir de sucesos reales del mundo simulado. Registrar hitos, rivalidades, estadísticas, decisiones y temporadas en un diario de carrera.

Victoria: conseguir un contrato titular confirmado en F1. Mostrar resumen de trayectoria, edad, títulos, rivales, patrimonio y dificultad. No considerar una mera prueba o plaza de reserva como victoria. El límite de edad de 26 años del prototipo no queda confirmado como requisito; se propone permitir trayectorias tardías y definir condiciones de fracaso por separado. Prever recuperación financiera y oportunidades alternativas sin garantizar el éxito.

### 6. Motor físico y controles
Sustituir el movimiento condicionado por la distancia longitudinal y el desplazamiento lateral sobre la pista por un vehículo con posición, orientación, velocidad longitudinal y lateral, velocidad angular y fuerzas independientes. Mantener coordenadas de pista para cronometraje y planificación de IA, no como restricción de movimiento.

Implementar inicialmente un modelo dinámico de bicicleta con fuerzas por eje y evolucionar a cuatro ruedas cuando aporte valor. Considerar masa, momento de inercia, fuerza motriz, frenado, ángulo de deriva, deslizamiento longitudinal, transferencia de carga, resistencia a la rodadura, resistencia aerodinámica, carga aerodinámica y pendientes. Limitar fuerzas combinadas mediante una elipse de adherencia: frenar o acelerar consume parte de la capacidad disponible para girar. Calibrar por categoría; un kart rígido no debe comportarse como un monoplaza con suspensión.

Dirección digital progresiva con retorno al centro, sensibilidad dependiente de velocidad y respuesta ajustable. Permitir subviraje, sobreviraje, contravolante, trompos, marcha atrás o recuperación segura. Acelerador y freno con rampas de aplicación. Asistencias opcionales, compatibles con el reglamento de cada categoría. Paso físico fijo (propuesta inicial: 120 Hz, sujeto a rendimiento), interpolación gráfica y reloj de simulación coherente. Validar que el comportamiento no cambie según FPS.

### 7. Trazadas, aerodinámica y superficies
La trazada óptima debe mejorar tiempos por geometría: radio efectivo, punto de frenada, ápice y velocidad de salida. No depender de una bonificación artificial por seguir una línea. Asistencia visual opcional con zonas de frenado y aceleración. Optimizar trazada y perfil de velocidad por categoría.

Rebufo dependiente de distancia, alineación y velocidad relativa: reducir resistencia aerodinámica detrás de otro vehículo. En monoplazas, modelar aire sucio como pérdida de carga en curvas. Considerar vehículos doblados mediante distancia física, no solo progreso acumulado. DRS únicamente en categorías y reglamentos compatibles.

Superficies diferenciadas: asfalto, pianos, hierba, grava, tierra, arena y nieve. Cada una tiene coeficientes de agarre, resistencia y respuesta visual. Incorporar goma, humedad y temperatura posteriormente. Los límites de pista y sectores deben validar vueltas y evitar atajos.

### 8. Neumáticos y setup
Estado persistente de cada juego de neumáticos, con desgaste, temperatura, compuesto, presión y daños. El deslizamiento, bloqueo, frenada y carga lateral afectan a temperatura y desgaste; el estado modifica el agarre. Incorporar planos, pinchazos y suciedad de forma gradual. El jugador puede comprar, conservar y seleccionar juegos usados para entrenamiento o carrera. No reiniciar su estado gratuitamente entre eventos.

Configuración técnica: relaciones de transmisión, balance de frenada, presiones, suspensión y carga aerodinámica según categoría. Cada modificación tiene ventajas y contrapartidas. El setup debe afectar al comportamiento físico, no solamente a una puntuación abstracta.

### 9. Daños físicos, visuales y económicos
Modelar daños por componente y zona de impacto. La severidad depende de energía relativa, dirección del impacto y resistencia de la pieza. Colisiones entre coches, muros y obstáculos con respuesta física; evitar interpenetraciones y daños repetidos por un único contacto.

| Componente | Manifestación visual | Efecto funcional |
|---|---|---|
| Carrocería | Arañazos, deformación, piezas desprendidas | Resistencia aerodinámica |
| Alerones | Rotura o pérdida | Menor carga y estabilidad |
| Dirección y eje | Rueda desalineada | Desvío y menor control |
| Suspensión | Rueda inclinada, altura irregular | Menor estabilidad |
| Neumático | Deformación, pinchazo | Vibración y pérdida de agarre |
| Motor y refrigeración | Humo o vapor | Menor potencia, sobrecalentamiento |

Utilizar modelos modulares con estados de daño, piezas desprendibles y partículas antes de intentar deformación compleja. El daño debe persistir hasta reparación. Permitir reparación parcial, recambios usados y abandono cuando el vehículo no sea seguro o funcional. Factura desglosada después de cada carrera. Los rivales también sufren daños y costes.

### 10. Motor gráfico, cámara y sonido
Mantener Three.js inicialmente, pero separar renderizado y simulación. Dirección artística low-poly inspirada en los arcade de los noventa: proporciones reconocibles, colores definidos, iluminación cuidada y tipografía limpia. Crear modelos diferenciados por categoría con ruedas que giran y orientan, casco animado, piezas de daño y libreas de patrocinadores.

Vincular animación a fuerzas reales: cabeceo en frenada, balanceo lateral, vibración sobre pianos, humo por deslizamiento, polvo en grava, marcas de neumáticos y spray. En karting representar flexión y movimiento del piloto de forma contenida. Cámara externa amortiguada, campo visual dependiente de velocidad y vistas alternativas cockpit/onboard. Evitar sacudidas excesivas.

Entornos con identidad: boxes, tribunas, barreras, cartelería, referencias de frenada, desniveles y peraltes. Sombras, iluminación y partículas escalables. Usar instancias, niveles de detalle, reutilización de materiales y presupuestos de geometría. Objetivo propuesto: 60 FPS en escritorio de referencia y modo reducido estable en móvil; validar con mediciones, no asumir cumplimiento.

Audio basado en RPM, carga y marchas; sonidos específicos de motor, neumáticos, impactos, superficies, viento y rivales con efecto Doppler. El audio debe comunicar pérdida de adherencia y daños. Repeticiones y cámaras de retransmisión en fases posteriores.

### 11. Circuitos y competición
Cuatro kartódromos fijos propuestos: Lonato, Genk, Zuera y PF International. Seis circuitos principales solicitados: Monza, Red Bull Ring, Silverstone, Barcelona-Catalunya, Spa-Francorchamps y Mónaco. Mantener geometrías estables, referencias visuales y características propias; Spa y Red Bull Ring requieren desniveles, Mónaco muros y precisión. Evaluar licencias antes de utilizar nombres, diseños y marcas reales comercialmente. El prototipo utiliza trazados ficticios, no reproducciones verificadas.

Fin de semana: práctica, clasificación real, carrera y análisis. Posibilidad de simular sesiones opcionales. Parrilla basada en tiempos válidos. Director de carrera con banderas, límites de pista, penalizaciones, abandonos y clasificación por llegadas reales. Formatos y duración ajustados a categoría. Telemetría: sectores, delta, velocidad mínima y máxima, desgaste, errores y comparación con vuelta de referencia.

Time Attack independiente: configuración, neumáticos, clima, circuito y versión física estandarizados. Récord personal, fantasma y clasificación local; posteriormente clasificación online con validación de vueltas y medidas contra manipulación. Separar récords estándar de configuraciones libres y asistencias distintas.

### 12. Economía y contratos
Ciclo central: presupuesto → inversión → rendimiento → resultados → reputación → oportunidades → presupuesto. Ingresos por premios, patrocinadores, apoyo familiar, contratos y venta de vehículos. Gastos por inscripción, viajes, neumáticos, combustible, mantenimiento, reparaciones, entrenamiento y personal. Inventario persistente de vehículos y componentes con historial, condición y valor de reventa.

El jugador elige entre mejorar motor, chasis, entrenamiento, neumáticos o guardar reservas. Los patrocinadores ofrecen financiación, objetivos, bonificaciones y exclusividad. Los equipos evalúan resultados, consistencia, potencial, reputación y aportes financieros. En categorías superiores, diferenciar asientos de pago, academias, contratos profesionales y plazas de reserva. No garantizar ascensos por acumular puntos. La dificultad económica debe crear decisiones interesantes, no bloqueos inevitables sin opciones de recuperación.

### 13. Arquitectura y persistencia
Separar módulos: Physics, Vehicle, Tyres, Damage, Track, Renderer, Audio, RacingAI, RaceDirector, Career, Economy, Story, WorldSimulation, Save y UI. JavaScript/TypeScript, Three.js y datos JSON versionados. Usar semilla aleatoria para generación y simulación reproducibles. Guardado local versionado con migraciones y exportación de partida. GitHub para control de versiones; GitHub Pages para despliegue estático. Backend futuro para clasificaciones compartidas. No almacenar secretos en el cliente.

### 14. Hoja de ruta y criterios de aceptación
1. Banco de pruebas de conducción: un kartódromo, dos vehículos, física independiente, controles y cámara. Verificar frenada, radio de giro, derrape recuperable y consistencia a diferentes FPS.
2. Gráficos y daños: ruedas animadas, iluminación, sonido, colisiones, piezas visibles y pérdida funcional coherente. Verificar que reparar restaura rendimiento y descuenta dinero.
3. IA y dificultad: rivales con atributos, adelantamientos, errores, defensa y perfiles configurables. Comparar distribuciones de tiempos y tasas de victoria; comprobar que no existe rubber-banding oculto.
4. Story y mundo: simular múltiples carreras profesionales de 10–20 temporadas sin conducción manual. Verificar destinos distintos, evolución de rivales, plazas limitadas, relaciones y contratos causales.
5. Integración karting: cuatro pistas, tres karts, clasificación, carreras, neumáticos persistentes, economía, patrocinadores, guardado y Time Attack.
6. Progresión F4/F3/F2 hasta contrato F1; validar que ganar es posible pero no automático en cada dificultad. Incorporar seis circuitos principales gradualmente.
7. Optimización, pruebas de usuarios, balance económico y deportivo; después evaluar expansiones y servicios online.

Desarrollar las líneas de conducción y narrativa en paralelo. No ampliar categorías antes de validar que ambas experiencias son entretenidas y coherentes. Medir tiempos de vuelta, dispersión de IA, colisiones, desgaste, abandono, coste de temporada, tasa de ascenso, duración de partidas y diversidad de trayectorias. No fijar tasas de victoria sin pruebas.

### 15. Estado, oportunidad comercial y decisiones pendientes
El prototipo HTML aportado utiliza Three.js r128, cuatro kartódromos ficticios, cinco circuitos ficticios, karting/F4/F3/F2, 12 participantes, trazada, rebufo, desgaste básico, economía y guardado local. Su movimiento depende de coordenadas de pista; la física y los rivales requieren revisión. La llegada a F1 ya se plantea como meta, con límite de edad de 26 años en el código. Este documento no modifica ni certifica el funcionamiento del prototipo.

Público: aficionados al automovilismo, juegos arcade, gestión deportiva y progresión narrativa. Referencias conceptuales: Virtua Racing, Sega Rally, Motorsport Manager, Football Manager y BitLife. Modelo comercial pendiente de validación: venta directa, juego base con expansiones o distribución en plataformas. Evitar pay-to-win. No existen estimaciones verificadas de mercado, ingresos, inversión necesaria ni calendario comercial.

Repositorio: https://github.com/brunor166/Driverlifesimulator
Prototipo publicado previamente: https://brunor166.github.io/Driverlifesimulator/

Decisiones confirmadas: victoria al llegar a F1, inicio a los 16 años, rivales y personajes dinámicos, dificultad configurable, evolución de todos los pilotos, controles por botones, catálogo limitado y prioridad de motor gráfico, fuerzas y daños. Propuestas pendientes: nombres de perfiles, parámetros físicos, presupuestos, límite de edad, reglas de fracaso, continuidad posvictoria, kartódromos concretos, licencias y alcance comercial. No se han ejecutado pruebas de navegador ni verificado el despliegue actual para esta revisión.

**Every race is a decision. Every season is an investment. Every driver has a story.**
