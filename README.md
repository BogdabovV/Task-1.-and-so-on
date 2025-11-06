#.1
n = int(input("Введите натуральное число n: "))
for i in range(1, n+1):
    print(i, end=' ')
# 1.2
a = int(input("Введите число a: "))
b = int(input("Введите число b: "))
def range(a, b):
print(a, end=' ')
    if a == b:
        return
    if a < b:
       range(a + 1, b)
    else:
        range(a - 1, b)
range(a, b)
# 1.3
