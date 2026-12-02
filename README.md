# Trabajo Práctico Integrador: Diseño, Simulación e Implementación de Filtros Analógicos Activos

**Universidad Nacional de Córdoba (UNC)** — Facultad de Ciencias Exactas, Físicas y Naturales (FCEFyN)  
**Cátedra:** Síntesis de Redes Activas (Ingeniería Electrónica — 4.º año)  
**Docente:** Dr. Ing. Pablo A. Ferreyra  
**Grupo 4:** Airaudo, Victor Andres · Pérez Castro, Juan Ignacio · Sossa Hernández, Kevin Francisco  
**Año:** 2026  

---

## 1. Descripción y alcance del proyecto

Este repositorio contiene el desarrollo completo del Trabajo Práctico Integrador de Laboratorio, abarcando las actividades obligatorias y las dos ampliaciones optativas propuestas por la cátedra:

* **Nivel I (Obligatorio):** Análisis matemático y comparación en Python (`scipy.signal`) de cuatro diseños (Pasabajos y Pasabanda bajo aproximaciones Butterworth y Bessel); selección del **filtro pasabajos Bessel de orden 3** ($f_{-3\,\text{dB}} = 1\,\text{kHz}$); síntesis circuital y derivación simbólica en `SymPy`; análisis de sensibilidades normalizadas y validación por perturbaciones finitas ($\pm 1\,\%$); simulación AC/transitoria en **LTspice** e implementación física y medición en laboratorio.
* **Nivel II (Ampliación optativa — Análisis estadístico de tolerancias):** Simulación de **Monte Carlo (100 corridas)** en LTspice evaluando dispersiones comerciales estándar ($R \pm 5\,\%$, $C \pm 10\,\%$) y de precisión ($R \pm 1\,\%$, $C \pm 5\,\%$), contrastadas con la propagación lineal de primer orden por sensibilidades.
* **Nivel III (Ampliación avanzada — Ecualizador de retardo de grupo):** Diseño por optimización numérica, síntesis con un único amplificador operacional (topología pasatodo MFB de 2.º orden, Daryanani sec. 9.3), simulación y verificación experimental en protoboard para compensar la caída del retardo de grupo en la banda de paso.

---

## 2. Especificaciones y arquitectura del circuito implementado

### Plantilla de diseño (Grupo 4)
* **Pasabajos (LP) implementado:** $f_p \le 1000\,\text{Hz}$ ($A_p = 1\,\text{dB}$, excepción Bessel con $-3\,\text{dB}$ en $1\,\text{kHz}$), $f_s \ge 4000\,\text{Hz}$ ($A_s \ge 24\,\text{dB}$).
* **Pasabanda (BP) evaluado matemáticamente:** $1200 \le f \le 2400\,\text{Hz}$, rechazo en $f \le 500\,\text{Hz}$ y $f \ge 5500\,\text{Hz}$.

### Topología y lista de materiales (BOM)
El sistema completo se alimenta con fuente simétrica $V_{CC} = +12\,\text{V}$ y $V_{EE} = -12\,\text{V}$ (con capacitores de desacoplo cerámicos de $100\,\text{nF}$ en cada riel):

| Bloque | Topología | Componentes comerciales | Parámetros efectivos |
| :--- | :--- | :--- | :--- |
| **Filtro — Etapa 1 (2.º orden)** | Sallen–Key LP ganancia unitaria ($K_1 = 1$) | $R_1 = R_2 = 6{,}8\,\text{k}\Omega$ (E12)<br>$C_1 = 22\,\text{nF}$, $C_2 = 12\,\text{nF}$ (E12) | $f_0 = 1440{,}5\,\text{Hz}$<br>$Q = 0{,}677$ |
| **Filtro — Etapa 2 (1.er orden)** | Red pasiva RC + seguidor ($K_2 = 1$) | $R_3 = 12\,\text{k}\Omega$ (E12)<br>$C_3 = 10\,\text{nF}$ (E12) | $f_{p1} = 1326{,}3\,\text{Hz}$ |
| **Nivel III — Ecualizador (2.º orden)** | Pasatodo MFB de 1 AO + divisor de entrada | $R_4 = 2{,}7\,\text{k}\Omega$, $R_5 = 10\,\text{k}\Omega$ (E24)<br>$R_6 = 11\,\text{k}\Omega$, $R_7 = 10\,\text{k}\Omega$ (E24)<br>$C_4 = C_5 = 10\,\text{nF}$ | $f_0 = 3062{,}9\,\text{Hz}$<br>$Q = 0{,}962$<br>$K_{\text{eq}} = -6{,}44\,\text{dB}$ |
| **Dispositivos activos** | Amplificadores operacionales JFET | $2 \times \text{TL072CP}$ (encapsulado DIP-8) | $\text{GBW} = 3\,\text{MHz}$<br>$\text{SR} = 13\,\text{V/}\mu\text{s}$ |

---

## 3. Resumen de resultados

### Nivel I: Teoría vs. Simulación vs. Laboratorio (Filtro LP Bessel Orden 3)
| Métrica | Teoría (SciPy) | Comercial (E12) | LTspice (TL072) | Laboratorio |
| :--- | :---: | :---: | :---: | :---: |
| Ganancia en $100\,\text{Hz}$ | $-0{,}03\,\text{dB}$ | $-0{,}03\,\text{dB}$ | $-0{,}03\,\text{dB}$ | $+0{,}14\,\text{dB}$ |
| Atenuación en corte ($f_c = 1\,\text{kHz}$) | $3{,}01\,\text{dB}$ | $3{,}16\,\text{dB}$ | $3{,}16\,\text{dB}$ | $2{,}97\,\text{dB}$ |
| Atenuación en rechazo ($f_s = 4\,\text{kHz}$) | $27{,}85\,\text{dB}$ | $27{,}96\,\text{dB}$ | $27{,}96\,\text{dB}$ | $26{,}95\,\text{dB}$ |
| Atenuación en $10\,\text{kHz}$ | $51{,}23\,\text{dB}$ | $51{,}30\,\text{dB}$ | $51{,}30\,\text{dB}$ | $49{,}18\,\text{dB}$ |
| Desfasaje en $1\,\text{kHz}$ | $-100{,}6^\circ$ | $-100{,}2^\circ$ | $-100{,}2^\circ$ | $-106{,}6^\circ$ |

### Niveles II y III: Robustez estadística y ecualización de fase
* **Nivel II (Monte Carlo):** Con tolerancias de uso general ($R \pm 5\,\%$, $C \pm 10\,\%$), el **100 % de las 100 corridas** cumple el rechazo mínimo $A_s \ge 24\,\text{dB}$ en $4\,\text{kHz}$ (peor caso: $25{,}95\,\text{dB}$). Las dispersiones relativas coinciden con la predicción lineal por sensibilidades dentro de $0{,}2$ puntos porcentuales.
* **Nivel III (Ecualizador pasatodo):** Reduce la variación del retardo de grupo en la banda útil ($0\text{--}1\,\text{kHz}$) desde **$8{,}42\,\%$** ($259{,}7\text{--}283{,}2\,\mu\text{s}$) hasta **$1{,}53\,\%$** ($392{,}4\text{--}398{,}4\,\mu\text{s}$), verificado en osciloscopio mediante la ganancia de etapa ($-6{,}41\,\text{dB}$ medidos frente a $-6{,}44\,\text{dB}$ teóricos) y el retardo adicional en $1\,\text{kHz}$.

---
