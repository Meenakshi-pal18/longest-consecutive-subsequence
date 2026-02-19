# longest-consecutive-subsequence
class Solution {
  public:

    // Function to return length of longest subsequence of consecutive integers.
    int longestConsecutive(vector<int>& arr) {
        // Your code here
        sort(arr.begin(),arr.end());
       // int n=arr.size();
        int count=1;
       int  result=1;
       for(int i=1;i<arr.size()-1;i++){
          // if(arr[i]==arr[i]-1){
               if(arr[i]==arr[i-1]+1){
                   count++;
               }
               else if(arr[i]!=arr[i-1]){
                   count=1;
               }
               result=max(result,count);
       }

           return result;
    }
};
