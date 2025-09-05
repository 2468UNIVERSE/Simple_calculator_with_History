Defines a file to store history of all past calculations (History_file.txt), which is used to log and retrieve user operations.

Implements a function to display calculation history by reading the file and printing each entry in reverse order (most recent first). If empty, it notifies the user.

Implements a function to clear history, which deletes all contents of the history file, effectively resetting the record.

Defines a function to save each calculation by writing the input expression and the result to the history file after successful computation.

Implements the core calculation logic that parses user input into two numbers and an operator, performs the requested operation, and prints the result.

Performs basic arithmetic operations including addition, subtraction (with a bug), multiplication, and division, with a check to prevent division by zero.

Prints integer results without decimal places if the result is a whole number, for cleaner output formatting.

Handles incorrect input formats by prompting the user to re-enter the expression in the correct format using recursion (though not ideal).

Provides a main loop that continuously prompts the user for input until they type exit, allowing for repeated calculations or command inputs.

Supports three special commands — history to show past calculations, clear to delete history, and exit to terminate the program.
