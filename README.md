import streamlit as st
import pandas as pd
import numpy as np

st.title("競輪AI予想")

money = st.number_input("投資額", value=1000)

data = {
"車番":[1,2,3,4,5,6,7],
"得点":[90,88,85,92,84,83,87],
"1着率":[30,25,20,35,15,10,22]
}

df = pd.DataFrame(data)

df["AIスコア"] = df["得点"]*0.7 + df["1着率"]*0.3

df = df.sort_values("AIスコア",ascending=False)

st.write("AIランキング")

st.dataframe(df)
