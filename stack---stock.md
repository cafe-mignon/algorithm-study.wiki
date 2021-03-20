#include <string>
#include <vector>
#include <stack>

using namespace std;

vector<int> solution(vector<int> prices) {
    vector<int> answer(prices.size());
    stack<int> s; // 아직 얘보다 작은게 나오지 않은 price 의 index
    
     
    prices : [ 1, 2, 3, 2, 3]  
    answer : [ ]
    1: s : 0
    2: s : 0, 1
    3: s : 0, 1, 2
    2: s.pop() -> 2 - 3 의 index
        answer[index] = 2의 index - 3의 index - 1
        
    price[s[i]] <= price[s[i+n]]
    
    
    int size = prices.size();
    
    
    for(int i=0;i<size;i++){
        while(!s.empty()&&prices[s.top()]>prices[i]){
            answer[s.top()] = i-s.top();
            s.pop();
        }
        s.push(i);
    }
    
    
    while(!s.empty()){
        answer[s.top()] = size-s.top()-1;
        s.pop();
    }
    return answer;
}