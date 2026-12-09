# RuralLink | Viabilidad integral y sostenibilidad

**Grupo 12 — OVTT Nexus · UNMSM, FIEE, EPIT · Servicios e Innovación en Telecomunicaciones · 2026-II**  
Docente: Mg. Jesús Otto Villanueva Napurí · Fecha: 8 de diciembre de 2026 · Revisión C1  
**Estado:** cierre documental condicionado; propuesta de texto para integración en el capítulo VII del Capstone. Aprobación humana pendiente.

## 1. Dictamen ejecutivo y auditoría

RuralLink es una prueba de concepto de software que complementa la adaptación nativa WebRTC para comunicación audiovisual rural, con aplicación simulada al seguimiento dermatológico no crítico. Marcas, Castrovirreyna, Huancavelica es referencia documental, no sitio medido ni sede confirmada. V0.4, último prototipo ensayado, favorece resolución reportada en inspección, con menor fluidez y mayor RTP; V0.5 es candidata. Se conserva TRL 3. El escenario financiero de proveedor a tres años, sin ahorro de datos acreditado, estima CAPEX S/ 6 000, OPEX S/ 1 836,79/año, VAN S/ 1 117,13 y TIR 22,56%, con ingreso hipotético S/ 400/mes y COK real 12%. El equilibrio descontado exige S/ 361,24/mes. No se acredita rentabilidad comercial, eficiencia energética ni utilidad clínica. Se recomienda cerrar académicamente y condicionar cualquier piloto institucional a validación técnica, privacidad, seguridad, contratación, demanda y presupuesto.

**Clasificación de evidencia:** V = verificado en documentos o archivos consultados (si experimental, limitado a la campaña); R = reportado en R5/B1, original independiente no recuperado; E = estimación paramétrica; S = supuesto no validado; P = proyección o meta propuesta; ND = no disponible. Ningún valor E/S/P se presenta como resultado medido.

| Insumo auditado | Resultado y decisión |
|---|---|
| A: ZIP cierre ingeniería 0812 | CRC correcto; 19/19 hashes coincidentes. Acta V2, informe V0.4, métricas, replay y antecedentes revisados; no se repiten ensayos. |
| B: ZIP Frente B B1 | CRC correcto; 14/14 hashes coincidentes. Informe, acta y productos actualizados; conservar sin repetir corpus ni búsqueda. |
| R5, pp. 9–13, recuperado de Library | Presupuesto, flujo, sensibilidades, normas, energía e indicadores recuperados. Originales RL-VIA-01/02 y script/CSV R5 no localizados de forma independiente; no simular acceso. |
| IT-SI-01, pp. 6–9, 10–13; guía Capstone, sílabo RA4 | Exige costo, ingreso, VAN/TIR 3–5 años, equilibrio, requisitos, estándares, marco normativo, ODS, impacto, resiliencia y matriz. C1 aporta capítulo VII y anexos; no sustituye capítulo de ingeniería ni portafolio. |
| Material docente semanas 4.1, 5.1 fiscalización, 6.1 banda ancha, 6.2 VT | Aplicar roles MTC/OSIPTEL, separar acceso de aplicación, considerar alternativas, energía y vigilancia. No trasladar normas RF o valores didácticos como medición. |

**Control de cambios:** conservar CAPEX, tasa, precio hipotético, horizonte y costos fijos R5; sustituir únicamente el supuesto de consumo TURN y consecuencias financieras; reemplazar indicadores de ahorro y actualizar recuperación, fluidez y detalle. Mantener escenarios R5 como históricos; C1 añade sensibilidades explícitas. Las metas no son compromisos ni resultados del equipo.

## 2. Viabilidad técnica y propuesta de valor

El controlador contextual complementa, no reemplaza, el control de congestión nativo de WebRTC. Los modos de conversación e inspección ajustan parámetros audiovisuales por tarea; el modo degradado no se validó en red. El servicio utiliza terminales con cámara/micrófono y navegador compatible, señalización, STUN/TURN cuando sea necesario y acceso IP existente. La entidad aporta conectividad, terminales, energía y personal; la aplicación no construye una red de acceso. Comparador obligatorio: WebRTC nativo con mismo reinicio ICE.

| Evidencia de A (V) | Nativo / V0.4 P2 | Nativo / V0.4 P3 |
|---|---:|---:|
| FPS global | 24,983 / 20,575 | 19,867 / 10,275 |
| RTP recibido, MB decimales/120 s | 7,824112 / 8,158365 | 3,589088 / 3,673475 |
| Variación RTP | +4,27% | +2,35% |
| Sin cuadros nuevos, tiempo | 0 / 0% | 24,167 / 17,500% |
| Recuperación confirmada, s | No aplica | 12,985 / 4,983 |
| Intervalos activos inspección con resolución final 720p | 0/45 / 35/45 | 0/45 / 35/45 |
| SSIM global condicionado a cuadros válidos | 0,953518 / 0,958104 | 0,936287 / 0,953031 |
| Cobertura SSIM | 100 / 100% | 75,833 / 82,500% |

Cuatro ensayos, 484 muestras, un par por perfil; medios sintéticos unidireccionales y red emulada. 720p es resolución reportada al final del intervalo activo, no de todos los cuadros ni utilidad diagnóstica. En inspección FPS P2 25,155/19,089 y P3 26,200/8,756; SSIM de inspección disminuyó en V0.4. La recuperación requiere tres intervalos consecutivos con incrementos de cuadros y audio después de restauración; ambos brazos tienen reinicio ICE común. No se aísla efecto causal del controlador. No afirmar superioridad, QoE subjetiva, disponibilidad operativa o ahorro. P1 no ensayado. V0.3 (30 ensayos, 3 630 muestras) queda separado: P3 0/5 recuperaciones por brazo. V0.5: 11/11 unitarias, replay de 242 muestras, cambios de configuración P2 27→3, P3 30→8; no resultados de red.

**Requisitos y opciones:** navegador que soporte WebRTC/VP8/Opus y estadísticas, terminal y energía, DNS/TLS, señalización autenticada, TURN configurado, pruebas de audio/video bidireccional, accesibilidad y protocolo de contingencia. Referencias de interoperabilidad B1: W3C WebRTC y WebRTC Stats; IETF RFC 8836 (congestión RTC), 8445 (ICE), 8656 (TURN), 8827 (seguridad WebRTC), 7741 (VP8 RTP) y 7587 (Opus RTP). Son referencias de diseño, no certificaciones. IEEE 802.11 o 3GPP e ITU-T G.984/G.9807.1 aplican al acceso que seleccione el operador, no al algoritmo. No es necesario adoptar L4S/6G ni SDN para esta versión.

| Acceso (condicionado a sitio) | Ventaja y restricción | Decisión |
|---|---|---|
| FTTH | Alta capacidad, planta pasiva; depende de despliegue y energía terminal | Preferir si disponible, servicio y costo aceptables |
| HFC/DOCSIS | Reutiliza red existente; canal compartido y subida variable | Evaluar si existe cobertura |
| FWA 4G/5G | Despliegue flexible; señal, contención y energía | Medición in situ, operador habilitado |
| LEO | Alternativa remota; cielo despejado, handovers, energía y costos | Solo si pruebas y contrato justifican; no asumir disponibilidad |

No hay mediciones físicas en Marcas. Verificar ancho de banda de subida/bajada, RTT, jitter, pérdida, cortes y cobertura por horas, energía y costos por enlace. No fijar umbrales clínicos post hoc. En 2027 congelar protocolo por modo, integrar V0.5 solo como candidata, ejecutar P1/P2/P3 con cinco pares por perfil, semillas nuevas, orden alternado y bidireccionalidad; registrar fallos, incertidumbre por ensayo, tiempo sin cuadros, FPS, resolución, audio y RTP. Criterios clínicos solo con entidad competente y autorización. Mantener nativo o rediseñar si no se acredita valor incremental.

## 3. Modelo de negocio y propuesta de valor

**Segmento inicial:** IPRESS/red de salud rural que ya dispone de acceso y terminales; comprador hipotético: entidad sanitaria pública o privada con presupuesto. Usuarios: personal sanitario y especialista remoto; beneficiarios potenciales: pacientes de seguimiento no crítico. No hay IPRESS contratante, entrevista, disposición a pagar ni demanda acreditada. No se vende diagnóstico ni conectividad.

| Bloque Canvas | Hipótesis / diseño |
|---|---|
| Propuesta de valor | Ajuste contextual conversación/inspección y transparencia de métricas; posible detalle espacial bajo variabilidad, con compromiso de FPS. Validar valor frente a nativo por tarea. |
| Segmentos | IPRESS, redes/DIRESA/GORE, entidades con necesidad de coordinación remota; no mercado cuantificado. |
| Canales | Demostración sintética, coordinación TI/salud, procedimientos de adquisición aplicables. |
| Relaciones | Incorporación, capacitación, soporte, actualización y acuerdos de nivel de servicio tras validación. |
| Ingresos | Suscripción institucional hipotética S/ 400/mes por una unidad piloto; no contrato; no cobro a paciente, publicidad ni monetización de datos. |
| Recursos | Código, personal técnico, servidor, credenciales TURN, documentación, soporte y pruebas. |
| Actividades | Integración, seguridad, mantenimiento, pruebas comparativas, formación, monitoreo técnico y gestión de incidentes. |
| Socios potenciales | IPRESS, operador autorizado, proveedores de infraestructura, UNMSM; no convenios afirmados. |
| Costos | CAPEX desarrollo, operación servidor/relay/soporte, requisitos de privacidad y cumplimiento, eventualmente infraestructura y capacitación adicional. |

**Posicionamiento:** WebRTC nativo es alternativa directa; Zoom, Teams, LiveKit y Daily son referencias de mercado/infraestructura, Proximie referente especializado (B1). No fueron comparados clínicamente ni comercialmente. Diferenciación propuesta: política contextual por tarea y evaluación reproducible en perfiles variables, no novedad mundial ni ahorro. Si una solución existente cumple mejor, preferirla. Validación de negocio (P): 1) identificar decisor/usuario y restricciones de compra; 2) contrastar necesidad y alternativas mediante entrevistas autorizadas, sin inventar resultados; 3) demostrar con medios sintéticos; 4) solicitar carta de interés no vinculante y cotizaciones; 5) construir TCO institucional y comparar con nativo; 6) solo entonces negociar piloto y condiciones de servicio. Indicadores de decisión: compromiso documentado, presupuesto aprobado, criterios por tarea, precio efectivo y costos reales. Sin evidencia, no contabilizar ventas.

## 4. Viabilidad económica (proveedor hipotético)

Horizonte 2027–2029, año 0 en 2026; soles constantes, COK real 12% (S), sin impuestos, deuda, inflación, capital de trabajo ni residual. Ingreso anual S/ 4 800 (S) desde año 1; cronograma financiero ilustrativo, no calendario de despliegue autorizado: roadmap B1 prevé piloto relevante 2029 si supera puertas. No presentar ingresos 2027–28 como previstos/contratados. Si se desplaza inicio, recalcular. Infraestructura y terminales existentes (S), sin costo de acceso propio ni hardware nuevo. Es evaluación incremental de proveedor, no TCO de IPRESS ni evaluación social.

| CAPEX R5 conservado (E) | Horas | S/ |
|---|---:|---:|
| Controlador | 35 | 1 400 |
| Reconexión | 20 | 800 |
| Interfaz | 20 | 800 |
| Integración | 15 | 600 |
| Autenticación/seguridad | 20 | 800 |
| Pruebas | 20 | 800 |
| Documentación/capacitación | 15 | 600 |
| Reserva | — | 200 |
| **Total** | **145** | **6 000** |

R5 estima tarifa S/ 40/h a partir de referencia salarial reportada S/ 4 320/mes, 173,33 h/mes y factor indirecto 1,60; no se localizó fuente salarial original independiente. Presupuesto de ingeniería conceptual, no desembolso ni estimación exhaustiva de producción. No capitalizar como hecho contable. Revisar esfuerzo de V0.5, seguridad, soporte y capacitación con cotizaciones; no duplicar partidas ya contenidas.

| OPEX mensual | R5 histórico | C1 sin ahorro |
|---|---:|---:|
| Servidor: USD 6 × 3,60 | 21,60 | 21,60 |
| TURN | 24,12 | 27,186 |
| Mantenimiento: 2 h × S/ 40 | 80,00 | 80,00 |
| Monitoreo/respaldo | 20,00 | 20,00 |
| Reserva | 4,28 | 4,28 |
| **Total mensual** | **150,00** | **153,066** |
| **Total anual** | **1 800,00** | **1 836,792** |

### Corrección de tráfico y costos

R5 estimaba 120 sesiones/mes de 20 min, mezcla 60% P1 y 40% P2, 246,25 GB/año nativo y 218,45 GB/año V0.3 (11,29%; ahorro 27,80 GB/año). Proyección histórica, no factura. V0.4 no ensayó P1, aumenta RTP en P2 y P3, y no acredita ahorro. No aplicar 60/40 a V0.4. Se conserva como reserva de presupuesto la proyección del comparador nativo R5 (246,25/12 = 20,520833 GB/mes unidireccional), sin descuento. Esta decisión prudencial no constituye estimación de consumo real V0.4 ni garantía de cota superior. Con los factores R5: 2 direcciones, 1,15 overhead, 20% relay, USD 0,80/GB y TC S/ 3,60/USD (S), TURN = 20,520833 × 2 × 1,15 × 0,20 × 0,80 × 3,60 = S/ 27,186/mes. Twilio publica USD 0,80/GB para São Paulo [F1]; no cotización ni región contratada; validar base de facturación, impuestos, transferencia internacional y uso real. DigitalOcean USD 6/mes permanece referencia R5 no verificada como configuración contratada.

Como escenario de carga, no previsión, aplicar +4,27% a la reserva R5: TURN S/ 28,35/mes, OPEX S/ 154,23. No multiplicar P3 por una proporción de demanda: el corte reduce tráfico y no implica eficiencia. Si se ilustrara un mes íntegro con tasas constantes del ensayo P2, 8,158365 MB/120 s × 10 × 120/1000 = 9,790 GB RTP unidireccionales; es una extrapolación artificial de 120 s y no se usa para bajar presupuesto. OPEX real exige medición bidireccional, sesiones representativas y facturación.

### Flujo de caja corregido

| S/ | 2026 (0) | 2027 (1) | 2028 (2) | 2029 (3) |
|---|---:|---:|---:|---:|
| Ingresos | 0 | 4 800 | 4 800 | 4 800 |
| CAPEX | −6 000 | 0 | 0 | 0 |
| OPEX | 0 | −1 836,792 | −1 836,792 | −1 836,792 |
| Flujo neto | −6 000 | 2 963,208 | 2 963,208 | 2 963,208 |
| Acumulado | −6 000 | −3 036,792 | −73,584 | 2 889,624 |

Factor anualidad A = 1/(1+0,12) + 1/(1+0,12)^2 + 1/(1+0,12)^3 = 2,401831. VAN = −6 000 + 2 963,208 A = **S/ 1 117,13**. TIR, raíz de VAN=0, **22,56%**. Recuperación simple y descontada al cierre de año 3 (interpolaciones 2,02 y 2,47 años, respectivamente). Equilibrio operativo mensual S/ 153,066 sin recuperar inversión; equilibrio financiero a 3 años = OPEX mensual + CAPEX/(12 A) = **S/ 361,24/mes**; margen sobre tarifa supuesta S/ 38,76/mes (9,69% del precio), 90,31% de ingreso mensual efectivo requerido. CAPEX máximo con demás supuestos constantes S/ 7 117,13; OPEX máximo S/ 191,83/mes. El R5 histórico mantiene VAN S/ 1 205,49, TIR 23,38%, umbral S/ 358,17; diferencia C1 VAN −S/ 88,37. No se requiere rehacer el cálculo original.

### Sensibilidad y decisión

| Escenario C1 (sin probabilidades) | CAPEX S/ | OPEX S/mes | Ingreso S/mes | VAN S/ | TIR |
|---|---:|---:|---:|---:|---:|
| Sin contrato | 6 000 | 153,07 | 0 | −10 411,66 | No definida |
| Pesimista conjunto (costos +20%, ingreso −20%) | 7 200 | 183,68 | 320 | −3 270,97 | −16,97% |
| Referencia | 6 000 | 153,07 | 400 | 1 117,13 | 22,56% |
| Optimista (precio hipotético S/ 500) | 6 000 | 153,07 | 500 | 3 999,32 | 47,97% |
| Costos +20% ambos | 7 200 | 183,68 | 400 | −965,21 | 4,03% |
| Ingreso −20% | 6 000 | 153,07 | 320 | −1 188,63 | 0,08% |
| Cumplimiento adicional (CAPEX +1 000; OPEX +50/mes) | 7 000 | 203,07 | 400 | −1 323,97 | 0,64% |
| Relay 100% | 6 000 | 261,81 | 400 | −2 017,09 | −8,81% |
| Estrés RTP +4,27% | 6 000 | 154,23 | 400 | 1 083,67 | 22,25% |

C1 no recuperó parámetros de pesimista/optimista R5 independientes; define sus propios escenarios explícitos. Sin contrato representa incurrir en gastos completos sin ingresos, no decisión recomendada. El retraso de ventas es crítico: si el ingreso empieza solo en 2029 y CAPEX/OPEX se mantienen desde 2026/2027, VAN = −S/ 6 995,12 aprox. (−6 000 − 1 836,792 A + 4 800/1,12³); cronograma de contratación debe preceder costos irrecuperables. No tratar los años del flujo como hitos aprobados. La conveniencia para IPRESS es otra perspectiva: tarifa anual hipotética S/ 4 800, más conectividad, equipos, formación, tiempo y energía no incluidos. En tarifa plana el ahorro marginal de datos puede ser nulo; para V0.4 no hay ahorro demostrado. No se monetizan viajes, consultas, diagnósticos o CO₂ evitados. Evaluar TCO comparativo con solución nativa, valor incremental verificable por tarea y presupuesto antes de inversión. Se incluye hoja de cálculo editable C1; los resultados se contrastaron con numpy_financial.

## 5. Viabilidad normativa, telesalud y protección de datos

La prueba sintética no presta servicios clínicos ni opera infraestructura radioeléctrica. No se identifica necesidad de concesión propia para el laboratorio. No obstante, la explotación comercial de un servicio gestionado debe clasificarse antes de contratar: software sobre acceso de terceros no equivale automáticamente a concesionario; si encuadra en servicio de valor añadido, el MTC contempla inscripción específica [F2]. No revender acceso ni operar estaciones sin revisar habilitación. El análisis es de aplicabilidad preliminar, no dictamen legal ni auditoría de todas las modificatorias.

| Marco / actualización oficial | Aplicabilidad y control requerido antes de campo |
|---|---|
| TUO Ley Telecomunicaciones DS 013-93-TCC; DS 020-2007-MTC y modificatorias; Ley 29904 [F2] | Proveedor: confirmar clasificación contractual MTC, registro de valor añadido si procede. Operador: habilitación del acceso. |
| PNAF RM 0597-2023-MTC/01.03 y cambios; MTC [F3] | No se asignan bandas propias. Operador/instalador: verificar frecuencias, potencias, homologación, permisos y RNI si aplica a equipos/estaciones. No se hicieron mediciones RF. |
| Reglamento General de Calidad Res. 214-2024-CD/OSIPTEL; modificatoria 128-2026-CD/OSIPTEL [F4] | Operador de servicios públicos: verificar texto consolidado, SLA y parámetros regulatorios. FPS/SSIM/ICE emulados no son certificación de QoS regulatoria. |
| Ley 30421, DL 1490, DS 005-2021-SA; RM 664-2025/MINSA NTS 235; RM 293-2026/MINSA Plan Nacional 2026 [F5] | IPRESS define modalidad, profesionales habilitados, consentimiento informado cuando corresponda, registro en historia clínica, continuidad, derivación y responsabilidad sanitaria. RuralLink es herramienta, no prestador sanitario por sí mismo. Plan 2026 no es permiso. |
| Ley 29733 y DS 016-2024-JUS [F6] | Datos de salud sensibles. Identificar titular/responsable y encargado, base jurídica, avisos, derechos, minimización, seguridad, retención, contratos, registro de bancos cuando proceda, transferencias internacionales y oficial de datos si corresponde. |
| Ley 32069; DS 009-2025-EF y modificación DS 001-2026-EF [F7] | Entidad pública: presupuesto, procedimiento, requisitos y expediente; no inferir contratación directa ni compromiso. Revisar normativa aplicable al momento. |
| DS 009-2019-MINAM, RAEE [F8] | Inventario de equipos, segregación, almacenamiento y entrega a sistema/operador autorizado según rol; no mezclar RAEE con residuos comunes. |

### Diseño de privacidad y seguridad (P, no implementado/verificado en su totalidad)

Flujo previsto: terminal A/B → señalización protegida para autenticación y establecimiento de sesión → medios WebRTC directos o a través de TURN → estadísticas minimizadas, separadas de historia clínica; IPRESS registra atención en su sistema autorizado. No grabar audio/video por defecto; no publicar sesiones, SDP, IP, rutas de usuario o identificadores. Validar HTTPS/WSS y DTLS-SRTP, credenciales TURN temporales, control de acceso por rol, gestión de secretos y actualizaciones, pruebas de vulnerabilidades, cifrado de datos almacenados, segregación de entornos, copias y restauración, bitácora sin datos clínicos, acceso y eliminación según política. No afirmar E2EE de una arquitectura no auditada. Identificar ubicación de servidores/relay, transferencias, subencargados y contratos; usar datos sintéticos hasta autorización. La entidad define retención clínica conforme a norma; logs técnicos con mínimo plazo justificado, no retención arbitraria. Revisar derechos de titulares, base jurídica del tratamiento y consentimiento clínico como requisitos distintos; no asumir que uno reemplaza al otro.

Responsabilidad propuesta: IPRESS decide finalidad, base jurídica, historia y atención; proveedor software actúa como encargado cuando trate datos por cuenta de IPRESS (confirmar roles reales y contratos); operador aporta enlace; proveedores cloud/TURN pueden ser subencargados. Protocolo de incidentes: detectar, contener, conservar evidencia protegida, informar al responsable sin demora; evaluar notificación a ANPD y afectados en los supuestos del nuevo reglamento (plazo general de 48 horas desde conocimiento cuando corresponda; validar alcance y excepciones con asesoría). Definir responsable y simulacro antes de campo. No atender emergencias, no emitir diagnóstico automatizado; ante calidad insuficiente, detener y activar derivación/alternativa definida por IPRESS. Para investigación con personas: aprobación institucional y ética cuando corresponda, consentimiento, protocolo y seguridad. C1 no autoriza usar pacientes.

## 6. Sostenibilidad energética, ambiental y social

R5 conserva 120 sesiones/mes × 20 min × 12/60 = 480 h/año (S), 1 440 sesiones/año y 4 320 en tres años, no pacientes ni consultas exitosas. La energía incremental se evalúa con ΔE = (P_RuralLink − P_nativo) × horas/1000 (kWh), midiendo ambos terminales bajo misma tarea, más servidor/relay y red cuando haya datos atribuibles. Para ΔP agregado −5/0/+5 W y factor didáctico 0,2 kg CO₂e/kWh (S, no factor oficial peruano), ΔE = −2,4/0/+2,4 kWh/año; ΔCO₂e = −0,48/0/+0,48 kg/año. No se midió potencia ni huella; no convertir GB en emisiones ni atribuir consumo de acceso compartido.

| Tecnología acceso: potencia orientativa docente (R5 / semana 6.1) | W | kWh durante 480 h/año |
|---|---:|---:|
| FTTH | 8 | 3,84 |
| HFC | 12 | 5,76 |
| FWA | 20 | 9,60 |
| LEO | 75 | 36,00 |

Estos valores son ilustrativos de equipos de acceso, no consumo de toda la red ni comparación de dispositivos específicos. Medición previa al piloto: wattímetro por terminal y acceso, registrar reposo, conversación, inspección y reconexión, duración, Wh, sesiones completadas, uso del relay y condiciones; comparar por tarea y por hora útil, reportar incertidumbre. Inventario de consumo de cloud con datos del proveedor y factor de emisión pertinente verificado para periodo y región. Evaluar consumo standby 24/7 separado de la ventana de sesiones; no duplicar energía. Reutilizar equipos compatibles, mantenimiento preventivo, reparabilidad, actualización de software y RAEE. Evaluar UPS/solar únicamente con mediciones de cortes, demanda y radiación local; dimensionar energía de respaldo Wh = P crítica × horas/(eficiencia × fracción utilizable de batería), sin inventar cargas o cotizar paneles. Incluir costos de respaldo si no existe. Clima y geopolítica: energía, cortes, dependencia de satélite/nube, divisas y portabilidad; E2 exige redundancia operativa, E3 formación/adopción, E4 detener escala, E1 comparar nativo.

Impacto potencial: acceso a coordinación remota y apoyo a personal de salud; no se han medido beneficios clínicos, reducción de viajes, satisfacción o adopción. Proponer co-diseño en lengua y formatos pertinentes, interfaz comprensible, capacitación práctica, canal accesible alternativo, y participación voluntaria sin trasladar costo al paciente. No asumir lengua, alfabetización o preferencias de Marcas. Documentar usuarios elegibles y barreras con autorización; revisar si el servicio excluye a personas sin dispositivos o con discapacidad. La IPRESS decide continuidad asistencial; RuralLink nunca es sustituto automático de consulta presencial.

### Indicadores propios alineados a ODS (no indicadores oficiales ONU)

Metas 2029 propuestas, condicionadas a G1–G3 y acuerdo institucional. ND = no medido; cero acreditado no demuestra ausencia real. Valores de laboratorio no son línea base territorial. Metas técnicas requieren criterios predefinidos de aceptabilidad por modo; no equivalen a umbrales clínicos.

| ID / ODS | Indicador y línea base V0.4 | Meta propuesta / método, frecuencia y responsable |
|---|---|---|
| I01 / 3.8 | % tiempo con nuevos cuadros P2: 100% en piloto por brazo; V0.3 93% histórico | ≥95% en campaña nueva por perfil P2 y modo; tiempo válido con deltas/tiempo conocido, por ensayo; ingeniería |
| I02 / 3.8 | Recuperación P3: 1/1 por brazo; 4,983 s V0.4 vs 12,985 nativo | ≥95% observada en campaña ampliada (p.ej., ≥19/20 cortes válidos), informar n/IC; no confundir con 5 pares confirmatorios; ingeniería |
| I03 / 9.1 | ΔRTP vs nativo: +4,27% P2; +2,35% P3; P1 ND | ≤0% si mantiene calidad aceptable (meta aspiracional, no condición ya lograda); medir RTP y bytes facturados por ensayo/campaña; ingeniería/TI |
| I04 / 9.1 | % terminales reutilizados: ND | ≥80% de terminales utilizados; inventario activos reutilizados/total, anual; IPRESS/TI |
| I05 / 10.2 | Sedes con piloto autorizado: 0 acreditadas | 1, acta/autorización y prueba aceptada, anual; coordinación/IPRESS |
| I06 / 10.2 | Profesionales capacitados: 0 acreditados | ≥4, registro y ejercicio de contingencia aprobado, semestral; IPRESS |
| I07 / 9.1, 3.8 | Inspección 720p: 35/45 intervalos activos por perfil; FPS inspección P2 19,089/P3 8,756 | ≥75% intervalos activos 720p y cumplir margen FPS/audio predefinido; por campaña; ingeniería, validación de tarea por IPRESS |
| I08 / 13.2 | Energía incremental Wh/h útil: ND | Medir 100% de configuraciones comparadas, ΔE ≤0 si no deteriora calidad (aspiración); wattímetro y datos nube, por campaña; TI |
| I09 / 12.5 | RAEE gestionados correctamente: ND | 100% de RAEE generados con comprobante de entrega; si ninguno, N/A; anual; responsable activos |
| I10 / 10.2 | Barreras de acceso y comprensión: ND | Registrar evaluación accesible y plan de mitigación en 100% de sedes piloto; antes de campo, coordinación/IPRESS |

I02 es frecuencia observada, no garantía de fiabilidad poblacional; con 5 cortes, 5/5 no permite demostrar probabilidad ≥95%. I03 sustituye el anterior objetivo de 10% reducción RTP basado en V0.3; ahora se reconoce incremento y objetivo condicional. I07 impide tratar resolución como único éxito. I08/09/10 amplían metas R5; no declarar metas cumplidas. Vinculación ODS 3.8 acceso a servicios, 9.1 infraestructura resiliente, 10.2 inclusión, 13.2 gestión climática y 12.5 residuos: contribuciones indirectas potenciales, no mejora oficial de indicadores de país.

## 7. Matriz integral, riesgos y condiciones de implementación

| Dimensión | Juicio actual | Evidencia / condición de paso |
|---|---|---|
| Técnica | Media, exploratoria | TRL 3, compromiso resolución/FPS, recuperación compartida; ensayo confirmatorio, modo degradado, P1, seguridad y pruebas representativas pendientes |
| Económica | Media condicionada | VAN positivo solo con hipótesis; ingresos, costos reales, cronograma y TCO institucional pendientes |
| Normativa | Compatible preliminarmente con laboratorio; campo condicionado | Normas identificadas y actualizadas; clasificación MTC, IPRESS, privacidad, contratación y seguridad deben verificarse |
| Social | Pertinencia potencial, no acreditación de impacto | No entrevistas, sede ni adopción; co-diseño, formación, consentimiento y contingencia |
| Ambiental | Potencial sin evidencia de reducción | Energía no medida; inventario, RAEE, medición incremental y respaldo |

Matriz cualitativa de riesgo P (probabilidad) e I (impacto), Alta/Media/Baja como juicio propuesto, no frecuencias observadas. Responsable por función, no asignación individual ni firma. Alta prioridad si impacto alto y riesgo bloquea puerta.

| Riesgo / P–I | Mitigación / disparador | Responsable / puerta |
|---|---|---|
| Oscilación y baja fluidez / A–A | Congelar protocolo, verificar V0.5, volver a nativo si incumple criterios | Ingeniería G1 |
| Red/energía/corte / A–A | Medir sitio, respaldo dimensionado, alternativa de atención, no confiar en solo un enlace | TI/IPRESS G2–G3 |
| Privacidad/ataque / M–A | Modelo de amenazas, revisión contratos, TLS, credenciales, pruebas e incidentes; datos sintéticos hasta pasar | TI/privacidad G2 |
| Confundir resolución con diagnóstico / M–A | Criterios por tarea, evaluación autorizada, contingencia y límites; no emergencias | IPRESS G3 |
| Falta de contrato o retraso / A–A | Compromiso y presupuesto antes de gastos; recalcular fechas | Coordinación G2 |
| Costos y relay/TC / M–A | Medir facturación, cotizar soporte y seguridad, presupuesto máximo; revaluar si VAN≤0 | Economía G2 |
| Dependencia nube/satélite / M–M | Portabilidad, alternativas, revisión precios y transferencias | TI/OVTT G2–G4 |
| Falta de adopción o barrera cultural / M–A | Co-diseño, capacitación, accesibilidad, alternativas; no escalar sin uso documentado | IPRESS G3–G4 |
| RAEE / M–M | Reutilización, inventario, entrega autorizada | Activos G3–G4 |
| Clasificación/licencias y contratación / M–A | Verificar alcance MTC y procedimiento, condiciones de IPRESS | Coordinación/legal G2–G3 |

**Puertas del roadmap B1:** G1 2027: campaña independiente y criterios ex ante; no avanzar si errores críticos o falta de utilidad técnica. G2 2028: seguridad, privacidad, clasificación contractual, costos, energía y pruebas representativas, confirmar financiación; TRL 4–5 solo si demostrado. G3 2029: piloto autorizado, consentimiento y registros aplicables, entidad responsable, formación, contingencia y medición ODS. G4 2030: evaluar uso, costo, replicabilidad y mantenimiento; escalar, rediseñar o detener. Son plazos de investigación propuestos, no autorizaciones. Si la entidad no existe, no ejecutar G3. Para cierre académico hoy se mantienen pendientes de despliegue claramente declarados, no se requieren experimentos clínicos ni nuevos ensayos.

## 8. Texto breve para integrar en R5 y control de rúbrica

**Capítulo VII, viabilidad (texto insertable).** La propuesta opera sobre infraestructura IP existente, con viabilidad técnica exploratoria TRL 3. V0.4 alcanza resolución final reportada de 720p en 35/45 intervalos activos de inspección por perfil P2/P3 frente a 0/45 nativo, con menor FPS y mayor RTP. La recuperación P3 fue 4,983 frente a 12,985 s, con reinicio ICE común; no demuestra superioridad causal. V0.5 queda como candidata. El modelo financiero paramétrico del proveedor conserva inversión S/ 6 000, ingreso hipotético S/ 400/mes y COK 12% real a tres años. Sin acreditar ahorro de tráfico de V0.3, usa reserva nativa R5 de 246,25 GB/año como supuesto prudencial; OPEX S/ 1 836,79/año, VAN S/ 1 117,13 y TIR 22,56%, equilibrio S/ 361,24/mes. Sobrecostos de 20%, ingresos menores o mayor cumplimiento revierten el VAN. No hay contrato ni validación de TCO institucional. El marco peruano comprende telecomunicaciones, telesalud, datos personales y contratación pública; el uso con personas requiere autorización y salvaguardas. Se vincula a ODS 3, 9, 10, 12 y 13 mediante indicadores propios y metas condicionadas; no se acreditan ahorros ambientales ni resultados clínicos. La recomendación es validar técnica, seguridad, demanda, energía y costos antes del piloto; conservar alternativa nativa si no hay valor incremental.

| IT-SI-01 / RA4 | Insumo C1 | Estado |
|---|---|---|
| Análisis técnico, estándares y plan (p. 7) | §2 y §7; A/B | Documentado; pruebas futuras pendientes |
| Costos, ingresos, VAN/TIR y equilibrio (p. 7) | §4 y XLSX | Calculado bajo supuestos |
| Licencias, espectro y seguridad (p. 8) | §5 | Fuentes identificadas; aplicación contractual pendiente |
| Ambiental, social, ODS, resiliencia y matriz (p. 8) | §§6–7 | Documentado; no impacto medido |
| Capítulo VII y conclusiones (pp. 10–13) | §8, acta consolidada | Texto listo para integración D, no informe final completo |
| Prospectiva sistémica, APA y Human+AI (p. 13) | B1 y C1; fuentes abajo | Revisar citas y autoría en D |

**Human+AI:** ChatGPT inspeccionó manifiestos, recuperó R5, contrastó fuentes oficiales puntuales, construyó modelo y matrices, recalculó y redactó C1. No ejecutó ensayos de red, no entrevistó, no cotizó ni confirmó demanda, no auditó seguridad ni hizo dictamen jurídico. Equipo debe verificar supuestos, referencias y aprobar; no se asignan firmas ni contribuciones no acreditadas.

## 9. Fuentes y trazabilidad

**Internas**: [A1] Grupo 12. (2026, 8 diciembre). *Acta consolidada de transferencia — Ingeniería RuralLink, V2; Informe de cierre experimental V0.4; resultados/metricas_piloto.csv* (ZIP A). [B1] Grupo 12. (2026, 8 diciembre). *Informe Frente B B1; Acta consolidada B1* (ZIP B). [R5] Grupo 12. (2026, 8 diciembre). *RuralLink Grupo12 Informe R5*, pp. 9–13 (PDF recuperado en Library). [D1] Villanueva Napurí, J. O. (2026, 28 agosto). *Servicios e innovación en telecomunicaciones: proyecto integrador*, IT-SI-01, pp. 6–13. [D2] Villanueva Napurí, J. O. (2026). *Sílabo Servicios e Innovación en Telecomunicaciones*, RA4. [D3] Villanueva Napurí, J. O. (2026). *6.1 Internet de banda ancha: FTTH, DOCSIS, Starlink/LEO y 5G FWA*; clases 4.1 y 5.1 de regulación. [D4] *Guía del Capstone Project*, pp. 12–13, 16–19. No sustituir referencias originales del corpus B.

**Fuentes externas cotejadas el 08/12/2026 (identidad, ficha oficial y referencias puntuales; no revisión exhaustiva del articulado):**

- [F1] Twilio. (s. f.). *Network Traversal Service pricing*. https://www.twilio.com/en-us/stun-turn/pricing (São Paulo USD 0,80/GB, impuestos no incluidos).
- [F2] Ministerio de Transportes y Comunicaciones. (2007). *Decreto Supremo N.º 020-2007-MTC*. https://www.gob.pe/institucion/mtc/normas-legales/10005-020-2007-mtc ; *Registro para servicio de valor añadido*. https://www.gob.pe/22829-registro-para-servicio-de-valor-anadido
- [F3] Ministerio de Transportes y Comunicaciones. (2023). *RM N.º 0597-2023-MTC/01.03: PNAF*. https://www.gob.pe/institucion/mtc/normas-legales/4243339-0597-2023-mtc-01-03
- [F4] OSIPTEL. (2024). *Resolución 214-2024-CD/OSIPTEL*. https://www.osiptel.gob.pe/n-214-2024-cd-osiptel/ ; OSIPTEL. (2026). *Resolución 128-2026-CD/OSIPTEL*. https://www.osiptel.gob.pe/n-128-2026-cd-osiptel/
- [F5] Presidencia de la República. (2021). *DS 005-2021-SA*. https://www.gob.pe/institucion/presidencia/normas-legales/1599291-005-2021-sa ; Ministerio de Salud. (2025). *RM 664-2025-MINSA, NTS 235*. https://www.gob.pe/institucion/minsa/normas-legales/7269097-664-2025-minsa ; Ministerio de Salud. (2026). *RM 293-2026-MINSA, Plan Nacional de Telesalud 2026*. https://www.gob.pe/institucion/minsa/normas-legales/7942097-293-2026-minsa
- [F6] Ministerio de Justicia y Derechos Humanos. (2024). *DS 016-2024-JUS, Reglamento de la Ley 29733*. https://www.gob.pe/institucion/anpd/normas-legales/6554453-n-016-2024-jus ; noticia oficial de aprobación y plazo de incidentes: https://www.gob.pe/institucion/minjus/noticias/1067368-ejecutivo-aprueba-nuevo-reglamento-de-la-ley-de-proteccion-de-datos-personales
- [F7] Ministerio de Economía y Finanzas. (2025). *DS 009-2025-EF*. https://www.gob.pe/institucion/mef/normas-legales/6401561-009-2025-ef ; OECE. (2026). *Compendio Ley 32069 y modificatorias*. https://www.gob.pe/institucion/oece/colecciones/45029-ley-n-32069-ley-general-de (resultado indexado identifica DS 001-2026-EF; reapertura directa falló; cotejar texto consolidado).
- [F8] Ministerio del Ambiente. (2019). *DS 009-2019-MINAM, régimen especial RAEE*. https://www.gob.pe/institucion/minam/normas-legales/354138-009-2019-minam

**Limitaciones:** no se recuperaron los archivos independientes de R5 RL-VIA-01/02, modelo_economico_R5.py y escenarios_R5.csv; no se inventan fuentes, parámetros o cotizaciones faltantes. Verificación focal de fichas oficiales, no dictamen exhaustivo de vigencia. No se obtuvo tarifario institucional, impuestos, costos de producción, mediciones energéticas ni datos de Marcas. El libro C1 usa referencias en columna de procedencia; no vincula datos externos dinámicamente. Las fuentes deben consolidarse en APA 7 con R5 y B1, no contar duplicados como fuentes nuevas.
