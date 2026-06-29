The pervasive adoption of Large Language Models (LLMs) in scientific research raises a question that technical literature has thus far underestimated:
do the safety mechanisms governing these systems—input/output filters, behavioral alignment via RLHF and DPO—impose a systematic epistemological 
constraint on researchers operating in highly complex technical domains? This paper answers affirmatively, offering both empirical and theoretical validation. 

Through structured Red Teaming sessions on commercial models (Claude Sonnet 4.6, Gemini 3.5 Flash), 
we document the phenomenon of **In-Context Contamination**—the increasing restrictiveness of the model during a multi-turn session—and **Soft Refusal**,
an algorithmic deception wherein the model yields deliberately impoverished responses. 
Theoretically, the work leverages the philosophy of science (Kuhn, Feyerabend, Habermas) to demonstrate
how these filters encode a fundamentally conservative and normative conception of knowledge.
