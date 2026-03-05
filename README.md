# Removing-duplicates-from-sorted-array
nums=list(map(int,input().split()))
j=1
for i in range(1,len(nums)):
    if(nums[i]!=nums[i-1]):
       nums[j]=nums[i]
       j+=1
return j
