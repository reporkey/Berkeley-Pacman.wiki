# UoM COMP90054 Contest Project

## 1. Introduction
This is written to describe our 3-person team’s approach to project2 of COMP90054. In this project, we aim at designing Pacman agents to compete with other Pacman teams in a Pacman game. The number of eaten foods in a limited time by different teams was used to judging the winner.<br>
We designed three technologies, which are Monte Carlo Tree Search (MCTS), Approximate Q-learning (AQ), and Value Iteration (VI). After comparing the performance of the different technologies, VI was selected to be the most appropriate approach (Just for our implementations, and not means it’s the best approach under all situations).<br>
These technologies were chosen based on two aspects: The expected performance and the difficulty degree of putting it into effort. VI was believed to be efficient and not hard to implement, while Monte Carlo Tree Search and approximate Q-learning were thought to have excellent performance.[1][2]
## 2. Approach Monte Carlo Tree Search
### 2.1 Theory
### 2.2 Evolution and Experiments

## 3. Approach Approximate Q-learning
### 3.1 Theory
“Q-learning finds a policy that is optimal in the sense that it maximizes the expected value of the total reward over any all successive steps, starting from the current state, Function approximation may speed up learning in finite problems.”[2]<br>
The deep Q-learning was firstly tried, because it’s a technology used in the Alpha-Go, and the trained weight would be more accurate. However, it’s hard to code the neural network, especially when conjuncing it with Q-learning. Then the Approximate Q-learning was tried. The approximate Q-learning approximated the exact Q-function, so we don’t need a large Q-table(thus speeding the training process) or a complicated ANN function.<br>
AQ doesn’t like MCTS at treating rewards. it uses bootstrapping instead of reaching or backpropagating a reward. Sometimes the rewards are sparse, so the AQ algorithm can’t find good rewards. 
### 3.2 Evolution and Experiments
The process of approximate Q-learning training was not smooth.<br> 
The pacmans stop eating opposite foods in a certain food-eating stage after about 100- rounds training. It’s a problem caused by rewards setting - the rewards are too sparse (there were only score counted, which is the number of food successfully returned). Theoretically speaking, it shouldn't have been a problem, because most commonly used RLs are able to handle it automatically. However, it can lead to a longer term of training to converge estimate and variance, which appears that the “pacmans stop eating”. So, we made a decision to add more frequent, small pieces of rewards to speed up learning.<br>
After fixing the problem, the performance of the AQ algorithm still was not very good. There are some possible reasons: 1. As our model of RL is linear, the dependence between features can lead to worse performance. 2. The setting of rewards is not excellent. 3. The training is not enough.
## 4. Approach Value Iteration
### 4.1 Theory
Value Iteration is a Model-based approach. It’s a method of generating a moving policy over an MDP (Markov Decision Processes). The key step during the process is to find the optimal value function V* solving the Bellman equations.[3] Bellman equations can be modified slightly, so they become Q-functions in Q learning. Thus, VI and Q-learning have certain things in common. 
### 4.2 Evolution and Experiments
We firstly built a map of the game and assigned different rewards to positions where different items locate. For different items, the values are different. 
Enemy Pacman - positive value, enemy ghost - negative value, foods and capsules - positive value, walls- none value, etc. By iterations, our pacmans are trained to try to get as many rewards as possible, eventually acting intelligently. And by adjusting the value of rewards, we can generate different offensive and defensive strategies.<br>
The designing of our VI approach went through 3 stages.<br> 
Stage1:<br> 
Pitfall: All our pacmans are offensive, and they won’t go back before they eating all the opposite foods. Improvement: We set some rewards to the middle line in the map, so our pacmans will come back to our own section thus assuring the foods carried can be transformed into scores. By adjusting the value of rewards for the middle line, we can control the pacmans come back just after eating any assigned number of foods.
<br> Stage2:<br> 
Pitfall: In this stage, our pacmans would come back but they sometimes keep trying to eat more foods even the gotten foods (scores + foods being carried) are enough. Once the score of one team reaches (total number of foods) / 2 - 2, the game is over directly. The pacmans don’t really need to eat the remaining two foods, and they should go back as soon as possible. Improvement: By changing the rewards of the remaining two foods to 0, the pacmans will go back after getting enough foods.
<br> Stage3:<br> 
In the third stage, we designed two strategies for VI. Both of them performed better than the MCT and AQ algorithms when competing with the baseline team and staff-teams.<br> 
The performance of the two strategies differ. For the first strategy, both the two pacmans offend most of the time. For the second strategy, when there is no sign that any of our foods were eaten, both the pacmans offend. Once the pacmans find that any of our food disappeared, the defensive pacman will come back to the position where the disappeared food locates. So it has more chances to find the enemy Pacman and defeat it.<br> 
Pacmans using the first strategy (offend all the time) often get more scores while pacmans using the second strategy (one defends once any danger was detected) commonly get fewer scores, but win more games. The results are shown below.<br> 
<br>
<img src="https://s2.ax1x.com/2019/10/16/KP7XAe.png" width = "600" height = "80" alt="" align=center /><br>
**（Table: Results Against Baseline Teams)**<br>
<img src="https://s2.ax1x.com/2019/10/16/KP7R7F.png" width = "600" height = "160" alt="" align=center /><br>
**（Table: Results Against Staff Teams)**<br>
Finally, we chose to use the second strategy because it wins more games for us against staff teams, and that’s what we are more interested in.<br>
## 5. Conclusions and Reflections
After comparing so many technologies: MCT, AQ, VI, and MCT with AQ, we finally decided to use the VI approach with the second strategy as the final submitted version.<br> 
This version is not perfect because it can’t assure to defeat all the staff teams every time, and sometimes it loses to other student teams.<br> 
There are still many ways to improve all of these approaches, like setting better features and rewards, increasing the training time and the iteration times, and merging different technologies together. We also believe that if we add the corner detection or more selection models (if-else) into our approaches, they would perform better.
## 6. Specification
In the course of our work, all three of us in the team contributed. We didn’t work in isolation, but communicated with each other frequently. All the achievements are the result of our joint efforts.
## 7. Reference
[1] Guillaume Chaslot, Sander Bakkes, Istvan Szita and Pieter Spronck∗  Monte-Carlo Tree Search: A New Framework for Game AI
Universiteit Maastricht / MICC P.O. Box 616, NL-6200 MD Maastricht, The Netherlands.<br>
[2] Melo, Francisco S. "Convergence of Q-learning: a simple proof" (PDF).<br> 
[3] Unimelb COMP90054 Tim Miller AI Planning for Autonomy 8-9. Markov Decision Processes (MDPs)
## 8. Youyube Presentation
  Link to youtube

## 9. Team Members
  - Zichun Zhu - zichunz@student.unimelb.edu.au - 784145
  - Xinmiao Zhang - xinmiaoz@student.unimelb.edu.au - 990601
  - Zhuorui Cai - zhuoruic@student.unimelb.edu.au - 1003142
