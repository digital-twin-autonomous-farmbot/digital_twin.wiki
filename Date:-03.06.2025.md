



# Work Report: Plant Identification Automation

## Overview

The goal of this project is to automate the identification of plant species from images using the Plant.id API. The workflow includes batch processing of images, API integration, and structured result storage. The following summarizes the work completed to date.

---

## Tasks Completed

### 1. **API Integration**
- Integrated the [Plant.id API](https://documenter.getpostman.com/view/24599534/2s93z5A4v2) for plant species identification.
- Implemented correct API endpoint usage (`https://api.plant.id/v2/identify`).
- Ensured payload structure matches API requirements, including image encoding and plant details selection.

### 2. **Code Refactoring and Error Handling**
- Refactored the `PlantIdentifier` class for clarity and maintainability.
- Improved error handling for API requests and image file access.
- Added informative print statements for debugging and progress tracking.

### 3. **Batch Processing Script**
- Developed a script (`batch_identify_plants.py`) to process multiple images in sequence.
- Automated the identification for image pairs named `left_plant_$i.jpg` and `right_plant_$i.jpg`.
- Allowed flexible batch ranges via a configurable index list.

### 4. **Result Storage**
- Results for all processed images are written to a single file (all_plants_results.txt).
- Each entry in the result file is clearly separated and labeled with the corresponding image name.
- Error messages (e.g., missing files) are logged in the results for traceability.

### 5. **API Key Security**
- Moved the API key to a separate api_key.txt file.
- Updated scripts to load the API key from this file.
- Provided instructions to add api_key.txt to .gitignore to prevent accidental commits of sensitive information.

### 6. **Testing and Validation**
- Ran the batch script on a set of images.
- Verified that results are correctly formatted and saved.
- Confirmed that missing images are reported with clear error messages.

---

## Example Output

- The results file contains identification summaries for each image, including:
  - Top 3 species matches with confidence scores.
  - Scientific and common names.
  - Family, genus, and a short description.
- Errors for missing images are clearly indicated.

---

## Next Steps

- Add support for additional image formats if needed.
- Improve result formatting or export to CSV/Excel for easier analysis.
- Optionally, add a summary of most common species identified.

---

**Summary:**  
The system is now capable of batch-identifying plant species from images, storing results in a structured file, and handling errors gracefully, with sensitive information kept out of version control.