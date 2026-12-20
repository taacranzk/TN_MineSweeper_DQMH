# TN_MineSweeper_DQMH
LabVIEWのDQMHのサンプルコードとしてマインスイーパーを作りました。

## 環境
* 作成したLabVIEWバージョン：2026 Q3
* 保存したLabVIEWバージョン：2020
* DQMHバージョン：7.1.2

LabVIEW 2020以降なら実行できると思います(未確認)。

**LabVIEWプロジェクトにはDQMHは含まれていません。DQMHはVIパッケージマネージャーなどからダウンロードする必要があります。**

DQMHダウンロードリンク：https://www.vipm.io/package/delacor_lib_dqmh_toolkit/
DQMHについて：https://dqmh.org/

## 遊び方

LabVIEWプロジェクトからApplication.lvlib → Main.viを開き、Main.viを実行します。
 
![alt text](Images\LabVIEW_Project.png)

![alt text](Images/Application_Main.png)

Main.viを実行すると、マインスイーパーの画面が表示されます。

![alt text](Images/UI.png)

画面の説明

* Difficulty：難易度。初級/中級/上級/カスタムから選べます。
初級：マス9x9、爆弾40個
中級：マス16x16、爆弾10個
上級：マス30x16、爆弾99個
カスタム：最大40x40、爆弾は1からマスの数-2
* Mine_Num：爆弾の数。
* Columun：列数
* Row：行数
* !_Num：ゲーム中にたてた！(右クリックで入力したフラグ)の数
* Rest_Mine_Num：ゲーム中の残りの爆弾数
* Resetボタン：現在のゲームをリセットする
* Stopボタン：アプリケーションを終了する
* Field：マインスイーパーのマス。この中のどこかをクリックするとゲーム開始。

![alt text](Images/UI_Playing.png)
ゲーム中画面