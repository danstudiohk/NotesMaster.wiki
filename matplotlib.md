### matplotlib guideline
![](https://github.com/danstudiohk/NotesMaster/blob/master/img/Matplotlib_Figure.png)

```python
import matplotlib.pyplot as plt

```

### Basic code
``` python
# Data part
x = np.random.randint(low=1, high=11, size=50)
y = x + np.random.randint(1, 5, size=x.size)
data = np.column_stack((x, y))

# figure setting (2x1 subplot and each 12width and 4 heihts)
fig, (ax1, ax2) = plt.subplots(nrows=1, ncols=2, figsize=(12, 4))

# chart 1
ax1.scatter(x=x, y=y, marker='o', c='r', edgecolor='b')
ax1.set_title('Scatter: $x$ versus $y$')
ax1.set_xlabel('$x$')
ax1.set_ylabel('$y$')

# chart 2
ax2.hist(data, bins=np.arange(data.min(), data.max()),
         label=('x', 'y'))
ax2.legend(loc=(0.65, 0.8))
ax2.set_title('Frequencies of $x$ and $y$')
ax2.yaxis.tick_right()

```

### sviewgui help to generate the chart by DataFrame with GUI
``` python
import sviewgui.sview as sv
import pandas as pd

FILE_PATH = r"Practices\dat\titanic_train.csv"
df = pd.read_csv(FILE_PATH)
sv.buildGUI(df)
```


