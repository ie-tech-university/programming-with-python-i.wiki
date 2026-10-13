# Programming with Python I

Welcome to the **Master in Computer Science & Business Technology** Python I course at IE University.

This Wiki serves as your primary textbook and concepts guide. Here you will find the theoretical foundations for every session, code examples, and architecture blueprints for our labs.

## Professor
**Gustavo Martin Vela**  
AI Engineer at IBERDROLA  
[gustavom@faculty.ie.edu](mailto:gustavom@faculty.ie.edu)

## Learning Objectives
* Build small, functional Python programs from scratch.
* Understand how code solves problems using best practices.
* Productivize simple python code in an automatic way.
* Collaborate effectively with AI tools and human peers.

## Getting Started
1. Ensure you have **Python 3.12+**, **VS Code**, and **Git** installed.
2. Install **uv** for project management: `curl -LsSf https://astral.sh/uv/install.sh | sh`
3. Clone the main repository to access the exercises:
   `git clone https://github.com/ie-tech-university/programming-with-python-i.git`

## Course Architecture
```mermaid
graph TD
    B1[Block I: Foundations] --> B2[Block II: Data & Automation]
    B2 --> B3[Block III: Object-Oriented Python]
    B3 --> B4[Block IV: Web, Data & AI Engineering]
    
    style B1 fill:#f9f9f9,stroke:#333,stroke-width:2px
    style B2 fill:#f9f9f9,stroke:#333,stroke-width:2px
    style B3 fill:#f9f9f9,stroke:#333,stroke-width:2px
    style B4 fill:#f9f9f9,stroke:#333,stroke-width:2px
```

## Course Roadmap

### Block I: Professional Foundations
*   **[01. Professional Foundations](https://github.com/ie-tech-university/programming-with-python-i/blob/main/session-01-intro-and-software/session_1_concepts_guide.md)**
    *   *Setup: uv, Git, and writing clean functions with type hints.*
*   **[02. Control Flow & Error Handling](https://github.com/ie-tech-university/programming-with-python-i/blob/main/session-02-data-types-control-flows-error-handling/session_2_concepts_guide.md)**
    *   *Logic: Nested conditionals, loops, and defensive programming with try/except.*
*   **[03. Advanced Data Structures](https://github.com/ie-tech-university/programming-with-python-i/blob/main/session-03-advanced-data-structures/session_3_concepts_guide.md)**
    *   *Organization: Mastering lists, dictionaries, tuples, and sets.*
*   **[04. Python Idioms & Patterns](https://github.com/ie-tech-university/programming-with-python-i/blob/main/session-04-python-idioms-and-patterns/session_4_concepts_guide.md)**
    *   *Efficiency: List comprehensions, zip, enumerate, and lambda functions.*

### Block II: Data & Automation
*   **[05. File I/O & Structured Data](https://github.com/ie-tech-university/programming-with-python-i/blob/main/session-05-file-io-and-structured-data/session_5_concepts_guide.md)**
    *   *Persistence: Working with JSON, CSV, and designing file-based databases.*
*   **[06. String Handling & Data Cleaning](https://github.com/ie-tech-university/programming-with-python-i/blob/main/session-06-advanced-string-and-data-cleaning/session_6_concepts_guide.md)**
    *   *Processing: Regex, text normalization, and sanitizing messy data.*
*   **[07. CLI Tools & Automation](https://github.com/ie-tech-university/programming-with-python-i/blob/main/session-07-command-line-tools-and-automation/session_7_concepts_guide.md)**
    *   *Automation: Building terminal tools with argparse and scheduling tasks.*

### Block III: Object-Oriented Python
*   **[08. OOP Foundations](https://github.com/ie-tech-university/programming-with-python-i/blob/main/session-08-oop-foundations/session_8_concepts_guide.md)**
    *   *Modeling: Transitioning from procedural code to Classes and Objects.*
*   **[09. Advanced OOP Techniques](https://github.com/ie-tech-university/programming-with-python-i/blob/main/session-09-advanced_oop-techniques/session_9_concepts_guide.md)**
    *   *Architecture: Inheritance, polymorphism, class methods, and static methods.*
*   **[10. Lab: Personal Budget Manager](https://github.com/ie-tech-university/programming-with-python-i/blob/main/session-10-interactive-budget-manager/session_10_concepts_guide.md)**
    *   *Integration: Building a full-scale OOP CLI application.*

### Block IV: Web, Data & AI Engineering
*   **[11. Foundations Review](https://github.com/ie-tech-university/programming-with-python-i/blob/main/session-11-stop-and-review/session_11_concepts_guide.md)**
    *   *Consolidation: A comprehensive recap of all core Python concepts.*
*   **[12. Working with APIs & JSON](https://github.com/ie-tech-university/programming-with-python-i/blob/main/session-12-apis-and-json-data/session_12_concepts_guide.md)**
    *   *Connectivity: Consuming REST APIs and handling authentication.*
*   **[13. Modules & Packaging](https://github.com/ie-tech-university/programming-with-python-i/blob/main/session-13-organizing-code-with-modules/session_13_concepts_guide.md)**
    *   *Engineering: Structuring large projects and creating reusable modules.*
*   **[14. Leveraging Popular Libraries](https://github.com/ie-tech-university/programming-with-python-i/tree/main/session-14-popular-python-libraries)**
    *   *Ecosystem: Exploring Requests, BeautifulSoup, and specialized tools.*
*   **[15. Web Development with Flask](https://github.com/ie-tech-university/programming-with-python-i/blob/main/session-15-web-development-with-flask/session_15_concepts_guide.md)**
    *   *Web I: Building server-side rendered applications and forms.*
*   **[16. High-Performance APIs with FastAPI](https://github.com/ie-tech-university/programming-with-python-i/blob/main/session-16-apis-with-fastapi/session_16_concepts_guide.md)**
    *   *Web II: Modern, asynchronous API design with automatic documentation.*
*   **[17. Data Analysis: Pandas & DuckDB](https://github.com/ie-tech-university/programming-with-python-i/tree/main/session-17-data-analysis)**
    *   *Data: High-speed analysis and SQL querying inside Python.*
*   **[18. Dashboards with Streamlit](https://github.com/ie-tech-university/programming-with-python-i/blob/main/session-18-interactive-dashboards/session_18_concepts_guide.md)**
    *   *UI: Building interactive data apps and visualizations.*
*   **[19. Advanced Lab: Data Explorer](https://github.com/ie-tech-university/programming-with-python-i/blob/main/session-19-data-explorer-and-visualizer/session_19_concepts_guide.md)**
    *   *Capstone: Integrating APIs, DuckDB, and Streamlit into one product.*
