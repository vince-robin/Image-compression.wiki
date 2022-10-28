1. Conversion RGB vers YCbCr 
2. Chroma subsampling pour passer au format 4:2:0
3. Découpage de l'image en bloc 8x8
4. Application d'une DCT (Discrete Cosine Trasnform) sur chaque bloc
5. Quantification
6. Encodage zig-zag
7. Codage entropique (RLE + Huffman)

D'autres algorithmes / méthodes peuvent être mise en œuvre pour la compression de l'information, on peut notamment citer : 
- la compression par ondelettes
- la compression fractale (par la méthode Jacquin)
- LZ77 (dans le même esprit que RLE)
- Dictionnaire adaptable : LZW

## Introduction

Il existe aujourd'hui plusieurs méthodes de compression d'images. Elles se répartissent en deux catégories : la compression d'images avec et sans perte. Le processus JPEG est une forme très répandue de compression d'image avec perte, basée sur la transformée en cosinus discrète.
La DCT (Discrete Cosine Transform) fonctionne en séparant les images en parties de fréquences différentes. Au cours d'une étape appelée quantification, où une partie de la compression se produit réellement, les fréquences les moins importantes sont écartées, d'où l'utilisation du terme "avec pertes". Ensuite, seules les fréquences les plus importantes qui restent sont utilisées pour récupérer l'image dans le processus de décompression. 
Par conséquent, les images reconstruites contiennent une certaine distorsion, mais comme nous le verrons bientôt, ces niveaux de distorsion peuvent être ajustés pendant la phase de compression. La méthode JPEG est utilisée aussi bien pour les images en couleur que pour les images en noir et blanc, mais ici nous nous concentrerons sur la compression des images en noir et blanc.

## Le processus

Ce qui suit est un aperçu général du processus JPEG. Plus tard dans ce document, nous ferons une description plus détaillée de la méthode JPEG afin d'acquérir une compréhension plus poussée du processus.
1.	L'image est divisée en blocs de pixels de 8x8.
2.	De gauche à droite et de haut en bas, la DCT est appliquée à chaque bloc.
3.	Chaque bloc est compressé par quantification.
4.	Les blocs compressés qui constitue l'image est stocké dans une quantité d'espace considérablement réduite.
5.	Enfin, l'image est reconstruite par décompression, un processus qui utilise la transformée en cosinus discrète inverse (IDCT).


## Équation de la DCT

L'équation décrite ci-dessous calcule la (i,j)ème entrée de la DCT d'une image.

$$ D(i,j) = \frac 1 {\sqrt{2N}} C(i)C(j) \sum_{x=0}^{N-1} \sum_{y=0}^{N-1} p(x,y) \cos \left[ \frac {(2x+1)i \pi} {2N} \right]  \cos \left[ \frac {(2y+1)j \pi} {2N} \right] $$

$$
C(u) = \left\{
    \begin{array}{ll}
        \frac 1 {\sqrt{2}} & si & u = 0 \\
        1 & si & u > 0
    \end{array}
\right.
$$

p(x, y) est le (x,y)ème élément de l'image représentée par la matrice p. 
N est la taille du bloc sur lequel la DCT est effectuée, bloc sur lequel la DCT est effectuée. L'équation calcule une entrée (i,j)ème de l'image transformée à partir des valeurs des pixels de la matrice de l'image originale. Pour le bloc standard 8x8 utilisé par la compression JPEG, N est égal à 8 et x et y vont de 0 à 7. Par conséquent, D(i, j) est donnée par l'équation suivante :


$$ D(i,j) = \frac 1 {4} C(i)C(j) \sum_{x=0}^{7} \sum_{y=0}^{7} p(x,y) \cos \left[ \frac {(2x+1)i \pi} {16} \right]  \cos \left[ \frac {(2y+1)j \pi} {16} \right] $$


Comme la DCT utilise des fonctions cosinus, la matrice résultante dépend des fréquences horizontales, diagonales et verticales. Par conséquent, une image noire avec beaucoup de changements de fréquence a une matrice résultante d'apparence très aléatoire, tandis qu'une matrice d'image d'une seule couleur a une matrice résultante d'une grande valeur pour le premier élément et de zéros pour les autres éléments.

## Matrice de la DCT

Pour obtenir la forme matricielle de l'équation de la DCT, on utilisera l'équation suivante : 

$$
T_{i,j} = \left\{
    \begin{array}{ll}
        \frac 1 {\sqrt{N}} & si & i = 0 \\
        \sqrt {\frac 2{N}} \cos \left[ \frac {(2j+1)i \pi} {2N} \right] & si & i > 0
    \end{array}
\right.
$$

Pour un bloc 8x8 cela donne la matrice : 

$$
T = \left[
    \begin{array}{cc} 
    0.3536&0.3536 &0.3536 &0.3536 &0.3536 &0.3536 &0.3536 &0.3536\\
    0.4904 &0.4157 &0.2778 &0.0975 &-0.975 &-0.2778&-0.4157&-0.4904\\
    0.4619&0.1913 &-0.1913&-0.4619&-0.4619&-0.1913&0.1913 &0.4619 \\
    0.4157&-0.0975&-0.4904&-0.2778&0.2278 &0.4904 &0.0975 &-0.4157\\
    0.3536&-0.3536&-0.3536&0.3536 &0.3536 &-0.3536&-0.3536&-0.3536\\
    0.2778&-0.4904&0.0975 &0.4157 &-0.4157&-0.0975&0.4904 &-0.2778\\
    0.1913&-0.4619&0.4619 &-0.1913&-0.1913&0.4619 &-0.4619&0.1913 \\
    0.0975&-0.2778&0.4157 &-0.4904&0.4904 &-0.4157&0.2778 &-0.0975  
    \end{array}
\right]
$$

La première ligne de la matrice est égale à : 

$$ 
\frac 1 {\sqrt{8}} 
$$ 

comme attendue avec l'équation précédente (pour *i* = 0)

Les colonnes de T forment un ensemble orthonormé, donc T est une matrice orthogonale. Lorsque l'on effectue
la DCT inverse, l'orthogonalité de T est importante, car l'inverse de T est T', qui est facile à calculer.

## Calcul de la DCT pour un bloc 8x8

Avant de commencer, il faut savoir que les valeurs des pixels d'une image en noir et blanc vont de 0 à 255, où le noir pur est représenté par 0, et le blanc pur par
255. 
Puisqu'une image comprend des centaines, voire des milliers de blocs de pixels 8x8, les prochaines suivantes qui sont faites avec un bloc 8x8 qui représente une infine partir d'une image réelle. Cependant, ce qui est fait à un bloc de pixels de l'image est fait à tous les blocs, dans l'ordre indiqué par le processus décrit précédemment.


Nous allons commencer par un bloc de valeurs de pixels d'image : 

$$
Original = \left[
    \begin{array}{cc} 
    154&123&123&123&123&123&123&136\\
    192&180&136&154&154&154&136&110\\
    254&198&154&154&180&154&123&123\\
    239&180&136&180&180&166&123&123\\
    180&154&136&167&166&149&136&136\\
    128&136&123&136&154&180&198&154\\
    123&105&110&149&136&136&180&166\\
    110&136&123&123&123&136&154&136  
    \end{array}
\right]
$$

La DCT étant conçue pour fonctionner sur des valeurs de pixels allant de -128 à 127, le bloc original est "nivelé" en soustrayant 128 à chaque entrée. On obtient ainsi la matrice suivante :

$$
M = \left[
    \begin{array}{cc} 
    26 &-5 &-5 &-5&-5&-5&-5&8  \\
    64 &52 &8  &26&26&26&8 &-18\\
    126&70 &26 &26&52&26&-5&-5 \\
    111&52 &8  &52&52&38&-5&-5 \\
    52 &26 &8  &39&38&21&8 &8  \\
    0  &8  &-5 &8 &26&52&70&26 \\
    -5 &-23&-18&21&8 &8 &52&38 \\
    -18&8  &-5 &-5&-5&8 &26&8  
    \end{array}
\right]
$$

Nous sommes maintenant prêts à effectuer la transformée en cosinus discrète (DCT), qui est réalisée par multiplication matricielle :

$$
D = TMT'  
$$

La matrice M est d'abord multipliée à gauche par la matrice T de la donnée dans la partie précédente (ceci transforme les lignes). Les colonnes sont ensuite transformées en les multipliant à droite par la transposée de la matrice DCT. On obtient ainsi la matrice suivante : 

$$
D = \left[
    \begin{array}{cc} 
    162.3&40.6 &20.0 &72.3 &30.3 &12.5 &-19.7&-11.5\\
    30.5 &108.4&10.5 &32.3 &27.7 &-15.5&18.4 &-2.0 \\
    -94.1&-60.1&12.3 &-43.4&-31.3&6.1  &-3.3 &7.1  \\
    -38.6&-83.4&-5.4 &-22.2&-13.5&15.5 &-1.3 &3.5  \\
    -31.3&17.9 &-5.5 &-12.4&14.3 &-6.0 &11.5 &-6.0 \\
    -0.9 &-11.8&12.8 &0.2  &28.1 &12.6 &8.4  &2.9  \\
    4.6  &-2.4 &12.2 &6.6  &-18.7&-12.8&7.7  &12.0 \\
    -10.0&11.2 &7.8  &-16.3&21.5 &0.0  &5.9  &10.7  
    \end{array}
\right]
$$

Cette matrice se compose maintenant de 64 coefficients DCT, c<sub>ij</sub>, où *i* et *j* sont compris entre 0 et 7. Le coefficient supérieur gauche, c<sub>00</sub>, est corrélé aux basses fréquences du bloc d'image d'origine. Au fur et à mesure que l'on s'éloigne de c<sub>00</sub> dans toutes les directions, les coefficients TCD sont corrélés à des fréquences de plus en plus élevées du bloc d'image, de telle sorte que le coefficient c<sub>77</sub> correspond à la fréquence la plus élevée. Gardons à l'esprit que l'œil humain est plus sensible aux basses fréquences, et les résultats de l'étape de quantification reflèteront cela.

## Quantification

Notre matrice 8x8 de coefficients DCT est maintenant prête pour la compression par quantification. Une caractéristique remarquable et très utile du processus JPEG est qu'à cette étape, différents niveaux de compression et de qualité d'image peuvent être obtenus par la sélection de matrices de quantification spécifiques. Cela permet à l'utilisateur de choisir des niveaux de qualité allant de 1 à 100, où 1 donne la plus mauvaise qualité d'image et la plus forte compression, tandis que 100 donne la meilleure qualité et la plus faible compression. Par conséquent, le rapport qualité/compression peut être adapté aux différents besoins.

Des expériences subjectives impliquant le système visuel humain ont abouti à la matrice de quantification standard JPEG. Avec un niveau de qualité de 50, cette matrice offre à la fois une compression élevée et une excellente image décompressée.

$$
Q_{50} = \left[
    \begin{array}{cc} 
    16&11&10&16&24 &40 & 50&61 \\
    12&12&14&19&26 &58 & 60&55 \\
    14&13&16&24&40 &57 & 69&56 \\
    14&17&22&29&51 &87 & 80&62 \\
    18&22&37&56&68 &109&103&77 \\
    24&35&55&64&81 &104&113&92 \\
    49&64&78&87&103&121&120&101\\
    72&92&95&98&112&100&103&99 \\
    \end{array}
\right]
$$

Si, toutefois, un autre niveau de qualité et de compression est souhaité, des multiples scalaires de la matrice de quantification standard JPEG peuvent être utilisés. Pour un niveau de qualité supérieur à 50 (moins de compression, qualité d'image supérieure), la matrice de quantification standard est multipliée pa (100-niveau de qualité)/50. Pour un niveau de qualité inférieur à 50 (plus de compression, qualité d'image inférieure), la matrice de quantification standard est multipliée par 50/niveau de qualité. 
 
La matrice de quantification mise à l'échelle est ensuite arrondie et écrêtée pour avoir des valeurs entières positives allant de 1 à 255. Par exemple, les matrices de quantification suivantes donnent des niveaux de qualité de 10 et 90.


$$
Q_{10} = \left[
    \begin{array}{cc} 
    80 &60 &50 &80 &120&200&255&255 \\
    55 &60 &70 &95 &130&255&255&255 \\
    70 &65 &80 &120&200&255&255&255 \\
    70 &85 &110&145&255&255&255&255 \\
    90 &110&185&255&255&255&255&255 \\
    120&175&255&255&255&255&255&255 \\
    245&255&255&255&255&255&255&255 \\
    255&255&255&255&255&255&255&255 \\
    \end{array}
\right]
$$



$$
Q_{90} = \left[
    \begin{array}{cc} 
    3 &2 &2 &3 &5 &8 &10&12 \\
    2 &2 &3 &4 &5 &12&12&11 \\
    3 &3 &3 &5 &8 &11&14&11 \\
    3 &3 &4 &6 &10&17&16&12 \\
    4 &4 &7 &11&14&22&21&15 \\
    5 &7 &11&13&16&12&23&18 \\
    10&13&16&17&21&24&24&21 \\
    14&18&19&20&22&20&20&20 \\
    \end{array}
\right]
$$

La quantification est réalisée en divisant chaque élément de la matrice d'image transformée D par l'élément correspondant de la matrice de quantification, puis en arrondissant à la valeur entière la plus proche. Pour l'étape suivante, la matrice de quantification Q<sub>50</sub> est utilisée.

$$
C_{i,j} = round \left( 
    \frac {D_{i,j}} {Q_{i,j}} 
\right)
$$

$$
C = \left[
    \begin{array}{cc} 
    10& 4&2& 5&1 &0&0&0 \\
     3& 9&3& 2&1 &0&0&0 \\
    -7&-5&3&-2&-1&0&0&0 \\
    -3&-5&0&-1&0 &0&0&0 \\
    -2& 1&0&0 &0 &0&0&0 \\
     0& 0&0&0 &0 &0&0&0 \\
     0& 0&0&0 &0 &0&0&0 \\
     0& 0&0&0 &0 &0&0&0 \\
    \end{array}
\right]
$$

Gardons à l'esprit que les coefficients situés près du coin supérieur gauche correspondent aux fréquences les plus basses du bloc d'image (auxquelles l'œil humain est le plus sensible).
En outre, les zéros représentent les fréquences supérieures, moins importantes, qui ont été écartées, ce qui donne lieu à la partie avec perte de la compression.
 
Comme mentionné précédemment, seuls les coefficients non nuls restants seront utilisés pour reconstruire l'image. Il est également intéressant de noter l'effet de différentes matrices de quantification. L'utilisation de Q<sub>10</sub> donnerait C beaucoup plus de zéros, tandis que Q<sub>90</sub> donnerait très peu de zéros.

## Codage 

La matrice quantifiée C est maintenant prête pour la dernière étape de la compression. Avant le stockage, tous les coefficients de C sont convertis par un codeur en un flux de données binaires ou "bitstream" (01101011...).
Nous pouvons souligner un aspect essentiel : après la quantification, il est assez fréquent que la plupart des coefficients soient égaux à zéro. Le JPEG tire parti de cette situation en encodant les coefficients quantifiés dans la séquence en "zigzag" illustrée dans la Figure 1. L'avantage réside dans la consolidation de séries de zéros relativement importantes, qui se compressent très bien. 

## Décompression

La reconstruction de notre image commence par le décodage du flux binaire représentant la matrice quantifiée C. Chaque élément de C est ensuite multiplié par l'élément correspondant de la matrice de quantification utilisée à l'origine.

$$
R_{i,j} = {Q_{i,j}} * {C_{i,j}} 
$$


$$
R = \left[
    \begin{array}{cc} 
    160& 44&20&80 &24 &0&0&0 \\
     36&108&14&38 &26 &0&0&0 \\
    -98&-65&16&-48&-40&0&0&0 \\
    -42& 85&0 &-29&0  &0&0&0 \\
    -36& 22&0 &0  &0  &0&0&0 \\
     0 &  0&0 &0  &0  &0&0&0 \\
     0 &  0&0 &0  &0  &0&0&0 \\
     0 &  0&0 &0  &0  &0&0&0 \\
    \end{array}
\right]
$$


La Transformée en Cosinus Discrète Inverse (IDCT) est ensuite appliquée à la matrice R, qui est arrondie au nombre entier le plus proche. Enfin, 128 est ajouté à chaque élément de ce résultat, ce qui nous donne la version JPEG décompressée N de notre bloc d'image M original de dimension 8x8.

$$
N = round \left( T'RT \right) + 128
$$

## Comparaison des matrices

Voyons maintenant comment se présente la version JPEG de notre bloc de pixels original.

$$
Original = \left[
    \begin{array}{cc} 
    154&123&123&123&123&123&123&136\\
    192&180&136&154&154&154&136&110\\
    254&198&154&154&180&154&123&123\\
    239&180&136&180&180&166&123&123\\
    180&154&136&167&166&149&136&136\\
    128&136&123&136&154&180&198&154\\
    123&105&110&149&136&136&180&166\\
    110&136&123&123&123&136&154&136  
    \end{array}
\right]
$$

$$
Decompressed = \left[
    \begin{array}{cc} 
    149&134&119&116&121&126&127&128\\
    204&168&140&144&155&150&135&125\\
    253&195&155&166&183&165&131&111\\
    245&185&148&166&184&160&124&107\\
    188&149&132&155&172&159&141&136\\
    132&123&125&143&160&166&168&171\\
    109&119&126&128&139&158&168&166\\
    111&127&127&114&118&141&147&135  
    \end{array}
\right]
$$


Il s'agit d'un résultat remarquable, si l'on considère que près de 70 % des coefficients DCT ont été rejetés avant la décompression/reconstruction des blocs d'images. Étant donné que des résultats similaires se produiront avec le reste des blocs qui constituent l'image entière, il n'est pas surprenant que l'image JPEG se distinguera à peine de l'original. Gardons à l'esprit qu'il y a 256 nuances de gris possibles dans une image en noir et blanc, et une différence de 10, est à peine perceptible pour l'œil humain.

## Evaluation des performances

Dans cette partie nous souhaitons observer la performance de la compression. Ainsi nous traçons deux graphes représentant l'erreur induite par la compression (c'est à dire la différence entre l'image d'origine et l'image décompressée) en fonction : 

- du **niveau de qualité** que nous faisons varier entre 0 et 100 par pas de 10,
- du **nombre de zéros** dans le flux binaire transmis au moment du codage par séquence "zigzag".
