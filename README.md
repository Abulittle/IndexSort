Index Sort relies on sorting a list of integers by finding the rank of each individual digits by finding their relative positions using percentages. 
It normalised the percentages by subtracting the smallest percentage from each percentage indexes of each elements. 
The smallest element is stored in the first position of the resultant list. 
A separate dictionary is maintained to keep track of duplicate elements. 
After finding all the percentage indexes, the indexes are repeatedly halved, when the corresponding next index that is to be assigned in the resultant list is reached by an element's index, it is stored in the assignment list according to the position of the element. 
After one full traversal, the elements are inserted into the resultant list one by one according to which they were present in the assignment list. 
The process repeats until all the elements have been assigned and if an element in the assignment list has duplicates, the corresponding amount of the element is assigned to the resultant list. 
