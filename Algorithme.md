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