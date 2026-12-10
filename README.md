# presentation-testing-evaluating-ai-applications

# A22: Testing and Evaluating AI Applications

## Authors and contributions
- **Sean Dudley Mashava** (Student ID: `73484`, GitHub: vistula-team-project-73484 ) — Foundations of traditional vs. AI testing, golden dataset design, structured output contracts, repository setup, video creation .
- **Tafadzwa Melisa Njela** (Student ID: `73176`, GitHub: `vistula-team-project-73176`) — Quality metrics, regression checks, latency/cost analysis, decoupled architecture design, and evaluation pipeline walkthrough and presentation design.

## Links
- GitHub repository: https://github.com/vistula-team-project-73484/presentation-testing-evaluating-ai-applications
- YouTube recording: [https://www.youtube.com/watch?v=YOUR_VIDEO_ID](https://youtu.be/0cVliFjqYeQ)
- PowerPoint: [presentation_A22_73484_73176.pptx](presentation_A22_73484_73176.pptx)
- PDF (optional): [presentation_A22_73484_73176.pdf](presentation_A22_73484_73176.pdf)

## Learning objectives
After watching this presentation, a viewer will be able to:
1. Distinguish deterministic software testing (verifying application logic with mocked model providers) from probabilistic model evaluation (measuring model behavior against quality thresholds).
2. Design a balanced golden evaluation dataset (ordinary, edge/ambiguous, and adversarial/out-of-scope cases) while preventing data leakage from prompt iteration.
3. Validate structured outputs separately from semantic correctness and classify AI failures across schema, logic, grounding, and runtime boundaries.
4. Select task-appropriate quality metrics alongside latency percentiles (`p95`/`p99`) and token cost, and run controlled single-variable regression checks.
5. Structure an evaluable AI service that separates request handling, prompt/evaluation logic, model provider adapters, and persistent run tracking.

### Core Architectural Choices Covered
- **Decoupled Model Provider Adapter:** Isolates business and evaluation logic behind a single provider interface so deterministic mocks can run in CI while local or hosted runtimes execute offline batch evaluations.
- **Two-Stage Output Verification:** Separates structural schema validation (ensuring parseable, contract-compliant output) from semantic/ground-truth scoring.
- **Traceable Evaluation Persistence:** Links golden test cases, evaluation run configurations (prompt version, model, decoding parameters), and per-case results with explicit failure categories (`SCHEMA_ERROR`, `WRONG_LABEL`, `HALLUCINATION`, `RUNTIME_ERROR`).
- **Explicit Error Boundaries:** Separates client input errors (`4xx`), broken model output contracts (`502`), and model runtime timeouts/unavailability (`503`/`504`).

## References
- IBM — *What is software testing?* (Testing levels, manual vs. automated testing): https://www.ibm.com/topics/software-testing
- Pydantic Evals — *Core Concepts (`Dataset`, `Case`, `Evaluator`, `Experiment`)*: https://pydantic.dev/docs/ai/evals/getting-started/core-concepts/
- DeepEval — *Introduction to LLM Evaluation & Metrics*: https://deepeval.com/docs/introduction
- Python Standard Library — *`unittest.mock` — mock object library*: https://docs.python.org/3/library/unittest.mock.html
- Scikit-Learn — *Classification Metrics (`Accuracy`, `Precision`, `Recall`, `F1`)*: https://scikit-learn.org/stable/modules/model_evaluation.html#classification-metrics
- Ollama — *REST API Documentation (`generate`, `format`, `temperature`)*: https://github.com/ollama/ollama/blob/main/docs/api.md
