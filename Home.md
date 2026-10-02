### Welcome to the LeetCode Data Validation Wiki

This Wiki serves as the central documentation for the exception handling and data validation rules applied throughout the `Leetcode_Problems_Java` repository. 

While LeetCode platforms typically guarantee that constraints will be met during testing, this project enforces those constraints at the code level to simulate robust, production-ready software engineering. If an input violates a problem's constraints (e.g., integer overflows, invalid string formats, or unsorted inputs), the program safely aborts and throws a specific exception.

### Exception Directory

To keep the exception messages cohesive and standard across all solutions, they are categorized by their exception type. Click on the pages below to see the specific LeetCode IDs and the exact messages programmed for each trigger:

* **[AE Messages]** - Arithmetic Exceptions (e.g., integer overflows from integer operations).
* **[IAE Messages]** - Illegal Argument Exceptions (e.g., input arrays that fail to meet required lengths or sorting conditions).
* **[ISE Messages]** - Illegal State Exceptions (e.g., states that violate the logical constraints of the algorithm).
* **[NFE Messages]** - Number Format Exceptions (e.g., parsing errors).

*Note: The exact phrasing for each error is documented in these pages to ensure grammatical consistency across the entire codebase.*