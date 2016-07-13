# Welcome to the stundent-modelling-env wiki!

This project is a prototype for some of the ideas that came up during my Phd. I attach my thesis document for better documentation. I am new to using repositories so I apologize in advance for lacking to follow any regular standards. This project is meant for researchers aiming to share student models. It is meant to be played with, but it is no ready to be deployed or used in production by any means. 

The project runs on top of the Java Agent Development Framework JADE. Its basically a multi-agent platform that connects student models (built inside the agents) to external tutoring o educational systems. 

To add a new student model use the  ModelAgentTemplate.java file, copy it and modify it following the comments. 

To add a resource monitoring agent use the MonitorAgentTemplate.java file, copy it and modify it following the comments.

I uploaded several of the agents with which I tested my phd, which can be used as examples. Most of them are dependent on third party software:  mouse and keyboard sniffers, windows apps monitors, WEKA and some other codes which I integrated into the monitor and modelling agents.

To keep things running you should only modify or add your agents in the packages for agents:
* ng.agents.model   -> add  a model (transform data or machine learning algorithm) agent using the ModelAgentTemplate.java 
* ng.agents.monitor -> add a monitor (new sniffers or recording tools) agent using the MonitorAgentTemplate.java
* ng.agents.query   -> add a query (used to translate external queries into the protocol the agent understands) agent using the QueryAgentTemplate.

The data folder is the work space for the agents here the will read data from other agents, and write their outputs in text files. In the data folder you can find the "initial config.txt" which has some examples of how I launched the project with Netbeans.

Finally I did not include ITS with which I tested the software. It is a modified version of the [Gnu Tutor](http://www.gnututor.com/) by Andrew N. The modifications that need to be done to any system to interact with the agents in this one is to write its queries on the data/input/nameofthetutor.txt file the answer provided by the agents will be provided in the data/output/nameofthetutor.txt

An example of the queries can be provided in the input file by a knowledge Tracing System would be:

aspect:tutor
output:learningstate:num
output:correctlikelyhood:num
input:lesson:word:CurriculumAssistment958Step2960PointAgivesus64eq16commawhichisfalsePeriodThuscommapointAisnotoneofthesolutionsPeriodLetstrythenextpointPeriodWriteinthevalueontheleftsideoftheequationx2eq16whenyoupluginpointBcommaminus4commaforxPeriod
input:student:word:Stu_6081594975a764c8e3a691fa2b3a321d
input:skill:word:equation_solving
input:answerisright:num:1

where the answer in the output file would be:

correctlikelyhood:0.6314760000000001
learningstate:0.5020000000000002: Stu_6081594975a764c8e3a691fa2b3a321dequation_solving

Note: to run the examples with the GNU tutors you can download the version I modified from: [GNU project modified](https://drive.google.com/file/d/0B_Dk9TS17zYcRnpDd3d2MHZwQUU/view?usp=sharing)  you also require the following text [terms.txt](https://drive.google.com/file/d/0B_Dk9TS17zYcYUdvVXVlMlZ2c00/view?usp=sharing) which must be placed on the root folder of the project. 

For more specific information check the other wiki pages or my [Thesis](https://drive.google.com/file/d/0B_Dk9TS17zYcd2hXcWx4bFFrNFU/view)

or just contact me at benjaminva@gmail.com
