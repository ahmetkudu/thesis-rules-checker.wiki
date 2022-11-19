# GLOSSARY
* **User:** The user can be the thesis author or the authorities, that is, anyone who wants to check if the thesis adheres to the rules.
* **Rules:** The rules that the theses should follow. See [[Thesis Rules]]
* **Thesis:** The file that will be checked against the rules.
* **Checked Thesis:** The annotated output file that highlights the rule violations.

***

# 1. FUNCTIONAL REQUIREMENTS

## 1.1. User Requirements

* 1.1.1. The user shall provide the path to the thesis.

## 1.2. System Requirements

### 1.2.1. Checker

* 1.2.1.1. The system shall identify the rule violations and their locations in the thesis.
* 1.2.1.2. The system shall output a checked thesis file highlighting rule violations with the violated rules as annotations and their locations as outline elements.

### 1.2.2. User Interface

* 1.2.2.1. The system shall process the thesis.
* 1.2.2.2. The system shall make the checked thesis available for download.
* 1.2.2.3. The system shall display a progress bar showing the progress of processing the thesis.

# 2. NON-FUNCTIONAL REQUIREMENTS

## 2.1. Performance

* 2.1.1. The system shall take no longer than 10 seconds to create the report.

## 2.2. Clarity

* 2.2.1. The items listed in the report shall describe the number of the violated rule and its description.
* 2.2.2. The items listed in the report shall describe the page where the violation occurred.
* 2.2.3. The items listed in the report shall describe the position on the page where the violation occurred.

## 2.3. Availability

* 2.3.1. The system shall be accessed from a web interface.
* 2.3.2. The system shall be compatible with Google Chrome and Firefox.
* 2.3.3. The system shall be usable on both desktop and mobile.

## 2.4. Privacy

* 2.4.1. The system shall not keep the files on the server longer than it needs to process and serve them for download.