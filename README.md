Nexora Care — Task 4: Data Cleaning & Standardisation

Author: Daniel Ofure Akpomon-Daniels

Programme: Amdari Data Science Work Experience | Week 3

Project overview

Nexora Care is exploring machine learning to support the prioritisation of telemedicine requests into four clinical urgency categories: Low, Moderate, High and Critical. This stage builds on data integration (Task 2) and data profiling (Task 3) by improving the consistency and reliability of the dataset before exploratory analysis and model development.

The aim is to make informed cleaning decisions while preserving meaningful patient information, particularly missing clinical measurements and genuine extreme observations.
Objectives
- Review the data quality issues identified during Task 3.
- Validate request identifiers and investigate duplicates.
- Standardise categorical labels and correct data types.
- Assess missing information and select appropriate treatment strategies.
- Investigate invalid measurements and statistical outliers.
- Validate target labels and export a separate cleaned dataset with an audit trail.
Tools and technologies
Python, Pandas, NumPy, Jupyter Notebook and IPython.
Dataset and key findings
The notebook reproduces the one-to-one inner join of patient_intake and triage_assessments using request_id.
Quality measure	Before cleaning	After cleaning
Records	14,809	14,809
Columns	30	30
Duplicate requests	0	0
Exact duplicate rows	0	0
Missing target labels	0	0
Urgency categories	4	4


All integrated records were retained. Structured categorical labels were already consistent; the standardisation checks required no spelling or case corrections. No invalid measurements were identified by the implemented validation rules. This does not establish clinical validity.
Cleaning methodology
Area	Decision and rationale
Duplicates	Remove exact duplicates only; investigate conflicting request IDs. Repeated patient IDs are retained because patients can submit multiple requests.
Categories	Validate and standardise recognised labels using explicit mappings. Flag unexpected values rather than guessing their meaning.
Data types	Convert date of birth and timestamps to datetime, escalation flags to Boolean, and relevant text and identifiers to string types.
Missing data	Retain missing measurements, symptoms and clinical history. Unknown information is not equivalent to absence or a normal measurement.
Vital signs	Check for non-positive pressures or rates, oxygen saturation outside the percentage range, and reversed or equal blood pressure readings. Confirm units against the data dictionary.
Outliers	Use the IQR rule to flag unusual observations without clipping or deleting potentially genuine clinical extremes.
Target	Validate clinical_urgency against Low, Moderate, High and Critical.
Versioning	Save a separate cleaned CSV and export cleaning decisions, missingness and schema reports.


Missing information
Missing values were deliberately preserved for later model-specific preprocessing. For example, systolic and diastolic blood pressure each had 989 missing values, oxygen saturation had 937 and respiratory rate had 926. Imputation and missingness indicators should be evaluated within training folds rather than fitted to the entire dataset.
Statistical outliers
Feature	IQR flags retained
Symptom duration	1,410
Body temperature	625
Oxygen saturation	619
Systolic blood pressure	330
Respiratory rate	267
Heart rate	261
Diastolic blood pressure	171


These counts refer to feature-level flags, not distinct patients. An IQR flag is not evidence of an invalid clinical measurement.
Data leakage prevention
The cleaned dataset retains assessment fields for auditing. The following must not be used as predictors at initial patient submission:
- assessment_id, assessor_id, assessment_notes, escalation_required, assessment_timestamp, triage_protocol
- request_id and patient_id (identifiers; patient ID may be used for grouped splitting)
- clinical_urgency (the prediction target)
All remaining candidate features should be checked for availability at the prediction point.
Repository structure
Nexora-Care-Triage-Prioritization/
├── README.md
├── 02_Data_Ingestion_and_Integration.ipynb
├── 03_Data_Profiling_and_Quality_Assessment.ipynb
├── 04_Data_Cleaning_and_Standardization.ipynb
├── data/
│   ├── raw/                         # Private inputs
│   └── processed/
│       └── nexora_cleaned_dataset.csv # Private generated output
└── reports/
    ├── nexora_cleaning_decisions.csv
    ├── nexora_cleaning_missingness.csv
    └── nexora_cleaned_schema.csv
How to run
1. Install dependencies: python -m pip install pandas numpy notebook.
2. Place the authorised patient_intake.csv and triage_assessments.csv files in data/raw/ or the notebook directory. The notebook also recognises filenames ending in (1).csv.
3. Run jupyter notebook from the repository root and open 04_Data_Cleaning_and_Standardization.ipynb.
4. Select Run All. Review the validation checks and generated reports. If checks fail on new data, investigate before exporting.
Generated outputs
File	Purpose
data/processed/nexora_cleaned_dataset.csv	Cleaned patient-level dataset
reports/nexora_cleaning_decisions.csv	Cleaning actions, affected counts and reasons
reports/nexora_cleaning_missingness.csv	Before/after missing-value assessment
reports/nexora_cleaned_schema.csv	Intended pandas data types, which CSV does not preserve


Personal reflection
This task helped me understand that data cleaning is more than removing unusual values or filling missing information. I learned to consider what each variable actually represents before deciding how to treat it. In a healthcare setting, an extreme vital sign may be meaningful, and replacing missing information with assumptions could reduce the reliability of the analysis. By retaining all 14,809 integrated records and documenting the cleaning decisions, I established a foundation for further analysis without unnecessarily losing patient information.
Next steps
Conduct exploratory data analysis and statistical hypothesis testing, then develop reusable feature engineering and preprocessing pipelines. Evaluate missing-value treatments, patient-grouped data splitting and class imbalance handling before comparing classification models.
Privacy and clinical safety
Keep raw and cleaned patient-level datasets private, clear sensitive notebook outputs and review reports before publication. Add data/ and .ipynb_checkpoints/ to .gitignore before committing. This project is experimental decision support, not a clinically validated triage system or a replacement for qualified healthcare professionals.
