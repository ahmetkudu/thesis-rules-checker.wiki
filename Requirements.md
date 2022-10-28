# GLOSSARY
* **User:** The user can be the thesis author or the authorities, that is, anyone who wants to check if the thesis adheres to the rules.
* **Thesis:** The file that will be checked against the rules.
* **Rules:** The rules that the theses should follow. See [[Thesis Rules]]
* **Report:** The output file lists the rule violations in the thesis.

***

# 1. FUNCTIONAL REQUIREMENTS

## 1.1. User Requirements

* 1.1.1. The user shall provide the path to the thesis.

## 1.2. System Requirements

* 1.2.1. The system shall identify the rule violations and their locations in the thesis.
* 1.2.2. The system shall output a report listing identified rule violations and their locations in the thesis.

# 2. NON-FUNCTIONAL REQUIREMENTS

## 2.1. Performance

* 2.1.1. The system shall take no longer than 10 seconds to create the report.

## 2.2. Clarity

* 2.2.1. The items listed in the report shall describe the number of the violated rule and its description.
* 2.2.2. The items listed in the report shall describe the page where the violation occurred.
* 2.2.3. The items listed in the report shall describe the position on the page where the violation occurred.