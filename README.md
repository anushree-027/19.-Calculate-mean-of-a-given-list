# 19.-Calculate-mean-of-a-given-list
L = [2, 58, 95, 999, 65, 32, 15, 1, 7, 45]

s = 0

for x in L:
    s = s + x

mean = s / len(L)

print("Mean of the list is:", mean)
