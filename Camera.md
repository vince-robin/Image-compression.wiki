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