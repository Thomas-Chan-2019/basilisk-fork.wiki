# Issues on Vizard
TODO

# Thruster Dynamics (Command, Mapping, Pulse-time)
If using the thruster dynamic effector, make sure that you put the integration timestep of the dynamics of the simulation low enough so that the dynamic effector can input low inputs. The dynamics timestep should be at least equal to the minontime of the thruster. Otherwise this module does not work properly. 

# Multi-sat configurations
TODO

# Making existing Messages to be subscriptable, i.e. to be an Array of messages
Need to add lines following the format below in ``
![image](https://github.com/user-attachments/assets/d7fa6966-fb2c-4906-bdd4-8ade1f5a0e0b)
![image](https://github.com/user-attachments/assets/09960450-2e1c-4d9a-99bb-bf4136a786ea)
