# to-find-the-2nd-largest-number-from-the-list-of-the-numbers-entered-through-keyboard

a = []

n = int(input("Enter number of elements: "))

for i in range(1, n + 1):
    b = int(input("Enter element: "))
    a.append(b)

a.sort()  # Sort the list in ascending order

print("Second largest element is:", a[-2])  # a[-2] is the second largest

output :
Enter number of elements: 5
Enter element: 10
Enter element: 4
Enter element: 25
Enter element: 7
Enter element: 15
Second largest element is: 15

