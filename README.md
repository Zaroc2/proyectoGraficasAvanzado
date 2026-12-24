Proyecto 1 de la materia Graficas II

ROADMAP TECNICO Orden por dependencias. Cada nivel asume los anteriores.

NIVEL 0 - FUNDACIONES DE DATOS (0.5 dias) Extender Vertex con tangente y bitangente. Extender Material con texturas de normal/height, tecnica activa, parametros POM y parametros fisicos (roughness, metallic, F0, sigma). Extender Scene con modelo de iluminacion ampliado, modo de sombra y parametros de sombra, toggle de gizmo. Exponer los campos nuevos en la UI aunque el shader todavia no los consuma. Por que: todo lo demas toca estas estructuras. Hacerlo una vez al principio evita refactors.

NIVEL 1 - LUCES 100% EDITABLES + GIZMO (0.5 dias) UI de atenuacion (constant, linear, quadratic). Combo para cambiar tipo de luz en caliente (Directional/Point/Spot). Toggle global showLightGizmos. Gizmo con forma distinta por tipo (esfera para Point, cono para Spot, flecha para Directional), dibujado para todas las luces no solo la seleccionada. Por que: autocontenido, no depende de nada, y desbloquea el debug visual de todos los niveles siguientes.

NIVEL 2 - MODELOS DE ILUMINACION (1-1.5 dias) Reescribir el bloque de specular de base.frag con 5 ramas: Lambert, Phong, Blinn-Phong, Oren-Nayar, Cook-Torrance. Uniformes por modelo y envio desde Renderer. Combo de 6 opciones (Flat + 5) y sliders condicionales segun modelo activo. Por que: el normal mapping solo se valida bien si hay specular decente. La UI ya existe, solo se amplia.

NIVEL 3 - TEXTURAS AVANZADAS: NORMAL, BUMP, POM (2-3 dias) Tres funciones en fragment shader que devuelvan normal perturbada. Normal: sample normal map y transformar con TBN a espacio mundo. Bump: derivar normal de height map con diferencias finitas. POM: ray-marching en espacio tangente sobre height map, luego sample normal. Selector de tecnica en Material, parametros bumpStrength, pomDepth, pomSteps. Dos objetos de prueba con las tres tecnicas conmutables. Por que: despues de iluminacion se ve el efecto real. POM necesita TBN correcta, por eso tangentes del Nivel 0.

NIVEL 4 - ENVIRONMENT MAPPING (0.5 dias) Sampler cubemap del skybox en shader principal. Reflexion con reflect(-I,N) y refraccion con refract(-I,N,1/ior) usando normal ya perturbada. Material con EnvMode (None/Reflect/Refract), ior, envMix. Un objeto espejo y uno vidrio. Por que: la reflexion con normal perturbada se ve bien. Reutiliza el cubemap que ya existe.

NIVEL 5 - SHADOW MAPPING DIRECCIONAL Y SPOT (2-3 dias) ShadowMap con FBO de profundidad y textura. Depth-only shader. Matriz de luz: ortho para direccional, perspective para spot con fov=2*acos(outerCutOff). Pase depth antes del principal, pase principal samplea con proj.xyz y compara con bias. Parametros: bias, strength, resolucion. PCF 3x3 para suavizado (opcional pero facil). Por que: la sombra multiplica luz directa, si ya esta bien calculada se ve correcta desde el primer momento. El env map debe quedar fuera de la sombra, buena arquitectura.

NIVEL 6 - SOMBRA PLANAR (1 dia) Matriz de proyeccion sobre plano (por defecto y=0, parametrizable). Segundo pase que dibuja geometria proyectada con shader negro semitransparente. Integrar en controlador de sombras del Nivel 5 como segunda opcion. UI: combo de modo, parametros de plano, intensidad. Por que: comparte patron de pase extra con Nivel 5, el controlador ya existe.

NIVEL 7 - DECALS (1-1.5 dias) Tecnica recomendada: proyeccion texturizada. Quad orientado a superficie, shader samplea textura y hace discard si alpha bajo umbral. Trigger desde juego: raycast contra objetos solid (reutilizar picking o ray-AABB en CPU). Parametros: tamano, orientacion, textura. Por que: no es prerequisito de nada, se beneficia de toda la infraestructura estable.

NIVEL 8 - SEPARACION DEBUG/JUEGO PARTE TECNICA (1 dia) Enum GameMode (Debug/Game). Debug: camara libre sin colisiones, UI completa, picking activo, gizmos visibles. Game: camara FPS con colisiones, UI reducida, sin picking, sin gizmos. Estilos ImGui distintos por modo. Tecla de cambio. Por que: refactor arquitectonico, cuanto mas sepas de las features que hay que exponer, mas limpio queda.
