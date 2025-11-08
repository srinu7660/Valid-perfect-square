# Valid-perfect-square
class Solution:     def isPerfectSquare(self,num):         if num&lt;2:return True         l,r=2,num//2         while l&lt;=r:             m=(l+r)//2             s=m*m             if s==num:return True             if s&lt;num:l=m+1             else:r=m-1         return False
