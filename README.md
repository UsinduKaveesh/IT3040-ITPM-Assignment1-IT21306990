# IT3040-ITPM-Assignment1-IT21306990
Automated transliteration accuracy testing for Singlish-to-Sinhala chat translation using Playwright. Part of SLIIT Year 3 ITPM (IT3040) Assignment 1.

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
