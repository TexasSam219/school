# My Claude Learning Checklist

Tick a box by changing `[ ]` to `[x]` (edit this file on GitHub with the ✏️ pencil icon).

**API credit:** $100 promo credit, **expires Dec 24, 2026** — do the hands-on lessons first.

---

## My setup cell (API Fundamentals, Real World Prompting, Tool Use)

Paste this in place of the lesson's setup cell (the one with `load_dotenv`), then run it first:

```python
%pip install anthropic
from google.colab import userdata
from anthropic import Anthropic

client = Anthropic(api_key=userdata.get('ANTHROPIC_API_KEY'))
```

## Course 2 setup cell (Prompt Engineering tutorial, chapters 1-9)

Replace the lesson's setup cell (the one with `%store -r`) with this, then run it first:

```python
%pip install anthropic
import re
import anthropic
from google.colab import userdata

API_KEY = userdata.get('ANTHROPIC_API_KEY')
MODEL_NAME = "claude-haiku-5-5"

client = anthropic.Anthropic(api_key=API_KEY)

def get_completion(prompt: str, system_prompt="", prefill=""):
    # Newer models don't allow real "prefill", so we ask Claude to start with that text instead
    if prefill:
        prompt = prompt + f"\n\nBegin your response with exactly this text: {prefill}"
    message = client.messages.create(
        model=MODEL_NAME,
        max_tokens=2000,
        system=system_prompt,
        messages=[
          {"role": "user", "content": prompt}
        ]
    )
    return message.content[-1].text
```

Notes:
- No `temperature=` line: the current anthropic package rejects it.
- The `prefill` part makes Chapter 5 (and later chapters that use `prefill=`) work with Haiku 5.5.

## Appendix setup cell (Prompt Engineering 10.1, 10.2, 10.3)

The appendix lessons build the whole `messages` list themselves, so `get_completion` just passes it straight through. (Worked out step by step on Dec 17; `stop_sequences` added Dec 18 for 10.2.)

```python
%pip install anthropic
import re
import anthropic
from google.colab import userdata

API_KEY = userdata.get('ANTHROPIC_API_KEY')
MODEL_NAME = "claude-haiku-5-5"

client = anthropic.Anthropic(api_key=API_KEY)

def get_completion(messages, system_prompt="", stop_sequences=None):
    message = client.messages.create(
        model=MODEL_NAME,
        max_tokens=2000,
        system=system_prompt,
        messages=messages,
        stop_sequences=stop_sequences,
    )
    return message.content[-1].text
```

## Every lesson: the 2 changes to make in Colab

1. **Load the key** — replace any `load_dotenv` / `os.getenv` cell (or `API_KEY = "your_api_key_here"`) with:
   ```python
   from google.colab import userdata
   my_api_key = userdata.get('ANTHROPIC_API_KEY')
   ```
   (In the Prompt Engineering tutorial the variable is called `API_KEY` instead of `my_api_key`.)
2. **Update the model** — change any old model name (like `claude-3-haiku-20240307`) to:
   ```python
   "claude-haiku-5-5"
   ```

Also: click **Run anyway** on the warning, then **Copy to Drive** to save your own copy, and turn on
**Notebook access** for your secret in the 🔑 panel for each new notebook.

## Reading errors

| Error | What it means |
|---|---|
| `SyntaxError` | Typo or layout problem — check the line number and the `^` arrow |
| `NotFoundError` | The thing you asked for doesn't exist (usually an old model name) |
| `BadRequestError` | The request is set up wrong (e.g. a label like `"content"` was changed) |
| `ModuleNotFoundError` | Package not installed in this notebook — run `%pip install anthropic` (each notebook starts empty) |
| `NameError: ... is not defined` | A setup cell wasn't run yet (Colab forgets after you close the tab) — run the cells from the top |
| `AttributeError: 'ThinkingBlock' ... no attribute 'text'` | Newer models put their thinking first — use `response.content[-1].text` instead of `[0]` |
| `TimeoutException: Requesting secret ... timed out` | Turn on Notebook access in the 🔑 panel and click Grant access when asked |
| `TypeError: ... unexpected keyword argument 'temperature'` | Delete the `temperature=0.0,` line from the setup cell and run setup again |
| `_IncompleteInputError: incomplete input` | Quotes don't match — every opening `"` (or `"""`) needs a matching closing one |
| `TypeError: get_completion() got an unexpected keyword argument 'prefill'` | Use the Course 2 setup cell above (it accepts `prefill`) and run it again |
| `BadRequestError: ... does not support assistant message prefill` | Newer models can't be prefilled — use the Course 2 setup cell above |
| `AuthenticationError` | API key missing or wrong — check the 🔑 secret name and Notebook access |
| `AttributeError: 'ThinkingBlock' object has no attribute 'text'` even with `[-1]` | Claude used all of `max_tokens` thinking. Add `thinking={"type": "disabled"},` after the model line (or raise `max_tokens`) |
| `TypeError: ... unexpected keyword argument 'event_handler'` | Newer SDK removed it. Loop instead: `async for event in stream:` then check `event.type == "text"` and print `event.text` |
| `SyntaxError: '(' was never closed` | A `)` got deleted while editing. Every `(` needs its `)` — easiest fix: replace the whole cell |
| `FileNotFoundError: ... prompting_images/...` | Add a cell under setup: `!git clone --depth 1 https://github.com/anthropics/courses.git` then `%cd courses/anthropic_api_fundamentals` |
| `MediaProcessingFailedError ... Could not process image` (Wikipedia link) | Wikipedia blocked the download. Use `1280px` in the link and add `headers={"User-Agent": "ClaudeCourseLearner/1.0 (https://github.com/anthropics/courses)"}` to `httpx.get(...)` |
| `BadRequestError: messages.0.content.0.type: Field required` | A list got wrapped inside another list — in the appendix lessons use the Appendix setup cell above |
| `IndexError: list index out of range` on `response.content[-1]` | Claude sent nothing back. Print `response.stop_reason` to see why |
| `stop_reason` = `refusal` (answer cut off after `<`) | Prompt asks for `<thinking>` tags — rename them, e.g. `<notes>` |

---

## Course 1 — API Fundamentals

- [x] 1. Getting Started — [open](https://githubtocolab.com/anthropics/courses/blob/master/anthropic_api_fundamentals/01_getting_started.ipynb) — *done Nov 22, 2026, plus exercise (chicken joke!)*
- [x] 2. Messages Format — [open](https://githubtocolab.com/anthropics/courses/blob/master/anthropic_api_fundamentals/02_messages_format.ipynb)
- [x] 3. Models — [open](https://githubtocolab.com/anthropics/courses/blob/master/anthropic_api_fundamentals/03_models.ipynb)
- [x] 4. Parameters — [open](https://githubtocolab.com/anthropics/courses/blob/master/anthropic_api_fundamentals/04_parameters.ipynb)
- [x] 5. Streaming (for this lesson: Find & replace model names, delete `temperature=0,`, add `thinking={"type": "disabled"},`, put `api_key=userdata.get('ANTHROPIC_API_KEY')` in the bottom clients) — [open](https://githubtocolab.com/anthropics/courses/blob/master/anthropic_api_fundamentals/05_Streaming.ipynb)
- [x] 6. Vision (images) — [open](https://githubtocolab.com/anthropics/courses/blob/master/anthropic_api_fundamentals/06_vision.ipynb)

## Course 2 — Prompt Engineering Interactive Tutorial

- [x] 0. Tutorial How-To — [open](https://githubtocolab.com/anthropics/courses/blob/master/prompt_engineering_interactive_tutorial/Anthropic%201P/00_Tutorial_How-To.ipynb)
- [x] 1. Basic Prompt Structure — [open](https://githubtocolab.com/anthropics/courses/blob/master/prompt_engineering_interactive_tutorial/Anthropic%201P/01_Basic_Prompt_Structure.ipynb)
- [x] 2. Being Clear and Direct — [open](https://githubtocolab.com/anthropics/courses/blob/master/prompt_engineering_interactive_tutorial/Anthropic%201P/02_Being_Clear_and_Direct.ipynb)
- [x] 3. Assigning Roles — [open](https://githubtocolab.com/anthropics/courses/blob/master/prompt_engineering_interactive_tutorial/Anthropic%201P/03_Assigning_Roles_Role_Prompting.ipynb)
- [x] 4. Separating Data and Instructions — [open](https://githubtocolab.com/anthropics/courses/blob/master/prompt_engineering_interactive_tutorial/Anthropic%201P/04_Separating_Data_and_Instructions.ipynb)
- [x] 5. Formatting Output — [open](https://githubtocolab.com/anthropics/courses/blob/master/prompt_engineering_interactive_tutorial/Anthropic%201P/05_Formatting_Output_and_Speaking_for_Claude.ipynb)
- [x] 6. Thinking Step by Step — [open](https://githubtocolab.com/anthropics/courses/blob/master/prompt_engineering_interactive_tutorial/Anthropic%201P/06_Precognition_Thinking_Step_by_Step.ipynb)
- [x] 7. Using Examples — [open](https://githubtocolab.com/anthropics/courses/blob/master/prompt_engineering_interactive_tutorial/Anthropic%201P/07_Using_Examples_Few-Shot_Prompting.ipynb)
- [x] 8. Avoiding Hallucinations — [open](https://githubtocolab.com/anthropics/courses/blob/master/prompt_engineering_interactive_tutorial/Anthropic%201P/08_Avoiding_Hallucinations.ipynb)
- [x] 9. Complex Prompts from Scratch — [open](https://githubtocolab.com/anthropics/courses/blob/master/prompt_engineering_interactive_tutorial/Anthropic%201P/09_Complex_Prompts_from_Scratch.ipynb)

Bonus appendix (optional, uses the Course 2 setup cell):

- [x] 10.1 Chaining Prompts — [open](https://githubtocolab.com/anthropics/courses/blob/master/prompt_engineering_interactive_tutorial/Anthropic%201P/10.1_Appendix_Chaining%20Prompts.ipynb)
- [x] 10.2 Tool Use — [open](https://githubtocolab.com/anthropics/courses/blob/master/prompt_engineering_interactive_tutorial/Anthropic%201P/10.2_Appendix_Tool%20Use.ipynb)
- [x] 10.3 Search & Retrieval — [open](https://githubtocolab.com/anthropics/courses/blob/master/prompt_engineering_interactive_tutorial/Anthropic%201P/10.3_Appendix_Search%20%26%20Retrieval.ipynb)

## Course 3 — Real World Prompting

- [x] 1. Prompting Recap — [open](https://githubtocolab.com/anthropics/courses/blob/master/real_world_prompting/01_prompting_recap.ipynb)
- [x] 2. Medical Prompt — [open](https://githubtocolab.com/anthropics/courses/blob/master/real_world_prompting/02_medical_prompt.ipynb)
-  [x] 3. Prompt Engineering — [open](https://githubtocolab.com/anthropics/courses/blob/master/real_world_prompting/03_prompt_engineering.ipynb)
- [x] 4. Call Summarizer — [open](https://githubtocolab.com/anthropics/courses/blob/master/real_world_prompting/04_call_summarizer.ipynb)
- [x] 5. Customer Support AI — [open](https://githubtocolab.com/anthropics/courses/blob/master/real_world_prompting/05_customer_support_ai.ipynb)

Folder: https://github.com/anthropics/courses/tree/master/real_world_prompting

## Course 4 — Tool Use

- [ ] 1. Tool Use Overview — [open](https://githubtocolab.com/anthropics/courses/blob/master/tool_use/01_tool_use_overview.ipynb)
- [ ] 2. Your First Simple Tool — [open](https://githubtocolab.com/anthropics/courses/blob/master/tool_use/02_your_first_simple_tool.ipynb)
- [ ] 3. Structured Outputs — [open](https://githubtocolab.com/anthropics/courses/blob/master/tool_use/03_structured_outputs.ipynb)
- [ ] 4. Complete Workflow — [open](https://githubtocolab.com/anthropics/courses/blob/master/tool_use/04_complete_workflow.ipynb)
- [ ] 5. Tool Choice — [open](https://githubtocolab.com/anthropics/courses/blob/master/tool_use/05_tool_choice.ipynb)
- [ ] 6. Chatbot with Multiple Tools — [open](https://githubtocolab.com/anthropics/courses/blob/master/tool_use/06_chatbot_with_multiple_tools.ipynb)

Folder: https://github.com/anthropics/courses/tree/master/tool_use

## Course 5 — Prompt Evaluations (optional, more advanced)

Folder: https://github.com/anthropics/courses/tree/master/prompt_evaluations

---

## Extras to try before the credit expires

- [ ] Workbench in the Console — compare Haiku 5.5, Sonnet 5.5 and Opus 5.5 on the same prompt
- [ ] Install Claude Code on my PC (then `/plugin marketplace add anthropics/skills` works there)
- [ ] Try "Build an agent" in the Console
- [ ] Free video courses: https://anthropic.skilljar.com

## Notes

- Lesson 1: Claude doesn't remember between calls — you send the whole conversation each time.
- Lesson 1: Be specific. "ask for a joke" → Claude asked *me* a joke. "tell me a joke about a chicken" → got a joke.
