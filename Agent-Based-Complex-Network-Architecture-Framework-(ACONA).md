# The Need for an Agent-based Middleware

A complex software architecture consists of several interacting modules. It makes the system behavior generally difficult to model, due to the interactions and relationships between the components. However, individual components can be easily modeled. 

Applications of complex architectures can be found in the area of smart grids [WFLP13], multi-agent systems [BBCP05] and cognitive architectures [DiZu08]. Smart grids combines an electric grid with IT infrastructure, where heterogeneous hardware is connected with algorithms. There are drivers for each device, often written in different languages. There are databases to store that data and finally, algorithms like a tap changer algorithm process the data and defines set points, which are written as commands to the devices. In a multi-agent system, each agent may have a very simple behavior, but as an ensemble the system may show emerging behaviors, due to the interaction of the individual agents. Finally, cognitive architectures mimic the decision-making of living beings. Their purpose is to enable a computer to prioritize and select tasks just as good as a human can do. 

All of the above systems face the developer with complicated problems. The goal is therefore to break down a complicated architecture into a modular, complex architecture. It makes the architecture scalable, extensible and testable. The following requirements apply on a complex system:
* Handle heterogeneity: E.g. several types of hardware from different producers are used in a system
* Handle complexity: Enable interaction between different components
* Handle adaptability: Make the system easily testable on component level and allow integration of new components without having to modify larger parts of the system

Usually, a middleware is used for this purpose. A middleware is a software program that acts as a glue between modules and hides the communication infrastructure. It connects disconnected components through an application. It hides the communication infrastructure from the developer and it provides a common interface for the applications, which are part of the system.

# Goal and Problem Statement
In the research area of smart grids or building automation, there is a demand to implement artificial intelligence in the form of cognitive architectures. Therefore, the goal of the ACONA framework is to enable the implementation cognitive systems in industrial systems on one middleware. Everyone, who has worked with cognitive systems, knows that they are highly complex and “hard to implement”. Around 45 modules are connected and most of them access a database layer too. 
Such a middleware has to satisfy some criteria:

Agent system with „body“ and encapsulated internal functions: An agent system is needed, where the agent provides the body for e.g. a cognitive architecture. The agent need internal functions, which are not directly accessible from other externally. For the use of multiple agents within an environment, i.e. a multi-agent-system, the middleware has be able to handle this.

Necessary infrastructure provided by internal functions: Basic patterns like request/response and publish-subscribe shall be available. All inter-function and inter-agent communication shall be hidden from the developer. Functions shall be able to run in cycles or be triggered on events.

Flexible enough to support a cognitive architecture: The idea is to create one client that represents the embodiment of a cognitive architecture and cognitive functions to it. The functions shall be independent, i.e. clients, which exchange messages. As the functions can be small, there should not be a too big overhead in programming and creation of infrastructure to instantiate the function. Each function can be done as a codelet in LIDA [FMDS14] or rule in SOAR [LCCD12] and they only check one thing when they are triggered.

Existing middleware are able to partly fulfill the proposed requirements. Many of them have a proper infrastructure, where they allow the developer to develop modules. However, they miss the functionality of an agent system. Usually, one client is considered to be a single agent. But then the internal functions are missing. 

Java JADE [BBCP05] provides a highly customizable multi-agent system. It is built as a multi-agent system, where each agent can implement behaviors. A behavior can be very simple, to do only one thing, but also very complicated, which is suitable for building a cognitive architecture. Each agent provides communication through the FIPA protocol. Therefore, it is suited to be used to build a cognitive architecture. However, JADE only provides a minimal infrastructure for using the behaviors. In a cognitive architecture, many functions should be created from the same template. Therefore, a template function has to be generated that provides all necessary patterns. If not, the system developer has to repeat a lot of programming instead of concentrating on the program logic. Finally, behaviors in JADE are not supposed to be parallelizable, i.e. if one behavior is blocked, the whole agent is blocked. Behaviors are always executed in sequence, where they finish their state transitions and then the next behavior can start. That makes it hard to create a cognitive architecture within one agent, which parts runs in different threads. An example of that problem is found in the cognitive agent SiMA [WGFS15], where there is a primary and a secondary process. In theory, these processes should be able to run in parallel.

The idea is to use Java JADE as a base. The existing agent concept as well as the means of communications are used. It is extended with an additional layer. This layer adds thread-based functions instead of behaviours, function dependencies put into the data instead of direct references and external connections to e.g. Junit, where data can be directly injected into the agent. The result is the Agent-based COmplex Network Architecture framework (ACONA).

# References
[BBCP05] 	BELLIFEMINE, FABIO ; BERGENTI, FEDERICO ; CAIRE, GIOVANNI ; POGGI, AGOSTINO: JADE—a java agent development framework. In: Multi-Agent Programming : Springer, 2005, S. 125–147

[DiZu08] 	DIETRICH, DIETMAR ; ZUCKER, GERHARD: New approach for controlling complex processes. An introduction to the 5 th generation of AI. In: Human System Interactions, 2008 Conference on : IEEE, 2008, S. 12–17

[FMDS14] 	FRANKLIN, STAN ; MADL, TAMAS ; D’MELLO, SIDNEY ; SNAIDER, JAVIER: LIDA: A systems-level architecture for cognition, emotion, and learning. In: IEEE Transactions on Autonomous Mental Development Bd. 6 (2014), Nr. 1, S. 19–41

[KoGT16] 	KOTSERUBA, IULIIA ; GONZALEZ, OSCAR J AVELLA ; TSOTSOS, JOHN K: A Review of 40 Years of Cognitive Architecture Research: Focus on Perception, Attention, Learning and Applications. In: arXiv preprint arXiv:1610.08602 (2016)

[LaLR09] 	LANGLEY, PAT ; LAIRD, JOHN E ; ROGERS, SETH: Cognitive architectures: Research issues and challenges. In: Cognitive Systems Research Bd. 10 (2009), Nr. 2, S. 141–160

[LCCD12] 	LAIRD, JOHN E ; CONGDON, CLARE B ; COULTER, KJ ; DERBINSKY, N ; XU, J: The Soar User’s Manual Version 9.3. 2. In: Computer Science and Engineering Department. University of Michigan. Unpublished manuscript (2012)

[SWKF17] 	SIAFARA, LYDIA ; WENDT, ALEXANDER ; KOLLMANN, STEFAN ; FERNBACH, ANDREAS ; PREYSER, FRANZ ; KASTNER, WOLFGANG: Automated Generation and Optimization of Control Strategies for Increased Energy Efficiency in Buildings. In: . Austria, 2017

[SWKG15] 	SCHAAT, SAMER ; WENDT, ALEXANDER ; KOLLMANN, STEFAN ; GELBARD, FRIEDRICH ; JAKUBEC, MATTHIAS: Interdisciplinary Development and Evaluation of Cognitive Architectures Exemplified with the SiMA Approach. In: EAPCogSci, 2015

[THHT13] 	TRAFTON, GREG ; HIATT, LAURA ; HARRISON, ANTHONY ; TAMBORELLO, FRANK ; KHEMLANI, SANGEET ; SCHULTZ, ALAN: Act-r/e: An embodied cognitive architecture for human-robot interaction. In: Journal of Human-Robot Interaction Bd. 2 (2013), Nr. 1, S. 30–55

[WDMB12] 	WENDT, ALEXANDER ; DÖNZ, BENJAMIN ; MANTLER, STEPHAN ; BRUCKNER, DIETMAR ; MIKULA, ALEXANDER: Evaluation of Database Technologies for Usage in Dynamic Data Models-A Comparison of Relational, Document Oriented and Graph Oriented Data Models. In: ICAART (1), 2012, S. 219–224

[WeSa16] 	WENDT, ALEXANDER ; SAUTER, THILO: Agent-Based cognitive architecture framework implementation of complex systems within a multi-agent framework. In: Emerging Technologies and Factory Automation (ETFA), 2016 IEEE 21st International Conference on : IEEE, 2016, S. 1–4

[WFLP13] 	WENDT, ALEXANDER ; FASCHANG, MARIO ; LEBER, THOMAS ; POLLHAMMER, KLAUS ; DEUTSCH, TOBIAS: Software architecture for a smart grids test facility. In: Industrial Electronics Society, IECON 2013-39th Annual Conference of the IEEE : IEEE, 2013, S. 7062–7067

[WGFS15] 	WENDT, ALEXANDER ; GELBARD, FRIEDRICH ; FITTNER, MARTIN ; SCHAAT, SAMER ; JAKUBEC, MATTHIAS ; BRANDSTÄTTER, CHRISTIAN ; KOLLMANN, STEFAN: Decision-making in the cognitive architecture SiMA. In: Technologies and Applications of Artificial Intelligence (TAAI), 2015 Conference on : IEEE, 2015, S. 330–335

[WKSB18] 	WENDT, ALEXANDER ; KOLLMANN, STEFAN ; SIAFARA, LYDIA ; BILETSKIY, YEVGEN: Usage of Cognitive Architectures in the Development of Industrial Applications. In: proceedings of  the 10th International Conference on Agents and Artificial Intelligence, ICAART 2018. Portugal, 2018

[ZSKW18] 	ZUCKER, G. ; SPORR, A. ; KOLLMANN, S. ; WENDT, A. ; CHAIDO, L. SIAFARA ; FERNBACH, A.: A Cognitive System Architecture for Building Energy Management. In: IEEE Transactions on Industrial Informatics Bd. 14 (2018), Nr. 6, S. 2521–2529

[ZWSS16] 	ZUCKER, GERHARD ; WENDT, ALEXANDER ; SIAFARA, LYDIA ; SCHAAT, SAMER: A cognitive architecture for building automation. In: Industrial Electronics Society, IECON 2016-42nd Annual Conference of the IEEE : IEEE, 2016, S. 6919–6924

