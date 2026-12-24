<img width="831" height="652" alt="image" src="https://github.com/user-attachments/assets/03fd842f-1db4-48a0-9e50-283fecd7d5ff" />

class Solution:
    def convertToBase7(self, num: int) -> str:
        if num == 0:
            return '0'

        original_num = num
        num = abs(num)
        remainders = []
        
        while num > 0:
            remainder = num % 7
            remainders.append(str(remainder))
            num //= 7
        
        if original_num < 0:
            remainders.append('-')
        remainders.reverse()
        return ''.join(remainders)
