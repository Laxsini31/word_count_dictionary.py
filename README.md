s="python is easy and python is powerful"
words=s.split()
d={}
for w in words:
    d[w]=d.get(w,0)+1
print(d)
Output
{'python': 2, 'is': 2, 'easy': 1, 'and': 1, 'powerful': 1}
