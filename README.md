# Modulación y Demodulación Analógica de Amplitud (AM, DSB-SC y SSB)

Caracterización experimental en el dominio del tiempo y análisis espectral de sistemas de comunicaciones analógicas mediante modulación de amplitud convencional (**DSB-FC**), doble banda lateral con portadora suprimida (**DSB-SC**) y banda lateral única (**SSB**), desarrollado en el marco del curso **EL3003 – Laboratorio de Ingeniería Eléctrica** (Departamento de Ingeniería Eléctrica, FCFM – Universidad de Chile).

---

## Equipamiento e Instrumentación

* **Unidad base:** Módulo de trabajo **UNI-TRAIN SO4201-2C** alimentado con fuente DC simétrica ($0\text{ V}$ y $\pm 15\text{ V}$).
* **Tarjeta de RF:** Modulador/Demodulador AM **Lucas-Nülle SO4201-7U** (modulador balanceado, potenciómetro de ajuste de portadora residual *Carrier Null*, filtro pasabanda cerámico de $455\text{ kHz} \pm 5\text{ kHz}$ y detector de envolvente con diodo).
* **Generación y adquisición:** Dos generadores de funciones sinusoidales (`Oscil.` para portadora HF y `NFin` para moduladora NF) y osciloscopio digital **Rigol** de 4 canales:
  * **Canal 1 (Amarillo):** Señal moduladora (`NFin`).
  * **Canal 2 (Celeste):** Señal portadora (`Oscil.`).
  * **Canal 3 (Morado):** Señal modulada (`AMout`).
  * **Canal 4 (Azul):** Señal demodulada (`NFdemod`) o salida filtrada (`SSBout`).

---

## Arquitectura de Pruebas y Configuraciones

| Régimen Experimental | Puente `DSB/AM` | Ajuste *Carrier Null* | Frecuencia Portadora ($f_p$) | Frecuencia Moduladora ($f_m$) | Topología de Demodulación |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **AM Convencional (DSB-FC)** | Desconectado | Extremo derecho | $454\text{ kHz}$ | $1\text{ kHz}$ | Detector de envolvente (`AMout` $\rightarrow$ `AMin`) |
| **Doble Banda Lateral (DSB-SC)** | Conectado | Mínimo (anulación residual) | $454\text{ kHz}$ | $22,8\text{ kHz}$ | Demodulación coherente (síncrona) |
| **Banda Lateral Única (SSB)** | Desconectado / Conectado | Derecho / Mínimo | $446\text{ kHz}$ | $5\text{ kHz}$ | Detector de producto (`SSBout` $\rightarrow$ `SSBin` + `Oscil.`) |

---

## Resultados Experimentales

### 1. Señales Base y Modulación AM (DSB-FC)
Al modular una portadora de $454\text{ kHz}$ con una sinusoide de información de $1\text{ kHz}$, la envolvente en `AMout` reproduce la forma del mensaje sin cruzar por cero.

| Señal Portadora (`Oscil.`) | Señal Moduladora (`NFin`) | Señal Modulada AM (`AMout`) |
| :---: | :---: | :---: |
| ![Portadora AM](img/01_portadora_am.png) | ![Moduladora AM](img/02_moduladora_am.png) | ![Modulada AM](img/03_senal_modulada_am.png) |

### 2. Efecto del Índice de Modulación ($m$)
El grado de modulación experimental se calculó directamente sobre la envolvente en `AMout` mediante:

$$m = \frac{U_{\max} - U_{\min}}{U_{\max} + U_{\min}}$$

| Régimen Observado | Amplitud Salida $U_{\max}$ [$\text{V}_{pp}$] | Índice $m$ | Comportamiento de la Envolvente |
| :--- | :---: | :---: | :--- |
| **Submodulación ($m < 1$)** | $2,34\text{ V}_{pp}$ | $0,08\text{ – }0,54$ | Envolvente limpia sin cruces por cero ($U_{\min} > 0$). |
| **Modulación Crítica ($m = 1$)** | $3,04\text{ V}_{pp}$ | $1,00$ | Máxima excursión sin distorsión ($U_{\min} \approx 0$). |
| **Sobremodulación ($m > 1$)** | $4,16\text{ V}_{pp}$ | $1,37\text{ – }1,74$ | Cruce por cero con inversión de fase y lóbulos secundarios. |

| Submodulación ($m < 1$) | Modulación Crítica ($m = 1$) | Sobremodulación ($m > 1$) |
| :---: | :---: | :---: |
| ![Submodulación AM](img/05_submodulacion_am.png) | ![Modulación crítica](img/06_modulacion_critica_m1.png) | ![Sobremodulación AM](img/04_sobremodulacion_am.png) |

### 3. Demodulación AM por Detector de Envolvente
Conectando `AMout` hacia el detector pasivo (`AMin`), se recuperó la señal de información en `NFdemod` a **$996\text{ Hz}$** (frente a $998\text{ Hz}$ originales, error relativo de $0,2\%$) con amplitud de $590\text{ mV}_{pp}$. La constante de tiempo $RC$ cumple $1/f_p \ll RC \ll 1/f_m$, eliminando el rizado de alta frecuencia sin distorsión diagonal.

![Demodulación AM](img/07_demodulacion_am_envolvente.png)

### 4. Modulación DSB-SC y Salto de Fase de $180^\circ$
Al suprimir la portadora ($U_t \to 0$, $m \to \infty$), la envolvente sigue el valor absoluto $|v_m(t)|$. Al realizar acercamiento temporal sobre el cruce por cero de la moduladora ($f_m = 22,75\text{ kHz}$), se comprobó experimentalmente el **desfase brusco de $180^\circ$ ($\pi\text{ rad}$)** entre `AMout` y la referencia `Oscil.` debido al cambio de signo del producto $v_m(t)\cdot v_p(t)$.

| Señal Modulada DSB-SC | Visualización del Salto de Fase ($180^\circ$) |
| :---: | :---: |
| ![Modulación DSB](img/08_modulacion_dsb_sc.png) | ![Salto de fase DSB](img/09_salto_fase_180_dsb.jpg) |

### 5. Generación por Filtrado y Demodulación Coherente SSB
Con portadora en $f_p = 446\text{ kHz}$ y moduladora en $f_m = 5\text{ kHz}$, el filtro pasabanda de $455\text{ kHz} \pm 5\text{ kHz}$ rechazó la portadora y la banda inferior ($441\text{ kHz}$), transmitiendo únicamente la banda lateral superior (**$451\text{ kHz}$**) en `SSBout`. Partir desde DSB-SC (Método 2) redujo el rizado residual respecto a partir desde AM convencional (Método 1).

| Generación SSB – Método 1 (desde AM) | Generación SSB – Método 2 (desde DSB-SC) |
| :---: | :---: |
| ![SSB Método 1](img/10_modulacion_ssb_metodo1.png) | ![SSB Método 2](img/11_modulacion_ssb_metodo2.png) |

| Prueba en Demodulador Balanceado | Amplitud Salida `NFdemod` | Resultado |
| :--- | :---: | :--- |
| **Portadora local conectada (`Oscil.`)** | $540\text{ mV}_{pp}$ | Recuperación limpia de la señal moduladora en banda base. |
| **Portadora local desconectada** | $70\text{ mV}_{pp}$ | Caída $> 87\%$ de amplitud; imposibilidad de demodular sin referencia síncrona. |

---

## Conclusiones Técnicas

1. **Compromiso eficiencia vs. complejidad:** AM convencional permite recepción económica mediante rectificación y filtrado pasivo ($m \le 1$), pero destina al menos dos tercios de la potencia a la portadora y ocupa un ancho de banda $2W$; DSB-SC y SSB optimizan potencia y espectro ($W$ en SSB), exigiendo receptores coherentes.
2. **Importancia de la sincronización en portadora suprimida:** La desconexión de la portadora local en el demodulador balanceado demostró que tanto DSB-SC como SSB requieren un detector de producto sincronizado en frecuencia y fase para trasladar nuevamente el espectro a banda base.

---

## Autora

**Leticia Zapata Acevedo** — Ingeniería Civil Eléctrica, Facultad de Ciencias Físicas y Matemáticas (FCFM), Universidad de Chile.