## Large Data Objects

When stress testing memory we want to move lot's of memory around, a lot and everywhere. To do so we need large objects that can fill up the memory without being to much of a burden to the CPU. Because the more you are of a burden to eat it the more you create a weak link out of it. 
Which means in case it's not stable it could cause errors or crash and that would leave you there not knowing what exactly crashed. 

My solution for moving  a lot of data around is creating a large data object. 