[Prophet Model](https://facebook.github.io/prophet/)

``` python

import pandas as pd
import yfinance as yf
from fbprophet import Prophet

stock_code = "AAPL"

code = yf.Ticker(stock_code)
print(code.info)
df = code.history(period="5y")
print(df.head(5))

df.columns

df['ds'] = df.index
df['y'] = df['Close']
df_out = df[['ds','y']]

m = Prophet()
m.fit(df_out)
future = m.make_future_dataframe(periods=365)
future.tail()
forecast = m.predict(future)
forecast[['ds', 'yhat', 'yhat_lower', 'yhat_upper']].tail()

fig1 = m.plot(forecast)
fig2 = m.plot_components(forecast)


```