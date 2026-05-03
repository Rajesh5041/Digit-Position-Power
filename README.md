n = input()
sum_val = 0
pos = 1
for d in reversed(n):
    sum_val += int(d) ** pos
    pos += 1
print(sum_val)