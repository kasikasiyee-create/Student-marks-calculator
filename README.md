
# Student Marks Calculator

# Accept marks from the user
maths = float(input("Enter Mathematics marks: "))
python = float(input("Enter Python marks: "))
chemistry = float(input("Enter Chemistry marks: "))

# Calculate total marks
total = maths + python + chemistry

# Calculate average marks
average = total / 3

# Assign grade based on average
if average >= 80:
    grade = "A"
elif average >= 60:
    grade = "B"
else:
    grade = "C"

# Display the results
print("\n----- Student Marks Report -----")
print("Total Marks:", total)
print("Average Marks:", round(average, 2))
print("Grade:", grade)
