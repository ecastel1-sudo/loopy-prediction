# loopy-prediction
A GNN-based model to help you predict your protein's loopy regions, especially at metal-binding sites.

Metal binding proteins have often characteristic binding sites that are generally loopy, especially in Calmodulin and Lanthanide-binding proteins. This project contains a two-stage lanthanide-binding loop prediction pipeline:
  1. lanthanide_loop_extractor.py — queries RCSB PDB for structures with Ln ions (La, Ce, Nd, Eu, Gd, Tb, Yb), downloads mmCIF files, and extracts protein loop regions within 5 Å of the lanthanide.

  2. lanthanide_feature_extraction.ipynb — extracts geometric + amino-acid composition features from those loops, saves features.csv/parquet, ESM2 embedding (esm2_embeddings.npy), and distribution plots.

  3. lanthanide_gnn_model.ipynb — two-stage ML:                                                                                                                                                               
    - Baseline: Random Forest + Gradient Boosting on scalar features                                                                                                                                          
    - GNN: GATv2 graph attention network on per-residue graphs rooted at the Ln ion                                                                                                                           
    - Trains a proxy designability score combining coordination number, distance, and B-factor terms                                                                                                          
    - Outputs: gnn_best.pt, evaluation plots, learning curves                                                                                                       
  The results are stored in lanthanide_loops/ (CIF files, graphs, features, trained model).  
