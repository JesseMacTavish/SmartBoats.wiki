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
