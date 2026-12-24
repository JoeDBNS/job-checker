# job-checker
Python tool to iterate through pre-defined sites and find job postings.

&nbsp;

## Setup
    pip install beautifulsoup4
    pip install openpyxl
    pip install playwright
    playwright install

&nbsp;

## Planned Development
    * Sites to Scan:
        - Delta Dental of Michigan - https://rhsc.wd5.myworkdayjobs.com/Delta_Dental_of_Michigan
        - Seraph Secure - https://www.seraphsecure.com/careers (can't build until they have a posting to show HTML structure/content)
        - Stryker - https://careers.stryker.com/jobs?filter%5Bstate%5D%5B0%5D=Michigan&filter%5Bcategory%5D%5B0%5D=Engineering&filter%5Bcategory%5D%5B1%5D=Information%20Systems&filter%5Bcategory%5D%5B2%5D=Project%2FProgram%20Management&page_number=1
        - Adna Technologies - https://www.teamadna.com/about-us/careers/
        - Liquid Web changed to https://www.liquidweb.com/careers/

    * Build error handling for when there are no job openings.