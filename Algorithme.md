1. Conversion RGB vers YCbCr 
2. Chroma subsampling pour passer au format 4:2:0
3. Découpage de l'image en bloc 8x8. 
4. Application d'une DCT (Discrete Cosine Trasnform) sur chaque bloc
5. Quantification
6. Encodage zig-zag
7. Codage entropique (RLE + Huffman)

D'autres algorithmes / méthodes peuvent être mise en œuvre pour la compression de l'information, on peut notamment citer : 
- la compression par ondelettes
- la compression fractale (par la méthode Jacquin)
- LZ77 (dans le même esprit que RLE)
- Dictionnaire adaptable : LZW