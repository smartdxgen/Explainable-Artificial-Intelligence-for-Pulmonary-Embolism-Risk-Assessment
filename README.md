# Explainable-Artificial-Intelligence-for-Pulmonary-Embolism-Risk-Assessment
Explainable Machine Learning for Pulmonary Embolism Risk Assessment and Anatomical Classification
# Overview
Pulmonary thromboembolism (PTE) is an acute and potentially fatal condition requiring rapid and accurate evaluation in emergency department (ED) settings. Conventional risk-assessment tools such as the Wells and Revised Geneva scores frequently lack specificity, producing a high burden of false-positive cases that drive excessive CT pulmonary angiography (CTPA) utilization. CTPA is costly, time-consuming, and contributes to ED overcrowding, radiation exposure, and delays in definitive diagnosis.
This repository contains the full implementation of explainable machine learning (ML) models developed to improve early PTE prediction and anatomical clot localization (central vs. peripheral) using only routine ED clinical data prior to CTPA. The project highlights the role of Explainable Artificial Intelligence (XAI) in clinical decision support and aims to reduce unnecessary imaging while maintaining diagnostic fidelity.

# Background
PTE screening remains challenging due to non-specific clinical features (e.g., dyspnea, chest pain).
Wells/Geneva scoring systems have low specificity, flagging large numbers of low-risk patients.
In this study, 75.2% of patients screened using Wells/Geneva were false positives, though only 24.8% were confirmed via CTPA.
We developed ML models to improve risk stratification and predict clot location using demographic, clinical, vital sign, and physical examination features routinely available at the ED triage stage.

# Dataset
Population: 472 ED patients (2022–2024) across three EDs affiliated with Mashhad University of Medical Sciences.
Inclusion: Patients suspected of PTE by Wells/Geneva who underwent CTPA and had complete clinical/vital/paraclinical data.
Gold Standard: Final CTPA report by radiology faculty.

# Features:
Demographics
Vital signs (PR, RR, SBP, SpO₂, Temp)
Clinical symptoms (dyspnea, chest pain, syncope, etc.)
Risk factors (recent immobilization, surgery, DVT history, malignancy)
Physical examination findings
Derived composite variables (Overall_DVT, Overall_Recently_Bedridden, Overall_Lung_Auscultation)

# Clinical Implications
ML-based risk assessment can significantly improve early PTE triage.
Integration into Clinical Decision Support Systems (CDSS) may reduce unnecessary CTPAs, accelerate decision-making, and improve ED efficiency.
XAI ensures transparency and interpretability, which is critical for clinician trust.

# Keywords
Pulmonary Embolism (PE); Explainable Artificial Intelligence (XAI); Machine Learning (ML); Clinical Decision Support System (CDSS); CT Pulmonary Angiography (CTPA); Emergency Department (ED); Risk Stratification; Anatomical Classification; Extra Trees Classifier; SHAP Analysis.

<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/22262020-10b5-46ba-96ee-0a219b03f36a" />

