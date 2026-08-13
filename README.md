# Math-calculator
#It's just a simple math calculator, no complication, easy to use and understand.

print("Hello !!! This is a Basic Calculator Prgm")

opr = (input("Please enter your choice of operator(+,-,*,/):"))
num = list(map(int,input("Please enter your choice of numbers:").split()))

match opr:
    case "+":
        print(sum(num))
    case "-":
        print(num[0]-num[1])
    case "*":
        print(num[0] * num[1])
    case "/":
        print(num[0] / num[1])
    case _:
        print("False Input")

