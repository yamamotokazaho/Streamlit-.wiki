**🌟 Streamlit チュートリアル資料**
## 1️⃣ テキスト表示コンポーネント

### 説明： アプリにタイトル・見出し・説明文などのテキストを表示するためのコンポーネントです。

import streamlit as st

* #### タイトル  
st.title("Streamlit チュートリアル")  
st.header("これはヘッダーです")  
st.subheader("これはサブヘッダーです")  

* #### 通常のテキスト
st.text("テキストを表示します。")

## 2️⃣ データ表示コンポーネント

### 説明： データフレームや数値、グラフなどを簡単に表示できます。  
データ分析結果を見せるときに便利です。

import pandas as pd  
import numpy as np  
import streamlit as st  

* #### データフレームの作成
df = pd.DataFrame({
    "名前": ["田中", "佐藤", "鈴木"],
    "点数": [80, 90, 85]
})

* #### 表の表示
st.dataframe(df)       # インタラクティブな表  
st.table(df)           # 静的な表

* #### グラフ表示
st.line_chart(df["点数"])

* #### 指標の表示
st.metric("平均点", "85点", "+5")

## 3️⃣ 入力ウィジェット（インタラクティブコンポーネント）

### 説明：ユーザーから入力を受け取り、アプリを操作できるようにするコンポーネントです。
スライダーやボタンなど、対話的なUIを簡単に追加できます。

import streamlit as st

* #### テキスト入力
name = st.text_input("お名前を入力してください")

* #### スライダー入力
age = st.slider("年齢を選んでください", 0, 100, 25)

* #### セレクトボックス
lang = st.selectbox("好きなプログラミング言語を選択", ["Python", "Java", "C++"])

st.write(f"こんにちは、{name}さん ({age}歳)。  
{lang}が好きなんですね！")

* #### ボタン
if st.button("挨拶する"):  
    st.write("こんにちは！Streamlitへようこそ！")

## 4️⃣ レイアウトコンポーネント

### 説明：アプリの見た目を整えたり、情報を整理して表示するために使います。  
複数列の配置や、折りたたみ、サイドバーなどがあります。  

import streamlit as st

* #### 複数列レイアウト
col1, col2 = st.columns(2)  
col1.write("左の列の内容")  
col2.write("右の列の内容")  

* #### 折りたたみ領域
with st.expander("詳細を見る"):  
    st.write("ここに詳細情報を表示します。")

* #### サイドバー
option = st.sidebar.selectbox("サイドバーの選択", ["A", "B", "C"])  
st.write("選択されたオプション:", option)

## 5️⃣ ステータス表示コンポーネント

### 説明：処理の進行状況や結果をユーザーに伝えるためのコンポーネントです。
成功・警告・エラーなどのメッセージや、進捗バーなどがあります。

import streamlit as st
import time

* #### 成功・警告・エラーのメッセージ
st.success("✅ 処理が完了しました！")  
st.warning("⚠️ 注意：データが少ないです。")  
st.error("❌ エラーが発生しました。")
  
* #### スピナー（処理中の表示）  
with st.spinner("データを読み込み中..."):  
    time.sleep(2)  
st.write("読み込み完了！")  

* #### 進行状況バー
progress = st.progress(0)  
for i in range(100):  
    time.sleep(0.01)  
    progress.progress(i + 1)  
st.write("完了しました！")  