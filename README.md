

# Student Mark Calculator

print("=== Student Mark Calculator ===")
total_marks = 0
subject_count = 0

# Loop to accept marks for multiple subjects
while True:
    mark_input = input(f"Enter marks for subject {subject_count + 1} (or type 'done' to calculate): ")
   
    if mark_input.lower() == 'done':
        break
       
    try:
        mark = float(mark_input)
        if 0 <= mark <= 100:
            total_marks += mark
            subject_count += 1
        else:
            print("Please enter a valid mark between 0 and 100.")
    except ValueError:
        print("Invalid input! Please enter a number or 'done'.")

# Calculate and display results if at least one subject was entered
if subject_count > 0:
    average_mark = total_marks / subject_count
   
    # Grade assignment logic
    if average_mark >= 90:
        grade = "A"
    elif average_mark >= 80:
        grade = "B"
    elif average_mark >= 70:
        grade = "C"
    elif average_mark >= 50:
        grade = "D"
    else:
        grade = "F (Fail)"
       
    print("\n--- Final Report ---")
    print(f"Total Subjects: {subject_count}")
    print(f"Total Marks: {total_marks}")
    print(f"Average Mark: {average_mark:.2f}")
    print(f"Final Grade: {grade}")
else:
    print("No marks were entered.")

 
