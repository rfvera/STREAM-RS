# Uso offline de este repositorio (copia autosuficiente de STREAM-RS)

Este repo es una copia **autosuficiente** de `STREAM-RS/STREAM-RS` (this repository is a
self-contained copy). Si desaparece el upstream, aquí están el código, los pesos, los datos de
ejemplo y los notebooks necesarios para reproducir los tres tutoriales de Aquaverse/MDN.

## Qué contiene

| Ruta | Contenido |
|---|---|
| `MDN/` | Código de `STREAM-RS/MDN-STREAM` v4.0.0 + zips de pesos (`Weights/`) y `Weights_test/` descomprimido (SC_1 lo necesita; `.gitignore` de upstream lo excluía y aquí se forzó su inclusión) |
| `Algorithms/Water_Constituents/Machine_Learning/MDN*` | Los 3 submódulos del repo original, **vendoriados** como carpetas normales (ya no son gitlinks) |
| `notebooks/SC_1_*.ipynb`, `SC_2_*.ipynb`, `SC_3_*.ipynb` | Los tres tutorials, con rutas relativas y parches de compatibilidad v4 |
| `notebooks/data/GLORIA-2022.zip` | GLORIA 2022 (57 MiB; DOI 10.1594/PANGAEA.948492) |
| `notebooks/data/example_imagery/OLCI/...` | Imagen de ejemplo OLCI (03-16-2019, San Francisco Bay) usada por SC_3 |
| `requirements_py38.txt` | Versiones verificadas para Python 3.8 + TensorFlow 2.5 (el `requirements.txt` de MDN v4 apunta a TF 2.20 / Python ≥3.9) |

El único archivo >100 MiB (`sat_cube.nc`, 100.3 MiB) se guarda con **Git LFS**. Hay que tener
`git-lfs` instalado y hacer `git lfs pull` después del clone. Los zips de pesos son blobs normales.

## Instalación (entorno verificado)

```bash
git clone https://github.com/rfvera/STREAM-RS.git
cd STREAM-RS
git lfs install --local && git lfs pull   # `git lfs pull` sin -q; baja sat_cube.nc (100.3 MiB)

conda create -n mdn_env python=3.8
conda activate mdn_env
pip install -r requirements_py38.txt
python -m ipykernel install --user --name mdnstream --display-name "MDN-STREAM (mdn_env)"
```

## Ejecución

Los notebooks esperan como cwd la carpeta `notebooks/` (o la raíz; hay un parche que detecta
ambas). Los datos se leen de `notebooks/data/`.

```bash
cd notebooks
JUPYTER_PATH=... jupyter lab   # o ejecutar con nbclient / kernel "mdnstream"
```

Comprobación mínima sin notebooks:

```bash
python -c "import sys; sys.path.insert(0,'.'); import MDN; print(MDN.__version__); MDN.current_support()"
```

## Notas

- La rama es `master` (igual que el upstream).
- Los pesos `PACE-delivery` (757 MiB en zip) **no** se incluyeron: no los usan los notebooks y
  GitHub limita archivos a 100 MiB. Si se necesitan, `MDN/utils.py` tiene los links de Box.
- **Verificación final:** los tres notebooks se ejecutaron completos **desde un clone limpio**
  de `rfvera/STREAM-RS` (SC_1: 25 celdas, SC_2: 12, SC_3: 17; 0 errores) en `mdn_env`. También se
  verificó `import MDN` v4.0.0 e inferencia con `model_uid=73bf3ca3...`.
- No hay gitlinks: los tres submódulos del upstream son carpetas normales. El repo no depende de
  `STREAM-RS/STREAM-RS` ni de `STREAM-RS/MDN-STREAM` para funcionar.
