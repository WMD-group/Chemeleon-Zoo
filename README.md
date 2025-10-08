<div align="center">
<img src="./chemeleons.png" height="240" alt="Chemeleons illustration">
</div>

**Chemeleon Zoo** is a directory for the family of Chemeleon generative models, developed for crystal structure and materials design tasks.  It provides links and documentation to individual repositories, covering text-guided generation, de novo structure generation, and crystal structure prediction.

The lead developer is [Dr Hyunsoo Park](https://github.com/hspark1212) as part of the [Materials Design Group](https://github.com/WMD-group) at Imperial College London. 

# Models in the Zoo

## 🦎 Chemeleon: Text-Guided Diffusion Model
[**Repo → chemeleon**](https://github.com/hspark1212/chemeleon)

The original denoising diffusion model that generates **crystal structures directly from text prompts**.  
It supports:
- Text-guided generation (e.g., “orthorhombic LiMnO₄”).
- Composition-based generation.
- Chemical system navigation.

Reference:  
Park *et al.*, *Nat. Commun.* **16**, 4379 (2025). [DOI](https://doi.org/10.1038/s41467-025-59636-y)

## 🦎 Chemeleon-DNG: De Novo Generation & Crystal Structure Prediction
[**Repo → chemeleon-dng**](https://github.com/hspark1212/chemeleon-dng)

Implements models for:
- **DNG (De Novo Generation):** sample new crystals without conditioning.  
- **CSP (Crystal Structure Prediction):** generate candidate structures consistent with known compositions.

Trained on **mp-20** and **alex_mp_20** datasets, using reduced diffusion steps for efficient inference.  
Includes benchmarks with >10,000 generated structures. As simple as `pip install chemeleon-dng`.

# Citation

If you use any of the models in this collection, please cite the following work:

```bibtex
@article{park2025exploration,
  title={Exploration of crystal chemical space using text-guided generative artificial intelligence},
  author={Park, Hyunsoo and Onwuli, Anthony and Walsh, Aron},
  journal={Nature Communications},
  volume={16},
  pages={4379},
  year={2025},
  publisher={Nature Publishing Group}
}
