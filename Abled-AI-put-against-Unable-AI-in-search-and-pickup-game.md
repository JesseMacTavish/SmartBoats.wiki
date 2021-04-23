# Introduction 
This project compares two types of Artificial Intelligence Agents, one abled and another one unable. The prototype is based on a simple game SmartBoats in Unity from Yvens Rebouças Serpa, where the Boats Agents and the Pirate Agents compete against each other in obtaining the highest score. Boats obtain points by collecting the Boxes that are scattered around the area and Pirates obtain less points by collecting those Boxes but get significantly more for catching smaller Boats. They play a short round after which the winner is chosen that is then used in creating a next generation of Agents for the next round using his properties. Together this makes a competition of ever evolving Agents in a free-for-all collect game. 

The goal of this project was to add a new type for each Agent, Abled Boat and Abled Pirates, that could use newly implemented powerup pickups and comparing their score output to the normal unable Agents to verify the efficiency of the implementation.

 ![](https://i.gyazo.com/7ac3c73bd611c0428dfff2b3bf364f33.png)

# Implementation
The implementation involves 3 powerups pickups and Abled Boat with Abled Pirate agents. The powerups are as followed:

* •	Speed powerup – Blue

   o	Doubles the speed of the agent

* •	Pull powerup - Purple

   o	Slowly pulls all interesting for the agent objects in its view towards him

* •	Multiplier powerup – Green

   o	Doubles the points that the agents gain


The abled agents are generated separately from the normal ones and are indicated with a big red flag. Unlike the normal ones, they can detect and pick up the powerups that are scattered randomly around the play area along with box pickups. 

All agents go for the highest value object in their field of vision and that value is determined by the objects weight and the distance factor, so that they go for the closest object that they are interested in. Abled agents additionally calculate the value of the powerups by their weight, distance factor and also the environment factor, which rises with the more objects there are in the Agent’s field of vision. It is made this way so that the Agents prioritize picking up powerups first when surrounded by a lot of objects to get the maximum benefit from the powerup. 

Agent’s properties mutate with each generation, endorsing change in their behavior, good or bad. Then the next generation inherits those properties from the best performing agent and mutates those properties even further simulating learning. 


![](https://i.gyazo.com/d50dfcd9c3613eb2392a43e9a781421c.mp4)

# Results
Playtesting showed that the negative mutation for the powerups factors had an opposite effect on Abled Agents which resulted in them staying away from the powerups, rather than picking them up. It persisted through dozens of generations in multiple simulations, so it was decided to restrain negative mutation so that it would not repel Abled Agents. The following comparisons were made with this negative mutation restraint. 

The first comparison between the winners was run using these game parameters:

•	Round Time: 10s 

•	Boxes in the area: 150

•	Powerups in the area: 80

•	Boats: 15

•	Abled Boats: 15

•	Pirates: 8

•	Abled Pirates: 8

Winner scores of all Agents through 100 rounds were accounted for and a conclusion was made that the Abled Agents performed better than the unable ones. Abled Boats would always outperform the normal Boats by average of 5 points. Abled Pirates, on the other hand, were not stable all the time and sometimes got defeated by unable Pirates, but still held a very high win rate by a margin.

The results are shown in the chart below with the points count and generations count as the values:

![](https://i.gyazo.com/c120e4f20812892a56420a2b49d17163.png)

[Demo GIF.](https://drive.google.com/file/d/1ea_QPSbWJYGLy3TgJSzckpIfQ5qfKF92/view?usp=sharing)

In the first comparison, considering the round time limit of 10 seconds, it was assumed that the full potential of the powerups was not discovered, because Agents would often run out of time before they could use them. Since the powerups remained active until the end of the round, it should have given a big boost for the Abled Agents performance and given a better picture of the difference between the two types of Agents. It was decided to increase the round time by 10 seconds, making it 20s for each generation round. Parameters for the second comparison:

•	Round Time: 20s 

•	Boxes in the area: 150

•	Powerups in the area: 80

•	Boats: 15

•	Abled Boats: 15

•	Pirates: 8

•	Abled Pirates: 8

Unfortunately, due to negative mutation in the Abled Pirate the results were a little tainted, since the Pirates would often run away from or ignore the Boats they needed to catch leaving their score abnormally low.

While, Abled Pirates lost against normal Pirates, Abled Boats gained even a bigger advantage against normal Boats and were ahead of them by an average of 7 points.

![](https://i.gyazo.com/d61e53f10589153143f4361557fdf456.png)

In conclusion, it was clear that the Abled Agents generally performed better than Unable Agents with the right use of the powerups throughout the play area. However, the learning capabilities of the Agents remained stagnant, either because of poor mutations or because of an insufficient number of generations simulations.