# Test SD Card Using F3XSwift on macOS and Its Result May Be Incorrect

## Problem
* Buyed 2 Toshiba SD cards(SD-K08G)
* Run [F3XSwift](https://github.com/vrunkel/F3XSwift) to test
* Write tests are OK and read test fails for both 2 cards at the same position(last 20%)
* Run H2testw on Windows 10 to test and 2 SD cards pass

## Root Cause
F3XSwift may have problem.

## Solution
* Run H2testw on Windows to test SD cards.

## References
* [Test SD Card using H2testw](test-sd-card-using-h2testw.md)
