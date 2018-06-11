# The Need for an Agent-based Middleware

A complex software architecture consists of several interacting modules. It makes the system behavior generally difficult to model, due to the interactions and relationships between the components. However, individual components can be easily modeled. 

Applications of complex architectures can be found in the area of smart grids [WFLP13], multi-agent systems [BBCP05] and cognitive architectures [DiZu08]. Smart grids combines an electric grid with IT infrastructure, where heterogeneous hardware is connected with algorithms. There are drivers for each device, often written in different languages. There are databases to store that data and finally, algorithms like a tap changer algorithm process the data and defines set points, which are written as commands to the devices. In a multi-agent system, each agent may have a very simple behavior, but as an ensemble the system may show emerging behaviors, due to the interaction of the individual agents. Finally, cognitive architectures mimic the decision-making of living beings. Their purpose is to enable a computer to prioritize and select tasks just as good as a human can do. 




Figure 4 1: Complex system of the SiMA cognitive architecture [SWKG15]


All of the above systems face the developer with complicated problems. The goal is therefore to break down a complicated architecture into a modular, complex architecture. It makes the architecture scalable, extensible and testable. The following requirements apply on a complex system:
•	Handle heterogeneity: E.g. several types of hardware from different producers are used in a system
•	Handle complexity: Enable interaction between different components
•	Handle adaptability: Make the system easily testable on component level and allow integration of new components without having to modify larger parts of the system
Usually, a middleware is used for this purpose. A middleware is a software program that acts as a glue between modules and hides the communication infrastructure. It connects disconnected components through an application. It hides the communication infrastructure from the developer and it provides a common interface for the applications, which are part of the system.
