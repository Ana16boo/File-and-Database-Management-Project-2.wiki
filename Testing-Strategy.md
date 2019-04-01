Our testing strategy involved utilizing python’s exception handlers (try and except) to handle
various cases such as invalid user input and value errors, as well as SQL injections.

Most of the bugs that we encountered were related to the wrong user input. For all of them we went
through the following test cases and added user input checks.

Test cases that we went through:

**main():**

Number of bugs found and fixed: 2 (wrong number input, non-appropriate input).
* Input all function numbers (1 - 4) and check that they go to the specific function without fail by printing any statements in the question function.
* Input other numbers (not 1-4) and see if program still doesn’t crash but says that input is not a valid choice and prompts the user to try again

**question1():**

Number of bugs found and fixed: 4 (start year greater than end year, crime type doesn’t exist, wrong input for start and end year, empty input).
* test if start year less than or equal than end year
* test if crime type exists
* test other incorrect input for end and start year (ex. “f”)
* test other incorrect input for a crime type (ex. “Random”)
* try empty input
* try to input an existing crime type (ex. “Homicide”)

**question2():**

Number of bugs found and fixed: 4 (number of locations is 0, lower than 0, not a number input, empty input).
* test if number of locations is higher than 0
* test if inputted number is not higher than a number of locations
* test incorrect input
* try empty input

**question3():**

Number of bugs found and fixed: 4 (invalid start / end years, invalid crime types, negative number
of neighborhoods, 0 number of neighborhoods).
* testing various start & end years such as invalid years that were not included in the database, non-integer inputs
* testing various crimes such as invalid crimes that were not included in the database
* testing various number of neighborhoods such as invalid inputs such as negatives or 0, along with various positive inputs
* testing whether it was more efficient to separate user input into different functions or put them altogether in 1 function, the former worked

**question4():**

Number of bugs found and fixed: 4 (Invalid entries, start year is greater than end year, negative and
0 input for number of neighborhoods).
* testing various start & end years such as invalid years that were not included in the database, non-integer inputs
* testing various number of neighborhoods such as invalid inputs such as negatives or 0, along with various positive inputs.