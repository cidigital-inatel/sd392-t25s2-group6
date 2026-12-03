# Workflow atlas

I study how an engineering question determines the order of work. A verification model defines what to expect. A simulator, measurement or solver supplies an observation. The interesting decisions come where these meet. What must the first stage record for the next one to use it, and what would make me revise the procedure? I trace these investigations in the [Group 6 engineering activity record](WORKFLOW-PROGRESS.md) and its [timeline](WORKFLOW-PROGRESS.md#development-through-the-year).

## Framing a question

### Tackling the Space

I began the specification by asking what the downstream decision depends on. For a scoreboard this means identifying the requirement behind a comparison. For a beamformer it means choosing a fault and asking where its effect can be observed. I worked those questions into ten principles and used the proposed demonstrator to show how a principle changes the scope of an experiment.

### Prototime

In Prototime I take one assumption into a small trial. I record what prompted the trial, how I represented the assumption, what happened when I exercised it, and which question I would change as a result. Those notes give the next prototype a reason to exist.

### Explanation and teaching as engineering operations

I used explanation as a check on the design of the investigation. When writing up a comparison, could I show where the expected value came from, when I sampled the observation, and which decision depended on their agreement? In the work plan I made that ability to explain the result one of the criteria for completing a case.

### Analytical premise challenge and archive review

I defined the unit before counting archive activity. One request can produce several messages, tool calls and delegated tasks. I kept the counting and deduplication rules alongside the queries. For the archive index I checked 2,708 timeline rows against the underlying session, message and tool records, comparing 19,080 fields. I also checked sampled excerpts against their source text. This let me distinguish a real gap in the historical material from a row or field lost in the export.

## From coursework to verification questions

### Describe a circuit and its reference model

I compared three VHDL descriptions of the same multiplexer before moving on to clocked storage. With RAM and a real-time clock, the question became when to apply an input and when to sample the result. I set that order in file-driven testbenches so that I could distinguish a difference in the circuit from a difference in when I sampled it.

For the RF predistortion proposal I specified that a lookup table and a memory polynomial should receive the same input vectors. That gave the proposed regressions a common basis for studying word length, overflow and pipeline timing alongside FPGA cost. In the April design review I followed a different question through the feedback loop. Which input sample does a Python prediction belong to by the time the corresponding RTL output reaches the scoreboard? That question determines how to align the two streams before comparing their arithmetic.

### Trace instructions across processor designs

I kept the program fixed across three 32-bit MIPS implementations in Verilog. The same memory image drove each implementation in Vivado XSim, and a store to a known address supplied a common landmark in the results. In the multicycle case I followed the controller through twelve states. In the pipeline I located a store and a younger jump in different stages at the same instant. I wrote down how to reproduce the runs and used Tcl scripts to select signals and time windows in GTKWave. Across the three reports I paired annotated traces with schematics and I/O tables so I could explain where each processor was when it executed the same instruction.

I also organized the surrounding AI-assisted work into ten specialist profiles, including RTL architecture, interface integration, verification and waveform analysis. For waveform analysis, I specified which simulation produces the VCD and which signals to inspect for a stall, a flush or a writeback. That gives the specialist a question about the processor to answer and a way to point to the cycle that supports the answer.

For the single-cycle RISC-V core I encoded a verification program in ROM, specified its expected register and memory signature, and used a SystemVerilog testbench and Vivado XSim to read that signature. For OpenMIPS I wanted to know where control goes when an exception interrupts normal execution. I traced exception entry and return through the CP0 status, cause and exception program counter registers to the logic that selects the next program counter.

### Decide what a testbench must see

I first used a teaching deck covering nine UVM chapters to explain who generates a transaction, who drives it and who observes it. I paired it with a UART microarchitecture study so those roles could be followed into an actual design. In the later testbench I used two bus-functional models, one for the serial line and one for the register interface. Where an observation came from determined which question it could answer.

For the direct-mapped cache, I instrumented an eight-block model and ran a sequence in XSim that revisited addresses sharing an index. I used the access sequence and the counters together to identify when one block replaced another. For the eight-input interrupt controller, I used the XSim waveform to trace a request through polling and priority selection, then followed the handshake to see when the processor acknowledged it.

### Check what crosses an interface

I began the AXI4-Lite work by assigning ownership to four registers. Two took writes from the bus and two took their values from external inputs. That distinction supplied the expected behavior for the SystemVerilog testbench and its XSim log. I then connected a master and carried the earlier checks into a twelve-case self-checking exercise. With both ends of the interface in the testbench, I could check transaction timing, timeouts and error responses.

To study a clock-domain crossing, I gave two designs the same practical problem, a source producing events faster than a destination could sample them. For a latest-value sampler I counted source events and observations. For a request-and-acknowledge bridge I counted accepted transfers and measured latency in destination clocks. Keeping those definitions with the raw measurements and the Vivado and Yosys outputs made the two designs intelligible side by side.

In September I carried those questions into the Group 6 work on AI-assisted engineering. For the UART, concept, built-in self-test and timing cases, I asked what a specialist would need to observe and which part of its result the next specialist could rely on.

<a id="from-a-uart-verification-failure-to-a-standalone-c-tool"></a>

## Developing and documenting a verification workflow

I began with the architecture diagrams and the original SystemVerilog testbench. I used GPT-5.4 to review the RTL and simulation environment and to develop the documentation plan. I traced a transaction through the driver, monitor and scoreboard, then used the working receive path as a reference for completing the transmit side. I also changed the stopping rule. The test had to wait for the scoreboards to account for every generated transaction. That gave the later baud-rate and parity experiments a meaningful baseline. [April UART milestone](WORKFLOW-PROGRESS.md#development-through-the-year)

Vivado compiled the SystemVerilog with xvlog, elaborated the design with xelab and ran the selected UVM test in XSim. For the boundary test, a Tcl script captured signal changes in VCD format. I documented a GTKWave view that opens the capture with the relevant signals and time marker selected. That gives the reader a timing window around the event. The scoreboard log gives the instant to look for. I wanted to select the event once and recover the signal values at that instant without relying on the project task runner. I considered Python, compared C with C++, and chose a standalone C++ program. I used AI to implement and revise it against saved runs. One log began with successful comparisons. That detail changed the selection rule in the reader before any waveform lookup took place.

I traced the observation paths in the architecture study and recorded each testbench extension alongside the behavior it changed. For the waveform guide I grouped signals according to the question I wanted to answer. To correlate an event I selected its timestamp, took the last recorded change of each relevant signal at or before that instant, and interpreted those values together. In the 16-page report, I used two architecture figures to identify the signals before examining them in a third figure from the waveform. I indexed the inputs and tools so the procedure could be repeated for another event.

The original verification tree contained 904 lines of SystemVerilog in 19 files. The submitted tree contained 1,598 lines in 21 files, including comments and blank lines in both counts. I extended the transmit path and added cases that exercise baud rate and parity. Those tests generated four simulator logs and a 682,292-line waveform capture. I can now start with a single event in the log and recover the signal values I need to interpret it.

## Passing work between specialists

### Bounded socio-specialized agent cooperation

I framed a Vivado assignment around one operation and specified which observation the specialist should return. The task and result have separate JSON contracts. I specified a Tcl interface for the operation and a SQLite schema for storing the specialist’s observation with the conditions under which it held. That division gives the reviewer a concrete question to ask before reusing a result. Which operation produced this observation, and does the next task require the same one? [Specialist coordination in the activity record](WORKFLOW-PROGRESS.md#how-specialists-hand-work-to-one-another)

### Multiphysics solver handoffs

In CST I began the handoff with a two-port transmission-line model and specified which traces the solver should return. The four scattering parameters, geometry and run log let me put each trace back in the context of the model and the stopping condition. In COMSOL I designed the handoff around a second client. One client built and solved the model through the Java API and the other opened it for inspection. I compared the computed field with an analytical solution. [CST run and model views](WORKFLOW-PROGRESS.md#cst-studio-suite-2022) · [COMSOL benchmark and field](WORKFLOW-PROGRESS.md#comsol-multiphysics-64)

### Asynchronous agent coordination

I used a manual state change in a scheduling trial to examine what each participant knew when it acted. One read the issue before the change and two read it afterwards. Reconstructing the sequence required the issue revision each had seen. I carried that requirement into the coordination design so an independent task could proceed while a disputed dependency remained open.

### Context runtime specification

I specified how an incoming event, its competing interpretations and a later correction should affect the graph passed to the next model action. I designed trials that swapped timestamps or introduced similar wording to test whether the next decision followed the relevant experience. A separate branch tested where a prior correction still applied. The Erlang prototype exercised fourteen tests, including interruption before a commit and after a commit but before the reply. I recorded the reason for each scenario separately from the Erlang implementation so I could revisit the same decision in a different runtime.

### Tool workbench preservation review

I compared two execution histories that could leave the same message on screen. In one, a job was still running. In the other, the provider retained the last message after the job had ended. I used the pair to specify what a status reporter needs to observe about process lifetime before the interface can tell its reader what is happening.

## Following meaning through revisions

### Concept lineage

I followed the term Context through its first use, a correction and a later use. I kept the surrounding exchange at each point and arranged the successive interpretations into a tree. That let a reader examine which change of meaning had altered the direction of the work.

### Conceptual provenance

I traced an explanation forward to a decision that used it. For each reuse I recorded which part of the earlier formulation still applied and which part acquired a different meaning in the new domain. A derived-from relation lets a later reader retrieve the earlier reasoning and consider the same choice.

### Governed Concept Index and Typed Concept Graph

I worked from an 18-record pilot to a local Python and SQLite mock-up. A source occurrence, a measured co-occurrence and a proposed interpretation each have a distinct record. The graph projection can therefore keep an isolated concept visible and show which passages contributed to a displayed edge. A reader has a way to examine the interpretation as well as the drawing. [Concept Index pilot in the activity record](WORKFLOW-PROGRESS.md#development-through-the-year)

### Observable recording and verified refinement

I read the existing definition alongside its use in a specific project document. I marked the scope of the proposed change and kept the earlier wording available for comparison. Once the intended meaning was shared I could amend the definition. An unsettled interpretation stayed available as a candidate for another reading.

I applied that method to Session, Content and Worktree. For Session, I kept the existing roles, marked their scope as local and added the link to the project ontology. For Content, I kept purpose and origin as the criteria for interpreting a file even when it moved between folders. For Worktree, I could establish that hardware and software were child directories. To define their conceptual relationship I needed evidence beyond their position in the tree.

### Mapping occurrences and attempting a return

I shortened an engineering exchange twice and used the ability to continue it as the test. The first version retained the correction. In the second I encoded which response it modified, checked the relation with cvc5, and queried the target with SWI-Prolog. A fresh agent then continued the inquiry from that reduced account. The two versions made it possible to ask which part of a correction has to travel with its wording. [Representations and the correction target](WORKFLOW-PROGRESS.md#compare-representations-and-study-how-concepts-develop)

## Checking what survives a transition

### Temporal revalidation

A Wi-Fi observation that had aged before use led me to model two times separately, when a value was measured and when an action would take effect. I used a C probe on Android to sample four requested periods, 200 iterations apiece. I used C++ to calculate freshness, Prolog rules to decide when an observation could be used, Tcl to run the study and SQL to query the results. I included the measurements and twelve source listings, 855 lines with tests, so a reader could follow a timing claim back to its calculation. [Timing observations in the activity record](WORKFLOW-PROGRESS.md#study-how-observations-change-before-action)

### Semantic assurance across transitions

For each transition I paired two artifacts, such as a requirement and its specification or a design and its test. I wrote down what the first one required the second to preserve, then compared that expectation with the downstream artifact. By recording where the meaning changed, I could take the next revision back to that particular transition.

### Relational domain ontology assurance

I set out a review that follows a design decision from its purpose and requirement through to verification. At each stage I ask which relationship carries the original purpose forward and where the next artifact expresses it. I call a weakening of this link semantic traceability decay. When a check passes locally and the original engineering question is still open, I trace the requirement forward to find the first transition where its meaning changed.

## Reconstructing earlier work

**Process and Evolution of Knowing.** When a term changes meaning partway through an investigation, the reviewer traces the affected decisions back to the last interpretation the participants shared. In one exchange, an assistant placed development under storage. Revisiting the original distinction restored them as separate contexts and let the investigation continue with a corrected account of their relationship.

**Raw transcript, marked reconstruction and derived analysis.** I preserve the original exchange in sequence. I then reconstruct how the decisions followed from one another, link each passage to its source and develop my interpretation separately. Parallel reviewers can compare those readings, locate a difference precisely and carry it into the next review.

## Workflows recovered from earlier repositories and worktrees

| Workflow | Development and engineering result |
|---|---|
| Cognitive Foundry | In version 1.2 I gave two agents different responsibilities. The first takes an engineer’s initial question, identifies terms with competing readings and writes down assumptions, dependencies and interface contracts. It compares shorter restatements to catch changes in meaning. The second receives the task, the required output and the observation that would satisfy each acceptance criterion. |
| Repository intake and adaptation | Given a new hardware repository, the reviewer locates the design under test, its testbench and the expected simulator. For each requirement or assumption, the reviewer identifies its source and the smallest reproducible check. Before adapting the test infrastructure, the reviewer separates reusable checks from crossbar-specific signal conventions and specifies distinct logs for building and testing the new design. |
| Provider semantics in software translation | When adapting software to SQL Server, I asked what a caller can carry from one operation into the next. Catalog objects survive the end of a call, while requests and sessions have their own lifetimes. Mapping those lifetimes exposed a contract problem for the translation layer. Starting a process for each call gives the caller no continuing session in which to complete a transaction begun earlier. |
| Specialist capability exchange | A specialist returns a JSON record of the assigned task, the operation it tried, the conditions of the check and what it observed. I assigned the Tcl tool two tasks, checking the record against its contract and importing it into SQLite. A later check gets its own identifier, so the next specialist can compare two observations of the same capability, including the circumstances under which each held. |
| Standards and claim review | When I use a standard or research paper to support an engineering claim, I record the passage, its edition where applicable and the conditions under which the claim holds. I distinguish a published definition from a project observation, an interpretation or a proposal. If the reference changes, a reviewer can identify which part of the argument depends on it. |
| Runtime inference experiments | I designed seven stages around a fixed set of model weights. The baseline measures the answer and cost of one invocation. Later stages introduce revision across rounds, independent samples, candidate selection, observations from tools, search and persistent memory. For example, separate sampling and selection stages let me ask whether a gain came from generating more candidates or choosing among them. |
| Semantic assertion checking | I supplied a rule engine with controlled facts and versioned assertion sets. A common reasoning kernel applied the rules, classified each outcome and recorded the inputs and derivation behind it. Two fresh processes reproduced the same findings. I could trace each conclusion, including how the checker handled incomplete or contradictory facts. |
| Adaptive system observation | I designed a read-only observation workflow for Linux. A Go collector takes a bounded sample of the host. An OpenCode agent considers competing explanations and assigns a specialist the follow-up measurement most likely to distinguish them. The specialist records the measurement conditions, any signal that was lost and the influence of collection itself. |
| Agent-state reconstruction and replay | To reconstruct what an agent could know when it made a decision, I specified a reducer that computes the state from events in their recorded order. An investigator can replay up to the decision, branch at that point and substitute a different next event. Comparing the two states isolates what the alternative event would have changed. |
| Comparison across representations | Tcl and SQL independently located the same occurrence in an input identified by its hash. That gave the comparison a fixed reference while the representation changed. A related experiment produced a graph of 58 records and 58 typed edges. With that graph, I could compare the relationships encoded in the projection with the records they came from. |
| Verification from design intent to test evidence | I took the crossbar requirements into a verification constitution, a common test-vector format and an adapter contract mapping those vectors to design signals. Two suite levels address different questions. Nominal cases check the expected behavior of the crossbar. Injected faults check whether the verification setup can detect a specified deviation and report where it occurred. |
| Agent-driven FPGA builds | I specified how a build agent should take hardware descriptions and constraints through Xilinx ISE, from synthesis and implementation through timing analysis to bitstream generation. A separate log at each stage lets a specialist locate the last completed step, inspect the relevant input or report and decide where to resume an interrupted build. |
| EDA runtime architecture study | I followed Vivado startup from the shell wrapper to the native executable, then traced how Tcl registers commands, checks arguments and hands operations to native components. I found more than 200 command-registration matches in the Tcl layer. A specialist can use those maps to trace the implementation of a command, its launch environment or a shared-library dependency. |
| Documentation-grounded BIST preparation | I inventoried 1,133 PDF paths and found 79 readable documents for preparing built-in self-test tasks. Using the Cadence logic and memory test guides, I asked four questions about the beamformer. Which block is under test? What drives it? Where can I observe its response? Which fault would that response reveal? Those choices determine what the proposed self-test could establish. |
| Rootless language toolbox | The rootless Podman build packaged pinned engineering tools so local workflows could invoke them in a common environment. Its built-in suite exercised every installed family on small inputs, including Tcl, SWI-Prolog, Z3 and the C and C++ compilers. Four separate initialization exchanges then returned matching replies from the Tcl and Go language servers and their Model Context Protocol interfaces. [Language toolbox milestone](WORKFLOW-PROGRESS.md#development-through-the-year) |
| Command lifecycle supervision | I used eighteen hook cases to find where a command could outlive the interface reporting its status. I used the cases to separate three responsibilities. The runner owns the process, the supervisor directs a stop request to a specific command, and the terminal displays its state. Recording the event sequence for each case made it possible to trace an ambiguous status back to the component that produced it. |
| Network experiment and rollback | I designed the network experiments around deterministic Go workers. A controller captures the baseline and binds the change, expected observations, stop conditions and rollback steps into one run. A remote worker carries out the assigned operation. If contact breaks, the run ledger identifies the last observed step, and the rollback procedure checks the restored network state before recording completion. |
| Offline node recovery | To recover a stale Git workspace, I defined seven states. The operator first fetches the remote baseline, inventories the local changes and decides which ones to keep, revise or discard before reconciling the branch and index. In the worked case, I recovered a branch with no commits against a three-file remote tree. The operator makes a separate publication decision after reconciliation. |
| Filtered Quarto publication | The publication workflow builds the public reader from two explicit selections, one for pages and one for downloadable resources. A Quarto filter preserves links to selected material and renders other references as plain text. A staging script assembles the rendered pages, browser libraries, resources and search index so the editor can inspect both navigation and search before distribution. |

I used the archive observatory to revisit earlier engineering decisions and an Erlang prototype with fourteen tests to exercise the context runtime. I also traced changes in how I used AI across the projects. In SQL Server I organized the vocabulary by domain so an agent can recover what a term meant where it was used. [Concept vocabulary in the activity record](WORKFLOW-PROGRESS.md#compare-representations-and-study-how-concepts-develop)
