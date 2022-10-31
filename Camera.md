OV7670 est une caméra parallèle CMOS avec une résolution VGA d'Omnivison. La caméra peut fonctionner de 1.7 à 3V. L'interface de la caméra consiste en un bus parallèle de 8 bits, des signaux de synchronisation VSYNC et HSYNC, une horloge de pixel, une horloge maître, et des signaux de réinitialisation et de mise hors tension.


### Format de sortie : 

Le format YUV/YCrCb 4:2:2 est supporté par la caméra. Les registres COM7 et COM15 doivent être paramétrés de la sorte : 

### Matrice de couleurs

La matrice de couleur est utilisée pour éliminer la diaphonie induite par le processus de micro-lentilles et de filtres de couleur. Elle compense également les effets d'éclairage et de température. La teinte, la saturation des couleurs, la conversion de l'espace couleur de RVB à YUV/YCbCr peuvent également être contrôlées par la matrice de couleurs.

#### Contrôle de la matrice de couleur

L'OV7670/OV7171 contient un circuit de matrice de couleur 3x3. Cette matrice de couleur effectue la correction de couleur et la conversion de RGB en YUV/YCbCr. De plus, grâce à la caractéristique d'algèbre linéaire de la matrice, elle peut également effectuer le contrôle de la saturation et de la teinte des couleurs, comme indiqué ci-dessous :

Le circuit matriciel est actif en YUV/YCbCr et d'autres formats dérivés de YUV/YCrCb sont montrés ci-dessous :

Le signal Y ne provient pas de la matrice de couleur. Le capteur génère directement le signal Y à partir du RGB original. La matrice de couleurs effectue la correction des couleurs, la conversion de RGB en YUV/YCbCr, le contrôle de la teinte et de la saturation des couleurs. Bien que le signal Y ne provienne pas de la matrice de couleur, le calcul doit être effectué par une matrice 3x3 pour obtenir la matrice combinée comme indiqué ci-dessous :

$$
CombinedMatrix = SaturationMatrix x HueMatrix x ConversionMatrix x CorrectionMatrix
$$

Et ensuite prendre les deux lignes pour UV/CbCr comme matrice de couleur finale.

#### Matrice de correction des couleurs
Vous trouverez ci-dessous la matrice de correction des couleurs recommandée pour le module OV7670:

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

| Signal | Pin | Schematic Pin |
| ------ | --- | --------------|
| PWDN   | C17 | JA1  |
| D[0]   | D18 | JA2  |
| D[2]   | E18 | JA3  |
| D[4]   | G17 | JA4  |
| GND    |  /  | JA5  |
| 3.3V   |  /  | JA6  |
| RESET  | D17 | JA7  |
| D[1]   | E17 | JA8  |
| D[3]   | F18 | JA9  |
| D[5]   | G18 | JA10 |

### Pmod Header JB

| Signal | Pin | Schematic Pin |
| ------ | --- | --------------|
| D[6]   | D14 | JB1  |
| XCLK   | F16 | JB2  |
| HREF   | G16 | JB3  |
| SIOD   | H14 | JB4  |
| D[7]   | E16 | JB7  |
| PCLK   | F13 | JB8  |
| VSYNC  | G13 | JB9  |
| SIOC   | H16 | JB10 |


### Valeurs des registres

| Valeur | Signal | Description |
| ------ | ------ | ------------ |
| 0x1280 | COM7   | RESET : choix du format de sortie  |
| 0x1101 | CLKRC  |  Prescaler puis *4 pour 25MHz / 30 FPS  |
| 0x1200 | COM7   | VGA + RGB  |
| 0x1204 | COM7   | VGA + YUV |
| 0x0c04 | COM3   | Beaucoup de choses, activer la mise à l'échelle, tous les autres désactivés.  |
| 0x3e19 | COM14  | Facteur PCLK = 2 lorsque 0x05, si 0x3E00 PCLK scaling   |
| 0x4010 | COM15  | Sortie complète 0-255, RGB 565 |
| 0x3a04 | TSLB   | Définir l'ordre des UV, ne pas réinitialiser automatiquement la fenêtre. |
| 0x8c00 | RGB444 | Définit le format RGB |
| 0x8c02 | RGB444 |
| 0x1714 | HSTART | HREF start (high 8 bit) |
| 0x1802 | HSTOP  | HREF stop (high 8 bit) |
| 0x32a4 | HREF   | Edge offset and low 3 bits of HSTAT and HSTOP |
| 0x1903 | VSTART             | VSYNC start |
| 0x1A7b | VSTOP              | VSYNC stop |
| 0x038a | VREF               | VSYNC low two bits |
| 0x703a | SCALING_XSC        | default value. HScale. Can have test pattern | 
| 0x7135 | SCALING_YSC        | default value. VScale. Can have test pattern | 
| 0x7211 | SCALING_DCWCTR     | default value. H down sample by 8 |
| 0x7301 | SCALING_PCLK_DIV   | default: 00. lowerbit = COM14. Prescale by 2 | 
| 0xa200 | SCALING_PCLK_DELAY | PCLK scaling = 4, must match COM14 | 
| 0x1438 | COM9  | AGC Celling | 
| 0x4fb3 | MTX1  | colour conversion matrix | 
| 0x50b3 | MTX2  | colour conversion matrix | 
| 0x5100 | MTX3  | colour conversion matrix | 
| 0x523d | MTX4  | colour conversion matrix | 
| 0x53a7 | MTX5  | colour conversion matrix | 
| 0x54e4 | MTX6  | colour conversion matrix | 
| 0x589e | MTXS  | Matrix sign and auto contrast | 
| 0x6bca | DBLV  | input clock | 
| 0x6b4a | DBLV  | input clock | 
| 0x3dc0 | COM13 | Turn on GAMMA and UV Auto adjust | 
| 0x1500 | COM10 | Use HREF not hSYNC | 
| 0x7a20 | SLOP  |    | 
| 0x7b10 | GAM1  |    |
| 0x7c1e | GAM2  |    |
| 0x7d35 | GAM3  |    |
| 0x7e5a | GAM4  |    |    
| 0x7f69 | GAM5  |    |
| 0x8076 | GAM6  |    |
| 0x8180 | GAM7  |    |
| 0x8288 | GAM8  |    |
| 0x838f | GAM9  |    |
| 0x8496 | GAM10 |    |
| 0x85a3 | GAM11 |    |
| 0x86af | GAM12 |    |   
| 0x87c4 | GAM13 |    |
| 0x88d7 | GAM14 |    |
| 0x89e8 | GAM15 |    |
| 0x3d80 | COM13 | Turn on GAMMA and UV Auto adjust |
| 0x13e0 | COM8 | AGC, White balance |
| 0x0000 | GAIN AGC  |
| 0x1000 | AECH | Exposure |
| 0x0d40 | COMM4 | Window Size |
| 0x1418 | COMM9 | AGC  |
| 0xA505 | AECGMAX | banding filter step |
| 0x2495 | AEW | AGC Stable upper limit |
| 0x2533 | AEB | AGC Stable lower limit |
| 0x26e3 | VPT | AGC fast mode limits |
| 0x9f78 | HRL | High reference level |
| 0xA068 | LRL | Low reference level |
| 0xA103 | DSPC3 | DSP control |
| 0xA6d8 | LPH | Lower Prob High |
| 0xA7d8 | UPL | Upper Prob Low |
| 0xA8f0 | TPL | Total Prob Low |
| 0xA990 | TPH | Total Prob High |
| 0xAA94 | NALG | AEC Algo select |
| 0x13e5 | COM8 | AGC Settings |


