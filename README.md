# IMPORTANT PROGRAMS

# ExpNo 1 :Developing AI Agent with PEAS Description
https://github.com/SyedSaifGhouse/19AI405ExpNo1/tree/main
```
import random

class MedicinePrescribingAgent:
    def __init__(s):
        s.rooms={f"Room {i}":random.uniform(97,102.5) for i in (1,2)}
        s.p=0
        s.r=random.choice(list(s.rooms))

    def run(s):
        print("=== Medicine Prescribing Agent ===")
        for r in list(s.rooms):
            s.r=r
            t=s.rooms[r]
            print(f"\nAgent is in {r}\nPatient Temperature: {t:.1f}°F")
            if t>98.5:
                print("Patient has fever.\nMedicine Prescribed.")
                s.p+=1
            else:
                print("Patient is healthy.\nNo medicine required.")
            if r=="Room 1":
                print("\nMoving from Room 1 to Room 2")
                s.p-=1
        print("\nFinal Performance:",s.p)

MedicinePrescribingAgent().run()
```


# ExpNo 2 : Implement Depth First Search Traversal of a Graph
https://github.com/SyedSaifGhouse/depth-first-searchs/tree/main
```
from collections import defaultdict
import networkx as nx
import matplotlib.pyplot as plt

def dfs(g,s,v,p):
    v[s]=1
    p.append(s)
    for n in g[s]:
        if not v[n]: dfs(g,n,v,p)
    return p

g=defaultdict(list)
G=nx.Graph()
n,e=map(int,input().split())

for _ in range(e):
    u,v=input().split()
    g[u].append(v)
    g[v].append(u)
    G.add_edge(u,v)

print(dfs(g,input(),defaultdict(bool),[]))

nx.draw(G,nx.spring_layout(G),with_labels=True,node_color="lightblue",edge_color="red",node_size=2000,font_weight="bold")
plt.show()
```
only function
```
from collections import defaultdict
import networkx as nx
import matplotlib.pyplot as plt

def dfs(graph,start,visited,path):
    path.append(start)
    visited[start]=True
    for neighbour in graph[start]:
        if visited[neighbour]==False:
            dfs(graph,neighbour,visited,path)
    return path

graph=defaultdict(list)
G=nx.Graph()
```

# ExpNo 3 : Implement Breadth First Search Traversal of a Graph
https://github.com/SyedSaifGhouse/DEPTH-FIRST-SEARCH/blob/main/README.md
```
from collections import deque
from collections import defaultdict

def bfs(graph,start,visited,path):
    queue = deque()
    path.append(start)
    queue.append(start)
    visited[start] = True
    while len(queue) != 0:
        tmpnode = queue.popleft()
        for neighbour in graph[tmpnode]:
            if visited[neighbour] == False:
                path.append(neighbour)
                queue.append(neighbour)
                visited[neighbour] = True
    return path

graph = defaultdict(list)
v,e = map(int,input().split())
for i in range(e):
    u,v = map(str,input().split())
    graph[u].append(v)
    graph[v].append(u)

start = 'A'
path = []
visited = defaultdict(bool)
traversedpath = bfs(graph,start,visited,path)
print(traversedpath)
```
only function
```
from collections import deque
from collections import defaultdict

def bfs(graph,start,visited,path):
    queue = deque()
    path.append(start)
    queue.append(start)
    visited[start] = True
    while len(queue) != 0:
        tmpnode = queue.popleft()
        for neighbour in graph[tmpnode]:
            if visited[neighbour] == False:
                path.append(neighbour)
                queue.append(neighbour)
                visited[neighbour] = True
    return path

graph = defaultdict(list)
```


# ExpNo 4 : Implement A* search algorithm for a Graph
https://github.com/SyedSaifGhouse/A-STAR/blob/main/README.md
```
from collections import defaultdict
import networkx as nx
import matplotlib.pyplot as plt

def a_star(g,h,s,d):
    q={s}; cost={s:0}; p={s:None}
    while q:
        u=min(q,key=lambda x:cost[x]+h[x])
        if u==d:
            path=[]
            while u is not None:
                path.append(u)
                u=p[u]
            path=path[::-1]
            print("\nShortest Path :", " -> ".join(path))
            print("Total Cost :",cost[d])
            return path
        q.remove(u)
        for v,w in g[u]:
            c=cost[u]+w
            if c<cost.get(v,float('inf')):
                cost[v]=c
                p[v]=u
                q.add(v)
    print("Path does not exist!")

g=defaultdict(list); G=nx.Graph()
n,e=map(int,input("Enter number of nodes and edges: ").split())
print("\nEnter the edges (u v cost):")
for i in range(e):
    u,v,w=input(f"Edge {i+1}: ").split()
    w=int(w)
    g[u].append((v,w)); g[v].append((u,w))
    G.add_edge(u,v,weight=w)

print("\nAdjacency List")
for u in g: print(u,"->",g[u])

print("\nEnter Heuristic Values")
h={}
for i in range(n):
    u,x=input(f"{i+1}. Node Heuristic : ").split()
    h[u]=int(x)

print("\nHeuristic Values")
print(h)

pos=nx.spring_layout(G,seed=20)
el=nx.get_edge_attributes(G,'weight')

def draw(edges=None):
    plt.figure(figsize=(8,6))
    nx.draw_networkx(G,pos,node_color="skyblue",node_size=1800,font_size=12,font_weight="bold",edge_color="gray" if edges else "black",width=2)
    if edges: nx.draw_networkx_edges(G,pos,edgelist=edges,edge_color="red",width=4)
    nx.draw_networkx_edge_labels(G,pos,edge_labels=el)
    plt.title("Shortest Path Highlighted (Red)" if edges else "Original Graph")
    plt.axis("off")
    plt.show()

draw()
s=input("\nEnter Start Node: ")
d=input("Enter Goal Node: ")

if s not in g: print("Invalid Start Node!")
elif d not in g: print("Invalid Goal Node!")
else:
    path=a_star(g,h,s,d)
    if path: draw(list(zip(path,path[1:])))
```
- FUNCTION
```
def aStarAlgo(start_node, stop_node):
    open_set = set(start_node)
    closed_set = set()
    g = {}
    parents = {}

    g[start_node] = 0
    parents[start_node] = start_node

    while len(open_set) > 0:
        n = None

        for v in open_set:
            if n == None or g[v] + heuristic(v) < g[n] + heuristic(n):
                n = v

        if n == stop_node or Graph_nodes[n] == None:
            pass
        else:
            for (m, weight) in get_neighbors(n):
                if m not in open_set and m not in closed_set:
                    open_set.add(m)
                    parents[m] = n
                    g[m] = g[n] + weight
                else:
                    if g[m] > g[n] + weight:
                        g[m] = g[n] + weight
                        parents[m] = n
                        if m in closed_set:
                            closed_set.remove(m)
                            open_set.add(m)

        if n == None:
            print('Path does not exist!')
            return None

        if n == stop_node:
            path = []
            while parents[n] != n:
                path.append(n)
                n = parents[n]

            path.append(start_node)
            path.reverse()
            print('Path found: {}'.format(path))
            return path

        open_set.remove(n)
        closed_set.add(n)

    print('Path does not exist!')
    return None
```
  
# EXP 5 HILL CLIMBING
https://github.com/SyedSaifGhouse/HILL-CLIMBING/blob/main/README.md
```
import random,string

def SimpleHillClimbing():
    a=input("Enter the String:")
    b=[random.choice(string.printable) for _ in a]
    score=lambda x:sum(abs(ord(i)-ord(j)) for i,j in zip(x,a))

    s=score(b)
    while True:
        print(b)
        print("Score:",s," Solution:","".join(b))
        if s==0:
            print("\nTarget String Found!")
            break
        c=b.copy()
        c[random.randrange(len(c))]=random.choice(string.printable)
        t=score(c)
        print(c)
        if t<s: b,s=c,t

SimpleHillClimbing()
```
FUNCTION ONLY
```
import random
import string

def SimpleHillClimbing():
    answer = input("Enter the String:")

    best = generate_random_solution(answer)
    best_score = evaluate(best, answer)

    while True:
        print("Score:", best_score, " Solution:", "".join(best))

        if best_score == 0:
            print("\nTarget String Found!")
            break

        new_solution = mutate_solution(list(best))
        score = evaluate(new_solution, answer)

        if score < best_score:
            best = new_solution
            best_score = score

SimpleHillClimbing()
```

# ExpNo 6 : Implement Minimax Search Algorithm for a Simple TIC-TAC-TOE game
https://github.com/SyedSaifGhouse/Minimax-Search-Algorithm/blob/main/README.md
```
import time

class Game:
    def __init__(s):
        s.initialize_game()

    def initialize_game(s):
        s.current_state=[['.']*3 for _ in range(3)]
        s.player_turn='X'

    def draw_board(s):
        for r in s.current_state:
            print(*[c+'|' for c in r])
        print()

    def is_valid(s,x,y):
        return 0<=x<3 and 0<=y<3 and s.current_state[x][y]=='.'

    def is_end(s):
        b=s.current_state
        for i in range(3):
            for r in (b[i],[b[j][i] for j in range(3)]):
                if r[0]!='.' and r.count(r[0])==3: return r[0]
        for r in ([b[i][i] for i in range(3)],[b[i][2-i] for i in range(3)]):
            if r[0]!='.' and r.count(r[0])==3: return r[0]
        return None if any('.' in r for r in b) else '.'

    def minimax(s,maximizing):
        r=s.is_end()
        if r: return {'X':-1,'O':1,'.':0}[r],None,None
        best=-2 if maximizing else 2
        pos=None
        for i in range(3):
            for j in range(3):
                if s.current_state[i][j]=='.':
                    s.current_state[i][j]='O' if maximizing else 'X'
                    v,_,_=s.minimax(not maximizing)
                    s.current_state[i][j]='.'
                    if (v>best if maximizing else v<best):
                        best,pos=v,(i,j)
        return best,*pos

    def max(s): return s.minimax(True)
    def min(s): return s.minimax(False)

    def play(s):
        while True:
            s.draw_board()
            r=s.is_end()
            if r is not None:
                print('The winner is X!' if r=='X' else 'The winner is O!' if r=='O' else "It's a tie!")
                s.initialize_game()
                return

            if s.player_turn=='X':
                t=time.time()
                _,x,y=s.min()
                print('Evaluation time: {}s'.format(round(time.time()-t,7)))
                print('Recommended move: X = {}, Y = {}'.format(x,y))
                x=int(input('Insert the X coordinate: '))
                y=int(input('Insert the Y coordinate: '))
                if s.is_valid(x,y):
                    s.current_state[x][y]='X'
                    s.player_turn='O'
                else: print('The move is not valid! Try again.')
            else:
                _,x,y=s.max()
                s.current_state[x][y]='O'
                s.player_turn='X'

if __name__=="__main__":
    Game().play()
```
FUNCTION ONLY
```
def max():
    
    maxv = -2
    px = None
    py = None
    result = is_end()
    
    if result == 'X':
        return (-1, 0, 0)
    elif result == 'O':
        return (1, 0, 0)
    elif result == '.':
        return (0, 0, 0)
    for i in range(0, 3):
        for j in range(0, 3):
            if current_state[i][j] == '.':
                # On the empty field player 'O' makes a move and calls Min
                # That's one branch of the game tree.
                current_state[i][j] = 'O'
                (m, min_i, min_j) = min()
                # Fixing the maxv value if needed
                if m > maxv:
                    maxv = m
                    px = i
                    py = j
                # Setting back the field to empty
                current_state[i][j] = '.'
    return (maxv, px, py)
def min():
    
    minv = 2
    qx = None
    qy = None
    result = is_end()
    if result == 'X':
        return (-1, 0, 0)
    elif result == 'O':
        return (1, 0, 0)
    elif result == '.':
        return (0, 0, 0)
    for i in range(0, 3):
        for j in range(0, 3):
            if current_state[i][j] == '.':
                current_state[i][j] = 'X'
                (m, max_i, max_j) = max()
                if m < minv:
                    minv = m
                    qx = i
                    qy = j
                current_state[i][j] = '.'
    return (minv, qx, qy)

```


# ExpNo 7 : Implement Alpha-beta pruning of Minimax Search Algorithm for a Simple TIC-TAC-TOE game
https://github.com/SyedSaifGhouse/-Alpha-beta-pruning-of-Minimax-Search-Algorithm/blob/main/README.md
```
import time

class Game:
    def __init__(s):
        s.b=[['.']*3 for _ in range(3)]
        s.player_turn='X'

    def is_end(s):
        b=s.b
        for i in range(3):
            for r in (b[i],[b[j][i] for j in range(3)]):
                if r[0]!='.' and r.count(r[0])==3: return r[0]
        for r in ([b[i][i] for i in range(3)],[b[i][2-i] for i in range(3)]):
            if r[0]!='.' and r.count(r[0])==3: return r[0]
        return None if any('.' in r for r in b) else '.'

    def minimax(s,a,b,maxi):
        r=s.is_end()
        if r is not None: return {'X':-1,'O':1,'.':0}[r],0,0
        best=-2 if maxi else 2
        pos=(None,None)
        for i in range(3):
            for j in range(3):
                if s.b[i][j]=='.':
                    s.b[i][j]='O' if maxi else 'X'
                    v,_,_=s.minimax(a,b,not maxi)
                    s.b[i][j]='.'
                    if (v>best if maxi else v<best): best,pos=v,(i,j)
                    if maxi:
                        a=max(a,best)
                    else:
                        b=min(b,best)
                    if a>=b: return best,*pos
        return best,*pos

    def draw(s):
        for r in s.b: print(*[x+'|' for x in r])
        print()

    def play_alpha_beta(s):
        while True:
            s.draw()
            r=s.is_end()
            if r is not None:
                print('The winner is X!' if r=='X' else 'The winner is O!' if r=='O' else "It's a tie!")
                return

            if s.player_turn=='X':
                t=time.time()
                _,x,y=s.minimax(-2,2,False)
                print('Evaluation time: {}s'.format(round(time.time()-t,7)))
                print('Recommended move: X = {}, Y = {}'.format(x,y))
                x=int(input('Insert the X coordinate: '))
                y=int(input('Insert the Y coordinate: '))
                if 0<=x<3 and 0<=y<3 and s.b[x][y]=='.':
                    s.b[x][y]='X'
                    s.player_turn='O'
                else: print('The move is not valid! Try again.')
            else:
                _,x,y=s.minimax(-2,2,True)
                s.b[x][y]='O'
                s.player_turn='X'

Game().play_alpha_beta()
```
ONLY FUNCTION
```
def max_alpha_beta(alpha, beta):
    maxv = -2
    px = None
    py = None

    result = is_end()

    if result == 'X':
        return (-1, 0, 0)
    elif result == 'O':
        return (1, 0, 0)
    elif result == '.':
        return (0, 0, 0)

    for i in range(0, 3):
        for j in range(0, 3):
            if current_state[i][j] == '.':
                current_state[i][j] = 'O'

                (m, _, _) = min_alpha_beta(alpha, beta)

                if m > maxv:
                    maxv = m
                    px = i
                    py = j

                current_state[i][j] = '.'

                if maxv >= beta:
                    return (maxv, px, py)

                if maxv > alpha:
                    alpha = maxv

    return (maxv, px, py)


def min_alpha_beta(alpha, beta):
    minv = 2
    qx = None
    qy = None

    result = is_end()

    if result == 'X':
        return (-1, 0, 0)
    elif result == 'O':
        return (1, 0, 0)
    elif result == '.':
        return (0, 0, 0)

    for i in range(0, 3):
        for j in range(0, 3):
            if current_state[i][j] == '.':
                current_state[i][j] = 'X'

                (m, _, _) = max_alpha_beta(alpha, beta)

                if m < minv:
                    minv = m
                    qx = i
                    qy = j

                current_state[i][j] = '.'

                if minv <= alpha:
                    return (minv, qx, qy)

                if minv < beta:
                    beta = minv

    return (minv, qx, qy)
```


# ExpNo 8 : Solve Cryptarithmetic Problem,a CSP(Constraint Satisfaction Problem) using Python
https://github.com/SyedSaifGhouse/Cryptarithmetic-Problem/blob/main/README.md
```
from itertools import permutations
def solve_cryptarithmetic():
    for perm in permutations(range(10), 8):
        S, E, N, D, M, O, R, Y = perm
        if S == 0 or M == 0:
            continue

        SEND = 1000 * S + 100 * E + 10 * N + D
        MORE = 1000 * M + 100 * O + 10 * R + E
        MONEY = 10000 * M + 1000 * O + 100 * N + 10 * E + Y

        if SEND + MORE == MONEY:
            return SEND, MORE, MONEY

    return None
solution = solve_cryptarithmetic()

if solution:
    SEND, MORE, MONEY = solution
    print(f'SEND = {SEND}')
    print(f'MORE = {MORE}')
    print(f'MONEY = {MONEY}')
else:
    print("No solution found.")
```

- FOR TWO EXAMPLES
```
from itertools import permutations

def solve_send_more():
    for p in permutations(range(10),8):
        S,E,N,D,M,O,R,Y=p
        if S==0 or M==0: continue
        SEND=1000*S+100*E+10*N+D
        MORE=1000*M+100*O+10*R+E
        MONEY=10000*M+1000*O+100*N+10*E+Y
        if SEND+MORE==MONEY: return SEND,MORE,MONEY

def solve_two_four():
    for p in permutations(range(10),6):
        T,W,O,F,U,R=p
        if T==0 or F==0: continue
        TWO=100*T+10*W+O
        FOUR=1000*F+100*O+10*U+R
        if TWO+TWO==FOUR: return TWO,FOUR

a=solve_send_more()
b=solve_two_four()

if a:
    SEND, MORE, MONEY = a
    print(f'SEND = {SEND}')
    print(f'MORE = {MORE}')
    print(f'MONEY = {MONEY}')
else: print("No solution found.")

print()

if b:
  TWO, FOUR = b
  print(f'TWO = {TWO}')
  print(f'TWO = {TWO}')  
  print(f'FOUR = {FOUR}')
else: print("No solution found.")
```

# ExpNo 9: Solve Wumpus World Problem using Python demonstrating Inferences from Propositional Logic
https://github.com/SyedSaifGhouse/wumpus__world/blob/main/README.md
```
w=[["Save","Breeze","PIT","Breeze"],["Smell","Save","Breeze","Save"],["WUMPUS","GOLD","PIT","Breeze"],["Smell","Save","Breeze","PIT"]]
r=c=0
a=True
s=0

while True:
    x=input("press u to move up\npress d to move down\npress l to move left\npress r to move right\n")
    dr,dc={"u":(-1,0),"d":(1,0),"l":(0,-1),"r":(0,1)}.get(x,(0,0))
    nr,nc=r+dr,c+dc
    if x not in "udlr" or not(0<=nr<4 and 0<=nc<4): print("move denied")
    else: r,c=nr,nc
    print("current location: ",w[r][c],"\n")

    if w[r][c]=="Smell" and a:
        if input("do you want to throw an arrow-->\npress y to throw\npress n to save your arrow\n")=="y":
            x=input("press u to throw up\npress d to throw down\npress l to throw left\npress r to throw right\n")
            dr,dc={"u":(-1,0),"d":(1,0),"l":(0,-1),"r":(0,1)}.get(x,(0,0))
            nr,nc=r+dr,c+dc
            if 0<=nr<4 and 0<=nc<4 and w[nr][nc]=="WUMPUS":
                print("wumpus killed!")
                s+=1000
                w[nr][nc]=w[1][0]=w[3][0]="Save"
            else:
                print("arrow wasted...")
                s-=10
            print("score: ",s)
            a=False

    if w[r][c]=="WUMPUS":
        s-=1000
        print("\nWumpus here!!\n You Die\nAnd your score is: ",s,"\n")
        break
    if w[r][c]=="GOLD":
        s+=1000
        print("GOLD FOUND!You won....\nYour score is: ",s,"\n")
        break
    if w[r][c]=="PIT":
        s-=1000
        print("Ahhhhh!!!!\nYou fell in pit.\nAnd your score is: ",s,"\n")
        break
```


# ExpNo:10 Implementation of Classical Planning Algorithm
https://github.com/SyedSaifGhouse/CLASSICAL-PLANNING/blob/main/README.md
```
from collections import deque

def find_plan(s,g,a):
    q=deque([(s,[])])
    v={frozenset(s.items())}
    while q:
        s,p=q.popleft()
        if s==g: return p
        for n,d in a.items():
            if all(s.get(k)==x for k,x in d['precondition'].items()):
                t=s.copy()
                t.update(d['effect'])
                k=frozenset(t.items())
                if k not in v:
                    v.add(k)
                    q.append((t,p+[n]))
    print("No plan exists.")

s={'A':'Table','B':'Table'}
g={'A':'B','B':'Table'}
a={
'move_A_to_B':{'precondition':{'A':'Table','B':'Table'},'effect':{'A':'B'}},
'move_B_to_Table':{'precondition':{'A':'Table','B':'B'},'effect':{'B':'Table'}}
}
print("Example 1:")
print("Plan:",find_plan(s,g,a))

s={'A':'Table','B':'Table','C':'Table'}
g={'A':'B','B':'C','C':'Table'}
a={
'move_A_to_B':{'precondition':{'A':'Table','B':'Table'},'effect':{'A':'B'}},
'move_B_to_C':{'precondition':{'A':'B','B':'Table','C':'Table'},'effect':{'B':'C'}},
'move_C_to_Table':{'precondition':{'A':'B','B':'C','C':'C'},'effect':{'C':'Table'}}
}
print("\nExample 2:")
print("Plan:",find_plan(s,g,a))
```
