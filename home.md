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
“Q-learning finds a policy that is optimal in the sense that it maximizes the expected value of the total reward over any all successive steps, starting from the current state, Function approximation may speed up learning in finite problems.”[2]
The deep Q-learning was firstly tried, because it’s a technology used in the Alpha-Go, and the trained weight would be more accurate. However, it’s hard to code the neural network, especially when conjuncing it with Q-learning. Then the Approximate Q-learning was tried. The approximate Q-learning approximated the exact Q-function, so we don’t need a large Q-table(thus speeding the training process) or a complicated ANN function.<br>
AQ doesn’t like MCTS at treating rewards. it uses bootstrapping instead of reaching or backpropagating a reward. Sometimes the rewards are sparse, so the AQ algorithm can’t find good rewards. 
### 3.2 Evolution and Experiments
The process of approximate Q-learning training was not smooth.<br> 
The agents stop eating opposite foods in a certain food-eating stage after about 100- rounds training. It’s a problem caused by rewards setting - the rewards are too sparse (there were only score counted, which is the number of food successfully returned). Theoretically speaking, it shouldn't have been a problem, because most commonly used RLs are able to handle it automatically. However, it can lead to a longer term of training to converge estimate and variance, which appears that the “agents stop eating”. So, we made a decision to add more frequent, small pieces of rewards to speed up learning.<br>
After fixing the problem, the performance of the AQ algorithm still was not very good. There are some possible reasons: 1. As our model of RL is linear, the dependence between features can lead to worse performance. 2. The setting of rewards is not excellent. 3. The training is not enough.
## 4. Approach Value Iteration
### 4.1 Theory
### 4.2 Evolution and Experiments

## 5. Conclusions and Reflections

## 6. Specification

## 7. Reference

## 8. Youyube Presentation
  Link to youtube

## 9. Team Members
  - Zichun Zhu - zichunz@student.unimelb.edu.au - 784145
  - Xinmiao Zhang - xinmiaoz@student.unimelb.edu.au - 990601
  - Zhuorui Cai - zhuoruic@student.unimelb.edu.au - 1003142
