OV7670 est une caméra parallèle CMOS avec une résolution VGA d'Omnivison. La caméra peut fonctionner de 1.7 à 3V. L'interface de la caméra consiste en un bus parallèle de 8 bits, des signaux de synchronisation VSYNC et HSYNC, une horloge de pixel, une horloge maître, et des signaux de réinitialisation et de mise hors tension.


### Format de sortie

Le format YUV/YCrCb 4:2:2 est supporté par la caméra. Les registres COM7 et COM15 doivent être paramétrés de la sorte : 

![Output format](https://github.com/vince-robin/fpga-video-compressor/blob/main/hard/ov7670-camera/img/ov7670-output-format.jpg)

### Matrice de couleurs

La matrice de couleur est utilisée pour éliminer la diaphonie induite par le processus de micro-lentilles et de filtres de couleur. Elle compense également les effets d'éclairage et de température. La teinte, la saturation des couleurs, la conversion de l'espace couleur de RVB à YUV/YCbCr peuvent également être contrôlées par la matrice de couleurs.

#### Contrôle de la matrice de couleur

L'OV7670 contient un circuit de matrice de couleur 3x3. Cette matrice de couleur effectue la correction de couleur et la conversion de RGB en YUV/YCbCr. De plus, grâce à la caractéristique d'algèbre linéaire de la matrice, elle peut également effectuer le contrôle de la saturation et de la teinte des couleurs, comme indiqué ci-dessous :

Le circuit matriciel est actif en YUV/YCbCr et d'autres formats dérivés de YUV/YCrCb sont montrés ci-dessous :

$$
\left[\begin{array}{cc} 
U \\
V
\end{array}\right] or
\left[\begin{array}{cc} 
Cr \\ 
Cb
\end{array}\right]
=ColorMatrix\left[\begin{array}{cc} 
R \\ 
G \\
B
\end{array}\right]
$$ 

sachant que :

$$
ColorMatrix=\left[\begin{array}{cc} 
MTX1 & MTX2 & MTX3 \\
MTX4 & MTX5 & MTX6
\end{array}\right] 
$$

Le signal Y ne provient pas de la matrice de couleur. Le capteur génère directement le signal Y à partir du RGB original. La matrice de couleurs effectue la correction des couleurs, la conversion de RGB en YUV/YCbCr, le contrôle de la teinte et de la saturation des couleurs. Bien que le signal Y ne provienne pas de la matrice de couleur, le calcul doit être effectué par une matrice 3x3 pour obtenir la matrice combinée comme indiqué ci-dessous :

$$
CombinedMatrix = SaturationMatrix * HueMatrix * ConversionMatrix * CorrectionMatrix
$$

Et ensuite prendre les deux lignes pour UV/CbCr comme matrice de couleur finale.

#### Matrice de correction des couleurs
Ci-dessous la matrice de correction des couleurs recommandée pour le module OV7670 :

$$
\left[\begin{array}{cc} 
R0 \\
G0 \\
B0 
\end{array}\right] 
=\left[\begin{array}{cc} 
1.36 & -0.3 & -0.06 \\
-0.20 & 1.32 & -0.12 \\
-0.04 & -0.55 & 1.59
\end{array}\right]
*
\left[\begin{array}{cc} 
R \\
G \\
B 
\end{array}\right] 
$$

####  Matrice de conversion RVB vers YUV
La matrice de conversion des couleurs peut être dérivée des équations standard ci-dessous : 

$$
\left\{
\begin{array}{ll}
  Y = 0,59G + 0,31R + 0,11B \\
  U = B - Y \\
  V = R - Y \\
  Cr = 0,713 (R - Y) \\
  Cb = 0,563 (B - Y)
\end{array}
\right.
$$

## Connexions avec la carte FPGA NexysA7


![PMod Header](https://digilent.com/reference/_media/reference/programmable-logic/nexys-a7/n4v.png)

### Pmod Header JA

 Signal | Pin | Schematic Pin |
 ------ | --- | --------------|
 PWDN   | C17 | JA1  
 D0     | D18 | JA2  
 D2     | E18 | JA3 
 D4     | G17 | JA4  
 GND    |  /  | JA5  
 3.3V   |  /  | JA6  
 RESET  | D17 | JA7  
 D1     | E17 | JA8  
 D3     | F18 | JA9  
 D5     | G18 | JA10 

### Pmod Header JB

 Signal | Pin | Schematic Pin 
 ------ | --- | -------------
 D6     | D14 | JB1  
 XCLK   | F16 | JB2 
 HREF   | G16 | JB3  
 SIOD   | H14 | JB4  
 D7     | E16 | JB7  
 PCLK   | F13 | JB8  
 VSYNC  | G13 | JB9  
 SIOC   | H16 | JB10 


<img src="https://github.com/vince-robin/fpga-video-compressor/blob/main/hard/ov7670-camera/img/ov7670-nexysA7%20connexions.jpg" alt="camera connexions" width="600"/>


## Valeurs des registres

Ci-dessous quelques valeurs de registre qui peuvent être particulièrement utiles : 

Value  | Register | Description 
------ | -------- | ----------- 
0x0000 | GAIN AGC | Set gain reg to 0 for AGC
0x038A | VREF | VSYNC low two bits
0x0400 | COM1 | Disable CCIR 656
0x0C00 | COM3 | Default settings
0x0C04 | COM3 | Enable scaling, all others disabled
0x0D40 | COM4 | Magic reserved bit for COM4
0x0F41 | COM6 | Reset timings
0x0F4B | COM6 | Enable HREF at optical black
0x1000 | AECH | Exposure, set ARCJ reg to 0
0x1100 | CLKRC | Use internal clock
0x1101 | CLKRC | Prescaler then *4 for 25MHz, 30 FPS
0x1180 | CLKRC | Internal PLL matches input clock
0x1200 | COM7 | VGA + RGB
0x1204 | COM7 | Set RGB color output
0x1280 | COM7 | Reset
0x13E0 | COM8 | Disable AGC / AEC White balance
0x13E5 | COM8 | AGC Settings
0x13E5 | COM8 | Enable AGC / AEC
0x1418 | COM9 | MAX AGC value x4 0001_1000
0x1418 | COM9 | MAX AGC value x4
0x1438 | COM9 | AGC Celling
0x146A | COM9 | Set auto gain ceiling to x16
0x1500 | COM10 | Use HREF not HSYNC
0x1714 | HSTART | HREF start (high 8 bit)
0x1802 | HSTOP | HREF stop (high 8 bit)
0x1903 | VSTART | VSYNC start (high 8 bits)
0x1A7B | VSTOP | VSYNC stop (high 8 bits)
0x1E00 | MVFP | Disable mirror/flip, might have magic value of 03
0x2495 | AEW | AGC Stable upper limit
0x2495 | AEW | AGC Stable upper limit
0x2533 | AEB | AGC Stable lower limit
0x2533 | AEB | AGC Stable lower limit
0x26E3 | VPT | AGC fast mode limits
0x3280 | HREF | Edge offset
0x3280 | HREF | Edge offset
0x32A4 | HREF | Edge offset and low 3 bits of HSTAT and HSTOP
0x330B | CHLF | Magic value from the internet
0x3A04 | TSLB | Set UV ordering, do not auto-reset window
0x3C78 | COM12 | Set to no HREF when VSYNC is low
0x3DC0 | COM13 | Turn on GAMMA and UV Auto adjust
0x3E00 | COM14 | PCLK scaling off, 3E19 to div by 2
0x3E19 | COM14 | PCLK factor = 2 when 0x05, if 0x3E00 PCLK scaling
0x4000 | COM15 | Disable RGB 565 (effective only after disable RGB 444 format)
0x40D0 | COM15 | RGB565, full output range
0x4FB3 | MTX1 | Colour conversion matrix 1
0x50B3 | MTX2 | Colour conversion matrix 2
0x5100 | MTX3 | Colour conversion matrix 3
0x523D | MTX4 | Colour conversion matrix 4
0x53A7 | MTX5 | Colour conversion matrix 5
0x54E4 | MTX6 | Colour conversion matrix 6
0x589E | MTXS | Matrix sign and auto contrast
0x6900 | GFIX | Fix gain control
0x6B4A | DBLV | Input clock : set PLL control to 4x and bypass internal regulator
0x703A | SCALING_XSC | Default value. HScale. Can have   test pattern
0x7135 | SCALING_YSC | Default value. VScale. Can have test pattern
0x7211 | SCALING_DCWCTR | Default value. H down sample by 8
0x73F1 | SCALING_PCLK_DIV | Default: 00. lowerbit = COM14. Prescale by 2
0x7400 | REG74 | Digital gain control
0x7A20 | SLOP | Gamma Curve Highest Segment Slope, calculated as follow : SLOP[7:0] =   (0x100 - GAM15[7:0]) * 4/3
0x7B10 | GAM1 | Gamma Curve 1st Segment Input End   Point
0x7C1E | GAM2 | Gamma Curve 2nd Segment Input End   Point
0x7D35 | GAM3 | Gamma Curve 3rd Segment Input End   Point
0x7E5A | GAM4 | Gamma Curve 4th Segment Input End   Point
0x7F69 | GAM5 | Gamma Curve 5th Segment Input End   Point
0x8076 | GAM6 | Gamma Curve 6th Segment Input End   Point
0x8180 | GAM7 | Gamma Curve 7th Segment Input End   Point
0x8288 | GAM8 | Gamma Curve 8th Segment Input End   Point
0x838F | GAM9 | Gamma Curve 9th Segment Input End   Point
0x8496 | GAM10 | Gamma Curve 10th Segment Input End   Point
0x85A3 | GAM11 | Gamma Curve 11th Segment Input End   Point
0x86AF | GAM12 | Gamma Curve 12th Segment Input End   Point
0x87C4 | GAM13 | Gamma Curve 13th Segment Input End   Point
0x88D7 | GAM14 | Gamma Curve 14th Segment Input End   Point
0x89E8 | GAM15 | Gamma Curve 15th Segment Input End   Point
0x8C00 | RGB444 | RGB444 Set RGB format
0x9F78 | HRL | High reference level
0x9F78 | HAECC1 | Histogram-based AEC/AGC Control 1
0xA068 | LRL | Low reference level
0xA068 | HAECC2 | Histogram-based AEC/AGC Control 2
0xA103 | DSPC3 | DSP control
0xA202 | SCALING_PCLK_DELAY | PCLK scaling = 4, must match COM14
0xA505 | BD50MAX | 50Hz Banding Step Limit
0xA6D8 | LPH | Lower Prob High
0xA6D8 | HAECC3 | Histogram-based AEC/AGC Control 3
0xA7D8 | UPL | Upper Prob Low
0xA7D8 | HAECC4 | Histogram-based AEC/AGC Control 4
0xA8F0 | TPL | Total Prob Low
0xA8F0 | HAECC5 | Histogram-based AEC/AGC Control 5
0xA990 | TPH | Total Prob High
0xA990 | HAECC6 | Histogram-based AEC/AGC Control 6
0xAA94 | NALG | AEC Algo select
0xAA94 | HAECC7 | Histogram-based AEC/AGC Control 7
0xAB07 | BD60MAX | 60Hz Banding Step Limit
0xB084 | RSVD | Magic value from the internet required for good color
0xB10C | ABLC1 | Disable ABLC function
0xB20E | RSVD | More magic internet values
0xB380 | THL_ST | ABLC Target