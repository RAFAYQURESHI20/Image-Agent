# Image Generation / UI Design Agent

A Python notebook that builds a **UI design agent** capable of:
1. **Extracting brand/design “DNA”** from a brand guidelines image (`guide.png`).
2. **Generating UI design concepts** from a user description while staying consistent with the brand.
3. **Rendering UI mockup images** using an image-capable Gemini model.
4. **Evaluating mockups** against the original brand guidelines using an LLM-based rubric (pass/fail).

This workflow is implemented with **Google Agent Development Kit (ADK)** and **Gemini**.

---

## What this project does

Given a user request like:

> “Create a UI landing page for this cooking app.”

…and a local brand/style image (`guide.png`), the agent:

1. **Analyzes the style guide image**
   - Extracts a structured set of brand attributes:
     - Color palette
     - Typography
     - Logo / icon style
     - Brand voice
     - UI-specific design rules (radius/shadow/spacing hints)

2. **Produces design concepts**
   - Generates a UI concept description and a prompt intended for mockup rendering (labeled in the notebook as the “Nano Banana Prompt”).

3. **Generates images**
   - Produces a **UI mockup image** (PNG) in a fixed aspect ratio (16:9) using the image model.

4. **Critically evaluates the result**
   - Scores the mockup on:
     - visual aesthetic
     - contrast
     - repetition
     - alignment (grid/layout flow)
     - proximity (logical grouping)
   - Declares **passing** when the overall score meets/exceeds a threshold.

---

## Key features

- **Brand-guided UI generation** from an uploaded image (`guide.png`).
- **Tool-based agent orchestration** using ADK tool calling.
- **Automatic QA loop** via LLM evaluation:
  - a prompt-adjustment retry is supported (max 1 retry) in the agent instructions.
- **Structured outputs** (JSON schema) for:
  - brand analysis
  - concept generation
  - image evaluation

---

## Architecture & workflow

### Components

- **Agent (ADK)**: `Agent(...)` named `image_agent`
- **Runner**: `InMemoryRunner` to execute asynchronously
- **Gemini client**: `genai.Client(...)` initialized with:
  - `project_id`
  - `location="global"`
  - optional `GOOGLE_VERTEX_BASE_URL`

### Tool functions

The agent registers the following tools:

1. **`brand_analysis(brand_guidelines_image: str) -> dict`**
   - Input: path to a brand guidelines image (expects `guide.png` locally)
   - Output: JSON fields matching:
     - `colors`
     - `typography`
     - `icon_style`
     - `brand_voice`
     - `ui_elements`

2. **`generate_design_concepts(user_description, brand_guidelines_image, brand_guidelines) -> dict`**
   - Output: a set of concept objects:
     - `title`
     - `description`
     - `prompt`

3. **`generate_idea_image(prompt: str, brand_guidelines_image: str) -> str`**
   - Generates a PNG UI mockup using the image model.
   - Saves it to a local file named like: `{random}_idea.png`
   - Returns the generated image path.

4. **`evaluate_image(threshold: float, brand_guide: str, ui_image: str) -> dict`**
   - Compares the generated mockup vs the original brand image.
   - Uses a rubric (1–5) for multiple criteria and computes:
     - `overall`
     - `pass` (via score threshold)
     - `feedback` (prompt improvement guidance when failing)

### Execution flow (agent)

The `SYSTEM_PROMPT` instructs the agent to:
1. Run `brand_analysis` on `guide.png`.
2. Run `generate_design_concepts` to get two distinct concepts.
3. For each concept:
   - Generate an image (`generate_idea_image`).
   - Evaluate it (`evaluate_image` with threshold `4.8`).
   - If evaluation fails, adjust the prompt and retry **once**.
4. Stop once **two images pass**, then output their file paths.

---

## Models & APIs used

### ADK
- `google.adk.agents.Agent`
- `google.adk.runners.InMemoryRunner`

### Gemini
- Text model for brand extraction, concept generation, and evaluation:
  - `TEXT_MODEL_ID = "gemini-3-flash-preview"`
- Image model for UI mockup rendering:
  - `IMAGE_MODEL_ID = "gemini-3.1-flash-image-preview"`

### Python libraries
- `google-genai` (`from google import genai`, `from google.genai import types`)
- `pydantic` (schema enforcement for JSON outputs)
- `IPython.display` (rendering images and markdown)

---

## Setup

### 1) Authentication

The notebook imports:

- `from helper import authenticate`

and expects it to return:

- `credentials`
- `project_id`

You will need an accompanying `helper.py` (the notebook references it) that sets up credentials for the Gemini/Vertex API.

### 2) Optional Vertex base URL

The Gemini client is configured with:

- `base_url=os.getenv("GOOGLE_VERTEX_BASE_URL")`

If your environment requires a custom Vertex endpoint, set `GOOGLE_VERTEX_BASE_URL` accordingly.

### 3) Required local files

The notebook assumes a brand/style guide image at:

- `guide.png`

You should provide this file in the same directory where you run the notebook.

---

## How to run

1. Open `Image_Agent.ipynb`.
2. Ensure:
   - authentication helper (`helper.py`) exists and works
   - `guide.png` exists
3. Run the notebook cells in order.
4. The final section runs the agent asynchronously using `InMemoryRunner` and prints tool calls / responses.

The sample user prompt in the notebook is:

```text
Create a UI landing page for this cooking app.

The initial style guide image is in a file named guide.png
```

When complete, the agent should output **two passing image paths** (e.g., `1234_idea.png`).

---

## Expected outputs

- Printed tool activity (function call names) during execution.
- Generated image files saved locally:
  - `{random}_idea.png`
- Visual previews inside the notebook via `display(Image(...))`.
- Evaluation results per image attempt, including:
  - `overall` score
  - pass/fail
  - criterion scores
  - feedback text (when failing)

---

## Configuration & extension points

- **Model selection**
  - `TEXT_MODEL_ID` and `IMAGE_MODEL_ID` can be changed at the top of the notebook.

- **Evaluation threshold**
  - The agent uses `evaluate_image` with a target threshold of **`4.8`**.

- **Output formatting**
  - `generate_idea_image` currently forces:
    - `aspect_ratio="16:9"`
    - `output_mime_type="image/png"`

- **Retry behavior**
  - Agent instruction specifies **max 1 retry** when `evaluate_image` fails.

---

## Troubleshooting

- **Kernel / notebook startup delays**
  - The notebook notes it may take ~30 seconds before the kernel is fully ready.

- **Missing `guide.png`**
  - The code opens `guide.png` directly. Ensure the file exists at runtime.

- **Authentication failures**
  - If `authenticate()` fails, the ADK/Gemini client cannot be created.

- **Different run results**
  - The notebook warns that model outputs are probabilistic; results may vary between runs.

---

## Resources

- Agent Development Kit (ADK): https://adk.dev/

