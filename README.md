# IT3040 - ITPM Assignment 1
## Option 1: Transliteration Accuracy Testing

This repository contains an automated testing suite designed to evaluate the accuracy of a Singlish-to-Sinhala translator. The objective is to identify 50 failure scenarios (Negative Test Cases) across 24 Singlish input types.

---

### Prerequisites
* **Python**: Version 3.11 or 3.12
* **Browser**: Google Chrome

---

### Installation Instructions
1. Clone this repository to your local machine.
2. Open your terminal in the project folder and run:
   ```bash
   pip install playwright openpyxl
   ```

   ```bash
   playwright install
   ```
---

### How to Run the Tests
To execute the 50 automated test cases and update the Excel report, run the following command:
```bash
python test_automation.py --excel "IT21306990.xlsx" --url "[https://www.pixelssuite.com/chat-translator](https://www.pixelssuite.com/chat-translator)" --wait-ms 5000 --type-delay-ms 80 --slow-mo-ms 200 --save-every 1 --keep-open
```
