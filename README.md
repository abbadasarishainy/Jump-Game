# Jump-Game
Jump Game
class Solution:
    def jump(self, n):
        j = 0
        cur = 0
        far = 0
        for i in range(len(n) - 1):
            if i + n[i] > far:
                far = i + n[i]
            if i == cur:
                j += 1
                cur = far
        return j