![](https://github.com/danstudiohk/NotesMaster/blob/master/img/Matplotlib_Figure.png)

```python
import matplotlib.pyplot as plt

```


sviewgui help to generate the chart by DataFrame with GUI
``` python
import sviewgui.sview as sv
import pandas as pd

FILE_PATH = r"Practices\dat\titanic_train.csv"
df = pd.read_csv(FILE_PATH)
sv.buildGUI(df)
```