* 1) Conversion RGB vers YCbCr 
* 2) Chroma subsampling pour passer au format 4:2:0 par 
* 3) Découpage de l'image en bloc 8x8. 
* 4) Application d'une DCT (Discrete Cosine Trasnform) sur chaque bloc
* 5) Quantification
* 6) Encodage zig-zag
* 7) Codage entropique (RLE + Huffman)



### C'est ce qui se fait traditionnellement en compression d'image, mais nous nous laissons la liberté d'utiliser tout autre configuration qui se révélera efficace. 