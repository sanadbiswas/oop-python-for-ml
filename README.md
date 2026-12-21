# Object-Oriented Programming in Python for Machine Learning

A lecture series on object-oriented programming (OOP) in Python, written for data scientists and machine learning engineers. The series starts from first principles (classes, objects and `self`) and builds up to the patterns used in production ML code: custom scikit-learn components, validated configuration with pydantic, and testing with pytest.

Each notebook is written in a lecture style. Every code cell is preceded by a short **"What we are doing here"** note, and the code carries inline comments. Practice exercises appear at the end of each chapter.

## Chapters

| # | Notebook | Topics |
|---|----------|--------|
| 1 | [Foundations](notebooks/01_OOP_Notebook_01_Foundations.ipynb) | Classes, objects, `self`, `__init__`, attributes, methods and state |
| 2 | [Methods and Class-Level Concepts](notebooks/02_OOP_Notebook_02_Methods_and_Class_Level_Concepts.ipynb) | Instance vs. class attributes; instance, class and static methods |
| 3 | [Inheritance, Overriding and Polymorphism](notebooks/03_OOP_Notebook_03_Inheritance_Overriding_and_Polymorphism.ipynb) | Inheritance, method overriding, `super()`, polymorphism |
| 4 | [Encapsulation, Properties and Special Methods](notebooks/04_OOP_Notebook_04_Encapsulation_Properties_and_Special_Methods.ipynb) | Encapsulation, `@property`, special ("dunder") methods such as `__eq__`, `__len__`, `__getitem__`, `__call__`, `__lt__` |
| 5 | [Composition and Clean Design](notebooks/05_OOP_Notebook_05_Composition_and_Clean_Design.ipynb) | Composition over inheritance, clean OOP design principles |
| 6 | [OOP for Real ML Engineering](notebooks/06_OOP_Notebook_06_OOP_for_Real_ML_Engineering.ipynb) | Structuring ML projects with classes, abstract base classes (ABCs) |
| 7 | [Custom scikit-learn Transformers and Estimators](notebooks/07_OOP_Notebook_07_Custom_scikit-learn_Transformers_and_Estimators.ipynb) | `BaseEstimator`, `TransformerMixin`, `fit`/`transform`/`predict`, pipelines |
| 8 | [pydantic Configs and pytest Testing](notebooks/08_OOP_Notebook_08_pydantic_Configs_and_pytest_Testing.ipynb) | Self-validating configs with pydantic, unit testing with pytest |

## Companion book

All eight chapters are also available as a single PDF with a table of contents: [book/OOP_in_Python_for_ML_Book.pdf](book/OOP_in_Python_for_ML_Book.pdf).

## Getting started

```bash
git clone https://github.com/sanadbiswas/oop-python-for-ml.git
cd oop-python-for-ml
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebooks/
```

Chapters 1 to 5 need only the Python standard library. Chapters 6 to 8 use NumPy, pandas, scikit-learn, pydantic, pytest and (briefly) PyTorch.

## Suggested order

Read the chapters in order. Each one builds on the ideas of the previous chapters, and the exercises assume the earlier material.
