# DISH-S3E: Semantic Evaluation of Robotic Dishwasher Loading

A MuJoCo simulation in which a **UR5e** robot arm loads a dishwasher, plus a **semantic evaluator** that answers questions about the resulting scene. Is this glass stable? Is this plate in the right rack? Is there still space? From those answers it computes a task success score.

Final project for the **Artificial Intelligence project course (236502)**, Taub Faculty of Computer Science, Technion. By **Adam Assi** and **Firas Hilu**.

Sibling project: [SmartCharging-S3E](https://github.com/adamassi/SmartCharging-S3E), which applies the same approach to a battery sorting and charging station.

## Motivation

A robot that "finished" a task in simulation hasn't necessarily done it *well*. A plate can be inside the dishwasher but lying flat in the cup rack. A wine glass can be in the right rack but tipped over. This project turns those judgments into explicit, testable **predicates** computed from the physical simulation state: poses, contacts and normal forces. Task success is then scored from the predicates instead of being judged by eye.

## Architecture

```mermaid
flowchart TB
    SCENE["MuJoCo scene<br/>UR5e · dishwasher (door, racks) · dishes"] --> ENV["SimEnv<br/>poses, contacts, normal forces"]
    EXEC["MotionExecutor<br/>pick / place / joint moves"] --> ENV
    ENV --> EVAL["DishwasherSemanticEvaluator"]
    EVAL --> PRED["Predicates<br/>IsStable · IsFragile · CorrectSlot · HasSpace"]
    PRED --> STATE["get_state()<br/>truth vector + predicate names"]
    STATE --> SCORE["success_score(state, goal)"]
```

## Predicates

| Predicate | How it's computed |
| --- | --- |
| `IsStable(dish)` | Orientation check per object type (glasses and tall cups upright; plates checked differently depending on which rack they're in, using the normal force against the rack) |
| `IsFragile(dish)` | Object category (glasses, tall cups, plates) |
| `CorrectSlot(dish, slot)` | Whether the dish rests in the place expected for its type (`plate`, `cup` for cups and glasses, `skom` for cutlery), detected from contact forces with that rack |
| `HasSpace()` | Free capacity per rack (top, cup, utensil, bottom), combined into one answer |

### Success score
For each `CorrectSlot` goal: **100** if the dish is in the correct rack and stable, **70** if it's in the correct rack but unstable, **25** if it's in the wrong place because the correct rack is full, and **0** otherwise. The task score is the average over the goals.

## Repository structure

| Path | Contents |
| --- | --- |
| `DishwasherSemanticEvaluator.py` | The semantic evaluator: predicates, `get_state()`, `success_score()` |
| `tests/` | Scenario tests: each one builds a scene, moves objects, and checks predicate answers (`test_is_stable.py`, `test_is_fragile.py`, `test_is_correct_slot.py`, `test_has_space_down_rack.py`, `test_predicats.py`) |
| `motion_planner/` | Motion-planning helper |
| `sim_ur5/` | The simulation framework: MuJoCo environment, UR5e model, grasping and motion execution. **Based on the course-provided framework** and extended for this project (dishwasher model and racks, door and rack actuation, force and orientation queries, object placement helpers) |

## Running

Requirements: Python 3.10 or 3.11, `mujoco==3.2.2` ([MuJoCo documentation](https://mujoco.readthedocs.io/)), `numpy==1.26.4`, `gymnasium==0.29.1`.

```bash
git clone https://github.com/adamassi/DISH-S3E.git && cd DISH-S3E
python3.10 -m venv venv && source venv/bin/activate
pip install -r requirements.txt

# Each test opens the MuJoCo viewer and runs one scenario.
# On macOS the viewer requires `mjpython`; on Linux and Windows use `python`.
mjpython tests/test_is_stable.py
mjpython tests/test_predicats.py
```

### Example

```python
from sim_ur5.mujoco_env.sim_env import SimEnv
from DishwasherSemanticEvaluator import DishwasherSemanticEvaluator

env = SimEnv()
evaluator = DishwasherSemanticEvaluator(env)

state = evaluator.get_state()
goal = {"CorrectSlot(tall_cup_4, cup)": True, "CorrectSlot(spoon, skom)": True}
print(f"Score: {evaluator.success_score(state, goal):.1f}")
```

## Credits

- **Adam Assi** and **Firas Hilu**: evaluator, predicates, tests, and the dishwasher scene and framework extensions.
- The base `sim_ur5` framework (MuJoCo environment, UR5e model, motion execution) was provided by the course staff.
- Course: Artificial Intelligence project (236502), Taub Faculty of Computer Science, Technion.

## Contact

For academic inquiries or contributions:  
📧 adamassi@campus.technion.ac.il  
📧 firashilu@campus.technion.ac.il
