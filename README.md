# 🍔 Burger Heaven: AI Virtual Waiter Chatbot Dashboard

An interactive, full-stack simulated AI Waiter dashboard designed for a restaurant ecosystem (**Burger Heaven**). This project leverages Google's cutting-edge **Gemini 2.5 Flash** model via the official native `google-genai` SDK and utilizes **Panel** to build a responsive, low-code user interface directly inside a Jupyter/Google Colab environment.

Beyond standard LLM prompting, this repository showcases real-world application engineering paradigms: **native multi-turn state management**, **dynamic UI rendering adjustments**, and **resilient exception/warning handling** during asynchronous event-driven triggers.

---

## 🚀 Live Demo & Workspace

You can launch, inspect, and run the live interactive notebook dashboard directly inside your browser via Google Colab:

👉 **[Launch Google Colab Notebook](https://colab.research.google.com/drive/1jNkxX0h1utxa3xV9Z9cVSXOJz3KY6kBg?usp=sharing)**

*(Note: To interact with the live model, you will need to configure your own Gemini API key inside the environment variables of your execution runtime).*

---

## 🛠️ Core Tech Stack & Architecture

- **LLM Engine:** Google Gemini 2.5 Flash (`gemini-2.5-flash`)
- **SDK:** Official Native `google-genai` Python Client Suite
- **User Interface Framework:** Panel (`panel`) & Bokeh Engine Backend
- **Development Runtime:** Google Colab / Jupyter Notebooks

### System Pipeline & Flow
1. **System Prompt Injection:** Restricts model boundaries to specialized agent behavior (waitstaff duties, item validation, upselling, mandatory sequential ordering steps).
2. **Persistent Session Threading:** Initiates an isolated, multi-turn dialogue state loop (`client.chats.create`) where message context retention happens entirely server-side natively.
3. **Event-Driven UI Updates:** Binds input fields and triggers transactional updates directly into a custom-configured, scroll-locked viewport to completely circumvent multi-line layout overlapping.

---

## ✨ Features & Conversational Rules

The AI agent, **Alex**, is explicitly configured using strict algorithmic state instructions:
- **Sequential Validation:** Automatically asks, clarifies, and registers item sizes/options prior to finalizing item additions.
- **Dynamic Financial Tracking:** Computes and outputs structural running subtotals, itemized pricing lists, and final invoicing breakdowns (inclusive of a 10% VAT/tax application).
- **Proactive Conversational Prompts:** Naturally handles contextual cross-selling (signature sides, drinks) and finalizes hand-off specifications (Takeout vs. Dine-In).
- **Graceful Conversational Control:** Immune to prompt injections, maintains professional and warm waitstaff demeanor, and structures responses with clean markdown formatting and emoji anchors.

---

## 📐 Engineering Journey: Debugging & UI Optimization

Building production-ready interfaces on top of analytical notebooks frequently yields rendering friction. This project explicitly documents and resolves three core full-stack layout bugs:

### 1. Architectural Adaptability: Deprecated Keyword Crash
- **The Problem:** Legacy iterations of Panel layout panes parsed standard web dictionaries using the explicit `style={...}` keyword parameter. Newer versions completely removed this endpoint, resulting in a strict execution termination (`TypeError: Markdown.__init__() got an unexpected keyword argument 'style'`).
- **The Solution:** Patched the element construction blocks to interface directly with the newly established `styles={...}` plural abstraction, stabilizing cross-compatibility layers.

### 2. Viewport Isolation: Resolving "Squished Text" Overlaps
- **The Problem:** Relying on implicit dynamic layout binding (`pn.bind`) inside Colab cell outputs can result in visual overflow bugs. As the multi-turn conversational list expanded sequentially, items fought for static vertical space, resulting in overlapping text blocks.
- **The Solution:** Abandoned full-page layout re-binding. Designed a dedicated, static canvas column instance (`pn.Column`) injected with native parameters: `scroll=True` and `sizing_mode='stretch_width'`. Messages are appended into this isolated container dynamically, forcing proper browser-level scrollbar mechanics.

### 3. Notebook Sanitization: Suppressing Bokeh Re-indexing Noise
- **The Problem:** Because Panel sits directly on top of the **Bokeh** visualization backend, updating specific UI widgets triggers redundant indexing logs, polluting the notebook terminal with intrusive `BokehUserWarning: reference already known...` lines.
- **The Solution:** Integrated Python’s native operational runtime hooks to filter out internal reference noise cleanly without obscuring valid application-level errors:
  
```python
  import warnings
  warnings.filterwarnings("ignore", message="reference already known")
