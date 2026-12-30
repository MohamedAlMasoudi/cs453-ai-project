# CS453 Individual AI Project: Campus Delivery Agent

## Student and task
- **Name:** محمد احمد المسعودي
- **Student ID:** 09211116
- **GitHub:** [MohamedAlMasoudi](https://github.com/MohamedAlMasoudi)
- **Chosen project:** Campus Delivery Agent
- **Assigned variant:** variant 1 (computed by `make_variant` from the student ID)
  - Start: S
  - Goal: F
  - Removed road: B–E

## Project summary
A delivery agent moves on a small campus map modeled as an undirected graph of 8 locations (S, A, B, C, D, E, F, G). The agent must travel from S to F and perform the Deliver action. A state is `(location, delivered)`, every action costs 1, and the goal is reached when `delivered == True`.

The Phase 1 notebook contains:
- **Task 1:** PEAS and environment analysis.
- **Task 2:** state representation, legal actions, transitions, goal test, costs and service (Deliver) rules.
- **Task 4:** a simulator that checks legal moves, applies the Deliver action and rejects illegal actions.
- **Task 5:** BFS (uninformed search) with the assigned mission output.
- **Task 6:** A* (informed search) using the supplied heuristic table, with the assigned mission output.
- **Tasks 10-11:** sources and assistance disclosure, and the submission checklist.

## Files
- `project.ipynb`: Phase 1 notebook (agent, simulator, BFS and A*).
- `phase2_data.ipynb`: Phase 2 notebook (mission data preparation, fixed split and one training chart).
- `phase3_classifier.ipynb`: Phase 3 notebook (mission delay predictor).
- `README.md`: this file.

## Dependencies
Python 3 (Google Colab default). `project.ipynb` uses only the standard library: `copy`, `platform`, `collections`, `heapq`, `itertools`. `phase2_data.ipynb` also uses pandas and matplotlib, and `phase3_classifier.ipynb` also uses numpy and scikit-learn. These are already available in Colab. No extra installs, GPU, paid API or website are needed.

## How to run Phase 1
1. Open the notebook in Colab: [Open in Colab](https://colab.research.google.com/github/MohamedAlMasoudi/cs453-ai-project/blob/master/project.ipynb)
2. Check that `STUDENT_ID = "09211116"` (a string, leading zero preserved) in the Task 2 cell.
3. Select **Runtime > Restart session and run all**.
4. Expected output: variant 1, goal F, removed edge `('B', 'E')`; simulator tests reject illegal actions; BFS and A* both return a 3-move route S -> A -> C -> F followed by Deliver, and the final state is `('F', True)`.

## Phase 2: mission data preparation
- **Phase 1 submitted commit:** https://github.com/MohamedAlMasoudi/cs453-ai-project/commit/5110469
- **Inputs:** `route_moves`, `workload_count`, `service_effort`, `busy_period`. **Target:** `delayed`. **Identifier (not an input):** `mission_id`.
- **Run:** open `phase2_data.ipynb` in Colab and select **Runtime > Restart session and run all**. No upload is needed because the notebook uses its embedded copy of the CSV data.
- **Expected output:** prepared dimensions (100, 6), one missing value in each numeric input, a 70/15/15 split with no mission-ID overlap, and a training chart with 36 delayed and 34 not delayed missions.

## Phase 3: mission delay predictor
- **Data version:** C, generated from the student ID (360 training, 120 validation and 120 reserved test missions).
- **Models compared:** decision trees with depth 1 and 3, and KNN with K=1 and K=5, against a baseline that always predicts "no".
- **Run:** open `phase3_classifier.ipynb` in Colab and select **Runtime > Restart session and run all**. No upload is needed because the data are embedded.
- **Expected output:** baseline 70/120 (0.583); selected model Tree depth=3 with 94/120 validation missions correct (0.783); predictions for three new missions; one input-change experiment.
- The data are synthetic and the warning is advisory. Validation guided the model choice, so this is not a final test result. The test missions were not used.

## Progress
Dates and commit links are in the [commit history](https://github.com/MohamedAlMasoudi/cs453-ai-project/commits/master).

| Milestone | Evidence |
|---|---|
| Setup | Workbook added, variant 1 generated |
| Agent and simulator | Legal actions, Deliver rule and task goal |
| BFS baseline | Assigned mission: S -> A -> C -> F |
| A* search | Assigned mission: S -> A -> C -> F |
| Phase 2 data preparation | 100 prepared missions, fixed split, training chart |
| Phase 3 delay predictor | Four models compared, Tree depth=3 selected, three missions predicted |

## Search methods
- **BFS (uninformed):** uses only the graph structure and a FIFO queue, so it explores locations in order of their distance from S. Because every road costs 1, the first route it finds to F has the minimum number of moves. Result: 3 moves, 4 expanded nodes.
- **A\* (informed):** uses a priority queue ordered by f(n) = g(n) + h(n), where g is the cost so far and h is the supplied estimate of the distance to F. The table holds shortest distances in the original graph. Removing road B-E cannot make a route shorter, so h never overestimates (it is admissible) and A* stays optimal. Result: 3 moves, 3 expanded nodes.

## Sources and assistance
See Section 10 of `project.ipynb` and the last sections of `phase2_data.ipynb` and `phase3_classifier.ipynb` for the full disclosure of the course material and AI assistance used, and how the work was verified.
