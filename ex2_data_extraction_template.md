# Exercise 2: Data Extraction Template
### Objective: Extract structured data from unstructured input.

## Choose an unstructured text (e.g., "John Doe, age 29, lives in Paris and works as a software engineer.").

### Text 1.
John Doe, age 29, lives in Paris and works as a software engineer.

### Text 2.
Chukwudi  Okechukwu, age 32, lives in Ohio and works as a blckchain engineer.

## Create a template prompt:
### "Extract the following fields from the text: Name, Age, Location, Occupation. Return the output in JSON format."

### Mode-Output1
  {
    "Name": "John Doe",
    "Age": 29,
    "Location": "Paris",
    "Occupation": "Software engineer"
  }

### Model-Output2
  {
    "Name": "Chukwudi Okechukwu",
    "Age": 32,
    "Location": "Ohio",
    "Occupation": "Blockchain engineer"
  }


## Validate the output and ensure consistency across multiple inputs.
Output are consistent accross all inputs
