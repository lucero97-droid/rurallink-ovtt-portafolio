# Informe de cierre experimental — RuralLink V0.4
Grupo 12 · OVTT Nexus · FIEE–UNMSM · 08/12/2026

## Estado
Piloto de integración funcional completado (4 ensayos, 484 muestras, 480 intervalos). No campaña confirmatoria. Se conserva V0.3 (30 ensayos, independiente) y el TRL 3 previamente adoptado; no validación clínica ni de campo. V0.4 es la versión con evidencia experimental más reciente; V0.5 es una corrección candidata con pruebas unitarias y replay, no una versión validada en red.

## Trazabilidad
ZIP original del piloto en evidencia/. CRC correcto, exit=0, 4 logs con PILOTO COMPLETADO, 121 muestras consecutivas por ensayo, VP8/Opus y cero errores de aplicación registrados. Los 5 hashes de código del entorno coinciden con el ZIP del banco corregido. El log identifica banco v04.2, mientras los JSONL conservan etiqueta v04.1; se resuelve la identidad mediante hashes de archivos y no se altera el original. Semillas TX/RX 1111/1112 (P2), 1121/1122 (P3), emparejadas por perfil; no garantizan idéntica secuencia de pérdidas por paquete con distintos tráficos. El analizador original reproduce byte a byte CSV y JSON. Orden P2 nativo→V0.4, P3 V0.4→nativo. P1 no ensayado en V0.4. Perfiles nominales P2 800/3000 kbps, delay NetEm 100 ms, jitter 15 ms, pérdida 2%; P3 500/2000 kbps, 125 ms, 25 ms, 4%, corte de 20 a 40 s con pérdida 100%. Valores de emulación, no mediciones del territorio.

## Resultados (nativo / V0.4, un ensayo por celda)
| Indicador global | P2 | P3 |
|---|---|---|
| FPS | 24.983 / 20.575 | 19.867 / 10.275 |
| Video kbps | 489.826 / 512.137 | 212.655 / 218.748 |
| Audio kbps | 31.782 / 31.755 | 26.618 / 26.151 |
| SSIM válido | .953518 / .958104 | .936287 / .953031 |
| Cobertura SSIM % | 100 / 100 | 75.833 / 82.500 |
| Tiempo sin cuadros nuevos % | 0 / 0 | 24.167 / 17.500 |
| Ocultamiento de muestras de audio % | 1.832 / 2.026 | 20.606 / 20.102 |
| RTP MB decimales | 7.824 / 8.158 | 3.589 / 3.673 |
| Recuperación confirmada s | no aplica | 12.985 / 4.983 |

P2: FPS −17.65%, datos +4.27%, SSIM +.004586. P3: FPS −48.28%, datos +2.35%, tiempo sin cuadros −6.67 puntos porcentuales, SSIM +.016744. Recuperación confirmada en ambos brazos: diferencia −8.002 s (−61.63% observada). Criterio: a partir de restauración efectiva, primer final de tres intervalos consecutivos con incrementos de cuadros decodificados y paquetes de audio, intervalos ≤2.5 s. No equivale a tiempo hasta primer cuadro, ni garantiza recuperación permanente. Ambos brazos incluyen el mismo reinicio ICE; no atribuir la recuperación al supervisor. En P3 los SSIM tienen coberturas diferentes y se condicionan a cuadros válidos; no son comparables como calidad integral. El volumen RTP es payload de contadores recibidos, no consumo tarifario ni tráfico de enlace completo. Las métricas son proxies técnicos de QoE; no MOS, utilidad diagnóstica ni validación clínica.

## Resolución y modo contextual
Para cada intervalo con delta framesDecoded > 0 y mismo ID de estadística, se cuenta la resolución reportada al final del intervalo. No se afirma que todos los cuadros de ese intervalo tengan esa resolución. Inspección (75–120 s): ambos perfiles y políticas tienen 45/45 intervalos activos; V0.4 registra 1280×720 en 35/45 (77.78%), nativo 0/45 (0%). P2 nativo registra 640×360 en 45/45; V0.4 los otros 10 son 640×360. P3 nativo 480×270 en 25, 640×360 en 20; V0.4 los otros 10 son 320×180. FPS de inspección P2 25.155/19.089; P3 26.200/8.756. SSIM de inspección P2 .952827/.949564, P3 .950804/.942287: la mayor resolución no equivale automáticamente a mejor SSIM ni utilidad clínica. Se observa un compromiso resolución/fluidez, no superioridad global.

## Defecto residual y corrección candidata
En V0.4, el controlador exige transport.iceState conectado/completado Y selected candidate pair state succeeded. Se observan 12 (P2) y 20 (P3) muestras con transporte conectado y par seleccionado in-progress; 12 y 16 respectivamente acompañadas de cuadros nuevos. El filtro invalida feedback y vuelve a balanced, luego retorna al modo contextual. Cambios de configuración 27/30, aplicaciones registradas 27/31 (una reaplicación extra P3). No se alcanzó modo degradado ni se ordenó un límite bitrate en ninguno de los pilotos; todas las aplicaciones mantuvieron active=true. No se ha validado ese tercer modo en red. No se puede aislar cuánto de la reducción FPS se debe a oscilaciones, política de resolución o variabilidad del enlace.

V0.5 candidata: aceptar estado in-progress exclusivamente para un par actualmente seleccionado, identificado y con ICE del transporte conectado/completado; mantener rechazo de failed, desconexión, cambios de ID y deltas inválidos. Cambio puntual sin modificar umbrales ni perfiles. 11/11 pruebas unitarias superadas. Replay sobre 242 muestras de V0.4: cambios 27→3 P2, 30→8 P3; muestras feedback_missing 25→1 y 49→17; modo degradado 0→0 y 0→3, tope de bitrate 0→0 y 0→3. Esto refleja decisiones contrafactuales sobre trazas fijas: no puede predecir FPS, SSIM, consumo o recuperación ni asegurar que el cambio sea favorable. V0.5 no integrada en banco ni ejecutada en red; no usar su replay como resultado experimental. Se conserva código/diff y pruebas para seguimiento.

## Decisión de cierre
La pregunta de ingeniería queda contestada de manera exploratoria: la política de V0.4 favorece resolución reportada durante inspección frente al comparador, con pérdida de fluidez y pequeño incremento de tráfico. El problema de desactivación deliberada se elimina del piloto P2; P3 se recupera en ambos brazos tras incorporar reinicio ICE compartido. No se demuestra reducción de consumo ni superioridad general. Priorizar entrega del Capstone con esta evidencia y límites, no realizar nuevos ensayos por obligación artificial. Si se requiere confirmación: congelar política candidata y criterios antes de nuevos datos, validar integración en banco, ejecutar P1/P2/P3 con cinco pares por perfil, semillas nuevas y orden alternado, reportar diferencias por par y su incertidumbre a nivel ensayo (no tratar muestras como réplicas), conservar fallos y declarar el piloto como exploratorio. La campaña V0.3 no debe mezclarse con V0.4/V0.5 porque cambió banco y recuperación ICE.
