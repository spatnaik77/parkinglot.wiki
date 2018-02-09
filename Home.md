# Running the program
* ./parking_lot.sh    -   This will build the code, run the tests and now you can use the console for executing the various commands
* ./parking_lot.sh file_inputs.txt  - This will build the code, run the tests and execute the commands from the file and print the output

# Available Commands
create_parking_lot 6 : Initializes 6 parking slots with Ids from 1 to 6
park KA-01-HH-1234 White : Parks the car with the given registration number/color and returns the slot Id
leave 4 : Removes the car from parking and frees up the slot
status : Returns the cars currently parked with car details and respective slots
registration_numbers_for_cars_with_colour White : Returns all the parked cars of color white
slot_number_for_registration_number KA-01-HH-3141 : Slot number where this car is parked
