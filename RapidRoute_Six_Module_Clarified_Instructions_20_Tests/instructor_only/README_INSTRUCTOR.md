# Instructor reference — RapidRoute Logistics

This folder is **not intended for candidate distribution**.

- `../project_files/` contains the starter with prewritten Gemini model helper, `state.py`, `main.py`, `setup.py`, and three TODOs in `agents.py` (schema plus two Gemini functions).
- `../instructor_reference/` contains the completed six-module solution; prompt placeholders have been filled.
- `test_cases.py` contains **exactly 20** independently runnable offline pytest checks worth 3 marks each (60 marks total).

## Offline test command

From the extracted ZIP root:

```bash
python -m pip install -r instructor_reference/requirements.txt
python -m pytest instructor_only/test_cases.py -v
```

To evaluate the **candidate** module files instead of the reference, set the target directory:

```bash
RAPIDROUTE_TARGET=project_files python -m pytest instructor_only/test_cases.py -v
```

Tests inject offline stand-ins for LangChain/Gemini/LangGraph rather than spending Gemini credits; they check the functions, routing logic, and a simulated graph run. They do **not** prove that live Gemini works. A genuine run must be conducted on a permitted machine after `python setup.py`, with valid StoreMySecret credentials and an active Gemini key. No credentials are bundled here.

**Security:** Never distribute a completed `setup.py` that contains a real username/password, and never distribute generated `.env` files. The starter and instructor reference both ship with placeholders.

## December 2026 instruction clarity revision

- Candidate prompts now require **only two** fill-ins (`incident_type` choices and five Pydantic field names). Units, missing-date policy, response tone/length, and safeguards are prewritten.
- Instructions describe `ClaimState` and attribute access on `state["incident_analysis"]` (a Pydantic object), typed CSV conversions, strict late-arrival/insurance-date validation, route names, and the three validator-to-reply edges.
- Exactly 20 tests remain, with existing checks strengthened to cover malformed arrival/insurance dates and all three outgoing validation edges.
- Instructor reference functions are complete; candidate task signatures and required return types remain unchanged.
