# Writing a task-specific GVF
Notes taken from Craig Sherstan's Dissertation https://sites.ualberta.ca/~pilarski/docs/theses/Sherstan_Craig_D_202009_PhD.pdf and seminar https://www.youtube.com/watch?v=OBktH378C9s 

Continual Learning - agents reconstruct and improve their models of the environment after interacting with it

General Value Functions - allow us to predict any signal available to the agent (not just the reward!) Replace reward R in the return function G with C, the cummulant. Additionally, gamma is replaced as a function of the transitions
![image](https://user-images.githubusercontent.com/74798785/217281340-32e5623b-249c-4c01-91ae-713ba5cf6e6c.png)

GVFs allow us to form a predictive question defined by 3 components:
1. prediction target (cumulant): C
2. prediction timescale: (gamma)
3. policy: (Pi)
Example: "If I drive forward (policy), how much current will my motors draw (cumulant) over the next 3s? (timescale)"

We can be predictive of the agent's sensory-motor experience!

Learning GVFs
GVFs are great for TD learning
![image](https://user-images.githubusercontent.com/74798785/217283530-67c3a439-dbf9-45b5-b713-b8c07d6d0b38.png)

#Representation with GVFs
"An agent's state representation should include introspective signals"
* relate to agent's own learning process
* statistics about the agent's observations
GVFs can help us predict these introspective measures



