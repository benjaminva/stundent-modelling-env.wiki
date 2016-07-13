# Welcome to the stundent-modelling-env wiki!

This project is a prototype for some of the ideas that came up during my Phd. I attach my thesis document for better documentation. I am new to using repositories so I apologize in advance for lacking to follow any regular standards. This project is meant for researchers aiming to share student models. It is meant to be played with, but it is no ready to be deployed or used in production by any means. 

The project runs on top of the Java Agent Development Framework JADE. Its basically a multi-agent platform that connects student models (built inside the agents) to external tutoring o educational systems. 

To add a new student model use the  ModelAgentTemplate.java file, copy it and modify it following the comments. 

To add a resource monitoring agent use the MonitorAgentTemplate.java file, copy it and modify it following the comments.

I uploaded several of the agents with which I tested my phd, which can be used as examples. Most of them are dependent on third party software:  mouse and keyboard sniffers, windows apps monitors, WEKA and some other codes which I integrated into the monitor and modelling agents.

To keep things running you should only modify or add your agents in the packages for agents:
ng.agents.model   -> add  a model (transform data or machine learning algorithm) agent using the ModelAgentTemplate.java 
ng.agents.monitor -> add a monitor (new sniffers or recording tools) agent using the MonitorAgentTemplate.java
ng.agents.query   -> add a query (used to translate external queries into the protocol the agent understands) agent using the QueryAgentTemplate.

The data folder is the workspace for the agents here the will read data from other agents, and write their outputs in text files. In the data folder you can find the "initial config.txt" which has some examples of how I launched the project with netbeans. 
