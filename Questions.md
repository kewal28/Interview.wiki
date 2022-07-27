## Some Question.

* LeetCode Question No. 1 [Click Here](https://leetcode.com/problems/two-sum/).
* Solution: [Answer](https://github.com/kewal28/Interview/blob/main/Questions/TwoSum.java)

* LeetCode Question No. 9 [Click Here](https://leetcode.com/problems/palindrome-number/).
* Solution: [Answer](https://github.com/kewal28/Interview/blob/main/Questions/PalindromeNumber.java)

## Database

175. Combine Two Tables

```
SELECT 
firstName, lastName, city, state
FROM Person p
LEFT JOIN Address a on a.personId=p.personId;
```

176. Second Highest Salary
```
SELECT MAX(salary) as SecondHighestSalary FROM 
Employee WHERE salary < (SELECT MAX(salary) FROM Employee)
ORDER by salary DESC;
```

