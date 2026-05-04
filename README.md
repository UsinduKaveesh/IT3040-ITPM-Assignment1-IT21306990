# IT3040-ITPM-Assignment1-IT21306990
Automated transliteration accuracy testing for Singlish-to-Sinhala chat translation using Playwright. Part of SLIIT Year 3 ITPM (IT3040) Assignment 1.

IT3040 - Information Technology Project ManagementAssignment 1: Transliteration Accuracy Testing (Option 1)This repository contains the automated testing suite designed to evaluate the accuracy of a live Singlish-to-Sinhala chat translator. The primary objective is to identify and document 50 specific scenarios where the application fails to correctly convert informal chat-style Singlish into Sinhala.  Project ScopeObjective: Evaluate the correctness of the Chat Sinhala transliteration function using 50 negative test cases.  Coverage: Includes at least two test cases for each of the 24 specified Singlish input types (e.g., Slang, Time Formats, Digital Terms, and Emojis).  Automation: All test cases are automated using the Playwright framework.  Analysis: Results are recorded and analyzed in a structured Excel format with rationales provided for each failure.

Playwright Transliteration Testing
Prerequisites
Python 3.11 or 3.12

Google Chrome installed

Installation
Clone the repository.

Run pip install playwright openpyxl

Run playwright install

Execution
Run the following command to execute the test cases:
python test_automation.py --excel "IT21306990.xlsx" --url "[https://www.pixelssuite.com/chat-translator](https://www.pixelssuite.com/chat-translator)" --wait-ms 5000 --type-delay-ms 80 --slow-mo-ms 200 --save-every 1 --keep-open
