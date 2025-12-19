VERSION DETAILS

v1 -> ViT-L/14
v2 -> Linear Proj, ReduceLROnPlateau
v3 -> ViT-B/16
v4 -> VL_OCR and Back to L/14
v5 -> Data augmentation
v6 -> dropout - 0.3
v7 -> ViT-B/16 again
v8 -> alpha-beta       ---FAILURE
v9 -> No text proj   ---val 92
v10 -> Oversample politics  --- val 94  --- TEST 73
v11 -> BAAI/bge-m3 with no oversample  --- val 92    reduce lr
v12 -> BAAI/bge-m3 with oversample  --- val 92   improvement over v11   try text_proj and alpha-beta
v13 -> qwen encoder