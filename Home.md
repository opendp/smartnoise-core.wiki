# Validator API

Check if analysis is properly formatted.  
`validate_analysis: Analysis -> Result<None, Error>`  

Return privacy usage for each dataset.  
`compute_privacy: Analysis, Release -> Result<Expenditures, Error>`  

Combine relevant protobufs to make a user-friendly json report.  
`generate_report: Analysis, Release -> Result<Report, Error>`  

Create an augmented analysis with additional nodes, based on constraints provided for parent nodes.  
`infer_constraints: Analysis, Release, Constraints -> Result<Analysis, Error>`   

Compute sensitivity for all calculable nodes, under the privacy definition.  
`compute_sensitivity: Analysis, Release -> Result<Sensitivities, Error>`  
TODO: This may be called many times, and may not be efficient  
TODO: This cannot handle mechanisms with data-dependent sensitivities, may need auxiliary metadata  


Map from an accuracy to the privacy unit of the analysis.  
`from_accuracy: Analysis, Release, Accuracy -> Result<NodeExpenditure, Error>`  

Map from the privacy unit of the analysis to accuracies.  
`to_accuracy: Analysis, Release -> Result<Accuracies, Error>`  


## Types:
Result is an enum  
Error is `["Error 1", "Error 2", ...]`  
Report is a json string in the PSI release schema format   

Expenditures is `{[dataset_id]: NodeExpenditure, ...}`  
NodeExpenditure is `{"epsilon": float}` || `{"rho": float}`  

Constraints is `{[node_id]: NodeConstraint, ...}`  
NodeConstraint is `{"minimum": numeric, "maximum": numeric, "num_records": int}` || `{"uniques": [...]}`  

Sensitivities is `{[node_id]: NodeSensitivity, ...}`  
NodeSensitivity is `float`  

Accuracies is `{[node_id]: NodeAccuracy, ...}`  
NodeAccuracy is `float`  