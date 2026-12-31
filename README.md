<img src="imagenes/banner.svg" width="100%" alt="Regleta de 16 sensores QRE1113 · 74HCT4067 · V1">

<p align="center">
  <img src="https://img.shields.io/badge/16_sensores-QRE1113GR-004d26?style=flat-square" alt="16 sensores QRE1113GR">
  <img src="https://img.shields.io/badge/mux-74HCT4067-007a33?style=flat-square" alt="74HCT4067">
  <img src="https://img.shields.io/badge/EasyEDA_Pro-1765F5?style=flat-square" alt="EasyEDA Pro">
  <img src="https://img.shields.io/badge/2_capas-131_mm-004d26?style=flat-square" alt="2 capas, 131 mm">
  <img src="https://img.shields.io/badge/versión-V1-00b34a?style=flat-square" alt="V1">
</p>

<p align="center">
  <img src="imagenes/render-3d.png" width="620" alt="Render 3D de la regleta">
</p>

Regleta de 16 sensores que uso en mis seguidores de línea, como [OOGWAY](https://github.com/juli-bots/oogway). Es un diseño simple pero bien ordenado: 16 sensores QRE1113 en arco, un multiplexor de 16 canales y un conector FPC de 8 pines. Con eso la placa principal lee los 16 sensores usando solo 5 pines del microcontrolador y un cable flex delgado.

| | |
|---|---|
| Sensores | 16× QRE1113GR (compatible con ITR8307) |
| Lectura | Multiplexor analógico 74HCT4067, 4 líneas de selección y una salida común |
| Conexión | FPC de 8 pines, paso 0.5 mm, con pads para soldar cables si no se usa flex |
| Indicadores | 2 LEDs controlables desde el programa |
| Alimentación | 5 V |
| Forma | Arco de 180 mm de radio, sensores separados 2.5° |
| Tamaño | 131 mm de ancho, 2 capas, agujeros de 2 mm para montaje |

<img src="imagenes/titulo-sensores.svg" width="100%" alt="Sensores">

Cada QRE1113 tiene un LED infrarrojo y un fototransistor en el mismo encapsulado. También funciona con el ITR8307, que es prácticamente el mismo sensor pero más económico.

- **LED infrarrojo (pines 1 y 2).** Los LEDs van en serie de a dos sensores, con una resistencia de 100 Ω en el pin 1 que limita la corriente que entra desde los 5 V. Así, 16 sensores usan solo 8 resistencias de LED.
- **Fototransistor (pines 3 y 4).** El colector (pin 3) va a 5 V. Según cuánta luz se refleje en la superficie, pasa más o menos corriente del pin 3 al pin 4 (emisor). Esa corriente atraviesa una resistencia de 47 kΩ a tierra y se convierte en un voltaje proporcional, que es el que lee el multiplexor.

La resistencia de 47 kΩ es la que hace usable la lectura. Sin ella, el fototransistor queda demasiado sensible y cualquier cambio mínimo de luz se ve como ruido. El valor salió de leer el datasheet del sensor y de revisar placas de este tipo que ya existen.

<img src="imagenes/titulo-multiplexor.svg" width="100%" alt="Multiplexor">

El 74HCT4067 es un multiplexor analógico de 16 canales. Cada sensor va a una entrada (Y0 a Y15). Con las 4 líneas de selección (S0 a S3), el microcontrolador elige qué sensor sale por el pin común (Z), y lo lee con una sola entrada analógica.

El pin de habilitación (E#) va a tierra. Según el datasheet se activa con nivel bajo, así que conectado a GND el multiplexor queda siempre activo.

Para leer la regleta, el programa recorre los 16 canales: pone el número del canal en S0–S3, espera unos microsegundos y lee el pin común. En OOGWAY eso toma 16 lecturas por ciclo de control.

<img src="imagenes/titulo-conector.svg" width="100%" alt="Conector FPC">

La regleta se conecta a la placa principal con un FPC de 8 pines y paso de 0.5 mm. Tiene los pines justos, es pequeño y liviano, y con un cable flex se evitan cables sueltos o conexiones raras. Junto al conector hay un capacitor de 100 nF para evitar caídas de voltaje en la alimentación de la regleta.

| Señal | Función | En OOGWAY |
|---|---|---|
| S0, S1, S2, S3 | Selección del canal del multiplexor | A0, A1, A2, A3 |
| C0 | Salida común del multiplexor (señal analógica) | A4 |
| LEDS | Enciende los 2 LEDs indicadores | D9 |
| 5V y GND | Alimentación | — |

La placa también tiene pads de paso para soldar cables, por si se quiere conectar sin flex.

Los 2 LEDs (con resistencias de 1 kΩ) no influyen en la lectura. Los uso para juegos de luces o para indicar en qué parte del programa está el robot.

<img src="imagenes/titulo-pcb.svg" width="100%" alt="Diseño de la PCB">

Para ubicar los sensores primero definí un círculo guía. El radio define la curvatura: entre más pequeño el círculo, más arqueada queda la regleta. Yo usé un círculo de **180 mm de radio**. Después fijé el largo total de la regleta y con eso calculé el ángulo entre sensores: **2.5°**, que da unos 7.9 mm de separación sobre el arco. Con la función de simetría circular de EasyEDA ubiqué todos los sensores sobre el círculo, y lo mismo con las resistencias. Así la separación entre componentes queda uniforme y el resultado es más limpio.

Luego hice el ruteo, agregué la serigrafía y los agujeros de montaje de 2 mm. La ubicación de los agujeros depende del robot donde vaya la regleta. En OOGWAY se sujeta con dos varillas de carbono a la placa principal.

<p align="center">
  <img src="imagenes/ruteo.png" width="620" alt="Ruteo de la regleta">
</p>

<details>
<summary>Esquemático</summary>
<br>

![Esquemático](imagenes/esquematico.png)

En PDF: [`hardware/esquematico/SCH_REGLETA_16_V1.pdf`](hardware/esquematico/SCH_REGLETA_16_V1.pdf)

</details>

<img src="imagenes/titulo-componentes.svg" width="100%" alt="Componentes">

| Componente | Cantidad | Designadores |
|---|---|---|
| QRE1113GR | 16 | S0–S15 |
| 74HCT4067PW | 1 | U0 |
| Resistencia 47 kΩ 0603 | 16 | R0–R15 |
| Resistencia 100 Ω 0603 | 8 | R20–R27 |
| Resistencia 1 kΩ 0603 | 2 | R30, R31 |
| LED 0603 | 2 | LED3, LED4 |
| Capacitor 100 nF 0603 | 1 | C1 |
| FPC 8 pines 0.5 mm | 1 | FPC1 |

Los números de parte y códigos LCSC están en la BOM.

<img src="imagenes/titulo-galeria.svg" width="100%" alt="Galería">

| Cara superior | Cara inferior |
|:---:|:---:|
| ![PCB, cara superior](imagenes/pcb-superior.jpg) | ![PCB, cara inferior](imagenes/pcb-inferior.jpg) |

<img src="imagenes/titulo-archivos.svg" width="100%" alt="Archivos y fabricación">

```
regleta-16-sensores/
├── hardware/
│   ├── esquematico/
│   │   └── SCH_REGLETA_16_V1.pdf
│   ├── fabricacion/
│   │   ├── Gerber_REGLETA_16_V1.zip
│   │   ├── BOM_REGLETA_16_V1.xlsx
│   │   ├── BOM_REGLETA_16_V1.csv
│   │   └── PickAndPlace_REGLETA_16_V1.xlsx
│   └── modelo-3d/
│       └── REGLETA_16_V1.step
└── imagenes/
```

Para fabricarla basta con subir `Gerber_REGLETA_16_V1.zip` a JLCPCB. Con la BOM y el archivo de Pick and Place también se puede pedir ensamblada. La columna *Nota* de la BOM indica lo que se corrigió respecto a la que exporta el proyecto.

---

<p align="center">
  <sub>Julian Prado · POLARIS TEAM</sub>
</p>
