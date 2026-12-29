# CellGolf

Four kinds of cell nuclei, told apart in 192 bytes of Python. The weights are inside the file, and there is no neural network.

**[Try it on real tissue](https://paperpaper886.github.io/CellGolf/)**

[`cellgolf.py`](cellgolf.py) defines `f(x)`. It takes a 64×64 RGB `uint8` NumPy array centred on a nucleus and returns 0 epithelial, 1 lymphocyte, 2 macrophage or 3 neutrophil.

## Run it

```bash
git clone https://github.com/paperpaper886/CellGolf && cd CellGolf
pip install numpy pillow
```

```python
import numpy as np
from PIL import Image
from cellgolf import f

tissue = np.array(Image.open("field-99.png").convert("RGB"))
x, y = 144, 235                               # centre of one nucleus
print(f(tissue[y-32:y+32, x-32:x+32]))        # 2, a macrophage
```

The file holds 10 unprintable bytes. Clone or download it rather than copying the text. The page also has a printable version, 214 characters long, that parses to the same program.

## How it works

1. Take four centred windows, 64, 38, 12 and 24 pixels wide.
2. Compute the standard deviation and mean of red, green and blue in each. That makes 24 numbers, plus a constant 67.
3. Multiply by a 25×4 weight table and pick the highest score.

The 100 weights take 76 bytes, because each row shares one byte with the next.

## Results

Tested on 15,494 nuclei from 25 patients in MoNuSAC 2020. Training used 29,611 nuclei from 44 other patients.

| | CellGolf | Small CNN, mean of 3 seeds |
|---|---:|---:|
| Size | 192 B, code and weights | 225,448 B, weights only |
| Macro F1 | 0.714 | 0.675 |
| Epithelial recall | 95.1% | 87.8% |
| Lymphocyte recall | 92.7% | 91.9% |
| Macrophage recall | 42.7% | 70.0% |
| Neutrophil recall | 52.3% | 70.9% |

CellGolf's accuracy is 92.4%, carried mostly by the two common types.

## Limits

- It misses about half of the two rare types. The CNN finds more of them, at the cost of many false macrophage calls.
- The macro F1 gap to the CNN is not settled. Resampling patients gives a 95% interval of −0.061 to +0.101.
- The test nuclei were reused while choosing models, so the scores may run high.
- Human annotations supply each nucleus position. The program only sorts nuclei and cannot find them.
- The byte count leaves out Python, NumPy and image loading.
- For research and learning only, not for diagnosis.

## Image licence

The tissue images (`field-*.png`) come from TCGA through [MoNuSAC 2020](https://monusac-2020.grand-challenge.org/Data/) (Verma et al., IEEE TMI 2021), in the [RationAI edition](https://huggingface.co/datasets/RationAI/MoNuSAC). They are shared under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/): credit required, non-commercial use only.
