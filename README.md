students = []

while True:
    choice = input("Choose an option: ")

    if choice == "1":
        student = {}

        student["Student ID"] = input("Student ID: ")
        student["First Name"] = input("First Name: ")
        student["Last Name"] = input("Last Name: ")
        student["Age"] = input("Age: ")
        student["Grade"] = input("Grade: ")
        student["Email"] = input("Email: ")
        student["GPA"] = input("GPA: ")

        students.append(student)
        print("Student added successfully!")

    elif choice == "2":
        if len(students) == 0:
            print("No students found.")
        else:
            for student in students:
                print("\nStudent Information:")
                for key, value in student.items():
                    print(key + ": " + value)

    elif choice == "3":
        student_id = input("Enter Student ID: ")
        found = False

        for student in students:
            if student["Student ID"] == student_id:
                print("\nStudent Information:")
                for key, value in student.items():
                    print(key + ": " + value)
                found = True
                break

        if not found:
            print("Student not found.")

    elif choice == "4":
        student_id = input("Enter Student ID to edit: ")
        found = False

        for student in students:
            if student["Student ID"] == student_id:
                print("Enter the new information:")

                student["First Name"] = input("First Name: ")
                student["Last Name"] = input("Last Name: ")
                student["Age"] = input("Age: ")
                student["Grade"] = input("Grade: ")
                student["Email"] = input("Email: ")
                student["GPA"] = input("GPA: ")

                print("Student information updated!")
                found = True
                break

        if not found:
            print("Student not found.")

    elif choice == "5":
        print("Goodbye!")
        break

    else:
        print("Invalid choice. Try again.")
