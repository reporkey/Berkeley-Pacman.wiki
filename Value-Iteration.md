## Theory
Value Iteration is a Model-based approach. It’s a method of generating a moving policy over an MDP (Markov Decision Processes). The key step during the process is to find the optimal value function V* solving the Bellman equations.[3] Bellman equations can be modified slightly, so they become Q-functions in Q learning. Thus, VI and Q-learning have certain things in common. 

## Evolution and Experiments
We firstly built a map of the game and assigned different rewards to positions where different items locate. For different items, the values are different. 
### Reward
* Enemy Pacman - positive value
* enemy ghost - negative value
* food lost penalty - negative value * number of carrying food
* foods and capsules - positive value
* mid line (delivery line) - positive value * number of carrying food
* walls- none value
Reward given are different to different agents. ~~By iterations, our pacmans are trained to try to get as many rewards as possible, eventually acting intelligently.~~ And by adjusting the value of rewards, we can generate different offensive and defensive strategies.<br>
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