#include <cmath>
#include <cstdio>
#include <vector>
#include <iostream>
#include <algorithm>
using namespace std;


int main() {
    int a, b, c, count=0;
    cout << "Please enter 3 numbers between 1 and 1000: \n";
    while (  count < 3)
    {
        int tmp;
        cin >>  tmp;
        while (tmp < 1 ||  tmp > 1000)
        {
            cout << "Please reenter a number that is between 1 and 1000: \n";
            cin >> tmp;
        }
        if(count == 0)
        {
            a = tmp;
            count++;
        }
        else if(count == 1)
        {
            b = tmp;
            count++;
        }
        else if(count == 2)
        {
            c = tmp;
            count++;
        }
    }
    //cout << "A: " << a << "\n";
    //cout << "B: " << b << "\n";
    //cout << "C: " << c << "\n";
    cout << "A + B + C = " << a + b +c;
    return 0;
    
}
