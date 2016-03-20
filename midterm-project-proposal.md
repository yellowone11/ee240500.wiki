# Title : 模擬自動停車系統
# Objective：
  手動控制三軸加速計模擬一車子停到指定方框的過程，在wedcam上展示並紀錄車子在路徑中三軸加速計量得的值，得到一個三軸的加速度與時間的函數，然後利用此函數產生三軸的速度與時間以及路徑與時間的關係圖，，並可以在webcam重新畫出該函數，達到模擬停車的效果。
# List of software or hardware components
1. Nitrogen6X board
2. 3D accelerometer
3. webcam  

# Schematic or flow diagram of your system
## Schematic
![](https://github.com/yellowone11/ee240500/blob/master/Screen%20Shot%202016-03-20%20at%2010.54.40%20PM.png)
## Procedure
  1. 利用三軸加速計上的reset鍵來控制三軸加速計記錄加速度的開始與結束
  2. 將記錄到的三軸加速度與時間數據經由Nitrogen6X board 存到PC端 [ax(t),ay(t),az(t)]
  3. 在PC端利用[ax(t),ay(t),az(t)]計算出三軸的速度以及位移
  4. 將這些存取或計算得到的data顯示在網頁上，並且模擬三軸加速計移動的路徑