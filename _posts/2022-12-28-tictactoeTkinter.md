---
layout: single
title: "tkinter 틱택토 게임 만들기: 승패 판정과 minimax"
excerpt: "3×3 보드에서 O와 X를 번갈아 놓는 틱택토를 tkinter로 만듭니다. 버튼 배치, 차례 넘기기, 승패 판정과 컴퓨터 대결(minimax)까지 전체 코드를 담았습니다."
classes: wide
toc: true
toc_sticky: true
categories: [Python]
tags: [파이썬 프로젝트, 게임 개발, GUI, 파이썬]
redirect_from: ["/python project/tictactoeTkinter/"]
---

안녕하세요! 오늘은 `tkinter`로 만든 **틱택토(Tic Tac Toe)** 게임을 정리합니다. 3×3 칸에 번갈아 O와 X를 놓고, 가로·세로·대각선으로 세 칸을 먼저 채우면 이기는 아주 단순한 게임입니다.

단순한 규칙 덕분에 GUI 연습용으로 딱 좋습니다. 버튼을 격자로 배치하는 법, 차례를 넘기는 법, 승패를 판정하는 법을 한 파일 안에서 모두 볼 수 있습니다. 뒤에서는 **컴퓨터와 대결하는 minimax 버전**까지 확장합니다.

![image](https://user-images.githubusercontent.com/47412229/209776495-e44d18ce-675a-468f-8bd4-276b595ae05b.png)

---

## 🎯 1. 개요

| 항목 | 내용 |
| --- | --- |
| 게임 방식 | 3×3 칸, O와 X를 번갈아 놓는다 |
| 승리 조건 | 가로·세로·대각선 8줄 중 하나를 같은 표시로 채운다 |
| 무승부 | 9칸이 모두 차도록 승자가 없을 때 |
| 화면 | `tkinter.Button` 9개를 격자로 배치 |
| 대결 상대 | 1편은 사람끼리, 2편은 컴퓨터(minimax) |

## 🧰 2. 준비물과 실행

`tkinter`는 파이썬에 기본으로 들어 있어 따로 설치할 것이 없습니다. 리눅스에서만 패키지가 필요할 수 있습니다.

```bash
sudo apt install python3-tk
```

코드를 `tictactoe.py`로 저장하고 `python tictactoe.py`로 실행하면 창이 하나 뜹니다.

## ⚙️ 3. 핵심 동작 원리

코드는 네 개의 클래스로 나뉘어 있습니다. 역할이 분명해서 읽기 쉽습니다.

| 클래스 | 역할 | 주요 메서드 |
| --- | --- | --- |
| `Board` | 화면(9개 버튼)과 보드 상태 관리 | `button()`, `play()`, `board_clear()` |
| `Player` | 사람 차례 처리 | `select_block()` |
| `Ai` | 컴퓨터의 한 수 고르기(1편은 랜덤) | `ai_play()` |
| `Check` | 승리·무승부·게임 종료 판정 | `win()`, `draw()`, `game_over()` |

흐름은 이렇습니다.

1. 버튼을 누르면 `Player.select_block()` → `Board.play()`로 좌표가 전달된다.
2. `Check.win()`이 8줄을 검사해 승자를 확인한다.
3. 승자가 없으면 차례를 바꾸고, 컴퓨터 차례면 `Ai.ai_play()`가 빈 칸 하나를 고른다.

8줄을 검사하는 부분은 아래처럼 **줄 단위 목록**으로 만들어 두면 짧아집니다.

```python
lines = [(0,1,2), (3,4,5), (6,7,8),
         (0,3,6), (1,4,7), (2,5,8),
         (0,4,8), (2,4,6)]
if any(board[a] == board[b] == board[c] != "" for a, b, c in lines):
    ...
```

## 💻 4. 전체 코드 (1) 사람끼리 대결

```python

from tkinter import *
from tkinter import messagebox
import random

################################################################################################################
class Board():
    board=[[],[],[]]
    position = {1:"0,0", 2:"0,1", 3:"0,2",
                4:"1,0", 5:"1,1", 6:"1,2", 
                7:"2,0", 8:"2,1", 9:"2,2"}
    board_check_list = [1,2,3,4,5,6,7,8,9]
    lbl = None
    player_change = 1    
    def __init__(self):
        for row in range(3):
            for col in range(3):
                self.board[row].append(self.button(root))
                self.board[row][col].config(command=lambda row=row, col=col:self.play(row, col))
                self.board[row][col].grid(row=row, column=col)
            
        self.lbl = self.state_label(root)
        btn = Button(root, text="CLEAR", font=("arial", 14, "bold"), command=self.board_clear)
        btn.grid(row=3, column=2)
        
    def state_label(self, frame):
        lbl = Label(frame, text="Play Game", font=("arial", 20, "bold"))
        lbl.grid(row=3, column=0, columnspan=2)
        return lbl   
    
    def board_clear(self):
        for row in range(3):
            for col in range(3):
                Board.board[row][col].config(state = NORMAL, 
                                            text = "",
                                            bg="papaya whip")
        self.lbl["text"] = "Play Game"
        self.board_check_list = [1,2,3,4,5,6,7,8,9]                                      
     
    def button(self, frame):
        btn=Button(frame, text="", 
               padx=1, bg="papaya whip", 
               width=3, font=('arial',30,"bold"),
               relief="sunken", bd=5)
        return btn
    
    def play(self, row, col):
        pos = -1        
        for k, v in self.position.items():
            if v == str(row)+","+str(col) :
                pos = k
        print(pos)
        if self.player_change == 1:
            x_player.select_block(row, col)
            self.board_check_list.remove(pos)
            print(self.board_check_list)
            
            if Check.win() :
                print("X win")
                self.lbl["text"] = "X win"
                Check.game_over()
            elif Check.draw() :
                print("Draw")
                self.lbl["text"] = "Draw"
            else: # ai Play
                Ai.ai_play(self.board_check_list, self.lbl)
                                
        #else :            
            # 2 player
            #o_player.select_block(row, col)
            #
            #if Check.win(o_player.player) :
            #    print("O win")
            #    self.lbl["text"] = "O win"
            #    Check.game_over()
            #elif Check.draw():
            #    print("Draw")
            #    self.lbl["text"] = "Draw"
            #else:
            #    self.player_change *= -1
class Ai() :
    def ai_play(board_check_list, lbl):
        if board_check_list != [] :
            pos = random.choice(board_check_list)
            print(pos)
            board_check_list.remove(pos)
            print(board_check_list)
            row, col = Board.position[pos].split(",")
            o_player.select_block(int(row), int(col))
                    
            if Check.win() :
                print("O win")
                lbl["text"] = "O win"
                Check.game_over()
            elif Check.draw() :
                print("Draw")
                lbl["text"] = "Draw"
               
################################################################################################################
class Player():
    player =""
    def __init__(self, player):
       self.player = player   
     
    def select_block(self, row, col):
        Board.board[row][col]["text"] = self.player
        
        # player color : X - deep sky blue / O - lawn green
        if self.player == "X":
                Board.board[row][col].config(state=DISABLED, disabledforeground="deep sky blue")
        elif self.player == "O":
            Board.board[row][col].config(state=DISABLED, disabledforeground="lawn green")
################################################################################################################
                    
################################################################################################################
class Check() :
    def win():
        if (Board.board[0][0]["text"] == Board.board[0][1]["text"] == Board.board[0][2]["text"] !=""):
            return True
        elif (Board.board[1][0]["text"] == Board.board[1][1]["text"] == Board.board[1][2]["text"] !=""):
            return True
        elif (Board.board[2][0]["text"] == Board.board[2][1]["text"] == Board.board[2][2]["text"] !=""):
            return True
        elif (Board.board[0][0]["text"] == Board.board[1][0]["text"] == Board.board[2][0]["text"] !=""):
            return True
        elif (Board.board[0][1]["text"] == Board.board[1][1]["text"] == Board.board[2][1]["text"] !=""):
            return True
        elif (Board.board[0][2]["text"] == Board.board[1][2]["text"] == Board.board[2][2]["text"] !=""):
            return True
        elif (Board.board[0][0]["text"] == Board.board[1][1]["text"] == Board.board[2][2]["text"] !=""):
            return True
        elif (Board.board[2][0]["text"] == Board.board[1][1]["text"] == Board.board[0][2]["text"] !=""):
            return True
        else:
            return False
        
    def draw():
        for row in range(3):
            for col in range(3):
                if Board.board[row][col]["text"] == "" :
                    return False
        return True
    
    def game_over():
        for row in range(3):
            for col in range(3):
                Board.board[row][col]["state"] = DISABLED 
################################################################################################################


# main - begin
root = Tk()
root.title("Tic Tac Toe")
root.resizable(False, False)

board = Board()
x_player = Player("X")
o_player = Player("O")

root.mainloop()
# main - end
```

---

## 🤖 5. minimax 알고리즘으로 컴퓨터와 대결

사람끼리 두는 버전은 컴퓨터가 **빈 칸 중 하나를 랜덤으로** 고르기 때문에 그다지 세지 않습니다. 2편에서는 `minimax()`를 붙여 컴퓨터가 이길 수 있는 수를 찾게 합니다.

minimax는 "내가 두면 점수, 상대가 두면 점수"를 번갈아 계산하며 **끝까지 내다보는** 알고리즘입니다.

- 컴퓨터 차례(`isMaximizing=True`)에는 점수가 **가장 큰** 수를 고른다.
- 사람 차례에는 점수가 **가장 작은** 수를 고른다.
- 점수는 컴퓨터 승리 +1, 무승부 0, 사람 승리 -1로 매긴다.

이 버전에서는 계산에 시간이 걸리기 때문에 컴퓨터의 수를 `threading`으로 따로 돌려 화면이 멈추지 않게 했습니다. 첫 수는 경우의 수가 너무 많아 랜덤으로 두도록 했습니다.

## 💻 6. 전체 코드 (2) minimax 버전

```python

from tkinter import *
from threading import Thread
import random
################################################################################################################
class Board():
    board=[[],[],[]]
    lbl = None       
    def __init__(self):
        for row in range(3):
            for col in range(3):
                self.board[row].append(self.button(root))
                self.board[row][col].config(command=lambda row=row, col=col:self.play(row, col))
                self.board[row][col].grid(row=row, column=col)
        self.lbl = self.state_label(root)
        btn = Button(root, text="CLEAR", font=("arial", 14, "bold"), command=self.board_clear)
        btn.grid(row=3, column=2)
    
    def state_label(self, frame):
        lbl = Label(frame, text="Play Game", font=("arial", 20, "bold"))
        lbl.grid(row=3, column=0, columnspan=2)
        return lbl 
    
    def board_clear(self):
        for row in range(3):
            for col in range(3):
                self.board[row][col].config(state = NORMAL, 
                                            text = " ",
                                            bg="papaya whip")
        self.xFirst()
               
    def button(self, frame):
        btn=Button(frame, text=" ", 
               padx=1, bg="papaya whip", 
               width=3, font=('arial',30,"bold"),
               relief="sunken", bd=5)
        return btn
    
    def xFirst(self):
        r_board = {1:"0,0", 2:"0,1", 3:"0,2",
                   4:"1,0", 5:"1,1", 6:"1,2",
                   7:"2,0", 8:"2,1", 9:"2,2", 
                   }
        if (self.board[0][0]["text"] == self.board[0][1]["text"] == self.board[0][2]["text"] == " ") and \
            (self.board[1][0]["text"] == self.board[1][1]["text"] == self.board[1][2]["text"] ==" ") and \
            (self.board[2][0]["text"] == self.board[2][1]["text"] == self.board[2][2]["text"] == " "):
                r_pos = random.randint(1,9)
                row, col = r_board[r_pos].split(",")
                self.board[int(row)][int(col)]["text"] = "X"
                self.board[int(row)][int(col)].config(state=DISABLED, disabledforeground="deep sky blue")
    
    def win(self, mark):
        if (self.board[0][0]["text"] == self.board[0][1]["text"] == self.board[0][2]["text"] == mark):
            return True
        elif (self.board[1][0]["text"] == self.board[1][1]["text"] == self.board[1][2]["text"] == mark):
            return True
        elif (self.board[2][0]["text"] == self.board[2][1]["text"] == self.board[2][2]["text"] == mark):
            return True
        elif (self.board[0][0]["text"] == self.board[1][0]["text"] == self.board[2][0]["text"] == mark):
            return True
        elif (self.board[0][1]["text"] == self.board[1][1]["text"] == self.board[2][1]["text"] == mark):
            return True
        elif (self.board[0][2]["text"] == self.board[1][2]["text"] == self.board[2][2]["text"] == mark):
            return True
        elif (self.board[0][0]["text"] == self.board[1][1]["text"] == self.board[2][2]["text"] == mark):
            return True
        elif (self.board[2][0]["text"] == self.board[1][1]["text"] == self.board[0][2]["text"] == mark):
            return True
        else:
            return False
    
    def draw(self):
        for row in range(3):
            for col in range(3):
                if self.board[row][col]["text"] == " " :
                    return False
        return True

    def game_over(self):
        for row in range(3):
            for col in range(3):
                self.board[row][col]["state"] = DISABLED 
    
    def threading(self) :
        ai_thread = Thread(target=self.com)
        ai_thread.start()
            
    def play(self, row, col):
        o_player.select_block(row, col)
        if self.win("O") :
            print("O win")
            self.lbl.config(text = "O win", font=("arial", 20, "bold"))                
            self.game_over()
        elif self.draw() :
            print("Draw")
            self.lbl.config(text = "Draw", font=("arial", 20, "bold"))
        else :
            self.lbl.config(text = "Play Game", font=("arial", 20, "bold"))
            
        self.threading()
    
    def com(self): 
        bestScore = -800
        score = 0
        bestMove_row = 0
        bestMove_col = 0     
        for row in range(3):
            for col in range(3):
                if self.board[row][col]["text"] == " ":
                    x_player.select_block(row, col)                    
                    self.board[row][col]["disabledforeground"] = "black"
                    score = self.minimax(self.board, False)                    
                    self.board[row][col]["text"] = " "
                    self.board[row][col].config(state=NORMAL)
                    if score > bestScore :
                        bestScore = score
                        bestMove_row = row
                        bestMove_col  =col
        x_player.select_block(bestMove_row, bestMove_col)        
        
        if self.win("X") :
            print("X win")
            self.lbl.config(text = "X win", font=("arial", 20, "bold"))                
            self.game_over()
        elif self.draw() :
            print("Draw")
            self.lbl.config(text = "Draw", font=("arial", 20, "bold"))
        else :
            self.lbl.config(text = "Play Game", font=("arial", 20, "bold"))
        
    def minimax(self, board, isMaximizing):
        #self.lbl["text"] = "Please wait, AI is choosing."
        self.lbl.config(text = "Please wait, Ai is choosing.", font=("arial", 10, "bold"))
        
        if self.win("X"):
            return 1
        elif self.win("O"):
            return -1
        elif self.draw():
            return 0
    
        if isMaximizing :
            bestScore = -800
            score = 0 
            for row in range(3):
                for col in range(3):
                    if self.board[row][col]["text"] ==" ":
                        self.board[row][col]["text"] ="X"
                        score = self.minimax(board, False)
                        self.board[row][col]["text"] =" "
                        self.board[row][col].config(state=NORMAL)
                    if score > bestScore:
                        bestScore = score
                        print("X : ", bestScore)
            return bestScore
        else:
            bestScore = 800
            score = 0 
            for row in range(3):
                for col in range(3):
                    if self.board[row][col]["text"] ==" ":
                        self.board[row][col]["text"] = "O"
                        score = self.minimax(board, True)
                        self.board[row][col]["text"] =" "
                        self.board[row][col].config(state=NORMAL)
                    if score < bestScore:
                        bestScore = score
                        print("O : ", bestScore)
            return bestScore               
################################################################################################################
class Player():
    player =""
    def __init__(self, player):
       self.player = player   
     
    def select_block(self, row, col):
        Board.board[row][col]["text"] = self.player        
        # player color : X - deep sky blue / O - lawn green
        if self.player == "X":
                Board.board[row][col].config(state=DISABLED, disabledforeground="deep sky blue")
        elif self.player == "O":
            Board.board[row][col].config(state=DISABLED, disabledforeground="lawn green")
################################################################################################################
                    
# main - begin
root = Tk()
root.title("Tic Tac Toe")
root.resizable(False, False)

board = Board()
x_player = Player("X")
o_player = Player("O")
board.xFirst()

root.mainloop()
# main - end
```

---

## ⚠️ 7. 자주 겪는 오류와 개선 팁

| 증상 | 원인 | 해결 |
| --- | --- | --- |
| `ModuleNotFoundError: tkinter` | 리눅스에 Tk 패키지가 없음 | `sudo apt install python3-tk` |
| 이미 놓인 칸을 다시 누르면 표시가 바뀜 | 빈 칸 확인 없이 덮어씀 | `if board[row][col]: return`으로 먼저 막는다 |
| 게임이 끝났는데 계속 둘 수 있음 | 종료 상태를 확인하지 않음 | `game_over()`에서 버튼 `state="disabled"`로 잠근다 |
| minimax 버전에서 창이 잠깐 멈춤 | 끝까지 계산하느라 시간이 걸림 | `threading`으로 분리, 또는 첫 수는 랜덤 |
| 무승부인데 아무 표시도 없음 | 9칸이 찼는지만 검사하지 않음 | `Check.draw()`를 승리 검사 뒤에 호출한다 |

**개선 아이디어**

- **알파-베타 가지치기** — minimax는 비기는 수까지 모두 계산합니다. 가지치기를 넣으면 탐색량이 크게 줄어 반응이 빨라집니다.
- **점수판** — 승·패 횟수를 라벨로 남기면 게임이 훨씬 재미있어집니다.
- **선공 선택** — 시작할 때 O/X를 고르게 하고, 컴퓨터가 선공일 때는 랜덤 대신 모서리를 차지하게 하면 더 강해집니다.

---

## 📝 8. 정리

1. 9개의 버튼을 이차원 리스트로 관리하면 승리 판정이 간단해진다.
2. 승리 판정은 8개의 줄을 목록으로 만들어 비교하면 세 줄이면 끝난다.
3. minimax는 컴퓨터와 사람의 차례를 번갈아 가정하며 점수를 매기는 재귀 함수다.
4. 화면이 멈추는 문제는 `threading`으로 계산을 떼어 내 해결한다.

한 번은 랜덤 버전으로, 한 번은 minimax 버전으로 컴퓨터와 붙어 보세요. 랜덤 버전은 이기기 쉽고 minimax 버전은 비기기도 어렵다는 차이가 확실히 느껴집니다. 😊
