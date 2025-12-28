# FedEx DCA Command Center

This repository contains a basic working prototype developed for the FedEx SMART Hackathon.

The objective of this solution is to demonstrate an AI-enabled approach for prioritising overdue customer accounts managed through external Debt Collection Agencies (DCAs).

## Problem Overview
FedEx manages a large number of overdue accounts through multiple DCAs. The current process is manual and fragmented, resulting in delayed recoveries, limited visibility, and weak governance.

## Solution Summary
This prototype demonstrates a simplified recovery prioritisation pipeline that:
- Ingests overdue case data
- Applies rule-based AI logic to score and prioritise cases
- Classifies cases into High, Medium, and Low priority levels
- Outputs prioritised cases for operational decision-making

## Files in this Repository
- `recovery_scoring.ipynb`  
  Google Colab notebook containing the recovery scoring logic and pipeline

- `overdue_cases.csv`  
  Dummy dataset representing overdue customer cases

- `prioritised_cases.csv`  
  Output file containing priority scores and priority levels

## AI / Model Logic
The recovery priority score is calculated based on:
- Amount overdue
- Number of days overdue
- Past recovery success history

The score is then mapped to a priority level (High / Medium / Low) to support decision-making and case allocation.

## Notes
This prototype is intended to demonstrate concept feasibility and system logic. The design is scalable and can be extended to handle large volumes, real-time data ingestion, and advanced machine learning models in an enterprise environment.
