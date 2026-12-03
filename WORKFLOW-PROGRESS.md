# Group 6 engineering activity record

**AI-Assisted Tools and Methods for VLSI Workflows**

Fernando Lessa de Oliveira Magalhães · December 2026

I came to CI-DIGITAL to learn how verification engineers decide what to test. I wanted to build tools that would expose mistakes in my reasoning. That meant writing down a property and asking what observation would contradict it. Formal verification lets me establish what follows from the assumptions I chose. Comparing that result with the behavior of a circuit helps me decide whether I chose the right assumptions.

In the UART work I wrote down what one stage could hand to the next. A simulator log identifies an event, a waveform gives the signal history, and a lookup rule determines which value belongs to that event. I put that rule into a tool so I could select a different event and repeat the comparison. In an agent workflow, shortening the record between stages raised a similar question. Could the next stage still identify the response a correction applied to?

## Development through the year

A security breach involving external agents changed how I spent my engineering time. I shifted part of my workload toward redesigning how I secure the work I delegate to agents. I started with what each agent can read and change, and who reviews its result before the next specialist relies on it.

For the integrated-circuit industry, this is a sign-off problem as much as an intellectual-property problem. A chip team can lose control of proprietary RTL in a single handoff. A change to a timing constraint or to what a test accepts can also give the team a passing report for a design that still has a defect. If the defect is discovered only after tape-out, correcting it can require a silicon respin. That is why security became part of my research into how engineering decisions travel between specialists.

I remember an analogy from a former Altera engineer who later led verification and test at Cadence Design Systems. As I understood him, AI is a monster of our own making. Checking its work calls for a second, more capable monster that can expose mistakes the first one makes. A chip team has to answer for those mistakes at sign-off. The consequences reach everyone who depends on its designs.

What troubles me about the second monster is that I have to teach it what counts as success. Suppose I prove that every request a circuit accepts eventually gets a response. The engineer building the next stage needs that response by a particular clock edge. An answer one cycle late satisfies the property I proved and is already useless to the person who needs it. The word *eventually* was my choice. I could carry that choice into both the design and the verifier and take their agreement as a reason to trust myself.

That is what draws me to formal verification. Once I write down *eventually*, the next engineer can put a finger on that word and explain why a clock cycle matters. That conversation can change the specification while there is still time to change the chip. I want the tools I write to carry the property and its assumptions along with the result. Otherwise, by the time my decision reaches someone else, all they see is a green check where I once had a question.

That timing question led me deeper into Boolean satisfiability (SAT), satisfiability modulo theories (SMT) and automated theorem proving (ATP). With SAT, I can ask whether a sequence of bits encodes a missed deadline within a fixed number of clock cycles. With SMT, I can describe the counter as a fixed-width register and ask whether the deadline still holds when the counter wraps. With a theorem prover, I can ask whether the deadline follows from the assumptions I supplied. Choosing how to pose the question is part of the verification work.

Stephen Wolfram’s work changed how I thought about the knowledge an AI system could use. Mathematica offered equational theorem proving in 2007. By 2009, Wolfram|Alpha was answering questions by computing with curated data. What I found visionary was the idea of putting knowledge into a form a machine could reason with. I brought that question back to my own knowledge base. When a timing result is reused for a design with a different clock, which assumptions still hold? That shifted my attention to how I represent a finding so it can be used again. [Mathematica 6 release](https://announcements.wolfram.com/2007/wolfram-reinvents-mathematica/) · [Wolfram|Alpha launch](https://announcements.wolfram.com/2009/wolframalpha-officially-launched/)

The local verification workflow uses deterministic tools to check what survives a change in representation. In one experiment, an engineering exchange was shortened for use in the next stage. The wording of a correction survived, but the shorter account needed an explicit link to the answer it changed. A local solver checked the constraints on who spoke, in what order and which answer the correction addressed. A logic query could then identify that answer in the shorter account. The investigation continued from that version alone.

The milestones below cover only part of the engineering work I completed during the year.

| When | Work and engineering result |
|---|---|
| December 2025–February 2026 | I compared three VHDL descriptions of a multiplexer, then examined clocked storage and the order of stimulus and observation in file-driven tests. For RF predistortion I proposed giving a lookup table and a memory polynomial the same input vectors to compare fixed-point arithmetic and FPGA resource requirements. |
| April 22, 2026 | I compared the UVM architecture diagrams with the SystemVerilog testbench, extended the reference run in XSim, and used AI to develop a standalone C++ reader for the resulting logs and waveforms. I documented each testbench change against the original design and worked through one event from the scoreboard entry to the signal values at its timestamp. |
| April 26–May 2026 | I reviewed an RF digital predistorter, tracing how feedback timing affects the coefficient update and how the scoreboard compares samples. In the processor studies, stores to memory provided a common observation across three MIPS implementations. A test program supplied the expected register and memory values for a single-cycle RISC-V core. |
| June 2026 | I carried the register-bank checks into a self-checking SystemVerilog testbench for an AXI4-Lite master and subordinate. In the clock-crossing study I defined the unit of observation separately for the sampler and the handshake, then measured delivery and latency under baseline and stress conditions. |
| July–August | I used two published revisions of a 20 × 20 systolic-array simulator to follow the wavefront across the array and compare the same progression between revisions. I subsequently added repository guidance for passing responsibilities, observations and open questions between specialists. |
| September | I kept 18 source records fixed and varied the scoring formula and graph projection in the Concept Index pilot. I used the resulting differences to revise how the design records occurrences, inferred relationships and isolated concepts. In a separate study I assembled a rootless language toolbox, exercised the installed tools on representative inputs and used protocol exchanges to check four persistent interfaces. |
| October | In the Sky/CUA investigation, I traced an architectural question to the runtime component responsible for the behavior. I mapped those dependencies so a specialist taking up the same question would know which component to inspect. |
| November–December | I brought engineering material from several repositories into SQL Server. For each investigation I linked its purpose and results to specific occurrences in the sources and to the representations I used to study them. An agent can retrieve an earlier decision across repositories, examine its context and continue the work. |

Those experiments shaped the question I took into the September Group 6 work plan. For a processor, a program can leave its answer in memory. At a clock boundary, the final value can look right even when events have gone missing. I ask a similar question when an AI-assisted workflow shortens an engineering exchange. What decision must the next stage make, and what information does it need to get that decision right? [Course investigations in the workflow atlas](WORKFLOW-ATLAS.md#from-coursework-to-verification-questions)

## What the workflows make possible

### How specialists hand work to one another

An assignment and its return form a transaction. The proposition under study is that this exchange lets agents maintain consistency and coherence. In the Vivado design, each specialist receives a question and a permitted operation, then reports what the operation showed. The coordination layer relates that return to the original question so the engineer directing the work can decide the next step. I carried the same principle into Cognitive Foundry and repository intake by specifying which assumptions, dependencies and acceptance criteria travel with an assignment. In a scheduling trial, participants reported different states for the same task. Recording which revision each had seen let me account for both observations.

### CST Studio Suite 2022

I specified a two-port transmission-line model, the four scattering parameters I wanted returned and the run information I would need to interpret the traces. On August 24 the specialist ran the CST Studio Suite 2022 transient solver in batch in an Ubuntu container using two CPU threads and one GPU. I could read the geometry beside its schematic, follow each trace to a port pair and consult the log for the stopping condition. I mapped the responsibilities from preparing the model through running the solver to reviewing the returned traces and log.

| Geometry saved by the CST run | The same model in CST Design Studio |
|---|---|
| ![Three-dimensional view of the two-port transmission-line model](figures/cst-two-port-geometry.png) | ![CST schematic showing the model between ports 1 and 2](figures/cst-two-port-schematic.png) |

[View the original CST specialist workflow diagram](figures/cst-solver-workflow.png), from the engineering request through model execution, validation and handoff.

### COMSOL Multiphysics 6.4

I chose a square-domain Laplace problem because its analytical solution gave me a comparison independent of the solver. One client used the COMSOL Java API to build, mesh and solve the model. A second client opened that same model in the native interface. I compared the value at the centre and the area average with their analytical values. Both agreed to within about 10⁻¹⁴. I included the field view and eleven acceptance checks in the report. The agent then sent the PDF to my professor from my Inatel account, completing the handoff from model construction through review to delivery.

![COMSOL model tree and computed scalar field varying from zero to one across a one-metre square](figures/comsol-laplace-viewport.png)

*Viewport from Figure 1 of the emailed COMSOL report. The model tree and colour scale show what the second client could inspect.*

### Compare representations and study how concepts develop

A T-SQL query can recover a dated occurrence. A graph can reveal the relationships that connect it to a later use. Embeddings can identify passages worth reading together, and a geometric mapping can expose their positions under a selected measure. I wanted to know which relationships would survive a change of representation. In one comparison, restoring the link from an annotation to the response it addressed let a fresh agent continue from a shortened record. cvc5 checked that target and SWI-Prolog made the relation queryable. For the vocabulary, I recorded occurrences, considered what each word meant in its engineering domain and kept the decision to adopt a definition separate.

In the Concept Index pilot I found an economical way to raise the scores. I changed the formula. The same 18 records now scored higher, which told me something useful about the measure. Whether two passages use a word in the same sense still requires reading them in context. For that work, a score earns its place by helping me choose which passages to read together.

For document selection I embedded thirteen files and compared each vector with descriptions of engineering roles. The comparison suggested four files to examine as verification evidence, three as technical references, one as a research study and one as a project plan. I kept the four ambiguous assignments available for review. In a separate local processing experiment I used the all-MiniLM-L6-v2 encoder through ONNX Runtime to generate 384-dimensional vectors. Keeping CPU and CUDA execution profiles distinct let me examine the numerical behavior of the worker before reusing its output in retrieval.

### Connect requirements to VLSI verification and test

For the crossbar, I specified a test-vector format and an adapter that could present the same case to the design and the checker. For FPGA builds I specified a different handoff. A build agent takes the HDL and constraints through synthesis, implementation and timing analysis to bitstream generation. In the Cadence study I used a four-channel beamformer to sort 79 readable documents from an inventory of 1,133 PDF paths by the questions they could answer. I mapped simulation to Xcelium, synthesis to Genus and design-for-test questions to Modus, with the intended fault and observation point specified at each step.

For the crossbar I wrote two competing interpretations of the collision flag. One used only the selectors and the other also required both outputs to be enabled. Holding the monitor fixed across five directed Icarus Verilog simulations let me identify the three cases that distinguished those predictions. Those cases gave the enable condition a precise place in the verification requirement.

In the UART study I worked backwards from what the monitor needed to know. To interpret a frame it needed the baud rate and parity for that particular transmission. I put those settings in the transaction and changed when the monitor sampled them. I could then trace the frame under test back to the configuration the driver had used to send it.

### Putting an RF design review to the test

On April 26 I reviewed a proposed digital predistorter for RF power amplifiers. I followed the signal from the digital correction through the amplifier and back to the logic that updates the coefficients. CORDIC appeared in both the signal path and the coefficient update. For each use, I examined which operation it would perform, how much precision it would require and when its result would be valid.

I compared my conclusions with the proposed signal path and verification strategy. For the feedback loop, I asked how the coefficient update would identify the sample it was about to use. A sample can have a perfectly plausible value and still belong to an earlier input. An update that uses it can perform the arithmetic correctly and adjust the coefficients for the wrong event. That made sample alignment a design decision as well as a testbench check. For regression testing, I considered what additional behavior each run would exercise for the time it took.

### Study how observations change before action

A stale Wi-Fi observation led me to distinguish measurement age, clock skew and delay before action. I used a C timing probe to collect 200 observations at each of four requested periods on Android. I used C++ to calculate freshness and Prolog rules to decide when a sample was still admissible. With the C probe, Tcl study runner and SQL queries, that work spans twelve source listings. In the supervision work, eighteen hook cases served a different purpose. I used them to separate ownership of a running process from the request to stop it and the status visible on the terminal.

### Runtime inference and symbolic reasoning

I held the language model’s weights fixed and designed seven stages that change how it is used. I used one invocation as the baseline and specified how to introduce revision, parallel sampling and selection, then tools, search and persistent memory. Changing one intervention at a time gives each comparison an engineering interpretation. An improvement after retrieval, for example, raises a question about what entered the context at that stage.

In one study I used an eight-bit arithmetic logic unit to design a pipeline from circuit behavior to a new test plan. Icarus Verilog compiles the SystemVerilog design and testbench, and its vvp runtime produces the waveform. A Python reader turns signal changes into timestamped facts. SWI-Prolog compares those facts with a separate knowledge base describing ports, states and obligations. The rules generate candidate corner cases with a reason for each one. Across the six implementation files I counted 814 lines, including tests, orchestration, comments and blank lines. If a waveform differs from the prediction, I can inspect the obligation in the model and choose an input that exercises the disputed behavior again.

That distinction also mattered when I shortened the engineering exchange. There the object being checked was a reference between statements. I could express the relationship as a constraint, query its target, and then give the reduced record to a fresh agent to see whether the inquiry could continue. In both studies the choice of representation determines the question the next tool can answer.

[Explore the workflow atlas](WORKFLOW-ATLAS.md)
