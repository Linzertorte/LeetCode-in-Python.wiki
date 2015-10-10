以Subsets为例
[https://leetcode.com/problems/subsets/](https://leetcode.com/problems/subsets/)
dfs([1,2,3]) 应该return  [ [1]+ p | all p in dfs([2,3])] + [p| all p in dfs([2,3])

<pre><code>
class Solution(object):
    def subsets(self, nums):
        nums = sorted(nums)
        n = len(nums)
        def dfs(i):
            if i==n: return [[]]
            return [x+p for x in [[nums[i]],[]] for p in dfs(i+1)]
        return dfs(0)
</code></pre>

[https://leetcode.com/problems/subsets-ii/](https://leetcode.com/problems/subsets-ii/)
有重复元素. 将nums排序,比如[1,1,1,2,2] 转化成 [(1,3),(2,2)] (x,cnt)的形式,
那么x的出现次数是0,1..,cnt
<pre><code>
class Solution(object):
    def subsetsWithDup(self, nums):
        n = len(nums)
        nums = sorted(nums)
        x = [0]+filter(lambda i:nums[i]!=nums[i-1], range(1,n))+[n]
        n = len(x)-1
        def subsets(i):
            if i==n: return [[]]
            cnt = x[i+1]-x[i]
            num = nums[x[i]]
            return [[num]*t+p for t in xrange(0,cnt+1) for p in subsets(i+1)]
        return subsets(0)
</code></pre>

[https://leetcode.com/problems/permutations/](https://leetcode.com/problems/permutations/)
Permutations
perm([1,2,3]) =  [ [1] + p for p in perm([2,3])] + [ [2] + p for p in perm([1,3]] + [ [3]+p for p in perm([1,2])

<pre><code>
class Solution(object):
    def permute(self, nums):
        def dfs(nums):
            if len(nums)==1:
                return [nums]
            v,n = set(), len(nums)
            x = [[nums[0]]+p for p in dfs(nums[1:])]
            v.add(nums[0])
            for i in xrange(1,n):
                if nums[i] in v: continue
                x += [ [nums[i]]+p for p in dfs(nums[1:i]+[nums[0]]+nums[i+1:])]
                v.add(nums[i])
            return x
        return dfs(nums)
</code></pre>