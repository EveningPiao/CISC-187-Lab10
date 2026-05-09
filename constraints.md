1. The space complexity is O(n^2).Reason: The function uses nested loops to pair every element with every other element (except itself). This results in n x (n - 1)strings being stored which is the same as O(n^2).
2. The space complexity is O(n).Reason: The function initializes a newArray and pushes every element from the original array into it. Since the size of newArray is directly proportional to the size of the input array, it scales linearly.
3. 
```
void reverseInPlace(std::vector<int>& arr) {
    int left = 0;
    int right = arr.size() - 1;
    
    while (left < right) {
        // Swap elements without extra array storage
        int temp = arr[left];
        arr[left] = arr[right];
        arr[right] = temp;
        
        left++;
        right--;
    }
}
```
4.
| Version | Time Complexity | Space Complexity |
|---------|-----------------|------------------|
| Version #1 |    O(n)    |   O(n)   |
| Version #2 |    O(n)    |   O(1)   |
| Version #3 |    O(n)    |   O(n)   |