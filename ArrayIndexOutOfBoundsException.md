
<details><summary>ArrayIndexOutOfBoundsException</summary>

```
実際のエラー文
Exception in thread "main" java.lang.ArrayIndexOutOfBoundsException: Index 0 out of bounds for length 0
	at Ex2_02_1_Janken.main(Ex2_02_1_Janken.java:13)

```

```java
class Ex2_02_1_Janken{
	public static void main( String[] args ){
		
		//---定数----------------------------------------------------------
		final String HAND_G = "グー" ;     //ジャンケンの手（グー）
		final String HAND_C = "チョキ" ;   //ジャンケンの手（チョキ）
		final String HAND_P = "パー" ;     //ジャンケンの手（パー）
		
		/*<シナリオ①>
		**コマンドライン引数より2つの文字列を受け取る
		**（ジャンケンを行う2名のプレイヤーの名前として利用）
		*/
		String nameP1 = args[0] ; //ジャンケンを行うプレイヤー1の名前
		String nameP2 = args[1] ; //ジャンケンを行うプレイヤー2の名前

```

#### ■ エラーの原因：`args[0]` の正体

ソースコードの13行目付近にある `args[0]` は、プログラム起動時に渡された「1番目の引数」を指しています。
`String nameP1 = args[0] ;`



</details>

> [!WARNING]
> ArrayIndexOutOfBoundsException: Index 0 out of bounds for length 0
> これは、「中身が空っぽ（長さ0）の配列なのに、0番目のデータを取り出そうとしたよ」というエラー

> [!IMPORTANT]
> ここで「1番目の引数がないよ！」と怒られてる

Eclipseの「実行」ボタンをそのまま押すと、引数は「なし（長さ0）」の状態で起動するため、`args[0]` にアクセスした瞬間にエラーが発生します。

> [!TIP]
> **解決方法：Eclipseで「実行の構成」を設定する**
> 以下の手順で、プレイヤー名などの「引数」をEclipseに設定してあげましょう。
> 1. 実行したいファイルを右クリック ＞ **「実行(R)」** ＞ **「実行の構成(N)...」** を選択
> 2. 画面上部のタブから **「引数 (Arguments)」** をクリック
> 3. **「プログラムの引数 (Program arguments)」** の白い枠の中に、名前をスペース区切りで入力（例：`河野 田中 佐藤`）
> 4. **「実行」** をクリック
> 
> 
> これで、実行した瞬間に `args` 配列に値が入った状態でスタートできます。
