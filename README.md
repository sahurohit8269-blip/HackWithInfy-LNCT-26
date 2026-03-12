# HackWithInfy-LNCT-26

// 1 Reverse an Array -

#include <iostream>
using namespace std;
void reverseArray(int arr[], int n){
int start = 0;
int end = n - 1;
    while(start < end){
        swap(arr[start], arr[end]);
        start++;
        end--;
    }
}
int main(){
    int arr[] = {1,2,3,4,5};
    int n = 5;

    reverseArray(arr,n);

    for(int i=0;i<n;i++){
        cout<<arr[i]<<" ";
    }
}

// 2. Find the Maximum & Minimum Element -

#include <iostream>
using namespace std;
int main(){
    int arr[] = {5,2,9,1,7};
    int n = 5;

    int max = arr[0];
    int min = arr[0];

    for(int i=1;i<n;i++){

        if(arr[i] > max)
            max = arr[i];

        if(arr[i] < min)
            min = arr[i];
    }

    cout<<"Maximum: "<<max<<endl;
    cout<<"Minimum: "<<min<<endl;
}

// 3. Find the Sum of Elements -

#include <iostream>
using namespace std;
int main(){
    int arr[] = {1,2,3,4,5};
    int n = 5;

    int sum = 0;

    for(int i=0;i<n;i++){
        sum += arr[i];
    }

    cout<<"Sum = "<<sum;
}

// 4. Find the Second Largest Element -

#include <iostream>
#include <climits>
using namespace std;
int main(){
    int arr[] = {10,20,5,8};
    int n = 4;

    int largest = INT_MIN;
    int secondLargest = INT_MIN;

    for(int i=0;i<n;i++){

        if(arr[i] > largest){
            secondLargest = largest;
            largest = arr[i];
        }

        else if(arr[i] > secondLargest && arr[i] != largest){
            secondLargest = arr[i];
        }
    }

    cout<<"Second Largest = "<<secondLargest;
}

// 5. Count Frequency of Elements - 
#include <iostream>
#include <unordered_map>
using namespace std;
int main(){
    int arr[] = {1,2,2,3,3,3};
    int n = 6;

    unordered_map<int,int> freq;

    for(int i=0;i<n;i++){
        freq[arr[i]]++;
    }

    for(auto it : freq){
        cout<<it.first<<" -> "<<it.second<<endl;
    }
}

// 6. Check if Array is Sorted -

#include <iostream>
using namespace std;
int main(){
    int arr[] = {1,2,3,4,5};
    int n = 5;

    bool sorted = true;

    for(int i=0;i<n-1;i++){
        if(arr[i] > arr[i+1]){
            sorted = false;
            break;
        }
    }

    if(sorted)
        cout<<"Array is Sorted";
    else
        cout<<"Array is NOT Sorted";
}

// 7. Rotate Array by k Positions: Rotate the array to the right by k positions -

#include <iostream>
#include <algorithm>
using namespace std;
void rotateArray(int arr[], int n, int k)
{
k = k % n;
    reverse(arr, arr + n);   //reverse the entire array [7,6,5,4,3,2,1]

    reverse(arr, arr + k);   //reverse first k  [5,6,7,4,3,2,1]

    reverse(arr + k, arr + n);  //Reverse remaining elements [5,6,7,1,2,3,4]
}
int main()
{
int arr[] = {1,2,3,4,5,6,7};
int n = 7;
int k = 3;
    rotateArray(arr, n, k);

    for(int i=0;i<n;i++)
        cout<<arr[i]<<" ";
}

// 8. Find Pair with Given Sum: Find a pair of elements that adds up to a target sum -

#include <iostream>
#include <vector>
#include <unordered_map>
using namespace std;
vector<int> twoSum(vector<int>& nums, int target)
{
unordered_map<int,int> mp;
    for(int i = 0; i < nums.size(); i++)
    {   
        int first = arr[i]
        int second = target - first;

        if(mp.find(second) != mp.end())
        {
            return {i, mp[second]};
        }

        mp[first] = i;
    }

    return {};
}
int main()
{
vector<int> nums = {2,7,11,15};
int target = 9;
    vector<int> result = twoSum(nums, target);

    cout << result[0] << " " << result[1];
}

// 9 Remove Duplicates from Array: Remove duplicates from the array while maintaining order -

#include <iostream>
using namespace std;
int removeDuplicates(int arr[], int n)
{
int j = 0;
    for(int i = 1; i < n; i++)
    {
        if(arr[i] != arr[j])
        {
            j++;
            arr[j] = arr[i];
        }
    }

    return j + 1;
}
int main()
{
int arr[] = {1,1,2,2,3,3};
int n = 6;
    int newSize = removeDuplicates(arr,n);

    for(int i=0;i<newSize;i++)
        cout<<arr[i]<<" ";
}



// 10. Merge Two Sorted Arrays -

#include <iostream>
#include <vector>
using namespace std;
vector<int> mergeArrays(vector<int>& arr1, vector<int>& arr2)
{
int i = 0, j = 0;
vector<int> result;
    while(i < arr1.size() && j < arr2.size())
    {
        if(arr1[i] < arr2[j])
        {
            result.push_back(arr1[i]);
            i++;
        }
        else
        {
            result.push_back(arr2[j]);
            j++;
        }
    }

    while(i < arr1.size())
    {
        result.push_back(arr1[i]);
        i++;
    }

    while(j < arr2.size())
    {
        result.push_back(arr2[j]);
        j++;
    }

    return result; 
}
int main()
{
vector<int> arr1 = {1,3,5};
vector<int> arr2 = {2,4,6};
    vector<int> res = mergeArrays(arr1, arr2);

    for(int x : res)
        cout << x << " ";
}

// 11. Remove given Element from Array

#include <iostream>
using namespace std;

int removeElement(int arr[], int n, int val)
{
    int j = 0;

    for(int i = 0; i < n; i++)
    {
        if(arr[i] != val)
        {
            arr[j] = arr[i];
            j++;
        }
    }

    return j;
}

int main()
{
    int arr[] = {3,2,2,3};
    int n = 4;
    int val = 3;

    int newSize = removeElement(arr,n,val);

    for(int i=0;i<newSize;i++)
        cout<<arr[i]<<" ";
}

// 12. Find the Missing Number: Find the missing number in an array of size n containing numbers from 1 to n.

#include <iostream>
using namespace std;

int findMissing(int arr[], int n)
{
    int expectedSum = n * (n + 1) / 2;
    int actualSum = 0;

    for(int i = 0; i < n-1; i++)
    {
        actualSum += arr[i];
    }

    return expectedSum - actualSum;
}

int main()
{
    int arr[] = {1,2,4,5};
    int n = 5;

    cout << "Missing number: " << findMissing(arr,n);
}

// XOR Method - 

#include <iostream>
using namespace std;

int findMissing(int arr[], int n)
{
    int xor1 = 0;
    int xor2 = 0;

    for(int i=1;i<=n;i++)
        xor1 ^= i;

    for(int i=0;i<n-1;i++)
        xor2 ^= arr[i];

    return xor1 ^ xor2;
}

int main()
{
    int arr[] = {1,2,4,5};
    int n = 5;

    cout << findMissing(arr,n);
}

//13. Find Duplicates in an Array

class Solution {
public:
    int findDuplicate(vector<int>& arr) {
    int n=arr.size();
    unordered_set<int> seen;

    for(int i = 0; i < n; i++)
    {
        if(seen.find(arr[i]) != seen.end())
            return arr[i] ;
        else
            seen.insert(arr[i]);
    }
    return -1;
    }
};

//optimal slow fast 

int findDuplicate(vector<int>& nums) {
    int slow = nums[0];
    int fast = nums[0];

    do {
        slow = nums[slow];
        fast = nums[nums[fast]];
    } while(slow != fast);

    slow = nums[0];

    while(slow != fast){
        slow = nums[slow];
        fast = nums[fast];
    }

    return slow;
}

//14. Find Intersection of Two Arrays: Find the common elements between two arrays.

// approach 1 - If arrays are sorted, we can use two pointers.

vector<int> intersection(vector<int>& a, vector<int>& b) {

    sort(a.begin(), a.end());
    sort(b.begin(), b.end());

    int i = 0, j = 0;
    vector<int> ans;

    while(i < a.size() && j < b.size())
    {
        if(a[i] == b[j])
        {
            ans.push_back(a[i]);
            i++;
            j++;
        }
        else if(a[i] < b[j])
            i++;
        else
            j++;
    }

    return ans;
}

//(Using Hash Set) ⭐ Most Common
// Idea

// Store elements of first array in a set

// Traverse second array

// If element exists in set → add to result

class Solution {
public:
    vector<int> intersection(vector<int>& nums1, vector<int>& nums2) {
        
        unordered_set<int> s;
        vector<int> result;

        for(int num : nums1)
            s.insert(num);

        for(int num : nums2)
        {
            if(s.find(num) != s.end())
            {
                result.push_back(num);
                s.erase(num); // avoid duplicates
            }
        }

        return result;
    }
};

// 15. union of two sorted array

#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    // Function to find union of two sorted arrays using two pointers
    vector<int> findUnion(int arr1[], int arr2[], int n, int m) {
        // Vector to store union elements
        vector<int> Union;

        // Initialize two pointers for both arrays
        int i = 0, j = 0;

        // Loop until either pointer reaches the end
        while (i < n && j < m) {
            // If current element in arr1 is smaller
            if (arr1[i] < arr2[j]) {
                // Add element if union empty or different from last added
                if (Union.empty() || Union.back() != arr1[i])
                    Union.push_back(arr1[i]);
                i++;  // Move pointer in arr1
            }
            // If current element in arr2 is smaller
            else if (arr2[j] < arr1[i]) {
                // Add element if union empty or different from last added
                if (Union.empty() || Union.back() != arr2[j])
                    Union.push_back(arr2[j]);
                j++;  // Move pointer in arr2
            }
            else {
                // Elements are equal, add once if not duplicate
                if (Union.empty() || Union.back() != arr1[i])
                    Union.push_back(arr1[i]);
                i++; j++;  // Move both pointers
            }
        }

        // Append remaining elements from arr1
        while (i < n) {
            if (Union.empty() || Union.back() != arr1[i])
                Union.push_back(arr1[i]);
            i++;
        }

        // Append remaining elements from arr2
        while (j < m) {
            if (Union.empty() || Union.back() != arr2[j])
                Union.push_back(arr2[j]);
            j++;
        }

        // Return the final union vector
        return Union;
    }
};

int main() {
    int arr1[] = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
    int arr2[] = {2, 3, 4, 4, 5, 11, 12};
    int n = 10, m = 7;

    Solution obj;
    vector<int> result = obj.findUnion(arr1, arr2, n, m);

    cout << "Union of arr1 and arr2 is: ";
    for (int val : result) cout << val << " ";
    return 0;
}

// using set -> Idea

// Insert elements from both arrays into a set

// Set automatically removes duplicates.

class Solution {
public:
    vector<int> findUnion(vector<int>& a, vector<int>& b) {
        
        set<int> s;

        for(int x : a)
            s.insert(x);

        for(int x : b)
            s.insert(x);

        vector<int> result(s.begin(), s.end());   //This line is used to convert the set into a vector.

        return result;
    }
};
//16. Check if Two Arrays Are Equal: if two arrays contain the same elements

class Solution {
public:
    bool checkEqual(vector<int>& a, vector<int>& b) {

        if(a.size() != b.size())
            return false;

        unordered_map<int,int> freq;

        for(int x : a)
            freq[x]++;

        for(int x : b)
        {
            freq[x]--;

            if(freq[x] < 0)
                return false;
        }

        return true;
    }
};





  
