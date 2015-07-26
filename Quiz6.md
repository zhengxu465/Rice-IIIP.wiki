#Quiz 6b

###Question 7

`n = 1000`

`results = []`

`count = n-2`

`numbers = []`
`for i in range(count):`
    `numbers.append(2+i)`
`print numbers    `
`while len(numbers)>0:`
    `results.append(numbers[0])`
    `for num2 in numbers:`
        `if num2%results[-1]==0:`
            `numbers.remove(num2)`
   

`print len(results)        `
`print numbers`