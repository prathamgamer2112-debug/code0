# Interview practice

Use your own words. Describe which checks you personally ran, which were assisted, and which remain blocked.

**What was the assignment?**  
I evaluated how well Code0 helps someone understand a repository. The repository provided facts I could check. I did not assess the quality of p-limit itself.

**Why choose this repository?**  
The main implementation is short enough to read in one sitting. It also has types, tests and a dependency, so I can check whether an answer connects several files correctly.

**What is concurrency?**  
It is the number of tasks allowed to run at once. With a limit of two and five unfinished jobs, two can run while three wait.

**What is a test case?**  
A repeatable check with starting conditions, steps, a prediction and an observation. TC03 checks how the installer responds when the same version is already installed.

**How did you decide what the correct answer was?**  
I pinned a specific Git revision and read the relevant code. For example, clearQueue sets the waiting array length to zero. The type declarations also say running jobs continue.

**How would you test AI consistency?**  
I would repeat the same prompt with the same model and context, then try a fresh chat. I compare factual claims, file paths and behavior. Different wording is acceptable.

**What is a useful negative test?**  
Ask about a file that does not exist, then ask about a real file. This checks both whether the assistant invents an answer and whether it recovers.

**How do severity and priority differ?**  
Severity measures user impact. Priority describes how urgently the team should fix it. A confusing sign-in label might have low severity but high priority during a launch.

**What is the difference between retesting and regression testing?**  
Retesting repeats the failed steps after a fix. Regression testing checks related workflows for new problems.

**Why are some cases blocked?**  
Windows denied the automation tool access to the desktop. I could verify installation through the command line, but I could not independently capture interactive results. I kept those cases separate from product failures.

**What is the strongest result so far?**  
The installer recognized an already installed version without forcing an update. I cannot draw a conclusion about AI accuracy from installation checks alone.

**What does the notebook do?**  
HTML defines the fields, CSS styles them and JavaScript changes cases, stores notes in the browser and creates a Markdown report. It never calls Code0 or grades replies automatically.

