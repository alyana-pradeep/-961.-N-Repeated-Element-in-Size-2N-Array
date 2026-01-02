# -961.-N-Repeated-Element-in-Size-2N-Array
#LEETCODE 961 problem solution
def repeated(nums):
  freq={}
  for num in nums:
      freq[num]=freq.get(num,0)+1
  key=0
  val=-1
  for k,v in freq.items():
      if v>val:
         val=v
         key=k
  return key
