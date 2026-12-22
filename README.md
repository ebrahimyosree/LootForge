# LootForge

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![PySide6](https://img.shields.io/badge/PySide6-6.x-41CD52?logo=qt&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-3-003B57?logo=sqlite&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)

**A Python RPG inventory and crafting simulator exploring data structures and algorithms.**

> **Repository status:** This checkout does not currently include the GUI or several application packages referenced by the launcher. As a result, the app does not start from this checkout yet. The README describes only functionality supported by files that are present and calls out the missing components below.

## Overview

LootForge is a university Data Structures project. The checked-in code includes a Python application entry point, a recipe-crafting module, a directed graph implementation, and a SQLite database. The launcher is written to load a PySide6 GUI and a `GameManager`, but their packages are not included in this repository snapshot.

## Features present in this checkout

- **Recipe crafting:** register recipes, reject circular recipe dependencies, check ingredient quantities, craft batches, and queue crafting requests.
- **Recipe dependency analysis:** render ingredient trees, calculate raw-material totals, and derive a crafting order.
- **Directed weighted graph:** represent ingredient-to-product relationships and run breadth-first search, depth-first search, topological sorting, and cycle checks.
- **SQLite project data:** the included `lootforge-save.db` has tables for items, inventory, character state, equipment, recipes, quests, markets, villages, and world state. The database access code and schema are not included.
- **Application entry point:** `main.py` defines `--database`, `--2d`, `--screenshots`, and `--smoke` options. These paths rely on application modules that are absent from this checkout.

## Architecture and data flow

This diagram distinguishes imports visible in the checked-in code from missing packages. Dashed lines are references or intended connections; they are not all runnable in the current repository.

```mermaid
flowchart LR
    User([User]) --> Main["main.py"]
    Main -. "imports" .-> Manager["systems.game_manager<br/>(missing)"]
    Main -. "creates with GameManager" .-> GUI["gui.window.MainWindow<br/>(missing)"]
    GUI -. "receives game manager" .-> Manager
    Manager -.-> Systems["systems package<br/>(missing)"]
    Systems -.-> Structures["data_structures package<br/>(missing)"]
    Systems -.-> Access["data_access package<br/>(missing)"]
    Craft["crafting_system.py"] -. "imports data_structures.graph" .-> GraphPackage["data_structures.graph<br/>(missing)"]
    GraphPackage -. "similarly named file present at repository root" .-> Graph["graph.py"]
    Access -. "database file present; access layer absent" .-> DB[("lootforge-save.db")]
```

`main.py` imports `systems.game_manager` before starting. Separately, `crafting_system.py` imports `data_structures.graph`, while the available `graph.py` is at the repository root. Restore or align these packages before expecting the application to launch.

## Data structures in the checked-in code

Only `Graph` is implemented among the eight structures listed in the original project description. The other seven implementations and their game usage are not present in this checkout; their operation costs are therefore not reported as if they were implemented.

| Data structure | Implementation and use found here | Core operation complexity | Space |
| --- | --- | --- | --- |
| `HashTable` | Not found | N/A | N/A |
| `Graph` | `graph.py`; recipe dependencies in `crafting_system.py` (the import path does not match the current file location) | Add vertex: O(1) expected. Add/remove edge: O(out-degree(u) + in-degree(v)). BFS, DFS, topological sort, cycle check: O(V + E). | O(V + E) |
| `BinarySearchTree` | Not found | N/A | N/A |
| `Heap` / `PriorityQueue` | Not found | N/A | N/A |
| `Stack` | Not found | N/A | N/A |
| `Queue` | Not found; crafting requests use a Python list with a head index | N/A | N/A |
| `LinkedList` | Not found | N/A | N/A |
| `CustomArray` | Not found | N/A | N/A |

Graph costs assume its adjacency dictionaries and Python lists, as implemented. Edge updates scan the relevant adjacency lists; traversal costs are linear in vertices and edges.

## Project structure

```text
LootForge/
├── .gitignore                       # Python, editor, OS, and SQLite temporary-file exclusions
├── LootForge_Presentation_Notes.docx # Project presentation notes
├── LICENSE                           # MIT License
├── PLAN.md                          # Implementation planning notes
├── README.md                        # Project overview and setup
├── crafting_system.py               # Recipe, crafting, and dependency-analysis logic
├── graph.py                         # Directed weighted graph implementation
├── lootforge-save.db                # Included SQLite database
├── main.py                          # Application entry point and CLI options
├── requirements.txt                 # Runtime third-party dependencies
└── screenshots/                     # Screens from the app, crafting, and world
```

The `gui/`, `systems/`, `data_structures/`, and `data_access/` directories described by the application imports are not present.

## Getting started

These are the intended setup commands. **Launching is currently blocked** because `systems.game_manager` and `gui.window` are missing; restore the application packages before running the final command.

```bash
git clone https://github.com/ebrahimyosree/LootForge.git
cd LootForge
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python main.py
```

On Windows, activate the environment with `.venv\Scripts\activate` instead. The entry point also defines `python main.py --2d`, `python main.py --database path/to/save.db`, `python main.py --screenshots screenshots`, and `python main.py --smoke`; these also require the missing application packages.

## Screenshots and demo

Screenshots supplied with the project:

| Ashwild | Crafting |
| --- | --- |
| ![Ashwild world view](screenshots/12-ashwild.png) | ![Crafting recipe explorer](screenshots/05-crafting.png) |

| Market | Quests |
| --- | --- |
| ![Market trading screen](screenshots/04-market.png) | ![Quest journal](screenshots/06-quests.png) |

| Statistics | DSA performance |
| --- | --- |
| ![Character and inventory statistics](screenshots/07-statistics.png) | ![Search, sort, and knapsack performance screen](screenshots/08-dsa-performance.png) |

| Mimic Match | Goblin Shift |
| --- | --- |
| ![Mimic Match tavern game](screenshots/09-tavern-mimic.png) | ![Goblin Shift tavern game](screenshots/10-tavern-goblin.png) |

| Guild Guide | Item inspection |
| --- | --- |
| ![Guild Guide lesson screen](screenshots/11-guild-guide.png) | ![Iron Sword item inspection](screenshots/13-item-inspection.png) |

| Willowcross | Copperwick |
| --- | --- |
| ![Willowcross village](screenshots/village-willowcross.png) | ![Copperwick village](screenshots/village-copperwick.png) |

| Lanternrest | Moonwater Ford |
| --- | --- |
| ![Lanternrest village](screenshots/village-lanternrest.png) | ![Moonwater Ford encounter](screenshots/village-moonwater.png) |

| Village commission | Armored equipment model |
| --- | --- |
| ![Village commission details](screenshots/village-commission.png) | ![Armored character equipment preview](screenshots/equipment-armored-detail.png) |

## Team and academic context

LootForge is a university Data Structures and Algorithms group project.

| Contributor | GitHub |
| --- | --- |
| Teammate | [Abd_alkhaliq](https://github.com/bdalkhalqbshyr) |
| Teammate | [Hady_Helmy](https://github.com/HadyHelmy) |
| Teammate | [Basant_MK](https://github.com/BasantMK) |
| Teammate | [basmala_adel](https://github.com/basmalaadel1346) |
| Teammate | [Hana-Tarek](https://github.com/Hana-Tarek) |
| Teammate | [lmaryamtarekl](https://github.com/lmaryamtarekl) |

Add the course, institution, term, and remaining contributor profiles when those details are ready to publish.

## License

LootForge is licensed under the MIT License. See [`LICENSE`](LICENSE) for the full text.
