## Large Data Objects

When stress testing memory we want to move lot's of memory around, a lot and everywhere. To do so we need large objects that can fill up the memory without being to much of a burden to the CPU. Because the more you are of a burden to eat it the more you create a weak link out of it. 
Which means in case it's not stable it could cause errors or crash and that would leave you there not knowing what exactly crashed. 

My solution for moving  a lot of data around is creating a large data object. 

Successfully allocated memory on the off-heap
<img width="1384" height="421" alt="image" src="https://github.com/user-attachments/assets/9acf5a9c-e7e0-4456-9dc8-6d2cdcc214bc" />


Currently having memory leaks...
<img width="1320" height="79" alt="image" src="https://github.com/user-attachments/assets/d6f2a06f-aecc-486c-b107-75f2a501d477" />

Fixed memory leaks, and stress test is actually working, no good fail safes yet but we have something


<img width="1919" height="335" alt="image" src="https://github.com/user-attachments/assets/01180cf4-80e8-46a6-8dc8-00edc2ec7b0e" />


still having memory leaks i think, all instances should be closed, but i am doing the correct error handling in my code,
maybe I'm not closing the fibers correctly

<img width="1919" height="617" alt="image" src="https://github.com/user-attachments/assets/2a42d410-a246-4961-bff6-0819aa31236c" />
