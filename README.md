# Knowledge Representation System (Assignment 4)

**Student Name:** [Fredrick Kisenge]
**Reg Number:** [671056]

## Project Overview
This project implements a **Knowledge-Based System (KBS)** to model university course requirements. It uses forward-chaining inference to determine all prerequisites for a specific degree path.

## Logic & Originality
Unlike standard examples, I implemented **Prerequisite Logic**:

* **Fact Structure:** `(Course A, requires, Course B)`
* **Rules Implemented:**
    1.  **Inverse Rule:** If `A requires B`, then `B is_prerequisite_for A`.
    2.  **Chaining Rule:** If `A requires B` and `B requires C`, the system infers that `A requires C`.

## How to Run
1.  Open `knowledge_representation.ipynb` in Jupyter Notebook.
2.  Run the cells sequentially.
3.  Observe the output to see that **Artificial Intelligence** requires **Intro to CS**, even though they are separated by two other courses.