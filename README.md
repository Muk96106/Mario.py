students = ["Harmione", "Harry", "Ron"]

print (students [0])
print (students [1])
print (students [2])

student = ["Harmione", "Harry", "Ron"]
for students in students :
    print (students)

Students = {"Harmione": "Gryffindor", "Harry": "Gryffindor" , "Ron": "Gryffindor"}
for students in students:
    print (students)

students = {
    "Harmione": "Gryffindor" ,
    "Harry": "Gryffindor" ,
    "Ron": "Gryffindor",
    "Draco": "Slytherin"
    }

for students in students:
    print (student)

students = [
    {"name": "Harmione", "House": "Gryffindor", "patrons": "otter"},
    {"name": "Harry", "House": "Gryffindor", "patrons": "stag"},
    {"name": "Ron", "House": "Gryffindor", "patrons": "jack russel terrier"},
    {"name": "Draco", "House": "Slytherin", "patrons": "None"}
]

for student in students:
    print (student["name"], student["House"],student["patrons"], sep =",")

print ("#")
print ("#")
print ("#")

for _ in range (3):
    print ("#")

def main():
    print_column(3)


def print_column(height):
    for _ in range (height):
        print ("#")


main()

def main():
    print_column(3)

def print_column(height):
    print("#\n" * height, end="")

main()

def main ():
    print_row(4)


def print_row(width):
    print ("?" * width)


main()

def main():
    print_square(3)


def print_square(size):

    # For each row in square
    for i in range(size):

        # For each brick in row
        for j in range(size):

            # print brick
            print("#", end = "")

        print()

def main():
    print_square(3)


def print_square(size):
    for i in range (size):
        print("#" * size)


main()
