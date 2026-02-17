# Function Calls - Cons

FUNCTION CALLING: OPAQUE REASONING
BLACK BOX MODEL
User: "What's the weather in Boston?"
INTERNAL REASONING
(HIDDEN FROM USER)
??? Why Boston?
??? Why weather function?
??? How did it decide args?
??? What about other options?
{"name": "get_weather", "args": {"city": "Boston"}}
PROBLEMS
X No intermediate thoughts visible
X Can't see decision process
X Hard to debug wrong function calls
X No explanation of argument choices
X Difficult to audit model behavior
X Trust issues: "Why did it do that?"
VS. ReAct (Transparent):
Thought: "I need weather info for Boston..."
Action: get_weather["Boston"]
Observation: "Sunny, 72°F"
Thought: "Perfect, I have the answer..."

Opaque Reasoning: The black box model's internal decision-making process for function calls (like why it chose Boston or the weather function) is hidden from the user and difficult to audit or debug.
Problems: Lack of visibility leads to trust issues and difficulty debugging wrong function calls or understanding argument choices.
ReAct (Transparent): The ReAct model explicitly shows its "Thought," "Action," and "Observation" steps, making the process clear and understandable.
Comparison: The example uses a simple user query, "What's the weather in Boston?", to demonstrate how the transparent approach (ReAct) addresses the problems inherent in the opaque approach.
