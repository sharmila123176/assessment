 assessment

### second question

n = int(input())

arr = list(map(int, input().split()))

k = int(input())

window = sum(arr[:k])

best = window

for i in range(k, n):

    window += arr[i] - arr[i-k]

    best = max(best, window)

print(best)







### third question

def longest_valid_segment(s):

    left = 0

    seen = set()

    lar = 0

    for right, ch in enumerate(s):
        while ch in seen:
            seen.remove(s[left])
            left += 1
        seen.add(ch)
        lar = max(lar, right - left + 1)

    return lar


if __name__ == "__main__":

    s = input().strip()
    
    print(longest_valid_segment(s))








### first question


import sys

def merge():
    
    data = sys.stdin.read().split()
    if not data: 
        return
    
    
    n = int(data[0])

    intervals = [[int(data[i]), int(data[i+1])] 

    for i in range(1, 2*n, 2)]
    

    intervals.sort()
    

    res = [intervals[0]]

    for start, end in intervals[1:]:

        if start <= res[-1][1]:

            res[-1][1] = max(res[-1][1], end)
        else:
            res.append([start, end])
            
    
    for start, end in res:
    
        print(f"{start} {end}")

if __name__ == '__main__':

    merge()



