# 🧬 Lab Results Dashboard (Summer Project)

## 📋 Overview
This project is a command-line dashboard for viewing and analyzing laboratory results, designed with clinical insight and built using Python. It processes mock lab data from CSV files and flags abnormal results based on reference ranges.

---

## 🎯 Purpose
As someone with a background in medical laboratory science and a growing skillset in Python and data analysis, this project bridges both worlds. It simulates the early stages of an electronic lab result interface- a valuable tool in healthcare informatics.

---

## 📁 Dataset Structure

The app uses a structured CSV file with the following fields:

| Field          | Description                          |
|----------------|--------------------------------------|
| `PatientID`    | Unique identifier for each patient   |
| `Name`         | Patient's full name                  |
| `Date`         | Date of lab result                   |
| `Test`         | Name of the test performed           |
| `Result`       | Numerical test result                |
| `Unit`         | Unit of measurement                  |
| `ReferenceLow` | Lower bound of normal range          |
| `ReferenceHigh`| Upper bound of normal range          |

**Example row:**
1001,Jane Doe,2025-05-01,Glucose,95,mg/dL,70,99


---

## 🛠️ Features (In Progress)
- [x] Load CSV data using `pandas`
- [x] View all lab results by patient ID
- [ ] Automatically flag results as `LOW`, `NORMAL`, or `HIGH`
- [ ] Plot test trends over time with `matplotlib` or `plotly`
- [ ] Add CLI input to filter by patient or test type
- [ ] Export flagged results to a new CSV

---

## 🧠 Tech Stack
- Python 3.10+
- pandas
- matplotlib (optional for charts)

---

## 💡 Possible Future Directions
- Add Streamlit interface for simple web-based interaction
- Explore HL7/FHIR lab result formatting
- Integrate patient summary exports (PDF or Excel)
- Allow CSV uploads from a GUI


